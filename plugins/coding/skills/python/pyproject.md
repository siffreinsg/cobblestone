# pyproject.toml

A project with no dev tools starts with `uv add --dev ruff mypy pytest`, then takes the ruff, mypy and pytest settings `SKILL.md` gives.

The `src/` layout, when the rule on flat scripts in `SKILL.md` says to move:

```
src/<pkg>/__init__.py  tests/test_*.py  pyproject.toml
```

It adds two keys to the `[tool.pytest]` table:

```toml
pythonpath = ["src"]
testpaths = ["tests"]
```
