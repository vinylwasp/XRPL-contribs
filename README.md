# XRPL Security Contributions

## Why These Documents Exist

I have held XRP since 2017 and have been a quiet member of the community ever since. Professionally, I have spent 20+ years as a security architect across commodities exchanges, payment networks, investment banks, retail banks, telecoms, and government: the kind of secure SDLC, threat modelling, and architecture governance work that keeps trading systems from having very bad days.

When the XLS-0056 Batch vulnerability dropped in February 2026 (an authentication bypass one validator vote from going live on mainnet), I read the PRs, recognised the patterns, and decided to contribute rather than just observe. Self-merges on security-critical code, closed review loops, no threat model, no adversarial test cases: these are solved problems in every regulated exchange I have worked at. The XRPL just has not adopted them yet.

The December 2026 withdrawal of the lending votes widened the question. Those amendments had been audited, hunted, fuzzed, independently tested and formally modelled, and they still had to be pulled two weeks into an activation countdown. So the problem is not only that a process is missing. It is that a process can exist, produce real findings, and still deliver them too late to be a gate. That distinction runs through the case studies below.

These documents are offered in the spirit of the XRPL itself: open, transparent, and available for anyone to fork, challenge, or improve. If even one self-merge gets blocked or one threat model gets written because of this, it was worth the effort.

## Documents

### Case Studies

Three amendments, one question: what evidence existed before validators were asked to vote? Each document reviews the public record only, and each closes by mapping its findings to the gates in the governance proposal.

| Amendment | What the case shows |
|---|---|
| [XLS-0056 Batch](XLS-0056-secure-dev.md) | **Controls absent.** No threat model, no adversarial signer matrix, no pre-voting security gate. A critical authentication bypass survived eight months, CI, coverage and devnet. |
| [XLS-0065 Single Asset Vault](XLS-0065-secure-dev.md) | **Controls present, sequenced late.** A dedicated audit, a $200k bounty with 131 researchers, an internal red team and formal verification — all against merged code, with the findings arriving as six later amendments. |
| [XLS-0066 Lending Protocol](XLS-0066-secure-dev.md) | **Controls present, disclosure late.** The largest implementation in the series merged self-merged with zero approvals; the diff-based re-audit trailed the merge; its findings were remediated in releases shipped after the amendment was marked supported. |

The Batch analysis carries an [independently verified accuracy note](XLS-0056-secure-dev.md#verification-note-2026-03-25-accuracy-review): every factual claim checked against primary sources (GitHub API, official XRPL blog).

### Security Posture and Threat Analysis

- **[How Secure Should the XRPL Be?](XRPL-How-secure-should-it-be.md)** - A narrative executive summary comparing the XRPL's security posture to TradFi infrastructure (Visa, SWIFT, DTCC, NYSE), examining the assets the protocol protects and the governance gap between where it stands and where it needs to be.

- **[XRPL STRIDE Threat Model](XRPL-STRIDE-Threat-Model.md)** - A structured STRIDE analysis of the XRPL protocol and `rippled` implementation, with threat actor profiles, 22 threats mapped to MITRE ATT&CK, AADAPT, and ATLAS frameworks, critical attack chains, and prioritised recommendations. Open for community contribution.

### Supply Chain

- **[XRPL Supply Chain Security Analysis](XRPL-Supply-Chain-Security-Analysis.md)** - Maps the three supply chains (consensus node, client libraries, specifications), analyses the xrpl.js npm compromise (April 2025), examines dependency risks, single-platform concentration, version pinning strategy, and provides a validator verification checklist.

### Governance

- **[XRPL Amendment Security Governance](XRPL-Release-Governance.md)** - **v3.1.** Seven gates for amendments, from specification through validator voting to the twelve months after activation. Every gate is anchored twice: to a published practice clause (NIST SSDF v1.1, OWASP SAMM, the NCSC's eight secure development principles, CISA Secure by Design, ENISA's supply chain guidance and SLSA v1.2), and to the clause of [XLS-0001](https://xls.xrpl.org/xls/XLS-0001-xls-process.html) it either satisfies or fills. The document carries a clause-level conformance matrix and a gate-by-gate mapping to the standards process, rather than a list of framework names. Designed for XRPL's unique architecture (maintainer-built code, validator-governed activation), and for the fact that amendments now form a parent/child graph. Community proposal, not a mandate.

- **[XRPL vs TradFi Governance Comparison](XRPL-vs-TradFi-Governance-Comparison.md)** - A structured comparison of XRPL amendment governance against release and change management practices at Visa, SWIFT, the DTCC, and NYSE/ICE.

## Context

These are a mix of analysis, threat modelling, and one concrete governance proposal. None are mandates. They represent my personal assessment based on publicly available information: PRs, amendment discussions, vulnerability disclosures, the `rippled` repository's CI pipeline, GitHub Discussions, and protocol documentation. I am not a `rippled` contributor, I do not have access to internal processes or communications, and there may be context I am missing that would change parts of this analysis. If something here is wrong, I would genuinely like to know.

Where a case study relies on something that is not public — the defects found by formal verification in November 2026, for instance — it says so rather than inferring. The absence of a public artefact is not proof that no work happened; it is proof that a validator could not have seen it.

The XRPL has earned its place in the financial system through technical innovation and a decade of reliable operation. The community of developers, validators, and contributors who built it deserve credit for that. These documents address process gaps, not people.

## Get in Touch

If you want to discuss any of this, disagree with something, or point out where I have got it wrong:

- X: [@vinylwasp](https://x.com/vinylwasp)
- LinkedIn: [Chris Lethaby](https://www.linkedin.com/in/chris-lethaby-3875251/)

*Chris Lethaby (Vinylwasp), March 2026 · updated December 2026*
