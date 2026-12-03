# The XRPL Amendment Lifecycle: from idea to activation

**Date:** 2026-12-03
**Status:** Internal reference. The repository is public; this document is not part of the published series and is not listed in the README.
**Audience:** whoever needs the whole chain in one place — authors, reviewers, operators, and anyone assessing what evidence exists at which step
**Scope:** the path an amendment takes from an idea to a rule that every account inherits, as it is *documented* today, with a note on what each step produces and what it does not
**Machine-readable twin:** `XRPL-amendment-lifecycle.json`

---

## Why this exists

Every part of this chain is documented somewhere. No document contains the whole chain.

`xrpl.org/resources/contribute-code` gives six steps for code, but starts after the idea and stops at the vote. `rippled/RELEASING.md` gives branch mechanics in exacting detail, but explicitly does not define version naming and says nothing about evidence. The XLS contributing guide gives the specification's lifecycle, which is partly inverted: an Amendment XLS cannot reach `Final` until the implementation is merged. `xrpl.org/docs/concepts/networks-and-servers/amendments` gives the voting rules, and `known-amendments` gives the status of each one.

Read separately, each is fine. Read together, they describe a process with ten handovers and no single artefact at any of them.

That matters because the question the rest of this series asks — how much assurance should the process provide, and to whom — can only be answered step by step. This document is the map. It is descriptive: it records what exists and cites it. Where a claim is inference rather than documentation, it says so.

---

## The chain in one picture

```
 IDEATION          XRPL-Standards Discussion  ──►  Draft XLS  ──►  Candidate / Final XLS
 (anyone)          (required before coding)         (editors)        (after code merges)

 IMPLEMENTATION    fork/branch ──► PR to develop ──► 2 approvals ──► merge ──► devnet
 (anyone)                                                            (maintainers)

 RELEASE           betas on develop ──► rc1 + branches ──► freeze ──► rcN ──► final
 (maintainers)                                                          (tag, merge back)

 ADOPTION          operator installs / upgrades  ──►  amended code present but inert
 (operators)

 VOTING            validator signals ──► >80% of trusted, 2 weeks ──► majority
 (validators)

 ACTIVATION        EnableAmendment ──► rules change for every account ──► retirement
 (protocol)                                                              (after 2 years)
```

Three things about that picture are worth stating plainly, because the documentation does not:

