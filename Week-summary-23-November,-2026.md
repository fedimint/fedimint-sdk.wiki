# Week summary: 23 November, 2026

- **Repository:** [fedimint/fedimint-sdk](https://github.com/fedimint/fedimint-sdk)
- **Activity window (UTC):** `2026-11-15T23:00:28Z` inclusive to `2026-11-23T15:00:28Z` exclusive
- **Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional
- **Generated (UTC):** `2026-11-23T15:09:36Z`
- **Current status checked (UTC):** `2026-11-23T15:07:27Z`

**Coverage:** Bounded GitHub searches across all states for items updated at or after the start returned 14 pull requests and 3 issues. Neither search hit its 150-item cap. All 17 candidates were inspected and had observed in-window activity. There were no read failures or budget stops. Sources: search results, candidate timelines (including discussion and submitted reviews), and current pull-request details. Issue status came from the current-state search. Coverage is not exhaustive: reference-only events on other items, search indexing delays, removed or inaccessible events, and unavailable edit or push history can affect it.

## Overview

- **Main progress:** The guarded Nix test-shell Cachix upload and the Android merge-queue path filter merged. An iOS demo build fix is under review. Two SDK proposals opened discussions about wallet setup without implicit seed creation and reading federation hints from ecash notes.
- **Main blockers / next actions:** The iOS demo build fix is still open. The Android and React Native demo PRs have unresolved review work. The wallet setup proposal needs agreement on the API, and the ecash-note getters need to distinguish metadata from verified issuer identity.

## Pull requests

### done

#### [#523 — ci(android): skip non-Android merge group runs via path filter](https://github.com/fedimint/fedimint-sdk/pull/523)

- **Author:** `Ayush4958`
- **Reviewers:** `fedimint-tau`, `MrImmortal09`
- **Approved by:** `MrImmortal09` (recorded approvals; not a statement of merge readiness)
- **What was done this week:** The [Android CI filter review](https://github.com/fedimint/fedimint-sdk/pull/523#pullrequestreview-5943115326) checked that non-Android merge groups can skip Android work without dropping the required summary check. [Queue diagnosis](https://github.com/fedimint/fedimint-sdk/pull/523#issuecomment-7062895334) traced earlier removals to timeouts in the separate Verify / Test job.
- **Current status:** Merged November 22.
- **Next:** None — merged.

#### [#544 — ci(nix): recover from Cachix dropping the test shell](https://github.com/fedimint/fedimint-sdk/pull/544)

- **Author:** `MrImmortal09`
- **Reviewers:** `fedimint-tau`, `MrImmortal09`
- **Approved by:** `fedimint-tau` (recorded approvals; not a statement of merge readiness)
- **What was done this week:** Added an explicit, guarded Cachix upload for the Nix test shell after cold rebuilds exhausted the Verify / Test time limit. [Follow-up review](https://github.com/fedimint/fedimint-sdk/pull/544#pullrequestreview-6011636243) confirmed the upload now requires a write token and respects the remaining job time.
- **Current status:** Merged November 22.
- **Next:** None — merged.

### updated

#### [#430 — feat(android): turn the example app into a reference wallet (#399)](https://github.com/fedimint/fedimint-sdk/pull/430)

- **Author:** `FrankChinedu`
- **Reviewers:** `fedimint-tau`, `MrImmortal09`, `zeenix`
- **What was done this week:** A [re-review](https://github.com/fedimint/fedimint-sdk/pull/430#pullrequestreview-5996335174) found that the revised Restore flow fixed a same-session misclassification. It also corrected an earlier finding about the “Load more” control.
- **Current status:** Open. The re-review flagged automatic local polling while Home is open, timer handling, transient-error recovery, and a setup regression test that did not demonstrate the fix.
- **Next:** Address the Home activity findings and strengthen the setup regression test.

#### [#524 — build(nix): add single-ABI Android jniLibs target for local dev](https://github.com/fedimint/fedimint-sdk/pull/524)

- **Author:** `Ayush4958`
- **Reviewers:** `dpc`, `fedimint-tau`
- **Approved by:** `dpc` (recorded approvals; not a statement of merge readiness)
- **What was done this week:** The author [renamed the local build option](https://github.com/fedimint/fedimint-sdk/pull/524#issuecomment-7014762894) to `ANDROID_TARGETS=arm64` and explained why local development can skip the second ABI.
- **Current status:** Open. After a recorded approval, the [merge queue dropped the PR](https://github.com/fedimint/fedimint-sdk/pull/524#issuecomment-7078841840) following an iOS demo build failure. [#545](https://github.com/fedimint/fedimint-sdk/pull/545) proposes the iOS fix.
- **Next:** Suggested: retry the queue once the iOS demo build fix lands.

#### [#525 — test(android): isolate AVD, ports and Appium state per shape](https://github.com/fedimint/fedimint-sdk/pull/525)

- **Author:** `Ayush4958`
- **Reviewers:** `fedimint-tau`, `MrImmortal09`
- **What was done this week:** Review of the Android end-to-end test isolation [flagged unsafe stale-lock recovery](https://github.com/fedimint/fedimint-sdk/pull/525#pullrequestreview-5943141752) when two Appium setups run at once.
- **Current status:** Open. The branch advanced after that review; the review does not establish whether the finding still applies.
- **Next:** Suggested: re-review lock ownership and interrupted-install recovery on the updated branch.

#### [#526 — ci: cancel a PR's merge queue runs when it is dequeued without merging](https://github.com/fedimint/fedimint-sdk/pull/526)

- **Author:** `sadeeqrabiu`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** [Review feedback](https://github.com/fedimint/fedimint-sdk/pull/526#issuecomment-6954883641) flagged a GitHub Actions event-policy issue in the proposed workflow for canceling CI after a PR leaves the merge queue.
- **Current status:** Open.
- **Next:** Suggested: use the merge-queue destruction event, or have an admin explicitly allow the existing trigger. Consider a guard against canceling newer runs.

#### [#535 — feat(react-native): redesign the example app to the unified demo UI](https://github.com/fedimint/fedimint-sdk/pull/535)

- **Author:** `Yunusabdul38`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** A [behavior review](https://github.com/fedimint/fedimint-sdk/pull/535#pullrequestreview-5943231655) of the React Native demo redesign found that an earlier redemption can erase newer pasted ecash and that a history load failure appears as an empty history.
- **Current status:** Open; the latest reviewed revision still had both findings.
- **Next:** Preserve newer ecash input, show a distinct history-load error with retry, and consider the [suggested one-off React Native SDK Release workflow dry run](https://github.com/fedimint/fedimint-sdk/pull/535#issuecomment-6955118215) with publish unticked before merging or straight after.

#### [#539 — chore(deps): bump the npm group across 1 directory with 52 updates](https://github.com/fedimint/fedimint-sdk/pull/539)

- **Author:** `dependabot[bot]`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** A new Dependabot bundle proposed 52 npm updates. [Source review](https://github.com/fedimint/fedimint-sdk/pull/539#pullrequestreview-5940794038) found compatibility gaps in the React Native Android build, Babel, TypeScript tooling, and Appium.
- **Current status:** Open; the review also left Playwright’s compatibility with the Nix-pinned browser unverified.
- **Next:** Resolve the compatibility gaps or split out incompatible updates, and verify the browser pairing.

#### [#542 — feat(sdk): read the issuing federation and invite from ecash notes](https://github.com/fedimint/fedimint-sdk/pull/542)

- **Author:** `kc-xyz`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** Proposed reading federation and invite metadata directly from ecash notes, without a network call. [Review](https://github.com/fedimint/fedimint-sdk/pull/542#pullrequestreview-5996091194) found that the getters’ contract overstates what the parser verifies.
- **Current status:** Open; the token metadata is not proof of the issuer.
- **Next:** Document these as unverified hints and ensure callers do not confidently present either federation when IDs disagree.

#### [#543 — feat(sdk): support opening an existing wallet without creating a seed](https://github.com/fedimint/fedimint-sdk/pull/543)

- **Author:** `HarshPopat23`
- **What was done this week:** Proposed opening a stored wallet without writing a new seed. [Design discussion](https://github.com/fedimint/fedimint-sdk/pull/543#issuecomment-7098713408) moved toward a single SDK session that can discover federations and parse invites before a wallet is created.
- **Current status:** Open; the safe-by-default API is still under discussion.
- **Next:** Agree on the session API and [explicit mnemonic creation or import](https://github.com/fedimint/fedimint-sdk/pull/543#issuecomment-7098201697) before implementing the redesign.

#### [#545 — fix(ios): declare Views as an explicit source directory in the demo project](https://github.com/fedimint/fedimint-sdk/pull/545)

- **Author:** `Ayush4958`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** Reworked iOS demo source selection to list `Views` explicitly and pinned XcodeGen with a checksum. The [latest review](https://github.com/fedimint/fedimint-sdk/pull/545#pullrequestreview-6014373461) reported no blocking findings.
- **Current status:** Open; the iOS fix has not landed.
- **Next:** Suggested: land the fix and recheck the queue entries affected by the demo build failure.

### abandoned

None.

### unimportant

#### [#527 — chore(deps): bump the github-actions group across 1 directory with 8 updates](https://github.com/fedimint/fedimint-sdk/pull/527)

- **Author:** `dependabot[bot]`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** Dependabot [closed](https://github.com/fedimint/fedimint-sdk/pull/527#issuecomment-7079723732) the older eight-action update without merging it.
- **Current status:** Closed unmerged; the newer [#546](https://github.com/fedimint/fedimint-sdk/pull/546) is open.
- **Next:** Suggested: track the newer update in #546.

#### [#532 — chore(deps): bump the npm group across 1 directory with 49 updates](https://github.com/fedimint/fedimint-sdk/pull/532)

- **Author:** `dependabot[bot]`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** Dependabot [closed](https://github.com/fedimint/fedimint-sdk/pull/532#issuecomment-6951163155) the older grouped npm update without merging it.
- **Current status:** Closed unmerged; the newer grouped npm update [#539](https://github.com/fedimint/fedimint-sdk/pull/539) remains open.
- **Next:** Suggested: track the newer update in #539.

#### [#546 — chore(deps): bump the github-actions group across 1 directory with 9 updates](https://github.com/fedimint/fedimint-sdk/pull/546)

- **Author:** `dependabot[bot]`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** Dependabot opened a nine-action update; [review](https://github.com/fedimint/fedimint-sdk/pull/546#pullrequestreview-6012490505) reported no blocking compatibility findings.
- **Current status:** Open. The review did not verify the installed macOS runner versions.
- **Next:** Suggested: verify macOS runner compatibility and decide whether to keep the enhanced Gradle cache default.

## Issues

### done

None.

### updated

#### [#494 — Proposal: one docs site at `docs/`, starting with the React Native guide, plus agent skills in `skills/`](https://github.com/fedimint/fedimint-sdk/issues/494)

- **What was done this week:** A [follow-up](https://github.com/fedimint/fedimint-sdk/issues/494#issuecomment-6986578813) asked whether the docs effort would extend beyond React Native to Android, Swift, and the web.
- **Current status:** Open; ownership of those guides is not confirmed.
- **Next:** Clarify who will write the remaining SDK guides.

#### [#540 — Dart and Flutter SDK: bindings generated from the compiled library with uniffi-dart](https://github.com/fedimint/fedimint-sdk/issues/540)

- **What was done this week:** Opened a proposal for Dart and Flutter SDK bindings generated from the compiled library with `uniffi-dart`.
- **Current status:** Open; the inspected timeline showed no follow-up.
- **Next:** Unknown — needs maintainer clarification.

#### [#541 — Notes: expose the issuing federation id and invite code](https://github.com/fedimint/fedimint-sdk/issues/541)

- **What was done this week:** Opened a request to expose an ecash note’s issuing federation ID and invite code. [#542](https://github.com/fedimint/fedimint-sdk/pull/542) proposes getters for both.
- **Current status:** Open; the implementation is still under review.
- **Next:** Resolve the metadata semantics in #542.

### abandoned

None.

### unimportant

None.
