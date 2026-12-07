feat(headless): writes and Push API queue drain

Part 4 of the headless client in #155, after #167, #172, #173 and #186: the client from #173 can now write. A script posts a transaction (or an assignment, a transfer, any op of the allowed tier) to the local REST API, the client applies it to its own copy the way the web app applies a local edit, sends it to the server as an encrypted mutation and answers once the server has acknowledged it. With writes enabled it also drains the Push API queue, so a pushed transaction reaches every device without a browser open. The server still sees only ciphertext.

Writes are off by default. A configuration written by `init` from #173 keeps working unchanged and stays read-only until you set `readOnly: false`. After that the admin token `init` wrote can write; the guide shows how to add a token with the `write` role only.

## What it adds

- Write path in `packages/headless`: a ledger keyed by idempotency key (`ledger.json`) and an outbox on disk (`outbox.json`, the runtime's offline queue through an injectable storage, #186). A request answered 202 is never lost and never applied twice: it survives a crash at each of the five points where the bench kills the worker, and a retry with the same key answers from the ledger. The verdict logic detects a peer change ordered between our own writes and rebuilds (exit 75, `reordered`) instead of serving a copy that differs from every other device.
- REST write routes, documented in `packages/headless/docs/api.md`: `POST /v1/transactions`, `PATCH`/`DELETE /v1/transactions/{id}`, `POST /v1/transfers`, assigned amount and move between categories for a month, and `POST /v1/ops/{op}` for any op the policy opens. Ops are sorted in three tiers: `allowed`, `destructive` (only with `allowDestructive: true`), `closed` (always refused). `GET /v1/mutations/{id}` gives the fate of a 202'd op.
- Config keys `readOnly` (default `true`) and `allowDestructive` (default `false`); token role `write` now grants the write routes. `init` doesn't ask about writes; the guide says how to turn them on.
- New exits and states: exit 75 (a fresh start after a write: `reordered`, end of the startup drain, admin drop) and 76 (`apply_throw`: a write that failed while being applied locally, answered 429 once there have been more than 5 in 10 minutes); halt reasons `nack_blocked`, `outbox_write_failed` and `queue_cleared`; state `outbox_blocked` when the server refuses a queued write for good, left only through `POST /v1/admin/outbox/{id}/drop` (or a restart, which comes back to the same state). A start with writes still queued stays `restoring` until they are sent, then exits 75.
- Push API drain: every minute while `live`, a client with writes enabled reads the space's push queue and runs each item through the same write engine as a REST write, under the web app's own mutation id `pushq_<item id>`. Like the web app's own drain it skips the REST op policy, so it runs `transactions.deleteByRef`, `transactions.deleteTransfer` and `bankSync.addReviews` even with `allowDestructive: false`. If a browser drains the same item, the server's unique id keeps one copy; when both run it in the same second, the client may restart once (exit 75) to rebuild, and never blocks. Two known differences from the web app, both in the guide: continuous rules don't run on items the client drains, and a browser that drains the same item in the same second can show its own row until it reloads.
- `docs/selfhost-headless.md`: "Enabling writes", "A blocked write" and "Draining the Push API queue" sections, the new exits, states and halt reasons in the troubleshooting tables. The paragraph in the user self-hosting guide now says the API is read-only unless writes are enabled; I regenerated the assistant knowledge base for it (one line in `packages/app`).

### Outside the package

- `packages/runtime` (`88ccbc93`): three optional coordinator deps and one diagnostic, documented in the runtime README under "Hooks for non-browser clients". `allowUpload()` lets a client that never uploads snapshots skip the upload; `onMutationAck(id, version)` gives the server version of each own ack (awaited before the queue drops the entry, so the hook must be idempotent); `onMutationNacked(id, code)` reports nacks; `SyncDiagnostics.receiveIdle` says the receive chain has nothing in flight. The web app passes none of them and its behaviour is unchanged. They're here and not in #172 because writes are their only consumer.
- `packages/ops` (`7dc1d7de`): the mutation pipeline (`runMutationPipeline`: prepare, execute, optional continuous rules) and the push identity helpers move from `packages/app` to `@budgero/ops`, so the headless runs the same code as the web app instead of a copy. `AppRuntime.executeMutation` now calls the shared pipeline with rules on and its analytics and undo grouping in hooks; `pipeline.spec.ts` checks the module imports nothing from analytics, toasts, React, i18n or the global runtime. The app and ops suites together have the baseline count plus the 4 new pipeline tests (the moved push-identity spec now counts under ops).

## What it doesn't do

- No snapshot upload. The server receives the client's changes one mutation at a time, like a browser's.
- No continuous rules on REST writes or drained push items (`rules_in_budget` in `/v1/status` tells you whether the budget has any).
- The reorder ops, the transfer edit and delete ops and whole op families (`history.`, `importHistory.`, `bankSync.`, `chat.`, `llmSettings.`) stay closed on the REST API.

## Checks

The web job's steps in `node:22` (CI=true), this branch against `master` at b3dd3403:

| | master b3dd3403 | this branch |
|---|---|---|
| test:headless | 25 files, 342 tests (2 bench files, 33 tests skipped) | 40 files, 873 tests (4 bench files, 64 tests skipped, 1 todo) |
| runtime test | 56 / 467 | 57 / 472 (the hooks test) |
| test:ops | 29 / 209 | 31 / 216 (push-identity spec moved in, pipeline spec) |
| test:app | 392 / 2664 | 391 / 2661 (push-identity spec moved out) |
| test:core | 1645 tests | 1645 tests |
| type-check:all, lints (incl. lint:headless, lint:app), i18n:check, i18n:sweep | pass | pass |
| scripts/ci tests | 49 | 49 |

The table was measured before the last three commits (the third push-drain bench test, the 0600 file mode with its two tests, doc fixes); at the head, `test:headless` runs 878 tests locally.

`build:app` fails on both trees because the image has no Go. `test:core` hit its 5 s test timeout in two or four node specs per run on both trees in Docker, a different set each run; this branch doesn't touch core. The headless counts run as root in `node:22`, which skips the tests that need an unwritable directory.

The bench (`HEADLESS_BENCH=1`) runs the client against a real self-host server built from this checkout (`selfhost.Dockerfile`), with a second client and a proxy in between. Two new files:

- `bench.m2.test.ts`, writes, 28 tests (one more, the token refresh, takes an hour and runs only with `HEADLESS_BENCH_JWT=1`). The worker is killed at each of the five write crash points (`after_ledger_intent`, `after_ledger_queued_before_rename`, `after_outbox_add_before_send`, `after_send_before_ack`, `in_dequeuing_save`), restarted, and the same request re-sent with the same key: each time the server log grew by exactly one mutation, equal to the ledger's entry. The others cover the same key sent twice at once, a peer change ordered between ours (200 `reordered`, exit 75, copy equal to the peer's), a dropped ack, an out-of-band restore in the middle of a two-op `PATCH`, a reconnect at an unexpected version, quarantine with writes, a startup drain that never goes `live` while the outbox is non-empty, a transient FX failure, a `storage_error` nack (202, then exactly one mutation after the resend), an `invalid` nack (`outbox_blocked` across a restart, admin drop, 409 on the key), a write with the socket down, a continuous rule that stays unrun, apply throws (exit 76, then 429 after 6 in 10 minutes) and a multi-currency write. The five crash-point cases take 2 to 5 s each; the whole file about 200 s.
- `bench.push-drain.test.ts`, 3 tests: an item pushed to `/push` while the client runs lands in the budget once, under `pushq_<item id>`, and the queue empties (about 63 s, most of it the one-minute drain interval); a read-only client leaves the queue alone; an item a browser already landed as `pushq_<item id>` (its queue ack lost) is acknowledged without a second send: one log entry, one row, no exit.

