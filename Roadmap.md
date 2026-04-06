# Roadmap

> 682 planned improvements across 18 categories

| Category | P0 | P1 | P2 | P3 | Total |
|----------|----|----|----|----|-------|
| Agent Management | 7 | 10 | 5 | 0 | 22 |
| Configuration | 5 | 8 | 5 | 0 | 18 |
| Claude Code Integration | 5 | 10 | 5 | 0 | 20 |
| CLI | 3 | 10 | 7 | 0 | 20 |
| Cost Tracking | 3 | 9 | 5 | 0 | 17 |
| Documentation | 3 | 8 | 6 | 0 | 17 |
| Enterprise | 5 | 9 | 6 | 0 | 20 |
| Events | 0 | 0 | 0 | 0 | 1 |
| Gh | 0 | 0 | 9 | 0 | 181 |
| Hooks & Events | 3 | 9 | 5 | 0 | 17 |
| MCP Protocol | 4 | 9 | 5 | 0 | 18 |
| Orchestrator | 8 | 10 | 5 | 0 | 23 |
| Roadmap Features | 20 | 52 | 88 | 40 | 200 |
| Security | 8 | 9 | 5 | 0 | 22 |
| Task Management | 5 | 9 | 5 | 0 | 19 |
| Testing | 8 | 10 | 7 | 0 | 25 |
| Terminal UI | 3 | 10 | 7 | 0 | 20 |
| Web Dashboard | 5 | 10 | 7 | 0 | 22 |

## Agent Management (22 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Categorize all spawn failures into actionable failure types | P0 | medium | medium |
| 2 | Validate worktree isolation after creation (file leakage check) | P0 | medium | medium |
| 3 | Add prompt size pre-check before spawning agent | P0 | medium | medium |
| 4 | Implement model fallback chain for all error types (not just 529) | P0 | medium | medium |
| 5 | Validate MCP server startup before agent spawn | P0 | medium | medium |
| 6 | Fix zombie agent process cleanup on abnormal orchestrator exit | P0 | medium | medium |
| 7 | Add agent spawn rate limiting to prevent provider throttling | P0 | small | low |
| 8 | Implement agent warm pool for fast re-spawning | P1 | large | high |
| 9 | Add per-adapter health monitoring and automatic disabling | P1 | medium | medium |
| 10 | Implement agent output normalization across all adapters | P1 | large | high |
| 11 | Add adapter conformance test suite that runs against real binaries | P1 | large | high |
| 12 | Implement agent context inheritance for subtask agents | P1 | medium | medium |
| 13 | Add agent process resource limits (CPU, memory, disk I/O) | P1 | medium | medium |
| 14 | Implement staggered agent shutdown during drain mode | P1 | small | low |
| 15 | Add adapter auto-detection based on installed CLI tools | P1 | small | low |
| 16 | Implement agent session continuity across retries | P1 | large | high |
| 17 | Add spawn dry-run mode that validates everything except actual process creation | P1 | medium | medium |
| 18 | Implement agent performance profiling (spawn time, token rate, completion time) | P2 | medium | medium |
| 19 | Add agent skill badges visible in status display | P2 | small | low |
| 20 | Implement adapter plugin SDK for third-party agent integration | P2 | large | high |
| 21 | Add agent utilization dashboard showing active vs idle time per session | P2 | medium | medium |
| 22 | Implement speculative agent pre-spawning based on task graph look-ahead | P2 | large | high |

## Configuration (18 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Implement JSON Schema validation for bernstein.yaml | P0 | medium | medium |
| 2 | Add cross-field validation for conflicting settings | P0 | medium | medium |
| 3 | Implement secure environment variable expansion in config | P0 | small | low |
| 4 | Add config migration between major versions | P0 | medium | medium |
| 5 | Validate all file paths in config exist before run starts | P0 | small | low |
| 6 | Implement hot-reload for runtime configuration changes | P1 | large | high |
| 7 | Add multi-scope configuration (project, user, workspace, env) | P1 | medium | medium |
| 8 | Implement config templates for common use cases | P1 | small | low |
| 9 | Add config diff command for comparing current vs default | P1 | small | low |
| 10 | Implement config validation for adapter-specific settings | P1 | medium | medium |
| 11 | Add config import/export for team sharing | P1 | small | low |
| 12 | Implement config override via CLI flags for all key settings | P1 | medium | medium |
| 13 | Add config lint command for best practice suggestions | P1 | medium | medium |
| 14 | Implement config profiles for switching between environments | P2 | medium | medium |
| 15 | Add config schema auto-completion for IDE integration | P2 | small | low |
| 16 | Implement config dependency resolution (A requires B) | P2 | medium | medium |
| 17 | Add config change history tracking | P2 | small | low |
| 18 | Implement config encryption for sensitive fields | P2 | medium | medium |

## Claude Code Integration (20 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Adopt ToolUseContext for tracking which tools each agent uses | P0 | large | high |
| 2 | Implement CLAUDE.md auto-injection per worktree | P0 | medium | medium |
| 3 | Parse Claude Code streaming events for real-time progress tracking | P0 | large | high |
| 4 | Implement context inheritance for Claude Code subagents | P0 | medium | medium |
| 5 | Add proper Claude Code exit code interpretation | P0 | small | low |
| 6 | Implement prompt caching optimization based on shared context analysis | P1 | large | high |
| 7 | Add Claude Code message normalization for consistent log parsing | P1 | medium | medium |
| 8 | Implement Claude Code model-specific prompt optimization | P1 | medium | medium |
| 9 | Add Claude Code /compact command trigger based on context usage | P1 | medium | medium |
| 10 | Implement Claude Code permission profile injection | P1 | medium | medium |
| 11 | Add Claude Code cost tracking via usage API | P1 | medium | medium |
| 12 | Implement Claude Code session resume for interrupted agents | P1 | large | high |
| 13 | Add Claude Code tool result injection for quality gate results | P1 | medium | medium |
| 14 | Implement Claude Code max_turns coordination with task timeouts | P1 | small | low |
| 15 | Add Claude Code agent.json card parsing for capability discovery | P1 | small | low |
| 16 | Implement Claude Code batch API integration for non-urgent tasks | P2 | large | high |
| 17 | Add Claude Code custom tool injection per task | P2 | medium | medium |
| 18 | Implement Claude Code multi-model conversation routing | P2 | large | high |
| 19 | Add Claude Code conversation export for post-mortem analysis | P2 | small | low |
| 20 | Implement Claude Code telemetry correlation (link Bernstein traces to Claude traces) | P2 | medium | medium |

## CLI (20 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Add actionable next-step suggestions to all error messages | P0 | medium | medium |
| 2 | Fix inconsistent exit codes across all commands | P0 | small | low |
| 3 | Implement --output json for all commands | P0 | medium | medium |
| 4 | Implement shell completions for bash, zsh, and fish | P1 | medium | medium |
| 5 | Add --verbose and --quiet flags to all commands | P1 | medium | medium |
| 6 | Implement bernstein doctor with comprehensive health checks | P1 | medium | medium |
| 7 | Add --dry-run expansion to show exactly what would happen | P1 | medium | medium |
| 8 | Implement bernstein explain <command> for detailed help | P1 | small | low |
| 9 | Add config path display to help debug configuration issues | P1 | small | low |
| 10 | Implement bernstein replay with filtering and search | P1 | medium | medium |
| 11 | Add bernstein diff with rich formatting | P1 | small | low |
| 12 | Implement bernstein init with interactive wizard | P1 | medium | medium |
| 13 | Add command aliases and shortcuts | P1 | small | low |
| 14 | Implement bernstein upgrade with changelog display | P2 | small | low |
| 15 | Add bernstein benchmark compare with visual charts | P2 | medium | medium |
| 16 | Implement bernstein cost estimate with pre-run projections | P2 | medium | medium |
| 17 | Add CLI history tracking and undo suggestions | P2 | medium | medium |
| 18 | Implement bernstein quickstart per-language templates | P2 | medium | medium |
| 19 | Add bernstein tips with contextual suggestions | P2 | small | low |
| 20 | Implement bernstein export for full run archive | P2 | medium | medium |

