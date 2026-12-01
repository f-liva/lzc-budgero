# Budgero headless: upstream integration — design

Date: 01/12/2026. Status: draft for Federico's approval.
Upstream: `tombadilo-bombadilo/budgero` (default branch `master`, now v1.23.1 at `15d064b5`).
Source of the work: fork branch `feat/headless-client` (`~/Progetti/budgero-wt-headless`, `ac8b5bb8`),
79 commits on v1.22.1, 81 behind upstream master.

## Intent

The headless client has run in production on the NAS since 28/11/2026 (Ambrogio reads and writes through it,
no fallback to the Push API since the switch). Federico wants it in the upstream project as a clean, documented
integration that any self-hoster can run, then the PRs.

## What upstream already agreed (issue #155, maintainer 24/11/2026)

1. A separate package inside the repo is fine.
2. The ops move into **their own package**, not into `runtime` or `core`.
3. A non-browser client holding a live sync connection on the space is fine.
4. Read-only first, writes in a second PR.

## Goals

- Four PRs, in order, each green on upstream CI, each with its docs (decided by Federico 01/12/2026, so each
  is reviewable in one sitting; #155 promised "read-only first, writes second", which this keeps):
  1. **ops package** — pure move, no behaviour change.
  2. **runtime hooks** — the opt-in hooks a non-browser client needs, no behaviour change for the app.
  3. **headless, read-only** — package, Dockerfile, self-host guide.
  4. **headless writes** — write routes, outbox, Push API queue drain.
- The image and the guide are **platform-agnostic**: plain `docker run` / `docker compose` next to the
  self-host server. Nothing about Lazycat, the NAS, `/lzcapp`, `172.18.0.1` or our fork.
- Before PR 1: a comment on #155 with this four-PR plan, so the maintainer sees the shape first.
  PR 1 is prepared meanwhile, opened only after the reply; a reply that changes the shape sends this
  design back for re-approval (builder's call, ledgered).

## Non-goals

- U2 (offline-queue durability) stays its own PR, already scheduled after gate 5 (Vikunja 911).
  PR 4 rebases on whatever U2 becomes upstream. PRs 1–3 do not depend on U2 (my call: read-only sends no
  mutations, so the injectable queue storage is a write concern; the plan verifies it).
- No published image: upstream gets `headless.Dockerfile` and build-from-checkout docs only (Federico,
  01/12/2026). The PR text offers publishing as a follow-up the maintainer may want; release scripts untouched.
- No translations of the new docs: English only, the maintainer handles `de/es/fr/nl`.
- No change to how the web app behaves.

## Anti-goals

- A PR the maintainer cannot review in one sitting. Each PR keeps the tests that prove it and drops
  what only served our deploy.
- Anything that leaks our setup into upstream (paths, IPs, image names `fliva/*`, fork tags).
- Commit or PR text that mentions AI tools.

## Approaches for PR 1 (chosen: A)

| | What moves | Trade-off |
|---|---|---|
| **A (chosen)** | The whole registry (`op-code-registry.ts`, `op-code-registry/`, `legacy-format.ts`) into `packages/ops` (`@budgero/ops`). The runtime arrives through a setter the app calls where it calls `setRuntime` today. | What the maintainer asked; headless stops reaching into the app. ~45 import lines change in the app. |
| B | Only per-domain op definitions; the registry assembly stays in the app. | Smaller diff, two registries to keep aligned. |
| C | Nothing; export from the app package. | Ruled out by the maintainer. |

## Design

### PR 1 — `@budgero/ops`

- New workspace package `packages/ops`, `private: true`, AGPL-3.0-only like the others.
- Moves from `packages/app/src/shared/mutations/`: `op-code-registry.ts`, `op-code-registry/**`,
  `legacy-format.ts`, with the specs that need nothing from the app.
- Specs that import app-only code (`UndoStore`, `@pages/custom-dashboards/*`, `@widgets/dashboard/*`,
  `@tanstack/react-query`; about ten, e.g. `transactions.redo-ids`, `custom-dashboards.home*`,
  `update-column-invalidation`) stay in the app and import from `@budgero/ops` (my call: keeps PR 1 a pure
  move with the same test count, and ops gets no dependency on the app).
- Consumed as **source**, no `dist` build (my call): workspace dependency plus the same alias/tsconfig
  path pattern the app uses for core; the app's lingui macro transform covers `../ops/src`; headless keeps
  its lingui stub alias.
- Stays in the app: `UndoStore.ts`, `useMutationHistory.ts`, the fuzz and undo-integrity harnesses
  (they depend on React, zustand, react-query, `UndoStore`).
- Runtime injection: `@budgero/ops` exports `setOpsRuntime(rt)` / `getOpsRuntime()` typed on the minimal
  interface the ops use (`services()`, `mutationsRouter()`), not on `AppRuntime`.
  `runtime-provider.tsx` calls it next to `setRuntime`. This replaces the headless stand-in
  `platform/global.ts` and the esbuild alias.
- `@lingui/core/macro` stays in the three files that use it. The app's `lingui.config.ts` `include` gains
  `../ops/src` so `i18n:extract`, `i18n:check` and `i18n:sweep` still see those strings. Proof: catalogs
  unchanged after extract.
- Root scripts: `test:ops`, `lint:ops`, `type-check` covers it; CI workflow runs them.
- Proof of no behaviour change: upstream CI identical to baseline (same method as U2 gate 2).

### PR 2 — runtime hooks

- The read-path hooks from the fork, each optional and defaulting to today's behaviour: U1 external space
  key source, U3b remote-apply failure hooks, U3c restore hooks, the halt/receive-idle part of U3a.
- Tests: the fork's `headless-hooks.*` and coordinator tests that exercise these hooks; app and runtime
  suites unchanged.
- Docs: a short section in `packages/runtime` (or its README) listing the hooks and their defaults.
- The upload gate and ack/nack hooks go to PR 4.

### PR 3 — headless, read-only

- `packages/headless` from the fork, rebased on PRs 1–2, imports from `@budgero/ops` (no `@shared` alias).
- Read routes, status, admin routes, worker without supervisor (see below), bench (opt-in, `HEADLESS_BENCH=1`).
- Write routes are absent, not disabled.
- **Config dir** default `/data`, override `HEADLESS_CONFIG_DIR`. Files: `config.json`, mode-600 `password`,
  `space.key`, `tokens` (unchanged format).
- **Image** `headless.Dockerfile` at the repo root, built from the checkout like `selfhost.Dockerfile`
  (`docker build -f headless.Dockerfile .`). Non-root uid 1001, port 8787, `HEALTHCHECK` on `/healthz`.
- **`init` subcommand** (`docker run -it --rm -v …:/data <image> init`) replaces our `provision.sh`: asks
  password and space key without echo, writes the files 0600, prints the read token once.
- **Supervisor**: upstream ships none. The worker exits with its documented codes and the guide uses
  `restart: unless-stopped`. The storm budgets and busybox CGI exist because Lazycat ignores restart
  policies; they stay in lzc-budgero as a wrapper layer on top of the upstream image.
- **Docs**:
  - `docs/selfhost-headless.md`: what it is, E2E unchanged, compose example next to the self-host
    server, `init`, config reference, tokens and roles, health and exit codes, upgrade (version must match
    the server's), troubleshooting.
  - `packages/headless/docs/api.md`: REST reference (read routes only in this PR).
  - `docs/user/self-hosting-guide.mdx`: one paragraph linking the guide.
  - `packages/headless/README.md`: developer notes only (build, tests, bench).

### PR 4 — writes

- The shared mutation pipeline (U6, `pipeline.ts`) moves into `@budgero/ops` and the app switches to it
  (corrected 01/12/2026: only the write engine uses it, not remote apply).
- Write routes, outbox, ledger, send window, op policy tiers, Push API queue drain, `readOnly` /
  `allowDestructive` config, U3a upload gate and ack/nack hooks; `push-identity.ts` moves into `@budgero/ops`.
- Docs: write section in `api.md`, "Enabling writes" and "Draining the Push API queue" in the guide.
- Depends on U2 upstream (the outbox relies on its injectable storage).

### Our side after merge

lzc-budgero builds the image from an upstream tag with `headless.Dockerfile`, then adds the Lazycat
wrapper layer (supervisor, CGI, `HEADLESS_CONFIG_DIR=/lzcapp/var/headless`); the fork branch is retired.
Until all four PRs land, production keeps running the fork image.

## Verification per PR

Upstream CI steps (install, builds, `type-check:all`, lints, `i18n:check`, `i18n:sweep`, `test:core`,
runtime, `test:app`, `test:tz`, `build:app`) identical to a baseline worktree on the same base, plus the new
package's tests. PR 3 and 4 also: bench M1/M2 green against a self-host image built from the PR, and the
image started from scratch with only the guide's commands.

## Constraints

- Push to `f-liva/budgero` and opening any upstream PR or issue comment: only with Federico's go.
- No AI attribution in commits or PR text. Terse conventional commits, as upstream's CONTRIBUTING asks.
- Secrets never in chat, argv or logs.

## Left to the builder

- Commit granularity inside each PR.
- Exact names of root scripts and the ops runtime setter, within the shapes above.
- Which fork tests travel with each PR (rule: each kept test exercises code in that PR).
