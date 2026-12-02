# SDD ledger — plan: /home/fede9/Progetti/lzc-budgero/docs/superpowers/plans/2026-12-01-budgero-headless-readonly.md
Spec: /home/fede9/Progetti/lzc-budgero/docs/superpowers/specs/2026-12-01-budgero-headless-upstream-design.md
Worktree ~/Progetti/budgero-wt-headless-ro, branch feat/headless-read from feat/runtime-hooks 2c6983d3 (PR 2 rebased onto PR 1 #167 at d31cbd46; plan's 69799462 = same content pre-rebase).
Task 0: baseline runtime 54/440, ops 29/209, app 375/2589 (measured 02/12 on PR 1 tree), type-check:all ok. Node 24 locally (CI parity in node:22 at Task 6).
Ruling: subagents on opus — sonnet returned model_not_found earlier this session — cost only.

## Pre-flight
| tasks | shared | finding |
|---|---|---|
| T1↔T2 | startup.ts defaultDeps.startApi imports api/server.ts; bundle.smoke (T1) hits /healthz, /v1/status | T1 cannot build or pass bundle.smoke without server + status routes |
| T1↔T3 | main.ts (init dispatch), config validation (loadConfig) | consistent: T3 consumes loadConfig from T1 |
| T2↔T5 | docs/api.md (T2) linked from guide (T5) | consistent |
| T3↔T4 | T3 Step 5 needs image from T4 | plan already defers Step 5 to after T4 |
| T4↔T6 | Dockerfile rulings feed T6 diff-stat check | consistent |
| T1 self | Step 4 test may fail ⇒ pull allowUpload from 133012be | conditional, plan names the fallback |
| T5 self | bench image from selfhost.Dockerfile build | consistent with Review Focus 4 (version must match) |
Ruling: api/server.ts, api/result.ts, api/routes-status.ts move into Task 1 (healthz + status only, NEED status/admin minimal); Task 2 adds routes-read, routes-admin, body, docs/api.md and the route tests — startup and bundle.smoke need a server to exist — cost: Task 1 diff a bit larger.
Task 1: dispatched implementer (opus), BASE 2c6983d3
Task 1: implementer DONE_WITH_CONCERNS, commit 331e7e47, headless 247/247 (20 files).
Ruling: new state `restoring` replaces fork `draining` for restore windows (reads closed); Task 2 quarantine retry uses it — needed by restore rules without an outbox — cost: one state name upstream may question.
Ruling: one-line export of readSnapshotVersions from packages/runtime/src/index.ts stays in PR 3 (PR 3 is its only consumer; noted in PR body) — cost: a runtime line in a headless PR.
Ruling: Step 4 test passed first run (no RED): runtime skips upload on reconnect with empty queue; test pins the behaviour, uploadBlob still throws as backstop — no allowUpload port — cost: a future runtime change that uploads on reconnect would be caught only by this test, which it is designed to catch.
Task 1 review: spec ✅, Needs fixes (2 Important).
Ruling: I1 plan-mandated `ExitCode 76` — no producer in read-only (only writes/engine scheduled 76); spec says write paths absent ⇒ remove 76 from type/RANK/EXIT/tests; PR 4 re-adds it — cost: PR 4 re-adds a few lines.
Ruling: I2 rebuilds.log (supervisor-only) ⇒ drop `last_exit`/`restores_24h` reading from rebuilds.log; compute from what the worker itself writes (exit-info) if trivial, else drop the fields — no supervisor upstream — cost: fewer status fields.
Task 1: minor (deferred): startup.ts:73 ApiCtx.bench comment mentions /v1/debug/db (route arrives Task 2).
Task 1: minor (deferred): --config-dir as last arg with no value keeps default instead of config:argv.
Task 1: minor (deferred): coordinator-deps "no outbox deps" test is a name filter.
Task 1: minor (deferred): /healthz 200 during `restoring` — guide must state it (Task 5).
Task 1: fix round 1/5 (4 addressed, 0 open — exit 76 removed (RANK table deleted, first exit wins), last_exit from exit-info, restores_24h dropped; commits 331e7e4..0595dd1)
Task 1: minor (deferred): readExitInfo casts JSON without shape check (old-format exit-info ⇒ one malformed last_exit after upgrade).
Task 1: minor (deferred): readExitInfo/clearExitInfo run before acquireWorkerLock (pre-existing in fork).
Task 1: complete (commits 2c6983d..0595dd1, review clean after 1 round)
Task 2: dispatched implementer (opus), BASE 0595dd11
Task 2: implementer DONE, commit ca246ecb, headless 299/299 (22 files); Step 3 passed first run, mutation-checked by implementer
Task 2: minor (deferred): api.md state table lacks GET /v1/debug/db (bench-only, any state).
Task 2: minor (deferred): concurrent quarantine retry can both pass live check (harmless, exit idempotent).
Task 2: minor (deferred): 404 sweep test names /v1/admin/outbox/x/drop (asserts absence only).
Task 2: minor (deferred): routes-admin ctx.quarantine! relies on not_configured 404 in dispatch.
Task 2: complete (commits 0595dd1..ca246ec, review clean)
Task 3: dispatched implementer (opus), BASE ca246ecb. Ruling: Step 5 (container check) run by controller after Task 4 — needs the image — cost: none.
Task 3: implementer DONE, commit 0166f76a, headless 316/316 (23 files)
Task 3: minor (deferred): init temp write uses flag 'w' (stale/symlinked .tmp.<pid> followed; container pid often 1) — fix flag 'wx' after rm.
Task 3: minor (deferred): partial-write failure leaves renamed secrets without config.json (next run exits 3, needs --force).
Task 3: minor (deferred): main.ts runInit has no .catch — unexpected rejection prints a stack.
Task 3: minor (deferred): `--user --force` takes --force as value (mirrors worker parseArgs).
Task 3: minor (deferred): extra stdin lines ignored.
Task 3: minor (deferred): unwritable-dir test skips under root — Step 5 container check covers uid 1001.
Task 3: complete (commits ca246ec..0166f76, review clean)
Task 4: dispatched implementer (opus), BASE 0166f76a; Task 3 Step 5 (container check) delegated to Task 4 implementer — needs the image.
Task 4: implementer DONE, commit 4f66a9e0, image 194MB healthy, Task 3 Step 5 passed (4 files 1001 -rw-------, EACCES message). Host port publish unverified on WSL (Docker Desktop).
Task 4: minor (deferred): USER 1001 vs named user headless (cosmetic).
Task 4: minor (deferred): container healthy while not_configured (/healthz 200) — guide must say (Task 5).
Task 4: minor (deferred): published host port unverified from WSL; recheck in Task 6 walk-through.
Task 4: complete (commits 0166f76..4f66a9e, review clean)
Task 5: dispatched implementer (opus), BASE 4f66a9e0. Ruling: bench port (not done in Task 1) happens here — plan's Task 5 lists bench files — cost: none.
Task 5: implementer DONE (b61e0f15, c3c27a6d); headless 332 pass/30 skipped; bench not run (Task 6). Dispatched reviewer (opus).
Task 5: review — spec ❌, Changes requested (1 Critical C1 ws origin claim false, 1 Important I1 tag v1.23.1 lacks headless). Review: task-5-review.md
Task 5: minor (deferred): M1 "outbox" wording in bench/peer.ts:896, test/bench.helpers.ts:211 (say "offline queue").
Task 5: minor (deferred): M2 exit-code table lead-in implies 143 restarted.
Task 5: minor (deferred): M3 version_mismatch wording implies self-recovery; needs restart.
Task 5: minor (deferred): M4 api.md example versions use "v" prefix (real values bare).
Task 5: minor (deferred): M5 user-guide blob/master link 404 until merge — note in PR body.
Task 5: minor (deferred): M6 run-headless waitExitCode race after relaunch (only if Task 6 flakes).
Task 5: Ruling: C1 fix = BUDGERO_ORIGIN on the headless service set to the server's APP_URL origin (http://localhost:3001 when APP_URL unset) — leaves the server's origin list and browser untouched — cost if wrong: one guide paragraph rewrite.
Task 5: Ruling: I1 fix = placeholder tag (<release>) + note "first release that contains headless.Dockerfile"; build-from-checkout of master shown as the working path until then — cost: none.
Task 5: fix round 1/5 (2 addressed, 0 open — C1 ws origin, I1 release tag; commits c3c27a6..60dda6b)
Task 5: minor (deferred): M7 guide says "origin of your APP_URL" but server compares APP_URL string exactly (config.go:224) — trailing slash/path mismatch.
Task 5: complete (commits 4f66a9e..60dda6b, review clean after 1 fix round)
Task 6: dispatched implementer (opus), BASE 60dda6be. Ruling: implementer writes the PR body draft raw; controller runs no-ai-slop then sepia-refactor on it (skills are human-text review, controller-owned) — cost: none. [resolved: PR 2 = #172] Ruling: PR 2 number unknown (not opened) — draft keeps placeholder #<PR 2> — cost: one edit at opening.
Task 6: implementer DONE_WITH_CONCERNS (42747a9, 1396cb4, e737c9a, b8219b1, 891948f). Bench M1 30/30 (258 s). CI parity node:22 identical to base (runtime 54/440, ops 29/209, app 375/2589, core 139/1631; tz/build_app fail both). Leak grep empty. Guide walk-through reached live.
Task 6: Ruling: b8219b1b touches packages/app (one generated line in knowledge-base.generated.ts) — required because the user-guide .mdx changed and scripts/ci/changes.test.mjs fails without it; the plan's "nothing under packages/app" targets hand edits — cost: one extra file in the PR diff, explained in the PR body.
Task 6: minor (deferred): Docker Desktop mirrored-networking port publish flake (bind: address already in use) — host env, not the image.
Task 6: minor (deferred): core recurring-splits.node.spec.ts UpdatedAt second-boundary flake (untouched package).
Task 6: review — spec ✅, needs fixes (1 Important: 42747a9a retry-before-exit has no CI test). Review: task-6-review.md
Task 6: minor (deferred): startup.ts:334 res.end before exit relies on small sync write; gate on res.on('finish') if it flakes.
Task 6: Ruling: the 3 PR-draft minors (run 2 not "first run"; name generated packages/app file; test:core flake note) are fixed by the controller during the prose pass — the draft is controller-owned — cost: none.
Task 6: Ruling: guide minor "piped init leaves secret files on host" joins fix round 1 — secrets hygiene in user-facing docs, one line — cost: none.
Task 6: PR body draft: 3 factual minors fixed by controller (+ master-link 404 note, Task 5 M5); no-ai-slop 2 edits (colon reveal in bench-bug sentence, hedged follow-up offer); sepia-refactor review: clean (venue corpus = PR 1/2 bodies, residue/density/stance/specificity/formatting/conclusion pass) → ship, no edits.
Task 6: fix round 1/5 (2 addressed, 0 open — I1 retry-before-exit CI test, G1 piped-init secret cleanup; commits 891948f..d73b7ed)
Task 6: minor (deferred): guide piped-init snippet — umask 077 persists in user shell (wrap in subshell); shred missing on stock macOS; files deleted even when init fails.
Task 6: complete (commits 60dda6b..d73b7ed, review clean after 1 fix round)
Final review: dispatched (opus), range 2c6983d3..d73b7edb.
Final review: ready after fixes — 0 Critical, 1 Important (worker crash-loops exit 1 uncaught on unwritable /data: single-instance.ts:85 EACCES), 5 Minor. Reviewer agrees with all rulings.
Final: Ruling: the reviewer's must-fix deferred minors (T5 M2, M3, M4, M7; T6 piped-init subshell/shred fallback) enter the single fix wave with the Important — reviewer triaged them as must-fix before upstream, all doc one-liners — cost: none.
Final: Ruling: PR body errors (POST 404 claim vs admin routes, 332→333, "M1 30/30" = 29 M1 + 1 integration) fixed by controller — draft is controller-owned — cost: none.
Final: fix wave dispatched (opus, resumed Task 6 implementer), FIX_BASE d73b7edb.
Final: PR body fixed (POST 404 exception, 333 tests, 29 M1 + 1 integration).
Final: fix wave done (4ea3a239, 6a812008); headless 334 pass/30 skipped. Scoped re-review dispatched (opus).
Final: re-review — F1–F6 ADDRESSED; 1 new Important: guide piped-init reads $BUDGERO_PASSWORD/$BUDGERO_SPACE_KEY with no instruction how to set them (export ⇒ shell history + env leak).
Final: Ruling: that residual Important is load-bearing (secrets hygiene in a public guide; Federico's rule: secrets never in argv/logs/history) — smallest change: `read -rs` both vars without export before the block, `unset` after; applied via the implementer and diff-checked by the controller, not a second review wave — cost if wrong: one doc snippet.
Final: minor (deferred): guide :281 says exit-1 reason appears in next last_exit — not for config:dir (exit-info unwritable, stays null).
Final: minor (deferred): guide :93 "on a bind mount" ⇒ "a bind mount not writable by uid 1001".
Final: minor (deferred): startup.ts:313 clearExitInfo before lock, no try — stale exit-info in now-unwritable dir still exits uncaught.
Final: residual fixed 1ae9e91d (read -rs + unset), controller diff-checked; leak grep empty; tree clean. PR body: 334 tests.
Minors wave (02/12/2026, on Federico's request): 15 deferred minors fixed (7fe2cf09, 7ce9714c, d05fe915), HEAD d05fe915; headless 345 pass/30 skipped. Review: 15/15 ADDRESSED, 0 Critical/Important.
Minors wave: Ruling: left out by design — concurrent retry (exit idempotent), extra init stdin lines, root-skipped test (container check covers 1001), USER 1001 numeric, docker/core flakes (env, untouched package), piped-init files deleted on init failure (secrets re-entered with read -rs) — cost: none user-visible.
Minors wave: minor (open): m1 config:locked worker writes its own exit-info into shared dir (pre-existing); m2 two inits racing same temp name (both pid 1) can delete each other's temp, fails safe exit 2; m3 inline --flag=--value rejected (no documented value affected); m4 clearExitInfo failure after the lock exits uncaught (edge).
PR 3 opened 02/12/2026 as #173 (head 29376b2d, 21 commits, 87 files) after #172 merged (2ce73f06); rebased on master, suites equal to master.