## Cost Tracking (17 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Fix budget enforcement race condition between concurrent spawns | P0 | medium | medium |
| 2 | Implement per-model token breakdown in cost reports | P0 | medium | medium |
| 3 | Add real-time cost tracking visible during run | P0 | medium | medium |
| 4 | Implement cost estimation before turn (pre-spawn projection) | P1 | medium | medium |
| 5 | Add budget enforcement actions (pause, downgrade model, abort) | P1 | medium | medium |
| 6 | Implement cache token tracking for prompt caching savings | P1 | medium | medium |
| 7 | Add cost hooks for external notification (Slack, email, webhook) | P1 | small | low |
| 8 | Implement per-agent cost attribution and leaderboard | P1 | medium | medium |
| 9 | Add historical cost comparison across runs | P1 | medium | medium |
| 10 | Implement cost forecasting based on plan complexity | P1 | large | high |
| 11 | Add cost anomaly root cause analysis | P1 | medium | medium |
| 12 | Implement model cost comparison recommender | P1 | medium | medium |
| 13 | Add cost allocation tags for department/project billing | P2 | medium | medium |
| 14 | Implement cost optimization autopilot | P2 | large | high |
| 15 | Add cost visualization in web dashboard | P2 | medium | medium |
| 16 | Implement cost-aware task scheduling | P2 | large | high |
| 17 | Add multi-currency cost display support | P2 | small | low |

## Documentation (17 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Write comprehensive troubleshooting guide for top 20 failure modes | P0 | large | high |
| 2 | Create state machine diagrams for task and agent lifecycles | P0 | medium | medium |
| 3 | Write adapter selection guide with comparison matrix | P0 | medium | medium |
| 4 | Generate OpenAPI reference documentation from spec | P1 | medium | medium |
| 5 | Write performance tuning guide | P1 | medium | medium |
| 6 | Write deployment guide for common environments | P1 | large | high |
| 7 | Write cost optimization guide | P1 | medium | medium |
| 8 | Write hook system developer guide with examples | P1 | medium | medium |
| 9 | Write security hardening guide | P1 | medium | medium |
| 10 | Create interactive quickstart tutorial | P1 | large | high |
| 11 | Write migration guides from competing tools (CrewAI, LangGraph) | P1 | medium | medium |
| 12 | Write architecture decision records (ADRs) for key decisions | P2 | medium | medium |
| 13 | Create video tutorials for key workflows | P2 | large | high |
| 14 | Write cost formula documentation with worked examples | P2 | small | low |
| 15 | Add runbook templates for operational scenarios | P2 | medium | medium |
| 16 | Write plugin development guide with example plugin | P2 | medium | medium |
| 17 | Create a glossary of Bernstein-specific terms | P2 | small | low |

## Enterprise (20 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Implement multi-tenant task isolation in shared server deployments | P0 | large | high |
| 2 | Harden cluster node registration against impersonation | P0 | medium | medium |
| 3 | Implement audit log integrity verification on startup | P0 | medium | medium |
| 4 | Add compliance reporting for SOC 2 evidence collection | P0 | large | high |
| 5 | Implement SLA monitoring with breach alerting | P0 | medium | medium |
| 6 | Implement SSO/OIDC authentication for web dashboard and API | P1 | large | high |
| 7 | Add cluster mode task stealing for load balancing | P1 | large | high |
| 8 | Implement per-tenant rate limiting and quota enforcement | P1 | medium | medium |
| 9 | Add data residency controls for compliance | P1 | medium | medium |
| 10 | Implement disaster recovery with cross-region replication | P1 | large | high |
| 11 | Add IP allowlisting enforcement for API access | P1 | small | low |
| 12 | Implement audit log export to external SIEM systems | P1 | medium | medium |
| 13 | Add cluster auto-scaling based on task queue depth | P1 | large | high |
| 14 | Implement enterprise license management | P1 | medium | medium |
| 15 | Add team collaboration features (shared plans, run sharing) | P2 | large | high |
| 16 | Implement organizational policy templates | P2 | medium | medium |
| 17 | Add usage analytics dashboard for org administrators | P2 | large | high |
| 18 | Implement federated authentication for cross-org collaboration | P2 | large | high |
| 19 | Add compliance dashboard with control status tracking | P2 | large | high |
| 20 | Implement blue-green deployment support for zero-downtime upgrades | P2 | large | high |

## Events (1 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Event-sourced task transitions (CQRS) | P4 | large | high |

