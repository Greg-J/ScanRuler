# Lessons

Gotchas moved from `CLAUDE.md`, grouped by the area they bite.

## Upstream PRs and clean worktrees

This file is tracked only on the automation branch and must never enter an upstream PR. Upstream contributor instructions are in CONTRIBUTING.md.

- Never send automation files upstream or mix unrelated fixes into PR #22.

All private runners own ephemeral servers/profiles and close them. Independent clean worktrees are outside the repo, each with real local dependency copies, not node_modules symlinks. Source refs and prior verification details are retained in the ledger. No gk run, helpers, global installs, personal tabs, merge, deployment or CLA signature.

## Browser tests and scan fixtures

- The existing browser-test failures were reproduced before edits; repair native keyboard/mouse simulation without weakening product assertions.
- Optional private scan tests are skipped here. Never claim real-scanner accuracy or hardware compatibility.

## Greenskeeper and session state

- The run is not active until `gk run status` reports RUNNING. A registered hub project is not proof of a running worker.
- Read the current ledger and PR status rather than repeating historic test counts as current facts.
