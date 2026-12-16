---
name: python
description: How Python is written and checked in my projects. Use when writing or changing Python, adding a dependency, or starting a Python project or command-line tool.
---

# Python

Read `cli.md` next to this file when the code parses command-line arguments, and `pyproject.md` when starting a `pyproject.toml` or moving to `src/`. A repo's own conventions win over these rules.

## Tools

- uv owns packages, venvs and interpreters: `uv add`, `uv sync`, `uv run`. Commit `uv.lock`. A fresh worktree runs `uv sync` first.
- Pin the interpreter in `.python-version` and set `requires-python = ">=<that version>"`. A new project takes the newest stable CPython in `uv python list`.
- Add a dependency with `uv add` (`--dev` for tools), so uv writes the current lower bound. Reach for the standard library first, then an installed dependency, then a new one after asking.
- The tools are ruff, mypy and pytest. ruff starts from `[tool.ruff.lint] select = ["E", "F", "I", "B", "UP", "SIM", "RUF"]`. mypy runs `strict = true` on new code; existing code starts non-strict and tightens module by module. pytest config lives in `[tool.pytest]` with `strict = true` and `filterwarnings = ["error"]`.
- Before each commit: `uv run ruff format`, `uv run ruff check`, `uv run mypy .`, `uv run pytest`.
- When `~/.claude/hooks/ruff-format.sh` is registered, it runs ruff on every file you write: re-read a file before editing it again, and add an import in the same edit as its first use.

## Code

- A script that is not a package stays flat (`main.py`, `test_main.py`) until about eight modules, then moves to `src/` in one commit.
- Public functions get a one-line docstring. Type hints carry the types.
- pytest fixtures, plugins and coverage thresholds come only when a test needs them.
- `pyproject.toml`'s `description` is the README's one-line description.
