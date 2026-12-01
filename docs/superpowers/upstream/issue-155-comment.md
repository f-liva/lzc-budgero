The client has been running against my self-hosted instance since November 28: an assistant bot reads and writes through its API, and the Push API queue drains with no browser open.

I'd split it into four PRs instead of two, so each fits a single review. Reads still come before writes:

1. **`@budgero/ops`**: the op-code registry (`op-code-registry.ts`, `op-code-registry/**`, `legacy-format.ts`) moves from `packages/app/src/shared/mutations/` into its own package, consumed as source. Specs that need app code (`UndoStore`, dashboards, react-query) stay in the app and import from the package. No behaviour change; the test count is the same before and after. This one is ready.
2. **Runtime hooks**: the opt-in hooks a non-browser client needs in `@budgero/runtime` (an external space-key source, remote-apply failure and restore callbacks, halt). Every hook defaults to today's behaviour, so the app doesn't change.
3. **`packages/headless`, read-only**: the Node client with the REST read routes, a `headless.Dockerfile` built from the checkout like `selfhost.Dockerfile`, an `init` command that writes the config and secrets, and a self-host guide with a compose example next to the server. Nothing platform-specific; config lives in `/data` or `HEADLESS_CONFIG_DIR`.
4. **Writes**: transaction and budget write routes, the outbox, and draining the Push API queue. This depends on a separate small fix to the offline queue (entries kept unsent until their save resolves) that I'll open first.

PR 3 leaves the release scripts alone and adds only the Dockerfile and docs. A published `budgero/headless` image can be a follow-up if you want one.

Does this order work for you? If so, I'll open PR 1.
