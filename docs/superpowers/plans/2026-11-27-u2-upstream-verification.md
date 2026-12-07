# U2 upstream PR — verification plan

**Goal:** open the U2 pull request on `tombadilo-bombadilo/budgero` only with evidence that it fixes a real
bug and breaks nothing, in the web app as well as in the headless client.

**Patch:** fork worktree `~/Progetti/budgero-wt-upstream-u2`, branch `upstream/u2-queue-durability`,
commit `c2575b2b` (copy in `docs/upstream/u2-queue-durability.patch`). The same change runs in the headless
(fork commits `d660e9eb` + `ceb98351`, in every image tag since `headless-v1.22.1-1`; the
`offline-queue.ts` of `c2575b2b` and of `headless-v1.22.1-9` are identical).

**Context (27/11/2026):**
- Issue #155 is the headless proposal (opened by Federico); the maintainer agreed on 24/11 to a separate
  package, with ops outside runtime and core. U2 is the runtime change the headless needs, and it stands on
  its own as a bug fix: CONTRIBUTING allows a bug fix as a direct PR.
- Upstream `master` is at v1.23.0, 56 commits past the patch base (`e61ce1c8`), 10 runtime files changed.
  `git merge-tree origin/master c2575b2b` reports no conflict.
- The headless ran U2 read-only until 27/11 11:43 UTC; its offline queue has been in use only since then.
- Not yet true: the full upstream CI suite on a rebase, the web app with the patch, a demonstration that
  the bug exists on `master`.

**Constraint:** nothing is pushed to `f-liva/budgero` for the PR, and no PR is opened, without Federico's go.

---

### Gate 1 — the bug exists on master (the patch's tests fail without it)

Prove the tests are about a real defect, not about the new code.

1. In the U2 worktree, keep the patch's tests and put back `master`'s runtime sources:
   `git checkout e61ce1c8 -- packages/runtime/src/offline-queue/offline-queue.ts packages/runtime/src/offline-queue/storage.ts packages/runtime/src/coordinator`
   (restore with `git checkout c2575b2b -- packages/runtime/src` afterwards).
2. `pnpm --dir packages/runtime exec vitest run src/offline-queue/offline-queue.persisting.test.ts`
   Expected: FAIL on "an entry is not sendable until storage.save resolves" and on the FIFO case
   ("nothing behind a held entry is sendable"). "coordinator passes deps.queueStorage" fails too, but that
   one tests the new injection, not the bug. If the file compiles only with the injectable storage, write
   the failing case against the public queue API instead.
3. Restore the patch; same command. Expected: PASS.

Evidence for the PR: the failing test name and its assertion on `master`.

> **Done 27/11/2026.** With `master`'s sources the patch's 7 tests fail for the wrong reason
> (`queue.getSendable is not a function`: they test the new API). Added
> `packages/runtime/src/offline-queue/offline-queue.durability.test.ts` (U2 branch commit after `c2575b2b`),
> which uses only `getUnsent()` / `getStale()`, the methods the send path reads on `master`
> (`mutation-dispatch-service.ts:95`, `reconnection-service.ts:342`). On `master`'s sources both cases fail
> with `expected [ 'm1' ] to deeply equal []` (the entry is sendable while `storage.save` is pending); with
> the patch they pass, with the 7 persisting tests, and the runtime suite is green (52 files, 416 tests).
> Upstream v1.23.0 has not touched `offline-queue/`, `mutation-dispatch-service.ts` or
> `reconnection-service.ts` since the base: the bug is still there.

### Gate 2 — rebase and the upstream CI, locally

1. `git rebase origin/master` on a new branch `upstream/u2-queue-durability-v1.23`.
2. Baseline first, on `origin/master` itself, then on the rebased branch — the same commands as
   `.github/workflows/ci.yml`:
   ```bash
   pnpm install --frozen-lockfile
   pnpm run build:core && pnpm run build:runtime
   pnpm run type-check:all
   pnpm run lint:core && pnpm run lint:runtime && pnpm run lint:app
   pnpm run i18n:check && pnpm run i18n:sweep
   pnpm run test:core && pnpm --dir packages/runtime run test && pnpm run test:app
   pnpm run test:tz
   pnpm run build:app
   ```
   Expected: the rebased branch fails nothing that passes on the baseline. A failure on both is
   pre-existing and goes in the PR text as such, not fixed in this PR.
