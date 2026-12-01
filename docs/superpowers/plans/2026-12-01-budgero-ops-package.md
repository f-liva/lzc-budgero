# `@budgero/ops` package (upstream PR 1) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** move the op-code registry out of `packages/app` into a new workspace package `@budgero/ops`, with no behaviour change, so a non-browser client can use it without reaching into the app.

**Architecture:** `packages/ops` holds `op-code-registry.ts`, `op-code-registry/**` and `legacy-format.ts`, consumed as TypeScript source (no build step). The registry reads the runtime through `@budgero/ops/runtime` (`setRuntime` / `getRuntime`), which the app's own `setRuntime` feeds. Specs that need nothing from the app move with the code; the rest stay in the app and import from `@budgero/ops`.

**Tech Stack:** pnpm workspaces, TypeScript 5.6, Vite/Vitest 4, Lingui macros (babel), ESLint 9, GitHub Actions.

**Spec:** `docs/superpowers/specs/2026-12-01-budgero-headless-upstream-design.md` (section "PR 1 — `@budgero/ops`").

## Global Constraints

- Repo: upstream `tombadilo-bombadilo/budgero`, base `origin/master` = `15d064b5` (v1.23.1). Work in a new worktree `~/Progetti/budgero-wt-ops` (from the clone `~/Progetti/budgero`), branch `feat/ops-package`.
- Package: name `@budgero/ops`, `"private": true`, `"license": "AGPL-3.0-only"`, `"type": "module"`, version `1.0.0` (as `@budgero/runtime`).
- No behaviour change: every test that exists at base still exists and passes; app + ops test counts after = app count before.
- `@budgero/ops` never imports from `packages/app` (no `@shared/*`, `@pages/*`, `@widgets/*`, `@features/*`, React, zustand, react-query), including its specs.
- Lingui messages are unchanged: `pnpm run i18n:extract` produces no diff in `packages/app/src/locales/**` other than source-reference comments, and `i18n:check` / `i18n:sweep` stay green and still cover the moved files.
- Commits: terse conventional (`refactor(ops): …`, `build(ops): …`, `ci: …`), no AI attribution, no `Co-Authored-By` trailer.
- No push, no PR, no issue comment: those need Federico's go and the maintainer's reply on #155.

## Review Focus

1. A spec that used to `vi.mock('@shared/runtime/global')` to feed the registry now silently tests nothing (mock no longer reaches the registry): the registry must see the mocked runtime. Pinned by Task 2 Step 5 (count of mocks that reach it) and the test-count invariant.
2. Lingui strings in the three moved files (`op-code-registry/shared.ts`, `domains/accounts.ts`, `domains/transactions.ts`) drop out of extraction or the sweep: Task 3 Step 2.
3. Two module instances of the registry or of `runtime.ts` (one via alias, one via the package symlink) make `setRuntime` in the app invisible to the registry at runtime: Task 2 Step 6 (app boots, an op executes in the built app).
4. Docker builds (`selfhost.Dockerfile`, `app.Dockerfile`) miss `packages/ops` and fail in release: Task 1 Step 6.
5. CI skips web checks for a PR that only touches `packages/ops`: Task 1 Step 4.

---

### Task 0: Worktree and baseline

- [ ] **Step 1:** `git -C ~/Progetti/budgero fetch origin && git -C ~/Progetti/budgero worktree add -b feat/ops-package ~/Progetti/budgero-wt-ops origin/master`; `pnpm install --frozen-lockfile` inside it.
- [ ] **Step 2:** Record the baseline into the ledger: `pnpm run build:core && pnpm run build:runtime`, then `pnpm run test:app` (passed/skipped/todo counts and test-file count), `pnpm run type-check:all`, `pnpm run lint:app`, `pnpm run i18n:check`, `pnpm run i18n:sweep`. Expected: all green (same as U2 gate 2 baseline: app 2656 passed). Keep `packages/app/src/locales/en/messages.po` as `baseline-en.po` in the workspace.

