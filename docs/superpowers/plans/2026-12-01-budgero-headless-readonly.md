# Headless client, read-only (upstream PR 3) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** add `packages/headless` to upstream as a read-only Node client, with a platform-agnostic `headless.Dockerfile`, an `init` command and a self-host guide.

**Architecture:** port the fork's `packages/headless` onto PR 2's branch, keeping only what reads (bootstrap, live catch-up, remote-apply quarantine, restore rules, REST read/status/admin routes) and leaving out every write path (outbox, ledger, send window, write engine, push drain). It imports the registry from `@budgero/ops` and the hooks from `@budgero/runtime` (PR 1 and PR 2). The image runs the worker directly, with no supervisor; the guide relies on `restart: unless-stopped`.

**Tech Stack:** Node 22, TypeScript 5.6, esbuild, Vitest 4, sql.js, `ws`, Docker.

**Spec:** `docs/superpowers/specs/2026-12-01-budgero-headless-upstream-design.md` ("PR 3 — headless, read-only").

## Global Constraints

- Base: branch `feat/runtime-hooks` (PR 2) in `~/Progetti/budgero-wt-hooks`, HEAD `69799462`. New worktree `~/Progetti/budgero-wt-headless-ro`, branch `feat/headless-read`. If PR 1 or PR 2 gets rebased first, rebase onto it.
- Source: fork worktree `~/Progetti/budgero-wt-headless` (read-only), HEAD `05ea9102`. Copy files from it (`git show 05ea9102:<path>`). The fork's history does not travel.
- Write routes are **absent, not disabled**. None of these files, symbols or tests exist in this PR: `src/writes/**`, `platform/ledger.ts`, `platform/queue-storage.ts`, `api/routes-write.ts`, `api/op-policy.ts`, `POST /v1/admin/outbox/{id}/drop`, `GET /v1/mutations/{id}`, `GET /v1/ops`, config `readOnly` / `allowDestructive`, state `draining` / `outbox_blocked`, exit 75, halt reasons `nack_blocked`, `outbox_write_failed`, `queue_cleared`, bench M2 and push-drain. The runtime deps `queueStorage`, `allowUpload`, `onMutationAck`, `onMutationNacked` and `receiveIdle` are not passed: PR 2 does not have them.
- No `@shared/*` alias and no `../app` path anywhere in `packages/headless`: the registry comes from `@budgero/ops`, and the runtime is fed through `setRuntime` from `@budgero/ops/runtime`, which replaces `platform/global.ts` and its esbuild/vitest alias.
- Config dir: default `/data`, overridden by env `HEADLESS_CONFIG_DIR`, then by flag `--config-dir`. Files `config.json`, plus `password`, `space.key` and `tokens` at mode 0600. The `tokens` format is unchanged (`name:role:token`, roles `read|write|admin`; `write` is accepted and grants nothing beyond `read` in this PR).
- `config.json` keys: `url`, `user`, `spaceId`, `budgetId`, optional `port` (default 8787). Unknown keys are still `config:<key>` errors.
- Image: `headless.Dockerfile` at the repo root, built from the checkout (`docker build -f headless.Dockerfile -t budgero-headless .`). Base `node:22-alpine`, pnpm `11.1.2` as in `selfhost.Dockerfile`, non-root uid/gid 1001, `/data` created and owned by 1001 and declared `VOLUME`, `EXPOSE 8787`, `HEALTHCHECK` on `/healthz`, `ENTRYPOINT ["node", "/app/dist/headless.mjs"]`. No busybox, CGI, supervisor or `entrypoint.sh`.
- Platform-agnostic: no mention of Lazycat, `lzc`, the NAS, Ambrogio, `/lzcapp`, `172.18.0.1`, `fliva/*`, `f-liva` or fork tags in code, comments, tests, docs or commits. Comments that explain Lazycat behaviour get reworded to the general cause (e.g. `'::'` is dual-stack because some container networks resolve `localhost` to `::1` first).
- English only. Docs are not translated (the maintainer handles `de/es/fr/nl`).
- Commits: terse conventional, no AI attribution, no `Co-Authored-By`. No push, no PR.

## Review Focus

