# XRPL Security Contributions

**A security process can run, produce real findings, and still deliver them too late to be a gate. That is the claim these documents set out to evidence, and it is the one that surprised me.**

The XRP Ledger's amendment mechanism is unusual in a way that should make assurance easier, not harder. Code is merged by maintainers and then activated only when validators vote for it, above 80 percent, for two consecutive weeks. That places a small, identifiable group between a change and the value it touches, which is exactly where evidence belongs and exactly where it has to exist before the vote rather than after activation.

Three case studies test that proposition against the public record. [XLS-0056 Batch](XLS-0056-secure-dev.md) is the case where the controls are absent: no threat model, no adversarial signer matrix, no security gate before voting, and an authentication bypass that started its fourteen-day activation countdown on the day it was disclosed, then lost majority sixty-six minutes later. [XLS-0065 Single Asset Vault](XLS-0065-secure-dev.md) is the opposite and the more useful case: a dedicated audit, a $200,000 attackathon with 131 researchers, an internal red team, independent community testing, on-ledger invariants and formal verification. Every control was real, every one ran against code that had already merged, and the findings arrived as six later fix amendments, two of which are still outstanding. [XLS-0066 Lending Protocol](XLS-0066-secure-dev.md) adds the third shape: controls present, the diff-based re-audit trailing the merge, and the findings remediated in releases shipped after the amendment was marked supported.

December 2026 removed the comfortable reading of all three. Lending and vault had the full treatment and were still pulled days into an activation countdown, voiding activation dates of 9 and 11 December, because the final formal-verification round found issues. The controls worked. The sequencing made the finding arrive after the decision it was supposed to inform. And the specification that was meant to constrain the implementation turned out to have been written from it, which is a fourth failure mode and the most transferable one, because it applies to any protocol that keeps a specification repository beside its code.

I am a security architect: twenty years across commodities exchanges, payment networks, investment banks, retail banks, telecoms and government, doing the secure SDLC, threat modelling and architecture governance work that keeps trading systems from having very bad days. I also hold XRP, bought in 2017, which is both why I started reading PRs and a conflict worth pricing in. These are personal assessments rather than mandates, and they are offered in the spirit of the ledger itself: fork them, challenge them, improve them.

## What's here

Everything below is derived from public artefacts — pull requests, release notes, specifications, vendor audit pages, disclosure reports, amendment state. Nothing relies on access to internal process.

| Document | The question it answers | Words | Last updated |
|---|---|---|---|
| [XLS-0056 Batch: Security SDLC Analysis](XLS-0056-secure-dev.md) | What does an amendment look like when the security controls are simply absent? | 3.9k | Jun 2026 |
| [XLS-0065 Single Asset Vault: Security SDLC Analysis](XLS-0065-secure-dev.md) | What happens when every control exists but each one runs after the code has merged? | 5.6k | Dec 2026 |
| [XLS-0066 Lending Protocol: Security SDLC Analysis](XLS-0066-secure-dev.md) | What happens when the controls exist, the re-audit trails the merge, and the findings land after support? | 3.4k | Dec 2026 |
| [How Much Is at Stake on the XRP Ledger?](XRPL-How-much-is-at-stake.md) | What is on the ledger, and what does that require of the institutions using it? | 4.6k | Mar 2026 |
| [XRPL Protocol: STRIDE Threat Model](XRPL-STRIDE-Threat-Model.md) | What are the threats, who mounts them, and where do the chains form? | 5.0k | Mar 2026 |
| [XRPL Supply Chain Security Analysis](XRPL-Supply-Chain-Security-Analysis.md) | What are the four supply chains into a validator, and what has already gone wrong in them? | 2.8k | Mar 2026 |
| [XRPL Amendment Security Governance](XRPL-Release-Governance.md) — v3.2 | What evidence should exist before a validator is asked to vote, gate by gate? | 10.4k | Dec 2026 |
| [How Much Assurance Should an Amendment Require?](XRPL-How-much-assurance-should-an-amendment-require.md) | What must an amendment prove before it activates, and what does a bank's release process produce that this one does not? | 5.4k | Dec 2026 |

