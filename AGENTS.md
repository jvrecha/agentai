# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is an empty Python project (`agentai`) initialized with an MIT license. As of initial setup, there is no application code, no dependency files, and no build/test configuration.

### Environment

- **Python 3.12.3** is available system-wide at `/usr/bin/python3`.
- `python3.12-venv` must be installed for virtual environment support (`sudo apt-get install -y python3.12-venv`).
- No dependency manager (requirements.txt, pyproject.toml, etc.) exists yet. When one is added, update the VM update script accordingly.

### Gotchas

- The system Python does not ship with `ensurepip`/`venv` by default on this Ubuntu image; the `python3.12-venv` package must be installed separately.
- No lint, test, or build commands are configured yet. When they are added, update this section.
