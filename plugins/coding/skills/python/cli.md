# CLI

## Rules

1. Scaffold from the parent directory with `uv init --package --python <version> <name>`, `<version>` the one in `.python-version`, then add `src/<pkg>/__main__.py` with `raise SystemExit(main())`, so `python -m <pkg>` keeps the exit code.
2. Move the generated `main` from `__init__.py` to `cli.py` and point `[project.scripts]` at `<pkg>.cli:main`.
3. `cli.py` parses argv with argparse and calls the logic modules. Logic takes values and returns values.
4. `main(argv: list[str] | None = None) -> int` returns the exit code: 0 on success, 1 on a runtime error, 2 on a usage error. argparse raises `SystemExit` on a usage error and on `--help`: catch it around `parse_args` and return its code.
5. Results go to stdout. Errors and diagnostics go to stderr.
6. Randomness and the clock are parameters (`random.Random`, a `now` callable), so a test passes a seed or a fixed time.
7. Tests call `main([...])` in-process and read `capsys`. One subprocess test runs the installed entry point.
8. Table-shaped cases (grammar, input to output) live in one `pytest.mark.parametrize`.
9. Properties (a value always in range, a round trip) use Hypothesis, a dev dependency to name in the Brief.
10. The scaffold commit carries the pytest config and one green test, before any feature.
