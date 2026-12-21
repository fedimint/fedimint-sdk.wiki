# Week summary: 21 December, 2026

- **Repository:** [fedimint/fedimint-sdk](https://github.com/fedimint/fedimint-sdk)
- **Activity window (UTC):** `2026-12-13T23:00:28Z ≤ activity time < 2026-12-21T15:00:28Z`
- **Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.
- **Generated (UTC):** 2026-12-21T15:04:14Z
- **Current status checked (UTC):** 2026-12-21T15:02:49Z

**Coverage:** Two all-state searches for issues and PRs updated since the start, without an upper cutoff, returned 6 issues and 20 PRs. Neither hit the 150-item cap. All 26 candidates were inspected and had observed in-window activity; none were left uninspected. No read failures or budget stops. Sources: discovery results, current issue and PR details, and complete candidate timelines, including discussion and submitted reviews. Review credits cover the observed history. Recorded approvals do not establish approval of the current head or readiness to merge.

This report is bounded by recent updates. References on older items outside discovery are context, not additional entries. Search indexing delays, deleted or inaccessible activity, and unavailable edit or push history can leave gaps. Commit dates alone do not establish when a change was pushed.

## Overview

The default SDK build now includes only V2 modules; applications that still need V1 can opt in. Mintv2 sends now include the federation invite, and the React Native wallet demo redesign landed. The Expo demo and explicit mnemonic initialization remain under review. A new draft addresses recovery tasks that can block wallet lifecycle operations after native storage shuts down.

## done — completed

### React Native wallet demo

[Issue #250](https://github.com/fedimint/fedimint-sdk/issues/250), [Issue #482](https://github.com/fedimint/fedimint-sdk/issues/482), [PR #535](https://github.com/fedimint/fedimint-sdk/pull/535)

- **Author:** `Yunusabdul38`
- **Reviewers:** `fedimint-tau`, `MrImmortal09`
- **Approved by (recorded approvals):** `MrImmortal09`
- **What was done this week:** The redesigned demo merged, bringing the bare React Native example in line with the iOS wallet and closing both example-app issues.
- **Current status:** A [review of the merged head](https://github.com/fedimint/fedimint-sdk/pull/535#pullrequestreview-6334330308) raised questions about wallet replacement, backup exclusion and interruption tests. The merge does not establish that these were resolved.

### Isolate Android end-to-end tests

[PR #525](https://github.com/fedimint/fedimint-sdk/pull/525)

- **Author:** `Ayush4958`
- **Reviewers:** `MrImmortal09`, `fedimint-tau`
- **Approved by (recorded approvals):** `MrImmortal09`
- **What was done this week:** The merged change gives each test configuration its own emulator, ports and Appium state so that one run does not inherit another’s setup.
- **Current status:** The isolation change does not add a second macOS runner.

### Include the federation invite in mintv2 ecash

[Issue #566](https://github.com/fedimint/fedimint-sdk/issues/566), [PR #567](https://github.com/fedimint/fedimint-sdk/pull/567)

- **Author:** `Yunusabdul38`
- **Reviewers:** `MrImmortal09`
- **Approved by (recorded approvals):** `MrImmortal09`
- **What was done this week:** Mintv2 tokens sent by the SDK now carry the invite needed to identify and join the issuing federation, as V1 tokens already did. The fix merged and the issue closed.

### Keep Gradle caching explicit in CI

[PR #569](https://github.com/fedimint/fedimint-sdk/pull/569)

- **Author:** `fedimint-tau`
- **Reviewers:** `MrImmortal09`
- **Approved by (recorded approvals):** `MrImmortal09`
- **What was done this week:** The Actions update merged with basic Gradle caching. The [cache discussion](https://github.com/fedimint/fedimint-sdk/pull/569#issuecomment-7704936977) distinguished cached dependencies from generated UniFFI bindings and native build outputs.

### Make V1 modules opt-in

[PR #571](https://github.com/fedimint/fedimint-sdk/pull/571)

- **Author:** `MrImmortal09`
- **Reviewers:** `fedimint-tau`
- **Approved by (recorded approvals):** `fedimint-tau`
- **What was done this week:** The SDK now builds V2 modules by default. Applications needing V1 must enable `v1-modules`. The PR merged after review of the interrupted V1 erase regression test and a [submitted approval](https://github.com/fedimint/fedimint-sdk/pull/571#pullrequestreview-6440614744).

## updated — made progress

### Give browser developers a runnable wallet example

[PR #500](https://github.com/fedimint/fedimint-sdk/pull/500), [Issue #577](https://github.com/fedimint/fedimint-sdk/issues/577)

- **Author:** `MrImmortal09`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** The earlier Vite example closed without merging. A new issue describes a smaller Vite/TypeScript example using the web SDK’s worker API, with setup instructions and a basic wallet flow.
- **Current status:** The issue remains open; a [maintainer invited a PR](https://github.com/fedimint/fedimint-sdk/issues/577#issuecomment-7853429540).

### Initialize wallet mnemonics explicitly

[PR #543](https://github.com/fedimint/fedimint-sdk/pull/543)

- **Author:** `HarshPopat23`
- **Reviewers:** `MrImmortal09`, `fedimint-tau`
- **What was done this week:** [Restore testing](https://github.com/fedimint/fedimint-sdk/pull/543#pullrequestreview-6422766265) confirmed that a rejected CLI restore no longer writes a recovery marker, but raised a separate question: does a successful restore record intent for the right federation?
- **Current status:** Open. Later [UI feedback](https://github.com/fedimint/fedimint-sdk/pull/543#issuecomment-7911581539) noted that Settings could report a successful seed import without importing a different seed. That feedback was a discussion comment, not a submitted approval.

### Bring the Expo demo in line with the native wallet

[PR #547](https://github.com/fedimint/fedimint-sdk/pull/547)

- **Author:** `Yunusabdul38`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** [Re-review](https://github.com/fedimint/fedimint-sdk/pull/547#pullrequestreview-6422769741) confirmed fixes for retrying a failed reopen, stopping a wallet swap when closing fails, and selecting recovery phrase lengths.
- **Current status:** Open. The review requested a way to keep both wallets accessible during iOS migration and to avoid silently shortening a pasted recovery phrase.

### Split incompatible JavaScript tooling upgrades

[PR #551](https://github.com/fedimint/fedimint-sdk/pull/551), [PR #574](https://github.com/fedimint/fedimint-sdk/pull/574)

- **Author (#551):** `dependabot[bot]`
- **Reviewers (#551):** `fedimint-tau`
- **Author (#574):** `dependabot[bot]`
- **Reviewers (#574):** `fedimint-tau`
- **What was done this week:** Dependabot closed its 52-update npm batch and opened a 59-update batch for the same `/js` group. [Review of the new batch](https://github.com/fedimint/fedimint-sdk/pull/574#pullrequestreview-6356210160) traced a frozen-install failure and identified incompatible Android test, Expo and React Native tool versions.
- **Current status:** The replacement batch is open.
- **Next:** Split the migrations, restore the frozen install, and verify the Android runner, Expo renderer, React Native bundle and browser tests separately.

### Protect stored wallet state when forgetting a federation

[PR #555](https://github.com/fedimint/fedimint-sdk/pull/555)

- **Author:** `Ayush4958`
- **Reviewers:** `MrImmortal09`
- **What was done this week:** [Review](https://github.com/fedimint/fedimint-sdk/pull/555#pullrequestreview-6333643835) found that looking at stored state without a live client needs different handling for unreadable data and for outstanding operations.
- **Current status:** Open with changes requested.
- **Next:** Preserve existing safety checks when storage is unreadable, and document a safe way out of quarantine when operations are pending, as [requested](https://github.com/fedimint/fedimint-sdk/pull/555#issuecomment-7810437823).

### Reject excessive Lightning V2 gateway fees before quoting

[PR #570](https://github.com/fedimint/fedimint-sdk/pull/570)

- **Author:** `sadeeqrabiu`
- **What was done this week:** The proposed guard received a favorable [discussion comment](https://github.com/fedimint/fedimint-sdk/pull/570#issuecomment-7911623877). It would refuse an out-of-range fee rather than allowing the quote calculation to abort.
- **Current status:** Open; the comment was not a submitted approval.

### Restart React Native subscriptions after reopening a session

[PR #572](https://github.com/fedimint/fedimint-sdk/pull/572)

- **Author:** `HarshPopat23`
- **What was done this week:** After [feedback on the hook documentation](https://github.com/fedimint/fedimint-sdk/pull/572#issuecomment-7705005283), the author updated the guidance on the optional `sessionKey` for `useBalance` and `useOperation`.
- **Current status:** Open; a [second look was requested](https://github.com/fedimint/fedimint-sdk/pull/572#issuecomment-7810439332).

### Respect a federation’s end time when receiving funds

[Issue #573](https://github.com/fedimint/fedimint-sdk/issues/573)

- **What was done this week:** A new issue proposes exposing federation expiry, shortening invoice lifetimes and refusing new receives after expiry without blocking withdrawals or recovery.
- **Current status:** Design proposal only. The safety margin and handling of receive paths whose expiry cannot be capped remain open questions.

### Stop native recovery tasks from blocking shutdown

[Issue #575](https://github.com/fedimint/fedimint-sdk/issues/575), [PR #579](https://github.com/fedimint/fedimint-sdk/pull/579)

- **Author:** `Ayush4958`
- **What was done this week:** A new issue traced blocked lifecycle calls to recovery tasks waiting on storage that had already closed. A draft fix adds shutdown checks and native regression tests.
- **Current status:** The issue and draft PR remain open; the proposed fix has not landed.

### Update Vite in the JavaScript workspace

[PR #576](https://github.com/fedimint/fedimint-sdk/pull/576)

- **Author:** `dependabot[bot]`
- **Reviewers:** `fedimint-tau`
- **Approved by (recorded approvals):** `fedimint-tau`
- **What was done this week:** A [static review](https://github.com/fedimint/fedimint-sdk/pull/576#pullrequestreview-6392834956) checked lockfile integrity and compatibility with the current Node and test tooling for the move from Vite 7.3.7 to 7.3.8.
- **Current status:** Approved in the observed review history; still open.

### Update semver in the React Native docs fixture

[PR #578](https://github.com/fedimint/fedimint-sdk/pull/578)

- **Author:** `dependabot[bot]`
- **Reviewers:** `fedimint-tau`
- **Approved by (recorded approvals):** `fedimint-tau`
- **What was done this week:** A [lockfile review](https://github.com/fedimint/fedimint-sdk/pull/578#pullrequestreview-6413309249) checked the Babel-local and hoisted semver versions against existing dependency ranges.
- **Current status:** Approved in the observed review history; still open.

## abandoned — no further work planned

### Lightning Address payments and verification

[PR #225](https://github.com/fedimint/fedimint-sdk/pull/225)

- **Author:** `Aniket-pd`
- **Reviewers:** `MrImmortal09`
- **What was done this week:** MrImmortal09 [closed the PR for inactivity](https://github.com/fedimint/fedimint-sdk/pull/225#issuecomment-7712196738). It did not merge.

### Versioned documentation

[PR #252](https://github.com/fedimint/fedimint-sdk/pull/252)

- **Author:** `Sky-walkerX`
- **Reviewers:** `alexlwn123`, `fedimint-bot`
- **What was done this week:** MrImmortal09 [closed the PR for inactivity](https://github.com/fedimint/fedimint-sdk/pull/252#issuecomment-7712208095). It did not merge.

### Verify package manifests before release

[PR #281](https://github.com/fedimint/fedimint-sdk/pull/281)

- **Author:** `okjodom`
- **What was done this week:** MrImmortal09 [closed the PR for inactivity](https://github.com/fedimint/fedimint-sdk/pull/281#issuecomment-7712187703). It did not merge.

### Publish three binding flavors

[PR #559](https://github.com/fedimint/fedimint-sdk/pull/559)

- **Author:** `MrImmortal09`
- **What was done this week:** The inactive draft for shipping separate binding flavors was [closed without merging](https://github.com/fedimint/fedimint-sdk/pull/559#issuecomment-7869307123). This packaging change was separate from the V1 build switch that landed.
- **Current status:** No active PR for this change. The branch was retained, and the closing note invited reopening when the binding changes are ready for review.

## unimportant — activity but not meaningful

None.
