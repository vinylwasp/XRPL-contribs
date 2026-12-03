# How Much Assurance Should an Amendment Require Before It Activates?

**Date:** 2026-03-05 (updated 2026-12-03)
**Author:** Chris Lethaby (Vinylwasp), with Hermes + Deepseek4.1 Flash 1017
**Audience:** UNL operators and voting validators — the addressee of everything below. Also amendment authors, XRPLF, and institutional adopters, who read the same evidence for their own reasons
**Status:** Discussion
**Companions:** [XRPL Amendment Security Governance](XRPL-Release-Governance.md) — the gates, which are the assurance schedule this document argues for · [How Much Is at Stake on the XRP Ledger?](XRPL-How-much-is-at-stake.md) — exposure, which is the measure assurance has to be proportionate to

**Framing note (2026-12-02):** This document originally asked whether XRPL governance resembles the governance of a bank, an exchange or a central securities depository, and answered that it does not. That comparison is retained below and unchanged in substance, but the question it was serving was the wrong one. Whether a system is secure *enough* is a judgement the development process reaches by weighing threats, obligations and cost; it is not a verdict an outside party can deliver, and asking for one turns the argument into a dispute about whether the ledger is safe rather than about what its process produces. This version leads with the question the comparison was always fitted to answer. This version also shortens the document: the traditional model is described once, in prose; the enumeration of control functions appears once, in 3.1, instead of three times; and the sections that restated each other are merged.

**Update (2026-12-03):** the chain from release to activation is now in the argument rather than assumed. Section 2.2 establishes the release as the first gate, because an amendment is carried in by an operator installing a build; voting opens at the first install rather than at any quorum, and for amendments with a default yes vote the install *is* the vote. Two claims are narrowed: "no security review" is now stated as no review *before a vote* — the bug bounty and the attackathons are real, and the finding that stopped Batch in September came from one — and the "six domains" reference is corrected to the eight gates the framework defines.

---

## The Question

An amendment is not a release, but it arrives in one. The release ships the code with the amendment switched off; the network turns it on later. That sequence is not really a choice the operator makes. To stay in consensus they must run a build the protocol will accept, and once an amendment is enabled a server without its code is *amendment blocked*: it cannot determine ledger validity, submit transactions or take part in consensus, whatever it voted. Declining the build is declining to be a validator.

So the question is not whether to run the code. It is whether it is reasonable to ask operators to install production binaries that carry disabled consensus changes, with no assurance attached to them, and to leave that assurance to a vote that may already be gathering by the time they have installed it. The release is the last point at which evidence can reach the people who have to act on it.

What every account inherits is the state change. Issuers, holders and integrators live under the new rules whether or not they upgraded and whether or not anyone asked them. The vote is revocable until it closes. The activation is not revocable at all.

That asymmetry creates one obligation and only one: **the party who decides whether to activate must be given the evidence to decide.** Everything else in this document — the comparison with banks, exchanges and CSDs, the control functions, the framework — is downstream of that sentence.

So the question is not *is the XRPL secure?* It is: **what should the development process produce, for whom, and by when, before an amendment activates?**

Four parts of that question do the work.

**Produced by the process, not asserted about it.** "Has been reviewed" is not assurance. Assurance is an artefact that could have come out the other way: a threat model naming the adversary and the asset, a test matrix whose cases fail if the code is wrong, a review record of who read what and what they could not resolve. If nothing in the pack could have contradicted a decision to ship, the pack is decoration.

**For whom.** One addressee: the operator who signs the vote. Everyone else reads the same pack for their own reasons, which is an argument for publishing it once rather than writing three documents:

| Reader | What they take from it | When |
|---|---|---|
| **UNL operators and voting validators** — the addressee | Whether the change has been scrutinised enough to install, and then to let activate: threat model, adversarial test results, review record, unresolved concerns | Before the release ships |
| Issuers, holders and integrators | What changes under them, and what they can do about it. They cannot decline the change, only prepare for it, mitigate it, or exit | Before activation lands |
| Supervisors, auditors and counterparties | Whether the process that produced the pack worked, tested after the fact | On request, while the change is live |

**By when.** Evidence delivered after activation is a post-mortem, not assurance. Evidence delivered after the release is nearly as late: by then the tally is open and, for amendments that vote yes by default, operators are casting votes with the install. The release is the last point at which the evidence can still change what gets installed.