3. Docker networking on the Windows host must work (the 27/11 ephemeral-port exhaustion broke it):
   check first with `docker run --rm node:22-alpine wget -q -T 10 -O /dev/null https://github.com`.

> **Done 28/11/2026.** Branch `upstream/u2-queue-durability-v1.23` (local, U2 worktree): `0bc7e9f7` fix +
> `b66d107a` test, rebased clean on `origin/master` `3a993cc1` (v1.23.0). Baseline = `3a993cc1` in a detached
> worktree `~/Progetti/budgero-wt-baseline-v1.23`. Both run in `node:22` Docker with `CI=true`; results identical:
> - install, `build:core`, `build:runtime`, `type-check:all`, the three lints, `i18n:check`, `i18n:sweep`: pass;
> - `test:core` 1551 passed (13 skipped), also under `TZ=Pacific/Auckland`;
> - runtime 414 passed on baseline, 423 on U2 (the 9 are U2's own tests);
> - `test:app` 2656 passed, also under `TZ=America/New_York` and `TZ=Pacific/Auckland`;
> - `test:tz`: the same 16 failures on both, all in `node-tests/goals-yearly.node.spec.ts` under
>   `TZ=America/New_York` (pre-existing upstream; goes in the PR text, not fixed here);
> - `build:app`: web and PWA build fine on both, then `go build` fails with `go: not found` (the container has
>   no Go; upstream CI installs it with `setup-go`). U2 touches no Go code.

### Gate 3 — the web app with the patch

The patch changes the app's own queue, so the app is tested, not only the headless.

1. Local bench: upstream server image at the rebased version, a throwaway space, the app built from the
   rebased branch (`pnpm run build:app`), two browser profiles on the same space.
2. Scenarios, each checked on the second profile and in the server's mutation log:
   - online: add, edit, delete a transaction → each arrives once;
   - offline (DevTools "Offline"): add three transactions, reload the page while still offline, go
     online → the three arrive once each, in order, none lost after the reload;
   - two tabs on one profile, writing alternately → no duplicate and no lost entry;
   - undo of an offline add before reconnecting → nothing reaches the server.
3. The crash between "sent" and "saved" cannot be timed by hand in a browser; Gate 1's test covers it.

Evidence for the PR: the scenario list with the result of each.

> **Done 28/11/2026, with a headless browser (Playwright 1.58 + Chrome), not by hand.** Two self-host images
> built with `selfhost.Dockerfile`: `budgero-u2-bench:v1.23` from `b66d107a` (U2 rebased) and
> `budgero-base-bench:v1.23` from `3a993cc1` (v1.23, no patch). Each one fresh, one user, two persistent browser
> profiles: A writes, B logs in separately and reads the account register. The server side is counted as rows
> of `mutation_log` (payloads are encrypted). Same results on both images:
>
> | Scenario | `mutation_log` | Profile B |
> |---|---|---|
> | online add | +1 | sees it once |
> | offline: 3 adds, page reload while offline, then online | 0 while offline (and after the reload), +3 once online | each of the 3 once |
> | two tabs of profile A, 4 adds alternating | +4 | each once |
> | offline add, Ctrl+Z, then online | 0 offline, +2 online | nothing |
>
> - After the offline reload the three adds are still in A's register: none lost.
> - The undo does not stay local: on reconnect the add and its compensating delete both go out (+2), on the
>   patched and on the unpatched image alike. The plan expected "nothing reaches the server"; the net effect is
>   the same (B sees nothing), and U2 does not change it.
> - One U2 run showed +13 instead of +3: earlier attempts of the script had aborted with offline adds still
>   queued in profile A, and they went out too. On a fresh server the offline scenario ran twice with +3.
> - Scripts: scratchpad `g3/` of the 28/11 session (`scenarios.mjs`, `lib.mjs`); not kept in a repo.

### Gate 4 — crash points on the headless bench

The headless bench drives a real server and a real worker process with forced exits.

1. `pnpm --dir packages/headless exec vitest run test/bench.m2.test.ts` with the bench server up
   (the M2 bench setup, server v1.22.1 Docker). It covers `after_outbox_add_before_send`,
   `after_send_before_ack`, `in_dequeuing_save`, `after_ledger_intent`, `after_ledger_queued_before_rename`.
   Expected: every point ends with each mutation on the server exactly once and an empty outbox.
2. Record the run (date, commit, pass count) in the PR text.

> **Done 28/11/2026.** Fork `ac8b5bb8` (branch `feat/headless-client`, same `offline-queue.ts` as U2), server
> `budgero/budgero:v1.22.1` in Docker: `HEADLESS_BENCH=1 … vitest run test/bench.m2.test.ts` → 28 passed,
> 1 skipped (scenario 24, JWT), 1 todo (scenario 23), 181 s. Scenario 2 runs each of the five write points
> (`after_ledger_intent`, `after_ledger_queued_before_rename`, `after_outbox_add_before_send`,
> `after_send_before_ack`, `in_dequeuing_save`): the worker exits 137 at the point, restarts, the same key is
> re-sent, and the server log grows by exactly the one mutation, state `acked`.
> The first attempt stopped in `beforeAll` with `no public port '3001/tcp' published` (no test ran); a manual
> `docker run -p 127.0.0.1:0:3001` published the port normally and the rerun passed. Not seen before: if it
> recurs, `bench/docker-server.ts:47` needs a short retry on `docker port`.

### Gate 5 — production soak with writes

1. From the 28/11 deploy (`headless-v1.22.1-9`) count 7 days of writes.
2. Each day: `/v1/status` has `outbox_divergent: false`, `last_nack: null`, `quarantined: []`;
   `observe.sh --nas --since <deploy time>` passes 4/4; at least one write per day from the Android app
   (its sends go through the queue, so `outbox_size > 0` happens on every write).
3. At the end: every Android pending entry is acked and present in the web app.

### Gate 6 — the PR

Only after Gates 1–5, and with Federico's go:

1. Push `upstream/u2-queue-durability-v1.23` to `f-liva-fork`.
2. PR to `tombadilo-bombadilo/budgero:master`, filled from `.github/PULL_REQUEST_TEMPLATE.md`: summary
   (the bug, the fix, why the queue storage becomes injectable), "Refs #155", the checklist with the
   commands of Gate 2, and the evidence of Gates 1, 3, 4, 5.
3. Texts pass no-ai-slop, then sepia, before Federico reads them.

### Out of scope

- The headless package itself (a later PR, after U2, per the maintainer's answer on #155).
- Moving the NAS to upstream v1.23: the headless must be rebased and rebuilt for the same server version
  (it halts on `version_mismatch` otherwise); a separate task when v1.23 is deployed.

## Gate 5 result (07/12/2026)

PASSED by Federico's decision, with one criterion short. From 28/11 to 07/12:
- `observe.sh --nas --since 2026-11-28T00:00:00Z`: 4/4 (no odd exit codes, no halts, no open quarantine, 0 rebuilds per 24 h).
- `/v1/status`: `live`, `outbox_divergent: false`, `last_nack: null`, `quarantined: []`, `outbox_size: 0`; `outbox.json` empty.
- Writes every day through the queue: Ambrogio (`amb-` keys) 1–14 per day from 28/11 to 06/12, plus ~950 import writes 30/11–02/12.
- Android writes (32-hex keys): 11, on 4 of 9 days (28/11, 30/11, 01/12, 02/12). The "one Android write per day" criterion is not met; accepted because Ambrogio's writes go through the same queue.
- Not checked: the phone's own pending list (needs adb), and the web app showing the 11 Android writes (server side: all acked, empty outbox, no nack).

Rebase for Gate 6 (07/12/2026): branch `feat/offline-queue-durability` in `~/Progetti/budgero-wt-upstream-u2`, 2 commits on master 12c88c5b (`d2626d42`, `1c444c83`); old branch kept as `backup/u2-pre-rebase`. Conflicts only additive (the #172 hooks next to `queueStorage` in the three coordinator files). Runtime 54/458 on master → 56/467; without the fix in `offline-queue.ts` 8 of the new tests fail. type-check:all and lint:runtime pass.

## Gate 6 (07/12/2026)

Pushed `feat/offline-queue-durability` (head `1c444c83`) to `f-liva-fork`; PR opened as tombadilo-bombadilo/budgero#186 against master `12c88c5b`. Body: `docs/superpowers/upstream/pr-u2-offline-queue.md`.

Merged 07/12/2026 11:43 UTC by the maintainer, merge commit `b3dd3403`. Not in a release yet (latest v1.24.3). Next: PR 4 (headless writes) rebuilt on master.
