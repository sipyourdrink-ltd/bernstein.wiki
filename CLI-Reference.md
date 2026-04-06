# CLI Reference

All Bernstein commands, organized by functional group. Run `bernstein --help` for a summary, or `bernstein help-all` for every command and option.

---

## Global Options

| Flag | Description |
|------|-------------|
| `--goal`, `-g` | Inline goal (no seed file needed) |
| `--budget N` | Cost cap in USD (0 = unlimited) |
| `--dry-run` | Preview task plan without spawning agents |
| `--plan-only` | Show execution plan without running agents |
| `--from-plan PATH` | Execute a saved plan file |
| `--auto-approve` | Skip confirmation prompt before execution |
| `--approval auto\|review\|pr` | Gate before merge |
| `--merge pr\|direct` | Merge strategy (default: pr) |
| `--cli claude\|codex\|gemini\|qwen\|auto` | Force a specific agent |
| `--model MODEL` | Force a specific model (e.g., opus, sonnet, o3) |
| `--workflow governed` | Activate governed workflow mode |
| `--fresh` | Ignore saved session, start clean |
| `--headless` | Run without dashboard (for CI) |
| `--verbose`, `-v` | Show debug-level output |
| `--quiet`, `-q` | Suppress all non-error output |
| `--json` / `--output json` | Output in JSON format |
| `--version` | Show version |

---

## Run & Manage

| Command | Description |
|---------|-------------|
| `bernstein` | Run from bernstein.yaml or backlog |
| `bernstein -g GOAL` | Orchestrate agents for an inline goal |
| `bernstein run plan.yaml` | Execute a plan file (stages + steps) |
| `bernstein init` | Initialize project (.sdd/ + bernstein.yaml) |
| `bernstein init-wizard` | Interactive project setup |
| `bernstein start` | Start the task server and orchestrator |
| `bernstein stop` | Graceful stop (agents save work first) |
| `bernstein stop --force` | Hard stop (kill immediately) |
| `bernstein checkpoint` | Save progress for later resume |
| `bernstein checkpoint --goal` | Include current goal in snapshot |
| `bernstein wrap-up` | End session with summary + learnings |
| `bernstein wrap-up --stop` | Wrap-up and stop in one command |
| `bernstein demo` | Zero-to-running demo in 60 seconds |
| `bernstein quickstart` | Zero-config demo: 3 tasks on a Flask TODO API |
| `bernstein cook` | Run orchestration in "cook" mode |

---

## Tasks