About 42,000 words in total. No document assumes you have read another, but three of them build on each other, and the reading paths below say which.

## Where to start

**If you are a validator or UNL operator** — [How Much Assurance Should an Amendment Require?](XRPL-How-much-assurance-should-an-amendment-require.md) is written to you as its addressee: what an amendment should have to prove before it activates, why the upgrade is the first gate and the vote the second, and what a bank's release process produces that this one does not. [Gate 5 of the governance proposal](XRPL-Release-Governance.md#gate-5-structured-evidence-for-validators) is the checklist form of it, and the [vault case study](XLS-0065-secure-dev.md) is the worked example of a vote withdrawn for exactly those reasons. Its findings table is two minutes; the whole document is half an hour.

**If you work on `rippled` or the XLS process** — [Gates 2](XRPL-Release-Governance.md#gate-2-code-review-with-separation-of-duties), [3](XRPL-Release-Governance.md#gate-3-adversarial-testing-not-just-functional-testing) and [7](XRPL-Release-Governance.md#gate-7-release-integrity) are repository settings and testing practice that need nothing from the standards process. The vault's [section on why the specification is written second](XLS-0065-secure-dev.md#why-the-specification-is-written-second-and-what-can-be-written-first) is the part I would argue with hardest if I were you.

**If you are assessing the XRPL from outside** — read [How Much Is at Stake on the XRP Ledger?](XRPL-How-much-is-at-stake.md) first for the exposure, then the assurance question for what would be proportionate to it. The governance proposal assumes both, and is written for people inside the process.

**If you want the threat picture** — the [STRIDE model](XRPL-STRIDE-Threat-Model.md) maps 22 threats to MITRE ATT&CK, AADAPT and ATLAS, and is the document most in need of contributors who know the system better than I do.

## Method and limits

Each case study reviews the public record only, and each closes by mapping its findings to the gates in the governance proposal. Where the record is silent, the documents say "not publicly visible" rather than inferring absence. That distinction matters and it is deliberate: the absence of a public artefact is not proof that no work happened, it is proof that a validator could not have seen it. The November 2026 formal-verification findings are the current example — unpublished, uncharacterised, and treated as unknown throughout.

I am not a `rippled` contributor. I do not have access to internal processes, private review threads, non-public audits or CI. There is context I am missing that would change parts of this analysis, and where someone has shown me the artefact I missed, the documents have been corrected and the correction recorded. If something here is wrong, I would genuinely like to know.

The XRP Ledger has earned its place in the financial system through technical innovation and a decade of reliable operation, and the developers, validators and contributors who built it deserve credit for that. These documents address process gaps, not people. If one self-merge gets blocked, or one threat model gets written because of them, it was worth the effort.

## Status

| Date | What changed |
|---|---|
| Mar 2026 | First drafts: threat model, supply chain, the assurance narrative, and the TradFi benchmark. |
| Jun 2026 | Batch case study, written after the February disclosure. |
| Dec 2026 | Three events separated from one: merge, build and activation. Gate 7 added for release integrity; Gate 2 re-based on the measured review record. |
| Dec 2026 | Vault and lending case studies, after the 1 December withdrawal. Derivation direction added as a failure mode, with V10–V12 and Recommendations 8 and 9. |
| Dec 2026 | Release and adoption added to the assurance question: an amendment arrives inside a build, and the protocol enforces the upgrade even though no process governs it. The security-review claim narrowed to "before a vote". |

## Using these documents

Released under [CC0 1.0](LICENSE): public domain, no permission needed to quote, fork, republish or build on any of it. Attribution is welcome but not required.

If you need a citation:

> Lethaby, C. (2026). *XRPL Amendment Security Governance*, v3.2. GitHub: vinylwasp/XRPL-contribs.

Corrections are the most useful thing you can send. A pull request, an issue, or a message with the artefact I missed — all three work, and the record of what changed is kept in each document.

## Contact

- X: [@vinylwasp](https://x.com/vinylwasp)
- LinkedIn: [Chris Lethaby](https://www.linkedin.com/in/chris-lethaby-3875251/)

*Chris Lethaby (Vinylwasp) · March 2026, updated December 2026*