**Published, not private.** There is a version of this ask that costs nothing and is worth nothing: briefing validators privately, or letting the largest operators see what smaller ones do not. Confidence is not assurance. Private evidence cannot be compared across amendments, tested by anyone outside the room, or held to account once the relationship that produced it ends. The obligation is to publish, and to address the publication to the decider — which, here, means the operator running a trusted validator.

## Why This Question and Not the Other One

"Is the XRPL secure enough for what it carries?" cannot be answered by the people asking it: security sufficiency is a judgement the development process makes, threat by threat, with a cost attached to every control. Outsiders can challenge it; they cannot make it. Asking for a verdict anyway produces two dead ends — the critic is told that a decade of uptime settles the matter, or is heard as calling the ledger insecure, which is a claim nobody can support and nobody needs to make.

What the process produces, and to whom it gives it, is observable, comparable and falsifiable, and the answer holds whatever view one takes of the ledger's safety. A process that produces no artefacts is not thereby insecure. It offers nothing to check — a different complaint, and a more tractable one. None of it needs a new authority: the artefacts are producible by the people already doing the work, against a standard they already know — evidence before deployment, proportionate to exposure, addressed to the party that bears the consequence.

## Proportionate To What

Assurance is not an absolute, and the regulatory vocabulary is uniformly proportionate: the same instruments require more of a systemically important settlement system than of a small payments processor. So "how much assurance" needs a measure of exposure, and there are two.

The first is **blast radius**: what one activation touches. It is not the ledger's market capitalisation. It is the number of accounts whose rules change together, the issuers who cannot opt out, the supervisors who will ask an institution why it adopted the change, and the absence of a way back. A measure of that is set out in the companion exposure document.

The second is **reversibility**, which is what separates this ledger from every comparator used below. A bank that ships a bad release can roll it back inside a change window. An amendment cannot be rolled back at all: the remedy is a further amendment, itself requiring a vote, itself irreversible. That is why the assurance obligation here is not one control among many. The cost of a missed defect is paid permanently, by parties who had no part in the decision.

## How to Read What Follows

Section 1 describes how a bank releases software and section 2 how this ledger does. Section 3 sets the two side by side, artefact by artefact; it is the evidence, and everything after it is about what to do with the gap. Section 4 says why the bank's structure cannot simply be copied, section 5 what has changed underneath to make the gap matter, and section 6 what can be borrowed without a central authority. Section 7 is written to the operator: what to ask for, and what to do when it is missing.

---

## 1. How a bank releases software

A regulated institution cannot ship a change because an engineer thinks it is ready. Four groups of people have to be satisfied before it goes out, and the first three can stop it outright.

| Group | Who is in it | What it can do to a release |
|---|---|---|
| First line | Engineering, IT operations, security operations, change management | Block it. An unresolved critical finding, a failed readiness review, or an operations team that will not support what it cannot monitor |
| Second line | Risk, compliance, information security governance, enterprise risk | Escalate or refuse. Accept the residual risk, or send it upward |
| Third line | Internal audit, external audit, the board's audit committee | Test the process, qualify the opinion, and hold a named executive to it |
| Outside | Regulators, payment scheme operators, standards bodies, statute | Impose requirements, fine, restrict activity, revoke a licence |

Any one of them can stop a release, and none of them answers to the others. The parties are independent, they report to different people, and each can catch what the rest missed. A developer cannot overrule the security team. The security team cannot overrule the change advisory board. The release manager cannot deploy something that operations has refused to run at three in the morning.

Two consequences follow. The default is **do not deploy** until every gate has passed, so the burden of proof sits with whoever wants the change. And the decision is made on evidence: a threat model, static analysis output, a penetration test report, a test summary, a rollback plan, a risk assessment with a number attached. Nobody in that chain is asked to take the change on trust, because nobody in that chain is close enough to the code to be able to.

That is the standard an amendment is competing with.

## 2. How the XRPL releases one

### 2.1 Two phases, one of them decentralised

Development is open. Anyone can write an XLS specification, open a pull request against `XRPLF/rippled`, or review someone else's work. In practice the repository is maintained by a small team, mostly Ripple employees, and they hold merge authority.

