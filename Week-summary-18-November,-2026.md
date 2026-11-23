# Week summary: 18 November, 2026

- **Repository:** [fedimint/fedimint-sdk](https://github.com/fedimint/fedimint-sdk)
- **Activity window (UTC):** `2026-11-11T01:21:36Z` inclusive to `2026-11-18T17:21:36Z` exclusive
- **Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional
- **Generated (UTC):** `2026-11-18T17:27:46Z`
- **Current status checked (UTC):** `2026-11-18T17:23:41Z` for issues via discovery; PR detail checks ended at `2026-11-18T17:24:38Z`.

**Coverage:** Two all-state GitHub searches for items recently updated since the window opened returned 14 PRs and 2 issues. Neither reached the 150-result cap. All candidates were inspected; 14 PRs and 2 issues had observed activity, including 4 routine PRs. There were no uninspected candidates, collection failures, retries, or budget stops. Evidence came from search records, paginated item timelines (including discussion and submitted reviews where present), and current PR details. Recorded approvals are historical review events, not statements about merge readiness. This is a bounded report: search indexing delays, deleted or inaccessible events, reference-only activity on items outside discovery, unavailable edit or push history, and activity not surfaced by the consulted sources can all leave gaps.

## Overview

- **Main progress:** The SDK can release a storage directory on shutdown so it can be reopened in the same process. The new VitePress site brings the React Native guides and API reference together, and a follow-up clarified who the SDK is for. A new issue proposes Dart and Flutter bindings.
- **Main blockers / next actions:** The Android and React Native demo wallets still have behavior to verify or fix. Android CI work progressed on merge-queue path filtering and per-run test isolation, but stale-run cleanup still needs a reliable way to identify the dropped group. The latest grouped npm update has multiple build and test compatibility blockers.

## Pull requests

### done

#### [#495 — Create a VitePress site and React Native guide](https://github.com/fedimint/fedimint-sdk/pull/495)

- **Author:** `kc-xyz`
- **Reviewers:** `fedimint-bot`, `fedimint-tau`, `MrImmortal09`
- **Approved by (recorded approvals):** `MrImmortal09`
- **What was done this week:** The [review approval](https://github.com/fedimint/fedimint-sdk/pull/495#pullrequestreview-5854322205) and merge landed a single documentation site with React Native quickstart and API guides, type-checked examples, and build-time link checks.
- **Current status:** Merged November 11.
- **Next:** The PR notes that a maintainer must allow the React Native release tags in the GitHub Pages environment before the first tag-triggered deployment; whether that configuration has been applied was not checked.

#### [#518 — Release the storage claim and drain database handles on shutdown](https://github.com/fedimint/fedimint-sdk/pull/518)

- **Author:** `sadeeqrabiu`
- **Reviewers:** `fedimint-tau`, `MrImmortal09`
- **Approved by (recorded approvals):** `fedimint-tau`
- **What was done this week:** The merged change drains active database transactions and releases the storage claim when the SDK shuts down, so an app can reopen the same directory in the same process. It resolves [#513](https://github.com/fedimint/fedimint-sdk/issues/513).
- **Current status:** Merged November 11.
- **Next:** None — merged.

#### [#536 — Widen the docs home page copy to apps, products, and AI agents](https://github.com/fedimint/fedimint-sdk/pull/536)

- **Author:** `kc-xyz`
- **Reviewers:** `MrImmortal09`
- **Approved by (recorded approvals):** `MrImmortal09`
- **What was done this week:** The docs home page was revised after [feedback on the distinction between wallet use and coding-agent guidance](https://github.com/fedimint/fedimint-sdk/pull/536#issuecomment-6854676804). The follow-up broadened the audience without treating the coding-agent guide as instructions for giving an agent spending functionality.
- **Current status:** Merged November 14.
- **Next:** None — merged.

### updated

#### [#430 — Turn the Android example into a reference wallet](https://github.com/fedimint/fedimint-sdk/pull/430)

- **Author:** `FrankChinedu`
- **Reviewers:** `fedimint-tau`, `MrImmortal09`, `zeenix`
- **What was done this week:** [Review](https://github.com/fedimint/fedimint-sdk/pull/430#pullrequestreview-5942965172) identified problems in recovery setup and filtered activity pagination, and asked for a decision on how pending activity should refresh. The branch changed after that review.
- **Current status:** Open. The cited findings refer to an earlier revision, so they do not establish the current head's behavior.
- **Next:** Recheck recovery setup and pagination on the current head and settle the refresh behavior.

#### [#523 — Skip non-Android merge-group runs with a path filter](https://github.com/fedimint/fedimint-sdk/pull/523)

- **Author:** `Ayush4958`
- **Reviewers:** `fedimint-tau`, `MrImmortal09`
- **Approved by (recorded approvals):** `MrImmortal09`
- **What was done this week:** [Source review](https://github.com/fedimint/fedimint-sdk/pull/523#pullrequestreview-5943115326) confirmed that the filter compares the full merge-group diff, falls back to the full Android chain when it cannot classify the change, and preserves the required result check. An [approval was recorded](https://github.com/fedimint/fedimint-sdk/pull/523#pullrequestreview-5945701947).
- **Current status:** Open. Source review did not establish CI results.
- **Next:** Suggested: confirm the required result check in CI for both skipped and full Android runs.

#### [#524 — Add a single-ABI Android Nix build for local development](https://github.com/fedimint/fedimint-sdk/pull/524)

- **Author:** `Ayush4958`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** The [revised build passed source review](https://github.com/fedimint/fedimint-sdk/pull/524#pullrequestreview-5959924215): the local ARM64-only option builds and checks the same ABI while leaving the default dual-ABI output intact.
- **Current status:** Open. [Follow-up feedback](https://github.com/fedimint/fedimint-sdk/pull/524#issuecomment-6985865066) asks for clearer naming and a better explanation of why developers would use the option.
- **Next:** Explain the use case and clarify the target name and ARM64 device or emulator requirement.

#### [#525 — Isolate Android emulator, ports, and Appium state by test variant](https://github.com/fedimint/fedimint-sdk/pull/525)

- **Author:** `Ayush4958`
- **Reviewers:** `fedimint-tau`, `MrImmortal09`
- **What was done this week:** The branch was updated and [source review](https://github.com/fedimint/fedimint-sdk/pull/525#pullrequestreview-5943141752) found that the driver-install lock did not safely handle concurrent starts and interrupted installs.
- **Current status:** Open. The head changed after the cited review; the finding has not been verified against the current revision in the sources consulted.
- **Next:** Recheck driver installation on the current revision and verify that overlapping test variants and interrupted installs are handled safely.

#### [#526 — Cancel stale CI runs when a PR leaves the merge queue](https://github.com/fedimint/fedimint-sdk/pull/526)

- **Author:** `sadeeqrabiu`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** [Source review](https://github.com/fedimint/fedimint-sdk/pull/526#pullrequestreview-5904916432) identified a race when a PR rejoins the queue quickly. [Follow-up feedback](https://github.com/fedimint/fedimint-sdk/pull/526#issuecomment-6954883641) proposed keying cleanup to the dropped group's commit rather than the PR.
- **Current status:** Open; the review's cleanup concern remains outstanding on the inspected revision.
- **Next:** Identify the exact dropped merge group when canceling stale runs and test quick requeues. The [follow-up review](https://github.com/fedimint/fedimint-sdk/pull/526#issuecomment-6954883641) recommends switching to the merge queue's `destroyed` event or explicitly allowing `pull_request_target` in the Actions event policy before December 2, 2026, when the review says GitHub will block the existing trigger by default.

#### [#535 — Redesign the React Native example around the unified demo UI](https://github.com/fedimint/fedimint-sdk/pull/535)

- **Author:** `Yunusabdul38`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** The redesign was updated and [source review](https://github.com/fedimint/fedimint-sdk/pull/535#pullrequestreview-5943231655) found that redemption can clear newer input and that the history screen can mistake a load error for an empty result.
- **Current status:** Open with both findings on the inspected revision.
- **Next:** Preserve newer input, distinguish load errors from empty history, and verify native builds and launches on both platforms as [suggested in review](https://github.com/fedimint/fedimint-sdk/pull/535#issuecomment-6955118215).

#### [#539 — Review the grouped npm dependency update](https://github.com/fedimint/fedimint-sdk/pull/539)

- **Author:** `dependabot[bot]`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** A 52-package npm update opened. [Source review](https://github.com/fedimint/fedimint-sdk/pull/539#pullrequestreview-5940794038) found compatibility blockers in the React Native Android toolchain, Babel, the TypeScript integration runner, and the Appium stack.
- **Current status:** Open; those findings apply to the inspected revision.
- **Next:** Align each toolchain with a compatible set of dependencies and validate the affected build and test paths.

### abandoned

None.

### unimportant

#### [#510 — Refresh the rustls bump](https://github.com/fedimint/fedimint-sdk/pull/510)

- **Author:** `dependabot[bot]`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** Dependabot refreshed the branch and updated its automated notices. No substantive review was observed in the window.
- **Current status:** Open.
- **Next:** Unknown — needs maintainer clarification.

#### [#527 — Refresh the grouped GitHub Actions bump](https://github.com/fedimint/fedimint-sdk/pull/527)

- **Author:** `dependabot[bot]`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** Dependabot refreshed the branch twice; the observed activity was routine.
- **Current status:** Open.
- **Next:** Unknown — needs maintainer clarification.

#### [#532 — Close the earlier grouped npm bump](https://github.com/fedimint/fedimint-sdk/pull/532)

- **Author:** `dependabot[bot]`
- **Reviewers:** `fedimint-tau`
- **What was done this week:** Dependabot [closed the PR](https://github.com/fedimint/fedimint-sdk/pull/532#issuecomment-6951163155), saying the packages could be updated another way.
- **Current status:** Closed without merging; the sources do not establish that all 49 updates landed elsewhere.
- **Next:** Unknown — needs maintainer clarification.

#### [#537 — Update the React Native example’s addressable dependency](https://github.com/fedimint/fedimint-sdk/pull/537)

- **Author:** `dependabot[bot]`
- **Reviewers:** `fedimint-tau`
- **Approved by (recorded approvals):** `fedimint-tau`
- **What was done this week:** Dependabot opened the routine Ruby dependency bump, which received a [compatibility review](https://github.com/fedimint/fedimint-sdk/pull/537#pullrequestreview-5894722517).
- **Current status:** Open with a recorded approval; CI and merge readiness were not checked.
- **Next:** Unknown — needs maintainer clarification.

## Issues

### done

#### [#513 — Release storage and database handles on SDK shutdown](https://github.com/fedimint/fedimint-sdk/issues/513)

- **What was done this week:** The issue closed after the fix in [#518](https://github.com/fedimint/fedimint-sdk/pull/518) merged, enabling apps to reopen a storage directory after shutdown.
- **Current status:** Closed and resolved.
- **Next:** None — resolved.

### updated

#### [#540 — Dart and Flutter SDK bindings from the compiled library](https://github.com/fedimint/fedimint-sdk/issues/540)

- **What was done this week:** A new issue proposed generating Dart bindings from the compiled SDK library with `uniffi-dart` for Dart and Flutter consumers.
- **Current status:** Open; no follow-up discussion appeared in the consulted timeline.
- **Next:** Unknown — needs maintainer clarification.

### abandoned

None.

### unimportant

None.
