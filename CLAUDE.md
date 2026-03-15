# CLAUDE.md — CoPaw Codebase Guide

This file provides guidance for AI assistants working on the CoPaw codebase.

## Project Overview

**CoPaw** is a personal AI assistant that runs in your own environment. It connects to multiple chat platforms (DingTalk, Feishu, QQ, Discord, iMessage, web console) and executes scheduled tasks. Functionality is extended through **Skills** — composable plugins. All data stays local.

- **Language:** Python 3.10–3.13 (backend), TypeScript/React (frontend)
- **License:** Apache 2.0
- **Entry point:** `copaw` CLI (`src/copaw/cli/main.py`)
- **Web server:** FastAPI + uvicorn, default port `8088`
- **Agent framework:** AgentScope (`agentscope` package, `ReActAgent` base class)

---

## Repository Structure

```
copaw/
├── src/copaw/              # Main Python package
│   ├── agents/             # Core agent logic
│   │   ├── react_agent.py  # CoPawAgent (main agent class)
│   │   ├── model_factory.py
│   │   ├── prompt.py       # System prompt builder
│   │   ├── command_handler.py
│   │   ├── skills_manager.py
│   │   ├── skills/         # Built-in skills (cron, pdf, xlsx, pptx, docx, news, browser_visible, file_reader)
│   │   ├── tools/          # Agent tools (file ops, shell, browser, etc.)
│   │   ├── memory/         # Memory management & compaction
│   │   ├── hooks/          # Bootstrap & memory compaction hooks
│   │   └── utils/          # Token counting, file/message utils
│   ├── app/                # Web application layer
│   │   ├── _app.py         # FastAPI app setup
│   │   ├── channels/       # Multi-channel integrations
│   │   │   ├── base.py     # BaseChannel abstract class
│   │   │   ├── manager.py  # Channel lifecycle management
│   │   │   ├── dingtalk/
│   │   │   ├── feishu/
│   │   │   ├── qq/
│   │   │   ├── discord_/
│   │   │   ├── imessage/
│   │   │   └── console/    # Web UI channel
│   │   ├── routers/        # API routes (config, providers, envs, console, mcp, local_models)
│   │   ├── runner/         # Agent session runner
│   │   ├── crons/          # Scheduled task management (APScheduler)
│   │   └── mcp/            # MCP protocol integration
│   ├── cli/                # Click-based CLI commands
│   │   ├── main.py         # CLI root group
│   │   ├── app_cmd.py      # `copaw app` — start the server
│   │   ├── init_cmd.py     # `copaw init` — interactive setup wizard
│   │   ├── skills_cmd.py   # `copaw skills` — skill management
│   │   ├── cron_cmd.py     # `copaw cron` — scheduled tasks
│   │   ├── channels_cmd.py # `copaw channels` — channel management
│   │   ├── providers_cmd.py# `copaw models` — LLM provider/model mgmt
│   │   ├── env_cmd.py      # `copaw env` — environment variables
│   │   └── chats_cmd.py    # `copaw chats` — chat history
│   ├── config/             # Config file management & file watching
│   ├── providers/          # LLM provider registry
│   ├── local_models/       # Local backends (llama.cpp, MLX)
│   ├── envs/               # Environment variable management
│   ├── tokenizer/          # Token counting utilities
│   └── utils/              # Logging setup
├── console/                # React + TypeScript web UI (Ant Design, Vite)
├── website/                # Documentation site (React, Vite)
├── deploy/                 # Docker configuration & entrypoint
├── scripts/                # Install scripts (install.sh, install.ps1, docker_build.sh)
└── .github/workflows/      # CI/CD pipelines
```

---

## Development Setup

### Python (backend)

```bash
# Requires Python 3.10–3.13
pip install -e ".[dev]"

# Install pre-commit hooks
pre-commit install
```

Optional extras:
- `pip install -e ".[llamacpp]"` — llama.cpp local model support
- `pip install -e ".[mlx]"` — MLX (Apple Silicon) local model support
- `pip install -e ".[local]"` — HuggingFace Hub for model downloading

### Frontend (console UI)

```bash
cd console
npm install
npm run dev      # dev server
npm run build    # production build → src/copaw/console/
```

### Running the app

```bash
copaw init       # first-time interactive setup
copaw app        # start the server (http://127.0.0.1:8088)
```

---

## Code Quality & Linting

Pre-commit runs automatically on staged files. To run manually:

```bash
pre-commit run --all-files
```

### Python rules

| Tool | Config | Key settings |
|------|--------|-------------|
| **Black** | `.pre-commit-config.yaml` | Line length: **79** |
| **Flake8** | `.flake8` | Max line length: 79; ignores F401, F403, W503, E731 |
| **MyPy** | `.pre-commit-config.yaml` | `--ignore-missing-imports`, several error codes disabled |
| **Pylint** | `.pre-commit-config.yaml` | Many rules disabled (see config for full list) |

**Important:** All linting tools **exclude** the `skills/` directory — skill code is user-contributed and not held to the same standards.

### TypeScript/Frontend rules

- **Prettier** `v3.0.0` on `*.ts` and `*.tsx` files
- **ESLint** configured in `console/`
- Prettier **excludes** `console/`, `web/`, `dist/`, and `skills/` dirs

