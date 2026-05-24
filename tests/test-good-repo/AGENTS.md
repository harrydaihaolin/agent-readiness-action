# AGENTS.md — test-good-repo

A minimal sample repo used to smoke-test `agent-readiness-action`.

## Canonical commands

| Task | Command |
|---|---|
| Test | `make test` |
| Run | `python -m good.cli` |

## CI and the feedback loop

**CI is part of the feedback loop.** After you push or update a PR, **monitor GitHub Actions / workflow runs and check results**. When **CI fails**, read the logs, **fix the root cause**, and push follow-up commits. Do not stop while checks are red or ignore failing workflows.

## Do-not-touch

- `Makefile` targets are referenced by the parent action's CI matrix.
