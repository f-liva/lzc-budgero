# SDD ledger — plan: /home/fede9/Progetti/lzc-budgero/docs/superpowers/plans/2026-12-01-budgero-runtime-hooks.md

Spec: /home/fede9/Progetti/lzc-budgero/docs/superpowers/specs/2026-12-01-budgero-headless-upstream-design.md
Worktree ~/Progetti/budgero-wt-hooks, branch feat/runtime-hooks from feat/ops-package 7f87b9a5.
Ruling: subagents on opus (sonnet model_not_found) — cost: tokens only.

## Pre-flight
| Pair | Finding |
|---|---|
| T1→T2..T4 | all touch runtime-coordinator-types.ts / runtime-context-factory.ts; sequential tasks, each resolves on the previous — consistent |
| T3↔T4 | both edit sync-transport.ts; sequential — consistent |
| T2 self | halt test renames headless-hooks.a.test.ts and drops write tests — consistent with scope |
| T5 self | diff must list only packages/runtime — consistent (U6 moved to PR 4) |
Task 0: complete — baseline (local node 24, LC_ALL=C.UTF-8): runtime 50/414, ops 29/209, app 359/2459; type-check:all, lint:runtime green.
Task 1: Ruling: dropped fork-only queueStorage? field from runtime-coordinator-types (U2, out of scope) — cost: none.
Task 1: complete (commits 7f87b9a..a28bf9d, review clean; 3 minor deferred: refreshSpaces fallback in external-key mode (fork parity), cleanupStaleDatabases over all spaces, WorkspacesOfflineError cause via ctor property)
Task 2: Ruling: halt lasts for the coordinator's lifetime — fix the doc comment, do not reset in init/switchSpace — the headless client exits/rebuilds after a halt, never switches space; a reset is new behaviour with no caller — cost if wrong: a future caller wanting resume adds the reset.
Task 2: fix round 1/5 (2 addressed, 0 open — restore-in-flight after halt; halt lifetime doc; commits b99408e..263876f)
Task 2: minor (deferred): no test for the isHalted check after flushLocalPersistence
Task 2: minor (deferred): after halt, local mutations still enqueue but never send (fork parity; PR 4 concern)
Task 2: complete (commits a28bf9d..263876f, review clean after 1 fix round)
Task 3: minor (deferred): onRemoteApplyFailed throw during catch-up leaves catchUpInProgress set until reconnect (fork parity; caller halts)
Task 3: minor (deferred): live path in finishCatchUp drain swallows the throw per message; cursor still does not move past; no live-path test
Task 3: minor (deferred): skip-listed mutation keeps its stale failure-map entry
Task 3: complete (commits 263876f..5b7630a, review clean)
Task 4: Ruling: pre-commit hook bypassed by mistake on 51d6854; accepted — reviewer ran prettier --check on all 8 files (clean) and lint:runtime was green — cost: none.
Task 4: minor (deferred): markRestorePending stays set after an aborted/out-of-band restore; settledAfterRestore waits for reconnect (fork, tested, documented)
Task 4: minor (deferred): beforeRestore return type differs coordinator vs database-sync (compatible)
Task 4: complete (commits 5b7630a..51d6854, review clean)
Task 5: Ruling: README section 30 lines vs ~25 asked — one line per hook is the useful unit — cost: none.
Task 5: README commit 5050b7f; test:app 359/2459; diff scope only packages/runtime. CI parity running.
Final review: fix first. I1 halt not sticky across init/switchSpace (or halt during activation) -> fix in code + test. I2 README: verify claim that local DB is stored unencrypted with spaceKeySource, document if true. Fix-before-PR minors: beforeRestore return type unify; WorkspacesOfflineError cause via super. README wording: onRemoteApplyFailed abandons current catch-up page; seed hook read per activation.
Final: Ruling: halt made sticky in code (not just doc) — Task 2 ruling said "lifetime"; a halt that a later switchSpace silently undoes contradicts it — cost: small code + 1 test.
Task 5: CI parity (node:22, both trees run in parallel containers): all lint/type/i18n green both. runtime 50/414 -> 54/438; ops 29/209 both; app 2459 both (1 GoalForm 5s timeout on PR2 tree under parallel load; file passes alone 21/21); core 1 budget-snapshot 5s timeout on BOTH trees (passes alone 26/26); test_tz same 17 failures both (16 goals-yearly + 1 budget-snapshot timeout); build_app vite ok, go missing both. core/app untouched by the branch.
Task 5: Ruling: the two 5s timeouts are load flakiness from running two CI containers at once — identical core flake on the PR1 tree, both files pass alone, branch touches neither package — cost if wrong: a real flake would show in upstream CI, which runs one job per runner.
Task 5: complete (commit 5050b7f)
Final: fixed I1 halt sticky across init/switchSpace/activation in progress — 2 tests RED→GREEN, runtime 54/440 (b1e4786)
Final: fixed beforeRestore type + WorkspacesOfflineError cause via super (c392adf)
Final: fixed I2 README local storage with external key (verified: SQLite unencrypted at rest, key memory-only) + hook wording (f6e361d)
Final: fixed onRemoteApplyFailed JSDoc in two files (6979946)
Final: re-review: 5/5 addressed, JSDoc leftover then fixed; 0 new breakage.
Final: Ruling: JSDoc leftover fixed without a second re-review — comment-only diff matching the README wording the re-reviewer already accepted; lint+type-check green — cost: a wording nit.
