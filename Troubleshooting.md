# Troubleshooting

Comprehensive reference for diagnosing and resolving Bernstein failures. Each entry follows the pattern: symptom, cause, diagnosis, resolution.

---

## Quick Diagnostics

```bash
bernstein doctor             # pre-flight health check
bernstein doctor --fix       # auto-repair where possible
bernstein status             # task summary
bernstein ps                 # running agents
bernstein logs -f            # follow agent output
bernstein recap              # post-run summary
```

---

## Common Issues

| # | Issue | Likely Cause | Quick Fix |
|---|-------|-------------|-----------|
| 1 | Adapter not found | Typo in `cli` field | `bernstein agents list` |
| 2 | CLI binary not in PATH | Agent not installed | Install agent, check `which <agent>` |
| 3 | API key not set | Missing env var | Set `ANTHROPIC_API_KEY` etc. |
| 4 | Rate limiting (429) | Provider throttling | Wait 5min, reduce concurrency |
| 5 | Budget exceeded | Cost cap hit | Increase `budget_usd` |
| 6 | Permission denied | Binary not executable | `chmod +x $(which <agent>)` |
| 7 | Server unreachable | Server not running | `bernstein run` or check port |
| 8 | Worktree corruption | Stale git worktree | `git worktree prune` |
| 9 | Merge conflicts | Concurrent file edits | Add `owned_files` to tasks |
| 10 | Config errors | Invalid YAML | `bernstein config validate` |

---

## Detailed Issue Reference

### 1. Adapter Not Found

**Symptom:** `ValueError: Unknown adapter 'foo'. Available: aider, amp, claude, ...`

**Resolution:**
- Use a built-in name: `aider`, `amp`, `claude`, `codex`, `cody`, `continue`, `cursor`, `gemini`, `generic`, `goose`, `kilo`, `kiro`, `mock`, `ollama`, `opencode`, `qwen`, `roo-code`, `tabby`
- For arbitrary CLIs: `cli: generic` with `cli_command`, `prompt_flag`, and `model_flag`

### 2. CLI Binary Not in PATH

**Symptom:** `RuntimeError: claude not found in PATH`

```bash
which claude && claude --version
```

Install: `npm install -g @anthropic-ai/claude-code` (Claude), `npm install -g @openai/codex` (Codex), etc.

### 3. API Key Not Set

**Symptom:** Agent exits immediately with non-zero code.

| Adapter | Required |
|---------|----------|
| `claude` | `ANTHROPIC_API_KEY` |
| `codex` | `OPENAI_API_KEY` |
| `gemini` | `GOOGLE_API_KEY` or `GEMINI_API_KEY` |
| `aider` | `ANTHROPIC_API_KEY` and/or `OPENAI_API_KEY` |
| `ollama` | None (local) |

### 4. Rate Limiting / Provider Throttling

**Symptom:** Agents exit immediately. Logs show `429`, `rate limit`, or `quota exceeded`.

The adapter auto-blocks spawns for 300s on detection. Options:
- Wait for cooldown
- Reduce `max_agents`
- Add a second provider
- Use `TierAwareRouter` to balance across providers

### 5. Budget Exceeded

**Symptom:** Tasks stop being scheduled.

```bash
bernstein cost              # check spend
bernstein cost --json       # detailed breakdown
```

Options: increase `budget_usd`, use cheaper models for simple tasks, enable `batch_eligible` for non-urgent tasks.

### 6. Task Server Unreachable

**Symptom:** `httpx.ConnectError: Connection refused`

```bash
curl -s http://127.0.0.1:8052/status | python3 -m json.tool
lsof -i :8052
```

### 7. Worktree Corruption

**Symptom:** `WorktreeError: failed to create worktree`

```bash
git worktree list          # show all worktrees
git worktree prune         # remove stale entries
git worktree remove <path> --force  # if needed
```

### 8. Agent Timeout (Watchdog Kill)

**Symptom:** `Timeout after Xds: pid=... -- sending SIGTERM`

Default timeouts: small=15min, medium=30min, large=60min, XL roles=120min. Break large tasks into smaller scopes.

### 9. Orphaned Tasks

**Symptom:** Task stuck in `CLAIMED` with no live agent.

The orchestrator auto-recovers orphaned tasks. Manual recovery:
```bash
curl -X POST http://127.0.0.1:8052/tasks/<id>/reopen
```

### 10. Dependency Deadlock

**Symptom:** Tasks remain `BLOCKED` indefinitely.

Check for circular `depends_on` references. Manually unblock by cancelling the blocking task.

### 11. MCP Server Connection Failures

**Symptom:** Agent cannot connect to MCP servers.

```bash
cat ~/.claude/mcp.json     # check MCP config
```

Not all adapters support MCP. Claude, Cursor, and Kilo support it; others ignore the `mcp_config` parameter.

### 12. Spawn Failure (Fast Exit)

**Symptom:** `SpawnError: agent exited within 2s`

Check `.sdd/runtime/<session>.log` for the CLI's error message. Common causes: missing API key, invalid model name.

### 13. Stale PID Files

**Symptom:** `bernstein ps` shows dead agents.

```bash
rm .sdd/runtime/pids/*.json   # safe to delete
```

### 14. JSONL State Corruption

**Symptom:** Task server fails to start with JSON parse error.

Delete the corrupted last line(s). For production, use the PostgreSQL backend.

---

## Exit Codes

| Code | Meaning | Likely Cause |
|------|---------|-------------|
| 0 | Success | Normal completion |
| 1 | General error | CLI error, bad config |
| 124 | Timeout | Watchdog killed agent |
| 126 | Permission denied | Binary not executable |
| 137 | SIGKILL (OOM) | Kernel OOM killer |
| -2 | SIGINT | User Ctrl+C |
| -15 | SIGTERM | Graceful shutdown |

---

## Log Locations

| File | Purpose |
|------|---------|
| `.sdd/runtime/<session>.log` | Per-agent stdout/stderr |
| `.sdd/runtime/pids/<session>.json` | PID metadata for `bernstein ps` |
| `.sdd/backlog.jsonl` | Persistent task backlog |
| `.sdd/runtime/cost_report.json` | Run cost tracking |
| `.sdd/runtime/access.jsonl` | HTTP request log (grows unbounded) |

---

## FAQ

**Q: Can I run Bernstein without any installed agents?**
A: No. At least one CLI agent must be installed and authenticated. Run `bernstein demo` for a guided setup.

**Q: Why do agents exit immediately?**
A: Most common cause is a missing API key. Check `bernstein doctor` and agent logs.

**Q: How do I reduce cost?**
A: Set `--budget`, use cheaper models for simple tasks via `role_model_policy`, enable `batch_eligible` for non-urgent work.

**Q: Can I use local models only?**
A: Yes. Set `model_policy.allowed_providers: [ollama]` to use only local models with zero cloud API calls.

**Q: What happens if an agent crashes?**
A: The heartbeat monitor detects it, partial work is saved, and the task is requeued for another agent.
