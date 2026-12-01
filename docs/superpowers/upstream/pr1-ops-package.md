refactor: move the op-code registry into a `@budgero/ops` package

Part 1 of the headless client in #155: the ops move into their own package, as you suggested there, so a non-browser client can run them without importing from the app. Code moves only; nothing changes for users.

## What moved

From `packages/app/src/shared/mutations/` to `packages/ops/src/`: `op-code-registry.ts`, `op-code-registry/**` and `legacy-format.ts`, with `git mv`, so `git log --follow` keeps their history. 28 specs that need nothing from the app moved with them.

`UndoStore`, `useMutationHistory`, the fuzz and undo-integrity harnesses and 23 specs stay in the app, because they use React, zustand, react-query or other app modules. Those specs now import from `@budgero/ops`.

## How the registry gets its runtime

The registry used to read `getRuntime()` from `@shared/runtime/global`. It now reads its own holder in `@budgero/ops/runtime`, typed on the two methods it calls (`services()`, `mutationsRouter()`). The app's `setRuntime` fills both, so `getRuntime()` in the app is unchanged. Specs that mocked `@shared/runtime/global` to feed the registry now mock `@budgero/ops/runtime` with the same factory.

## Package shape

`@budgero/ops` is private and consumed as source: `exports` point at `src/`, and the app resolves it through the same alias/`paths` pattern it uses for core. No build step, so the CI order is unchanged. The three files that use `@lingui/core/macro` keep it. The app's `lingui.config.ts` and `scripts/i18n/sweep.mjs` now also read `../ops/src`, so extraction and the sweep cover the same strings as before. The catalogs change only in `#:` source references.

Tooling:

- root scripts `type-check:ops` (part of `type-check:all`), `lint:ops`, `test:ops` (also under `test:tz`);
- the CI web job runs `lint:ops` and `test:ops`, and `scripts/ci/changes.mjs` treats `packages/ops/` like the other shared packages;
- a lint-staged entry for `packages/ops`;
- `selfhost.Dockerfile` and `app.Dockerfile` copy the package.

## Checks

I ran these checks on this branch and on `master` (d31cbd46):

| | master | this branch |
|---|---|---|
| test:app | 403 files, 2796 tests | 375 files, 2589 tests |
| test:ops | n/a | 29 files, 209 tests (207 moved, 2 new) |
| test:core, runtime test | 139/1631, 50/414 | same |
| type-check:all, lints, i18n:check, i18n:sweep | pass | pass |
| vite build | pass | pass |

Next PRs, following the plan I posted in #155: the runtime hooks a non-browser client needs (opt-in, defaults unchanged), then the headless package read-only with a Dockerfile and a self-host guide, then writes.