## Gh (181 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | [GH#492] Implement layered permission decision graph with audit trail | P2 | medium | medium |
| 2 | [GH#493] Add auto-mode classifier that adjusts permission strictness based on context | P2 | medium | medium |
| 3 | [GH#494] Implement permission hooks for external policy engines | P2 | medium | medium |
| 4 | [GH#495] Add sandbox escape detection for containerized agents | P2 | medium | medium |
| 5 | [GH#496] Implement API key rotation support for long-running orchestrations | P2 | medium | medium |
| 6 | [GH#497] Add network isolation validation for sandboxed agents | P2 | medium | medium |
| 7 | [GH#498] Implement command allowlist per task scope | P2 | medium | medium |
| 8 | [GH#499] Add differential privacy to telemetry exports | P2 | medium | medium |
| 9 | [GH#500] Implement sensitive file detection and handling (certificates, keys, configs) | P2 | medium | medium |
| 10 | [GH#354] Add Claude Code cost tracking via usage API | P4 | medium | medium |
| 11 | [GH#355] Interactive plan builder with real-time validation and preview | P4 | medium | medium |
| 12 | [GH#356] Implement Claude Code session resume for interrupted agents | P4 | medium | medium |
| 13 | [GH#357] Agent replay debugger that steps through agent decisions post-mortem | P4 | medium | medium |
| 14 | [GH#358] Add Claude Code tool result injection for quality gate results | P4 | medium | medium |
| 15 | [GH#359] Git lock contention resolver for concurrent worktree operations | P4 | medium | medium |
| 16 | [GH#360] Implement Claude Code max_turns coordination with task timeouts | P4 | medium | medium |
| 17 | [GH#361] Filesystem inode/disk exhaustion detection and preemptive response | P4 | medium | medium |
| 18 | [GH#362] Implement agent warm pool for fast re-spawning | P4 | medium | medium |
| 19 | [GH#363] Add Claude Code agent.json card parsing for capability discovery | P4 | medium | medium |
| 20 | [GH#364] Network partition detector with split-brain prevention for cluster mode | P4 | medium | medium |
| 21 | [GH#365] Add per-adapter health monitoring and automatic disabling | P4 | medium | medium |
| 22 | [GH#366] Implement shell completions for bash, zsh, and fish | P4 | medium | medium |
| 23 | [GH#367] Contextual bandit router that learns optimal model selection per task type | P4 | medium | medium |
| 24 | [GH#368] Implement agent output normalization across all adapters | P4 | medium | medium |
| 25 | [GH#369] Add --verbose and --quiet flags to all commands | P4 | medium | medium |
| 26 | [GH#370] Task difficulty estimator using code complexity metrics | P4 | medium | medium |
| 27 | [GH#371] Add adapter conformance test suite that runs against real binaries | P4 | medium | medium |
| 28 | [GH#372] Implement bernstein doctor with comprehensive health checks | P4 | medium | medium |
| 29 | [GH#373] VS Code extension with plan editing, run management, and live agent view | P4 | medium | medium |
| 30 | [GH#374] Add --dry-run expansion to show exactly what would happen | P4 | medium | medium |
| 31 | [GH#375] Implement agent context inheritance for subtask agents | P4 | medium | medium |
| 32 | [GH#376] GitHub Actions reusable workflow for Bernstein-powered CI | P4 | medium | medium |
| 33 | [GH#377] Implement bernstein explain <command> for detailed help | P4 | medium | medium |
| 34 | [GH#378] Add agent process resource limits (CPU, memory, disk I/O) | P4 | medium | medium |
| 35 | [GH#379] Event sourcing architecture for task state with full replay capability | P4 | medium | medium |
| 36 | [GH#380] Add config path display to help debug configuration issues | P4 | medium | medium |
| 37 | [GH#381] Implement staggered agent shutdown during drain mode | P4 | medium | medium |
| 38 | [GH#382] API gateway with request routing, throttling, and protocol translation | P4 | medium | medium |
| 39 | [GH#383] Implement bernstein replay with filtering and search | P4 | medium | medium |
| 40 | [GH#384] Add adapter auto-detection based on installed CLI tools | P4 | medium | medium |
| 41 | [GH#385] Zero-trust agent authentication where every agent proves identity per request | P4 | medium | medium |
| 42 | [GH#386] Add bernstein diff with rich formatting | P4 | medium | medium |
| 43 | [GH#387] Implement agent session continuity across retries | P4 | medium | medium |
| 44 | [GH#388] Automated SBOM generation for every agent-produced artifact | P4 | medium | medium |
| 45 | [GH#389] Implement bernstein init with interactive wizard | P4 | medium | medium |
| 46 | [GH#390] Add spawn dry-run mode that validates everything except actual process creation | P4 | medium | medium |
| 47 | [GH#391] Add command aliases and shortcuts | P4 | medium | medium |
| 48 | [GH#392] Orchestration flamegraph showing time distribution across all agents and phases | P4 | medium | medium |
| 49 | [GH#393] Generate OpenAPI reference documentation from spec | P4 | medium | medium |
| 50 | [GH#394] Implement cost estimation before turn (pre-spawn projection) | P4 | medium | medium |
| 51 | [GH#395] Multi-agent consensus verification where N agents independently verify each other's work | P4 | medium | medium |
| 52 | [GH#396] Write performance tuning guide | P4 | medium | medium |
| 53 | [GH#397] Add budget enforcement actions (pause, downgrade model, abort) | P4 | medium | medium |
| 54 | [GH#398] Semantic diff analysis that verifies behavior preservation after refactoring | P4 | medium | medium |
| 55 | [GH#399] Write deployment guide for common environments | P4 | medium | medium |
| 56 | [GH#400] Implement cache token tracking for prompt caching savings | P4 | medium | medium |
| 57 | [GH#401] Model-agnostic routing layer that treats all providers as interchangeable backends | P4 | medium | medium |
| 58 | [GH#402] Write cost optimization guide | P4 | medium | medium |
| 59 | [GH#403] Add cost hooks for external notification (Slack, email, webhook) | P4 | medium | medium |
| 60 | [GH#404] Harden Bash command pattern matching against evasion | P4 | medium | medium |
| 61 | [GH#405] Write hook system developer guide with examples | P4 | medium | medium |
| 62 | [GH#406] Implement path traversal hardening for all file operations | P4 | medium | medium |
| 63 | [GH#407] Implement per-agent cost attribution and leaderboard | P4 | medium | medium |
| 64 | [GH#408] Write security hardening guide | P4 | medium | medium |
| 65 | [GH#409] Add permission denial tracking and alerting | P4 | medium | medium |
| 66 | [GH#410] Add historical cost comparison across runs | P4 | medium | medium |
| 67 | [GH#411] Create interactive quickstart tutorial | P4 | medium | medium |
| 68 | [GH#412] Prevent prompt injection via task descriptions | P4 | medium | medium |
| 69 | [GH#413] Implement cost forecasting based on plan complexity | P4 | medium | medium |
| 70 | [GH#414] Write migration guides from competing tools (CrewAI, LangGraph) | P4 | medium | medium |
| 71 | [GH#415] Harden the auth middleware to prevent token replay attacks | P4 | medium | medium |
| 72 | [GH#416] Add cost anomaly root cause analysis | P4 | medium | medium |
| 73 | [GH#417] Extract orchestrator.py into focused sub-modules (run loop, config, nudges) | P4 | medium | medium |
| 74 | [GH#418] Add secret scanning to agent output before merge | P4 | medium | medium |
| 75 | [GH#419] Implement model cost comparison recommender | P4 | medium | medium |
| 76 | [GH#420] Add tick duration budget with automatic skip of non-critical work | P4 | medium | medium |
| 77 | [GH#421] Implement SSO/OIDC authentication for web dashboard and API | P4 | medium | medium |
| 78 | [GH#422] Implement file permission enforcement at the git hook level | P4 | medium | medium |
| 79 | [GH#423] Implement graceful degradation when memory guard triggers | P4 | medium | medium |
| 80 | [GH#424] Add cluster mode task stealing for load balancing | P4 | medium | medium |
| 81 | [GH#425] Add RBAC for API endpoints (admin, operator, viewer roles) | P4 | medium | medium |
| 82 | [GH#426] Add orchestrator health score combining all subsystem signals | P4 | medium | medium |
| 83 | [GH#427] Add idempotency tokens to all task state transitions | P4 | medium | medium |
| 84 | [GH#428] Implement per-tenant rate limiting and quota enforcement | P4 | medium | medium |
| 85 | [GH#429] Implement configurable tick interval with adaptive scaling | P4 | medium | medium |
| 86 | [GH#430] Implement WAITING_FOR_SUBTASKS timeout with automatic escalation | P4 | medium | medium |
| 87 | [GH#431] Add data residency controls for compliance | P4 | medium | medium |
| 88 | [GH#432] Add structured telemetry spans for every tick phase | P4 | medium | medium |
| 89 | [GH#433] Validate file ownership before allowing task claim | P4 | medium | medium |
| 90 | [GH#434] Implement disaster recovery with cross-region replication | P4 | medium | medium |
| 91 | [GH#435] Implement orchestrator self-test on startup | P4 | medium | medium |
| 92 | [GH#436] Add transition guard that prevents claimed->done without completion data | P4 | medium | medium |
| 93 | [GH#437] Add IP allowlisting enforcement for API access | P4 | medium | medium |
| 94 | [GH#438] Add per-tick metrics counters (tasks_spawned, tasks_completed, errors) | P4 | medium | medium |
| 95 | [GH#439] Prevent orphaned subtasks when parent task is cancelled | P4 | medium | medium |
| 96 | [GH#440] Implement audit log export to external SIEM systems | P4 | medium | medium |
| 97 | [GH#441] Implement deterministic shutdown ordering (agents before server) | P4 | medium | medium |
| 98 | [GH#442] Add integration tests for the full spawn-execute-verify pipeline | P4 | medium | medium |
| 99 | [GH#443] Add cluster auto-scaling based on task queue depth | P4 | medium | medium |
| 100 | [GH#444] Add dead letter queue for permanently failed tasks | P4 | medium | medium |
| 101 | [GH#445] Implement enterprise license management | P4 | medium | medium |
| 102 | [GH#446] Add state machine transition tests for all edge cases | P4 | medium | medium |
| 103 | [GH#447] ROI calculator CLI that estimates time/cost savings from Bernstein adoption | P4 | medium | medium |
| 104 | [GH#448] Add concurrency tests for overlapping tick processing | P4 | medium | medium |
| 105 | [GH#449] Implement async hook registry with concurrent execution | P4 | medium | medium |
| 106 | [GH#451] Add exec handler type (run shell command on hook event) | P4 | medium | medium |
| 107 | [GH#452] Add timeout behavior tests for all blocking operations | P4 | medium | medium |
| 108 | [GH#453] Add copy-to-clipboard support for task IDs, agent logs, and error messages | P4 | medium | medium |
| 109 | [GH#454] Orchestrator federation protocol for cross-instance task delegation | P4 | medium | medium |
| 110 | [GH#455] Implement TUI split-pane view (tasks + live agent log) | P4 | medium | medium |
| 111 | [GH#456] Hot-swappable adapter loading without orchestrator restart | P4 | medium | medium |
| 112 | [GH#457] Add TUI notification toast for important events | P4 | medium | medium |
| 113 | [GH#458] Immutable audit trail with cryptographic attestation (Sigstore/Rekor) | P4 | medium | medium |
| 114 | [GH#459] Implement task progress bar with completion percentage | P4 | medium | medium |
| 115 | [GH#460] HIPAA compliance mode with PHI detection and data handling controls | P4 | medium | medium |
| 116 | [GH#461] Add TUI dark/light theme support | P4 | medium | medium |
| 117 | [GH#462] Agent behavior anomaly detection for compromised agent sessions | P4 | medium | medium |
| 118 | [GH#463] Implement TUI command palette (fuzzy search for all actions) | P4 | medium | medium |
| 119 | [GH#464] Pen testing harness for Bernstein's attack surface | P4 | medium | medium |
| 120 | [GH#465] Add TUI accessibility mode (screen reader friendly output) | P4 | medium | medium |
| 121 | [GH#466] EU AI Act compliance module with risk classification and documentation | P4 | medium | medium |
| 122 | [GH#467] Implement real-time WebSocket frontend for live dashboard updates | P4 | medium | medium |
| 123 | [GH#468] Runtime secrets vault integration with just-in-time credential injection | P4 | medium | medium |
| 124 | [GH#469] Add API versioning (/api/v1/) to protect against breaking changes | P4 | medium | medium |
| 125 | [GH#470] Cost intelligence dashboard with spend attribution down to individual LLM calls | P4 | medium | medium |
| 126 | [GH#471] Implement data export endpoints (JSON, CSV) for all resources | P4 | medium | medium |
| 127 | [GH#472] Agent decision tree visualization showing why each tool call was made | P4 | medium | medium |
| 128 | [GH#473] Add Grafana dashboard YAML generator | P4 | medium | medium |
| 129 | [GH#474] Real-time anomaly alerting for orchestration metrics | P4 | medium | medium |
| 130 | [GH#475] Implement API request/response logging for debugging | P4 | medium | medium |
| 131 | [GH#476] Multi-run comparison dashboard for A/B testing orchestration strategies | P4 | medium | medium |
| 132 | [GH#477] Add paginated task list API with sorting and filtering | P4 | medium | medium |
| 133 | [GH#478] Implement dashboard task detail view with live log streaming | P4 | medium | medium |
| 134 | [GH#479] Token waste analyzer that identifies unnecessary context and redundant tool calls | P4 | medium | medium |
| 135 | [GH#480] Add API health endpoint with dependency status | P4 | medium | medium |
| 136 | [GH#481] Automated integration test generation for agent-produced code changes | P4 | medium | medium |
| 137 | [GH#482] Implement webhook signature verification for incoming requests | P4 | medium | medium |
| 138 | [GH#483] Code review scoring rubric with per-dimension feedback (style, correctness, performance, security) | P4 | medium | medium |
| 139 | [GH#484] Add API client SDK generation from OpenAPI spec | P4 | medium | medium |
| 140 | [GH#485] Dependency impact analysis that prevents breaking changes | P4 | medium | medium |
| 141 | [GH#486] Agent output fingerprinting for detecting copy-paste from training data | P4 | medium | medium |
| 142 | [GH#487] Infinite context strategy for tasks that exceed any single model's context window | P4 | medium | medium |
| 143 | [GH#489] Multi-modal agent support (code + images + diagrams + architecture docs) | P4 | medium | medium |
| 144 | [GH#490] Agentic workflow compiler that compiles plans to optimized execution graphs | P4 | medium | medium |
| 145 | [GH#491] Agent memory persistence across runs (long-term project knowledge) | P4 | medium | medium |
| 146 | [GH#501] Implement property-based testing for task store operations | P4 | medium | medium |
| 147 | [GH#502] Add fuzzing for configuration parser | P4 | medium | medium |
| 148 | [GH#503] Add performance benchmarks for critical paths (tick, spawn, merge) | P4 | medium | medium |
| 149 | [GH#504] Implement test coverage thresholds per module | P4 | medium | medium |
| 150 | [GH#505] Add snapshot tests for CLI output formatting | P4 | medium | medium |
| 151 | [GH#506] Implement mock adapter for deterministic integration testing | P4 | medium | medium |
| 152 | [GH#507] Add mutation testing to measure test effectiveness | P4 | medium | medium |
| 153 | [GH#508] Add error path coverage for spawner failure modes | P4 | medium | medium |
| 154 | [GH#509] Implement cross-platform test matrix (macOS, Linux, Windows) | P4 | medium | medium |
| 155 | [GH#510] Add adapter consistency tests across all 24+ adapters | P4 | medium | medium |
| 156 | [GH#511] Add API contract tests for all HTTP endpoints | P4 | medium | medium |
| 157 | [GH#512] Implement quality gate regression tests (gates that should fail DO fail) | P4 | medium | medium |
| 158 | [GH#513] Implement test data generators for realistic task payloads | P4 | medium | medium |
| 159 | [GH#514] Add chaos test for server restart during active orchestration | P4 | medium | medium |
| 160 | [GH#515] Fix terminal resizing crash in TUI app | P4 | medium | medium |
| 161 | [GH#516] Fix TUI rendering artifacts when agent count exceeds visible rows | P4 | medium | medium |
| 162 | [GH#517] Add prompt handler type (inject additional context on hook event) | P4 | medium | medium |
| 163 | [GH#518] Add graceful TUI fallback for terminals that do not support Textual | P4 | medium | medium |
| 164 | [GH#519] Implement hook pattern matching (filter by task role, status, adapter) | P4 | medium | medium |
| 165 | [GH#520] Implement CORS configuration for web dashboard access | P4 | medium | medium |
| 166 | [GH#521] Unify Claude Code hooks and pluggy hooks into single event bus | P4 | medium | medium |
| 167 | [GH#522] Add rate limiting per API endpoint to prevent abuse | P4 | medium | medium |
| 168 | [GH#523] Add hook execution metrics (latency, success rate, error rate) | P4 | medium | medium |
| 169 | [GH#524] Fix SSE event stream memory leak on disconnected clients | P4 | medium | medium |
| 170 | [GH#525] Generate and serve OpenAPI specification from route definitions | P4 | medium | medium |
| 171 | [GH#526] Implement hook configuration in bernstein.yaml | P4 | medium | medium |
| 172 | [GH#527] Add authentication to the web dashboard | P4 | medium | medium |
| 173 | [GH#528] Add hook event replay for debugging | P4 | medium | medium |
| 174 | [GH#529] Implement hook priority ordering (high-priority hooks execute first) | P4 | medium | medium |
| 175 | [GH#530] Implement lazy MCP server discovery and on-demand startup | P4 | medium | medium |
| 176 | [GH#531] Add MCP server auth lifecycle management (token refresh, re-auth) | P4 | medium | medium |
| 177 | [GH#532] Implement MCP resource caching for frequently accessed resources | P4 | medium | medium |
| 178 | [GH#533] Add MCP elicitation handling (server-initiated prompts) | P4 | medium | medium |
| 179 | [GH#534] Implement A2A protocol federation with external orchestrators | P4 | medium | medium |
| 180 | [GH#535] Add per-task MCP server filtering (only expose relevant tools) | P4 | medium | medium |
| 181 | [GH#536] Implement MCP server metrics collection (tool call latency, error rates) | P4 | medium | medium |

## Hooks & Events (17 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Define the complete hook event taxonomy (28+ events) | P0 | medium | medium |
| 2 | Implement blocking hook support (hooks that can veto actions) | P0 | large | high |
| 3 | Add HTTP webhook handler for remote hook consumers | P0 | medium | medium |
| 4 | Implement async hook registry with concurrent execution | P1 | medium | medium |
| 5 | Add exec handler type (run shell command on hook event) | P1 | small | low |
| 6 | Add prompt handler type (inject additional context on hook event) | P1 | medium | medium |
| 7 | Implement hook pattern matching (filter by task role, status, adapter) | P1 | medium | medium |
| 8 | Unify Claude Code hooks and pluggy hooks into single event bus | P1 | large | high |
| 9 | Add hook execution metrics (latency, success rate, error rate) | P1 | small | low |
| 10 | Implement hook configuration in bernstein.yaml | P1 | medium | medium |
| 11 | Add hook event replay for debugging | P1 | medium | medium |
| 12 | Implement hook priority ordering (high-priority hooks execute first) | P1 | small | low |
| 13 | Add hook templates for common patterns (Slack notify, PagerDuty alert, Jira update) | P2 | medium | medium |
| 14 | Implement hook composition (chain multiple handlers on one event) | P2 | medium | medium |
| 15 | Add hook dry-run mode for testing configurations | P2 | small | low |
| 16 | Implement rate-limited hooks to prevent notification storms | P2 | small | low |
| 17 | Add hook event schema validation | P2 | small | low |

## MCP Protocol (18 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Implement MCP server health monitoring with auto-restart | P0 | medium | medium |
| 2 | Add MCP server configuration validation on startup | P0 | small | low |
| 3 | Implement MCP tool normalization across different server implementations | P0 | medium | medium |
| 4 | Add MCP transport abstraction (stdio, SSE, StreamableHTTP) | P0 | large | high |
| 5 | Implement lazy MCP server discovery and on-demand startup | P1 | medium | medium |
| 6 | Add MCP server auth lifecycle management (token refresh, re-auth) | P1 | medium | medium |
| 7 | Implement MCP resource caching for frequently accessed resources | P1 | medium | medium |
| 8 | Add MCP elicitation handling (server-initiated prompts) | P1 | large | high |
| 9 | Implement A2A protocol federation with external orchestrators | P1 | large | high |
| 10 | Add per-task MCP server filtering (only expose relevant tools) | P1 | medium | medium |
| 11 | Implement MCP server metrics collection (tool call latency, error rates) | P1 | medium | medium |
| 12 | Add MCP server version compatibility checking | P1 | small | low |
| 13 | Implement ACP protocol integration for IDE agent communication | P1 | large | high |
| 14 | Add MCP server marketplace with one-click installation | P2 | large | high |
| 15 | Implement MCP tool usage analytics for optimization recommendations | P2 | medium | medium |
| 16 | Add MCP server sandboxing (run in container) | P2 | large | high |
| 17 | Implement MCP protocol test suite for server validation | P2 | medium | medium |
| 18 | Add MCP tool composition (chain multiple tools into workflows) | P2 | large | high |

## Orchestrator (23 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Classify all spawner exceptions into recoverable vs fatal categories | P0 | medium | medium |
| 2 | Add circuit breaker state machine with half-open recovery probes | P0 | medium | medium |
| 3 | Implement exponential backoff with jitter for all HTTP calls to task server | P0 | small | low |
| 4 | Prevent cascading failure when task server becomes unreachable mid-run | P0 | large | high |
| 5 | Add heartbeat timeout escalation ladder (warn, signal, kill) | P0 | medium | medium |
| 6 | Guard against concurrent tick execution causing double-spawns | P0 | medium | medium |
| 7 | Implement WAL replay on crash recovery with idempotent re-execution | P0 | large | high |
| 8 | Add structured error context to all orchestrator log messages | P0 | small | low |
| 9 | Extract orchestrator.py into focused sub-modules (run loop, config, nudges) | P1 | large | high |
| 10 | Add tick duration budget with automatic skip of non-critical work | P1 | medium | medium |
| 11 | Implement graceful degradation when memory guard triggers | P1 | medium | medium |
| 12 | Add orchestrator health score combining all subsystem signals | P1 | medium | medium |
| 13 | Implement configurable tick interval with adaptive scaling | P1 | small | low |
| 14 | Add structured telemetry spans for every tick phase | P1 | medium | medium |
| 15 | Implement orchestrator self-test on startup | P1 | medium | medium |
| 16 | Add per-tick metrics counters (tasks_spawned, tasks_completed, errors) | P1 | small | low |
| 17 | Implement deterministic shutdown ordering (agents before server) | P1 | medium | medium |
| 18 | Add dead letter queue for permanently failed tasks | P1 | medium | medium |
| 19 | Implement orchestrator checkpoint/restore for long-running plans | P2 | large | high |
| 20 | Add orchestrator plugin extension points (pre-tick, post-tick hooks) | P2 | medium | medium |
| 21 | Implement orchestrator canary mode for testing config changes | P2 | large | high |
| 22 | Add anomaly detection on tick duration distribution | P2 | medium | medium |
| 23 | Implement rate-limited logging to prevent log flooding during cascading failures | P2 | small | low |

## Roadmap Features (200 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | One-command onboarding that produces a working multi-agent run in under 60 seconds | P0 | medium | medium |
| 2 | Competitive benchmark suite comparing Bernstein vs CrewAI vs LangGraph on identical tasks | P0 | large | high |
| 3 | Pre-built "solution packs" for top 5 enterprise use cases | P0 | medium | medium |
| 4 | Interactive plan builder with real-time validation and preview | P0 | medium | medium |
| 5 | Agent replay debugger that steps through agent decisions post-mortem | P0 | large | high |
| 6 | Git lock contention resolver for concurrent worktree operations | P0 | medium | medium |
| 7 | Filesystem inode/disk exhaustion detection and preemptive response | P0 | medium | medium |
| 8 | Network partition detector with split-brain prevention for cluster mode | P0 | large | high |
| 9 | Contextual bandit router that learns optimal model selection per task type | P0 | large | high |
| 10 | Task difficulty estimator using code complexity metrics | P0 | medium | medium |
| 11 | VS Code extension with plan editing, run management, and live agent view | P0 | large | high |
| 12 | GitHub Actions reusable workflow for Bernstein-powered CI | P0 | medium | medium |
| 13 | Event sourcing architecture for task state with full replay capability | P0 | large | high |
| 14 | API gateway with request routing, throttling, and protocol translation | P0 | large | high |
| 15 | Zero-trust agent authentication where every agent proves identity per request | P0 | large | high |
| 16 | Automated SBOM generation for every agent-produced artifact | P0 | medium | medium |
| 17 | Orchestration flamegraph showing time distribution across all agents and phases | P0 | large | high |
| 18 | Multi-agent consensus verification where N agents independently verify each other's work | P0 | large | high |
| 19 | Semantic diff analysis that verifies behavior preservation after refactoring | P0 | large | high |
| 20 | Model-agnostic routing layer that treats all providers as interchangeable backends | P0 | large | high |
| 21 | ROI calculator CLI that estimates time/cost savings from Bernstein adoption | P1 | medium | medium |
| 22 | "Bernstein vs. Single Agent" A/B comparison mode | P1 | large | high |
| 23 | Embeddable status widget for GitHub PR descriptions | P1 | small | low |
| 24 | Team adoption dashboard showing Bernstein usage metrics across an org | P1 | medium | medium |
| 25 | Curated example gallery with 20+ real-world orchestration patterns | P1 | medium | medium |
| 26 | Free-tier cloud-hosted Bernstein for evaluation (no install required) | P1 | large | high |
| 27 | Live agent log multiplexer in terminal (tmux-style split view) | P1 | medium | medium |
| 28 | "Why did this fail?" natural language explanation for every task failure | P1 | medium | medium |
| 29 | Inline diff annotation showing which agent changed which line | P1 | small | low |
| 30 | Plan template library with "fork and customize" workflow | P1 | medium | medium |
| 31 | Real-time cost ticker in terminal status bar during runs | P1 | small | low |
| 32 | Git blame integration showing Bernstein run provenance per line | P1 | medium | medium |
| 33 | Merge conflict auto-resolution for non-overlapping semantic changes | P1 | large | high |
| 34 | Agent process watchdog with resource consumption tracking per PID | P1 | medium | medium |
| 35 | WAL compaction for long-running orchestrations | P1 | medium | medium |
| 36 | Deterministic replay of orchestrator decisions from WAL for debugging | P1 | large | high |
| 37 | Graceful degradation when LLM provider has partial outage | P1 | medium | medium |
| 38 | Git garbage collection scheduling during low-activity windows | P1 | small | low |
| 39 | Failure pattern classifier that categorizes recurring failure modes | P1 | medium | medium |
| 40 | Agent routing optimization using multi-armed bandit with cost constraints | P1 | large | high |
| 41 | Plan optimization engine that reorders tasks for minimum critical path time | P1 | medium | medium |
| 42 | Prompt effectiveness scoring based on outcome correlation | P1 | medium | medium |
| 43 | Agent capability profiling that discovers per-model strengths from run data | P1 | medium | medium |
| 44 | JetBrains plugin exposing Bernstein via ACP (Agent Client Protocol) | P1 | large | high |
| 45 | GitLab CI/CD integration template with merge request automation | P1 | medium | medium |
| 46 | Slack bot for orchestration management and notifications | P1 | medium | medium |
| 47 | MCP Server Card publishing for Bernstein's tools | P1 | small | low |
| 48 | Terraform/Pulumi provider for Bernstein infrastructure-as-code | P1 | large | high |
| 49 | Pluggable storage backend abstraction with migration tooling | P1 | large | high |
| 50 | Asynchronous task queue with persistent backing (Redis Streams or NATS JetStream) | P1 | large | high |
| 51 | Multi-region task routing with locality-aware scheduling | P1 | medium | medium |
| 52 | Orchestrator federation protocol for cross-instance task delegation | P1 | large | high |
| 53 | Hot-swappable adapter loading without orchestrator restart | P1 | medium | medium |
| 54 | Immutable audit trail with cryptographic attestation (Sigstore/Rekor) | P1 | large | high |
| 55 | HIPAA compliance mode with PHI detection and data handling controls | P1 | medium | medium |
| 56 | Agent behavior anomaly detection for compromised agent sessions | P1 | medium | medium |
| 57 | Pen testing harness for Bernstein's attack surface | P1 | large | high |
| 58 | EU AI Act compliance module with risk classification and documentation | P1 | medium | medium |
| 59 | Runtime secrets vault integration with just-in-time credential injection | P1 | medium | medium |
| 60 | Cost intelligence dashboard with spend attribution down to individual LLM calls | P1 | medium | medium |
| 61 | Agent decision tree visualization showing why each tool call was made | P1 | large | high |
| 62 | Real-time anomaly alerting for orchestration metrics | P1 | medium | medium |
| 63 | Multi-run comparison dashboard for A/B testing orchestration strategies | P1 | medium | medium |
| 64 | Token waste analyzer that identifies unnecessary context and redundant tool calls | P1 | medium | medium |
| 65 | Automated integration test generation for agent-produced code changes | P1 | medium | medium |
| 66 | Code review scoring rubric with per-dimension feedback (style, correctness, performance, security) | P1 | medium | medium |
| 67 | Dependency impact analysis that prevents breaking changes | P1 | medium | medium |
| 68 | Agent output fingerprinting for detecting copy-paste from training data | P1 | medium | medium |
| 69 | Infinite context strategy for tasks that exceed any single model's context window | P1 | large | high |
| 70 | Multi-modal agent support (code + images + diagrams + architecture docs) | P1 | medium | medium |
| 71 | Agentic workflow compiler that compiles plans to optimized execution graphs | P1 | large | high |
| 72 | Agent memory persistence across runs (long-term project knowledge) | P1 | medium | medium |
| 73 | Integration with GitHub Issues/Jira for automatic ticket-to-task mapping | P2 | medium | medium |
| 74 | "Works with your stack" compatibility matrix auto-detection | P2 | medium | medium |
| 75 | Customer success telemetry (opt-in) for product-led growth analytics | P2 | medium | medium |
| 76 | White-label mode for consultancies and platform teams | P2 | medium | medium |
| 77 | Outcome-based pricing model with cost-per-successful-task metering | P2 | large | high |
| 78 | Localization of CLI output and documentation for top 5 languages | P2 | medium | medium |
| 79 | Migration wizard from CrewAI and LangGraph with automated conversion | P2 | large | high |
| 80 | Case study generator that produces a shareable report from each run | P2 | small | low |
| 81 | Autocomplete and validation for plan YAML in VS Code and JetBrains | P2 | medium | medium |
| 82 | Interactive task dependency graph in the browser with zoom/filter | P2 | medium | medium |
| 83 | "Bernstein Playground" local sandbox for experimenting without affecting the repo | P2 | medium | medium |
| 84 | Smart error autocorrect that suggests and applies fixes for common plan mistakes | P2 | medium | medium |
| 85 | Agent conversation inspector showing full LLM interaction per task | P2 | medium | medium |
| 86 | Plan diff command showing what changed between two plan versions | P2 | small | low |
| 87 | Contextual help system that shows relevant docs inline with errors | P2 | small | low |
| 88 | Agent performance leaderboard showing which models/adapters excel at which task types | P2 | medium | medium |
| 89 | Notification integration with macOS/Linux desktop notifications | P2 | small | low |
| 90 | Cascading failure circuit breaker across dependent services | P2 | medium | medium |
| 91 | Automatic worktree orphan detection and cleanup on abnormal exit | P2 | small | low |
| 92 | Task server connection pool with health-aware routing | P2 | medium | medium |
| 93 | Structured chaos testing framework with configurable failure injection | P2 | large | high |
| 94 | Heartbeat protocol v2 with bi-directional health negotiation | P2 | medium | medium |
| 95 | Idempotent merge operation with automatic conflict detection before attempt | P2 | medium | medium |
| 96 | Rolling restart capability for long-running orchestrations | P2 | medium | medium |
| 97 | Task server request deduplication for idempotent processing | P2 | small | low |
| 98 | Semantic deduplication of similar tasks across plan stages | P2 | medium | medium |
| 99 | Predictive cost model trained on historical token consumption patterns | P2 | medium | medium |
| 100 | Automatic prompt optimization using A/B testing framework | P2 | large | high |
| 101 | Workload prediction model for proactive resource provisioning | P2 | medium | medium |
| 102 | Code quality regression detector across runs | P2 | medium | medium |
| 103 | Task decomposition quality scorer using historical completion data | P2 | medium | medium |
| 104 | Agent collaboration pattern mining from successful multi-agent runs | P2 | medium | medium |
| 105 | Adaptive timeout calculation based on task characteristics and model speed | P2 | small | low |
| 106 | Embedding-based file relevance scoring for smarter context injection | P2 | medium | medium |
| 107 | Plugin marketplace with versioned, signed, and reviewed community plugins | P2 | large | high |
| 108 | Backstage plugin for developer portal integration | P2 | medium | medium |
| 109 | Linear/Asana/Shortcut integration for project management sync | P2 | medium | medium |
| 110 | Datadog/New Relic APM integration for production observability | P2 | medium | medium |
| 111 | ArgoCD/Flux integration for GitOps deployment pipelines | P2 | medium | medium |
| 112 | Discord bot for open-source community support and orchestration demos | P2 | small | low |
| 113 | Neovim plugin with Lua-based Bernstein integration | P2 | medium | medium |
| 114 | Helm chart and Kubernetes operator for cluster deployment | P2 | large | high |
| 115 | OpenTelemetry Collector integration with pre-built dashboards | P2 | medium | medium |
| 116 | Write-ahead log replication for high availability | P2 | large | high |
| 117 | gRPC API alongside REST for high-performance internal communication | P2 | large | high |
| 118 | Capability-based addressing for agents (find by skill, not by name) | P2 | medium | medium |
| 119 | Content-addressable storage for agent outputs (deduplication across runs) | P2 | medium | medium |
| 120 | Agent sandbox profiles with composable capability sets | P2 | medium | medium |
| 121 | Plugin dependency resolution with version constraint satisfaction | P2 | medium | medium |
| 122 | Ephemeral agent environments using lightweight VMs (Firecracker/gVisor) | P2 | large | high |
| 123 | Task priority queue with fair scheduling across tenants | P2 | medium | medium |
| 124 | Distributed tracing context propagation across all Bernstein components | P2 | medium | medium |
| 125 | Schema registry for task payloads with backward/forward compatibility validation | P2 | small | low |
| 126 | Code signing for agent-produced commits with verifiable provenance | P2 | medium | medium |
| 127 | Data loss prevention (DLP) scanning for agent outputs | P2 | medium | medium |
| 128 | Agent sandboxing with seccomp-bpf syscall filtering | P2 | medium | medium |
| 129 | Compliance-as-code policy library with 50+ pre-built rules | P2 | medium | medium |
| 130 | Graduated access control that restricts new agents and expands trust over time | P2 | medium | medium |
| 131 | Cross-tenant data isolation verification with automated testing | P2 | medium | medium |
| 132 | Agent credential scope minimization (least-privilege API keys) | P2 | small | low |
| 133 | Security incident response automation with containment procedures | P2 | large | high |
| 134 | Custom metric definition language for domain-specific KPIs | P2 | medium | medium |
| 135 | Distributed log aggregation with structured search across all agent sessions | P2 | medium | medium |
| 136 | SLA/SLO dashboard with burn-down rate visualization | P2 | medium | medium |
| 137 | Quality trend dashboard showing code quality metrics over time | P2 | medium | medium |
| 138 | Agent utilization heatmap showing active/idle/waiting time per agent per minute | P2 | medium | medium |
| 139 | Automated post-mortem report generation for failed runs | P2 | medium | medium |
| 140 | Real-time cost-per-line-of-code efficiency metric | P2 | small | low |
| 141 | Provider API latency tracker with historical percentile charts | P2 | small | low |
| 142 | Agent token consumption breakdown (system prompt vs user vs output) | P2 | small | low |
| 143 | Incremental type-checking that validates only changed files plus dependents | P2 | medium | medium |
| 144 | Automatic code formatting enforcement before merge (not just linting) | P2 | small | low |
| 145 | Test mutation verification that confirms agent-written tests actually catch bugs | P2 | medium | medium |
| 146 | Architecture conformance checking against declared module boundaries | P2 | medium | medium |
| 147 | Regression test suite auto-expansion based on agent-produced changes | P2 | medium | medium |
| 148 | Comment quality analysis for agent-produced documentation | P2 | small | low |
| 149 | Dead code detection after agent modifications | P2 | small | low |
| 150 | Cross-agent consistency checker for multi-agent feature implementations | P2 | large | high |
| 151 | Performance benchmark gate that rejects changes causing >10% regression | P2 | medium | medium |
| 152 | LLM-as-judge evaluation using a separate model to score agent output quality | P2 | medium | medium |
| 153 | Protocol version negotiation for forward/backward compatibility | P2 | medium | medium |
| 154 | Agent-to-agent direct communication channel (bypass orchestrator for coordination) | P2 | large | high |
| 155 | Streaming task results for long-running agents (incremental merge) | P2 | medium | medium |
| 156 | Cost-per-quality Pareto frontier optimization across model configurations | P2 | medium | medium |
| 157 | Plugin hot-reloading with version rollback on failure | P2 | medium | medium |
| 158 | Speculative execution for branching task graphs | P2 | large | high |
| 159 | Sub-task streaming where parent agents observe child progress in real-time | P2 | medium | medium |
| 160 | Energy-aware scheduling that considers carbon intensity of compute regions | P2 | medium | medium |
| 161 | Multi-model cost arbitrage across 10+ providers simultaneously | P3 | large | high |
| 162 | "Bernstein for Education" tier with classroom orchestration features | P3 | medium | medium |
| 163 | Vertical-specific agent packs (FinTech compliance, HealthTech HIPAA, GovTech FedRAMP) | P3 | large | high |
| 164 | "Explain this plan" command that describes what a plan will do in plain English | P3 | medium | medium |
| 165 | Voice-controlled orchestration via system microphone | P3 | large | high |
| 166 | Collaborative plan editing with real-time sync between team members | P3 | large | high |
| 167 | AI-powered plan generator from natural language description | P3 | medium | medium |
| 168 | Predictive failure detection using agent behavior pattern analysis | P3 | large | high |
| 169 | Self-healing orchestration that automatically retries with adjusted parameters | P3 | large | high |
| 170 | Formal verification of orchestrator state machine transitions using TLA+ or Alloy | P3 | large | high |
| 171 | Reinforcement learning for orchestrator tick pipeline parameter tuning | P3 | large | high |
| 172 | Transfer learning from successful runs to new projects | P3 | large | high |
| 173 | Natural language plan refinement via conversational LLM interface | P3 | medium | medium |
| 174 | Causal inference engine for root cause analysis of orchestration failures | P3 | large | high |
| 175 | Agent skill marketplace where agents publish reusable tool compositions | P3 | large | high |
| 176 | Interoperability bridge with CrewAI crews and LangGraph workflows | P3 | large | high |
| 177 | Language-specific SDK libraries (Python, TypeScript, Go, Rust) for embedding Bernstein | P3 | large | high |
| 178 | Integration with cloud cost management platforms (CloudHealth, Spot.io, Kubecost) | P3 | medium | medium |
| 179 | Decentralized orchestration where agents self-organize without a central coordinator | P3 | large | high |
| 180 | WebAssembly-based plugin runtime for safe, portable plugin execution | P3 | large | high |
| 181 | Append-only data lake for long-term analytics across all Bernstein instances | P3 | large | high |
| 182 | FedRAMP compliance assessment toolkit for government deployments | P3 | large | high |
| 183 | Post-quantum cryptography readiness for audit log signatures | P3 | medium | medium |
| 184 | Automated vulnerability disclosure program with bug bounty integration | P3 | medium | medium |
| 185 | Privacy-preserving telemetry using secure multi-party computation | P3 | large | high |
| 186 | Predictive alerting that forecasts issues before they impact the run | P3 | large | high |
| 187 | Natural language analytics queries over orchestration data | P3 | medium | medium |
| 188 | Comparative analytics across organizations (anonymized benchmarks) | P3 | large | high |
| 189 | Digital twin simulation of orchestration scenarios | P3 | large | high |
| 190 | Correlation analysis between code complexity and agent performance | P3 | medium | medium |
| 191 | Proof-carrying code verification for critical agent-produced changes | P3 | large | high |
| 192 | Automated changelog generation from agent-produced diffs | P3 | small | low |
| 193 | Long-horizon code quality tracking with "code health" score per file | P3 | medium | medium |
| 194 | Reproducibility verification that confirms identical inputs produce identical outputs | P3 | large | high |
| 195 | Autonomous orchestrator mode that generates its own plans from repository analysis | P3 | large | high |
| 196 | Agent specialization through fine-tuning on project-specific coding patterns | P3 | large | high |
| 197 | Quantum-resistant state encryption for long-term audit trail security | P3 | medium | medium |
| 198 | Agent swarm mode for embarrassingly parallel tasks (1000+ simultaneous agents) | P3 | large | high |
| 199 | Self-improving orchestrator that rewrites its own scheduling algorithms | P3 | large | high |
| 200 | Cross-language orchestration where agents work across polyglot monorepos seamlessly | P3 | large | high |

## Security (22 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Harden Bash command pattern matching against evasion | P0 | medium | medium |
| 2 | Implement path traversal hardening for all file operations | P0 | medium | medium |
| 3 | Add permission denial tracking and alerting | P0 | medium | medium |
| 4 | Prevent prompt injection via task descriptions | P0 | large | high |
| 5 | Harden the auth middleware to prevent token replay attacks | P0 | medium | medium |
| 6 | Add secret scanning to agent output before merge | P0 | medium | medium |
| 7 | Implement file permission enforcement at the git hook level | P0 | medium | medium |
| 8 | Add RBAC for API endpoints (admin, operator, viewer roles) | P0 | large | high |
| 9 | Implement layered permission decision graph with audit trail | P1 | medium | medium |
| 10 | Add auto-mode classifier that adjusts permission strictness based on context | P1 | medium | medium |
| 11 | Implement permission hooks for external policy engines | P1 | medium | medium |
| 12 | Add sandbox escape detection for containerized agents | P1 | medium | medium |
| 13 | Implement API key rotation support for long-running orchestrations | P1 | medium | medium |
| 14 | Add network isolation validation for sandboxed agents | P1 | small | low |
| 15 | Implement command allowlist per task scope | P1 | medium | medium |
| 16 | Add differential privacy to telemetry exports | P1 | medium | medium |
| 17 | Implement sensitive file detection and handling (certificates, keys, configs) | P1 | small | low |
| 18 | Add two-factor approval for destructive operations | P2 | medium | medium |
| 19 | Implement security posture scoring per run | P2 | medium | medium |
| 20 | Add supply chain security verification for adapter binaries | P2 | large | high |
| 21 | Implement permission inheritance for nested task hierarchies | P2 | medium | medium |
| 22 | Add security event correlation across multiple runs | P2 | large | high |

## Task Management (19 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Add idempotency tokens to all task state transitions | P0 | medium | medium |
| 2 | Implement WAITING_FOR_SUBTASKS timeout with automatic escalation | P0 | medium | medium |
| 3 | Validate file ownership before allowing task claim | P0 | medium | medium |
| 4 | Add transition guard that prevents claimed->done without completion data | P0 | small | low |
| 5 | Prevent orphaned subtasks when parent task is cancelled | P0 | medium | medium |
| 6 | Implement task dependency cycle detection before plan execution | P1 | medium | medium |
| 7 | Add task priority aging to prevent starvation of low-priority tasks | P1 | small | low |
| 8 | Add task status history with timestamps for each transition | P1 | medium | medium |
| 9 | Implement task decomposition validation (subtask completeness check) | P1 | medium | medium |
| 10 | Add task retry budget tracking (max retries per task, per run) | P1 | small | low |
| 11 | Implement atomic task batch transitions for plan stage completion | P1 | medium | medium |
| 12 | Add task completion confidence score from janitor verification | P1 | medium | medium |
| 13 | Implement task tagging and filtering for selective re-runs | P1 | small | low |
| 14 | Add task progress estimation based on historical role/scope duration | P1 | medium | medium |
| 15 | Implement task templates for common patterns (migration, refactor, test) | P2 | medium | medium |
| 16 | Add task diff preview before merge approval | P2 | medium | medium |
| 17 | Implement task splitting based on file count heuristics | P2 | medium | medium |
| 18 | Add task affinity hints for agent selection | P2 | small | low |
| 19 | Implement task dependency visualization in CLI | P2 | medium | medium |

## Testing (25 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Add integration tests for the full spawn-execute-verify pipeline | P0 | large | high |
| 2 | Add state machine transition tests for all edge cases | P0 | medium | medium |
| 3 | Add concurrency tests for overlapping tick processing | P0 | large | high |
| 4 | Add timeout behavior tests for all blocking operations | P0 | medium | medium |
| 5 | Add error path coverage for spawner failure modes | P0 | medium | medium |
| 6 | Add adapter consistency tests across all 24+ adapters | P0 | large | high |
| 7 | Implement quality gate regression tests (gates that should fail DO fail) | P0 | medium | medium |
| 8 | Add chaos test for server restart during active orchestration | P0 | large | high |
| 9 | Implement property-based testing for task store operations | P1 | medium | medium |
| 10 | Add fuzzing for configuration parser | P1 | medium | medium |
| 11 | Add performance benchmarks for critical paths (tick, spawn, merge) | P1 | medium | medium |
| 12 | Implement test coverage thresholds per module | P1 | medium | medium |
| 13 | Add snapshot tests for CLI output formatting | P1 | medium | medium |
| 14 | Implement mock adapter for deterministic integration testing | P1 | medium | medium |
| 15 | Add mutation testing to measure test effectiveness | P1 | large | high |
| 16 | Implement cross-platform test matrix (macOS, Linux, Windows) | P1 | medium | medium |
| 17 | Add API contract tests for all HTTP endpoints | P1 | large | high |
| 18 | Implement test data generators for realistic task payloads | P1 | small | low |
| 19 | Add visual regression tests for TUI layout | P2 | medium | medium |
| 20 | Implement load testing for the task server API | P2 | large | high |
| 21 | Add security-focused test suite (injection, traversal, auth bypass) | P2 | large | high |
| 22 | Implement test impact analysis for faster CI | P2 | large | high |
| 23 | Add golden file tests for all CLI command outputs | P2 | medium | medium |
| 24 | Implement chaos monkey for continuous reliability testing | P2 | large | high |
| 25 | Add test execution parallelism for faster CI runs | P2 | medium | medium |

## Terminal UI (20 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Fix terminal resizing crash in TUI app | P0 | medium | medium |
| 2 | Fix TUI rendering artifacts when agent count exceeds visible rows | P0 | medium | medium |
| 3 | Add graceful TUI fallback for terminals that do not support Textual | P0 | small | low |
| 4 | Implement keybinding system with configurable shortcuts | P1 | medium | medium |
| 5 | Add visual distinction for all agent states (spawning, running, stalled, merging) | P1 | medium | medium |
| 6 | Implement cost sparkline in TUI sidebar | P1 | small | low |
| 7 | Add copy-to-clipboard support for task IDs, agent logs, and error messages | P1 | small | low |
| 8 | Implement TUI split-pane view (tasks + live agent log) | P1 | large | high |
| 9 | Add TUI notification toast for important events | P1 | small | low |
| 10 | Implement task progress bar with completion percentage | P1 | medium | medium |
| 11 | Add TUI dark/light theme support | P1 | small | low |
| 12 | Implement TUI command palette (fuzzy search for all actions) | P1 | medium | medium |
| 13 | Add TUI accessibility mode (screen reader friendly output) | P1 | medium | medium |
| 14 | Implement vim-mode keybindings for TUI navigation | P2 | medium | medium |
| 15 | Add TUI agent timeline visualization (Gantt chart) | P2 | large | high |
| 16 | Implement TUI persistent layout customization | P2 | medium | medium |
| 17 | Add TUI mouse support for panel interaction | P2 | small | low |
| 18 | Implement TUI task detail overlay with full context | P2 | medium | medium |
| 19 | Add TUI session recording and playback | P2 | large | high |
| 20 | Implement TUI notification badge for background events | P2 | small | low |

## Web Dashboard (22 tickets)

| # | Title | Priority | Scope | Complexity |
|---|-------|----------|-------|------------|
| 1 | Implement CORS configuration for web dashboard access | P0 | small | low |
| 2 | Add rate limiting per API endpoint to prevent abuse | P0 | medium | medium |
| 3 | Fix SSE event stream memory leak on disconnected clients | P0 | medium | medium |
| 4 | Generate and serve OpenAPI specification from route definitions | P0 | medium | medium |
| 5 | Add authentication to the web dashboard | P0 | medium | medium |
| 6 | Implement real-time WebSocket frontend for live dashboard updates | P1 | large | high |
| 7 | Add API versioning (/api/v1/) to protect against breaking changes | P1 | medium | medium |
| 8 | Implement data export endpoints (JSON, CSV) for all resources | P1 | medium | medium |
| 9 | Add Grafana dashboard YAML generator | P1 | medium | medium |
| 10 | Implement API request/response logging for debugging | P1 | small | low |
| 11 | Add paginated task list API with sorting and filtering | P1 | medium | medium |
| 12 | Implement dashboard task detail view with live log streaming | P1 | large | high |
| 13 | Add API health endpoint with dependency status | P1 | small | low |
| 14 | Implement webhook signature verification for incoming requests | P1 | medium | medium |
| 15 | Add API client SDK generation from OpenAPI spec | P1 | large | high |
| 16 | Implement dashboard cost analytics view with charts | P2 | large | high |
| 17 | Add API batch operations endpoint for task management | P2 | medium | medium |
| 18 | Implement dashboard agent comparison view | P2 | medium | medium |
| 19 | Add API audit log endpoint with search and filtering | P2 | medium | medium |
| 20 | Implement dashboard mobile-responsive layout | P2 | medium | medium |
| 21 | Add GraphQL API alongside REST for flexible querying | P2 | large | high |
| 22 | Implement dashboard embedding support (iframe-friendly) | P2 | small | low |