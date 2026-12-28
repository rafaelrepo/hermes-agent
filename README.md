# rafaelrepo/hermes-agent — personal working fork of [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

This fork doubles as the **local source install** of Hermes Agent on the maintainer's machine
(`~/.hermes/hermes-agent` is the running install; `origin` = upstream, `fork` = this repo).
The local delta over upstream is a set of touch/foldable UI fixes, developed and verified on a
Samsung Galaxy Z Fold 8 Ultra (HermesTauri webview over the Desktop-workspace webapp).

They are proposed upstream in **[NousResearch/hermes-agent#177464](https://github.com/NousResearch/hermes-agent/pull/177464)**.
Once that PR lands, the delta below is upstream and the fork-local branches/README here can be deleted.

## Delta over upstream

Merged into `main` on 2026-12-28 (merge of `feat/kanban-specify-decompose-buttons`; the delta
commits below are unchanged). `main` is the fork's integration branch and what the local install
tracks; `feat/kanban-specify-decompose-buttons` is kept as the head branch of PR #177464.
Hashes are as of the rebase onto upstream `main` @ `3948b97af66` (2026-12-27) and change on every rebase.

| Commit | Change |
|---|---|
| `ae6d9b73535` | `fix(webapp): widen the model menu and make per-row effort reachable by tap` — wider model-catalog popup on narrow viewports and coarse-pointer-sized tap targets for the per-row reasoning-effort control |
| `8110903a847` | `feat(desktop): surface specify/decompose in the kanban create and edit windows` — the triage-only Specify/Decompose auxiliary passes become reachable from the board UI: new-task dialog offers *Create & specify* / *Create & decompose* when the target lane is Triage; the card drawer shows the actions on Triage cards (backend only accepts the passes there, hence the gating) |
| `a554157c165` | `fix(desktop): keep the portal nav resize handle alive on touch devices` — `touch-action: none` on the 6px handle (Android fired `pointercancel` mid-drag) plus a ~48dp invisible hit band on coarse pointers; e2e test asserts `touch-action: none` |

Touch-target conventions follow what the codebase already uses elsewhere
(`@media (hover: none), (pointer: coarse)` hit bands; `touch-none` on the tree-split sash).

Fork-local refs, consolidated 2026-12-28: `fix/model-menu-width-and-touch-effort`,
`fix/portal-nav-touch-resize` (local and fork), and `backup/pre-rebase-feat` were deleted —
their content lives on in the delta commits above. `main` is no longer a stale sync point:
it is now the integration branch (this file + the delta).

## Applying the delta to a local install

Both UI surfaces build from this checkout:

- **Phone / tailnet webapp:** `pnpm --dir apps/desktop run build:webapp` (needs Node ≥ 26).
  Static assets serve fresh from disk — no gateway restart; reload the app.
- **Desktop app:** `pnpm --dir apps/desktop run pack`, then restart the desktop app.

`hermes update` replaces the checkout and wipes local patches — re-apply by rebasing onto the
new upstream (commands below) or by cherry-picking the PR's commits.

## Syncing with upstream

Integration branch (`main`, what the local install runs) — merge, don't rebase:

```bash
git checkout main
git fetch origin main
git merge origin/main            # resolve conflicts here, once
git push fork main
```

PR branch (`feat/kanban-specify-decompose-buttons`, head of #177464) — keep it rebased:

```bash
git fetch origin main
git rebase origin/main feat/kanban-specify-decompose-buttons
git push --force-with-lease fork feat/kanban-specify-decompose-buttons   # PR #177464 follows
```

## Housekeeping

- `agent/repetition_guard.py.before-disable` (untracked, deliberately not committed) is a local
  leftover backup from disabling the repetition guard.
- Upstream documentation: https://hermes-agent.nousresearch.com/docs