---

## Testing

```bash
pytest                        # run all tests
pytest -m "not slow"          # skip slow tests
pytest --cov                  # with coverage
```

Configuration in `pyproject.toml`:
- `asyncio_mode = "auto"` — all async tests work without `@pytest.mark.asyncio`
- Mark slow tests with `@pytest.mark.slow`

Note: The test suite is minimal; the project is in active development.

---

## Key Conventions

### Python

- **Naming:** Classes `PascalCase`, functions/methods `snake_case`, constants `UPPER_SNAKE_CASE`, private members `_leading_underscore`
- **Line length:** 79 characters (Black + Flake8)
- **Imports:** Timed/lazy imports in CLI entry point to minimize startup time; `from __future__ import annotations` at the top of files; `# noqa: E402` for intentional out-of-order imports
- **Type hints:** Use throughout; `Optional`, `Literal`, `Sequence` from `typing`; Python 3.10+ union syntax (`X | Y`) is fine
- **Async:** `async/await` for all I/O; FastAPI routes and agent tools are async
- **Docstrings:** Google-style with `Args:`, `Returns:`, `Raises:` sections (module-level docstrings required per project style, though pylint rule C0114/C0115/C0116 is disabled)
- **Trailing commas:** Enforced by `add-trailing-comma` pre-commit hook
- **Exports:** `__init__.py` files use explicit `__all__`; heavy imports use `__getattr__` for lazy loading
- **Section separators:** `# -----` dividers for logical sections within files
- **Error handling:** Use structured logging (`logging.getLogger(__name__)`); raise custom exceptions for skill-specific errors; graceful degradation (e.g., return HTTP 503 instead of crashing)

### TypeScript / React

- React 18 with TypeScript 5.8
- Ant Design 5.x component library
- React Router 7.x for routing
- `i18next` for internationalization (both EN and ZH supported)
- Prettier formatting (auto-applied via pre-commit)

### Skills

Skills live in `src/copaw/agents/skills/` (built-in) or `~/.copaw/active_skills/` (user-installed). Each skill directory contains:
- `SKILL.md` — skill description and usage (read by the agent as instructions)
- Python modules implementing the skill's tools/logic

Skills are **excluded from all linters** — this is intentional to keep the developer experience frictionless for custom skill authors.

---

## Architecture Notes

### Agent

`CoPawAgent` (`src/copaw/agents/react_agent.py`) extends AgentScope's `ReActAgent`. It:
1. Loads tools from `agents/tools/`
2. Loads and registers skills via `SkillsManager`
3. Builds a system prompt from `agents/prompt.py` + active skill `SKILL.md` files
4. Maintains conversation memory with compaction (via `reme-ai`)

### Channels

Each channel (`BaseChannel` subclass) connects an external messaging platform to the agent runner. `ChannelManager` handles lifecycle. Channels communicate through the runner's session API.

### Configuration

Runtime config is stored at `~/.copaw/config.json`. The `ConfigWatcher` monitors it for live changes. Key paths:

| Path | Purpose |
|------|---------|
| `~/.copaw/config.json` | Main configuration |
| `~/.copaw/jobs.json` | Cron job definitions |
| `~/.copaw/chats.json` | Chat history |
| `~/.copaw/active_skills/` | Installed skills |
| `~/.copaw/customized_skills/` | User-authored skills |
| `~/.copaw/memory/` | Agent memory files |
| `~/.copaw/models/` | Local model weights |

### LLM Providers

Providers are registered in `src/copaw/providers/registry.py` and stored in `src/copaw/providers/store.py`. Supported backends: DashScope (Alibaba Cloud), OpenAI-compatible APIs, local llama.cpp, local MLX (Apple Silicon).

### Versioning

Version is defined in `src/copaw/__version__.py` and referenced dynamically in `pyproject.toml` via `dynamic = ["version"]`.

---

## CI/CD

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `pre-commit.yml` | push / PR | Lint and format checks |
| `npm-format.yml` | push / PR | Frontend format checks |
| `publish-pypi.yml` | release published | Build frontend → bundle into wheel → publish to PyPI |
| `docker-release.yml` | release published | Build and push Docker image |
| `deploy-website.yml` | push to main | Deploy documentation site |

The PyPI release bundles the compiled React console (`console/dist/`) into `src/copaw/console/`.

---

## Common Tasks

### Adding a new CLI command

1. Create `src/copaw/cli/<name>_cmd.py` with a `@click.command()` or `@click.group()`
2. Import and register it in `src/copaw/cli/main.py`

### Adding a new channel

1. Create `src/copaw/app/channels/<name>/` with an `__init__.py`
2. Subclass `BaseChannel` from `src/copaw/app/channels/base.py`
3. Register in `src/copaw/app/channels/manager.py`

### Adding a built-in skill

1. Create `src/copaw/agents/skills/<name>/` with a `SKILL.md` and Python implementation
2. Register in `src/copaw/agents/skills_manager.py`
3. Add to `[tool.setuptools.package-data]` in `pyproject.toml` if non-Python files are included

### Adding a new LLM provider

1. Add provider definition to `src/copaw/providers/registry.py`
2. Implement model creation in `src/copaw/agents/model_factory.py` if needed
