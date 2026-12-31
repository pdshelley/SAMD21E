# AGENTS.md

Current stage: Simple blink, requires LED added to A0. Builds and uploads via USB with bossac. Built and tested with the Adafruit QT Py SAMD21.

## Layout

| Path | Role |
| --- | --- |
| `Sources/Application` | TODO: describe |
| `Sources/Support` | TODO: describe |
| `docs/RepoActions.md` | Deploy, rollback, health checks |
| `docs/CI.md` | Continuous integration |


## Storage

TODO: describe where SAMD21E keeps its data, or say that it keeps none.

## Build and test

```bash
# TODO: build and test commands
```

Run only the checks for the area you changed. GitHub-hosted CI runs the repo checks.

## Pull requests

- Branch from current `main`. One PR per task. Do not merge.
- Production merges are merge commits, not squash, unless the user asks otherwise.
- Keep diffs focused. Do not rewrite unrelated code.
- Update this file when the layout, storage, or conventions change.

## Conventions

- TODO: list the rules and behavior that must not change in SAMD21E.
- Swift is the preferred language. Keep tools simple to run and maintain.

## Deploy

Do not deploy unless asked.
Public repositories are built on Pondermatic as `repokitbuild` after merge. Do not register a self-hosted runner.

```bash
ship-pr SAMD21E <PR-number>
```

After deploy, check the status output. See `docs/RepoActions.md`.

## Do not touch

- Live data
- Pondermatic CI runner install, LaunchAgents, or Colima disk unless the task is CI/runner work
- nginx, TLS, or host networking
- Secrets, tokens, passwords, or `.env` values
