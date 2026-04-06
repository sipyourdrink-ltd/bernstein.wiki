# Bernstein — Declarative Agent Orchestration

[![PyPI](https://img.shields.io/pypi/v/bernstein)](https://pypi.org/project/bernstein/)
[![License](https://img.shields.io/github/license/chernistry/bernstein)](https://github.com/chernistry/bernstein/blob/main/LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12+-3776ab?logo=python&logoColor=white)](https://python.org)
[![GitHub stars](https://img.shields.io/github/stars/chernistry/bernstein)](https://github.com/chernistry/bernstein)

Bernstein takes a goal, breaks it into tasks, assigns them to AI coding agents running in parallel, verifies the output, and merges the results. You come back to working code, passing tests, and a clean git history.

No framework to learn. No vendor lock-in. Agents are interchangeable workers — swap any agent, any model, any provider. The orchestrator is deterministic Python code. Zero LLM tokens on scheduling.

---

## Key Features

- **Deterministic orchestrator** — Scheduling is code, not an LLM. Predictable, auditable, testable. Zero tokens spent on coordination.
- **Agent-agnostic** — Works with 18+ CLI agents (Claude Code, Codex, Gemini CLI, Cursor, Aider, Ollama, and more). Mix them in the same run.
- **Git worktree isolation** — Each agent works in its own worktree. Main branch stays clean until verification passes.
- **Janitor verification** — Concrete completion signals: tests pass, files exist, lint clean, types correct. No trust-based handoffs.
- **File-based state** — Everything lives in `.sdd/` files. Inspectable, recoverable, git-friendly. No hidden databases.
- **Cost tracking and budgets** — Per-model spend tracking with budget caps. Mix cheap models for boilerplate, heavy models for architecture.

---

## Quick Install

```bash
pip install bernstein
```

Also available via `pipx`, `uv tool install`, `brew`, `dnf copr`, and `npx bernstein-orchestrator`. See [Getting Started](Getting-Started) for all options.

---

## Quick Start

```bash
# 1. Initialize workspace
cd your-project
bernstein init

# 2. Run with an inline goal
bernstein -g "Add JWT auth with refresh tokens, tests, and API docs"

# 3. Watch progress
bernstein live
```

---

## Why Bernstein?

Bernstein is not a framework — it is a scheduler. The distinction matters:

| | Bernstein | Framework-based orchestrators |
|---|---|---|
| Orchestrator | Deterministic Python code | LLM-driven |
| Agent integration | Any CLI agent installed on PATH | SDK classes tied to one vendor |
| Git safety | Worktree isolation per agent | Agents write directly to main |
| Verification | Janitor checks concrete signals | Trust agent self-reports |
| State model | File-based `.sdd/` | In-memory |
| Cost control | Built-in tracking and budgets | None |

The orchestrator never calls an LLM for scheduling decisions. Every spawn, retry, and merge is a deterministic code path you can read, test, and predict.

---

## Navigation

**Getting Started**
- [Getting Started](Getting-Started) — Install, init, first run, monitoring
- [Architecture](Architecture) — System design, components, data flow
- [Configuration](Configuration) — bernstein.yaml reference, env vars, model routing

**Reference**
- [CLI Reference](CLI-Reference) — All commands organized by group
- [Adapters](Adapters) — 18+ supported CLI agents with comparison table
- [Roles](Roles) — 17 specialist roles with model/effort defaults
- [MCP Server](MCP-Server) — MCP tool interface for IDE integration

**Operations**
- [TUI & Dashboard](TUI-and-Dashboard) — Terminal UI, keybindings, web dashboard
- [Deployment](Deployment) — Docker, Kubernetes, Helm, cluster mode
- [Security](Security) — Auth, audit, sandboxing, PII detection
- [Troubleshooting](Troubleshooting) — 20 common issues with diagnosis and resolution

**Community**
- [Contributing](Contributing) — Dev setup, testing, code style, PR process
- [Roadmap](Roadmap) — 682 planned improvements across 18 categories

---

> *"To achieve great things, two things are needed: a plan and not quite enough time."* — Leonard Bernstein
