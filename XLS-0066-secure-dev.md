# XLS-0066 Lending Protocol: Security SDLC Analysis

**Date:** 2026-12-02
**Author:** Chris Lethaby
**Subject:** Public review of the Lending Protocol amendment's development and validation process, following the withdrawal of lending votes on 1 December 2026

## Executive summary

This document reviews the publicly visible development, review, testing and activation path for the Lending Protocol amendment, XLS-0066, and its revision `LendingProtocolV1_1`, in the period running to the withdrawal of validator support on 1 December 2026. It is the third in a series: the first examined the Batch amendment (XLS-0056), the second the Single Asset Vault (XLS-0065).

The lending protocol is the most financially complex feature XRPL has attempted. It introduces uncollateralised fixed-term credit, priced and serviced on-chain, funded from a vault, and protected by a first-loss capital buffer that the loan broker must fund. The security question is therefore not "can bad debt occur" — it can, by design, and off-chain underwriting is the stated control. The question is whether the on-chain machinery that accounts for credit, cover, interest and default is correct, and whether anyone could demonstrate that it is.

On the public record, the answer is that substantial work was done and its arrangement was wrong. The implementation merged with zero approving reviews, self-merged, as a single commit of 18,785 additions. A third-party audit and a diff-based re-audit both ran before and around the merge; the re-audit's own findings were remediated in releases shipped months later. An internal red team found that an accounting invariant was inverted. Formal verification found further defects in November 2026, after the amendment had entered its activation countdown, and the votes were withdrawn on 1 December.

This review does not characterise the unpublished November findings, and does not assert that the protocol is unsound. Its scope is the public record of how the amendment was validated.

## Scope and method

This review is based on public artefacts only:

- The XLS-0066 specification, its nested patch documents, and `LendingProtocolV1_1`.
- The `rippled` implementation pull request and the fix amendments `fixCleanup3_1_3` through `fixCleanup3_6_0`.
- Halborn's lending audit and diff-based re-audit pages.
- The Immunefi Attackathon programme pages.
- Release notes for 3.1.0 through 3.4.1.
- RippleX's process account and Common Prefix's published verification method.
- The XRPL Operations statement of 1 December 2026 and contemporaneous reporting.
- Live amendment status from the XRPScan amendments API.

Three limitations are material. The defects found by formal verification in November 2026 are unpublished. The re-audit report's full text sits behind a vendor page rather than in the repository, so its findings are known by title and disposition rather than by detail. And the internal red-team work is known only through RippleX's description of it.

## Background: what the protocol promises

A Loan Broker creates a vault, configures a LoanBroker object with fees and a cover rate, and originates Loans against it. Depositors supply the vault; the broker supplies first-loss capital; borrowers repay principal and interest over a fixed schedule.

Four on-chain properties carry the security of that arrangement:

1. **Cover accounting.** The broker's first-loss capital must be at least the configured percentage of outstanding debt, and must move correctly on deposit, withdrawal, clawback, default and deletion.
2. **Amortisation.** Interest, late interest and early-settlement amounts must be computed consistently, with a stated rounding rule, so that payment arithmetic cannot drift from the loan's recorded state.
3. **Impairment and default.** A loan that is impaired or defaulted must move value between cover and the vault in a way that is monotonic and auditable, and must not be rewritable after the fact.
4. **Cross-object consistency.** A loan's scale and its vault's scale are not independent: the same asset unit must mean the same thing in both. This is where a lending protocol usually breaks.

By the taxonomy in the companion governance document, this is a Class A-adjacent Class B amendment: it changes ledger state, accounting and the interaction between two new object types.

## What the public record shows was done well

### Two third-party engagements, including a diff-based re-audit

XRPL Foundation engaged Halborn for a focused assessment of the lending system from 21 July to 5 August 2025. It produced 13 findings: four critical, one high (recorded as not applicable), four medium and four low. The scope covered all modules implementing or interacting with lending — Loan, Vault, LoanBroker and batch helpers.

