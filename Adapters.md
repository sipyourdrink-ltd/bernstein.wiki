# Adapters

Bernstein is agent-agnostic. It works with any CLI coding agent that accepts a prompt and produces file changes. Each adapter wraps a specific CLI tool's interface.

Bernstein auto-discovers installed agents at startup. Mix them in the same run — cheap local models for boilerplate, heavy cloud models for architecture.

---

## Adapter Comparison

| Adapter | Provider | CLI | Primary Models | MCP Support | Status |
|---------|----------|-----|----------------|-------------|--------|
| `claude` | Anthropic | `claude` | opus 4.6, sonnet 4.6, haiku 4.5 | Yes (`--mcp-config`) | Stable |
| `codex` | OpenAI | `codex` | gpt-5.4, o3, o4-mini | No | Stable |
| `gemini` | Google | `gemini` | gemini-3-pro, gemini-3-flash | No | Stable |
| `cursor` | Multi-provider | Cursor app | sonnet 4.6, opus 4.6, gpt-5.4 | Yes (`--mcp`) | Stable |
| `aider` | Multi-provider | `aider` | Any OpenAI/Anthropic-compatible | No | Stable |
| `ollama` | Local | `ollama` + `aider` | Local models (offline) | No | Stable |
| `amp` | Sourcegraph | `amp` | Multi-provider | No | Stable |
| `cody` | Sourcegraph | `cody` | Sourcegraph models | No | Stable |
| `continue` | Continue.dev | `continue` | Multi-provider | No | Stable |
| `goose` | Block | `goose` | Multi-provider | No | Stable |
| `kilo` | Kilo | `kilo` | Multi-provider | Yes (`--add-mcp`) | Stable |
| `kiro` | Kiro | `kiro` | Multi-provider | No | Stable |
| `opencode` | OpenCode | `opencode` | Multi-provider | No | Stable |
| `qwen` | Alibaba | `qwen-code` | Qwen models | No | Stable |
| `roo-code` | Roo | VS Code ext. | Multi-provider | No | Stable |
| `tabby` | TabbyML | `tabby` | Self-hosted models | No | Stable |
| `generic` | Any | User-defined | Any CLI with `--prompt` | No | Stable |
| `mock` | Test | — | — | — | Testing only |
| `iac` | Infrastructure | — | — | — | Specialized |

---

## Adapter Interface

All adapters implement the `CLIAdapter` abstract base class:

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

### Key methods

| Method | Purpose |
|--------|---------|
| `spawn()` | Launch the CLI agent with a prompt in a git worktree |
| `is_alive()` | Check if the agent process is still running |
| `kill()` | Terminate the agent process |
| `name()` | Return the adapter's registered name |
| `detect_tier()` | Detect API tier (free/standard/premium) |

---

## API Keys

| Adapter | Required Environment Variables |
|---------|-------------------------------|
| `claude` | `ANTHROPIC_API_KEY` |
| `codex` | `OPENAI_API_KEY` |
| `gemini` | `GOOGLE_API_KEY` or `GEMINI_API_KEY` |
| `aider` | `ANTHROPIC_API_KEY` and/or `OPENAI_API_KEY` |
| `amp` | `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` |
| `cody` | `SRC_ACCESS_TOKEN`, `SRC_ENDPOINT` |
| `qwen` | `OPENROUTER_API_KEY_PAID` or `TOGETHERAI_USER_KEY` |
| `ollama` | None (local models) |
| `cursor` | OAuth via `~/.cursor/` (no env var) |
| `kilo` | `KILO_API_KEY` or `~/.kilo/` OAuth |
| `kiro` | `KIRO_API_KEY` or `~/.kiro` auth |
| `opencode` | Provider-specific (`OPENAI_API_KEY`, etc.) |
| `tabby` | `TABBY_SERVER_URL` (default: `http://127.0.0.1:8080`) |

---

## Auto-Discovery

Bernstein detects installed agents at startup:

```bash
bernstein agents discover    # detect installed agents
bernstein agents list        # show all available agents
bernstein doctor             # full health check including agents
```

The discovery process checks `$PATH` for known CLI binaries and verifies login status.

---

## Generic Adapter

For CLI tools not directly supported, use the generic adapter:

```yaml
# bernstein.yaml
cli: generic
cli_command: "my-custom-agent"
prompt_flag: "--prompt"
model_flag: "--model"
```

The generic adapter works with any CLI that accepts a prompt via a command-line flag.

---

## CachingAdapter

The `CachingAdapter` wrapper transparently deduplicates system prompt prefixes across agents. When multiple agents share the same role prompt, the prefix is cached and reused, saving tokens on repeated spawns.

This is enabled automatically and requires no configuration.

---

## Supporting Modules

| Module | Purpose |
|--------|---------|
| `base.py` | `CLIAdapter` ABC and `SpawnResult` dataclass |
| `registry.py` | Adapter registry and lookup |
| `caching_adapter.py` | Token-saving prompt caching wrapper |
| `env_isolation.py` | Environment variable filtering for agent processes |
| `skills_injector.py` | MCP skills injection into agent prompts |
| `conformance.py` | Adapter conformance testing |
| `claude_stream_parser.py` | Claude output stream parsing |
| `claude_exit_codes.py` | Claude process exit code interpretation |
| `claude_agents.py` | Claude multi-agent coordination |
| `manager.py` | Manager adapter (task decomposition) |
