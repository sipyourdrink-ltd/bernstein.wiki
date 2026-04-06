# Architecture

Bernstein is a deterministic orchestrator for CLI coding agents. Think Kubernetes for containers, but for AI coding agents: you declare what you want, the control plane schedules it, short-lived agents execute in isolated worktrees, and a janitor verifies the output before anything lands.

The orchestrator is **deterministic Python** — zero LLM tokens on coordination. Every scheduling decision, every retry, every spawn is auditable code, not a model response.

---

## System Diagram

```
                         ┌──────────────────────────────────────┐
                         │          User / bernstein.yaml       │
                         │          (goal, tasks, plan)         │
                         └──────────────────┬───────────────────┘
                                            │
                                            v
                         ┌──────────────────────────────────────┐
                         │         Task Server (FastAPI)        │
                         │         REST API on :8052            │
                         │         /tasks, /status, /metrics    │
                         └──────────────────┬───────────────────┘
                                            │
                         ┌──────────────────v───────────────────┐
                         │           Orchestrator               │
                         │         (tick loop, deterministic)   │
                         └──┬──────────┬──────────┬─────────────┘
                            │          │          │
              ┌─────────────v──┐ ┌─────v──────┐ ┌v──────────────┐
              │ Tick Pipeline  │ │  Task      │ │ Agent         │
              │ (fetch, batch) │ │ Lifecycle  │ │ Lifecycle     │
              │                │ │(claim,     │ │(heartbeat,    │
              │                │ │ spawn,     │ │ crash, reap)  │
              │                │ │ complete)  │ │               │
              └────────────────┘ └────────────┘ └───────────────┘
                            │          │          │
                            └──────────┼──────────┘
                                       │
                    ┌───────────────────v───────────────────┐
                    │              Spawner                   │
                    │   (build prompt, select adapter,      │
                    │    launch in git worktree)             │
                    └───────────────────┬───────────────────┘
                                        │
              ┌─────────────────────────┼─────────────────────────┐
              │                         │                         │
    ┌─────────v────────┐    ┌──────────v──────────┐   ┌─────────v────────┐
    │  Claude Adapter  │    │  Codex Adapter      │   │  Gemini Adapter  │
    │  (and 15 more)   │    │                     │   │                  │
    └─────────┬────────┘    └──────────┬──────────┘   └─────────┬────────┘
              │                        │                        │
              v                        v                        v
    ┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
    │  git worktree   │      │  git worktree   │      │  git worktree   │
    │  + role prompt  │      │  + role prompt  │      │  + role prompt  │
    └────────┬────────┘      └────────┬────────┘      └────────┬────────┘
             │                        │                        │
             └────────────────────────┼────────────────────────┘
                                      │
                                      v
                         ┌──────────────────────────────────────┐
                         │         Quality Gates                │
                         │   (lint, type-check, tests, PII)     │
                         └──────────────────┬───────────────────┘
                                            │
                              ┌─────────────v─────────────┐
                              │     Janitor + Reviewer    │
                              │  (verify signals, LLM     │
                              │   review, mark done/fail) │
                              └─────────────┬─────────────┘
                                            │
                                            v
                         ┌──────────────────────────────────────┐
                         │         Git (commit / PR / merge)    │
                         └──────────────────────────────────────┘
```

---

## Core Components

### Task Server (`core/server.py`, `core/routes/`)

FastAPI application exposing the REST API. Central coordination point for all agents. Routes are split across `tasks.py`, `status.py`, `costs.py`, `agents.py`, `plans.py`, `quality.py`, `graduation.py`, `slack.py`, `webhooks.py`, `dashboard.py`, and `auth.py`.