### Task 1: Package skeleton, runtime holder, wiring in tooling and CI

**Files:**
- Create: `packages/ops/package.json`, `packages/ops/tsconfig.json`, `packages/ops/eslint.config.js`, `packages/ops/vitest.config.ts`, `packages/ops/vitest.setup.ts`, `packages/ops/README.md`, `packages/ops/src/runtime.ts`, `packages/ops/src/runtime.spec.ts`
- Modify: root `package.json` (scripts), `.github/workflows/ci.yml`, `scripts/ci/changes.mjs`, `scripts/ci/changes.test.mjs`, `selfhost.Dockerfile`, `app.Dockerfile`, `pnpm-lock.yaml`

**Interfaces:**
- Produces: `@budgero/ops/runtime` →
  ```ts
  export interface OpsRuntime { services(): Services; mutationsRouter(): unknown }  // Services from '@budgero/core/browser'
  export function setRuntime(rt: OpsRuntime | null): void;
  export function getRuntime(): OpsRuntime | null;
  ```
  Names deliberately equal the app's `@shared/runtime/global` so existing `vi.mock` factories keep their shape (Task 2).
- Produces: package `exports` map pointing at source: `"."` → `./src/index.ts`, `"./runtime"` → `./src/runtime.ts`, `"./shared"` → `./src/op-code-registry/shared.ts`, `"./legacy-format"` → `./src/legacy-format.ts`.
- Produces: root scripts `type-check:ops` (`cd packages/ops && pnpm exec tsc -p tsconfig.json --noEmit --pretty false`), `lint:ops`, `test:ops`; `type-check:all` gains `type-check:ops`.

- [ ] **Step 1: Write the failing test** `packages/ops/src/runtime.spec.ts`:
  ```ts
  it('starts empty', () => expect(getRuntime()).toBeNull());
  it('returns what was set, and null after reset', () => {
    const rt = { services: () => ({}) as never, mutationsRouter: () => null };
    setRuntime(rt); expect(getRuntime()).toBe(rt);
    setRuntime(null); expect(getRuntime()).toBeNull();
  });
  ```
