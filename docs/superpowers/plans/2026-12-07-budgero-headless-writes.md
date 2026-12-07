# Headless client, writes (upstream PR 4) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** give upstream's read-only `packages/headless` the write path the fork has run in production since 28/11/2026: REST write routes, outbox on disk, ledger, send window, op policy, Push API queue drain.

**Architecture:** three layers, one commit group each. (1) `@budgero/runtime` gets the write-side hooks PR 2 left out (U3a remainder: upload gate, ack with version, nack, `receiveIdle`). (2) `@budgero/ops` gets the shared mutation pipeline (U6) and `push-identity`, and the app switches to them. (3) `packages/headless` gets the fork's `writes/**`, outbox and ledger, wired to the queue storage U2 made injectable (#186), plus the routes, config and docs.

**Tech Stack:** Node 22, TypeScript 5.6, esbuild, Vitest 4, sql.js, `ws`, Docker.

**Spec:** `docs/superpowers/specs/2026-12-01-budgero-headless-upstream-design.md` ("PR 4 — writes").

## Global Constraints

- Base: upstream `master` at `b3dd3403` (merge of #186; contains #167, #172, #173 and U2). New worktree `~/Progetti/budgero-wt-headless-w`, branch `feat/headless-writes`. If master moves before the PR, rebase on it.
- Source: fork worktree `~/Progetti/budgero-wt-headless` (read-only), HEAD `05ea9102`. Copy files with `git show 05ea9102:<path>`; the fork's history does not travel. Upstream's version wins wherever PR 3 already changed a file (`state.ts`, `startup.ts`, `config.ts`, `exit-codes.ts`, `api/*`, `runtime/*`, `init.ts`): port the write branches into upstream's file, never overwrite it with the fork's.
- State names: keep upstream's `restoring` for every window where reads and writes are closed (the fork called it `draining`, including the startup outbox drain). Add only `outbox_blocked`. No `draining` anywhere.
- Re-added from the fork, exactly as there: exit 75 (`REORDERED_OR_DRAIN`) and 76 (`APPLY_THROW`), halt reasons `nack_blocked`, `outbox_write_failed`, `queue_cleared`; config keys `readOnly` and `allowDestructive` (booleans; defaults as in the fork's `config.ts`); token role `write` now grants the write routes.
- `init` (upstream only) does not ask about writes: the defaults apply and the guide says how to change them.
- No `@shared/*` alias and no `../app` path in `packages/headless`: pipeline and push identity come from `@budgero/ops`.
- Runtime hooks are optional and default to today's behaviour; the web app passes none of them.
- Platform-agnostic: no Lazycat, `lzc`, NAS, Ambrogio, `/lzcapp`, `172.18.0.1`, `fliva/*`, `f-liva` or fork tags in code, comments, tests, docs or commits. The supervisor, CGI scripts and `entrypoint*.sh` stay out.
- English only, no translations. Commits terse conventional, no AI attribution, no `Co-Authored-By`. No push, no PR.

## Review Focus

1. A write accepted with 202 is never lost and never applied twice: worker killed at each of the five crash points (`after_ledger_intent`, `after_ledger_queued_before_rename`, `after_outbox_add_before_send`, `after_send_before_ack`, `in_dequeuing_save`), restarted, same idempotency key re-sent ⇒ exactly one mutation in the server log. Task 6 Step 2 (bench M2).
2. `readOnly: true` (or a `read` token) behaves like PR 3: write routes answer the fork's refusal and nothing reaches the outbox, the ledger or the wire. Task 4 Step 2.
3. The web app is unchanged by the U6 move: the app suite has the same count before and after, and `pipeline.spec.ts` still checks the module imports nothing from analytics, toasts, React, i18n or the global runtime. Task 2 Step 4.
4. A blocking nack parks the process in `outbox_blocked` (process up, `/healthz` 503, reason in `/v1/status`), and `POST /v1/admin/outbox/{id}/drop` is the only way out short of a restart. Task 4 Step 3.
5. The same Push API item drained by both the headless and a browser ends up once on the server (`pushq_<item id>` mutation id, server UNIQUE). Task 5 Step 2 pins the id; bench push-drain in Task 6 Step 2 runs it end to end.

---

### Task 0: Worktree and baseline

- [ ] **Step 1:** `git -C ~/Progetti/budgero worktree add -b feat/headless-writes ~/Progetti/budgero-wt-headless-w b3dd3403`, then `CI=true pnpm install --frozen-lockfile`, `pnpm run build:core && pnpm run build:runtime`.
- [ ] **Step 2:** Ledger baseline: runtime, ops, app and headless test counts, `type-check:all`, `lint:runtime`, `lint:ops`, `lint:headless`. All with `LC_ALL=C.UTF-8`.

### Task 1: Runtime write-side hooks (U3a remainder)

**Files:**
- Modify `packages/runtime/src/coordinator/{runtime-coordinator-types,runtime-context-factory,runtime-coordinator}.ts`, `database-sync/database-sync.ts`, `sync-transport/sync-transport.ts`, `types/interfaces.ts`, `packages/runtime/README.md` (hooks section from PR 2).
- Test: `packages/runtime/src/coordinator/headless-hooks.a.test.ts` — the cases of fork commit `133012be` for these four hooks only (master already has `halt()` and its tests; drop duplicates).

**Interfaces — Produces** (`RuntimeCoordinatorDeps`, as in the fork):
- `allowUpload?(): boolean` — `false` makes `DatabaseSync` skip the snapshot upload (log `Upload skipped: gated by allowUpload`).
- `onMutationAck?(id: string, version: number): Promise<void> | void` — awaited before `offlineQueue.ackMutation(id)` (fork order: the headless records the ack version that `onDequeued` reads), never instead of it.
- `onMutationNacked?(id: string, code: string): void` — called from the `mutation_nack` path with the server code.
- `receiveIdle: boolean` in the coordinator diagnostics, from `SyncTransport.receiveIdle`.

- [ ] **Step 1:** Port the test cases; run `pnpm --dir packages/runtime exec vitest run src/coordinator/headless-hooks.a.test.ts`. Expected: FAIL (deps unknown).
- [ ] **Step 2:** Port the runtime changes of `133012be` onto master's files (master's `mutation_nack` handling and ack path differ from v1.22.1: hook in, do not replace).
- [ ] **Step 3:** Same command PASS; full runtime suite, `type-check:all`, `lint:runtime` green. README lists the four hooks and their defaults.
- [ ] **Step 4: Commit** `feat(runtime): upload gate, ack/nack hooks and receiveIdle for non-browser clients`.

### Task 2: Mutation pipeline and push identity into `@budgero/ops`

**Files:**
- Create `packages/ops/src/pipeline.ts` (+ `pipeline.spec.ts`) from fork `packages/app/src/shared/mutations/pipeline.ts`.
- Move `packages/app/src/shared/runtime/push-identity.ts` (+ test) to `packages/ops/src/push-identity.ts`.
- Modify `packages/ops/src/index.ts` (exports), `packages/app/src/shared/runtime/app-runtime.ts`, and the two app specs importing `push-identity`.

**Interfaces — Produces:** `runMutationPipeline<T>(spec, deps: PipelineDeps)`, `PipelineDeps`, `CONTINUOUS_RULE_TRIGGERS` (as in the fork); `asPushedArgs`, `pushMatchReview`, `withoutInvalidPushTime`, `withPushIdentity` from `@budgero/ops`.

- [ ] **Step 1:** Move `push-identity` with `git mv`; fix imports; app and ops suites green, same total count.
- [ ] **Step 2:** Add `pipeline.ts` and its spec in ops; RED→GREEN on the spec alone.
- [ ] **Step 3:** Switch `AppRuntime.executeMutation` to `runMutationPipeline` (rules on, analytics through `onPrepared`/`onExecuted`, undo group through `wrapRun`), the way fork `d636f28b` did it, applied to master's `app-runtime.ts` (51 lines changed upstream since the fork base: keep every one of them).
- [ ] **Step 4:** Full app suite: same count as the baseline plus nothing lost; `pipeline.spec.ts` import check passes (Review Focus 3). `type-check:all`, `lint:app`, `lint:ops` green.
- [ ] **Step 5: Commit** `refactor(ops): shared mutation pipeline and push identity`.

### Task 3: Headless write core (outbox, ledger, engine)

**Files:**
- Create `packages/headless/src/platform/{queue-storage,ledger}.ts`, `src/writes/{canonical,schemas,wrappers,ownership,verdict,send-window,engine,ledger-rules}.ts`.
- Modify `src/runtime/coordinator.ts`, `src/runtime/restore-rules.ts`, `src/startup.ts`, `src/state.ts`, `src/exit-codes.ts`, `src/exit-info.ts`, `src/config.ts`, `src/crash-points.ts`.
- Tests from the fork: `queue-storage`, `ledger`, `canonical`, `schemas`, `schemas.runtime`, `wrappers`, `ownership`, `verdict`, `send-window`, `engine`, `ledger-rules`, `parity`, `seeded-uuid.ts`; update `coordinator-deps`, `restore-rules`, `state`, `exit-codes`, `config`, `main.startup` for the new branches.

**Interfaces — Produces:**
- `buildCoordinator(ctx)` passes `queueStorage: ctx.outbox`, `onMutationAck`, `onMutationNacked`, `allowUpload: () => false`; returns `executeMutation` (through `runMutationPipeline` with `runContinuousRules: false`).
- `HeadlessState` = upstream's set + `outbox_blocked`. `ExitCode` adds 75 and 76.
- `WriteRequest` and the engine API as in fork `writes/engine.ts`; its gate reads `receiveIdle` from Task 1.

- [ ] **Step 1:** Port files and tests from `05ea9102`; replace `@shared/*` imports with `@budgero/ops`; map every fork `draining` to `restoring` (Global Constraints). Ledger each non-obvious mapping.
- [ ] **Step 2:** Startup with a non-empty outbox: the process stays `restoring` until the outbox empties, then exits 75 as in the fork. Test in `main.startup.test.ts`: `non-empty outbox at startup ⇒ restoring, reads 503, exit 75 after drain`.
- [ ] **Step 3:** `test:headless`, `type-check:headless`, `lint:headless`, `build:headless` green; `bundle.smoke` still finds `not_configured` on an empty dir.
- [ ] **Step 4: Commit** `feat(headless): outbox, ledger and write engine`.

### Task 4: Write routes, op policy, admin outbox

**Files:**
- Create `src/api/{routes-write,op-policy}.ts` (+ `body.ts` if upstream's API lacks a body parser the routes need).
- Modify `src/api/{server,routes-status,routes-admin}.ts`, `packages/headless/docs/api.md`.
- Tests: `api.writes`, `op-policy` from the fork; extend `api.routes`, `api.admin`.

**Interfaces — Produces:** the fork's write routes, `GET /v1/mutations/{id}`, `GET /v1/ops`, `POST /v1/admin/outbox/{id}/drop`; `/v1/status` regains the `outbox_*` fields; `NEED` gains `write`.

- [ ] **Step 1:** Port; upstream's "any other POST under /v1/ ⇒ 404" stays for paths with no route.
- [ ] **Step 2:** Tests (Review Focus 2): `readOnly true ⇒ write route refused, outbox and ledger untouched`; `read token on a write route ⇒ 403 role`; `write token on a write route ⇒ 202 with mutation id`; `allowDestructive false ⇒ destructive op refused`.
- [ ] **Step 3:** Test (Review Focus 4): `blocking nack ⇒ outbox_blocked, /healthz 503, /v1/status reason nack_blocked; drop ⇒ live`.
- [ ] **Step 4:** `api.md`: header "v1", a "Writes" section (idempotency key, 202/verdict flow, `GET /v1/mutations/{id}`, op tiers, refusal table), admin outbox drop, `outbox_*` status fields.
- [ ] **Step 5:** `test:headless`, `type-check:headless`, `lint:headless` green.
- [ ] **Step 6: Commit** `feat(headless): REST write routes and op policy`.

### Task 5: Push API queue drain

**Files:** create `src/writes/push-drain.ts`, test `push-drain`; modify `src/startup.ts` (drain loop as in the fork).

- [ ] **Step 1:** Port; imports from `@budgero/ops`. Keep the fork's `shortcut:` comment (rules not run on drained items).
- [ ] **Step 2:** Test (Review Focus 5): `drained item uses mutation id pushq_<item id>`; existing fork cases green.
- [ ] **Step 3: Commit** `feat(headless): drain the Push API queue`.

### Task 6: Guide, bench, end-to-end

- [ ] **Step 1:** `docs/selfhost-headless.md`: sections "Enabling writes" (`readOnly`, `allowDestructive`, a `write` token added to `tokens`, idempotency keys) and "Draining the Push API queue" (what it does, the browser race, rules not run). Troubleshooting table gains the new halt reasons and exit 75/76.
- [ ] **Step 2:** Bench: port `bench.m2` and `bench.push-drain` (and `bench.standalone` if M2 needs it) onto upstream's harness (`HEADLESS_BENCH_IMAGE`, no pinned version). `HEADLESS_BENCH=1 pnpm run test:headless` against a self-host image built from this branch: M1, M2 (five crash points, Review Focus 1) and push-drain green. Record timings.
- [ ] **Step 3:** Guide walk-through from scratch as in PR 3, plus: add a `write` token, `POST` one transaction, see it in `GET` and in a second reader (the bench peer or the web app). Fix the guide where reality differs, commit `docs(headless): guide fixes from the walk-through`.
- [ ] **Step 4:** Leak grep (PR 3 Review Focus 5 pattern) empty. Full web job in `node:22` on this branch and on `b3dd3403`: identical except the added tests.
- [ ] **Step 5:** Draft `docs/superpowers/upstream/pr4-headless-writes.md`: what writes add, the runtime and ops parts and why they are here, evidence (counts, bench M2 crash points, push-drain, walk-through, production since 28/11 on the fork build), links #155, #167, #172, #173, #186. no-ai-slop then sepia-refactor. Stop; nothing is pushed.

## After merge (not part of this PR)

lzc-budgero switches production from the fork image to one built from the upstream tag with `headless.Dockerfile` plus the Lazycat wrapper layer; the fork branch is retired.
