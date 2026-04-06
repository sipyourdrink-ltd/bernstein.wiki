# MCP Server

Bernstein exposes its orchestration layer as an MCP (Model Context Protocol) server. Any MCP client — Cursor, Claude Code, Cline, Windsurf, or any compatible IDE — can drive multi-agent work through Bernstein.

---

## Starting the Server

```bash
# stdio transport (local IDE integration, default)
bernstein mcp

# SSE transport (remote/web integration)
bernstein mcp --transport sse
```

### Transport modes

| Transport | Use case | Default port |
|-----------|----------|-------------|
| `stdio` | Local IDE integration (piped stdin/stdout) | N/A |
| `sse` | Remote/web integration (HTTP SSE) | 8053 |

---

## IDE Configuration

### Claude Code

Add to `~/.claude/mcp.json`:

```json
{
  "mcpServers": {
    "bernstein": {
      "command": "bernstein",
      "args": ["mcp"]
    }
  }
}
```

### Cursor

Add to Cursor MCP settings:

```json
{
  "bernstein": {
    "command": "bernstein",
    "args": ["mcp"]
  }
}
```

---

## Tools

The MCP server exposes 8 tools:

### `bernstein_health`

Liveness check. Always succeeds if the MCP server is running.

**Parameters:** None

**Returns:**
```json
{"status": "ok"}
```

---

### `bernstein_run`

Start an orchestration run by posting a task to the Bernstein server.

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `goal` | string | (required) | What you want Bernstein to accomplish |
| `role` | string | `"backend"` | Specialist role (backend, frontend, qa, security, ...) |
| `priority` | int | `2` | 1=critical, 2=normal, 3=nice-to-have |
| `scope` | string | `"medium"` | Task scope: small, medium, or large |
| `complexity` | string | `"medium"` | Task complexity: low, medium, or high |
| `estimated_minutes` | int | `30` | Rough time estimate in minutes |

**Returns:**
```json
{
  "task_id": "TSK-042",
  "title": "Add JWT auth with refresh tokens",
  "status": "open"
}
```

**Example:**
```
Use bernstein_run to add rate limiting to the API endpoints
```

---

### `bernstein_status`

Return a summary of all task counts from the Bernstein server.

**Parameters:** None

**Returns:**
```json
{
  "total": 12,
  "open": 3,
  "claimed": 2,
  "done": 5,
  "failed": 2,
  "per_role": [
    {"role": "backend", "count": 4, "cost_usd": 0.15},
    {"role": "qa", "count": 3, "cost_usd": 0.08}
  ]
}
```

---

### `bernstein_tasks`

List tasks from the Bernstein server with optional status filter.

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `status` | string | `null` | Filter: open, claimed, in_progress, done, failed, blocked, cancelled |

**Returns:** JSON array of task objects.

---

### `bernstein_cost`

Return cost summary (total USD spent and per-role breakdown).

**Parameters:** None

**Returns:**
```json
{
  "total_cost_usd": 1.23,
  "per_role": [
    {"role": "backend", "cost_usd": 0.85},
    {"role": "qa", "cost_usd": 0.38}
  ]
}
```

---

### `bernstein_stop`

Request a graceful shutdown by writing a SHUTDOWN signal file.

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `workdir` | string | `"."` | Project root directory |

**Returns:**
```json
{
  "status": "shutdown signal sent",
  "path": ".sdd/runtime/signals/SHUTDOWN"
}
```

---

### `bernstein_approve`

Approve a pending or blocked task, marking it complete. Used for approval gates.

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `task_id` | string | (required) | ID of the task to approve |
| `note` | string | `"Approved via MCP"` | Optional approval note |

**Returns:**
```json
{
  "task_id": "TSK-042",
  "status": "done",
  "result_summary": "Approved via MCP"
}
```

---

### `bernstein_create_subtask`

Create a subtask linked to a parent task. Agents call this to decompose work during execution. The parent task transitions to `WAITING_FOR_SUBTASKS` status.

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `parent_task_id` | string | (required) | ID of the parent task |
| `goal` | string | (required) | What the subtask should accomplish |
| `role` | string | `"auto"` | Specialist role (auto-detected if "auto") |
| `priority` | int | `2` | 1=critical, 2=normal, 3=nice-to-have |
| `scope` | string | `"medium"` | small, medium, or large |
| `complexity` | string | `"medium"` | low, medium, or high |
| `estimated_minutes` | int | `null` | Rough time estimate |

**Returns:**
```json
{
  "task_id": "TSK-043",
  "parent_task_id": "TSK-042",
  "title": "Write unit tests for auth middleware",
  "status": "open"
}
```

---

## Error Handling

All tools return JSON error responses instead of crashing:

```json
{
  "error": "Connection refused",
  "hint": "Task server may be restarting"
}
```

This keeps the MCP server alive — a crashed tool handler on stdio transport would mean all Bernstein tools are lost for the rest of the agent session.

---

## Architecture

The MCP server is a thin proxy. It forwards tool calls to the Bernstein task server via HTTP:

```
IDE  -->  MCP Server (stdio/SSE)  -->  Task Server (:8052)  -->  Orchestrator
```

The task server must be running for all tools except `bernstein_health` and `bernstein_stop` (which writes a file directly).
