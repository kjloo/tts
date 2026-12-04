# Qwen3-TTS Project Agents Guide

## Overview
Open-source text-to-speech generation tool optimized for Apple Silicon (MLX) using Qwen3 models. Supports voice cloning and voice design with MP3 output.

## Project Setup

### `make setup`
Installs system-level `ffmpeg` (via Homebrew if available) and all Python dependencies from `requirements.txt`.

```bash
make setup
```

### Manual dependencies
```bash
brew install ffmpeg   # system encoding
direnv allow          # runs .envrc: builds the .direnv/ venv (pyenv Python 3.13) and installs requirements.txt
```

## Running the Project

### Interactive CLI (recommended)
```bash
make interactive
```

### Voice Cloning Mode
```bash
make clone NAME="SpeakerName" REF="label" TEXT="phrase to say"
```

### Voice Design Mode
```bash
make design INST="voice description" TEXT="phrase to say"
```

### Playback last generated track
```bash
make last
```

### Cache cleanup
```bash
make clean
```

## Development / Server

### Start FastAPI server
```bash
make server/run
```
Runs `uvicorn app.main:app` on `0.0.0.0:8000` with auto-reload.

### Lint code
```bash
make server/lint
```

### Format code
```bash
make server/format
```

## Development / Client

### Install client dependencies
```bash
make client/setup
```

### Run client dev server
```bash
make client/run
```
Runs the Vite dev server (Vite on `http://localhost:5173`, proxied to server `localhost:8000`).

### Build client for production
```bash
make client/build
```

### Run client tests
```bash
make client/test
```
Runs Vitest under `client/`. Client unit tests live alongside source in `client/src/api/__tests__/` (and similar).

### Clean client
```bash
make client/clean
```

## Notes
- All Makefile targets are defined in the project `Makefile`.
- The server listens on port 8000 by default.
- Output MP3 files are saved under `output/`.

## Testing
- Run `make test` (or `pytest` under `server/`) to verify all unit tests pass before committing.
- Each controller has its own test file in `server/tests/controller/` (e.g., `test_language_controller.py`).
- Run `make client/test` (or `npm test` under `client/`) to verify client unit tests pass.
- **Development requires that both server and client tests pass before committing.**
- Lint (`make server/lint`) and format (`make server/format`) also run as part of the test gate.

## Workflow Constraints
- **Do not auto-commit or auto-push changes** unless explicitly instructed by the user.
- Stage changes with `git add` and present the diff for review before committing.
- Wait for explicit approval before running `git commit` or `git push`.

## Agent Operations (Devin)
- **GitHub:** Use the `gh` CLI (already authenticated as the repo owner on the local Mac) for creating, editing and commenting on PRs. The Devin GitHub integration does not have PR write access to this repo.
- **Where to test:** MLX generation only runs on Apple Silicon. Real-audio checks and running the server must happen on the local Mac checkout. Unit tests mock the models, so they run anywhere.
- **Test environment:** The repo's supported Python environment is the direnv-managed virtualenv (`.direnv/python-3.13`, created by `.envrc` from the pyenv-installed Python) — never the Homebrew/global Python. With direnv active, `make` targets already run inside it. Keep it updated with `make server/setup` (installs `requirements.txt` into the repo env; `.envrc` also re-syncs automatically when `requirements.txt` changes). If FastAPI `TestClient` fails with `Client.__init__() got an unexpected keyword argument 'app'`, the command ran outside the repo venv — re-enter the directory so direnv loads (or prefix with `direnv exec .`) and re-run `make server/setup`. Do not install packages into the global Python or create throwaway venvs.
- **Minimize approval prompts:** Batch local-machine commands into as few invocations as possible, and clean up temporary files and worktrees in the same step.
- **Evidence over guesses:** Verify a fix with a measurement (e.g. same-seed before/after comparison) before keeping it. Remove changes that do not measurably help, especially ones that add complexity.
- The Workflow Constraints above (no auto-commit/push, stage and show the diff, wait for approval) still apply.