Key endpoints:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/tasks` | POST | Create a new task |
| `/tasks` | GET | List tasks (filter by `?status=`) |
| `/tasks/{id}/complete` | POST | Mark task done |
| `/tasks/{id}/fail` | POST | Mark task failed |
| `/tasks/{id}/progress` | POST | Report progress |
| `/bulletin` | POST/GET | Cross-agent bulletin board |
| `/status` | GET | Dashboard summary |
| `/metrics` | GET | Prometheus metrics |
| `/health` | GET | Liveness check |

### Orchestrator (`core/orchestrator.py`)

The public facade. Runs the tick loop: fetch open tasks, batch by role, spawn agents, monitor heartbeats, handle completion. Logic is split into three sub-modules:

- **Tick pipeline** (`core/tick_pipeline.py`) — data containers and task fetching
- **Task lifecycle** (`core/task_lifecycle.py`) — claim, spawn, complete, retry, decompose
- **Agent lifecycle** (`core/agent_lifecycle.py`) — heartbeat, crash detection, reaping, loop/deadlock detection

### Spawner (`core/spawner.py`)

Launches CLI agents for task batches. Builds the prompt (system role prompt + task context), selects the appropriate adapter via the registry, and spawns the process inside a git worktree.

### Router (`core/router.py`)

Routes tasks to the appropriate model and effort level. Tier-aware: knows which providers are free/standard/premium, respects cost optimization, and applies skill-profile routing. Cascade routing (`cascade_router.py`) tries cheap models first, escalates on failure.

### Janitor (`core/janitor.py`)

Verifies task completion via concrete signals: file exists, glob matches, tests pass, file contains expected content. Moves tasks from `claimed/` to `done/` or `failed/`. Does not trust agent claims.

### Reviewer (`core/reviewer.py`)

LLM-powered quality review of completed work. Runs after the janitor. Can push corrections back into the queue.

### Quality Gates (`core/quality_gates.py`)

Automated gates that run after task completion: lint, type-check, test suite, PII scan, mutation testing, benchmark regression detection. Gates execute in parallel via `asyncio.gather`. Configurable as blocking or non-blocking.

---

## Supporting Subsystems

| Module | Purpose |
|--------|---------|
| `circuit_breaker.py` | Halts agents that repeatedly violate purpose or crash |
| `cost_tracker.py` | Per-run cost budget tracking with threshold warnings |
| `cost_anomaly.py` | Z-score anomaly detection on historical spend |
| `cross_model_verifier.py` | Routes completed diffs to a different model for independent review |
| `bulletin.py` | Append-only bulletin board for cross-agent communication |
| `agent_discovery.py` | Auto-detect installed CLI agents and check login status |
| `agent_signals.py` | File-based WAKEUP/SHUTDOWN/HEARTBEAT protocol |
| `token_monitor.py` | Per-agent token consumption tracking, runaway detection |
| `merge_queue.py` | FIFO merge queue for serialized branch merging |
| `knowledge_base.py` | Codebase indexing and task context enrichment |
| `lessons.py` | Agent lesson propagation, tag-matched, confidence-decayed |
| `cluster.py` | Multi-node coordination: node registration, heartbeats |
| `worktree.py` | Git worktree lifecycle for agent session isolation |
| `guardrails.py` | Output guardrails: secret detection, scope enforcement |

---

## Data Flow

```
1. User creates task  -->  Task Server (POST /tasks or bernstein.yaml)
2. Orchestrator tick loop fetches open tasks via tick pipeline
3. Router assigns model and effort per task properties
4. Spawner launches agents in isolated git worktrees
5. Agents work in parallel, writing heartbeats and signal files
6. Agent completes task  -->  git commit in worktree
7. Janitor verifies completion signals (files exist, tests pass)
8. Quality gates run (lint, type-check, PII scan)
9. Reviewer optionally performs LLM quality review
10. Metrics recorded to .sdd/metrics/*.jsonl
11. Task marked done or failed
```

---

## File-Based State (`.sdd/`)

Everything lives in `.sdd/` files. No databases, no hidden memory.

- **Inspectable**: `cat .sdd/backlog/open/*.yaml` — read task specs as plain text
- **Recoverable**: copy `.sdd/` to another machine, restart Bernstein, resume
- **Auditable**: every metric, trace, and lesson is a JSONL file you can grep
- **Git-friendly**: back up `.sdd/backlog/` and `.sdd/metrics/` alongside your code

Runtime state (`.sdd/runtime/`) is ephemeral — PIDs, logs, signals. Never commit it.

---

## Adapter Architecture

All adapters implement the `CLIAdapter` ABC from `adapters/base.py`:

```python
class CLIAdapter(ABC):
    @abstractmethod
    def spawn(self, *, prompt, workdir, model_config, session_id, mcp_config=None) -> SpawnResult: ...
    @abstractmethod
    def is_alive(self, pid: int) -> bool: ...
    @abstractmethod
    def kill(self, pid: int) -> None: ...
    @abstractmethod
    def name(self) -> str: ...
    def detect_tier(self) -> ApiTierInfo | None: ...  # optional
```

The `CachingAdapter` wrapper transparently deduplicates system prompt prefixes across agents, saving tokens on repeated spawns. See [Adapters](Adapters) for the full list.

---

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| Short-lived agents | No persistent processes. Spawn per task batch, exit when done. No "sleep" problem. |
| File-based state | `.sdd/` is git-friendly, inspectable, recoverable. No hidden databases. |
| Deterministic orchestrator | Scheduling is code, not LLM. Predictable, auditable, testable. |
| Agent-agnostic | Works with any CLI agent. No vendor lock-in. |
| Git worktree isolation | Main branch never dirty. Each agent works on its own branch. |
| Janitor verification | Concrete signals, not trust. Tests must pass, files must exist. |