1. A read-only client never uploads a snapshot and never puts a mutation frame on the wire, even after a remote catch-up, a restore and a reconnect, although PR 2 has no `allowUpload` gate. Task 1 Step 4 pins this; if the test shows an upload attempt, PR 3 takes `allowUpload` from fork commit `133012be` (runtime part plus its test) as its first commit, with a ruling in the ledger.
2. `init` handling of secrets: password and space key are read without echo and never appear in argv, logs or stdout. Files are written 0600 and owned by the running uid. A second run without `--force` exits 3 and leaves the files byte-identical. Piped stdin (no TTY) works. Task 3 tests.
3. A fresh named volume on `/data`: `init` and the worker work as uid 1001 with no manual `chown`. A bind mount the uid cannot write makes `init` fail with a message that names the directory and uid 1001, not a stack trace. Task 3 Step 5 and Task 4 Step 4.
4. A headless built from a different version than the server halts `version_mismatch`. The process stays up, `/healthz` returns 503 and `/v1/status` shows the reason, so `restart: unless-stopped` does not loop. Task 2 Step 3 and the guide's troubleshooting table.
5. Leak check: `grep -rniE "lazycat|lzc|\bnas\b|ambrogio|fliva|f-liva|172\.18|/lzcapp" packages/headless headless.Dockerfile docs/selfhost-headless.md` prints nothing. Task 6 Step 1.

---

### Task 0: Worktree and baseline

- [ ] **Step 1:** `git -C ~/Progetti/budgero worktree add -b feat/headless-read ~/Progetti/budgero-wt-headless-ro feat/runtime-hooks`, then `CI=true pnpm install --frozen-lockfile`, then `pnpm run build:core && pnpm run build:runtime`.
- [ ] **Step 2:** Record a baseline in the ledger: runtime, ops and app test counts, plus `type-check:all`. Expected values (as PR 2): runtime 54/440, ops 29/209, app 359/2459.

### Task 1: Package core (bootstrap and live catch-up, no API yet)

**Files:**
- Create `packages/headless/` with `package.json`, `tsconfig.json`, `esbuild.mjs`, `vitest.config.ts`, `eslint.config.js` (modelled on `packages/ops/eslint.config.js`) and `.gitignore`.
- Create these `src/` files: `main.ts`, `startup.ts`, `config.ts`, `state.ts`, `errors.ts`, `exit-codes.ts`, `exit-info.ts`, `crash-points.ts`, `locks.ts`, `logging.ts`, `single-instance.ts`, `rebuild.ts`, `version.ts`, `runtime/{coordinator,restore-rules}.ts`, `platform/{database,files,halts,http,lingui,quarantine,services,storage,websocket}.ts`.
- Create the tests that exercise only these files, read from the fork: `config`, `database`, `exit-codes`, `files`, `halts`, `http.classify`, `http.contract`, `locks`, `logging`, `quarantine`, `rebuild`, `restore-rules`, `single-instance`, `state`, `storage`, `websocket`, `coordinator-deps`, `main.startup`, `bundle.smoke`.
- Modify root `package.json` to add the scripts `build:headless`, `test:headless`, `type-check:headless` and `lint:headless`. Add `type-check:headless` to `type-check:all`, and add a `packages/headless/**/*.{js,ts}` lint-staged entry like ops. Also modify `pnpm-lock.yaml`.

