feat(headless): read-only Node client for a self-hosted space

Part 3 of the headless client in #155, after #167 and #172: a new `packages/headless`, a Node process that joins one space the way a browser does and serves it over a local read-only REST API. It downloads the encrypted snapshot, decrypts it with the space key, follows live changes over the sync WebSocket and keeps the database in memory. The server still sees only ciphertext; the key stays on the host that runs the client.

## What it adds

- `packages/headless`: the worker (`main.ts`, startup, config, state machine, exit codes), the REST server and its routes, the restore and quarantine rules, and Node stand-ins for the browser pieces (sql.js database, HTTP, WebSocket, storage). It uses `@budgero/ops` for the registry and the hooks from #172; nothing is imported from `packages/app`.
- REST API, documented in `packages/headless/docs/api.md`: accounts, category groups, categories, payees, transactions (filtered), one month's budget and ready-to-assign, recurring templates, `GET /v1/status`, `GET /healthz`, and two admin routes to ack or retry a quarantined change. Tokens with roles `read` and `admin` come from a file.
- `init`: writes the config and the secrets (password, space key, tokens) at mode 0600 and prints the read token once.
- `headless.Dockerfile` at the repo root: `node:22-alpine`, non-root uid 1001, `/data` as a volume, a health check on `/healthz`. You build it from the checkout, at the same tag as the server, since the client halts with `version_mismatch` on any other version. If you want a published `budgero/headless` image, I can do that in a follow-up.
- `docs/selfhost-headless.md`: the self-host guide (build, compose, init, config, tokens, health and exit codes, upgrade, security, troubleshooting by halt reason), plus a short paragraph linking it from the user self-hosting guide (the link points at `master`, so it 404s until this merges). I regenerated the assistant knowledge base for that paragraph.
- CI: `lint:headless` and `test:headless` in the web job, `type-check:headless` in `type-check:all`, and `packages/headless/` counted as an app change in `scripts/ci/changes.mjs`.
- Outside the package: one line in `packages/runtime/src/index.ts`, plus the regenerated knowledge base in `packages/app` mentioned above. The runtime line exports `readSnapshotVersions`, which the client uses to read the version a snapshot is bound to. It's the only consumer, so I kept it here instead of in #172.

## What it doesn't do

It never writes. There are no write routes, no outbox and no upload: every `POST`/`PUT`/`PATCH`/`DELETE` under `/v1/` answers 404 except the two admin quarantine routes, the WebSocket refuses to send a mutation, and the HTTP client's upload throws. A `write` role is accepted in the tokens file and grants only read access for now. Writes come in PR 4.

## Checks

The web job's steps in `node:22`, this branch against #172's branch. After rebasing on `master` (2ce73f06) I re-ran the test suites on both trees:

| | base | this branch |
|---|---|---|
| test:headless | n/a | 25 files, 345 tests (2 bench files, 30 tests skipped without `HEADLESS_BENCH=1`) |
| runtime test, test:ops, test:app, test:core | 54/440, 29/209, 375/2589, 139/1631 | same (one core flake, see below) |
| the same, rebased on 2ce73f06 | 54/442, 29/209, 376/2598, 139/1632 | same |
| type-check:all, lints (incl. lint:headless), i18n:check, i18n:sweep | pass | pass |
| scripts/ci/changes.test.mjs | 32 tests | 33 tests |

`test:tz` and `build:app` fail on both trees for the same reasons as in #167. One core test (`recurring-splits.node.spec.ts`) failed once on this branch on an `UpdatedAt` second boundary; it passed three times alone, and this branch doesn't touch core.

The bench (`HEADLESS_BENCH=1`) runs the client against a real self-host server built from this checkout, with a second client writing and a proxy in between. The 29 M1 scenarios and the integration test pass: peer write visible in about 1.2 s, restart back to live in 0.9 s, 100 seeded random kills ending live with a database identical to the writer's (134 s), out-of-band uploads, blob and login errors, WebSocket drops, quarantine and retry, the restore-loop limit, unknown ops, membership loss. The bench caught one bug, fixed in this PR: the quarantine retry route could exit before sending its 200.

I also walked through the guide from scratch with its compose file: server and client up, a user and space created, `init` with the guide's command, restart. `/v1/status` reached `live` in 3 s and `/v1/accounts` returned the space's account. The default `BUDGERO_ORIGIN=http://localhost:3001` is accepted by a server with no origin settings, and the service-name origin halts with `ws_forbidden`, as the guide says.
