# TUI & Dashboard

Bernstein provides two real-time monitoring interfaces: an interactive terminal UI (TUI) and a web-based dashboard.

---

## TUI Dashboard

The TUI is a Textual-based terminal application that shows live task status, agent logs, and coordination events.

### Launch

```bash
bernstein live              # attach to running session
bernstein                   # starts with TUI by default (non-headless)
```

### Layout

The TUI consists of:

- **Status bar** (top) — Active agents, completed/total tasks, failed count, server status
- **Task list** (main area) — Per-role task table with status, agent, model, cost
- **Agent log** (bottom) — Live streaming output from agent processes
- **Shortcuts footer** — Available keybinding hints

### Widgets

| Widget | Toggle | Description |
|--------|--------|-------------|
| Task list | Always visible | Per-role task breakdown with status indicators |
| Agent log | Always visible | Live agent stdout/stderr output |
| Timeline | `v` | Gantt-style timeline of task execution |
| Waterfall | `f` | Trace view of agent requests and latencies |
| Scratchpad | `c` | Agent working notes and intermediate outputs |
| Coordinator | `w` | Orchestrator decision log |
| Approvals | `a` | Pending approval queue |
| Tool observer | `l` | Live feed of MCP/tool calls agents make |
| Action bar | `Enter` | Quick-action menu for task operations |

---

## Keybindings

| Key | Action | Description |
|-----|--------|-------------|
| `q` | Quit | Exit the TUI |
| `r` | Refresh | Force-poll the server for fresh data |
| `S` (shift) | Hard stop | Send SIGKILL to all agents |
| `Enter` | Toggle action bar | Open/close the quick-action menu |
| `s` | Spawn now | Immediately spawn agents for open tasks |
| `p` | Prioritize | Bump selected task priority |
| `k` | Kill agent | Kill the agent working on selected task |
| `x` | Cancel task | Cancel the selected task |
| `t` | Retry task | Retry a failed task |
| `v` | Toggle timeline | Show/hide Gantt timeline |
| `f` | Toggle waterfall | Show/hide trace waterfall view |
| `c` | Toggle scratchpad | Show/hide agent scratchpad |
| `w` | Toggle coordinator | Show/hide orchestrator dashboard |
| `a` | Toggle approvals | Show/hide approval panel |
| `l` | Toggle tool observer | Show/hide tool call feed |
| `/` | Filter scratchpad | Search within scratchpad content |
| `?` | Help | Show keybinding help |
| `Up`/`Down` | Navigate | Move cursor through task list |
| `j` | Down | Vim-style down navigation |
| `Escape` | Close | Close action bar or modal |

---

## Web Dashboard

Open a real-time browser-based dashboard:

```bash
bernstein dashboard         # opens http://localhost:8052/dashboard
```

The web dashboard provides the same information as the TUI but in a browser window, accessible from any device on the network.

---

## Headless Mode

For CI pipelines and unattended runs, disable the TUI entirely:

```bash
bernstein --headless -g "Refactor the auth module"
```

In headless mode:
- No TUI is displayed
- Output goes to `.sdd/runtime/` logs
- JSON output is written for automation
- Non-zero exit code on failure

---

## Configuration

### Server URL

```bash
export BERNSTEIN_SERVER_URL=http://localhost:8052
```

### Poll interval

The TUI polls the task server every 2 seconds by default. This is not currently user-configurable but can be adjusted in code.

### Authentication

If `BERNSTEIN_AUTH_TOKEN` is set, the TUI includes it as a Bearer token in all requests to the task server.

---

## Monitoring Commands

Beyond the TUI and web dashboard, Bernstein provides CLI monitoring:

```bash
bernstein status            # one-shot task summary
bernstein ps                # running agent table (PID, role, model, uptime)
bernstein cost              # spend breakdown by model and task
bernstein logs -f           # streaming agent output (like tail -f)
bernstein watch             # watch for changes and trigger actions
```