1. **The adoption step is enforced by the protocol, not by process.** A server without the code for an enabled amendment is *amendment blocked* and stops participating in consensus. The upgrade is therefore the operative decision; the vote confirms it. ([amendments](https://xrpl.org/docs/concepts/networks-and-servers/amendments))
2. **The vote is not the first gate and not the last.** It is the only gate where evidence is expected, and no evidence pack is required at it.
3. **Nothing in the chain requires a threat model, an adversarial test, or an independent review.** Not the XLS process, not the code contribution guide, not the review rules, not the release process, not the voting rules.

---

## Phase 0 — Ideation

**What happens.** Someone has an idea for a protocol change, or finds a defect that needs one.

**Who.** Anyone. In practice: Ripple engineers, XRPL Foundation staff, ecosystem developers, and independent researchers. Funding routes exist separately ([XRPL Grants](https://xrplgrants.org/), [developer funding](https://xrpl.org/community/developer-funding)).

**Documented requirement.** Before writing code, open a discussion in [XRPLF/XRPL-Standards discussions](https://github.com/XRPLF/XRPL-Standards/discussions). The contribution guide is explicit: "Before committing to development, you must start a discussion … This provides the community a chance to discuss and provide feedback about your change." ([contribute-code](https://xrpl.org/resources/contribute-code))

**Artefact produced.** A discussion thread, titled with its maturity (`Idea` or `Proposal`) per the XLS contributing guide.

**What is absent.** No intake criteria: nothing states what a proposal must contain to be worth discussing, no security pre-screen, no register of who is working on what. Bug reports arrive by a separate route (bug bounty, below) and are not linked to the discussion they will eventually require.

---

## Phase 1 — Proposal and Draft XLS

**What happens.** The discussion converges; a specification is written and merged as a Draft.

**Who.** The author writes it. XLS Editors review for completeness, formatting and clarity, assign an XLS number, and merge.

**The lifecycle**, per [XLS-0001](https://github.com/XRPLF/XRPL-Standards/blob/master/XLS-0001-xls-process/README.md) and the [XLS contributing guide](https://github.com/XRPLF/XRPL-Standards/blob/master/CONTRIBUTING.md):

| Status | Meaning |
|---|---|
| (discussion) | Not yet tracked; `Idea` or `Proposal` in the title |
| `Draft` | The first formally tracked stage. Number assigned by editors at PR merge |
| `Final` | Stable. Only errata and non-normative clarifications may be added |
| `Living` | Expected to evolve; XLS-1 itself is `Living` |
| `Stagnant` | A Draft with no activity for at least six months |
| `Deprecated` | A Final no longer recommended |
| `Withdrawn` | Removed by its author |

**The inversion worth flagging.** "For **Amendment** and **System** XLSes, an XLS cannot be `Final` until the corresponding implementation (for example, in `rippled`) has been merged." The specification is therefore canonical only after the code exists — which means a reader who wants the normative description of a change before it is built is reading a `Draft`, and the process intends it that way.

**Artefact produced.** A numbered XLS in the standards repository, with preamble and required sections, checked against templates and a validator.

**What is absent.** No required security section beyond format. XLS-1 §4.3 specifies the sections a draft must contain; the contribution guide's checks are completeness, formatting and clarity. Nothing in the editors' remit is a threat model, and no XLS-0056-style gap analysis is a precondition for `Draft`.

---

## Phase 2 — Does it need an amendment?

**What happens.** The author decides whether the change affects transaction processing, and therefore needs an amendment.

**Documented test** ([contribute-code](https://xrpl.org/resources/contribute-code)): a change needs an amendment if it

- modifies ledger rules, resulting in different outcomes;
- adds or removes transactions;
- affects consensus.

Bug fixes do not require an XLS, but may still require an amendment.

**Artefact produced.** A classification decision. It is recorded in the code, not in a document: the amendment is added to `Feature.cpp` with `Supported = no` until development completes, and it appears in `Feature.h` with an incremented `numFeatures`.

**What is absent.** The classification is self-assessed, unrecorded outside the code, and unreviewed by anyone with a security remit. There is no published list of "changes that were considered and did not need an amendment".

---

## Phase 3 — Design considerations

**What happens.** Before writing code, the author works through ten documented questions.

They are mechanical and they are good ones: does the change affect transaction processing, ledger entries, the binary format or ledger hash, the consensus set; what invariants hold; how much computation and data space it consumes, and therefore what the transaction cost should be; whether funds move and Deposit Authorization applies; whether the transaction should be disallowed inside a [Batch](https://xrpl.org/docs/concepts/transactions/batch-transactions) or excluded from [permission delegation](https://xrpl.org/docs/concepts/accounts/permission-delegation).

**Artefact produced.** Answers. The guide says "work through these questions"; it does not say write them down, publish them, or have anyone review them.

**What is absent.** All ten questions are about mechanism. None asks who the adversary is, what the attack surface is, what could go wrong at scale, what the failure mode is, or how the change interacts with amendments already pending. The invariants question is the closest thing to a safety requirement, and it produces a design input rather than a testable obligation.

---

## Phase 4 — Implementation

**What happens.** Code is written against the specification and proposed as a pull request.

**Documented path** ([contribute-code](https://xrpl.org/resources/contribute-code), [rippled CONTRIBUTING](https://github.com/XRPLF/rippled/blob/develop/CONTRIBUTING.md)):

1. Fork, or branch in the main repo if you have write access.
2. Run unit and integration tests; standalone mode or a private network for larger changes.
3. Open a **draft** pull request early, then a real one based on `develop` (or the `staging/X.Y.x` line for a fix to a released line).
4. Obtain **approvals from at least two reviewers**; maintainers may require more if the existing approvals look thin.
5. Squash-merge, to keep `develop` linear.

**Rules that are enforced in the repository:** the tip of every branch must be signed; CI configuration is selected by pull-request labels; `AGENTS.md` carries build, test and lint commands for AI coding agents; the licence is ISC.

**What is absent.** No security reviewer is required, and no role exists to be one. "Two approvals" is a count, not a qualification: it does not require that either reviewer be independent of the author's team, and it does not require that either read the code with an adversarial brief. XLS-0056 is the case where two approvals, a self-merge and a `COMMENTED` review coexisted on a consensus-critical change.

There is also no required test artefact. Tests must exist and must pass; nothing specifies an adversarial or negative-test matrix, and nothing records which attacks were tried and failed.

---

## Phase 5 — Merge and devnet

**What happens.** Approved code merges to `develop`. For an amendment, two things lock at that point: `Supported` becomes `yes`, and `DefaultVote` is fixed. If problems are found later, the documented remedy is to start again with a new pull request, which may change the default vote.

Testing continues on Devnet, which carries experimental amendments and resets periodically — a reset is announced in advance, and exists to stop a stalled or forked Devnet carrying into production thinking.

**Artefact produced.** A merged commit, a locked default vote, and a devnet build.

**What is absent.** No published test report. Devnet exercises the change; it does not produce a record of what was exercised, by whom, with what result. The [test pre-release transaction types](https://xrpl.org/docs/tutorials/advanced-developer-topics/protocol-development/testing-devnet-features) tutorial tells a developer how to try features; nothing tells the community what happened when they did.

---

## Phase 6 — Release

This is the phase with the most process and the least assurance. `rippled/RELEASING.md` is precise about branching and silent about evidence.

**Branches** ([RELEASING.md](https://github.com/XRPLF/rippled/blob/develop/RELEASING.md)):

| Branch | Purpose |
|---|---|
| `develop` | Unreleased features. Betas and the first RC of a major-minor release are tagged here |
| `staging/X.Y.x` | Where fixes for the line are developed and RCs prepared |
| `release/X.Y.x` | The last public RC or release of the line |

**Sequence:** betas tagged on `develop` → `X.Y.0-rc1` tagged on `develop` → `staging/X.Y.x` and `release/X.Y.x` created from that commit → QE process begins → code freeze (no new features; critical stabilisation only) → `rcN` on staging, fast-forwarded to release → final tagged on `release/X.Y.x` → merged back into `develop` with a real merge commit.

**Stated principles:** branches only move forward; releases are merged back, never cherry-picked or rebased onto `develop`; cherry-picks run one way, `develop` → staging, for emergency fixes after freeze; **security fixes are prepared privately and published with the release that contains them**, so vulnerabilities are not disclosed prematurely.

Other documented constraints: a freeze on large changes starts two weeks before `rc1`; RCs containing unpublished security fixes are not published and do not touch the public branches; after the merge back, `git log develop..<tag>` must be empty.

**What the release produces, and what it does not:**

- A signed tag and a GitHub release object. **Zero binary assets.** 3.4.1, 3.4.0 and 3.3.0 all carry no assets (GitHub API, re-checked 2026-12-02) — so nothing downloadable from the repository is verifiable as the build.
- Packages from Ripple's Artifactory (`repos.ripple.com`, both deb and rpm lines), plus container images and source builds. Automatic updates are documented as an option ([installation](https://xrpl.org/docs/infrastructure/installation)).
- A release blog post. These are the closest thing to a per-release statement and they are announcements, not evidence: 3.4.1's own post describes it as an emergency release.

**What is absent.** No SBOM, no build provenance beyond a signed tag, no attestation, no test summary, and no statement of what amendments the release contains beyond prose in a blog post. The `known-amendments` page is the only structured list, and it is ordered by amendment rather than by release.

---

## Phase 7 — Operator adoption

**What happens.** Operators install or upgrade. This is the step the protocol enforces hardest.

**Documented path.** Precompiled binaries for RHEL and Ubuntu, source builds for Linux/macOS/Windows, automatic updates on Linux, and a migration path from the `rippled` package to `xrpld`, the rename introduced in 3.2.0.

**The enforcement** ([amendments](https://xrpl.org/docs/concepts/networks-and-servers/amendments)):

> When an amendment is enabled, servers running earlier versions of `xrpld` without the amendment's source code no longer understand the rules of the network. Rather than guess and misinterpret ledger data, these servers become **amendment blocked** and can't: determine the validity of a ledger; submit or process transactions; participate in the consensus process; or vote on future amendments.

And the sentence that makes the upgrade the operative decision: "**The voting configuration of an `xrpld` server has no impact on it becoming amendment blocked.** … blockages are based solely on having the code to understand rule changes."

An amendment-blocked server is unblocked by upgrading.

**Observed behaviour, 2026-12-03** ([XRPScan validator registry](https://xrpscan.com/validators)): of 207 registered validators, 172 ran 3.4.1, 22 ran 3.5.0-RC.6, 3 ran a 3.5.0 beta, 2 ran RC.7, and 4 ran unidentified builds. All **35** validators on the UNL ran 3.4.1.

**What is absent.** No notice that a state change is due, no per-amendment artefact at the moment of adoption, and no requirement that an operator know what is in the build before installing it. Automatic updates make that literal.

---

## Phase 8 — Voting

**What happens.** Validators signal support for each amendment they hold code for.

**Documented mechanics** ([amendments](https://xrpl.org/docs/concepts/networks-and-servers/amendments)):

- Each `xrpld` build is compiled with a list of known amendments and their implementations. Operators configure votes; if they do not, the server uses the `DefaultVote` defined in source, which can change between releases.
- Configuration lives in the `[amendments]` or `[features]` stanzas. Servers that only submit transactions or serve API requests need neither.
- Votes are sent in validation messages on **ledger -1** and interpreted on the **flag ledger**. `tfGotMajority` marks more than 80% support; `tfLostMajority` marks a fall to 80% or below.
- Only validators vote, and only votes from **trusted** validators count. Individual servers cannot enable or disable an amendment for the network.
- An amendment needs **more than 80% of trusted validators held for two weeks**. If support drops below 80% it is temporarily rejected and the two weeks restart; it may gain and lose a majority any number of times.
- Removing an amendment's source code without enabling it **vetoes** it.

**Artefact produced.** A vote, a percentage, and a projected activation date on [known amendments](https://xrpl.org/resources/known-amendments) — statuses read today as `Open for Voting: 31.43%` and `Expected: 2026-09-29`.

**What is absent.** Everything the vote is supposed to be informed by. The operator is given a specification, source code and a default vote. There is no compelled evidence, no structured summary, no statement of unresolved concerns, and no record of who reviewed what.

---

## Phase 9 — Activation, and after

**What happens.** On reaching the threshold, an `EnableAmendment` pseudo-transaction is applied and the new rules take effect from that ledger index. Every account, issuer and holder is bound by them. Servers without the code become amendment blocked from that point.

**Retirement.** After an amendment has been enabled on Mainnet for two years it can be retired under [XLS-11](https://github.com/XRPLF/XRPL-Standards/blob/master/XLS-0011-retiring-amendments/README.md): the pre-amendment code is removed, the amendment becomes unconditional, and the ledger keeps only a record that it existed. After retirement, historical ledgers built with pre-amendment code can no longer be replayed accurately.

**Post-incident.** Vulnerability disclosure reports are published on the blog, and the bug bounty and attackathon programmes exist: the [XRPL bug bounty](https://xrpl.org/blog/2020/rippled-1.5.0#bug-bounties-and-responsible-disclosures), and an [Immunefi attackathon](https://immunefi.com/audit-competition/xrpl-ripple-attackathon/information/) with a $200,000 pool for the Lending Protocol, announced for 27 October – 29 November 2026.

**What is absent.** No rollback path. The remedy for a bad activation is another amendment, which is itself irreversible. And no post-activation review is required of the thing that was activated — only of defects that are later found.

---

## Two worked examples, because the documented process is not what actually ran

### The near-miss: Batch, September–October 2026

Batch reached majority and was scheduled to activate on 2026-09-29. A finding first rated *low* in the Sherlock attackathon was re-verified as incomplete; a reviewer then found that the accepted wrapper set depended on which fields each version defined, which created a cross-version consensus halt. Severity was raised to blocker on 2026-09-22, and the decision was taken to pull votes.

What followed is the emergency process that no document describes:

| Date | Action |
|---|---|
| Sep 18 | Fix confirmed incomplete; public PR #8248 opened |
| Sep 21 | Downstream SDK and indexer impact assessed |
| Sep 22 | Consensus risk identified; severity raised to blocker; decision to pull BatchV1_1 votes |
| Sep 23–24 | Ripple and Vet withdraw votes; activation clock resets; fix reviewed by three named engineers and merged into 3.4.1-rc3 |
| Sep 25 | 3.4.1 released; `fixBatchV1_2` and BatchV1_1 both enter their two-week period, roughly 30 minutes apart |
| Oct 9 | Both activate; disclosure report published |

The disclosure also records the coordination: "The fix and voting strategy was discussed with members of the XRPL Foundation, `xrpld` maintainers, and the UNL before the approach was adopted."

So the vote worked as a brake. It worked because a defect was found, and because the operators who held the votes were reachable and agreed. It did not work because any step required them to be shown evidence.

### The emergency release: 3.4.1

The same release carried a second fix, for an integer overflow in the payment engine that could mint XRP from nothing, reported through the bug bounty on 2026-09-22 and rated critical. Both fixes shipped in 3.4.1.

Two details matter for anyone reading the release history:

- The disclosure dates 3.4.1 to **2026-09-25**; the GitHub release object is dated **2026-10-10**; the tag list carries `3.5.0-custom-7` and `supported_audit_aug26` alongside ordinary version tags. There is no single authoritative timeline for a release, and custom builds are tagged in the same namespace as releases.
- The disclosure for a fix released on 25 September was published on 9 October, after activation. That is the documented policy working as intended ("security fixes are prepared privately and published with the release that contains them"), and it means the public record of why a release mattered arrives after the network has already taken it.

---

## What the chain does not contain

| # | Absent | Where it would attach | Consequence |
|---|---|---|---|
| 1 | A single end-to-end document | — | Ten handovers, no one place that says what each must produce |
| 2 | A threat model requirement | Phase 1 or 3 | The design questions are mechanical; no adversary is ever named |
| 3 | A security reviewer role | Phase 4 | Two approvals is a count, not a qualification |
| 4 | An adversarial test matrix | Phase 4 | Tests must pass; nothing records what was attacked |
| 5 | A test report | Phase 5 | Devnet is used, not evidenced |
| 6 | Build provenance and an SBOM | Phase 6 | Signed tag, zero assets, packages from a private registry |
| 7 | Notice to operators | Phase 7 | Adoption happens without a per-amendment artefact |
| 8 | An evidence pack at the vote | Phase 8 | The decision that binds every account is made on source code |
| 9 | Rollback | Phase 9 | The remedy is another irreversible amendment |
| 10 | A post-activation review | Phase 9 | Only defects found later get examined |

The series' own gate proposal (v3.2, eight gates) maps onto this chain as follows: Gate 0 specification, Gate 1 threat model and invariants, Gate 2 review with separation of duties, Gate 3 adversarial testing, Gate 4 testnet validation, Gate 7 release integrity, Gate 5 the evidence pack, Gate 6 activation evidence and monitoring. Every gate in that list is a phase of this chain, which is the point: the proposal does not add stages, it adds an artefact to stages that already exist.

---

## Vocabularies, thresholds and numbers

**Amendment states seen in the wild:** `Open for Voting: <pct>`, `Expected: <date>`, enabled, vetoed, retired, and failed (removed without support).

**Thresholds:** more than 80% of trusted validators; two weeks continuous; reset on any drop to 80% or below; UNL membership determines whose votes count.

**Current cohort, 2026-12-03:** 207 registered validators; 35 on the UNL, all on 3.4.1; 27 outside the UNL on 3.5.0 pre-releases.

**Versions:** 3.3.0 (2026-08-06), 3.4.0 (2026-09-17), 3.4.1 (released 2026-09-25 per the disclosure; GitHub release object 2026-10-10). All carry zero assets.

---

## References

Primary, all read on 2026-12-03 unless stated.

**Process and specification**
- Contribute Code — <https://xrpl.org/resources/contribute-code>
- XLS contributing guide — <https://github.com/XRPLF/XRPL-Standards/blob/master/CONTRIBUTING.md>
- XLS-0001, the XLS process — <https://github.com/XRPLF/XRPL-Standards/blob/master/XLS-0001-xls-process/README.md>
- XLS-11, retiring amendments — <https://github.com/XRPLF/XRPL-Standards/blob/master/XLS-0011-retiring-amendments/README.md>
- XRPL-Standards discussions — <https://github.com/XRPLF/XRPL-Standards/discussions>

**Code and release**
- rippled CONTRIBUTING — <https://github.com/XRPLF/rippled/blob/develop/CONTRIBUTING.md>
- rippled RELEASING — <https://github.com/XRPLF/rippled/blob/develop/RELEASING.md>
- rippled SECURITY — <https://github.com/XRPLF/rippled/blob/develop/SECURITY.md>
- rippled releases (GitHub API, assets and dates) — <https://github.com/XRPLF/rippled/releases>
- Release 3.4.1 announcement — <https://xrpl.org/blog/2026/xrpld-3.4.1>
- Release 3.4.0 announcement — <https://xrpl.org/blog/2026/xrpld-3.4.0>

**Amendments**
- Amendments, including amendment blocking — <https://xrpl.org/docs/concepts/networks-and-servers/amendments>
- Known amendments and status — <https://xrpl.org/resources/known-amendments>
- Amendments ledger entry — <https://xrpl.org/docs/references/protocol/ledger-data/ledger-entry-types/amendments>
- `feature` admin method — <https://xrpl.org/docs/references/http-websocket-apis/admin-api-methods/status-and-debugging-methods/feature>
- Test pre-release transaction types on Devnet — <https://xrpl.org/docs/tutorials/advanced-developer-topics/protocol-development/testing-devnet-features>

**Operations**
- Installation — <https://xrpl.org/docs/infrastructure/installation>
- Migrate from rippled to xrpld — <https://xrpl.org/docs/infrastructure/installation/migrate-to-xrpld>
- Run xrpld as a validator — <https://xrpl.org/docs/infrastructure/configuration/server-modes/run-xrpld-as-a-validator>
- Server modes — <https://xrpl.org/docs/concepts/networks-and-servers/xrpld-server-modes>
- XRPScan validator registry — <https://xrpscan.com/validators>

**Incident and assurance**
- Vulnerability disclosure: Batch inner transactions and XRP overflow, xrpld 3.4.1 — <https://xrpl.org/blog/2026/vulnerabilitydisclosurereport-bug-20261009>
- Vulnerability disclosure: Batch inner transaction execution, February 2026 — <https://xrpl.org/blog/2026/vulnerabilitydisclosurereport-bug-feb2026>
- Bug bounty and responsible disclosure — <https://xrpl.org/blog/2020/rippled-1.5.0#bug-bounties-and-responsible-disclosures>
- XRPL Lending Protocol attackathon (Immunefi) — <https://immunefi.com/audit-competition/xrpl-ripple-attackathon/information/>

**Site indexes used for discovery**
- <https://xrpl.org/llms.txt> — the documentation index, which is also the machine-readable map of the docs
- <https://xrpl.org/docs>
- <https://xrpl.org/develop>
