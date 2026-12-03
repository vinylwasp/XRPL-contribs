# XLS-0065 Single Asset Vault: Security SDLC Analysis

**Date:** 2026-12-02
**Author:** Chris Lethaby
**Subject:** Public review of the Single Asset Vault amendment's development and validation process, following the withdrawal of lending votes on 1 December 2026

**Updated:** 2026-12-03 — derivation direction (V10–V12), the Gate 0 artefact pack, and the executable-model recommendation.

## Executive summary

This document reviews the publicly visible development, review, testing and activation path for the Single Asset Vault amendment, XLS-0065, in the period running to the withdrawal of validator support on 1 December 2026. It is the second in a series; the first examined the Batch amendment (XLS-0056) after its February 2026 disclosure.

The two cases are not alike, and the difference is the finding. Batch had almost no visible security process. The vault had a great deal: a purpose-built third-party audit, a large bounty programme, an internal red team, independent community testing, on-ledger invariant checks, and a formal-verification programme that eventually found defects serious enough to stop the launch. What it lacked was **sequencing, enforcement and disclosure**. Every control ran against code that had already merged, and three of them produced findings that were fixed in later amendments rather than before the parent shipped.

The three are real, and derivation is a fourth axis. The specification did not merely arrive late; it was produced from the implementation. The synchronisation of 25 November 2026 states that `VaultCreate` and `VaultClawback` were "rewritten from code", and the invariant schedule merged on 14 September 2026 states that its invariants "are derived from `VaultInvariant.cpp`". An artefact derived from the thing it is meant to constrain cannot falsify it. The correction that is affordable is not proof-first development — the arithmetic and the ledger's constraints make that disproportionate — but definition-first: an authorisation matrix and a flag-semantics table, a property register carrying an explicit rounding-error term, and an executable reference model diffed against the implementation from the first pull request, gating the transition to `Supported::Yes` rather than the vote.

The parent amendment has never activated. Its four activated children (`fixCleanup3_1_3`, `3_2_0`, `3_3_0`, `3_4_0`) have, and two more fixes are outstanding: `fixCleanup3_5_0` as a draft specification and `fixCleanup3_6_0` as an open pull request. On 1 December 2026 the parent, `LendingProtocol` and `LendingProtocolV1_1` all lost their validator majorities at ledger close 108,697,601, voiding activation dates of 9 and 11 December.

This review does not claim the vault is unsafe, and it does not characterise the unpublished November 2026 findings. Its scope is what the public record shows about how a security-sensitive amendment was validated, and what that record implies for the amendment process.

## Scope and method

This review is based on public artefacts only:

- The XLS-0065 specification and its nested patch documents.
- The `rippled` implementation and fix pull requests.
- Release notes for 3.1.0 through 3.4.1.
- Vendor audit pages for the vault and lending engagements, including the diff-based re-audit.
- The Immunefi Attackathon programme pages (scope, impact taxonomy, information).
- The formal-verification work published by Common Prefix and RippleX.
- RippleX's own process account, published 24 June 2026.
- The XRPL Operations statement of 1 December 2026 and contemporaneous reporting.
- Live amendment status from the XRPScan amendments API.

Where the record is silent this document says "not publicly visible" rather than inferring absence. One limitation is structural and material: the defects found by formal verification in November 2026 have not been published. Their severity is unknown, and nothing here should be read as asserting it.

## Background: the vault and its security boundary

A Single Asset Vault aggregates one asset from many depositors and issues shares representing proportional ownership. The shares are a Multi-Purpose Token minted by a *pseudo-account* controlled by the vault, not by the depositor or the owner.

That design creates the trust boundary this analysis is concerned with. Everything of value depends on one arithmetic proposition: that the conversion between assets and shares is exact enough that no participant can extract value from the others. Four mechanisms sit on top of it:

1. **Share pricing.** Deposit converts assets to shares; withdrawal converts shares to assets. Rounding direction determines who absorbs the remainder.
2. **The pseudo-account.** It holds shares and assets on behalf of the vault, and is not a normal account: it cannot sign, and its authorisations are implicit.
3. **Issuer controls.** Clawback and freeze apply to the vault's asset, and must interact correctly with vault operations and with credentials and permissioned domains.
4. **Vault configuration.** `AssetsMaximum` caps the vault, and vault fields are set by the owner at creation and altered through `VaultSet`.