| Command | Description |
|---------|-------------|
| `bernstein plan` | Show task backlog as a table |
| `bernstein plan --export` | Export backlog to JSON |
| `bernstein tasks` | Alias for `bernstein plan` |
| `bernstein list-tasks` | List tasks with filtering |
| `bernstein add-task` | Create a new task |
| `bernstein cancel` | Cancel a task |
| `bernstein approve` | Approve a pending/blocked task |
| `bernstein reject` | Reject a pending task |
| `bernstein pending` | Show tasks awaiting approval |
| `bernstein review` | Trigger manual review of a task |
| `bernstein sync` | Sync .sdd/backlog/*.yaml with the task server |
| `bernstein merge` | Merge a completed task's branch |
| `bernstein validate` | Validate a plan YAML file |

---

## Monitoring

| Command | Description |
|---------|-------------|
| `bernstein live` | Interactive TUI dashboard |
| `bernstein dashboard` | Open web dashboard in browser |
| `bernstein status` | Task summary and agent health |
| `bernstein ps` | Running agent processes (PID, role, model) |
| `bernstein cost` | Spend breakdown by model and task |
| `bernstein cost --json` | Machine-readable cost output |
| `bernstein estimate` | Estimate cost for a planned run |
| `bernstein logs` | Tail recent agent output |
| `bernstein logs -f` | Follow mode (like `tail -f`) |
| `bernstein logs -a claude` | Filter by agent name |
| `bernstein watch` | Watch for file changes and trigger actions |
| `bernstein commit-stats` | Git commit statistics |

---

## Diagnostics

| Command | Description |
|---------|-------------|
| `bernstein doctor` | Pre-flight: adapters, API keys, ports, .sdd/ integrity |
| `bernstein doctor --fix` | Auto-repair issues where possible |
| `bernstein doctor --json` | Machine-readable output |
| `bernstein recap` | Post-run: tasks, pass/fail, cost, duration |
| `bernstein recap --as-json` | JSON output for automation |
| `bernstein retro` | Full retrospective from completed tasks |
| `bernstein retro --since 24` | Last 24 hours only |
| `bernstein trace ID` | Step-by-step agent decision trace |
| `bernstein replay ID` | Deterministically re-run from a recorded trace |
| `bernstein diff ID` | Git diff for what an agent changed |
| `bernstein diff ID --stat` | Diffstat summary only |
| `bernstein dry-run` | Preview tasks without executing |
| `bernstein explain CMD` | Detailed help with examples |
| `bernstein profile` | Performance profiling |

---

## Agents & Evolution

| Command | Description |
|---------|-------------|
| `bernstein agents list` | Available agents and capabilities |
| `bernstein agents sync` | Pull latest agent catalog |
| `bernstein agents discover` | Auto-detect installed CLI agents |
| `bernstein evolve` | Self-improvement proposals |
| `bernstein evolve review` | List pending evolution proposals |
| `bernstein evolve approve ID` | Approve a proposal |
| `bernstein evolve run` | Run evolution loop manually |
| `bernstein worker` | Join a cluster as a remote worker node |
| `bernstein test-adapter` | Test a specific adapter |

---

## Configuration & Workspace

| Command | Description |
|---------|-------------|
| `bernstein config` | Configuration management group |
| `bernstein config-path` | Show config file locations |
| `bernstein workspace` | Show status of all repos in workspace |
| `bernstein workspace clone` | Clone missing repos |
| `bernstein workspace validate` | Check workspace health |
| `bernstein aliases` | Show command shortcuts |

---

## Advanced

| Command | Description |
|---------|-------------|
| `bernstein mcp` | Start MCP server (stdio or SSE transport) |
| `bernstein github` | GitHub integration commands |
| `bernstein graph` | Dependency graph visualization |
| `bernstein policy` | Model routing policy management |
| `bernstein quarantine` | Cross-run task quarantine management |
| `bernstein plugins` | Plugin management |
| `bernstein install-hooks` | Install git hooks |
| `bernstein completions` | Shell completions (bash, zsh, fish) |
| `bernstein ideate` | Brainstorm improvements |
| `bernstein listen` | Voice input mode |
| `bernstein report` | Generate reports |
| `bernstein changelog` | Generate changelog from commits |
| `bernstein test` | Run project test suite |
| `bernstein undo` | Undo last agent action |
| `bernstein verify` | Verify task outputs |
| `bernstein incident` | Incident management |
| `bernstein self-update` | Update Bernstein to latest version |
| `bernstein man-pages` | Generate man pages |
| `bernstein templates` | Template management |
| `bernstein prompts` | Prompt template management |
| `bernstein memory` | Memory and lessons management |
| `bernstein cleanup` | Clean up stale state |
| `bernstein history` | Session history |

---

## CI/CD & Enterprise

| Command | Description |
|---------|-------------|
| `bernstein auth` | Authentication management |
| `bernstein auth login` | Alias for auth login |
| `bernstein audit` | Audit log management |
| `bernstein compliance` | Compliance checks and reporting |
| `bernstein ci` | CI pipeline integration |
| `bernstein gateway` | Gateway/bridge management |
| `bernstein chaos` | Chaos testing for resilience |
| `bernstein manifest` | Manifest management |
| `bernstein cache` | Cache management |
| `bernstein workflow` | Workflow management |
| `bernstein dr` | Disaster recovery |
| `bernstein eval` | Evaluation harness |
| `bernstein benchmark` | Benchmark suite |

---

## Aliases

Bernstein supports short aliases for common commands. Run `bernstein aliases` to see the full list.