Source: [Halborn: Lending Protocol audit](https://www.halborn.com/audits/ripple/lending-protocol-6fe16a)

A second engagement re-audited the changed code between 16 December 2025 and 12 January 2026. That re-audit is the more interesting artefact, because it reviewed deltas rather than the whole: five findings, no criticals, with two solved, two risk-accepted and one acknowledged. Its findings included an inverted cover-rate case being accepted, an `AssetsMaximum` cap that could be exceeded through interest accrual, a missing vault freeze check, and a null dereference in `SetTrust::preclaim` when amendments were disabled.

Source: [Halborn: Lending Protocol re-audit](https://www.halborn.com/audits/ripple/lending-protocol-re-audit-2769d2)

### An adversarial programme with genuine scale

The Attackathon that ran from 27 October to 24 November 2025 named the Lending Protocol in its title: 35,498 lines in scope, 68 assets, ten impacts, $200,000 in rewards. Triage closed on 7 January 2026 with 455 submissions from 131 researchers, 94 unique and valid.

Source: [Immunefi Attackathon](https://immunefi.com/audit-competition/xrpl-ripple-attackathon/information)

### An internal red team that found control-integrity bugs

RippleX's account describes a lending-specific red team that filed 20 tickets and produced seven confirmed bugs, including an inverted invariant that would have allowed undetected phantom collateral, a fee-free spam vector in `LoanPay`, and a node deadlock via integer overflow.

That first one deserves emphasis, because it is a different kind of finding from the others. An invariant that is inverted does not fail to detect a problem; it certifies the problem as correct. The control was not missing, it was wrong, and it took an adversary to notice.

Source: [RippleX: The Road Toward Mainnet](https://dev.to/ripplexdev/the-road-toward-mainnet-a-security-first-approach-to-xrpl-lending-protocol-3bn6)

### Formal verification, twice

Common Prefix's first modelling phase ran February to April 2026 and, according to RippleX, exposed loan payment assertion failures and arithmetic rounding errors that were then fixed. The second round ran through the autumn and found the issues that stopped the launch.

Source: [Common Prefix: Formal Verification of XRPL](https://www.commonprefix.com/blog/formal-verification-of-xrpl-foundations-and-first-proofs)

## What the fixes tell us

As with the vault, the fix amendments are the most informative artefact in the record. Each is a small diff with a behavioural consequence.

| Amendment | Shipped in | What it changes on the lending side |
|---|---|---|
| `fixCleanup3_1_3` | 3.1.3, 8 May 2026 | `LoanPay` fee cap; overpayment error code and amount truncation; `LoanBroker` cover invariant |
| `fixCleanup3_2_0` | 3.2.0, 15 June 2026 | First-loss capital precision; minimum-cover rounding; cover withdrawal transferability; `LoanBrokerDelete` freeze check; amortisation rounding |
| `fixCleanup3_3_0` | 3.3.0, 6 August 2026 | Freeze checks on first-loss capital deposits and withdrawals |
| `fixCleanup3_4_0` | 3.4.0, 16 September 2026 | Stops early impairment and due-date rewrites on `LoanManage`; makes payment due-date and default grace-period boundaries exclusive; relaxes authorisation, holding and freeze-invariant checks |
| `fixCleanup3_5_0` | draft | Range checks on value fields; `LoanBrokerDelete` cover payout |
| `fixCleanup3_6_0` | open PR | Clears a stranded impaired loan when the vault scale has coarsened; widens the gap between a loan's grace period and the vault's Redemption phase |

Source: [XLS-66 specification, Appendix A-4 changelog](https://xls.xrpl.org/xls/XLS-0066-lending-protocol.html)

Four observations follow.

**Cover accounting took four releases to settle.** The cover invariant, its precision, its rounding, the transferability of cover withdrawals and the freeze check on broker deletion were each fixed separately, in three different releases. First-loss capital is the depositor's only protection against default; its accounting should be the most thoroughly settled part of the protocol, not the part that arrives in instalments.

**Impairment was rewritable.** `fixCleanup3_4_0` stops `LoanManage` from impairing early and from rewriting due dates. A loan's impairment history is the record a depositor relies on after a default; a path that can rewrite it is a path that can make a loss look like a performing loan.

**The boundary between credit and vault time was wrong.** The two fixes still open — `fixCleanup3_6_0`'s grace-period/redemption gap and the stranded impaired loan — are both cross-object timing defects: a loan's schedule against a vault's redemption window, and a loan's scale against a vault's scale. Those are precisely the defects that no single-object audit finds, because each object is internally consistent.

**Payment size was unbounded.** A separate open change bounds loan payment size to the loan scale, which is the kind of arithmetic guard that belongs in the amendment rather than in a follow-up.

Sources: [PR #8735](https://github.com/XRPLF/rippled/pull/8735), [PR #8727](https://github.com/XRPLF/rippled/pull/8727), [PR #8705](https://github.com/XRPLF/rippled/pull/8705)

## Interaction between changes: the audit that arrived after the merge

The lending implementation merged on 2 December 2025. The diff-based re-audit ran from 16 December 2025 to 12 January 2026 — that is, it started two weeks after the merge and finished five weeks before the amendment was shipped as supported in 3.1.0 on 28 January 2026.

The ordering matters more than the dates. A re-audit's purpose is to confirm that the fixes it recommended were applied correctly. Here the sequence was: merge, then audit the diff, then ship, then fix the audit's findings in 3.1.3 and 3.2.0. Two of the re-audit's five findings were risk-accepted rather than fixed, which is a legitimate outcome — provided someone records who accepted the risk and for how long. The public record does not show where that acceptance was recorded.

Source: [xrpld 3.1.0 release notes](https://xrpl.org/blog/2026/rippled-3.1.0)

## What is not publicly visible

### A security section that satisfies the letter

No threat model for the lending protocol has been published. XLS-66's security section is a single paragraph stating that the protocol makes strong trust assumptions between depositors, brokers and borrowers, that it offers no on-chain protection against default, and that participants must do their own due diligence.

That paragraph is honest about the *economic* risk. It says nothing about the *implementation* risk: who may create a broker, what a pseudo-account may own, how cover moves on default, what happens when the vault's asset is frozen mid-loan.

Source: [XLS-66, section 5](https://xls.xrpl.org/xls/XLS-0066-lending-protocol.html)

Unlike the vault, the lending specification shows no gap of that kind. XLS-0001 merged on 2 December 2025 and XLS-66 arrived complete on 24 February 2026 with the section present, so it complied in form from its first commit.

This is the more instructive case for process design, because compliance made little difference. XLS-0001 §4.3 conditions `Final` on a discussion "deemed sufficient by the reviewers" without defining sufficient, and the process has no review stage to apply the test: §4 removed the `Review` and `Last Call` statuses, and §7.1.2 has editors disclaim judgement of correctness. A paragraph about economic risk therefore passed a gate that was never equipped to ask about implementation risk.

A specification can satisfy the standard completely and still tell a validator nothing they need. That is the argument for a sufficiency checklist with named criteria, and against treating the presence of a section as evidence of its adequacy.

### Patch documents gained their security sections retroactively

Every fix-amendment document in XLS-66 now carries its own `Security Considerations` section, as XLS-0001 §4.4.4.6 requires of patch documents. All of them acquired it on 25 November 2026, when the specification was restructured into nested patches.

An auditor reading the current tree sees a complete security record for `fixCleanup3_1_3` through `fixCleanup3_4_0`. That record did not exist when those amendments shipped, and it did not exist when the parent entered its countdown.

Source: [XLS-66 patch history, updated 2026-11-25](https://github.com/XRPLF/XRPL-Standards/tree/master/XLS-0066-lending-protocol)

### No cross-object invariant schedule

The invariants that exist are per-object: `ValidLoan`, `ValidLoanBroker`, `ValidVault`. The defects that survived are cross-object: loan scale against vault scale, grace period against redemption date, impairment against vault share price. A per-object invariant cannot express "these two objects agree", which is why the same class recurs in the open fixes.

### No published record of risk acceptance

The re-audit records two findings as risk-accepted. Red-team and bounty findings were triaged and closed. Nothing public names who accepted which residual risk on behalf of whom, which is the one piece of evidence a validator most needs and the cheapest to produce.

### The November 2026 verification findings

Unpublished. The operations statement says the final round "found issues we want fixed and independently verified before launch" and gives no further detail.

Source: [XRP Ledger Operations statement, 1 December 2026](https://x.com/XRPLOperations/status/2127809412936925343)

## PR review observations

### The implementation was self-merged, and reviewed as ordinary code

PR #5270 carried the entire lending protocol: 18,785 additions across 86 files, squashed to a single commit, merged on 2 December 2025. It was authored and merged by the same developer. The review record is stronger than that framing suggests: four approvals before the merge — shawnxie999, gregtatcam, Tapanito and dangell7 — against one earlier change request. CONTRIBUTING.md's two-approval rule was met.

Source: [PR #5270: Lending Protocol implementation XLS-66](https://github.com/XRPLF/rippled/pull/5270)

What separates this from a routine patch is the character of the review rather than its absence. Eighteen thousand lines were approved inside a single day: two approvals late on 1 December, two more on the morning of 2 December, and the merge at 16:38 that afternoon. No reviewer was tasked with security; no invariant schedule was reviewed; the audit that found the cover-accounting defects ran later, against this diff. A change this size cannot be reviewed to the standard the rest of the record assumes in the time it was given, and the reviewer count does not tell you which of the two happened.

### The supported transition was a three-line change

The amendment's move to supported — the change that opened the voting window — was a two-commit, three-line pull request merged on 13 January 2026, with three approvals and the author as merger.

Source: [PR #5632](https://github.com/XRPLF/rippled/pull/5632)

### The specification was rewritten from the code

On 25 November 2026, two days before the lending amendments entered their countdown, XLS-66 was rewritten "from code", with the `LoanPay` overpayment logic and full-payment paths aligned to the implementation, and the pseudo-code rewritten to match.

Source: [XRPL-Standards PR #694: XLS-66 sync with rippled develop](https://github.com/XRPLF/XRPL-Standards/pull/694)

The pull request's own description is the most useful sentence in the record on this point: the specification now states that "rippled is authoritative for `LoanPay`; the prose and A-3 pseudo-code describe it." That is an honest statement, and it is the opposite of normative.

## Findings

| Ref | Finding | Governance gate |
|---|---|---|
| L1 | First-loss cover accounting was fixed across four releases; the depositor's only protection was the least settled part of the protocol | 1, 3 |
| L2 | `LoanManage` could impair early and rewrite due dates before 3.4.0 | 1, 3 |
| L3 | The re-audit's findings were remediated after the amendment shipped as supported | 4, 5 |
| L4 | Two re-audit findings were risk-accepted with no published record of who accepted them | 3, 5 |
| L5 | The surviving defect class is cross-object (loan scale vs vault scale, grace period vs redemption), which per-object invariants cannot express | 1, 3 |
| L6 | The largest implementation in the series was self-merged, with four approvals all inside the final day | 2 |
| L7 | The supported transition was three lines, self-merged, approved by three reviewers | 2, 5 |
| L8 | The specification was reconstructed from the code and now states the code is authoritative | 0 |
| L9 | No threat model and no per-amendment evidence pack were published before voting | 1, 5 |
| L10 | An accounting invariant was inverted, certifying phantom collateral as correct until a red team found it | 3 |
| L11 | The mandatory security section was present from the spec's first commit, and substantively narrow: the requirement was met and added little, because §4.3 states no test | 0 |

## Relationship to the governance framework

Each finding maps to a gate in [XRPL Amendment Security Governance](XRPL-Release-Governance.md) v3.2:

- L1, L5 and L10 are Gate 1 and Gate 3 failures: the missing artefact is a cross-object invariant schedule, and the missing practice is verification of the verifier — invariants themselves need adversarial review.
- L4 is the Gate 3 waiver gap. Risk acceptance is legitimate; an unrecorded one is not.
- L3 is Gate 4 and Gate 5 sequencing: the re-audit fits the gate's intent, but it ran after the merge and its output arrived after the supported release.
- L6 and L7 are Gate 2: the rules exist in CONTRIBUTING and were not enforced.
- L8 is Gate 0's normative-status question in its sharpest form, since the specification now says the code is authoritative.
- L9 is Gate 5: no pack, and no named signatory.
- L11 is the counter-example the rest of the framework needs: the section existed, the requirement was met, and the validator was still uninformed. It is why Gate 0 proposes criteria rather than a template.

## Recommendations

### 1. Publish a cross-object invariant schedule

Beyond per-object invariants, the specification should state the properties that must hold *between* objects: that a loan's scale and its vault's scale agree; that a loan's final payment date precedes the vault's `RedemptionDate` by a stated buffer; that impairment is monotonic and never rewrites a due date; that cover never falls below the configured rate of outstanding debt. These are the properties the open fixes are still chasing.

### 2. Adversarially review the invariants themselves

An inverted invariant is worse than no invariant, because it converts a defect into a passing check. Invariants should be reviewed by someone who did not write them, with a test that deliberately violates each one and asserts that it fires. The red-team finding on phantom collateral is the argument.

### 3. Record every risk acceptance in public

A named individual, a rationale, an expiry. Two of the re-audit's five findings were risk-accepted; a validator should be able to see by whom and until when. This is the cheapest recommendation in this document and the one with the highest ratio of value to effort.

### 4. Sequence the re-audit before the merge, not after it

A diff-based re-audit is the right instrument for a large implementation. It should gate the merge, not trail it, and its findings should be dispositioned before the amendment is marked supported.

### 5. Do not mark an amendment supported while its audit findings are outstanding

The 3.1.0 release shipped `LendingProtocol` as supported five weeks after the re-audit closed, with its findings unresolved until 3.1.3 and 3.2.0. The supported flag is the last cheap checkpoint.

### 6. Require formal approval and no self-merge on amendment paths

Repository configuration, available today. The lending implementation is the clearest case in the series for why a documented rule is not a control.

### 7. Give the supported transition its own change class

It is three lines and it is the gate. It should not be possible to merge it as an ordinary change, by its author, without an evidence pack linked.

## Conclusion

The lending protocol was the most reviewed, most hunted, most modelled amendment in XRPL's history, and it still could not reach activation on the strength of the record it produced. That is not an argument that the work was poor. It is an argument that the work was not arranged into a decision anyone could rely on.

A validator examining XLS-66 in November 2026 had the specification, the release notes, and a narrative published five months earlier. They did not have the invariant schedule, the audit dispositions, the risk acceptances, or a statement of what had been proved and what had not. The votes were withdrawn on 1 December for reasons that remain unpublished, which means the record still cannot tell a validator what went wrong — only that something did.

The practical standard for amendments of this shape should be:

> No lending amendment should be marked supported until its cross-object invariants are written down, its audit findings are dispositioned in public, and the code's authority over the specification is stated rather than implied.

## Primary sources

- [XLS-66 specification](https://xls.xrpl.org/xls/XLS-0066-lending-protocol.html)
- [Halborn: Lending Protocol audit](https://www.halborn.com/audits/ripple/lending-protocol-6fe16a) · [re-audit](https://www.halborn.com/audits/ripple/lending-protocol-re-audit-2769d2)
- [Immunefi Attackathon](https://immunefi.com/audit-competition/xrpl-ripple-attackathon/information) · [scope](https://immunefi.com/audit-competition/xrpl-ripple-attackathon/scope/)
- [PR #5270: Lending Protocol implementation](https://github.com/XRPLF/rippled/pull/5270)
- [PR #5632: supported transition](https://github.com/XRPLF/rippled/pull/5632)
- [PR #8705](https://github.com/XRPLF/rippled/pull/8705) · [PR #8727](https://github.com/XRPLF/rippled/pull/8727) · [PR #8735](https://github.com/XRPLF/rippled/pull/8735)
- [XRPL-Standards PR #694: XLS-66 sync with rippled develop](https://github.com/XRPLF/XRPL-Standards/pull/694)
- [xrpld 3.1.0](https://xrpl.org/blog/2026/rippled-3.1.0) · [3.1.3](https://xrpl.org/blog/2026/rippled-3.1.3) · [3.2.0](https://xrpl.org/blog/2026/xrpld-3.2.0) · [3.4.0](https://xrpl.org/blog/2026/xrpld-3.4.0)
- [Common Prefix: Formal Verification of XRPL](https://www.commonprefix.com/blog/formal-verification-of-xrpl-foundations-and-first-proofs)
- [RippleX: The Road Toward Mainnet](https://dev.to/ripplexdev/the-road-toward-mainnet-a-security-first-approach-to-xrpl-lending-protocol-3bn6)
- [XRP Ledger Operations statement, 1 December 2026](https://x.com/XRPLOperations/status/2127809412936925343)
