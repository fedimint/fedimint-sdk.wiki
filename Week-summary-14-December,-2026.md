# Week summary: 14 December, 2026

- **Repository:** [fedimint/fedimint-sdk](https://github.com/fedimint/fedimint-sdk)
- **Activity window (UTC):** [2026-12-06T23:00:00Z, 2026-12-14T15:00:00Z)
- **Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.
- **Generated (UTC):** 2026-12-14T17:12:50Z
- **Current status checked (UTC):** 2026-12-14T17:11:27Z (issue states from discovery; PR states from detail reads).

**Coverage:** Two all-state searches for items updated since the window start, with no upper updated cutoff. Neither reached the cap of 150 results per type. Inspected **4 of 4 issue candidates** and **14 of 14 PR candidates**; observed in-window activity on **1 issue and 12 PRs**. No candidates were uninspected, and there were no collection failures or budget stops. Sources were the searches, all 18 candidate timelines (including discussion, submitted reviews, and commit records where present), and PR details. Approval credits record submitted reviews, not whether an approval applies to the current head or a PR is ready to merge.

This is a bounded activity report, not a complete history. Search indexing delays, references on older records not returned by discovery, deleted or inaccessible activity, and unavailable edit or push history can leave gaps. Commit dates alone do not establish push times.

## Overview

The React Native wallet demo received fixes for activity refresh and wallet storage; its redesign merged after the cutoff. Expo received the parallel fixes but remains open. Work progressed on a V2-only default build and three binding flavors. The Dart/Flutter generator still needs a dependency revision that produces compilable Dart. Two new payment fixes were proposed: including federation invites in mintv2 notes and rejecting over-limit Lightning gateway fees before quoting.

## done — completed

### React Native wallet demo redesign

[PR #535](https://github.com/fedimint/fedimint-sdk/pull/535)

- **Author:** `Yunusabdul38`
- **Reviewers:** `fedimint-tau`, `MrImmortal09`
- **Approved by (recorded approvals):** `MrImmortal09`
- **What was done this week:** A [revision](https://github.com/fedimint/fedimint-sdk/commit/94d8b2dcff8c56ab11268786618623b0fffc32f3) preserved newer activity-refresh errors, kept a second wallet found on iOS, and made rollback wait until a storage probe could open and close the wallet cleanly.
- **Current status:** The redesign merged on December 14 after the cutoff. A [post-window review](https://github.com/fedimint/fedimint-sdk/pull/535#pullrequestreview-6334330308) on the merged PR head raised additional wallet-replacement, backup-exclusion and interruption-testing concerns; the merge does not establish that those were addressed.

## updated — made progress

### Dart and Flutter bindings from the compiled SDK

[Issue #540](https://github.com/fedimint/fedimint-sdk/issues/540), [PR #558](https://github.com/fedimint/fedimint-sdk/pull/558)

- **Author:** `sadeeqrabiu`
- **Reviewers:** `Yunusabdul38`
- **What was done this week:** The host-side generator [switched its dependency source](https://github.com/fedimint/fedimint-sdk/commit/97c40e63a13c16a4ba810d81a455f089903b0ed0) from a fork to the upstream UniFFI-Dart project. [Follow-up feedback](https://github.com/fedimint/fedimint-sdk/pull/558#issuecomment-7580383234) identified the remaining build blocker: the pinned revision lacks the generated-code fix needed for `RawErrorDetails`.
- **Current status:** The issue and generator spike are open.
- **Next:** Pin a revision with both UniFFI 0.32 support and the generated-code fix, then verify the emitted Dart compiles.

### GitHub Actions updates with Basic Gradle caching

[PR #546](https://github.com/fedimint/fedimint-sdk/pull/546), [PR #568](https://github.com/fedimint/fedimint-sdk/pull/568), [PR #569](https://github.com/fedimint/fedimint-sdk/pull/569)

- **PR #546 — Author:** `dependabot[bot]`. **Reviewers:** `fedimint-tau`.
- **PR #568 — Author:** `dependabot[bot]`. **Reviewers:** `fedimint-tau`.
- **PR #569 — Author:** `fedimint-tau`.
- **What was done this week:** The nine-update Dependabot PR closed, and a ten-update PR followed. [Review found](https://github.com/fedimint/fedimint-sdk/pull/568#pullrequestreview-6242595754) that the new Gradle action would default to Enhanced caching. The [replacement](https://github.com/fedimint/fedimint-sdk/pull/568#issuecomment-7520442479) carries the ten updates forward, explicitly selects Basic caching in the three Android workflows, and preserves their existing cache permissions.
- **Current status:** The two Dependabot PRs are closed. The replacement is open; [post-window discussion](https://github.com/fedimint/fedimint-sdk/pull/569#issuecomment-7704775843) examined whether Basic caching could reuse stale UniFFI output.

### Expo wallet demo redesign

[PR #547](https://github.com/fedimint/fedimint-sdk/pull/547)

- **Author:** `Yunusabdul38`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** The Expo demo [picked up its own fixes](https://github.com/fedimint/fedimint-sdk/commit/850ab424261df45ca552f89075c3407db8e59ff9) to retain refresh errors and both wallets and delay rollback until wallet storage is available.
- **Current status:** Open. The consulted timeline shows no submitted re-review after this revision.

### V2-only default builds and three binding flavors

[PR #559](https://github.com/fedimint/fedimint-sdk/pull/559), [PR #571](https://github.com/fedimint/fedimint-sdk/pull/571)

- **PR #559 — Author:** `MrImmortal09`.
- **PR #571 — Author:** `MrImmortal09`. **Reviewers:** `fedimint-tau`.
- **What was done this week:** The binding proposal moved from two flavors to three: V2-only by default, legacy compatibility, and omni. The prerequisite Rust PR put V1 behind an opt-in feature. [Review verified](https://github.com/fedimint/fedimint-sdk/pull/571#pullrequestreview-6332961625) fixes that preserve stored V1 wallet state on refusal and check compatibility before preparing recovery, while flagging the need to distinguish quarantined wallets from already committed erasures in the documentation.
- **Current status:** Both PRs are open drafts. The [post-window re-review](https://github.com/fedimint/fedimint-sdk/pull/571#pullrequestreview-6334382029) found no remaining blocker in the revised Rust patch; it was a comment, not a recorded approval.
- **Next:** Land the Rust feature split before the binding-flavor change.

### Include federation invites in mintv2 ecash notes

[PR #567](https://github.com/fedimint/fedimint-sdk/pull/567)

- **Author:** `Yunusabdul38`
- **Reviewers:** `MrImmortal09`
- **Approved by (recorded approvals):** `MrImmortal09`
- **What was done this week:** The PR proposed including the issuing federation’s invite when creating mintv2 notes, matching the V1 behavior. The author [reported adding and running an integration test](https://github.com/fedimint/fedimint-sdk/pull/567#issuecomment-7531028701).
- **Current status:** Open. The recorded approval was submitted after the cutoff.

### Reject excessive Lightning gateway fees before quoting

[PR #570](https://github.com/fedimint/fedimint-sdk/pull/570)

- **Author:** `sadeeqrabiu`
- **What was done this week:** Opened a fix to apply the Lightning V2 send-fee limit before calculating a quote, including re-quotes, rather than waiting for the payment step to reject the fee. The PR adds unit tests for the limit.
- **Current status:** Open.

### Restart React Native subscriptions after reopening a session

[PR #572](https://github.com/fedimint/fedimint-sdk/pull/572)

- **Author:** `HarshPopat23`
- **What was done this week:** Opened a PR to let `useBalance` and `useOperation` restart subscriptions for the same ID with an optional `sessionKey`, without remounting the component.
- **Current status:** Open. After the cutoff, [feedback](https://github.com/fedimint/fedimint-sdk/pull/572#issuecomment-7705005283) flagged outdated API documentation, and the author [requested another look](https://github.com/fedimint/fedimint-sdk/pull/572#issuecomment-7706314139) after revising the PR.

## abandoned — no further work planned

None.

## unimportant — activity but not meaningful

### Stored-wallet checks when forgetting a federation

[PR #555](https://github.com/fedimint/fedimint-sdk/pull/555)

- **Author:** `Ayush4958`
- **Reviewers:** `MrImmortal09`
- **What was done this week:** The author bumped the existing PR for review.
- **Current status:** Open. A [post-window review](https://github.com/fedimint/fedimint-sdk/pull/555#pullrequestreview-6333643835) requested changes to handling unreadable recovery records and persistent refusal cases.
