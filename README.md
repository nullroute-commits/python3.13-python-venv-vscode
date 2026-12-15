# python3.13-python-venv-vscode

A Python project template using a virtual environment (`venv`) and Visual Studio Code.

Targets the latest stable releases (as of December 2026):

| Tool    | Version |
| ------- | ------- |
| Python  | 3.11–3.15 (3.15.3 latest) |
| VS Code | 1.151 |

> The repository name keeps its original `python3.13` prefix; the project supports Python 3.11 through 3.15 (development defaults to 3.15).

## Option 1: Local venv

Requires Python 3.11–3.15 and VS Code 1.151 or newer.

```bash
python3.15 -m venv .venv       # macOS/Linux
py -3.15 -m venv .venv         # Windows
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install --upgrade pip
pip install -e ".[dev]"
pytest
```

Open the folder in VS Code and install the recommended extensions when prompted. The workspace settings in `.vscode/settings.json` point the interpreter to `.venv`.

## Option 2: Dev Container

With Docker and the VS Code **Dev Containers** extension installed, run **Dev Containers: Reopen in Container**. The container uses `mcr.microsoft.com/devcontainers/python:3.15-trixie` and creates `.venv` with dev dependencies automatically.

## Layout

```
.devcontainer/devcontainer.json  Dev Container config (Python 3.15)
.vscode/                         Workspace settings and recommended extensions
.python-version                  Python version for pyenv/uv
pyproject.toml                   Project metadata (requires-python >= 3.11)
src/app/                         Application package
tests/                           pytest tests
```