One M2 scenario had to change from the fork's version: a peer edit of a row our queued delete removed used to quarantine the edit; since 18cb9f0f the op registry drops an edit of a transaction deleted earlier in the log, so the edit is skipped, the startup drain ends with exit 75 and the client ends equal to the peer.

Of three full bench runs, the last one passed everything (44 files, 936 tests, 280 s), before the third push-drain test was added; that file alone then passed 3/3. The first failed only that scenario, before the rewrite. The second failed M1 scenarios 11 and 15 (`[77, 77]` instead of one 77, an `episode_unfinished` exit before the quarantine one); both fail the same way, now and then, on `master` b3dd3403 with the same image, so they are a timing race in the read path from #173, not in this PR. I left them as they are.

I also walked through the guide from scratch with its compose file: server and client up, a user and space created, `init` with the guide's piped command, restart, `live` in 2.9 s. Then the three steps of "Enabling writes" as written: a `write` token is refused with 403 `read_only` until `readOnly` is false, then the guide's `curl` posted a transaction (200 in 71 ms, acknowledged), `GET /v1/transactions` returned it, a retry with the same key answered 200 without a second mutation, and the bench peer, a separate client connected to the same server, saw the same row.

The fork build this PR comes from has served writes, including the Push API drain, on the author's self-hosted instance since 28/11/2026.
