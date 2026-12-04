---
name: feature-workflow
description: Required workflow for any server/client code change in this repo — write a plan doc, write tests, implement, then validate by running tests/lint/format through Makefile targets only
triggers:
  - user
  - model
allowed-tools:
  - read
  - grep
  - glob
  - edit
  - write
  - exec
---

# Feature Workflow

Invoke this before writing or modifying any code in `server/` or
`client/`. These steps are mandatory, in order.

## 1. Write the plan first

For non-trivial changes, create or update `plans/<slug>.md` before
touching code. Follow the `specs-and-plans` skill for naming, the
`Status:` field, and lifecycle. Trivial fixes (typos, one-line bugs) may
skip the plan file.

## 2. Write tests before the implementation

- **Server (pytest):** tests live under `server/tests/` — one file per
  controller in `server/tests/controller/` (e.g.
  `test_generate_routes.py`), utilities in `server/tests/test_utils.py`.
  Tests mock the MLX models, so they run anywhere (no Apple Silicon or
  model download needed).
- **Client (vitest):** tests live alongside source in
  `client/src/**/__tests__/` (e.g. `client/src/api/__tests__/generate.test.js`).
- For bug fixes, write a test that fails before the fix (red), then make
  it pass (green).

## 3. Implement

- **Server:** FastAPI routes under `server/app/controller/`, domain logic
  as singleton services in `server/app/service/`, helpers in
  `server/app/utils.py`. Match existing style — ruff + black enforced by
  pre-commit.
- **Client:** source under `client/src/` (Vite). Match existing module
  structure; eslint + prettier enforced by pre-commit.

## 4. Validate — always via `make`

Run tests, lint, and format ONLY through Makefile targets. Never call
`pytest`, `vitest`/`npm test`, `ruff`, `black`, `eslint`, `python`, or
`pip` directly:

```bash
make server/test     # pytest + env setup
make client/test     # npm install + vitest
make server/lint     # ruff --fix
make server/format   # black
```

All four must pass before a change is considered done or committed —
this is the project's commit gate.

## Environment rules

- Dependencies are installed ONLY by `make server/setup`, which runs pip
  inside the repo's direnv-managed venv (`.direnv/python-3.13`). Never
  run `pip` against the Homebrew/desktop Python; never create throwaway
  venvs.
- In a worktree where `.direnv` is not bootstrapped, put the main
  checkout's venv on `PATH` first, then run `make` normally:

  ```bash
  PATH="/Users/kaleb/Documents/Code/tts/.direnv/python-3.13/bin:$PATH" make server/test
  ```

- MLX generation requires Apple Silicon — real-audio verification runs on
  the local Mac via `make clone` / `make design` / `make interactive`.
- Workflow constraints: no auto-commit/push; stage changes and present
  the diff for review; commit only on explicit approval.
