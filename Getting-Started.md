# Getting Started

Bernstein orchestrates short-lived CLI coding agents around a central task server. One command starts the whole orchestra.

---

## Prerequisites

- **Python 3.12+** (macOS, Linux, Windows)
- **At least one CLI coding agent** installed and authenticated

| Agent | Install |
|-------|---------|
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code) | `npm install -g @anthropic-ai/claude-code` |
| [Codex CLI](https://github.com/openai/codex) | `npm install -g @openai/codex` |
| [Gemini CLI](https://github.com/google-gemini/gemini-cli) | `npm install -g @google/gemini-cli` |
| [Aider](https://aider.chat) | `pip install aider-chat` |
| [Cursor](https://www.cursor.com) | [Cursor app](https://www.cursor.com) |
| [Ollama](https://ollama.ai) + Aider | `brew install ollama` |
| [Amp](https://ampcode.com) | `brew install amp` |
| [Goose](https://block.github.io/goose/) | Install Goose CLI |

No agent yet? Run `bernstein demo` for a zero-config walkthrough.

---

## Install

| Method | Command |
|--------|---------|
| **pip** | `pip install bernstein` |
| **pipx** | `pipx install bernstein` |
| **uv** (fastest) | `uv tool install bernstein` |
| **Homebrew** | `brew tap chernistry/bernstein && brew install bernstein` |
| **Fedora / RHEL** | `sudo dnf copr enable alexchernysh/bernstein && sudo dnf install bernstein` |
| **npm** (wrapper) | `npx bernstein-orchestrator` |

Verify installation:

```bash
bernstein --version
```

**Editor extensions:** Search "Bernstein" in VS Code or Cursor, or run `code --install-extension alex-chernysh.bernstein`.

### Development install

```bash
git clone https://github.com/chernistry/bernstein && cd bernstein
uv venv && uv pip install -e ".[dev]"
uv run python scripts/run_tests.py -x
```

---

## Initialize a Workspace

Run this once inside your project directory:

```bash
cd my-project
bernstein init
```

This creates `.sdd/` — a lightweight, file-based state directory:

```
.sdd/
├── backlog/
│   ├── open/       # YAML task specs waiting to be claimed
│   ├── claimed/    # Tasks currently being worked by an agent
│   ├── done/       # Completed tasks
│   └── closed/     # Completed tasks (manual scripts)
├── runtime/
│   ├── pids/       # PID metadata JSON files (for bernstein ps)
│   ├── signals/    # Agent signal files: WAKEUP, SHUTDOWN, HEARTBEAT
│   └── logs/       # Agent and server runtime logs
├── metrics/
│   ├── tasks.jsonl     # Per-task timing and outcome data
│   ├── costs_*.json    # Cost tracking by model
│   └── quality_scores.jsonl  # Quality gate results
├── traces/         # Step-by-step agent decision traces
├── memory/         # Cross-session lessons and memory state
├── agents/         # Agent catalog
├── caching/        # Prompt cache artifacts
└── config.yaml     # Server port, model defaults, worker limits
```

The `.sdd/` directory is your single source of truth. Back it up, inspect it, recover from it. No databases, no hidden state.

---

## First Run

### Path 1: Inline goal (fastest)

```bash
bernstein -g "Build a legal RAG system with hybrid retrieval and typed answers"
```

Bernstein starts a manager agent, decomposes the goal into tasks, spawns worker agents in parallel, and verifies each result before marking it done.

### Path 2: Seed file (bernstein.yaml)

```bash
bernstein              # auto-discovers bernstein.yaml
```

```yaml
goal: "Build a legal RAG system with hybrid retrieval and typed answers"

tasks:
  - title: "Implement vector store"
    role: backend
    priority: 1
    scope: medium
    complexity: medium

  - title: "Add BM25 sparse index"
    role: backend
    priority: 2
    scope: small
    complexity: low
    depends_on: ["TSK-001"]
```

### Path 3: Plan file (multi-stage projects)

For projects with known stages, write a YAML plan file:

```bash
bernstein run plan.yaml
```

Plan files skip the manager decomposition step and go straight to execution.

---

## Monitoring

### TUI dashboard

```bash
bernstein live                      # attach to running session
```

### Web dashboard

```bash
bernstein dashboard                 # opens http://localhost:8052/dashboard
```

### Process and task status

```bash
bernstein status                    # task counts by status and role
bernstein ps                        # table of running agents (PID, role, model)
bernstein cost                      # spend breakdown by model and task
bernstein plan                      # show task backlog as a table
```

### Logs

```bash
bernstein logs                      # tail recent agent output
bernstein logs -f                   # follow mode (like tail -f)
bernstein logs -a claude            # filter by agent name
```

---

## Stopping

```bash
bernstein stop                      # graceful shutdown (agents save work first)
bernstein stop --force              # hard kill (kill immediately)
bernstein checkpoint                # snapshot session progress for later resume
bernstein wrap-up                   # end session with structured summary
```

Graceful stop sends a `SHUTDOWN` signal via `.sdd/runtime/signals/`. Agents finish their current subtask, write their state, and exit.

---

## Diagnostics

```bash
bernstein doctor                    # pre-flight: adapters, API keys, ports
bernstein recap                     # post-run: tasks, pass/fail, cost
bernstein retro                     # full retrospective from completed tasks
bernstein trace <task_id>           # step-by-step agent decision trace
bernstein diff <task_id>            # git diff for what an agent changed
```

---

## Common Patterns

### Cost budgets

```bash
bernstein -g "Refactor the monolith" --budget 5.00
```

### Headless mode (CI pipelines)

```bash
bernstein --headless -g "Refactor the auth module"
```

### Dry-run (preview without executing)

```bash
bernstein --dry-run -g "Build a REST API with auth"
```

### Self-evolution

```bash
bernstein --evolve --budget 5.00 --max-cycles 10
```

Bernstein analyses its own metrics, proposes changes, sandboxes them, and auto-applies what passes.
