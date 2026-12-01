# SDD ledger — plan: /home/fede9/Progetti/lzc-budgero/docs/superpowers/plans/2026-12-01-budgero-ops-package.md

Spec: /home/fede9/Progetti/lzc-budgero/docs/superpowers/specs/2026-12-01-budgero-headless-upstream-design.md
Worktree: ~/Progetti/budgero-wt-ops, branch feat/ops-package from origin/master 15d064b5.

## Pre-flight
| Pair / task | Produces vs consumes | Finding |
|---|---|---|
| T1→T2 | T1 `@budgero/ops/runtime` setRuntime/getRuntime + exports `.`,`./runtime`,`./shared`,`./legacy-format` → T2 imports them | consistent |
| T1→T2 | T1 Dockerfile COPY lines; verified by docker build in T2 Step 6 | consistent (check deferred by design) |
| T1→T3 | T1 vitest lingui macro in ops; T3 extraction via app lingui config | consistent |
| T2→T3 | T2 moves files containing lingui macros; T3 restores extraction coverage | between T2 and T3 i18n:check may differ; T2 runs only type/lint/test, T3 runs i18n — fine |
| T1 self | test runtime.spec vs runtime.ts | consistent |
| T2 self | Step 5 test-count invariant vs T1's 2 new ops tests | Ruling: invariant compares app+ops minus runtime.spec's 2 tests — runtime.spec is new, not moved — cost if wrong: false alarm only |
| T2 self | Step 6 "grep -c function setRuntime" is a heuristic | Ruling: implementer may identify the ops holder by any reliable means (e.g. a unique string in runtime.ts) and must ledger how — cost: none |
| T3 self | sweep paths relative to packages/app (`../ops/src/...`) | consistent with allowlist keys unchanged |
| T4 | test:tz listed "not required" for ops | Ruling: run test:tz as baseline does (core+app); ops under TZ not required |
Task 0: baseline running in node:22 container (ci-baseline/summary.txt); install in worktree ok.
Ruling: implementers/reviewers on opus — sonnet returns model_not_found (404) — cost: higher token spend only
Task 1: Ruling: ops vitest uses LINGUI_CONFIG ??= ../app/lingui.config.ts — the app owns the single catalog and Task 3 adds ../ops/src to its include, so one config is the truth — cost if wrong: a separate ops config later, small.
Task 1: Ruling: vitest.setup.ts in ops eslint ignores — matches *.config.ts being ignored in runtime — cost: none.
Task 1: complete (commits 15d064b..c274c8c, review clean; 4 minor carried: ops vitest aliases -> Task 2; LINGUI_CONFIG include -> Task 3; runtime.spec order dependence -> Task 2 add afterEach reset; vitest.setup.ts lint-ignored, accepted)
Task 0: baseline (node:22, 15d064b5): all steps rc=0 except build_app rc=1 (go: not found, pre-existing env; vite build ok). core 138 files/1552 passed/13 skipped; runtime 50/414; app 387 files/2666 passed. en.po saved as baseline-en.po.
Task 2: Ruling: split 28 move / 23 stay (UndoStore.group.test.ts counted) — brief's classification rule is the authority, the 29/22 figure was an estimate — cost: none.
Task 2: Ruling: mock-reach check replaced by reverse check (disable ops mock: 26 ops files fail; 30 app files failed before ops mock added = 56 reach) — the plan's throw-in-getRuntime cannot detect anything because the mock replaces runtime.ts — cost: none, stronger proof.
Task 2: open item for review: lint-staged has no glob for packages/ops (implementer had to run prettier by hand).
Task 2: complete (commits c274c8c..967cfd4, review clean; minors carried: lint-staged glob for packages/ops -> Task 3; squash 967cfd4 into 00b4956 -> final (history rewrite before PR); test output noise vs baseline -> Task 4 check)
Task 3: Ruling: sweep scans 1089 vs 1087 base; +2 = new ops index.ts, runtime.ts; all 25 moved files scanned — plan's 'count = baseline' meant 'no moved file lost' — cost: none.
Task 3: complete (commits 967cfd4..dea89e6, review clean, 1 minor accepted: ops glob lints root config files like core)
Final-prep: squashed 967cfd4 into move commit (local only, never pushed); tree identical to dea89e6. New SHAs: c274c8c, cdcf863, fe27825, 3eeddec.
Task 4: CI parity (node:22). PR tree: all steps rc=0 except test_tz rc=1 and build_app rc=1, same as baseline. test_tz: 16 goals-yearly failures under TZ=America/New_York on both trees (baseline also 1 flaky budget-snapshot); both stop at core so app-under-TZ unrun on either. build_app: vite ok, go not found on both. Counts: core 138/1552 both; runtime 50/414 both; app 387/2666 -> app 359/2459 + ops 29/209 (207 moved + 2 runtime.spec) = 388 files incl. new runtime.spec, 2666 moved+stayed. Warn/error lines in test_app log: 137 -> 102 (tests moved, none new).
Task 4: complete (no code commits; evidence above)
Final review: fix first. I1 test:tz drops moved ops specs -> fix. M1 tsconfig @budgero/ops/* wildcard wrong -> fix. M5 README package table row -> fix.
Final: minor (deferred): duplicated mock bodies in staying app specs (each spec self-contained, upstream style)
Final: minor (deferred): OpsRuntime.mutationsRouter unused by moved source (kept: specs mock it, UndoStore/headless read it via the same holder later)
Final: minor (deferred): exports map repeated in five config files (aliases are how the repo wires core too)
Final: minor (deferred): extra no-restricted-imports eslint rule vs packages/runtime (guards the no-app-import constraint)
Final: fixed I1 test:tz runs test:ops under NY and Auckland — ops 29/209 pass both TZ; base same 28 specs 28/207 both TZ (7f87b9a)
Final: fixed M1 explicit tsconfig paths for @budgero/ops/{runtime,shared,legacy-format}; type-check:all green (7f87b9a)
Final: fixed M5 README package row (7f87b9a)
Final: Ruling: scoped re-review done by controller reading the 5-line fix diff instead of a subagent — every hunk maps 1:1 to a finding and the fixer's runs cover it — cost if wrong: a typo in README/tsconfig, caught by CI.
