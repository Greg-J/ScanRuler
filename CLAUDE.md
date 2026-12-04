# ScanRuler local checkout

## What this is
Audience: Hosted for others. Fixes must work across supported browsers and systems.

Upstream: https://github.com/CNCKitchen/scanruler
Review baseline: 2cd89c6 (0.9.2), cloned 2026-10-31.

## Settled
The few decisions every task here depends on. The dated record, with reasons: docs/decisions.md. Do not relitigate.
- Apply the supplied design system (`new-design-system/`) across every workspace while preserving all measurement and modeling capabilities; never substitute a partial reskin.
- Keep dark mode on a near-black canvas and charcoal chrome across all workspaces with readable text, focus and geometry contrast.
- Build only genuine product value: no speculative features, unsupported geometry features or cloud services without review.
- Protect measurements and saved projects before startup speed or cosmetic polish.
- Publish upstream bug-fix PRs and the separate draft design PR to `CNCKitchen/scanruler` under `Greg-J` from clean branches with no automation metadata.
- Keep local review servers stopped unless requested, and run no GPU or timing jobs while awaiting a handoff reply.

## Taste and quality bar
Repairs require reproductions and performance work requires measurements. All six workspaces share the supplied design system, darker dark mode, guided measurement, shared 2D selection and keyboard body-tree controls.

## Builds and review copies
Saved production review copy: `e2e-out/review/build-03` (source `0597026`). Current-upstream design port (0.9.4): `/tmp/scanruler-pr-design-20261101`. All local review servers (ports 5198, 5199, 5200) are stopped.

## Authority here
Local branch: `automation/scanruler-improvements` on `origin`. Clean upstream PRs go to `CNCKitchen/scanruler` under `Greg-J` only (`CONTRIBUTING.md`, `.gk-docs/reference/runbooks/run-and-publication.md`). During an active `gk run`, source paths belong to the supervisor and other sessions work in isolated worktrees.

## Never do here
- Never deploy or alter production.
- Never merge upstream or sign the upstream CLA on Greg's behalf.
- Never include `CLAUDE.md` or `.gk-docs/` automation files in an upstream PR.
- Never enable paid model fallback, start unapproved helpers, or touch another repo or personal browser profile.

## Verify
Run the check for what you changed, once. Command notes: `docs/verify.md`.
| Changed | Run |
|---|---|
| Core logic or unit behavior | `npm test -- --maxWorkers=2` |
| MCP server (`mcp/`) | `npm --prefix mcp test` |
| Types or production bundle | `npm run build` |
| Specific browser workflow | Matching `npm run e2e:<suite>` script in `package.json` |
| Full gate (`.greenskeeper.json`) | `bash scripts/prepare-verification.sh && npm test -- --maxWorkers=2 && npm --prefix mcp test && npm run build && npm run e2e:ci` |
- Not proven by these: private scan fixtures, Safari/Firefox, physical scanner/SpaceMouse/touch/pen, and human novice testing.

## Services and key names
- Upstream GitHub repo: `CNCKitchen/scanruler`; PR author account: `Greg-J`.
- Greenskeeper project slug (stopped locally): `scan-ruler` in `.greenskeeper.json`.
- No cloud service credentials or paid API keys are used here.

## Traps
The ones that bite any task here. The rest, by area: docs/lessons.md.
- `CLAUDE.md` and `.gk-docs/` exist only on the automation branch; never let them enter an upstream PR.
- Clean worktrees for upstream PRs or benchmarks must live outside the repo with real local dependency copies, never `node_modules` symlinks.
- Private browser test runners must own ephemeral servers and browser profiles and close them on exit.
- Fake-worker unit tests do not prove real browser behavior; verify worker, render and persistence changes in a real browser.
- Optional private scan fixtures are skipped here; never claim real-scanner accuracy or hardware compatibility.
- Check the live ledger and PR status rather than repeating historic test counts or PR states as current facts.

## Where to read more
| Topic | File |
|---|---|
| Greg's dated decisions and moved handoff/loop history | `docs/decisions.md` |
| Traps, by area (upstream PRs and clean worktrees, browser tests and scan fixtures, Greenskeeper and session state) | `docs/lessons.md` |
| Verification commands and runner notes | `docs/verify.md` |
| Upstream contributor instructions | `CONTRIBUTING.md` |
| Automation docs index | `.gk-docs/README.md` |
| Bounded value-improvements ledger | `.gk-docs/planning/value-improvements-ledger.md` |
| Design overhaul coverage matrix | `.gk-docs/planning/design-adoption-matrix.md` |
| Run and upstream PR publication runbook | `.gk-docs/reference/runbooks/run-and-publication.md` |
| Build 03 review notes and draft PR #71 notes | `.gk-docs/reference/design-build-03.md`, `.gk-docs/reference/design-upstream-pr.md` |
| Guided workflow assessment | `.gk-docs/reference/novice-workflow.md` |
