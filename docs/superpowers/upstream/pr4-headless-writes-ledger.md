# SDD ledger — plan: /home/fede9/Progetti/lzc-budgero/docs/superpowers/plans/2026-12-07-budgero-headless-writes.md
Worktree ~/Progetti/budgero-wt-headless-w, branch feat/headless-writes, base b3dd3403. Spec reachable.
Ruling: subagents on opus — sonnet returned model_not_found earlier this session — cost only.

## Pre-flight
| Tasks | Produces → consumes | Found |
|---|---|---|
| 1→3 | allowUpload, onMutationAck(id,version), onMutationNacked(id,code), receiveIdle in diagnostics → coordinator wiring + engine gate | consistent |
| 2→3,5 | runMutationPipeline, PipelineDeps, push-identity exports from @budgero/ops → coordinator.executeMutation, push-drain | consistent |
| 3→4 | engine/WriteRequest, outbox_blocked, ExitCode 75/76 → routes-write, admin drop, status | consistent |
| 4→5 | CREATE_OPS exported by api/routes-write.ts → push-drain imports it | order 4 before 5 OK |
| 3↔4 | config.ts: T3 modifies, T4 tests readOnly/allowDestructive | Ruling: config keys readOnly/allowDestructive land in T3 (engine reads them); T4 adds the route-level tests — cost: none |
| 3-5→6 | everything → bench M2/push-drain, guide | consistent |
| T1 self | test file vs code files | consistent |
| T2 self | "same total count" (Step 1/4) | Ruling: count rule = app+ops test total equals baseline total, plus pipeline.spec's new tests after Step 2 — moving a spec changes per-package counts — cost: none |
| T3 self | creates writes/** then modifies startup; tests listed match files | consistent |
| T4 self | body.ts conditional | consistent (implementer decides, ledgers) |
| T5 self | consistent | — |
| T6 self | bench.standalone conditional | consistent |
Task 0: complete — baseline b3dd3403: runtime 56/467, ops 29/209, headless 25+2skip/345+30skip, app 392/2664; type-check:all, lint:runtime/ops/headless PASS (LC_ALL=C.UTF-8, CI=true).
Task 1: Ruling: onMutationAck is awaited BEFORE offlineQueue.ackMutation (fork order, pinned by fork test) — plan said 'after', which would make verdict.ts see no version in onDequeued and exit 75 on every own ack — cost if wrong: none; plan and brief corrected.
Task 1: implementer DONE_WITH_CONCERNS 88ccbc93. Concerns inherited from fork: (1) onMutationAck throw ⇒ ackMutation skipped, re-send ⇒ Task 3 must keep verdict.onMutationAck idempotent on re-ack (carry to Task 3 dispatch); (2) allowUpload false on OOB upload settles pending counters — headless always passes false and never uploads, fork behaviour — Ruling: leave as fork, mention in runtime README? no — cost: a future client gating uploads temporarily would lose the pending flag.
Task 1: review Approved. Minors (deferred to final wave): M1 gated upload settles pending (doc it or UploadDeferredError); M2 Ctx type lacks sync in headless-hooks.a.test.ts; M3 no test for throwing onMutationNacked swallowed; M4 onMutationAck doc: throw ⇒ ack skipped ⇒ hook must be idempotent.
Task 1: complete (commits b3dd340..88ccbc9, review clean)
Task 2: implementer DONE 7dc1d7de (ops 216, app 2661, total 2877 = 2873+4). Review Approved. Minors deferred: M1 ops pipeline.spec fakes only (transfer legs / import created:false cases optional); M2 `react` regex broad; M3 pre-existing literal `fromPush` in ops transactions.ts:237,738 vs PUSH_ORIGIN_ARG (enum-first follow-up).
Task 2: complete (commits 88ccbc9..7dc1d7d, review clean)
Task 3: implementer DONE_WITH_CONCERNS b719c1e7 (headless 34+2skip files, 720+30skip tests; RED by disabling drain, code ported first).
Task 3: Ruling: readOnly/allowDestructive optional, defaults readOnly true, allowDestructive false — PR 3 configs and init stay valid, writes are opt-in — cost: our NAS config must set readOnly:false at switch-over (already does in fork? check at switch).
Task 3: Ruling: exit-76 rate limit counts `apply_throw` lines in halts.log (no supervisor rebuilds.log upstream) — cost: halts.log grows one line per 76.
Task 3: Ruling: parity.test + schemas.runtime.test (import app fuzz harness: AppRuntime/UndoStore) are rewritten in Task 4 headless-side against @budgero/ops + headless database, no app harness; if infeasible at reasonable size, drop and ledger, PR body cites fork evidence — cost: weaker parity guard. wrappers.test goes to Task 4 with routes-write.
Task 3: notes: UPDATE_COLUMN_ALLOWED lives in writes/schemas.ts (Task 4 imports it, re-adds schemas coverage test); deserializeMutation exported from @budgero/runtime; outbox size from getSyncDiagnostics().pendingCount; RANK precedence halt>75>76>77; bench M1 limited to 4 read crash points.
Task 3: review Approved. Ledger correction: mapping #4 rationale false — upstream HAS RuntimeCoordinator.peekQueueLength(); pendingCount equivalent. Minors deferred: M1 use coordinator.peekQueueLength() like fork; M2 apply_throw line recorded even when 76 refused (record only if accepted); M4 READ_POINTS literal list in bench.m1. Carried to Task 4: M3 executeMutation seam test (one op → one outbox.json entry, onPrepared fired); M5 allowDestructive + UPDATE_COLUMN_ALLOWED consumed by op-policy, schemas coverage test.
Task 3: complete (commits 7dc1d7d..b719c1e, review clean)
Task 4: implementer DONE_WITH_CONCERNS 2b029080 (headless 39+2skip / 867+30skip). parity + schemas.runtime rewritten app-free via test/direct-ops.ts (152 lines); reference is now runMutationPipeline+executeMutationOp, not AppRuntime.
Task 4: Ruling: admin outbox drop exits 75 in upstream's post-send `after` hook, not inside the handler (fork) — in startup outbox_blocked the in-handler exit killed the process before the 200 — cost: none, behaviour strictly better. Ruling: unrouted write on /v1/ answers 404 (upstream) not 503 (fork) — global constraint — cost: clients relying on 503 for unknown paths (none known).
Task 4: selfhost-headless.md still "read-only" → Task 6 Step 1.
Task 4: review Approved. Minors deferred: M1 parity.test.ts:130 "(see the report)" dangling; M2 op-policy.test informational expect asserts nothing; M3 api.writes.test:199 outbox assertion vacuous; M5 no live-nack→outbox_blocked over HTTP test (bench M2 may cover). M4 guide → Task 6.
Task 4: complete (commits b719c1e..2b02908, review clean)
Task 5: implementer DONE a8693f4c (push-drain 8/8, headless 876+30skip). http.ts gained pushQueue/ackPushItem; drain loop in startup has no unit test (as fork) → bench push-drain Task 6.
Task 5: review Approved. Minors deferred: M1 in-flight drain pass ignores shutdown (pass aborted predicate); M2 401 on push calls only logged, not fed to consecutive401; M3 PushQueueItem duplicates PushItem; M4 http.ts header comment "one write"; M5 drain loop guards untested until bench.
Task 5: complete (commits 2b02908..a8693f4, review clean)
Task 6: Ruling: implementer writes the PR body draft raw; controller runs no-ai-slop then sepia-refactor (as PR 3) — cost: none.
Task 6: implementer DONE_WITH_CONCERNS bf7168f2, 862ad48e, 3d02ea32. Bench run 3: 44 files/936 tests, M1 29/29, M2 28/28 (5 write crash points), push-drain 2/2, integration 1/1. Walk-through OK, no guide fixes. CI parity identical (app+ops 2873→2877; build:app no Go and test:core Docker timeouts on both).
Task 6: Ruling: M2 scenario 13 rewritten — upstream 18cb9f0f (in base) drops an edit to a transaction deleted earlier, so tainted quarantine no longer occurs; expected now skip + exit 75 — cost: tainted path has no e2e bench case.
Task 6: M1 scenarios 11/15 intermittent extra exit 77 also on b3dd3403 with same image — pre-existing PR 3 timing race, noted in PR body.
Task 6: finding (controller): concern 3 is a Task 5 porting regression — fork startPushDrain calls `void pass()` right after setInterval; branch lost it ⇒ first drain 60 s late. Sent back to Task 6 implementer for fix + test.
Task 6: correction — the finding was a controller grep error: branch startup.ts:387 has `void pass();` (since a8693f4c). No regression, no fix commit. The 63 s in the bench = item pushed after the at-live pass.
Task 6: review Needs fixes — Important 1: bench push-drain never races a second drainer (Review Focus 5), assertion prefix-only. Sent as fix round 1 to the implementer.
Task 6: minor (deferred): guide — init --force silently resets readOnly and drops writer token (say redo steps 1–2); exit 76 "422" also partial 200; pushq_ keys refused by REST; drain bypasses REST op policy (bankSync.addReviews, transactions.deleteTransfer) — "same path" overstated.
Task 6: minor (deferred): M2 crash-point check no settle-and-recheck after 200; squash 3d02ea32 into bf7168f2 at PR time.
Task 6: PR body factual fixes (controller, prose pass): "stay closed" → REST only; browser race "by design" unless the new bench proves it; "429 once more than 5 in 10 minutes"; "at each of the five crash points".
Task 6: fix round 1/5 (1 addressed, 0 open — push-drain race case 3 + exact id; commits 3d02ea3..831fe98)
Task 6: minor (deferred): residue — true same-second race (headless sends pushq_ id the browser already landed) goes through execute + server duplicate-id ack with existing version; data safe (UNIQUE), verdict outcome (75 reordered? outbox_blocked?) unproven — final review to weigh. Case 3 depends on case 2 order; browser drain simulated without asPushedArgs normalisation.
Task 6: complete (commits a8693f4..831fe98, 1 fix round, review clean)
Final: review ready-after-fixes; no Critical/Important. Fix wave list: final-findings.md (8 items). PR body factual fixes handled by controller in prose pass.
Final: fix wave aa1fb191, 0d86f63c; squash 3d02ea32→5d7a4901 (tree of 5c1230d1 == 831fe98e). test:headless 878+62skip, runtime 472, checks green, leak grep empty.
Final: re-review Approved (8/8). Final: minor (deferred): runtime README:59-61 "still drops it afterwards" reads contradictory next to the throw sentence; quarantine.ts files keep 0o666 (pre-existing, may hold decrypted args) — follow-up.
Final: deferred minors kept (triaged "can stay" by final reviewer): T1 M1-M3, T2 M1-M3, T3 M1/M2/M4, T4 M2/M3/M5, T5 M1-M5, T6 pushq_ keys doc, M2 settle-recheck, push-drain check/execute not atomic (heals with one 75).

Opened 07/12/2026 as tombadilo-bombadilo/budgero#187 (head 0d86f63c on f-liva-fork/feat/headless-writes, base master b3dd3403).
Merged 07/12/2026 20:50:27 UTC by the maintainer (merge commit 71c6f25f), CI green on head 0d86f63c. Maintainer will add a headless docker image to the upstream release workflow.
