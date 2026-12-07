# Week summary: 7 December, 2026

- **Repository:** [fedimint/fedimint-sdk](https://github.com/fedimint/fedimint-sdk)
- **Activity window (UTC):** [2026-11-29T23:00:28Z, 2026-12-07T15:00:28Z)
- **Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.
- **Generated (UTC):** 2026-12-07T15:06:40Z
- **Current status checked (UTC):** 2026-12-07T15:03:20Z (issue states from discovery; PR states from detail reads).

**Coverage:** Two all-state searches for items updated since the window start, with no upper updated cutoff and a limit of 150 per type. Both were below the cap. Inspected **6 of 6 issue candidates** and **19 of 19 PR candidates**; in-window activity was observed on all **6 issues and 19 PRs**. No candidates were uninspected, and there were no collection failures or budget stops. Sources were search results, all 25 candidate timelines (including discussion and submitted reviews), PR details, and targeted inline review comments. Recorded approvals describe review history, not whether an approval applies to the current head or the PR is ready to merge.

This is a bounded activity report, not a complete history. Search indexing delays, references on older records not returned by discovery, deleted or inaccessible activity, and unavailable edit or push history can leave gaps.

## Overview

The SDK landed getters for a note’s issuing federation and invite code, and moved inline Rust modules into standalone files while adding shared lint rules to CI. Explicit mnemonic setup, the wallet demos, and LNURL payments are still in review. The optional stability-pool integration faces a Rust package publication blocker; the draft for vanilla and full binding builds is separate. The report about missing invites on outgoing mintv2 notes still needs verification.

## done — completed

### Directory-specific CI tracking

[issue #265](https://github.com/fedimint/fedimint-sdk/issues/265)

**What was done this week:** Contributors [agreed the work was already complete and the issue could be closed](https://github.com/fedimint/fedimint-sdk/issues/265#issuecomment-7412836351). No new implementation landed in this issue during the window.

**Current status:** The tracker is still open; completion is based on the discussion.

**Next:** Close the tracker as agreed.

### React Native example: Addressable 2.10.0

[PR #537](https://github.com/fedimint/fedimint-sdk/pull/537), [PR #563](https://github.com/fedimint/fedimint-sdk/pull/563)

**PR #537 credits** — **Author:** `@dependabot[bot]` · **Reviewers:** `@fedimint-tau` · **Approved by (recorded approvals):** `@fedimint-tau`

**PR #563 credits** — **Author:** `@dependabot[bot]` · **Reviewers:** `@fedimint-tau` · **Approved by (recorded approvals):** `@fedimint-tau`

**What was done this week:** Dependabot [superseded the 2.9.1 bump](https://github.com/fedimint/fedimint-sdk/pull/537#issuecomment-7365396553) with 2.10.0, which was reviewed and merged.

**Current status:** The replacement merged; the superseded PR closed unmerged.

### Read federation information from ecash notes

[issue #541](https://github.com/fedimint/fedimint-sdk/issues/541), [PR #542](https://github.com/fedimint/fedimint-sdk/pull/542)

**Author:** `@kc-xyz` · **Reviewers:** `@fedimint-tau`, `@MrImmortal09` · **Approved by (recorded approvals):** `@MrImmortal09`

**What was done this week:** The SDK added getters for the issuing federation ID and any invite code carried in a note. Apps can inspect those fields without joining a federation or making a network request.

**Current status:** Merged December 2 and closed the tracking issue. Reading an invite is separate from whether the sender embeds one.

### Standalone Rust modules and shared lint rules

[PR #560](https://github.com/fedimint/fedimint-sdk/pull/560), [PR #561](https://github.com/fedimint/fedimint-sdk/pull/561)

**PR #560 credits** — **Author:** `@fedimint-tau` · **Reviewers:** `@dpc` · **Approved by (recorded approvals):** `@dpc`

**PR #561 credits** — **Author:** `@fedimint-tau` · **Reviewers:** `@dpc` · **Approved by (recorded approvals):** `@dpc`

**What was done this week:** The first change moved 57 inline Rust modules into their own files and added a CI rule to keep it that way. A [follow-up](https://github.com/fedimint/fedimint-sdk/pull/560#issuecomment-7363052049) brought over the remaining four Fedimint ast-grep rules and their tests.

**Current status:** Both PRs merged December 3.

## updated — made progress

### Android reference wallet

[PR #430](https://github.com/fedimint/fedimint-sdk/pull/430)

**Author:** `@FrankChinedu` · **Reviewers:** `@fedimint-tau`, `@MrImmortal09`, `@zeenix`

**What was done this week:** A revised demo addressed the November review items. The [December 1 re-review](https://github.com/fedimint/fedimint-sdk/pull/430#pullrequestreview-6138241105) identified further work on recovery inputs, payment state, and federation setup.

**Current status:** Open; the latest recorded review requests changes on the observed head.

**Next:** Address the recovery and payment-flow findings before another review.

### Unified React Native and Expo wallet demos

[PR #535](https://github.com/fedimint/fedimint-sdk/pull/535), [PR #547](https://github.com/fedimint/fedimint-sdk/pull/547)

**PR #535 credits** — **Author:** `@Yunusabdul38` · **Reviewers:** `@fedimint-tau`

**PR #547 credits** — **Author:** `@Yunusabdul38` · **Reviewers:** `@fedimint-tau`

**What was done this week:** Both examples were revised together; the [Expo author’s update](https://github.com/fedimint/fedimint-sdk/pull/547#issuecomment-7385382503) explains how the flows are being kept in sync. A [December 6 follow-up](https://github.com/fedimint/fedimint-sdk/pull/535#issuecomment-7459626226) identified separate edge cases in each demo.

**Current status:** Both are open. The follow-up requests fixes, not dismissal of earlier reviews.

**Next:** Add React Native regression coverage for out-of-order Activity refreshes and dual wallet directories. For Expo, verify that rollback leaves both directories alone when storage release cannot be confirmed.

### Dart and Flutter binding generation

[issue #540](https://github.com/fedimint/fedimint-sdk/issues/540), [PR #558](https://github.com/fedimint/fedimint-sdk/pull/558)

**Author:** `@sadeeqrabiu` · **Reviewers:** `@Yunusabdul38`

**What was done this week:** A host-side generator was proposed to build Dart bindings from the compiled SDK library without adding generator dependencies to the SDK crate. Review [clarified which upstream source was pinned](https://github.com/fedimint/fedimint-sdk/pull/558#discussion_r4757003919).

**Current status:** The tracker is open and work is underway. The generator is still a spike; its PR says the generated Dart does not yet compile with the pinned upstream code.

**Next:** Update the generator pin with the needed upstream changes and verify that the generated bindings compile.

### Explicit wallet mnemonic setup

[PR #543](https://github.com/fedimint/fedimint-sdk/pull/543)

**Author:** `@HarshPopat23` · **Reviewers:** `@fedimint-tau`, `@MrImmortal09`

**What was done this week:** The revised API opens empty storage without creating a seed and requires apps to set one before joining or recovering. [December 4 feedback](https://github.com/fedimint/fedimint-sdk/pull/543#pullrequestreview-6194794135) endorsed the core design and raised further setup-flow concerns. The branch was updated again on December 5.

**Current status:** Open. The cited review predates the latest revision.

**Next:** Recheck the updated setup flow and its regression coverage.

### GitHub Actions dependency updates

[PR #546](https://github.com/fedimint/fedimint-sdk/pull/546)

**Author:** `@dependabot[bot]` · **Reviewers:** `@fedimint-tau`

**What was done this week:** The publishing jobs switched to `setup-node@v6` with Node 24. A [static re-review](https://github.com/fedimint/fedimint-sdk/pull/546#pullrequestreview-6172539137) found no blocker in that change or the Nix installer checksum, but noted gaps in runner coverage.

**Current status:** The nine-action update is open; the recorded review is a comment, not an approval.

**Next:** Verify the skipped Apple Silicon workflow paths and resolve the remaining Gradle cache-provider concern.

### Optional Fedi stability-pool multispend

[PR #550](https://github.com/fedimint/fedimint-sdk/pull/550)

**Author:** `@maan2003` · **Reviewers:** `@dpc`, `@fedimint-tau`

**What was done this week:** The PR reopened for review and moved multispend behind the off-by-default `fedi-stability-pool` feature. [Review follow-up](https://github.com/fedimint/fedimint-sdk/pull/550#issuecomment-7418714611) flagged Rust package publication, compatibility with existing features, and approval lifetime.

**Current status:** Open. Publication remains a stated merge blocker; review also raised payout confirmation and deposit gating.

**Next:** Make `cargo package --locked` pass on the release path and address the outstanding compatibility and funds-handling review items.

### Federation removal checks persisted wallet state

[PR #555](https://github.com/fedimint/fedimint-sdk/pull/555)

**Author:** `@Ayush4958`

**What was done this week:** The proposal adds storage-backed balance and pending-operation checks when there is no live client. The branch was revised after [feedback about treating a storage read error as unfinished recovery](https://github.com/fedimint/fedimint-sdk/pull/555#issuecomment-7285332475).

**Current status:** Open. A favorable discussion comment preceded another force-push; it was not a submitted approval.

**Next:** Recheck the current revision’s storage-error and persisted-state handling.

### LNURL-pay and Lightning Address payments

[PR #556](https://github.com/fedimint/fedimint-sdk/pull/556)

**Author:** `@maan2003` · **Reviewers:** `@fedimint-tau`, `@MrImmortal09`

**What was done this week:** A new PR adds both payment inputs to the existing quote-and-send flow. [Review asked whether the SDK can reuse Fedimint’s upstream LNURL client](https://github.com/fedimint/fedimint-sdk/pull/556#pullrequestreview-6158116370) rather than maintain another implementation.

**Current status:** Open with changes requested; review also raised request handling, payment confirmation, and API compatibility.

**Next:** Evaluate upstream reuse and address the request handling and payment confirmation feedback.

### React Native example: Ruby JSON dependency

[PR #557](https://github.com/fedimint/fedimint-sdk/pull/557)

**Author:** `@dependabot[bot]` · **Reviewers:** `@dpc`, `@fedimint-tau` · **Approved by (recorded approvals):** `@dpc`, `@fedimint-tau`

**What was done this week:** Dependabot proposed upgrading `json` from 2.18.1 to 2.19.9; submitted reviews recorded approvals.

**Current status:** Open with auto-merge enabled; no merge was recorded.

### Vanilla and full SDK binding packages

[PR #559](https://github.com/fedimint/fedimint-sdk/pull/559)

**Author:** `@MrImmortal09`

**What was done this week:** A draft proposes shipping a default binding and a full-feature binding from the same tag and version, so apps can opt into optional modules without building the SDK themselves. The Rust crate would keep a single package.

**Current status:** Draft and open.

### React Native docs fixture: ws dependency

[PR #562](https://github.com/fedimint/fedimint-sdk/pull/562)

**Author:** `@dependabot[bot]` · **Reviewers:** `@fedimint-tau` · **Approved by (recorded approvals):** `@fedimint-tau`

**What was done this week:** Dependabot proposed `ws` 7.5.14 and received a recorded approval.

**Current status:** Open with auto-merge enabled; no merge was recorded.

### React Native docs fixture: Terser dependency

[PR #564](https://github.com/fedimint/fedimint-sdk/pull/564)

**Author:** `@dependabot[bot]` · **Reviewers:** `@fedimint-tau` · **Approved by (recorded approvals):** `@fedimint-tau`

**What was done this week:** Dependabot proposed Terser 5.51.4 and received a recorded approval.

**Current status:** Open with auto-merge enabled; no merge was recorded.

### React Native docs fixture: cross-spawn dependency

[PR #565](https://github.com/fedimint/fedimint-sdk/pull/565)

**Author:** `@dependabot[bot]` · **Reviewers:** `@fedimint-tau` · **Approved by (recorded approvals):** `@fedimint-tau`

**What was done this week:** Dependabot proposed `cross-spawn` 7.1.2 and received a recorded approval.

**Current status:** Open with auto-merge enabled; no merge was recorded.

### Invite codes on outgoing mintv2 notes

[issue #566](https://github.com/fedimint/fedimint-sdk/issues/566)

**What was done this week:** A new issue reports that SDK-sent mintv2 notes omit the federation invite. A [follow-up explicitly asked for verification](https://github.com/fedimint/fedimint-sdk/issues/566#issuecomment-7404392253) before proceeding.

**Current status:** Open; the report has not been confirmed in the observed discussion.

**Next:** Verify the reported send behavior before deciding whether to change token generation.

## abandoned — no further work planned

None.

## unimportant — activity but not meaningful

### Ecash receive robustness

[issue #553](https://github.com/fedimint/fedimint-sdk/issues/553)

**What was done this week:** A contributor volunteered to look into the report; no fix or substantive diagnosis was recorded in the window.

**Current status:** Open. This category describes the week’s activity, not the severity of the report.

### Lightning v2 client robustness

[issue #554](https://github.com/fedimint/fedimint-sdk/issues/554)

**What was done this week:** A contributor volunteered to look into the report; no fix or substantive diagnosis was recorded in the window.

**Current status:** Open. This category describes the week’s activity, not the severity of the report.
