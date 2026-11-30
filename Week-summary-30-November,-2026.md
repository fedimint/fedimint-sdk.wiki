# Week summary: 30 November, 2026

- **Repository:** [fedimint/fedimint-sdk](https://github.com/fedimint/fedimint-sdk)
- **Activity window (UTC):** 2026-11-22T23:00:28Z (inclusive) to 2026-11-30T15:00:28Z (exclusive)
- **Lookback:** 184 hours (7 days plus 16 hours); overlap with prior reports is intentional.
- **Generated (UTC):** 2026-11-30T15:06:30Z
- **Current status checked (UTC):** 2026-11-30T15:03:45Z

**Coverage:** Two all-state searches for issues and pull requests updated since the start of the window returned 4 issues and 31 PRs. Neither reached its 150-item cap. All 35 candidates were inspected and had timestamped in-window activity; none were skipped. No collection failures or budget stops occurred.

The report uses current item details, paginated timelines (including discussion and submitted reviews), and the inline review thread on PR #544. Older records mentioned for context were not separately searched or counted. Search indexing delays, references to older items that were not recently updated, deleted or inaccessible activity, and unavailable edit or push history can leave gaps. Recorded approvals describe submitted reviews, not approval of the current head or merge readiness.

## Overview

Android developers gained a single-architecture build option, and the iOS example's simulator build fix landed. The React Native and Expo redesigns and the new web example remain open. On the wallet side, contributors proposed Lightning Address payments and safer federation removal. Two new issues report that untrusted ecash notes and gateway fees can disrupt a client; neither has a merged fix in this report.

## done — completed

### Legacy quinn-proto updates
[#346](https://github.com/fedimint/fedimint-sdk/pull/346) and [#363](https://github.com/fedimint/fedimint-sdk/pull/363) — **Author (both PRs):** @dependabot[bot]; **Reviewers (both PRs):** @fedimint-tau.

**What was done this week:** Both legacy UniFFI lockfile proposals were reviewed and closed. The [review](https://github.com/fedimint/fedimint-sdk/pull/346#pullrequestreview-6041783550) found that the old crate and lockfile had been removed and the successor SDK lockfile already included quinn-proto 0.11.17.

**Current status:** No unique dependency update remains to port from these closed PRs.

### Legacy rand updates
[#347](https://github.com/fedimint/fedimint-sdk/pull/347) and [#362](https://github.com/fedimint/fedimint-sdk/pull/362) — **Author (both PRs):** @dependabot[bot]; **Reviewers (both PRs):** @fedimint-tau.

**What was done this week:** Both legacy UniFFI lockfile proposals were reviewed and closed. The [review](https://github.com/fedimint/fedimint-sdk/pull/347#pullrequestreview-6041784384) found that the old crate and lockfile had been removed and the successor SDK lockfile already included rand 0.8.8.

**Current status:** No unique dependency update remains to port from these closed PRs.

### Legacy serde_with updates
[#348](https://github.com/fedimint/fedimint-sdk/pull/348) and [#364](https://github.com/fedimint/fedimint-sdk/pull/364) — **Author (both PRs):** @dependabot[bot]; **Reviewers (both PRs):** @fedimint-tau.

**What was done this week:** Both legacy UniFFI lockfile proposals were reviewed and closed. The [review](https://github.com/fedimint/fedimint-sdk/pull/348#pullrequestreview-6041785289) found that the old crate and lockfile had been removed and the successor SDK lockfile already included serde_with 3.22.0.

**Current status:** No unique dependency update remains to port from these closed PRs.

### Vite patch dependency update
[#486](https://github.com/fedimint/fedimint-sdk/pull/486) — **Author:** @dependabot[bot]; **Reviewers:** @fedimint-tau; **Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** The [updated dependency review](https://github.com/fedimint/fedimint-sdk/pull/486#pullrequestreview-6041822643) assessed the Rollup lockfile changes; Vite 7.3.6 → 7.3.7 was approved and merged.

**Current status:** Merged.

### rustls patch dependency update
[#510](https://github.com/fedimint/fedimint-sdk/pull/510) — **Author:** @dependabot[bot]; **Reviewers:** @fedimint-tau; **Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** The [review](https://github.com/fedimint/fedimint-sdk/pull/510#pullrequestreview-6041776724) found no SDK compatibility blocker for the rustls 0.23.43 → 0.23.46 lockfile update; the PR was approved and merged.

**Current status:** Merged.

### Faster Android single-ABI local builds
[PR #524](https://github.com/fedimint/fedimint-sdk/pull/524) · **Author:** @Ayush4958 · **Reviewers:** @fedimint-tau, @dpc · **Approved by (recorded approvals):** @dpc

**What was done this week:** Merged per-ABI Android JNI Nix targets and an opt-in `ANDROID_TARGETS=arm64` selector for faster local builds, while keeping shared CI artifacts on the full ABI set.

**Current status:** Merged.

### Repair the iOS demo build
[PR #545](https://github.com/fedimint/fedimint-sdk/pull/545) · **Author:** @Ayush4958 · **Reviewers:** @fedimint-tau, @MrImmortal09 · **Approved by (recorded approvals):** @MrImmortal09

**What was done this week:** Merged the iOS demo source-directory fix and a pinned, checksum-verified XcodeGen installation to address simulator build failures.

**Current status:** Merged.

### Remove unused Expo dependency
[PR #548](https://github.com/fedimint/fedimint-sdk/pull/548) · **Author:** @fedimint-tau · **Reviewers:** @dpc · **Approved by (recorded approvals):** @dpc

**What was done this week:** Following the discussion in [PR #479](https://github.com/fedimint/fedimint-sdk/pull/479), removed the unused `dotenv-expand` dependency from the Expo example without replacement; the lockfile also dropped its unused `dotenv` dependency.

**Current status:** Merged; the broader dependency-batch PR was left unchanged.

## updated — made progress

### Stale glob dependency update
[PR #227](https://github.com/fedimint/fedimint-sdk/pull/227) · **Author:** @dependabot[bot] · **Reviewers:** @fedimint-tau

**What was done this week:** A [review](https://github.com/fedimint/fedimint-sdk/pull/227#pullrequestreview-6041782703) found that the PR targets root manifests removed during the move to `js/`; the active lockfile already pins `glob` 10.5.0.

**Current status:** The PR remains open. The reviewer recommended closing it without a replacement.

### Compatible npm dependency subset
[#479](https://github.com/fedimint/fedimint-sdk/pull/479) — **Author:** @fedimint-tau; **Reviewers:** @fedimint-bot.

**What was done this week:** Discussion identified `dotenv-expand` as unused by the Expo example; a [separate removal PR](https://github.com/fedimint/fedimint-sdk/pull/479#issuecomment-7144346388) was opened as [#548](https://github.com/fedimint/fedimint-sdk/pull/548), with install, Expo configuration and Android bundle checks reported passing.

**Current status:** The broader dependency-subset PR remains open and was left unchanged; its earlier automated review requested human review of the full changeset.

### Documentation ownership
Issue [#494](https://github.com/fedimint/fedimint-sdk/issues/494) proposes a unified documentation site.

**What was done this week:** Contributors [discussed platform maintainers owning their documentation](https://github.com/fedimint/fedimint-sdk/issues/494#issuecomment-7169399915); Kotlin and iOS documentation were [taken up](https://github.com/fedimint/fedimint-sdk/issues/494#issuecomment-7170189929) and [accepted](https://github.com/fedimint/fedimint-sdk/issues/494#issuecomment-7212169290), respectively.

**Current status:** Open; implementation is tracked in [#495](https://github.com/fedimint/fedimint-sdk/pull/495).

### Web SDK Vite example
PR [#500](https://github.com/fedimint/fedimint-sdk/pull/500). **Author:** @MrImmortal09. **Reviewers:** @fedimint-tau.

**What was done this week:** The example was revised and reviewed; the [latest review](https://github.com/fedimint/fedimint-sdk/pull/500#pullrequestreview-6099068870) noted progress on deposit observation and quote handling but requested changes to request safety, wallet and federation selection, status handling, and setup instructions.

**Current status:** Open; changes requested.

### Isolate Android E2E test state
PR [#525](https://github.com/fedimint/fedimint-sdk/pull/525). **Author:** @Ayush4958. **Reviewers:** @MrImmortal09, @fedimint-tau.

**What was done this week:** The branch was updated and further review was requested; a [discussion comment](https://github.com/fedimint/fedimint-sdk/pull/525#issuecomment-7144088603) reported an approval verdict.

**Current status:** Open. An earlier [submitted review](https://github.com/fedimint/fedimint-sdk/pull/525#pullrequestreview-5943141752) identified installer-lock recovery concerns; the retained evidence does not establish whether the updated branch resolves them.

### React Native unified demo redesign
PR [#535](https://github.com/fedimint/fedimint-sdk/pull/535). **Author:** @Yunusabdul38. **Reviewers:** @fedimint-tau.

**What was done this week:** The author [restored wallet replacement](https://github.com/fedimint/fedimint-sdk/pull/535#issuecomment-7192886057) after review. A [later review](https://github.com/fedimint/fedimint-sdk/pull/535#pullrequestreview-6098958644) requested changes to backup recovery and activity handling; [discussion continued](https://github.com/fedimint/fedimint-sdk/pull/535#issuecomment-7242412769) on supported backup lengths.

**Current status:** Open, with changes requested.

### Grouped npm dependency upgrades
[#539](https://github.com/fedimint/fedimint-sdk/pull/539), [#549](https://github.com/fedimint/fedimint-sdk/pull/549) and [#551](https://github.com/fedimint/fedimint-sdk/pull/551) — **Author (all three):** @dependabot[bot]; **Reviewers (all three):** @fedimint-tau.

**What was done this week:** Dependabot closed the earlier batches and opened successive grouped updates. Reviews of [#549](https://github.com/fedimint/fedimint-sdk/pull/549#pullrequestreview-6048877070) and [#551](https://github.com/fedimint/fedimint-sdk/pull/551#pullrequestreview-6087510784) recommended splitting the changes to address compatibility mismatches.

**Current status:** #539 and #549 are closed unmerged; #551 remains open, with compatibility issues identified in review.

**Next:** Split or coordinate the updates and address the reported incompatibilities.

### Federation hints in ecash notes
[#542](https://github.com/fedimint/fedimint-sdk/pull/542) — **Author:** @kc-xyz; **Reviewers:** @fedimint-tau.

**What was done this week:** Following [discussion](https://github.com/fedimint/fedimint-sdk/pull/542#issuecomment-7169210817), documentation was [updated](https://github.com/fedimint/fedimint-sdk/pull/542#issuecomment-7169782259) to describe federation IDs and invites as independent, unverified hints, and to warn that an invite may contain an API secret.

**Current status:** Open; a subsequent discussion comment expressed approval, but it was not a submitted GitHub approval review.

### Explicit wallet mnemonic initialization
[#543](https://github.com/fedimint/fedimint-sdk/pull/543) — **Author:** @HarshPopat23; **Reviewers:** @MrImmortal09, @fedimint-tau.

**What was done this week:** The implementation was revised to allow seedless sessions for discovery and preview, with explicit mnemonic setup for wallet operations; the author also updated examples and documentation in response to review. [Review feedback](https://github.com/fedimint/fedimint-sdk/pull/543#pullrequestreview-6090450938) requested changes, and a [later discussion review](https://github.com/fedimint/fedimint-sdk/pull/543#issuecomment-7224411402) identified a reset failure handling issue.

**Current status:** Open, with outstanding review feedback.

**Next:** Address the identified restore and reset issues and continue review.

### GitHub Actions dependency updates
[PR #546](https://github.com/fedimint/fedimint-sdk/pull/546) · **Author:** @dependabot[bot] · **Reviewers:** @fedimint-tau

**What was done this week:** A [review](https://github.com/fedimint/fedimint-sdk/pull/546#pullrequestreview-6041847317) corrected the assessment of `setup-gradle` caching and recommended `cache-provider: basic` to preserve the existing provider. A locally checked variant has not been published.

**Current status:** Open; device and React Native iOS jobs were skipped, leaving runner compatibility unverified.

**Next:** An SDK maintainer was [asked to confirm](https://github.com/fedimint/fedimint-sdk/pull/546#issuecomment-7135859916) runner and Node 24 compatibility across eligible Apple Silicon runners and any additional Linux x64 slots.

### Expo unified demo redesign
PR [#547](https://github.com/fedimint/fedimint-sdk/pull/547). **Author:** @Yunusabdul38.

**What was done this week:** The Expo example redesign was proposed and [review discussion](https://github.com/fedimint/fedimint-sdk/pull/547#issuecomment-7144376268) considered recovery after a stored wallet fails to open. The author [preferred not to delete a potentially needed wallet](https://github.com/fedimint/fedimint-sdk/pull/547#issuecomment-7167288416).

**Current status:** Open.

### Multisig facade on the stability pool
PR [#550](https://github.com/fedimint/fedimint-sdk/pull/550). **Author:** @maan2003.

**What was done this week:** A proposal to run the multisig facade on the stability pool was opened; [discussion](https://github.com/fedimint/fedimint-sdk/pull/550#issuecomment-7167294785) covered feature flags and release builds, with [agreement on the approach](https://github.com/fedimint/fedimint-sdk/pull/550#issuecomment-7167745361).

**Current status:** Open.

### Protect federation state when forgetting a closed client
Issue [#552](https://github.com/fedimint/fedimint-sdk/issues/552) and PR [#555](https://github.com/fedimint/fedimint-sdk/pull/555). **Author (PR #555):** @Ayush4958.

**What was done this week:** A report identified a potential bypass of balance and pending-operation safeguards when a client is already quiesced. The PR proposes checking stored client state; [review discussion](https://github.com/fedimint/fedimint-sdk/pull/555#issuecomment-7243209861) requested changes to avoid trapping federations with unreadable recovery records.

**Current status:** Issue and PR remain open.

### Bound untrusted ecash receive inputs
Issue [#553](https://github.com/fedimint/fedimint-sdk/issues/553).

**What was done this week:** A report described a potential denial of service from processing untrusted ecash amounts while holding a client lock, which can also impede shutdown.

**Current status:** Open.

### Validate Lightning gateway fee limits
Issue [#554](https://github.com/fedimint/fedimint-sdk/issues/554).

**What was done this week:** A report identified a potential client abort when gateway-provided Lightning fees exceed the upstream limit.

**Current status:** Open.

### LNURL-pay and Lightning Address payments
PR [#556](https://github.com/fedimint/fedimint-sdk/pull/556). **Author:** @maan2003. **Reviewers:** @fedimint-tau.

**What was done this week:** The payment feature was proposed and [reviewed](https://github.com/fedimint/fedimint-sdk/pull/556#pullrequestreview-6111829825). The reviewer called for stronger checks on payment destinations and changes to the wallet-facing API.

**Current status:** Open, with changes requested.

## abandoned — no further work planned

### Older transaction-list typing change
[#176](https://github.com/fedimint/fedimint-sdk/pull/176) — **Author:** @Harshdev098.

**What was done this week:** The PR was [closed as no longer needed](https://github.com/fedimint/fedimint-sdk/pull/176#issuecomment-7192119230) because the project had changed substantially.

**Current status:** Closed without merging; no further work on this proposal was identified.

## unimportant — activity but not meaningful

### Old automated release PR
[#218](https://github.com/fedimint/fedimint-sdk/pull/218) — **Author:** @github-actions[bot].

**What was done this week:** The old automated version-packages PR was closed without a recorded explanation.

**Current status:** Closed without merging.

### happy-dom dependency rebase
[#505](https://github.com/fedimint/fedimint-sdk/pull/505) — **Author:** @dependabot[bot]; **Reviewers:** @fedimint-tau; **Approved by (recorded approvals):** @fedimint-tau.

**What was done this week:** A rebase was requested.

**Current status:** Open.

### Cross-platform SDK end-to-end suite
[PR #522](https://github.com/fedimint/fedimint-sdk/pull/522) · **Author:** @MrImmortal09

**What was done this week:** The inactive draft for a shared device-level SDK test suite was [closed during triage](https://github.com/fedimint/fedimint-sdk/pull/522#issuecomment-7166220720).

**Current status:** Closed without merging; the triage comment invites reopening when ready for review.

### Nix test-shell cache recovery
[PR #544](https://github.com/fedimint/fedimint-sdk/pull/544) · **Author:** @MrImmortal09 · **Reviewers:** @MrImmortal09, @fedimint-tau · **Approved by (recorded approvals):** @fedimint-tau

**What was done this week:** After the PR had merged, a [reply](https://github.com/fedimint/fedimint-sdk/pull/544#discussion_r4686166189) noted that the questioned configuration increases cache TTL.

**Current status:** The Cachix test-shell recovery change merged before this reporting window.
