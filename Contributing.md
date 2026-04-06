# Contributing

Guide for setting up a development environment, running tests, and submitting pull requests to Bernstein.

---

## Prerequisites

- Python 3.12+
- [uv](https://docs.astral.sh/uv/) package manager
- Git

---

## Development Setup

### 1. Fork and clone

```bash
# Fork on GitHub, then:
git clone https://github.com/YOUR_USERNAME/bernstein.git
cd bernstein
```

### 2. Create virtual environment

```bash
uv venv
source .venv/bin/activate
```

### 3. Install in editable mode

```bash
uv pip install -e ".[dev]"
```

This installs Bernstein with development dependencies: pytest, ruff, pyright.

### 4. Verify

```bash
bernstein --help
```

---

## Running Tests

### All tests (isolated runner)

```bash
uv run python scripts/run_tests.py -x
```

**Never run `pytest tests/` directly** -- it can leak 100+ GB RAM across 2000+ tests. Always use the isolated runner.

### Single test file

```bash
uv run pytest tests/unit/test_foo.py -x -q
```

### Pattern matching

```bash
uv run python scripts/run_tests.py -k router
```

---

## Code Style

All three checks must pass before committing:

### Lint

```bash
uv run ruff check src/
uv run ruff format src/
```

### Type check

```bash
uv run pyright src/
```

### Standards

| Rule | Description |
|------|-------------|
| Python 3.12+ | Type hints on every public function |
| Max line length | 120 (enforced by ruff) |
| `from __future__ import annotations` | Required at top of every module |
| Ruff rules | E, F, W, I, UP, B, SIM, TCH, RUF |
| No dict soup | Use `@dataclass` or `TypedDict`, not `dict[str, Any]` |
| Docstrings | Google-style on all public symbols |
| Async/sync | Async where IO-bound, sync where CPU-bound |

---

## Submitting a Pull Request

### 1. Create a branch

```bash
git checkout -b feat/your-feature-name
```

Branch naming:
- `feat/` -- new features
- `fix/` -- bug fixes
- `docs/` -- documentation
- `test/` -- tests
- `refactor/` -- refactoring

### 2. Make changes

- Follow coding standards
- Add tests for new functionality
- Update documentation as needed

### 3. Run checks

```bash
uv run ruff check src/
uv run pyright src/
uv run python scripts/run_tests.py -x
```

### 4. Commit

```bash
git commit -m "feat: your concise description

Longer description if needed.

Fixes #123"
```

Commit prefixes: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`

### 5. Push and create PR

```bash
git push origin feat/your-feature-name
```

Create a pull request on GitHub targeting `main`.

### PR checklist

- [ ] All tests pass
- [ ] Ruff check passes
- [ ] Pyright type checking passes
- [ ] Code follows style guide
- [ ] Tests added for new functionality
- [ ] Documentation updated

---

## Project Structure

```
src/bernstein/
├── core/           # Task server, orchestrator, janitor, spawner, router
├── adapters/       # CLI agent adapters (claude, codex, gemini, ...)
├── cli/            # CLI entry points and commands
├── tui/            # Terminal UI (Textual app)
├── mcp/            # MCP server
└── templates/      # Role prompts and plan templates

tests/
├── unit/           # Unit tests (isolated per file)
└── integration/    # Integration tests

docs/               # Documentation source files
templates/roles/    # Role system prompts and config
```

---

## Git Rules

- Default branch is `main`. Never push to or create `master`.
- PRs target `main` as base branch.
- Commit messages follow conventional commits.

---

## Architecture Notes

Before contributing, read [Architecture](Architecture) for an overview of:
- How the orchestrator tick loop works
- How adapters interface with CLI agents
- How the janitor verifies task completion
- How file-based state in `.sdd/` is structured

---

## Questions?

- Check existing [GitHub issues](https://github.com/chernistry/bernstein/issues)
- Read `CLAUDE.md` for project overview and coding standards
- Read `AGENTS.md` for the engineering doctrine
