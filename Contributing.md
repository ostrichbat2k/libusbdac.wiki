## Issues and branches

Each change is tracked against its own GitHub Issue, and done on its own
branch named `<type>/<issue-number>-<slug>` (e.g. `fix/83-double-claim`,
`feat/89-feedback-clocked-async`), branched off `master`.

## Pull requests

- One focused PR per issue, opened against `master`.
- This repo only allows **squash merges** (`allow_merge_commit` is
  disabled) — a PR's individual commits don't need to be clean, but its
  title/description should describe the whole change, since that becomes
  the squash commit message.
- A PR's description references the issue it closes (e.g.
  `Closes #83`) so merging auto-closes it.
- If a PR's base branch gets deleted or renamed after merge (can happen
  with stacked PRs), GitHub may silently close any PR still pointed at
  it — if a PR goes missing, check whether its base branch still exists
  and retarget/reopen as needed rather than assuming it was abandoned.

## CI

`.github/workflows/ci.yml` runs on pull requests. A newly-added
`workflow_dispatch` trigger can take a while to become dispatchable after
merging (a GitHub-side indexing lag, not a config error) — if you need CI
against an arbitrary branch before that clears, opening a throwaway
`base=master`/`head=<branch>` draft PR gets a real `pull_request`-triggered
run immediately.

## Versioning / CHANGELOG

This project is pre-1.0 (see [[Features and Status]]). A change that's
user-visible (a new feature, a behavior fix, a limitation lifted) should
get an entry under `[Unreleased]` in
[CHANGELOG.md](https://github.com/ostrichbat2k/libusbdac/blob/master/CHANGELOG.md),
referencing its issue number.

## Before touching native/hardware-timing code

Several areas were deliberately left as-is during past cleanup passes
because they encode hard-won real-hardware timing/retry/race behavior
(see the "Known limitations" and hardware list in
[[Features and Status]]). A change in these areas should come with real
hardware to verify against, not just a green build — this codebase has a
history of fixes that only revealed themselves (or regressed) on actual
devices.