By the taxonomy in the companion governance document, this is a Class B amendment edging into Class A: it changes ledger state and accounting, and its failure modes are arithmetic and authorisation rather than memory safety.

## What the public record shows was done well

The vault received more independent scrutiny than any previous XRPL amendment, and the record should say so before criticising the sequencing.

### A dedicated third-party audit before merge

XRPL Foundation engaged Halborn to assess the vault implementation. The engagement ran from 17 February to 13 March 2025 and produced seven findings: two critical, one high, two medium, one low and one informational, all recorded as addressed. The two critical findings were the shape one would expect from a vault review — insufficient validation of deposit and withdrawal amounts, and failure to account for IOU transfer fees in vault accounting.

Source: [Halborn: Single Asset Vault assessment](https://www.halborn.com/audits/ripple/ripple---single-asset-vault---smart-contract-assessment-d39437)

### On-ledger invariants, written as code

Between June and October 2025 a dedicated change added vault invariants to the transaction pipeline: checks that run after each transaction and assert that vault accounting remains coherent. This is the right control for a class of defect that tests struggle to cover, because an invariant constrains every input rather than a chosen sample.

Source: [PR #5518: Add vault invariants](https://github.com/XRPLF/rippled/pull/5518)

### An adversarial programme with real engagement

The vault was in scope for the Immunefi Attackathon that ran from 27 October to 24 November 2025, alongside the lending protocol: 35,498 lines of C/C++ across 68 assets, ten impacts in scope, a $200,000 pool in RLUSD. When triage closed on 7 January 2026 the programme had received 455 submissions from 131 researchers, of which 94 were unique and valid — 15 critical, 19 high, 17 medium, 20 low — with 54 researchers paid.

Source: [Immunefi Attackathon: XRPL Lending Protocol](https://immunefi.com/audit-competition/xrpl-ripple-attackathon/information), [scope and impact taxonomy](https://immunefi.com/audit-competition/xrpl-ripple-attackathon/scope/)

### Formal verification, and a published method

Common Prefix modelled protocol components in Lean 4, beginning in February 2026 with an eight-week exploratory phase, and published its methodology in June 2026. That publication is unusually candid about scope: the work models the relevant `xrpld` components and bridges them to the implementation by FFI, rather than verifying the C++ itself. Naming that limit in public is a credit to the authors and a service to readers.

Source: [Common Prefix: Formal Verification of XRPL — Foundations and First Proofs](https://www.commonprefix.com/blog/formal-verification-of-xrpl-foundations-and-first-proofs)

### Independent community testing after release

XRPL Commons ran 257 test cases across ten categories, all passing, and Squid UNL ran validator testing. Both are recorded in RippleX's process account.

Source: [RippleX: The Road Toward Mainnet](https://dev.to/ripplexdev/the-road-toward-mainnet-a-security-first-approach-to-xrpl-lending-protocol-3bn6)

## What the fixes tell us

The most informative single artefact is the list of amendments needed after the vault shipped. Each is a small diff carrying a behavioural consequence; together they map the defect classes that the audit, the bounty and the tests did not catch before merge.

| Amendment | Shipped in | What it changes |
|---|---|---|
| `fixCleanup3_1_3` | 3.1.3, 8 May 2026 | Trust-line limit check for share-denominated withdrawals; zero-`Amount` clawback clamp |
| `fixCleanup3_2_0` | 3.2.0, 15 June 2026 | Deposit rounding; sole-shareholder waiver; exact full redemption; `lsfMPTCanTransfer` waiver on withdrawal; `ReferenceHolding`; invariant comparison scale |
| `fixCleanup3_3_0` | 3.3.0, 6 August 2026 | Deposit and withdrawal freeze checks |
| `fixCleanup3_4_0` | 3.4.0, 16 September 2026 | One unit of rounding slack in IOU invariants; `LossUnrealized` non-negative; `VaultSet` cap narrowed; burned shares truncated; `VaultWithdraw` credential and domain checks; refuses pseudo-account destinations and holders |
| `fixCleanup3_5_0` | draft | Withdrawal transfer fee; `AssetsMaximum` range checks; missing-holder clawback |
| `fixCleanup3_6_0` | open PR | Share conversions rounded in the vault's favour, computed with exact maths; stop setting `lsfMPTCanEscrow` on shares |

Source: [XLS-65 specification, Appendix B changelog](https://xls.xrpl.org/xls/XLS-0065-single-asset-vault.html)

Three things follow from that table, and none of them is a criticism of the auditors.

First, **the dominant defect class is rounding and accounting, not authentication**. The two critical findings in the audit were validation and fee accounting; the later fixes are rounding direction, precision, cap enforcement and invariant scale. A bounty with a fund-loss impact taxonomy has no natural home for a defect that shifts fractions of a unit between holders, which is why a programme with 131 researchers did not find one.

Second, **freeze and credential semantics arrived late**. `fixCleanup3_3_0` added freeze checks to deposits and withdrawals; `fixCleanup3_4_0` added credential, domain and pseudo-account destination checks. Those are compliance controls on a feature whose purpose includes institutional use, and they were not in the vault at merge.

Third, **the parent shipped ahead of its own correctness fixes**. The vault entered a supported release on 28 January 2026 with `fixCleanup3_1_3` still three months away and `fixCleanup3_6_0` still ten months away.

Source: [xrpld 3.1.0 release notes](https://xrpl.org/blog/2026/rippled-3.1.0)

## Interaction between changes: the invariant disablement

The vault's safety net was the invariant framework. It was switched off.

In June 2026 a change disabled transaction invariants because of a performance regression, commenting the logic out rather than reverting it, on the reasoning that the invariant change touched every transaction and a revert would have been larger.

Source: [PR #7409: Disable transaction invariants](https://github.com/XRPLF/rippled/pull/7409)

The 3.2.0 release notes describe the disablement as temporary. The 3.3.0 notes list "Disabled transaction invariants" among the release's changes. Enforcement returned only in pieces: 3.4.0 makes two MPT invariants enforcing that had previously been log-only.

Source: [xrpld 3.2.0 release notes](https://xrpl.org/blog/2026/xrpld-3.2.0), [xrpld 3.3.0 release notes](https://xrpl.org/blog/2026/xrpld-3.3.0), [xrpld 3.4.0 release notes](https://xrpl.org/blog/2026/xrpld-3.4.0)

For a vault this matters more than it would elsewhere. The invariant is the only control that would have caught a mis-scaled comparison or a rounding direction at run time, on every transaction, without needing anyone to think of the input. Disabling it for throughput is a defensible engineering trade only if the residual risk is recorded, owned and time-bounded; the record shows a release-note line rather than a decision.

There is a second, quieter signal. The 3.3.0 notes record a test change that suppresses invariant-failure logs in vault and loan-broker bug-regression tests. That phrasing implies the tests expect invariants to fire on the bugs they pin — which is the correct way to write such tests, and also an admission that the bugs were found by the invariant rather than by the test.

Source: [xrpld 3.3.0 release notes](https://xrpl.org/blog/2026/xrpld-3.3.0)

## What is not publicly visible

### No public threat model, and a specification that lagged the requirement

No threat model for the vault has been published. The specification's security section is a single paragraph about closed-ended vault lock-up that points to XLS-65.4.4 for "the full lifecycle and threat analysis"; that document contains no threat analysis.

Source: [XLS-65, section 5](https://xls.xrpl.org/xls/XLS-0065-single-asset-vault.html), [XLS-65.4.4](https://xls.xrpl.org/xls/XLS-0065-single-asset-vault/65.4-lending-protocol-v1_1/65.4.4-closed-ended-vault.html)

The date that paragraph arrived is the more useful fact. XLS-0001 makes a `Security Considerations` section mandatory and states that submissions missing it will be rejected. It merged on 2 December 2025. The vault specification carried no such section until 28 May 2026, when a reformatting change introduced one.

Appendix B of XLS-0001 grandfathers specifications that were already merged when the rule arrived. The vault specification was under revision throughout the period that followed, so the section was written under a rule that already required it. Between the two dates, 3.1.0 shipped `SingleAssetVault` as a supported amendment on 28 January 2026, and validators were asked to vote on it.

The observation is dated rather than attributive. Nothing here suggests the authors were working to a different standard — the reformatting change that added the section was itself part of bringing the specification into line with the newer template. It matters because the specification a validator could read in August 2026 was one whose security section had arrived after the amendment had already shipped.

Sources: [XLS-0001 §4.3](https://github.com/XRPLF/XRPL-Standards/blob/master/XLS-0001-xls-process/README.md), [XRPL-Standards PR #463, 28 May 2026](https://github.com/XRPLF/XRPL-Standards/pull/463)

### Patch documents gained their security sections retroactively

Every fix-amendment document in XLS-65 now carries its own `Security Considerations` section, as XLS-0001 §4.4.4.6 requires of patch documents. All of them acquired that section on 25 November 2026, in the synchronisation that also restructured the specification into nested patches.

For `fixCleanup3_1_3`, `fixCleanup3_2_0` and `fixCleanup3_3_0` that is more than six months after the amendment activated, and it is after the parent entered and lost its voting countdown. The current tree is more complete than the release history was: an auditor reading the specification today sees a full security record for each patch, and a validator voting in August 2026 saw none of it.

Source: [XLS-65 patch history, updated 2026-11-25](https://github.com/XRPLF/XRPL-Standards/tree/master/XLS-0065-single-asset-vault)

### No published invariant schedule as an artefact

Invariants exist in code, which is more than most amendments can claim. What is not published is the human-readable schedule: the list of properties the protocol promises to preserve, which a reviewer could check the code against and which a verification team could take as input. The code is the specification, which makes the specification unfalsifiable.

### No evidence pack for validators

No per-amendment evidence pack was issued before voting. The nearest artefact is RippleX's process account of 24 June 2026 — five months after the amendment shipped and five months before the countdown began — which is a narrative of phases rather than an attestation with residual-risk statements, named signatories and operator guidance.

Source: [RippleX: The Road Toward Mainnet](https://dev.to/ripplexdev/the-road-toward-mainnet-a-security-first-approach-to-xrpl-lending-protocol-3bn6)

### The November 2026 verification findings

The defects found in the final verification round have not been published. The operations statement says the round "found issues we want fixed and independently verified before launch"; it does not name them, count them or characterise severity. Anything stronger than that in circulation is inference.

Source: [XRP Ledger Operations statement, 1 December 2026](https://x.com/XRPLOperations/status/2127809412936925343)

## PR review observations

### The implementation was reviewed, but not for security

PR #5224 carried the vault implementation: 212 commits, 7,257 additions and 383 deletions across 93 files, merged on 20 May 2025 by a maintainer other than the author. The review record holds up: three approvals before the merge — gregtatcam, PeterChen13579 and vlntb, the last 74 minutes ahead of it — against 212 review comments and five change requests. CONTRIBUTING.md asks for two approvals, and the merge had three.

Source: [PR #5224: Single Asset Vault](https://github.com/XRPLF/rippled/pull/5224)

What the record does not show is a reviewer tasked with security. These are code-correctness approvals: the same reviewers, the same diff, the same reasons they would apply to any other change. That distinction is the one this document turns on, and it is why the next two sections matter more than this one.

### The supported transition was not reviewed as a security change

The vault's move to a supported amendment — the change that put it in front of validators — was a three-line pull request, merged 13 January 2026. It carried three approvals, was merged by its author, and was labelled "Trivial".

Source: [PR #5632: Change LendingProtocol feature and dependencies to supported](https://github.com/XRPLF/rippled/pull/5632)

Three approvals is not nothing. But a label of "Trivial" on the change that opens a voting window is a classification error, and it is the same classification error that makes fix amendments look like maintenance.

### The specification was rewritten from the code

On 25 November 2026, four days before the parent entered its countdown, XLS-65 was rewritten "from code": `VaultCreate` and `VaultClawback` reconstructed from the implementation, patches renumbered chronologically, and placeholder rationale sections filled in.

Source: [XRPL-Standards PR #693: XLS-65 sync with rippled develop](https://github.com/XRPLF/XRPL-Standards/pull/693)

A specification derived from an implementation cannot constrain it. Whatever XLS-65 says today, it says what the code does.

The pull request says so itself. It "**Brings XLS-65 in line with rippled `develop`**", records that "several parent sections no longer matched the code", and lists "VaultCreate and VaultClawback **rewritten from code**" among its changes.

It was not the first instance, and the earlier one is the more telling. [§3.1.10](https://xls.xrpl.org/xls/XLS-0065-single-asset-vault.html) — the sixteen invariants listed by [PR #555](https://github.com/XRPLF/XRPL-Standards/pull/555) and merged on 14 September 2026 — states in its own summary that the invariants "are derived from `VaultInvariant.cpp` (`visitEntry` + universal checks in `finalize`)". That is more than seven months after 3.1.0 made `SingleAssetVault` a supported amendment. The artefact that Recommendation 1 asks for therefore exists in derivative form already: a human-readable schedule of what the code checks, rather than of what the protocol promises.

The difference is not cosmetic. Invariant 5 as published reads `LossUnrealized <= (AssetsTotal - AssetsAvailable)`, "with one-unit IOU slack at the scale of posterior `AssetsTotal` under `fixCleanup3_4_0`". The slack clause is a bound the arithmetic forced, and it is recorded because the implementation needed it. A schedule derived from intent would have stated the inequality without a term it could not yet justify; the term is in the published text because the implementation needed it.

Source: [XLS-65 §3.1.10 invariants](https://xls.xrpl.org/xls/XLS-0065-single-asset-vault.html), [XRPL-Standards PR #555, merged 14 September 2026](https://github.com/XRPLF/XRPL-Standards/pull/555)

The general form of the rule is Recommendation 9.

## Why the specification is written second, and what can be written first

If the properties are worth stating, the obvious objection is that they were worth stating before the code. The full version is unavailable here for reasons that are structural rather than cultural; the subset that is available is sufficient to have caught the defects behind V1 and V3.

**A theorem needs a transition function, and the transition function is the design.** A property such as "no valid transaction moves value between holders without authorisation" quantifies over every state transition. Stating it formally requires first defining the transition: ledger entry layout, directory insertion, owner-reserve accounting, pseudo-account derivation, freeze precedence, and the rounding mode of each arithmetic step. That definition is the amendment. Writing it in a verification language first does not remove the work, it duplicates it, because the definition must then be refined to C++ and the refinement shown faithful — or, as Common Prefix chose, bridged through FFI and differentially tested instead. Direct verification of the C++ was ruled out on stated grounds: undefined behaviour, pointer aliasing, manual memory management, templates and exceptions.

**The correct statement of the property is discovered.** The one-unit IOU slack attached to invariant 5 is not a decision anyone could have taken at Gate 0; it is a bound the arithmetic forced, and it is present in the published text because the implementation needed it. The comparison scale in `fixCleanup3_2_0`, the one-unit slack in `fixCleanup3_4_0` and `LossUnrealized >= 0` are the same phenomenon. A property register written before the arithmetic would have contained the unqualified inequality, and the unqualified inequality is false.

**A property without a discharge obligation decays into a no-op.** [Issue #7690](https://github.com/XRPLF/rippled/issues/7690) records that the vault's value-conservation invariant returns true for `ttLOAN_SET`, `ttLOAN_MANAGE` and `ttLOAN_PAY` — the branches are `// TBD` — and that the only conservation and pseudo-account-balance checks on that path are `#if !NDEBUG` asserts which compile out of release builds. The file exists, is wired into the transaction pipeline, and enforces nothing on the flow that moves the most value. The presence of a control is what makes its absence invisible.

**Proofs need a frozen definition, and a change under design is not frozen.** Every lemma is stated against a specific definition; change the conversion formula and the lemma is invalidated. Proving a moving target consumes the scarcest resource in the project, which makes model, then implement, then prove a rational order rather than a careless one — and is why that order has to be interrupted by a gate rather than by a verification round that happens to be scheduled last.

**The economics are not close.** Common Prefix spent eight weeks on an exploratory phase whose first concrete deliverable was a proved rounding bound for `Number` multiplication in to-nearest mode: one operation, one rounding mode, and the foundation every higher-level theorem depends on. Verification then proceeds transactor by transactor. A complete specification-and-refinement chain for a lending protocol is of CompCert or seL4 shape, against an amendment cadence measured in months.

What is available first is the **definition**, not the proof. An executable reference model — Lean compiled to C through its FFI, called from the test harness on identical inputs, outputs compared bit for bit — need not be proved to be useful. Run in continuous integration from the first pull request, it turns a rounding-direction divergence into a failing test on the change that introduces it. That is the tractable half of spec-first, and it costs a definition rather than a theorem.

Four artefacts then compose, and each fails differently:

1. **Attack tree**, rooted at value extraction and at each authorisation boundary. Enumerative; its failure mode is a missing node.
2. **Property register**, one line per property, each carrying an explicit rounding-error term and a named discharge — test, proof or accepted waiver. Declarative; its failure mode is a vacuous entry.
3. **Executable reference model in continuous integration.** Empirical; its failure mode is a definition that inherits the implementation's misconception.
4. **Per-transactor proofs.** Deductive; their failure mode is an axiom doing too much work.

Order matters inside the set as well as between the set and the code. The attack tree decides what the oracle is diffed on and what the proofs must state; without it the register is a wish list, and a wish list is how a one-unit slack and a comparison scale end up being discovered in production rather than on paper.

Two limits should be stated plainly. An attack tree is a completeness technique against a taxonomy, not a soundness technique against a specification: it cannot find a class of defect it did not enumerate, which is the same silent failure as an untested path, and its only advantage is that a missing node is visible to a reviewer. And the arithmetic class that dominates the fix table has no attacker in the tree. A branch rooted at "extract value" reaches it only if the analysis descends into the rounding, at which point the derivation has been done and the tree has become a pointer to the property rather than a substitute for proving it.

## Findings

| Ref | Finding | Governance gate |
|---|---|---|
| V1 | The dominant defect class was rounding and accounting, which the bounty's impact taxonomy could not express and the audit's scope did not reach | 1, 3 |
| V2 | The on-ledger invariant framework was disabled for performance and restoration was piecemeal, with no recorded owner, expiry or compensating control | 3 |
| V3 | Freeze, credential, domain and pseudo-account destination checks arrived as later fix amendments, not in the parent | 0, 1 |
| V4 | The parent entered a supported release with five fix amendments still outstanding | new (dependency rule) |
| V5 | The implementation merged with zero formal approvals against a documented two-approval rule | 2 |
| V6 | The supported transition was self-merged and labelled trivial | 2, 5 |
| V7 | No threat model, no invariant schedule, and no per-amendment evidence pack were published before voting | 1, 5 |
| V8 | The specification was reconstructed from the code four days before the countdown | 0 |
| V9 | The specification's `Security Considerations` section arrived on 28 May 2026, six months after XLS-0001 made it mandatory and four months after the amendment shipped as supported | 0 |
| V10 | The invariant schedule was derived from `VaultInvariant.cpp`, not from the protocol's intended properties, and carries a rounding term only the implementation could supply | 0, 1 |
| V11 | The vault's value-conservation invariant is a no-op for every loan transaction, and the only conservation checks on that path compile out of release builds | 1, 3 |
| V12 | No authorisation matrix, flag-semantics table, conservation statement with an error term, or lifecycle table was specified before implementation, so the defect classes behind V1 and V3 had no pre-merge home | 0, 1 |

## Relationship to the governance framework

Each finding maps to a gate in [XRPL Amendment Security Governance](./XRPL-Release-Governance.md) v3.2:

- V1 and V7 are Gate 1 failures: the missing artefact is the invariant schedule, not another test suite.
- V2 is the Gate 3 waiver gap: a disabled consensus check needs an owner, a compensating control and an expiry in a published register.
- V5 and V6 are Gate 2 failures of enforcement rather than of policy, and V6 additionally needs the supported transition to be its own change class.
- V4 is the new dependency rule: the parent should not have been counting down while `fixCleanup3_5_0` was a draft and `3_6_0` an open pull request.
- V8 is Gate 0's normative-status question, unresolved.
- V9 is a dated observation rather than a judgement: the requirement took effect on 2 December 2025 and the section arrived on 28 May 2026.
- V3 is arguably a Gate 0 omission too: compliance semantics are part of the specification's job, not a later cleanup.
- V10 is Gate 0's derivation rule: an artefact may not be derived from the artefact it is meant to constrain. It is also why §3.1.10 cannot be accepted as evidence for Recommendation 1 while the schedule's stated source is the invariants file.
- V11 is a Gate 3 vacuity gap. A check that exists and enforces nothing is worse than an absent check, because it is counted as a control in every inventory that mentions it.
- V12 names the Gate 1 artefact gap rather than describing it: the five artefacts in Recommendation 6 are the missing input, and each maps to a fix that shipped late.

## Recommendations

### 1. Publish the invariant schedule as a specification artefact

The code already contains the vault invariants. Publish them as prose, one line per property, with the transaction types each applies to. That converts an implementation detail into a reviewable claim, and gives a verification team its input without having to reverse-engineer the intent.

Two conditions make it an artefact rather than a description. First, it must be derived from the protocol's intent and then reconciled against the code, with every disagreement recorded as a finding — the version merged on 14 September 2026 states that it was derived from `VaultInvariant.cpp`, which is the opposite direction. Second, every property must carry a discharge: a test, a proof, or an accepted waiver naming the residual risk. A property with no discharge is one refactor away from enforcing nothing, and the loan path is already there.

### 2. Treat rounding direction as a security property, not a precision detail

Every conversion between shares and assets needs a stated rounding direction and a stated beneficiary of the remainder. Where the protocol cannot guarantee exactness, the direction should favour the pool rather than the individual, and the specification should say so explicitly. The `fixCleanup3_6_0` change is the model: convert with exact maths, round in the vault's favour, and document why.

Source: [PR #8708: Round vault share conversions in the vault's favor](https://github.com/XRPLF/rippled/pull/8708)

### 3. Give invariant disablement a register, an owner and an expiry

Any change that disables or downgrades a consensus-critical invariant should require a published waiver naming the invariant, the reason, the compensating control, the owner and an expiry no later than the next minor release. A release-note line is not a decision record.

### 4. Do not ship a parent amendment ahead of its correctness fixes

Where a fix changes the behaviour of an amendment that has not activated, the parent should not hold or enter a voting countdown. The vault case needed five such fixes and received them while the parent was still counting down.

### 5. Require formal approval for amendment merges, and a separate class for the supported transition

Two approvals with GitHub "Approved" status, no self-merge on amendment paths, and a distinct change class for `Supported::yes` that cannot carry the "Trivial" label. This is repository configuration, available today.

### 6. Publish compliance semantics in the parent, not in a later fix

Freeze, credential, domain and pseudo-account rules are part of what an institutional user is buying. They belong in the threat model and the specification at Gate 0, not in `fixCleanup3_3_0` and `fixCleanup3_4_0`.

Those semantics are enumerable, and each artefact below maps onto a defect that shipped late:

| Gate 0 artefact | Property class | Fix it would have pre-empted |
|---|---|---|
| Authorisation matrix: actor × operation × state, each cell an allow, a deny or a named `tec` | who may act, in which state | `3_3_0` freeze checks; `3_4_0` credential, domain and pseudo-account destination |
| Flag-semantics table for the share MPT | which `lsf` bits are meaningful or forbidden on shares | `3_2_0` `CanTransfer` waiver; `3_6_0` `CanEscrow` |
| Conservation statement carrying an explicit ε per rounding step | rounding direction, scale, truncation, exact redemption | `3_2_0` deposit rounding and comparison scale; `3_4_0` one-unit slack; `3_6_0` vault-favourable rounding |
| Range and monotonicity table (`AssetsMaximum`, `LossUnrealized`) | cap enforcement, sign invariants | `3_4_0` cap narrowed and `LossUnrealized >= 0`; `3_5_0` range checks |
| Lifecycle state machine for the closed-ended vault | terminal states, stranded objects, no close-out path | `3_5_0` missing-holder clawback; `3_6_0` stranded impaired loan |

The first two are a day's work each and need no tooling. The third and fourth require the arithmetic derivation described above, and are the point at which the work becomes expensive — which is an argument for starting them earlier, not for skipping them.

Acceptance criteria, all mechanical: every row of the first two matrices cites a discharging test or proof; every property in the register carries an ε term or an explicit exactness claim; and the pack is published before the amendment moves from `Supported::No` to `Supported::Yes`, not before the vote.

### 7. Publish an evidence pack before the supported transition

Per-amendment, with the verification scope statement, the waiver register, residual risk and named signatories. The process account is a useful narrative and a poor substitute, because it arrives after the decision it should inform.

### 8. Run the reference model as a continuous-integration oracle

Author the executable definition before or alongside the implementation, and diff it against the implementation from the first pull request. No proof is required for it to earn its place: the value is divergence at the point of introduction, not a theorem at the end. Common Prefix has already built the mechanism — Lean compiled to C through FFI, called from the harness on identical inputs, outputs compared bit for bit — and lists a runtime oracle and ledger-trace replay as future work. Both are more valuable before activation than after it.

Grounding `Supported::Yes` on the oracle agreeing is the cheapest control available, because it converts an expensive retrospective verification round into a continuous test.

Source: [Common Prefix: Formal Verification of XRPL](https://www.commonprefix.com/blog/formal-verification-of-xrpl-foundations-and-first-proofs)

### 9. Enforce the direction of derivation

No artefact may be derived from the artefact it is supposed to constrain. The test is mechanical, and each case below is a real one from this review:

- A specification section whose only commit is a synchronisation with `develop` is derivative (PR #693).
- A verification model whose only fidelity evidence is agreement with the implementation is derivative, differing from it in form rather than in derivation.
- An invariant schedule whose stated source is the invariants file is derivative (§3.1.10, PR #555).

Where an artefact must be produced late, it should be produced independently and then reconciled, because reconciliation generates findings and transcription cannot. The modelling that ran between February and April 2026 found "discrepancies between the XLS specification and the implementation" for exactly this reason: it was derived from the protocol mathematics and then compared against both artefacts. Independence of derivation, not order in time, is what produces findings. Order is a proxy for it, and a weak one.

## Conclusion

The vault is the strongest counter-example to the claim that XRPL amendments get no security attention. It was audited, hunted, fuzzed, independently tested and formally modelled, and the modelling is what stopped the launch.

That is also the problem. The controls were real, and they were arranged so that the most powerful of them ran last, against code that had already been put to a vote. The defects were found, but they were found by a process that depended on someone choosing to run it at the right moment rather than on a rule that required it.

The practical standard for amendments of this shape should be:

> No amendment should enter a voting countdown while a fix that changes its behaviour is outstanding, and no validator should be asked to vote without a published pack stating what was proved, what was waived and who signed.

That standard would not have made the vault correct on the first attempt. It would have made the December withdrawal unnecessary, because the outstanding fixes would have blocked the countdown rather than chasing it.

## Primary sources

- [XLS-65 specification](https://xls.xrpl.org/xls/XLS-0065-single-asset-vault.html)
- [Halborn: Single Asset Vault assessment](https://www.halborn.com/audits/ripple/ripple---single-asset-vault---smart-contract-assessment-d39437)
- [Immunefi Attackathon: information](https://immunefi.com/audit-competition/xrpl-ripple-attackathon/information) · [scope](https://immunefi.com/audit-competition/xrpl-ripple-attackathon/scope/)
- [PR #5224: Single Asset Vault](https://github.com/XRPLF/rippled/pull/5224)
- [PR #5518: Add vault invariants](https://github.com/XRPLF/rippled/pull/5518)
- [PR #5632: supported transition](https://github.com/XRPLF/rippled/pull/5632)
- [PR #7409: Disable transaction invariants](https://github.com/XRPLF/rippled/pull/7409)
- [PR #8708: Round vault share conversions](https://github.com/XRPLF/rippled/pull/8708)
- [XRPL-Standards PR #693: XLS-65 sync with rippled develop](https://github.com/XRPLF/XRPL-Standards/pull/693)
- [XRPL-Standards PR #555: XLS-65 global ledger entry invariants (§3.1.10)](https://github.com/XRPLF/XRPL-Standards/pull/555)
- [rippled #7690: vault value-conservation invariant is a no-op for the lending flow](https://github.com/XRPLF/rippled/issues/7690)
- [xrpld 3.1.0](https://xrpl.org/blog/2026/rippled-3.1.0) · [3.2.0](https://xrpl.org/blog/2026/xrpld-3.2.0) · [3.3.0](https://xrpl.org/blog/2026/xrpld-3.3.0) · [3.4.0](https://xrpl.org/blog/2026/xrpld-3.4.0)
- [Common Prefix: Formal Verification of XRPL](https://www.commonprefix.com/blog/formal-verification-of-xrpl-foundations-and-first-proofs)
- [RippleX: The Road Toward Mainnet](https://dev.to/ripplexdev/the-road-toward-mainnet-a-security-first-approach-to-xrpl-lending-protocol-3bn6)
- [XRP Ledger Operations statement, 1 December 2026](https://x.com/XRPLOperations/status/2127809412936925343)