- [ ] **Step 2:** Package files. Dependencies `@budgero/core`, `@budgero/runtime` (`workspace:*`), `@lingui/core` (same range as the app); devDependencies `@budgero/eslint-config`, `@lingui/babel-plugin-lingui-macro`, `@vitejs/plugin-react`, `eslint`, `globals`, `typescript`, `vitest`, `jsdom` (same ranges as the app). `vitest.config.ts` mirrors the app's: the react plugin with the lingui macro babel plugin, `environment: 'jsdom'`, `globals: true`, aliases `@budgero/core/browser` → `../core/src/browser.ts`, `@budgero/core` → `../core`, `@budgero/ops/*` → `./src/*`, `@budgero/ops` → `./src/index.ts`. `vitest.setup.ts` activates Lingui `en` with an empty catalog (as `packages/app/vitest.i18n-setup.tsx` does) and installs the `webcrypto` polyfill from `packages/app/vitest.setup.ts` only if a moved spec needs it. `tsconfig.json` modelled on `packages/runtime/tsconfig.json` with `noEmit: true`, `paths` for `@budgero/core/browser` → `../core/dist/browser.d.ts` (as the app does) and `@budgero/ops/*`. `src/index.ts` exists empty-exporting for now (`export {}`).
- [ ] **Step 3:** `pnpm install` (lockfile updates), `pnpm run test:ops`. Expected: 2 passed. `pnpm run type-check:ops`, `pnpm run lint:ops`: green.
- [ ] **Step 4:** CI. `scripts/ci/changes.mjs`: the app-plan regex becomes `^packages\/(app|core|runtime|ops|eslint-config)\/`. `changes.test.mjs`: add `packages/ops/src/index.ts` to the "app and shared libraries" case. `ci.yml` web job: steps `Type-check` already runs `type-check:all`; add `Lint ops` (`pnpm run lint:ops`) after `lint:runtime` and `Test ops` (`pnpm run test:ops`) after the runtime test, same `if:` as their neighbours. Run `node --experimental-strip-types --test scripts/ci/changes.test.mjs`. Expected: pass.
- [ ] **Step 5:** `packages/ops/README.md`: three short paragraphs — what the package holds (the op-code registry: every mutation's execute/undo/invalidation), that it has no UI dependency and is consumed as source, and how a host provides the runtime (`setRuntime` from `@budgero/ops/runtime`, the app does it in `shared/runtime/global.ts`).
- [ ] **Step 6:** Dockerfiles: in `selfhost.Dockerfile` and `app.Dockerfile` add `COPY packages/ops/package.json packages/ops/` beside the runtime manifest line and `COPY packages/ops ./packages/ops` beside the runtime source line (keep each file's trailing-slash style). Verify with `docker build -f selfhost.Dockerfile --target frontend-builder .` at the end of Task 2 (the stage needs the moved code); here just check the lines exist.
- [ ] **Step 7: Commit** `build(ops): add @budgero/ops package with runtime holder, wire CI and Docker`.

### Task 2: Move the registry

**Files:**
- Move (`git mv`, keep history): `packages/app/src/shared/mutations/op-code-registry.ts` → `packages/ops/src/op-code-registry.ts`; `…/op-code-registry/**` → `packages/ops/src/op-code-registry/**`; `…/legacy-format.ts` → `packages/ops/src/legacy-format.ts`; the specs listed in Step 1.
- Modify: `packages/ops/src/index.ts`; `packages/app/src/shared/runtime/global.ts`; `packages/app/package.json`, `packages/app/tsconfig.app.json`, `packages/app/vite.config.ts`, `packages/app/vitest.config.ts`; every app file importing the moved modules (14 outside `shared/mutations` at base, plus the specs that stay).

**Interfaces:**
- Consumes: `@budgero/ops/runtime` (Task 1).
- Produces: `@budgero/ops` re-exports everything `op-code-registry.ts` exports today (`executeMutationOp`, `getUndoSpec`, `getInvalidatesForOp`, `isUnrecordedOp`, `prepareMutationArgs`, …); `@budgero/ops/shared` and `@budgero/ops/legacy-format` expose those modules unchanged.

- [ ] **Step 1: Sort the specs.** A spec under `packages/app/src/shared/mutations/` moves when it imports none of: `UndoStore`, `useMutationHistory`, `@pages/*`, `@widgets/*`, `@features/*`, `@tanstack/*`, `@testing-library/*`, `zustand`, `@shared/runtime/app-runtime`, `@shared/runtime/mutation-router`, `@shared/runtime/push-identity`, `./harness`, `./invariants` (fuzz/undo-integrity). At base that is 29 move, 22 stay; write both lists into the ledger. `UndoStore.ts`, `useMutationHistory.ts`, `fuzz/`, `undo-integrity/`, `UndoStore.group.test.ts` stay.
- [ ] **Step 2: Rewrite imports inside the moved code.** `@shared/runtime/global` → `./runtime` (relative to the file). `@shared/mutations/op-code-registry` → `@budgero/ops` in moved specs, relative in source; `@shared/mutations/op-code-registry/shared` → `@budgero/ops/shared`; `@shared/mutations/legacy-format` → `@budgero/ops/legacy-format`. After this, `grep -rnE "@shared/|@pages/|@widgets/|@features/" packages/ops/src` → no output.
- [ ] **Step 3: Rewrite mocks.** In moved specs, `vi.mock('@shared/runtime/global', …)` → `vi.mock('@budgero/ops/runtime', …)` with the factory unchanged. In specs that stay in the app and exercise the registry: add the same `vi.mock('@budgero/ops/runtime', <same factory>)`; keep the `@shared/runtime/global` mock only if the spec also exercises app code that reads it (decide per spec by running it; ledger the list).
- [ ] **Step 4: Wire the app.** `@budgero/ops: workspace:*` in `packages/app/package.json`. `tsconfig.app.json` `paths`: `"@budgero/ops": ["../ops/src/index.ts"]`, `"@budgero/ops/*": ["../ops/src/*.ts"]`, and `include` gains `../ops/src` only if `tsc -b` needs it to type the lingui macro use (ledger the call). `vite.config.ts` and `vitest.config.ts` aliases: `@budgero/ops/runtime`, `@budgero/ops/shared`, `@budgero/ops/legacy-format` to their files and `@budgero/ops` → `../ops/src/index.ts`, placed before the `@` catch-all. `shared/runtime/global.ts`: `setRuntime(instance)` also calls `setRuntime` from `@budgero/ops/runtime` with the same instance. All app importers switch from the old paths to `@budgero/ops` / `@budgero/ops/shared` / `@budgero/ops/legacy-format`.
- [ ] **Step 5: Run the suites.** `pnpm run test:ops` and `pnpm run test:app`. Expected: all pass; `ops passed + app passed` = baseline app passed (2656), same for skipped/todo; test files likewise. Then the mock check: in `packages/ops/src/runtime.ts` temporarily make `getRuntime` throw, run both suites, count the failing specs, revert. Expected: every moved or staying spec that had a `@shared/runtime/global` mock and exercises the registry fails (≥ 48 files; ledger the number) — proof the mocks reach the registry.
- [ ] **Step 6: One runtime instance.** `pnpm run build:app`. Expected: green. Then `grep -c "function setRuntime" packages/app/dist/assets/*.js` summed over files where the ops holder appears: exactly one ops holder in the bundle (ledger how you identified it). Then `docker build -f selfhost.Dockerfile --target frontend-builder .` → green.
- [ ] **Step 7:** `pnpm run type-check:all`, `lint:app`, `lint:ops`: green.
- [ ] **Step 8: Commit** `refactor(ops): move the op-code registry from the app into @budgero/ops`.

### Task 3: Lingui coverage

**Files:** Modify `packages/app/lingui.config.ts`, `scripts/i18n/sweep.mjs`.

- [ ] **Step 1:** `lingui.config.ts` catalog `include: ['src', '../ops/src']`.
- [ ] **Step 2:** `pnpm run i18n:extract`, then `diff <(grep -E '^(msgid|msgstr)' baseline-en.po) <(grep -E '^(msgid|msgstr)' packages/app/src/locales/en/messages.po)`. Expected: empty (only `#:` reference lines may differ). Run the same extract once **without** Step 1's change to prove it matters: the strings from the three moved files go missing (ledger them), then restore.
- [ ] **Step 3:** `scripts/i18n/sweep.mjs`: the file list `find src …` (cwd `packages/app`) becomes `find src ../ops/src …`; keep report paths relative to `packages/app` so the allowlist keys are unchanged. Run `pnpm run i18n:sweep` and `pnpm run i18n:check`. Expected: green, and the sweep's scanned-file count = baseline count (ledger both).
- [ ] **Step 4: Commit** `build(i18n): extract and sweep @budgero/ops messages`.

### Task 4: Full CI parity

- [ ] **Step 1:** Run the whole web job locally in order: install, `build:core`, `build:runtime`, `type-check:all`, `lint:core`, `lint:runtime`, `lint:ops`, `lint:app`, `i18n:check`, `i18n:sweep`, `test:core`, runtime test, `test:ops`, `test:app`, `test:tz` (also with ops added if `test:tz` covers app; not required), `build:app`. Same environment as the U2 gate-2 run (node 22 container; `build:app`'s Go step fails there on both trees, pre-existing). Expected: every step identical to the Task 0 baseline except the added ops steps, and counts per the invariant.
- [ ] **Step 2:** Write `pr-body.md` in the workspace (not committed): what moved, why (#155 answer 2), the no-behaviour-change evidence (counts before/after, mock-reach check, single instance), what stays in the app and why. It goes through no-ai-slop then sepia-refactor before Federico sees it.
- [ ] **Step 3:** Stop. Report to Federico; push to `f-liva-fork` and the PR only with his go and after the maintainer's reply on #155.
