# XLS-0056 Batch Amendment: Security SDLC Analysis

**Date:** 2026-06-06
**Author:** Chris Lethaby
**Subject:** Public review of the XRPL Batch amendment development and validation process following the February 2026 vulnerability disclosure

## Executive summary

This document reviews the publicly visible development, review, testing, and activation path for the XRPL Batch amendment, also known as XLS-0056, following the February 2026 disclosure of a critical signature-validation flaw.

On 19 February 2026, Pranamya Keshkamat and Cantina AI identified a critical logic flaw in the Batch amendment: had it activated, an attacker could have executed inner transactions on behalf of arbitrary victim accounts without their private keys. It had not activated, and version 3.1.1 of `rippled` subsequently disabled both `Batch` and `fixBatchInnerSigs`.
Source: [XRPL Vulnerability Disclosure Report: Batch Amendment](https://xrpl.org/blog/2026/vulnerabilitydisclosurereport-bug-feb2026), [rippled 3.1.1 release notes](https://xrpl.org/blog/2026/rippled-3.1.1)

The central technical issue was an authentication-boundary failure. Batch inner transactions are not signed directly. Instead, the outer Batch transaction and its `BatchSigners` field are responsible for authorizing the set of inner transactions. That means the signer-validation logic around `BatchSigners` is a security-critical trust boundary.
Source: [XRPL Batch Transactions documentation](https://xrpl.org/docs/concepts/transactions/batch-transactions), [XLS-0056 specification](https://xls.xrpl.org/xls/XLS-0056-batch.html)

The available public record shows meaningful functional design work: Batch had defined execution modes, documented transaction structure, preflight checks, test coverage, CI checks, functional testing, and performance testing. However, the public record provides limited evidence of a structured security validation process before the amendment entered validator voting. In particular, this review found no public evidence of a completed threat model, adversarial signer-validation test matrix, independent security review gate, amendment-scoped bug bounty against a pre-activation test environment, or security-specific sign-off before validator voting.

This document does not claim that Ripple, XRPLF, or any contributor had no private security processes. The scope is narrower: it evaluates what is visible in the public development and amendment record, and what that record suggests about how security-sensitive amendments should be validated before entering mainnet activation.

## Scope and method

This review is based on public artefacts only:

* The official XRPL vulnerability disclosure.
* Public XRPL documentation for Batch transactions.
* The XLS-0056 specification.
* Public `rippled` release notes and known amendment status.
* Public GitHub PRs associated with the Batch implementation, `fixBatchInnerSigs`, and the emergency disabling of the amendment.
* Public community and validator-facing testing reports where relevant.

The review does not include private Ripple or XRPLF security records, internal code review discussions, private CI jobs, private static-analysis results, or non-public audit work. Where such evidence is not public, this document uses cautious language such as “not publicly visible” or “no public evidence was found”.

## Background: Batch and its security boundary

The Batch amendment introduced atomic multi-transaction execution on the XRP Ledger. It allowed one outer transaction to contain multiple inner transactions, including inner transactions from more than one account. Batch defined four execution modes: `ALLORNOTHING`, `ONLYONE`, `UNTILFAILURE`, and `INDEPENDENT`.

This design creates a deliberate split between transaction execution and transaction authorization:

* The outer Batch transaction is signed and submitted.
* Inner transactions are embedded inside the Batch.
* Inner transactions are not independently signed in the usual way.
* Multi-account Batch transactions rely on `BatchSigners` to prove that the relevant accounts authorized the inner transactions.

This is a powerful design, but it also concentrates risk. If inner transactions are intentionally unsigned, then the correctness of outer signer validation becomes security-critical. Any bug that causes signer validation to terminate early, skip a signer, accept an invalid signer, or misinterpret a missing account can become an authorization bypass.

That appears to be what happened.

## The disclosed vulnerability

The official disclosure describes a critical flaw in Batch signature validation. The bug allowed an attacker to execute inner transactions on behalf of victim accounts without the corresponding private keys. The official report states that this could have enabled unauthorized fund transfers and ledger-state changes if the amendment had activated on mainnet.
Source: [XRPL Vulnerability Disclosure Report](https://xrpl.org/blog/2026/vulnerabilitydisclosurereport-bug-feb2026)

The practical root cause was an early-success path inside signer validation. In simplified form, the vulnerable pattern was:

```cpp
for (auto const& signer : signers)
{
    auto const idAccount = signer.getAccountID(sfAccount);
    auto const sleAccount = ctx.view.read(keylet::account(idAccount));

    if (!sleAccount)
    {
        if (idAccount != idSigner)
            return tefBAD_AUTH;

        return tesSUCCESS;  // exits the whole validation loop
    }

    // further signer validation...
}
```

The security problem is that `return tesSUCCESS` exits the whole function, not just the current loop iteration. If the first signer entry satisfied the non-existent-account special case, the function could return success before validating subsequent signers. In an authorization loop, a success return before all required signers have been validated is a high-risk control-flow pattern.

A safer structure would have continued validating the remaining signers:

```cpp
if (!sleAccount)
{
    if (idAccount != idSigner)
        return tefBAD_AUTH;

    continue;
}
```

This kind of bug is simple in hindsight, but it is not necessarily easy to catch through ordinary functional tests. It requires tests that deliberately combine signer ordering, non-existent accounts, valid and invalid signer identities, and multi-account Batch construction.

## How close to activation it was

The disclosure report records that the amendment "was in its voting phase and had not been activated on mainnet". The ledger record is more specific, and it is the most consequential fact in this review.

`Batch` crossed the 80 percent threshold and started its fourteen-day activation countdown at ledger 102,357,249, which closed at 18:33:40 UTC on 19 February 2026 — the day the flaw was disclosed. It lost majority at ledger 102,358,273, closed at 19:40:12 UTC: one hour, six minutes and thirty-two seconds later. Against the fourteen days required, the countdown stood at 1h 6m.

Both events are `EnableAmendment` pseudo-transactions in the ledger itself, flagged `tfGotMajority` and `tfLostMajority` against amendment ID `894646DD…5812FB6`, so neither depends on a third-party tracker:

Source: [ledger 102,357,249, tfGotMajority](https://livenet.xrpl.org/ledgers/102357249) · [ledger 102,358,273, tfLostMajority](https://livenet.xrpl.org/ledgers/102358273) · [XRPL Vulnerability Disclosure Report](https://xrpl.org/blog/2026/vulnerabilitydisclosurereport-bug-feb2026)

Two things follow.

The first is about the margin. The ledger stores the record of a majority, not the vote count that produced it, so the exact count at that flag ledger is not recoverable from public ledger state. What can be said is that the threshold was crossed and then lost inside an hour of validators being asked to vote against it, which is the behaviour of a vote held at the line rather than comfortably above it.

The second is about which control was doing the work. Had the majority held, activation would have fallen fourteen days later, on 5 March 2026. The disclosure arrived on the day the clock started. The mechanism standing between this flaw and the network was therefore time, not process — and the timing was luck. A disclosure three weeks later would have found the amendment live, with the signer bypass already available to anyone who read the diff.

One sentence in the disclosure report sits awkwardly against this. It states that "even before this bug was reported, the `Batch` amendment was disabled due to extra caution around ensuring the `fixBatchInnerSigs` amendment activated first." An amendment that was disabled did not stop being voted for, and did not stop crossing the threshold on 19 February. Caution about amendment ordering existed; it was not the control that stopped this.

## Interaction between PR #5060 and PR #6069

The vulnerability was not just a single typo in isolation. It appears to have emerged from the interaction of two changes.

### PR #5060: original Batch implementation

PR #5060 introduced the original Batch implementation. It was a large change: 114 commits, 69 changed files, and more than 6,000 added lines. It was merged into `develop` on 23 May 2025. The public PR record shows CI and Codecov activity, with patch coverage reported at about 94%.
Source: [XRPLF/rippled PR #5060](https://github.com/XRPLF/rippled/pull/5060)

The vulnerable signer-validation logic appears to have been introduced in this implementation. However, the vulnerability was not immediately exposed because another condition caused inner transaction signature handling to behave differently from the intended final Batch design.

### PR #6069: `fixBatchInnerSigs`

PR #6069 addressed inner Batch transaction signature handling. Its purpose was to ensure that inner Batch transactions were not treated as having valid signatures, because inner transactions are not directly signed in the normal way. It was merged on 10 January 2026, had two public approvers, and was labelled as an amendment-related change.
Source: [XRPLF/rippled PR #6069](https://github.com/XRPLF/rippled/pull/6069)

From a design perspective, the intent of `fixBatchInnerSigs` was reasonable: inner transactions should not be validated as if they were ordinary independently signed transactions. But once that redundant or accidental protection was removed, the security of the design depended fully on `BatchSigners` validation. The earlier early-return bug in the signer loop then became exploitable.

This is an important lesson: a change can be locally correct and still expose a latent flaw elsewhere in the trust boundary. Security review needs to examine not only the immediate diff, but also the assumptions that become newly relied upon after the change.

## What the public record shows was done well

The public record should not be read as showing a lack of engineering effort. Several positive practices are visible.

### Functional specification

The XLS-0056 specification defined the core transaction model, execution modes, inner transaction structure, and various validation conditions. It addressed practical concerns such as duplicate transactions, nested batches, fee handling, and the distinction between outer and inner transaction metadata.
Source: [XLS-0056 specification](https://xls.xrpl.org/xls/XLS-0056-batch.html)

### CI and code coverage

The main implementation PR had CI checks and Codecov reporting. The Codecov report on PR #5060 showed high patch coverage. This indicates that tests existed and that parts of the changed code were exercised.
Source: [XRPLF/rippled PR #5060](https://github.com/XRPLF/rippled/pull/5060)

However, code coverage is not the same as security coverage. It can show that code ran, but not that adversarial combinations were tested.

### Functional and performance testing

Public testing reports appear to have exercised Batch functionality and performance characteristics. That kind of testing is useful and necessary. It helps validate whether the feature behaves as designed under expected use.

The gap is that functional and performance testing do not, by themselves, validate whether an attacker can violate the authorization model.

## What is not publicly visible

The most important finding is not that security work definitely did not happen. The correct finding is narrower: several security activities that would normally be expected for a high-impact consensus amendment are not visible in the public record.

### No public threat model

No public threat model was found for the Batch amendment. A useful threat model would likely have treated the outer/inner transaction split as a trust boundary and asked questions such as:

* Who is authorized to include each inner transaction?
* What exactly does each `BatchSigner` prove?
* What happens if a signer account does not yet exist?
* What happens if a signer is duplicated, omitted, ordered differently, or malformed?
* Can signer validation ever return success before all required signers are checked?
* Which code paths are relied upon once inner transactions are no longer directly signature-checked?

These questions are not exotic. They follow directly from the Batch design.

### Status against the XLS template

One framing qualification matters for anyone reading this as a compliance failure. XLS-0001, which makes a `Security Considerations` section mandatory, was proposed on 22 September 2025 and merged on 2 December 2025. The Batch specification predates it by more than a year: the string does not appear in any revision of the specification, or anywhere in its directory history.

XLS-0001 grandfathers specifications that were already merged. Appendix B.4 states that existing XLSes "will be grandfathered in for now", with the expectation that someone will later bring them into line, and Appendix B.3 preserves the numbers already claimed. So the absence described above is a matter of timing rather than fault: the specification was written before the requirement existed, and the clause is explicit about that case. It remains a fact about the specification, and therefore about what validators could read before voting.

Two things follow. Under the current process the same specification would be rejected at `Draft`, because §4.3 states that "XLS submissions missing the `Security Considerations` section will be rejected". And the vulnerability was found in February 2026, two months after the rule came into force, in a specification that never had to satisfy it. The rule arrived too late for Batch, and Batch's own record was never backfilled: the specification still has no security section today.

Source: [XLS-0001 §4.3 and Appendix B](https://github.com/XRPLF/XRPL-Standards/blob/master/XLS-0001-xls-process/README.md)

### No public adversarial signer-validation matrix

No public test matrix was found that systematically combined:

* existing signer account vs non-existent signer account;
* valid signing key vs invalid signing key;
* signer first, middle, or last in the `BatchSigners` array;
* single-account Batch vs multi-account Batch;
* each Batch execution mode;
* malformed, duplicate, missing, or extra signer entries.

A compact matrix of this type would likely have exposed the early-return bug. At minimum, it would have forced the code to demonstrate that all signers were validated in all positions.

### No public security review gate before voting

The Batch amendment reached the validator voting process before the disclosed vulnerability was found. The public record does not show a dedicated security review gate or security sign-off before voting began.

That matters because the XRPL amendment process is intentionally conservative once an amendment activates. A pre-voting security gate is therefore the natural point at which high-impact authorization and consensus changes should receive adversarial review.

### No public evidence of amendment-scoped adversarial testing on Devnet

XRPL Devnet exists as an experimental feature environment, and Batch was available there before mainnet activation. The 3.1.1 release notes state that Devnet required a reset because Batch was set to unsupported in version 3.1.1, otherwise validators running the new version could become amendment blocked.
Source: [rippled 3.1.1 release notes](https://xrpl.org/blog/2026/rippled-3.1.1)

This means there was an opportunity to test Batch before mainnet activation. However, no public evidence was found of an amendment-scoped adversarial testing campaign against Batch on Devnet, nor of a targeted bug bounty for the Devnet-enabled amendment before validator voting.

### No public evidence of security-specific SAST rules for this class of bug

The public repository shows C++ linting and ordinary CI activity, but no public configuration was found for security-specific static-analysis rules targeted at authorization loops, signer validation, or consensus-critical authentication boundaries.

Generic static analysis may not catch this class of flaw. A `return tesSUCCESS` inside a loop is valid C++. A domain-specific rule, however, could flag success returns inside functions whose purpose is to validate multiple signers or multiple authorization subjects.

The stronger recommendation is not “install a tool and assume safety”. It is: consensus-critical code should have domain-specific static checks for security invariants that are repeatedly relied upon by the protocol.

## PR review observations

The public PR trail suggests that Batch was reviewed by knowledgeable protocol contributors. That is valuable. But for this kind of change, protocol review and security review should not be treated as equivalent.

### Large implementation PR

A change of that shape is hard to review deeply: new transaction semantics, new signing behaviour, ledger metadata, tests and protocol rules all arrived in one package.
Source: [XRPLF/rippled PR #5060](https://github.com/XRPLF/rippled/pull/5060)

For future amendments, it may be safer to require explicit decomposition:

1. specification and threat model;
2. parsing and serialization;
3. validation and authorization;
4. execution semantics;
5. metadata behavior;
6. tests and adversarial cases;
7. activation wiring.

The signer-validation path should receive its own focused review.

### `fixBatchInnerSigs` changed the active trust boundary

That made the design internally consistent, and increased reliance on `BatchSigners` validation in the same move.
Source: [XRPLF/rippled PR #6069](https://github.com/XRPLF/rippled/pull/6069)

A security-sensitive review would ask: “What validation layer is being removed or bypassed, and what validation layer is now solely responsible?” In this case, the answer was: direct inner transaction signature checks were no longer protective, so `checkBatchSign` needed to be demonstrably correct.

### Self-merge should be avoided for consensus-security changes

The public PR record shows that PR #6069 had approvers before merge. Therefore, it would be too strong to say there was no independent review at all. But for consensus-security changes, especially changes involving authentication or signature validation, it is reasonable to require stricter controls:

* the author should not merge their own security-sensitive amendment PR;
* at least one reviewer should be explicitly assigned to security review;
* security sign-off should be recorded separately from ordinary code approval;
* unresolved uncertainty about exploitability should block merge until resolved.

This is not a criticism of any one contributor. It is a process recommendation for reducing systemic risk.

## Test network implications

The Batch incident also highlights a structural issue in amendment validation.

XRPL Testnet intentionally mirrors mainnet amendment status. XRPL documentation has previously explained that, after a 2020 Testnet amendment incident, new amendments should be vetoed on Testnet until they gain majority on Mainnet. That means Testnet is not naturally positioned as a pre-production security gate for new amendments.
Source: [XRPL Testnet amendments incident, 2020](https://xrpl.org/blog/2020/testnet-amendments-rippled-1.5.0)

Devnet is closer to a pre-activation feature environment because amendments can be force-enabled there. But Devnet appears to be positioned primarily as a development and experimentation network rather than a formal security validation gate.

For a high-impact amendment, the release path should ideally include a named pre-voting security phase:

1. amendment available on Devnet;
2. adversarial test plan published;
3. targeted bug bounty opened against the amendment;
4. validator operators notified of the specific security properties being tested;
5. test results and known limitations published;
6. only then should the amendment enter mainnet voting.

The Batch issue was discovered before activation, which is a good outcome. But the discovery appears to have occurred late in the process, during the voting window, rather than as the result of a formal pre-voting security gate.

## Impact assessment

The impact is unauthorised transfer and ledger-state change from arbitrary victim accounts — the top category for a financial ledger, not a theoretical one.
Source: [XRPL Vulnerability Disclosure Report](https://xrpl.org/blog/2026/vulnerabilitydisclosurereport-bug-feb2026)

It is reasonable to describe the issue as a critical authentication bypass affecting unsigned inner Batch transactions. It is also reasonable to say that the potential blast radius was ledger-wide because the vulnerable authorization path was part of a proposed consensus amendment.

However, care should be taken with claims such as “universal account takeover”. The official report supports unauthorized inner transaction execution, including payments and state changes. Broader claims about all possible takeover paths should either be demonstrated with concrete transaction examples or framed as plausible implications rather than confirmed official findings.

A balanced formulation is:

> If activated, the vulnerability could have allowed unauthorized execution of Batch inner transactions on behalf of victim accounts. Depending on the inner transaction types accepted and the victim account state, this could have enabled fund theft and unauthorized ledger-state changes. The official disclosure confirms the issue as critical, but the amendment was disabled before mainnet activation and no funds were lost.

## Recommendations

### 1. Require a public security considerations section for every consensus amendment

Each XLS that affects authorization, signing, transaction ordering, ledger state, or consensus behavior should include a security section before implementation begins.

At minimum, it should cover:

* trust boundaries;
* attacker capabilities;
* authorization invariants;
* invalid and malicious inputs;
* failure modes;
* replay or ordering concerns;
* interaction with existing amendments;
* explicit “must never happen” properties.

### 2. Add an amendment security checklist before validator voting

Before an amendment enters validator voting, the maintainers should publish a short security-readiness checklist. For example:

* Threat model complete.
* Adversarial test matrix complete.
* Security-sensitive code paths identified.
* Domain-specific static checks run or consciously waived.
* Fuzzing or property tests run where applicable.
* Independent security reviewer assigned.
* Devnet adversarial testing completed.
* Known limitations documented.
* Validator-facing security summary published.

This does not need to be bureaucratic. A concise checklist would materially improve transparency for validator operators.

### 3. Treat signer validation as a named security domain

XRPL has many areas where signer identity, account existence, regular keys, master keys, multi-signing, delegate permissions, and amendment-specific authorization interact. These should be treated as a named security domain with reusable tests and static-analysis patterns.

For example:

* no success return before all required signers are validated;
* non-existent account cases must not bypass validation of other accounts;
* signer ordering must not affect authorization outcome unless explicitly specified;
* missing, duplicate, malformed, or extra signers must be tested;
* authorization logic must be invariant across transaction modes.

### 4. Add domain-specific static-analysis rules

Generic static analysis is useful, but insufficient for protocol authorization logic. XRPL should consider custom rules for patterns such as:

* `tesSUCCESS` return inside validation loops;
* success return before all members of a signer set are checked;
* early exits in functions named `check*Sign*`, `check*Auth*`, or similar;
* transaction application before authorization completion;
* inconsistent handling of non-existent accounts in signer contexts.

These rules do not need to prove correctness. Their purpose is to force human review of high-risk patterns.

### 5. Require adversarial test matrices for consensus amendments

For Batch-like features, tests should be organized around attacker behavior, not only expected behavior.

For signer validation, a minimum matrix should include:

* signer account exists / does not exist;
* signer key matches / does not match;
* signer appears first / middle / last;
* required signer omitted;
* extra signer included;
* duplicate signer included;
* valid signer followed by invalid signer;
* invalid signer followed by valid signer;
* single-account and multi-account Batch variants;
* all Batch execution modes.

The bug disclosed in February 2026 appears to fall squarely within this kind of matrix.

### 6. Create a formal Devnet security validation phase

Devnet should remain useful for experimentation, but high-impact amendments should have an additional labelled phase before mainnet voting:

* amendment enabled on Devnet;
* security test plan published;
* bug bounty scope expanded;
* validator operators notified;
* results summarized before voting.

This would give validators better evidence than “the feature works functionally” when deciding whether to signal support.

### 7. Separate functional approval from security approval

A PR can be functionally correct, well-tested, and still unsafe. For security-sensitive amendments, GitHub approval should distinguish:

* code correctness review;
* protocol semantics review;
* security review;
* test adequacy review;
* release/activation readiness.

The same person may be competent in more than one area, but the role should be explicit.

## Conclusion

The Batch vulnerability was caught before mainnet activation, and the emergency response prevented loss of funds. That outcome matters. The ecosystem avoided a potentially serious incident.

However, the public record suggests that Batch reached validator voting without enough visible evidence of structured adversarial security validation. The most important lesson is not that individual contributors made a simple coding mistake. The more important lesson is that a critical authorization bug survived ordinary functional review, CI, code coverage, Devnet availability, and validator-facing readiness signals.

For future XRPL amendments, especially those affecting signing, authorization, transaction execution, or ledger-state changes, the amendment process should include an explicit security validation gate before validator voting begins.

The practical standard should be:

> No consensus amendment should enter mainnet voting until its trust boundaries, authorization invariants, adversarial tests, and security review status are visible to validator operators.

That standard would not eliminate bugs. But it would make it much less likely that a critical authentication bypass reaches the final activation window before being discovered.
