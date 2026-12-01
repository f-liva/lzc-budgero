# Runtime hooks for non-browser clients (upstream PR 2) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** add to `@budgero/runtime` the opt-in hooks a non-browser client needs to read a space, with no behaviour change for the app.

**Architecture:** port the fork's runtime commits U1, U3a (read part), U3b, U3c and the space-catalog error classes onto PR 1's branch, each as one reviewable commit with its tests. Every hook is optional on `RuntimeCoordinatorDeps` / `SyncTransportDeps`; absent, the code path is today's. The shared mutation pipeline (U6) is not here: only writes use it (checked: `packages/headless/src/startup.ts:427`, the WriteEngine), so it goes to PR 4.

**Tech Stack:** TypeScript 5.6, Vitest 4, pnpm workspaces.

**Spec:** `docs/superpowers/specs/2026-12-01-budgero-headless-upstream-design.md` ("PR 2 — runtime hooks").

## Global Constraints

- Base: branch `feat/ops-package` (PR 1) in `~/Progetti/budgero-wt-ops`, HEAD `7f87b9a5`. New worktree `~/Progetti/budgero-wt-hooks`, branch `feat/runtime-hooks` from `feat/ops-package`. If PR 1 is rebased before this runs, rebase this branch on it.
- Source of the code: fork worktree `~/Progetti/budgero-wt-headless` (read-only), commits `317cde5b` (U1), `133012be` (U3a), `f4e11956` (U3b), `015d9c75` (U3c), `17017d1b` (runtime part only). Port by `git cherry-pick -n` + conflict resolution, or by hand where a cherry-pick drags headless files; never copy files from `packages/headless`.
- Every new dep/hook is optional; with none passed, behaviour is byte-for-byte today's: all pre-existing runtime and app tests pass unmodified (only additive test changes allowed, except the `space-catalog-service.test.ts` assertions the error classes refine).
- Out of scope (PR 4, writes): U6 pipeline (`d636f28b`), `allowUpload`, `onMutationAck`, `onMutationNacked`, `receiveIdle`, U2 (`d660e9eb`), `ceb98351`. Leave them out entirely, including from types.
- In scope from U3a: `halt(reason)` on `RuntimeCoordinator` and `isHalted` on `DatabaseSyncDeps` (a reader halts when its cache can no longer move forward). Ruling for the executor: if `halt` cannot be separated cleanly from the out-of-scope parts of `133012be`, port it by hand.
- No headless code, no mention of a specific deployment (Lazycat, NAS, Ambrogio) in code, comments or commits. Comments in code say "non-browser client" or "headless client".
- Commits: terse conventional, one per hook group, no AI attribution, no `Co-Authored-By`. No push, no PR (both wait for PR 1 to merge and Federico's go).

## Review Focus

1. A hook throws: `onRestoreCompleted` and `onQuarantined`/`onRemoteApplySucceeded` must not break the receive chain (only logged); `onRemoteApplyFailed` throwing aborts the chain as its doc says. Task 3 and 4 tests pin both.
2. `halt()` while a catch-up or a restore is in flight: no later upload, restore or reconnect; the database stays readable. Task 2 test.
3. External key for a space the user cannot open: `NoWorkspaceToActivateError`, not a generic error or a silent fallback to the master password. Task 1 test.
4. Upstream v1.23's own changes in the same files (`08870d97` snapshot capture during replay, `2232d87e` stuck-session backoff) keep working with hooks present: their tests run unmodified and still pass. Task 5 Step 1.
5. The app is untouched by this PR: `git diff --stat` shows no file under `packages/app`, and `test:app` count equals the Task 0 baseline. Task 5 Step 1.

---

### Task 0: Worktree and baseline

- [ ] **Step 1:** `git -C ~/Progetti/budgero worktree add -b feat/runtime-hooks ~/Progetti/budgero-wt-hooks feat/ops-package`; `CI=true pnpm install --frozen-lockfile`; `pnpm run build:core && pnpm run build:runtime`.
- [ ] **Step 2:** Baseline to the ledger: `pnpm --dir packages/runtime run test` (files/tests), `pnpm run test:ops`, `pnpm run test:app`, `pnpm run type-check:all`, `pnpm run lint:runtime`. Expected green; PR 1 measured runtime 50 files / 414 tests, ops 29/209, app 359/2459 (node 22).

### Task 1: External space key (U1) and space-catalog errors

**Files:** `packages/runtime/src/key-vault/{key-vault.ts,index.ts}`, `key-vault.external.test.ts` (new), `coordinator/{runtime-context-factory,runtime-coordinator-types,runtime-coordinator,runtime-lifecycle-service,space-activation-service,space-catalog-service}.ts`, `coordinator/index.ts`, `coordinator/space-catalog-service.test.ts`, `src/index.ts`.

**Interfaces — Produces:**
- `RuntimeCoordinatorDeps.spaceKeySource?: { spaceId: string; key: Uint8Array }`
- `KeyVaultDeps.externalKey?: { spaceId: string; key: Uint8Array }`; `KeyVault.externalSpaceId: string | null`; `class ExternalKeyMismatchError extends Error` (exported from `@budgero/runtime`).
- `class NoWorkspaceToActivateError`, `class WorkspacesOfflineError` (with `cause: 'offline'`) exported from `@budgero/runtime`; `WorkspacesOfflineError.message` stays `'Unable to load workspaces while offline.'`.

- [ ] **Step 1:** Cherry-pick `317cde5b` with `-n`; resolve the conflict in `runtime-coordinator-types.ts` (keep upstream v1.23's additions and add `spaceKeySource`). Port only the `packages/runtime` hunks of `17017d1b`.
- [ ] **Step 2:** Run `pnpm --dir packages/runtime exec vitest run src/key-vault src/coordinator/space-catalog-service.test.ts`. Expected: the fork's tests pass, including "external key for another space ⇒ ExternalKeyMismatchError" and "no master password is asked when an external key is set". Add if missing: `prepareInitialSpace` with an external key whose space is not in the accepted list rejects with `NoWorkspaceToActivateError` (Review Focus 3).
- [ ] **Step 3:** Full runtime suite: pre-existing tests unchanged and green.
- [ ] **Step 4: Commit** `feat(runtime): external space key source for non-browser clients`.

### Task 2: `halt()`

**Files:** `coordinator/{runtime-coordinator,runtime-context-factory,runtime-coordinator-types}.ts`, `database-sync/database-sync.ts`, `types/interfaces.ts`, `coordinator/headless-hooks.a.test.ts` → rename `coordinator/halt.test.ts`.

**Interfaces — Produces:** `RuntimeCoordinator.halt(reason: string): void`; `DatabaseSyncDeps.isHalted?(): boolean`.

- [ ] **Step 1:** Port from `133012be` only `halt`, `isHalted` and the `halted` field. Port the tests "halt() ⇒ handleCatchUpUnsafe is a no-op and later restores/uploads do nothing" and "halt() clears an armed remote-blob retry so it never fires again"; drop the `allowUpload`, `onMutationAck`, `onMutationNacked`, `receiveIdle` tests.
- [ ] **Step 2:** Add test `halt() during a catch-up: the database stays open for reads` (Review Focus 2): after `halt`, a query on the active context's database returns rows; no reconnect is scheduled (fake timers advanced 10 min, no new transport).
- [ ] **Step 3:** `pnpm --dir packages/runtime exec vitest run src/coordinator/halt.test.ts` RED before the code, GREEN after; full runtime suite green.
- [ ] **Step 4: Commit** `feat(runtime): halt() stops sync and keeps the database readable`.

### Task 3: Remote-apply failure hooks (U3b)

**Files:** `sync-transport/sync-transport.ts`, `types/interfaces.ts`, `coordinator/{runtime-context-factory,runtime-coordinator-types,runtime-coordinator}.ts`, `sync-transport/headless-hooks.b.test.ts` → rename `sync-transport/remote-apply-hooks.test.ts`.

**Interfaces — Produces** (on `SyncTransportDeps`, passed through `RuntimeCoordinatorDeps`): `skipMutationKeys?(): ReadonlySet<string>`; `onRemoteApplyFailed?(mutation, error, path: 'live' | 'catch_up', precedingVersion: number, willQuarantine: boolean): Promise<void> | void`; `onQuarantined?(mutation, error): void`; `onRemoteApplySucceeded?(key: string): void`; `seedCatchUpFailures?(): Map<string, { version: number; precedingVersion: number }>` — signatures exactly as in `f4e11956`.

- [ ] **Step 1:** Cherry-pick `f4e11956` with `-n`; resolve against `08870d97` and `2232d87e` in `sync-transport.ts` keeping both behaviours.
- [ ] **Step 2:** Tests from the fork pass. Add if missing: `onQuarantined` throwing does not stop the next mutation from applying; `onRemoteApplyFailed` throwing aborts the receive chain and leaves the cursor unmoved (Review Focus 1).
- [ ] **Step 3:** Full runtime suite green; `sync-transport.test.ts` and `sync-transport.auth-backoff.test.ts` unmodified.
- [ ] **Step 4: Commit** `feat(runtime): remote-apply failure hooks`.

### Task 4: Restore hooks (U3c)

**Files:** `coordinator/{runtime-coordinator,runtime-context-factory,runtime-coordinator-types}.ts`, `database-sync/database-sync.ts`, `sync-transport/sync-transport.ts`, `types/{index,interfaces}.ts`, `coordinator/headless-hooks.c.test.ts` → rename `coordinator/restore-hooks.test.ts`.

**Interfaces — Produces:** `type RestoreReason = 'catchup_unsafe' | 'out_of_band'` (exported); `beforeRestore?(info: { reason?: RestoreReason }): Promise<void> | void`; `onRestoreCompleted?(): void`; `RuntimeCoordinator.settledAfterRestore(): Promise<void>` — as in `015d9c75`.

- [ ] **Step 1:** Cherry-pick `015d9c75` with `-n`; resolve.
- [ ] **Step 2:** Fork tests pass. Add if missing: `onRestoreCompleted` throwing is logged and the restore still counts as completed (Review Focus 1).
- [ ] **Step 3:** Full runtime suite green.
- [ ] **Step 4: Commit** `feat(runtime): restore hooks`.

### Task 5: Docs and CI parity

**Files:** modify `packages/runtime/README.md`.

- [ ] **Step 1:** `git diff --stat feat/ops-package..HEAD` lists only `packages/runtime/**` (and later the README). `pnpm run test:app` count = Task 0 baseline.
- [ ] **Step 2:** `packages/runtime/README.md`: a short "Hooks for non-browser clients" section listing each hook from Tasks 1–4, one line each, with its default ("absent ⇒ today's behaviour").
- [ ] **Step 3:** Full web job in `node:22` (as PR 1: install … build_app, plus lint:ops, test:ops, test:tz) on this branch and on `feat/ops-package`. Expected: identical except the runtime count grows by the new tests; `test:tz` and `build:app` fail on both trees for the PR 1 reasons only.
- [ ] **Step 4: Commit** `docs(runtime): hooks for non-browser clients`.
- [ ] **Step 5:** Draft `pr2-runtime-hooks.md` (PR body) in the workspace: what each hook is for in one line, "defaults unchanged" evidence (counts), link to #155; through no-ai-slop then sepia-refactor. Stop; nothing is pushed.
