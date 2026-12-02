feat(runtime): opt-in hooks for non-browser clients

Part 2 of the headless client in #155, after #167: what a client without a UI needs in `@budgero/runtime` to join a space and read it. Every new field on `RuntimeCoordinatorDeps` is optional and the web app passes none of them. No file outside `packages/runtime` changes.

## What it adds

- `spaceKeySource`: the client is given the raw key of one space instead of a master password. The key vault serves only that key and activates only that space. A space the user can't open fails with `NoWorkspaceToActivateError` instead of falling back to the master password. The key is never persisted, uploaded or logged. In this mode the local database is not encrypted at rest; the README says so.
- `halt(reason)`: stops sync for the coordinator's lifetime and keeps the database open for reads. A restore that is already downloading doesn't run, and a later `init` or `switchSpace` doesn't reconnect.
- Remote-apply hooks (`skipMutationKeys`, `onRemoteApplyFailed`, `onQuarantined`, `onRemoteApplySucceeded`, `seedCatchUpFailures`): the client records a mutation it can't apply and decides what to do before the cursor moves. If an observer hook throws, later messages still apply.
- Restore hooks (`beforeRestore`, `onRestoreCompleted`) and `settledAfterRestore()`: the client keeps its own state in step with a snapshot restore.
- `ExternalKeyMismatchError`, `NoWorkspaceToActivateError` and `WorkspacesOfflineError` are exported, so callers can tell these failures apart. `WorkspacesOfflineError` keeps the old message.

The runtime README gets a "Hooks for non-browser clients" section, one line per hook.

## Checks

The web job's steps in `node:22`, this branch against #167 (base before the rebase); after rebasing on `master` (403823fc) the runtime suite still differs by the same 26 tests:

| | base | this branch |
|---|---|---|
| runtime test | 50 files, 414 tests | 54 files, 440 tests |
| runtime test, rebased on 403823fc | 50 files, 416 tests | 54 files, 442 tests |
| test:core, test:ops, test:app | 1631, 209, 2589 | same |
| type-check:all, lints, i18n:check, i18n:sweep | pass | pass |

The existing runtime tests run unmodified, including `sync-transport.test.ts` and `sync-transport.auth-backoff.test.ts`, which cover the v1.23 changes in the same files. The only exception is `space-catalog-service.test.ts`, where the offline case now also checks the error class. `test:tz` and `build:app` fail on both trees for the same reasons as in #167. I ran both trees at once, and two tests hit the 5 s timeout under that load: one in core on both trees, one UI test in the app on this one. Both pass when run alone, and this branch touches neither package.

Next: the headless package itself, read-only, with a Dockerfile and a self-host guide.
