# Roles

Bernstein uses specialist roles to assign the right model, effort level, and system prompt to each task. Each role has a template in `templates/roles/` that defines the agent's behavior and expertise.

---

## Role Configuration

| Role | Default Model | Default Effort | Tasks/Session | Use Case |
|------|--------------|----------------|---------------|----------|
| `manager` | opus | max | 3 | Goal decomposition, task planning, review |
| `vp` | opus | max | 2 | Strategic oversight, cross-team coordination |
| `architect` | opus | max | 2 | System design, API contracts, technical decisions |
| `security` | opus | max | 2 | Security audits, vulnerability analysis, auth |
| `visionary` | opus | max | 1 | Long-term technical vision, architectural direction |
| `analyst` | opus | max | 1 | Codebase analysis, impact assessment, metrics |
| `backend` | sonnet | high | 3 | Server-side code, APIs, databases, business logic |
| `frontend` | sonnet | high | 3 | UI components, client-side code, styling |
| `qa` | sonnet | high | 3 | Test writing, test infrastructure, coverage |
| `reviewer` | sonnet | high | 3 | Code review, quality assessment |
| `docs` | sonnet | high | 3 | Documentation, API docs, guides |
| `devops` | sonnet | high | 3 | CI/CD, infrastructure, deployment |
| `ml-engineer` | sonnet | high | 3 | ML pipelines, model integration, data processing |
| `prompt-engineer` | sonnet | high | 3 | Prompt design, template optimization |
| `retrieval` | sonnet | high | 3 | Search, indexing, RAG pipelines |
| `resolver` | sonnet | high | 1 | Conflict resolution, merge handling |
| `ci-fixer` | sonnet | medium | 3 | CI failure diagnosis and automated fixes |

---

## Role Assignment

Roles are assigned in three ways:

### 1. Explicit in task definition

```yaml
tasks:
  - title: "Implement auth middleware"
    role: backend
  - title: "Write integration tests"
    role: qa
  - title: "Update API documentation"
    role: docs
```

### 2. Manager decomposition

When you provide an inline goal (`-g`), the manager agent decomposes it into tasks and assigns roles based on the task description.

### 3. Per-role model policy

Override default models per role in `bernstein.yaml`:

```yaml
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
```

---

## Model Tiers

Roles are grouped by the complexity of work they perform:

### Tier 1: Strategic (opus, max effort)

These roles handle tasks that require broad context understanding, architectural decisions, or security analysis. They use the most capable models with maximum effort.

- `manager` — Decomposes goals into concrete tasks
- `vp` — Cross-team coordination and strategic oversight
- `architect` — System design and API contracts
- `security` — Vulnerability analysis and security hardening
- `visionary` — Long-term technical direction
- `analyst` — Codebase-wide impact analysis

### Tier 2: Implementation (sonnet, high effort)

These roles handle focused implementation work. They use capable but cost-efficient models.

- `backend`, `frontend` — Core feature implementation
- `qa` — Test writing and coverage
- `reviewer` — Code quality assessment
- `docs` — Documentation
- `devops` — Infrastructure and CI/CD
- `ml-engineer` — ML pipelines
- `prompt-engineer` — Prompt optimization
- `retrieval` — Search and RAG

### Tier 3: Automated (sonnet, medium effort)

These roles handle repetitive, well-scoped tasks.

- `ci-fixer` — Automated CI failure diagnosis
- `resolver` — Merge conflict resolution

---

## Role Prompts

Each role has a system prompt template in `templates/roles/<role>/`. The template defines:

- What the agent is responsible for
- What tools and patterns it should use
- What it should NOT do (scope boundaries)
- How to verify its own work

The spawner injects the role prompt alongside the task description when launching an agent.

---

## Custom Roles

To create a custom role:

1. Create a directory under `templates/roles/your-role/`
2. Add a `config.yaml`:

```yaml
default_model: sonnet
default_effort: high
max_tasks_per_session: 3
```

3. Add a system prompt file (the role template)

4. Reference it in tasks:

```yaml
tasks:
  - title: "Custom task"
    role: your-role
```

---

## Tasks Per Session

The `max_tasks_per_session` setting controls how many tasks an agent handles before exiting. This prevents context degradation:

- **1 task/session** — For roles that need maximum focus (visionary, analyst, resolver)
- **2 tasks/session** — For complex roles (security, architect, vp)
- **3 tasks/session** — For implementation roles (backend, frontend, qa, docs, etc.)

Agents are short-lived by design. After completing their batch, they exit. Fresh agents are spawned for the next batch.