Activation is a different system. An amendment ships in a release switched off, and does nothing until trusted validators' votes — often cast by default, at install — cross the threshold. At more than 80% of them, held for two weeks, it activates. From that moment it is part of the protocol, and the only way to remove it is another amendment.

Only the second phase is decentralised. The first is an ordinary open-source repository with a concentrated maintainer group. Which is why the interesting question is not who writes the code, but what the people who switch it on are given.

### 2.2 The release is the first gate

An amendment reaches an operator inside a release. They take it as a source build, or as a package from Ripple's repositories, on their own schedule. Nothing in the current process gates that step: no notice beyond a release note, no evidence pack, no test requirement, no attestation, and no binary on the GitHub release page at all — 3.2.1, 3.3.0, 3.4.0 and 3.4.1 each carry zero assets (GitHub API, read 2026-12-03).

**Voting starts at the first install, not at a quorum.** There is no install counter anywhere in the protocol. Votes travel with every validation message and are tallied on flag ledgers, every 256th ledger. A validator that installs a build containing the amendment can vote on its first validation after restart — the same day, before any of its peers have upgraded.

**And installing can be voting.** If the operator has not configured a vote, "the server uses a default vote defined by the source code", and that default "can change between software releases" ([xrpl.org](https://xrpl.org/docs/concepts/networks-and-servers/amendments)). For bug-fix amendments it is yes. A validator that upgrades and decides nothing has voted, in the same action that put the code on the machine.

So the vote is not a moment at which validators sit down and consider what they have been given. It is a tally that opens the moment the first operator installs, and accumulates while everyone else is still reading the release notes. The only point at which evidence can still change what happens is the release itself.

What the protocol does enforce is the consequence, and it enforces it harder than it enforces any vote:

> When an amendment is enabled, servers running earlier versions of `xrpld` without the amendment's source code no longer understand the rules of the network. Rather than guess and misinterpret ledger data, these servers become **amendment blocked** and can't: determine the validity of a ledger; submit or process transactions; participate in the consensus process; or vote on future amendments.

The same page is explicit that "the voting configuration of an `xrpld` server has no impact on it becoming amendment blocked". A vote cannot save a server that did not upgrade.

Operators move quickly, and together. On 2026-12-03 all 35 validators on the UNL were running 3.4.1. Of the 172 validators outside the UNL, 28 were already running a 3.5.0 release candidate or beta on a live network, against no published threat model or test record for what those builds contain, and 7 were on an older or unidentifiable version ([XRPScan](https://xrpscan.com/validators)).

That is the fact worth sitting with. The cohort adopts months before the tally closes, and it adopts without evidence. What is missing from this step is not discipline. It is an artefact — and this is where it belongs, because it is the last step at which anyone can still decline.

### 2.3 Open by design, concentrated in practice

The gap between the design and the practice is worth seeing in one place.

| Aspect | As designed | As it runs |
|---|---|---|
| Code contribution | Open to anyone | Mostly a small group of Ripple-affiliated developers; XLS-0056 involved one external developer and two Ripple engineers |
| Merge authority | Repository maintainers, who could be diverse | Concentrated among Ripple employees |
| Code review | Open to all contributors | In practice a closed loop: every Batch pull request was reviewed by the same three developers |
| Specification authorship | Open through the XLS process | Many XLS specifications are written by Ripple employees |
| Release coordination | Could be community-run | Ripple coordinates the binaries |
| Security review | Open to all | No standing review of an amendment before the vote; bounty programmes and attackathons find defects after the fact, not on a schedule the vote can use |
| Threat modelling | Open to all | Did not happen for any amendment until community members began producing them after XLS-0056 |

Concentration is not bad faith. Ripple has put by far the most engineering into the protocol, so it holds the pen. But it means the protocol inherits one team's habits. The self-merge, the closed review loop and the missing threat model in XLS-0056 were not protocol-level decisions. They were what that team did that quarter, and the protocol took them.

### 2.4 The vote is a tally, not a decision

In a bank, operations acceptance comes last. By the time a change reaches it the code has been read by a peer, tested by a security team, run against an adversarial matrix, assessed by a change board, risk-rated, compliance-checked and approved for release. Operations is confirming that it can run something already validated.

On the XRPL there is no equivalent moment. The vote is continuous: it opens when the first validator installs the build and closes by arithmetic, at more than 80% held for a fortnight. The operator is being asked to be code reviewer, security reviewer, risk manager, compliance officer, change manager and auditor for every amendment, usually as one job among several — and to be all of them in the interval between installing and the tally crossing, which may be days.

Nobody can do that competently. Section 3 sets out what each of those functions produces in an institution that has them, and what exists here instead.

The mechanism does still work as a brake when something forces it. In September 2026 Batch held a majority and was days from activation when a cross-version consensus defect was found; the operators holding votes withdrew them, the clock reset, and a fix amendment shipped first ([disclosure report](https://xrpl.org/blog/2026/vulnerabilitydisclosurereport-bug-20261009)). That worked because a defect was found and the vote holders were reachable — not because any step required them to be shown evidence.

### 2.5 What validators actually receive

A bank's control functions each get evidence shaped for their job. Security gets SAST output and penetration test reports. The change board gets impact assessments and rollback plans. Risk gets likelihood and impact.

A validator gets the specification, the source code, and a release note that names the amendment. That is the whole delivery: nothing further arrives at the vote, because there is no vote in the sense of a sitting. No threat model. No adversarial test results. No attestation. No risk assessment. No rollback plan. No operational guidance.

XLS-0056 reached the voting stage one vote short of activation with no evidence answering any of the eight gates the framework now defines. The operators voting on it were voting on trust.

### 2.6 It cannot be undone

A bad release can be rolled back inside a change window. A bad amendment cannot be rolled back at all. The remedy is another amendment, another vote, another irreversible step, shipped by an emergency release that depends on the same operators upgrading quickly.

That makes the vote closer to a board decision to adopt a technology standard permanently than to a release approval. An institution making a decision of that kind would expect a quantified risk assessment, independent assurance, legal review, a documented risk appetite and notice to its regulator. Operators make it with none of those.

## 3. What each side is required to produce

### 3.1 Assurance artefact mapping

Read each row as an artefact the traditional process is required to produce, and ask whether this one produces it. The decision rights behind those artefacts belong to sections 2 and 4; this table is about what is left on the table afterwards.

| Control Domain | Traditional FiServ | XRPL | Gap |
|---|---|---|---|
| **Development Controls** | | | |
| Secure coding standards | Defined and enforced | Informal; no published secure coding standard for rippled | Moderate |
| Code review (correctness) | Mandatory peer review with formal approval | Works in practice — 100 of the last 100 merges carried an approval, across the 500 merged 11 August to 1 December 2026 — but by convention: no `CODEOWNERS`, no readable rule, and no requirement that the approver is outside the feature team | Moderate |
| Code review (security) | Dedicated security reviewer, independent of feature team | Absent before a vote; bounty programmes and attackathons review code after the fact | Critical |
| Separation of duties | Enforced by tooling and policy; author cannot approve/merge own code | Not enforced; self-merges documented on security-critical code | Critical |
| **Testing Controls** | | | |
| Functional testing | Mandatory with coverage requirements | Exists; CI-based automated tests | Low |
| Security testing (SAST) | Mandatory for security-sensitive changes | Absent in public pipeline; clang-tidy runs but is not security SAST | High |
| Adversarial / negative testing | Required for security-critical paths | Absent; no adversarial test matrix requirement | Critical |
| Penetration testing | Required before major releases | Absent; no pen testing programme | High |
| Pre-production environment testing | Mandatory staging/UAT environment with soak period | Testnet exists but no governance process requires its use (pre-Gate 4) | High |
| **Change Management Controls** | | | |
| Change classification | Formal classification by risk/impact | Absent; no classification system (pre-framework) | High |
| Change Advisory Board | Cross-functional review and approval body | Absent; no equivalent | Critical |
| Impact assessment | Required for all changes; detailed for high-risk | Absent; no impact assessment process | Critical |
| Rollback planning | Mandatory documented rollback procedure | Absent; rollback is reactive (XLS-0056: emergency PR 2 days after disclosure) | Critical |
| Release scheduling | Coordinated with operations, business, and risk | Informal; maintainer discretion | Moderate |
| **Risk Management Controls** | | | |
| IT Risk Management | Dedicated function, risk register, risk appetite framework | Absent | Critical |
| Operational Risk Management | Dedicated function, scenario analysis, loss event tracking | Absent | Critical |
| Risk appetite statement | Board-approved statement defining acceptable risk levels | Absent; no risk appetite defined for protocol changes | Critical |
| Threat modelling | Required for security-sensitive changes | Absent; no threat model for any amendment (pre-framework) | Critical |
| **Oversight Controls** | | | |
| Information Security Governance | CISO / security governance function with policy authority | Absent; no security governance function | Critical |
| Compliance | Dedicated function assessing regulatory adherence | Absent; no compliance function for protocol changes | High |
| Internal Audit | Independent assurance function reporting to board/audit committee | Absent | Critical |
| External Audit | Independent third-party assurance (SOC 2, ISAE 3402) | Absent | High |
| Board / governance body oversight | Board/committee with defined accountability for technology risk | XRPL Foundation exists but has no governance authority over protocol | Critical |
| **Regulatory Controls** | | | |
| Regulatory oversight | Prudential and conduct supervision by financial regulators | Absent for the protocol itself | Structural: inherent to decentralisation |
| Regulatory reporting | Mandatory incident reporting, material change notification | Absent | Structural |
| Industry standards compliance | PCI DSS, ISO 27001, SWIFT CSP, SOC 2, etc. | Absent | High |

### 3.2 What the counts say

Thirteen of the twenty-six functions are absent outright. One works: functional testing, through CI. Three exist informally. Seven exist in a degraded or unevidenced form. Two are structural, because no regulator supervises the protocol and nobody has to be told when it changes.

Thirteen absent is not a score to argue about. It is a list of artefacts a validator could have been handed and was not.

## 4. Why the bank's structure cannot simply be copied

There is no employment relationship between the people who write `rippled`, the people who merge it, the XRPL Foundation, and the operators who activate it. Authority in a bank comes from a hierarchy: the security team can stop a release because the CISO's authority descends from the board and the developer's job depends on following the process. None of that exists here. When maintainers self-merged security-critical code in XLS-0056 there was nobody with standing to prevent it, and when a community member wrote "This doesn't seem right" there was nobody obliged to answer before the merge landed.

There is no governing body either. The XRPL Foundation administers and coordinates; it does not govern the protocol. That leaves the second and third lines homeless, because risk, compliance and audit all derive their authority from somebody they report to.

The absence of a centre is also the point. It is what makes the network censorship-resistant, and any framework has to work inside that. The remedy is not a central approver. It is information good enough for a sovereign operator to decide with.

What the model has that a bank does not is worth keeping. Governance has no single point of failure, so a captured or compromised function cannot force a change through. Every specification and every line of code is public, where a bank's audit findings are not. Participation is open, which is how an independent researcher with no connection to the project found the XLS-0056 vulnerability. None of that requires giving up evidence.

## 5. What changed underneath

### 5.1 The asset mix

The ledger is no longer a payments network with a token on it. It carries a settlement asset, a regulated stablecoin, tokenised Treasuries, commodity tokens, a DEX and AMMs, and custody primitives in escrows and multi-signature accounts.

| What it carries | Approximate size | What it would be, in a bank |
|---|---|---|
| XRP | $59.4bn market cap (2026-12-02) | Settlement asset |
| RLUSD on the ledger | $768.8m (2026-12-02) | E-money |
| Energy tokens (Justoken) | ~$861m | Commodity tokens |
| Tokenised Treasuries (Ondo, Guggenheim, OpenEden) | ~$300m | CSD and custody |
| Diamond-backed tokens (Ctrl Alt) | ~$280m | Commodity securities |

The rest is smaller and the same in kind: EURCV, the DEX, AMM pools, payment channels, NFTs. Each line, if a bank ran it, would sit under dedicated supervision, mandatory controls, independent audit and board oversight. The full measure, and what it implies for proportionality, is in the [exposure companion](XRPL-How-much-is-at-stake.md).

### 5.2 The regulatory perimeter

No regulator supervises the protocol. Regulators supervise entities, and the entities are arriving.

| Instrument | Where | Why it reaches the ledger |
|---|---|---|
| MiCA | EU | Regulates the stablecoin issuers and the service providers, who build on a protocol nobody regulates |
| DORA | EU | ICT third-party risk: an entity that depends on the ledger has to show the dependency is governed |
| NYDFS Part 200 | New York | RLUSD is regulated there, and the supervisor will ask about the infrastructure underneath it |
| Basel crypto standards | Global | Infrastructure risk feeds the capital treatment of bank holdings |
| FCA crypto regime | UK | A supervisory consideration for venues and stablecoin issuers |

The pressure is second-order and it is enough. A regulated entity has to show that what it depends on is adequately governed. If the protocol cannot survive that question, building on it gets harder every year.

### 5.3 Nobody is accountable

In a bank, accountability has names attached. The board answers for governance, the CISO for security control, the CRO for risk, and individuals under SM&CR for the decisions in their remit.

Here, nobody answers for anything. If a vulnerable amendment activates, the people who wrote it owe nothing to the operators who voted for it, the operators owe nothing to each other, and the maintainers owe the community nothing beyond reputation. If the development process is inadequate, no body defines adequacy. If risk is unmanaged, no function has a mandate to manage it.

That is the root cause of XLS-0056, and it is not incompetence. Nobody was responsible for requiring a threat model, so nobody required one. In an open-source project anyone *can* supply these controls. Nothing makes anyone *must*.

## 6. What can be borrowed

None of the missing artefacts needs a central authority. Each is something the people already doing the work can produce, and most map onto a gate in the [governance proposal](XRPL-Release-Governance.md).

| What a bank does | What this can do instead | Gate |
|---|---|---|
| A peer reviews the change, and a separate team reviews it for security | Required reviewers, no self-merge, and an independent security reviewer role | 2 |
| Static analysis plus a penetration test | SAST in CI, and an adversarial test matrix built from the threat model | 3 |
| Staging and UAT, with a soak period | Testnet validation with a soak period and a scoped bounty | 4 |
| The change board classifies the change and assesses impact | Change classes A/B/C/F, escalation rules and an impact assessment | 2 |
| Risk accepts what remains | Documented acceptance of unmitigated threats, signed by someone other than the spec author | 1 |
| A rollback plan before deployment | A disable strategy agreed before the vote opens | 6 |
| Internal audit tests the process | Post-incident retrospectives and community gap analysis | none |
| External audit attests to the controls | OpenSSF Scorecard, which covers repository hygiene and not governance | none |
| A supervisor examines the institution | Nothing available | — |

Four gaps do not close this way, and it is worth saying so plainly: no regulator supervises the protocol; nobody is bound to follow any of this; a governance failure carries no sanction beyond reputation; and nobody can see how amendments interact, because there is no single view of the risk surface.

## 7. What a validator should ask for

The framework moves evidence production to the people who do the work. Gates 0 to 4 and gate 7 are the maintainer's, the reviewer's, the tester's and the release manager's job. Gate 5 packages the result. Gate 6 is the activation evidence. The validator reads the pack and judges whether the scrutiny was adequate, which is one job rather than eight.

Before any of that there is a question operators answer every few months without being asked: **what am I running, and what is in it?** Four releases have shipped since 1 August — 3.2.1, 3.3.0, 3.4.0 and 3.4.1 — and none can be verified from the repository alone: zero assets each, packages from a registry. The only lever an operator has is delay — installing later than the herd, and no later than the activation date — and that lever is exactly as strong as the evidence available at the release. The framework already has a gate for it, Gate 7, release integrity, and it is the only gate in the proposal addressed to this step.

Then the vote itself. Nine questions do most of it.

```
IF (no threat model exists)                  THEN reject
IF (no adversarial test matrix)              THEN reject
IF (self-merge on a Class A or B change)     THEN reject
IF (reviewer concerns are unresolved)        THEN reject
IF (no security attestation)                 THEN reject
IF (no testnet soak completed)               THEN reject
IF (unresolved critical or high findings)    THEN reject
IF (bounty engagement is below threshold)    THEN judge the risk
IF (all gates passed with credible evidence) THEN judge the merit
```

The default matters as much as the list. In a bank the change does not ship until the gates pass, and the burden sits with whoever wants it. The same rule here means abstaining or voting no when the evidence is absent. That is not obstruction. It is the rule every institution in section 1 already works to.

## 8. Conclusion

The XRPL is functionally a payments network, a trading venue and a securities depository. Its governance resembles none of them. In each, the path from development to production runs through independent functions with the authority to block; here those functions collapse into a single validator vote.

That is not a failure of validators. It is a design gap, and the remedy is not to centralise governance but to produce the evidence that lets a validator decide, and to make missing evidence grounds for rejection. The XRPL cannot have a CISO, a risk committee or a regulator. It can have threat models, independent review, adversarial testing, testnet validation and evidence packs: the output of the three lines, if not the lines themselves.

**The question is not whether the XRPL should be governed like a bank, and it is not whether the ledger is secure. It is whether a process that changes the rules for every account at once, irreversibly and without asking them, should hand the deciding validators a threat model, an adversarial test record and a review attestation before they vote, and publish them to everyone who will inherit the result. On the evidence of XLS-0056, it hands them none of the three. That is not a verdict on the ledger's safety. It is a statement about what its process owes the people who carry the consequence.**

---

### Method

The rippled development process was independently analysed against the public repository activity (PRs, labels, milestones, discussions). The observable process is informal Git Flow with quarterly release aspirations (see [Discussion #5379](https://github.com/XRPLF/rippled/discussions/5379)) but no sprint cadence, no security labels, no security reviewer role, and no gate between "code merged to develop" and "amendment enters voting." The existing CONTRIBUTING.md and SECURITY.md provide structure for contributions and vulnerability reporting respectively, but neither addresses amendment security governance. Two details bear on the claim that review is by convention: CONTRIBUTING.md requires approvals from at least two reviewers and contains the word "security" nowhere; RELEASING.md documents branching and release mechanics in detail and says nothing about evidence at any stage. The codebase now builds as `xrpld`; the repository is still named `rippled`. This comparison should be read with that context.

### Governance Frameworks

- [IIA Three Lines Model (2020)](https://www.theiia.org/globalassets/site/about-us/advocacy/three-lines-model-updated.pdf)
- [Basel Committee: Principles for the Sound Management of Operational Risk (BCBS 195)](https://www.bis.org/publ/bcbs195.htm)
- [FCA Senior Managers and Certification Regime (SM&CR)](https://www.fca.org.uk/firms/senior-managers-certification-regime)

### Regulatory

- [EU Markets in Crypto-Assets Regulation (MiCA)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32023R1114)
- [EU Digital Operational Resilience Act (DORA)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32022R2554)
- [NYDFS Virtual Currency Regulations (23 NYCRR Part 200)](https://www.dfs.ny.gov/virtual_currency_businesses)
- [Basel Committee: Prudential Treatment of Cryptoasset Exposures](https://www.bis.org/bcbs/publ/d545.htm)

### XRPL-Specific

- [XRPL Release Governance Framework (Vinylwasp, 2026-03-05)](XRPL-Release-Governance.md)
- [XLS-0056 Batch Amendment: Security SDLC Analysis (Vinylwasp, 2026-03-02)](XLS-0056-secure-dev.md)
- [XRPL Vulnerability Disclosure Report (Feb 2026)](https://xrpl.org/blog/2026/vulnerabilitydisclosurereport-bug-feb2026)
- [Vulnerability disclosure report: Batch and XRP overflow, xrpld 3.4.1 (Oct 2026)](https://xrpl.org/blog/2026/vulnerabilitydisclosurereport-bug-20261009)
- [xrpld: Amendments, and amendment-blocked servers](https://xrpl.org/docs/concepts/networks-and-servers/amendments)
- [rippled RELEASING.md](https://github.com/XRPLF/rippled/blob/develop/RELEASING.md)
- [XRPL Lending Protocol attackathon (Immunefi, Oct–Nov 2026)](https://immunefi.com/audit-competition/xrpl-ripple-attackathon/information/)
- [XRPScan validator registry](https://xrpscan.com/validators) — server versions read 2026-12-03

### Standards

- [NIST SP 800-218: Secure Software Development Framework (SSDF) v1.1](https://csrc.nist.gov/publications/detail/sp/800-218/final)
- [OWASP Software Assurance Maturity Model (SAMM) v2.0](https://owaspsamm.org/)
- [PCI DSS v4.0](https://www.pcisecuritystandards.org/document_library/)
- [ISO/IEC 27001:2022](https://www.iso.org/standard/27001)
- [OpenSSF Scorecard](https://securityscorecards.dev/)