**Interfaces — Produces:**
- `DEFAULT_CONFIG_DIR = '/data'`.
- `parseArgs(argv)` reads `HEADLESS_CONFIG_DIR` before `--config-dir`. The flags `--bench` and `--crash-at` stay; `--backoff-ms` goes (that was the supervisor's flag).
- `HeadlessConfig { url; user; spaceId; budgetId; port }`.
- `ExitCode = 76 | 77 | 78 | 1 | 143`.
- `HeadlessState` without `draining` / `outbox_blocked`.
- `buildCoordinator(ctx)` with no `outbox` or `writes` in `CoordinatorCtx`, and no `executeMutation` in its return value.
- `@budgero/ops` and `@budgero/ops/runtime` dependencies, `workspace:*`.

- [ ] **Step 1:** Copy the files from `05ea9102` and strip the write paths, by this rule: a symbol, field, branch or test that only a write, the outbox, the ledger, the send window or the push drain reaches is deleted, not stubbed. `restore-rules` keeps `outboxSize` fed by `coordinator.peekQueueLength()` (always 0 here) only if removing it changes a kept test's assertion; otherwise remove it. Put each deletion that was not obvious in the ledger.
- [ ] **Step 2:** Replace the `@shared` imports. `coordinator.ts` imports `executeMutationOp`, `getUndoSpec`, `getInvalidatesForOp` and `isUnrecordedOp` from `@budgero/ops`, and `bindRuntime` calls `setRuntime` from `@budgero/ops/runtime`. Delete `platform/global.ts` and the `@shared*` aliases in `esbuild.mjs` and `vitest.config.ts`. Add `@budgero/ops/*` and `@budgero/ops` aliases to `../ops/src` (as the app does). Keep the lingui macro alias to `platform/lingui.ts`. Then `grep -rn "@shared\|\.\./app" packages/headless` prints nothing.
- [ ] **Step 3:** Config dir. Write these tests in `config.test.ts` / `main.startup.test.ts`:
  - `parseArgs([])` with no env gives `dir === '/data'`;
  - with `HEADLESS_CONFIG_DIR=/x` it gives `/x`;
  - `--config-dir /y` wins over the env;
  - `config.json` containing `readOnly` gives `ConfigError('config:readOnly')`.
  Each test is RED before its change and GREEN after.
- [ ] **Step 4:** Add a test to `coordinator-deps.test.ts`: `read-only client: no upload and no mutation frame after catch-up, restore and reconnect`. It drives the fixture through a catch-up of remote mutations, an `out_of_band` restore and a reconnect, then asserts that `uploadBlob` was never called and that the WebSocket shim saw no frame with `type === 'mutation'` (Review Focus 1). If it fails, see Review Focus 1.
- [ ] **Step 5:** Run `pnpm run test:headless`, `pnpm run type-check:headless`, `pnpm run lint:headless` and `pnpm run build:headless`. All green. `bundle.smoke` starts `dist/headless.mjs` and finds `not_configured` on an empty dir.
- [ ] **Step 6: Commit** `feat(headless): read-only Node client for a self-hosted space`.

### Task 2: REST API (read, status, admin)

**Files:**
- Create `src/api/{server,result,body,routes-read,routes-status,routes-admin}.ts`.
- Create the tests `api.routes`, `api.reads` and `api.admin` (admin covers the quarantine routes only).
- Create `packages/headless/docs/api.md`.
- Modify `src/startup.ts` to start the API.

**Interfaces — Produces:**
- Routes: `GET /healthz`, `GET /v1/status`, the read routes of `routes-read.ts` as in the fork, `GET /v1/debug/db`, `POST /v1/admin/quarantine/{key}/ack`, `POST /v1/admin/quarantine/{key}/retry`.
- Any other method or path returns 404, including a `POST` under `/v1/` (the fork's "writes without a route answer by the §7.3 table" fallback goes).
- `/v1/status` has no `outbox_*` fields.

- [ ] **Step 1:** Port the files and strip the write paths (Task 1 Step 1 rule). In `server.ts`, `NEED` keeps `status`, `read` and `admin` only.
- [ ] **Step 2:** Add tests in `api.routes.test.ts`:
  - `POST /v1/transactions with a write token ⇒ 404`;
  - `GET /v1/mutations/x ⇒ 404`;
  - `read token on an admin route ⇒ 403 role`;
  - `no bearer ⇒ 401`.
- [ ] **Step 3:** Add test `halted version_mismatch: /healthz 503, /v1/status 200 with state halted and reason version_mismatch, process does not exit` (Review Focus 4). It uses the `main.startup` fixture, with `versionLatest` returning a different version and the `exit` dep spied: `exit` is never called.
- [ ] **Step 4:** `docs/api.md`: auth, states, field names, status, read routes and admin, taken from the fork, with the "Writes" section and every write field removed. The header says "v1, read-only" and its spec line becomes a link to `../../../docs/selfhost-headless.md`.
- [ ] **Step 5:** Run `pnpm run test:headless`, `type-check:headless` and `lint:headless`. All green.
- [ ] **Step 6: Commit** `feat(headless): REST read, status and admin routes`.

### Task 3: `init` command

**Files:**
- Create `src/init.ts` and `test/init.test.ts`.
- Modify `src/main.ts`: `argv[0] === 'init'` dispatches to `runInit`.

**Interfaces — Produces:**
- `runInit(argv: string[], io: { stdin: NodeJS.ReadableStream; stdout; stderr; isTTY: boolean; uid: number; env }): Promise<number>`, which returns the exit code.
- Flags: `--url`, `--user`, `--space-id`, `--budget-id` (all required), `--port`, `--force`, `--config-dir` (same precedence as the worker).
- Exit codes: 0 ok; 2 invalid input, nothing written; 3 a secret already exists and `--force` is absent.
- It writes `config.json` (0600) and `password`, `space.key` and `tokens` (0600). Each one goes through a temp file in the same dir and then a rename. `tokens` holds `reader:read:<64 hex>` and `admin:admin:<64 hex>` from `crypto.randomBytes(32)`.
- stdout carries exactly one line: the read token. Every prompt and message goes to stderr.

Semantics are those of the lzc-budgero `docker/headless/provision.sh`, rewritten in TS. Validation is the worker's own: the files `init` writes must pass `loadConfig`.

- [ ] **Step 1: Write failing tests** in `init.test.ts`, using a tmp dir and piped stdin `"pw\n<base64 of 32 bytes>\n"`:
  - `writes four files that loadConfig accepts`: `loadConfig(dir, uid)` returns the config and secrets, and `secrets.tokens.map(t => t.role)` equals `['read','admin']`;
  - `stdout is exactly the read token`: it matches `/^[0-9a-f]{64}\n$/` and equals the `reader` token in the file;
  - `secrets never reach stdout or stderr`: neither output contains `pw` or the base64 key;
  - `modes 0600`: all four files;
  - `second run without --force ⇒ 3, files unchanged` (sha256 of each file before and after);
  - `--force replaces`;
  - `space key of 31 bytes ⇒ 2, nothing written`;
  - `budget-id 0 ⇒ 2`;
  - `url with userinfo ⇒ 2`;
  - `unwritable dir ⇒ 2, stderr names the dir and "uid"` (Review Focus 3).
- [ ] **Step 2:** Run `pnpm --filter @budgero/headless exec vitest run test/init.test.ts`. Expected: FAIL (no `init.ts`).
- [ ] **Step 3:** Implement `runInit`. With a TTY, it reads with echo off (`readline` with a muted output). Without one, it reads stdin lines.
- [ ] **Step 4:** Run the same command. Expected: PASS. Then the full `test:headless` is green.
- [ ] **Step 5:** Manual check inside a container, done after Task 4 builds the image and recorded in the ledger. On a fresh named volume, `printf 'pw\n%s\n' "$KEY" | docker run -i --rm -v hl-test:/data budgero-headless init --url http://server:3001/api/v1 --user u --space-id s --budget-id 1` prints one token. `docker run --rm -v hl-test:/data --entrypoint ls budgero-headless -ln /data` shows four files owned by 1001 at mode `-rw-------`.
- [ ] **Step 6: Commit** `feat(headless): init command writes config and secrets`.

### Task 4: `headless.Dockerfile` and CI

**Files:**
- Create `headless.Dockerfile` and `.dockerignore` entries if the repo has a `.dockerignore`.
- Modify `.github/workflows/ci.yml`, `scripts/ci/changes.mjs` and `scripts/ci/changes.test.mjs`.

**Interfaces — Produces:** image as in Global Constraints. The build stage copies the manifests of `core`, `runtime`, `ops` and `headless` plus the root workspace files, runs `pnpm install --frozen-lockfile`, then `pnpm --filter @budgero/headless build`, and copies `sql.js` out of `node_modules`, as the fork's Lazycat Dockerfile does. The runtime stage holds only `dist/` and `node_modules/sql.js`.

- [ ] **Step 1:** Write `headless.Dockerfile`. `HEALTHCHECK --interval=30s --timeout=5s --start-period=60s CMD wget -qO- http://127.0.0.1:8787/healthz >/dev/null || exit 1`. Add `ENV HEADLESS_CONFIG_DIR=/data`. Add OCI labels only for `org.opencontainers.image.source` = the upstream repo URL and `licenses` = `AGPL-3.0-only`.
- [ ] **Step 2:** Build with `docker build -f headless.Dockerfile -t budgero-headless .`. Expected: success. `docker run --rm budgero-headless` on an empty volume logs `not_configured`, and `/v1/status` answers 200 `{"state":"not_configured"}`. Record the image size in the ledger.
- [ ] **Step 3:** CI.
  - In `changes.mjs`, the app-plan regex gains `headless`, and `changes.test.mjs` gets a case for `packages/headless/src/main.ts`.
  - In the `ci.yml` web job, add `Lint headless` after `Lint ops` and `Test headless` after `Test ops`, with the same `if:` as their neighbours. `Type-check` already covers headless through `type-check:all`.
  - Run `node --experimental-strip-types --test scripts/ci/changes.test.mjs`. Expected: pass.
- [ ] **Step 4:** Confirm the other Dockerfiles still build with the new workspace package: run `docker build -f selfhost.Dockerfile --target frontend-builder .`. Expected: green. If the frozen install fails on the missing `packages/headless` manifest, add its `COPY` line to `selfhost.Dockerfile` and `app.Dockerfile`, and record a ruling in the ledger. Then do the manual check from Task 3 Step 5.
- [ ] **Step 5: Commit** `build(headless): headless.Dockerfile and CI steps`.

### Task 5: Self-host guide, user-guide link, README, bench

**Files:**
- Create `docs/selfhost-headless.md`.
- Modify `docs/user/self-hosting-guide.mdx` (one paragraph), `packages/headless/README.md`, `bench/*`, `test/bench.*` (M1, runner, proxy, standalone and integration only) and `test/bench.global-setup.ts`.

- [ ] **Step 1:** `docs/selfhost-headless.md` has these sections, in order:
  1. What it is: a Node client that joins one space like a browser, keeps a decrypted copy and serves it over a local REST API. E2E is unchanged: the server still sees only ciphertext, and the key stays on the host that runs the client.
  2. Requirements, and that the version must equal the server's.
  3. Build: `docker build -f headless.Dockerfile -t budgero-headless .`, from the same checkout or tag as the server.
  4. A compose example next to the self-host server: service `headless`, `restart: unless-stopped`, a named volume on `/data`, the port bound to `127.0.0.1:8787` only, and `url` pointing at the server service's `/api/v1`.
  5. `init`: `docker compose run --rm -it headless init ...`; where to find the space key (Settings, then Push API, then export); keep the printed token.
  6. Config reference: every `config.json` key, the files, the 0600 rule, `HEADLESS_CONFIG_DIR`.
  7. Tokens and roles.
  8. Health, states and exit codes. Exits 76, 77 and 78 restart under `restart: unless-stopped`. A halt stays up with `/healthz` 503 and the reason in `/v1/status`.
  9. Upgrade: rebuild from the new tag together with the server.
  10. Security note: the local copy is not encrypted at rest (link to the runtime README section from PR 2), so protect the volume, and never expose 8787 publicly.
  11. Troubleshooting: a table of the halt reasons from `exit-codes.ts`, one line each with the fix.
  Every command in it is run in Task 6 Step 3.
- [ ] **Step 2:** `docs/user/self-hosting-guide.mdx`: one paragraph after the compose section, linking to the GitHub URL of `docs/selfhost-headless.md`.
- [ ] **Step 3:** `packages/headless/README.md` holds developer notes only (layout, `build`, `test`, `type-check`, the bench). It has no status, milestone, supervisor or fork text.
- [ ] **Step 4:** Bench. Keep M1 and the harness. Drop M2 and push-drain. `BENCH_IMAGE` reads `HEADLESS_BENCH_IMAGE` with default `budgero-selfhost:bench`, and `bench/README.md` says to build it with `docker build -f selfhost.Dockerfile -t budgero-selfhost:bench .` from the same checkout. The pinned `v1.22.1` goes, since a pinned server version breaks the version check. The bench runs only with `HEADLESS_BENCH=1`, and `test:headless` without it skips the bench (count the skips in the ledger).
- [ ] **Step 5: Commit** `docs(headless): self-host guide, API reference and bench`.

### Task 6: End-to-end checks and CI parity

- [ ] **Step 1:** Run the leak grep from Review Focus 5 (empty). Run `git diff --stat feat/runtime-hooks..HEAD`: nothing under `packages/{app,core,runtime,ops}` other than any Dockerfile ruling from Task 4.
- [ ] **Step 2:** Bench M1 against a self-host image built from this branch: `HEADLESS_BENCH=1 pnpm run test:headless`. Expected: M1 green. Record the timings in the ledger.
- [ ] **Step 3:** Walk through the guide from scratch, in a temp dir. Start the self-host server and the headless with the guide's compose file. Create a user and space with `bench/create-space.ts` against that server. Run `init` with the guide's command. Expected: `/v1/status` with the read token returns `state: live`, and one read route from `api.md` returns the space's data. Then `docker compose down -v`. Every deviation between the guide and what worked is fixed in the guide, in a follow-up commit `docs(headless): guide fixes from the walk-through`.
- [ ] **Step 4:** Run the full web job in `node:22`, as in PR 2, on this branch and on `feat/runtime-hooks`. Expected: identical, except for the added headless steps; `test:tz` and `build:app` fail on both for the PR 1 reasons.
- [ ] **Step 5:** Draft `pr3-headless-read.md` (the PR body). It covers: what the client is; what is absent (writes, PR 4); the image built from the checkout, with a published `budgero/headless` image left as an optional follow-up; the evidence (counts, bench M1, the guide walk-through); links to #155, #<PR 1> and #<PR 2>. Put it through no-ai-slop, then sepia-refactor. Stop; nothing is pushed.
