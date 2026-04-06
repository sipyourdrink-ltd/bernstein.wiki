# Configuration

Bernstein configuration comes from three sources, evaluated in this order:

1. **`bernstein.yaml`** — project seed/run config (portable, committed to git)
2. **`.sdd/config.yaml`** — workspace runtime defaults (created by `bernstein init`)
3. **Environment variables** (`BERNSTEIN_*`) — for CI and automation overrides

---

## Project Config: `bernstein.yaml`

The main runtime input file. Located in your project root.

### Minimal example

```yaml
goal: "Implement API auth and integration tests"

tasks:
  - title: "Add auth middleware"
    role: backend
    priority: 1
    scope: medium
    complexity: medium
```

### Full reference

```yaml
# Goal — what you want Bernstein to accomplish
goal: "Build a REST API with JWT auth and tests"

# Tasks — pre-defined task list (skips manager decomposition)
tasks:
  - title: "Implement auth middleware"
    role: backend
    priority: 1          # 1=critical, 2=normal, 3=nice-to-have
    scope: medium        # small, medium, large
    complexity: medium   # low, medium, high
    depends_on: []       # task IDs this depends on

# Model routing policy — per-role model selection
role_model_policy:
  backend:
    provider: claude_standard
    model: sonnet
    effort: high
  security:
    provider: claude_standard
    model: opus
    effort: max
  docs:
    provider: claude_standard
    model: haiku
    effort: medium

# Storage backend
storage:
  backend: memory        # memory (default), postgres, redis
  database_url: postgresql://user:pass@localhost/bernstein
  redis_url: redis://localhost:6379

# Authentication
auth:
  enabled: true
  method: "jwt"          # jwt | oidc | bearer
  jwt_secret: "${BERNSTEIN_JWT_SECRET}"
  token_expiry_s: 3600

# Model policy — CISO-level provider constraints
model_policy:
  allowed_providers: [anthropic, ollama]   # only these providers
  denied_providers: [openai]               # never these providers
  prefer: anthropic                        # preferred when available

# Notifications
notify:
  webhook_url: "https://hooks.slack.com/..."
  email: "team@example.com"

# Network
network:
  allowed_ips:
    - "10.0.0.0/8"
    - "172.16.0.0/12"

# Multi-repo workspace
workspace:
  repos:
    - name: backend
      path: ./services/backend
    - name: frontend
      path: ./services/frontend

# Runtime bridges
bridges:
  openclaw:
    enabled: true
    url: wss://gateway.openclaw.ai/ws
    api_key: ${OPENCLAW_API_KEY}
    agent_id: bernstein-shared-workspace
    workspace_mode: shared_workspace
    fallback_to_local: true
```

---

## Workspace Defaults: `.sdd/config.yaml`

Created by `bernstein init`. Contains local runtime settings:

- Server port
- Max workers/agents
- Default model/effort

This file is local runtime state; `bernstein.yaml` remains the portable project config.

---

## Environment Variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `BERNSTEIN_SERVER_HOST` | Server bind address | `127.0.0.1` |
| `BERNSTEIN_SERVER_PORT` | Server port | `8052` |
| `BERNSTEIN_STORAGE_BACKEND` | Storage backend | `memory` |
| `BERNSTEIN_DATABASE_URL` | PostgreSQL DSN | — |
| `BERNSTEIN_REDIS_URL` | Redis URL for distributed locking | — |
| `BERNSTEIN_AUTH_TOKEN` | Shared secret for inter-node auth | — |
| `BERNSTEIN_SKIP_GATES` | Skip selected quality gates | — |
| `BERNSTEIN_SKIP_GATE_REASON` | Audit reason when gates are skipped | — |
| `BERNSTEIN_WORKFLOW` | Workflow mode override | — |
| `BERNSTEIN_ROUTING` | Routing policy override | — |
| `BERNSTEIN_COMPLIANCE` | Compliance preset override | — |
| `BERNSTEIN_QUIET` | Quiet mode (reduced output) | `false` |
| `BERNSTEIN_AUDIT` | Enable extra audit behavior | `false` |

### Provider API keys

| Variable | Required for |
|----------|-------------|
| `ANTHROPIC_API_KEY` | Claude Code, Aider |
| `OPENAI_API_KEY` | Codex CLI, Aider |
| `GOOGLE_API_KEY` | Gemini CLI |
| `GEMINI_API_KEY` | Gemini CLI (alternative) |
| `OPENROUTER_API_KEY` | OpenRouter aggregator |
| `SRC_ACCESS_TOKEN` | Cody (Sourcegraph) |
| `KILO_API_KEY` | Kilo |
| `KIRO_API_KEY` | Kiro |
| `TABBY_SERVER_URL` | Tabby |

---

## Storage Backends

| Backend | Config | Use case |
|---------|--------|----------|
| `memory` | Default, JSONL persistence | Single-node, development |
| `postgres` | `database_url` required | Production, crash recovery |
| `redis` | Both `database_url` and `redis_url` | Multi-node, distributed locking |

```yaml
storage:
  backend: redis
  database_url: postgresql://user:pass@localhost/bernstein
  redis_url: redis://localhost:6379
```

Validate connectivity:

```bash
bernstein doctor
```

---

## Model Routing Policy

Control which providers Bernstein can use at the CISO level:

```yaml
model_policy:
  # Allow-list mode: ONLY these providers
  allowed_providers: [anthropic, ollama]

  # Deny-list mode: everything EXCEPT these
  denied_providers: [openai, cohere]

  # Preferred provider (must be allowed)
  prefer: anthropic
```

Policy is evaluated **before** any routing decision. Denied providers are never offered to the router.

Validate with:

```bash
bernstein config validate
```

---

## Always-Allow Rules

Short-circuit approval prompts for known-safe tool invocations:

```yaml
# .bernstein/always_allow.yaml
- id: safe-grep-src
  tool: grep
  input_pattern: "src/.*"
  input_field: path
  content_patterns:
    - "--include=*.py"
  description: "Recursive Python grep on src/ only"
```

Precedence: `IMMUNE/SAFETY > ALWAYS-ALLOW > DENY > ASK > ALLOW`

---

## Telemetry

- Prometheus metrics: `GET /metrics` on the task server
- OTLP endpoint configurable via telemetry settings
- Grafana dashboards available in `deploy/grafana/`

---

## Tips

- Use `bernstein config-path` to find where config files are loaded from
- Use `bernstein init-wizard` for interactive project setup
- Use `bernstein doctor` to validate the full configuration stack
- Prefer `bernstein.yaml` for portable settings, `.sdd/config.yaml` for local overrides
