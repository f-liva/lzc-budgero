fix(runtime): keep non-durable offline-queue entries unsent

## Summary

`OfflineQueue.add()` pushes the mutation into the in-memory queue and then awaits `storage.save()`. Until the save resolves, the entry is already visible to the send path (`getUnsent()`, `getStale()`, and the replay in `reconnection-service.ts`). In that window:

- the mutation is sent, the process dies before the save lands, and the server has applied a change the client no longer remembers;
- the save fails, and the client has still sent a mutation that was never durable.

With this change the send path only sees the queue up to the first entry whose save hasn't resolved (`getSendable()`), so a later mutation never overtakes an earlier one. A resolved save releases every id it wrote, including an entry left behind by an earlier rejected save. `clear()` and `setQueue()` reset that state.

The queue storage also becomes injectable through `RuntimeCoordinatorDeps.queueStorage`, defaulting to IndexedDB as today. The tests use it, as does the headless client from #155, which keeps its queue on disk.

Refs #155

## How I checked it

- **The bug is on `master`:** `offline-queue.durability.test.ts` uses only `getUnsent()` and `getStale()`, which `master` already has. On `master`'s sources both cases fail with `expected [ 'm1' ] to deeply equal []` (the entry is sendable while `storage.save` is pending). With the fix, they and the 7 tests in `offline-queue.persisting.test.ts` pass. Reverting `offline-queue.ts` on this branch makes 8 of the new tests fail.
- **Runtime suite:** 54 files / 458 tests on `master` (12c88c5b), 56 / 467 on this branch. `type-check:all` and `lint:runtime` pass. The only conflicts in the rebase were in the three coordinator files, where `queueStorage` now sits next to the #172 hooks.
- **Web app, before the rebase (v1.23):** two self-host images, v1.23.0 and v1.23.0 with this patch, driven by Playwright with two browser profiles, counting rows in `mutation_log`. Online add; three offline adds with a reload while offline, then online; two tabs writing alternately; an offline add undone before reconnecting. This is a regression check, since a browser test can't time a crash between send and save: both images gave the same counts, the second profile saw each entry once, and nothing was lost after the offline reload.
- **Crash points:** my headless client's bench, which uses the same `offline-queue.ts`, against a `v1.22.1` server. It kills the worker at five points around the queue save, the send and the ack, then restarts it. Each point ends with the mutation on the server exactly once (28 passed).
- **Production:** that client has been writing through this queue on my self-hosted instance since November 28, every day. No mutation was rejected, local and server state never diverged, and the queue is empty today.

## Checklist

- [x] `pnpm run type-check:all` passes
- [x] Relevant lint and test gates pass (`lint:runtime`, runtime tests)
- [ ] UI changes include a screenshot (no UI change)
- [x] Larger changes were discussed in an issue first (#155)
