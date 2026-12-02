Thanks! PR 2 is up as #172. It adds the runtime hooks a non-browser client needs, all opt-in, and touches nothing outside `packages/runtime`.

I'll open the rest one at a time, each after the previous one merges, so every diff stays small. PR 3 is the read-only headless client (`packages/headless`, `headless.Dockerfile` and a self-host guide), and its branch is already rebased on #172. PR 4 adds writes and comes later, because it depends on a separate change to the offline queue. Before opening each one I rebase it on `master` and rerun the CI steps.
