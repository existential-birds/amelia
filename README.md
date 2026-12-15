# Amelia: Agentic Orchestrator

> [!WARNING]
> **This repository is no longer actively maintained.**
>
> We recommend switching to [Hermes Agent](https://hermes-agent.nousresearch.com/) and using its [Kanban functionality](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban).

<p align="center">
  <a href="https://github.com/existential-birds/amelia/tags"><img alt="Latest version" src="https://img.shields.io/github/v/tag/existential-birds/amelia?sort=semver&amp;label=Version&amp;color=FFD64D&amp;style=for-the-badge&amp;logo=github&amp;logoColor=FFD64D&amp;labelColor=16132B"></a>
  <a href="https://github.com/existential-birds/amelia/actions/workflows/ci.yml"><img alt="CI on main" src="https://img.shields.io/github/actions/workflow/status/existential-birds/amelia/ci.yml?branch=main&amp;label=CI&amp;style=for-the-badge&amp;logo=githubactions&amp;logoColor=white&amp;labelColor=16132B"></a>
  <a href="https://github.com/existential-birds/amelia/blob/main/LICENSE"><img alt="Apache 2.0 license" src="https://img.shields.io/badge/License-Apache_2.0-E39DFD?style=for-the-badge&amp;logo=apache&amp;logoColor=E39DFD&amp;labelColor=16132B"></a>
</p>

[Amelia](https://en.wikipedia.org/wiki/Amelia_Earhart) is multi-agent orchestration for software development with human-in-the-loop approval gates and end-to-end observability.

This README covers installation and the CLI reference. For the architecture, design decisions, and full capability overview — drivers, dashboard, queueing, sandbox execution, and issue-tracker integration — see the **[project page](https://existentialbirds.com/projects/amelia)**.

## Prerequisites

- **Python 3.12+**
- **uv** - Python package manager ([install guide](https://docs.astral.sh/uv/getting-started/installation/))
- **Git**
- **LLM access** - one of:
  - OpenRouter API key (for `api` driver)
  - Claude CLI (for `claude` driver)
  - Codex CLI (for `codex` driver)

> [!NOTE]
> **Model selection matters.** The `api` driver requires models with reliable tool-calling capabilities. See the [documentation](https://existentialbirds.com/projects/amelia) for details.

## Quick Start

### 1. Install Amelia

```bash
# Install uv (Linux/macOS)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Install amelia
uv tool install git+https://github.com/existential-birds/amelia.git

# Set your API key
export OPENROUTER_API_KEY="sk-..."
```

> [!IMPORTANT]
> For Claude Code users: install the [Beagle plugin](https://github.com/existential-birds/beagle?tab=readme-ov-file#installation) for Amelia skills and commands.

### 2. Run Your First Task

```bash
mkdir my-app && cd my-app
git init

# Create a profile
amelia config profile create dev --driver api --model "minimax/minimax-m2" --activate

# Start the server (opens dashboard at localhost:8420)
amelia dev
```

In another terminal:

```bash
cd my-app
amelia start --title "Create a Python CLI that fetches weather for a city using wttr.in"
```

The Architect agent creates a plan. Open the dashboard at `localhost:8420` to review and approve it. Once approved, the Developer agent implements the code.

### 3. Use an Issue Tracker

To work from GitHub or Jira issues instead of ad-hoc tasks, create a profile with a tracker:

```bash
amelia config profile create github-dev --driver api --model "minimax/minimax-m2" --tracker github --activate

# Start a workflow for issue #123
amelia start 123
```

You can also configure profiles in the dashboard at `localhost:8420/settings`. See the **[documentation](https://existentialbirds.com/projects/amelia)** for all options including Jira integration and per-agent model settings.

## Alternative Installation

### Run from Source

```bash
# Clone the repo
git clone https://github.com/existential-birds/amelia.git
cd amelia
uv sync

# Run from your project directory
cd /path/to/your/project
/path/to/amelia/uv run amelia dev
```

> [!NOTE]
> Run commands from your project root—agents can't help with code they can't see. Configuration is stored in PostgreSQL and shared across all projects.

## How It Works

Amelia runs your task through specialized agents (Architect → Developer → Reviewer) on a LangGraph state machine, pausing at approval gates you control. See the **[project page](https://existentialbirds.com/projects/amelia)** for the full architecture and design decisions.

## CLI Commands

**Server**

| Command | Description |
|---------|-------------|
| `amelia dev` | Start server + dashboard (port 8420) |
| `amelia server` | API server only |

**Workflows** (requires server running)

| Command | Description |
|---------|-------------|
| `amelia start 123` | Start workflow for issue #123 |
| `amelia start --title "desc"` | Run ad-hoc task without issue tracker |
| `amelia start 123 --queue` | Queue workflow for later execution |
| `amelia run abc-123` | Start a queued workflow |
| `amelia status` | Show active workflows |
| `amelia approve` | Approve the generated plan |
| `amelia reject "feedback"` | Reject with feedback |
| `amelia cancel` | Cancel active workflow |

**Local** (no server required)

| Command | Description |
|---------|-------------|
| `amelia review --local` | Review uncommitted changes |

See the **[documentation](https://existentialbirds.com/projects/amelia)** for the complete CLI reference.

## Configuration

Profiles and server settings are managed via the `amelia config` CLI or the dashboard at `localhost:8420/settings`. See the **[project page](https://existentialbirds.com/projects/amelia)** for profile setup, per-agent model routing, and Jira integration.

## License

Amelia is licensed under the [Apache License 2.0](LICENSE).
