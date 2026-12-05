# AGENTS.md: pbi-atelier

The operating contract for every agent in this repository is `CLAUDE.md` (this repo is a Claude Code template, and its scripts and skills refer to that file by name). Read `CLAUDE.md` first, then `GETTING-STARTED.md`. The lifecycle state lives in `project/project-state/status.yaml`; the daily driver is `/next`.

Rules that apply here as everywhere in DogodaBjorn repos: no commits, pushes or publishing without Björn's explicit yes; no secrets in the repo; no em dashes in prose. Map of all repos: https://github.com/DogodaBjorn/workspace (private).

## Desktop runner

- A task signed with Björn's code in the desktop runner counts as his yes to commit on its own branch `runner/task-<no>`, push that branch and open a pull request. Merging, and any live action at a client, happen only after his separate approval with his code. Never push `main` or `master` directly.
