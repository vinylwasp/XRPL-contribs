# Assurance Before Activation

**A proposal for gating XRPL amendments at publication**
Chris Lethaby (Vinylwasp), with Hermes + DeepSeek 4.1 Flash 1017 · 2026-12-03

The XRP Ledger has one control gate between an amendment being written and that amendment becoming law: a validator vote. Everything a regulated institution would call secure development assurance — evidence that a threat model was written and then attacked with adversarial tests, that someone independent read the code, that a named person accepted what could not be fixed — is optional, unpublished, or absent.

Secure development assurance here means what a process produced, not the artefacts alone: a threat model nobody tested against is a document, not assurance. It covers how an amendment is specified, reviewed, tested, built and shipped. It does not cover running the network, and makes no claim about operations, infrastructure or recovery.

This proposes moving the control to where it can be exercised: the public release. It needs no amendment, no change to `xrpld`, and no new authority, so it can be adopted by the people who already hold the votes.

---

## 1. What went wrong

**[Batch](XLS-0056-secure-dev.md), February 2026.** A critical authentication bypass sat one validator's vote short of activation: `return tesSUCCESS` where the loop needed `continue`, CWE-305, eight months in the codebase, past two pull requests and devnet testing. No threat model existed, no adversarial test covered it, no reviewer was tasked with security. An external researcher found it during the 14-day voting window.

**[Lending](XLS-0066-secure-dev.md), December 2026.** Two audits, a diff re-audit, a $200,000 attackathon with 131 researchers and 94 findings, an AI red team, fuzzing, community testing, and a Lean 4 verification programme. The final round found defects in November, after both [Single Asset Vault](XLS-0065-secure-dev.md) and Lending Protocol had entered their activation countdown. Votes were withdrawn on 1 December, voiding activation dates of 9 and 11 December.

The first had no assurance process. The second had nearly all of one and still failed to provide adequate assurance in time to inform the vote. The last defects arrived in November, after the countdown had started, and the only remedy left was to withdraw the votes. Neither failure needed more effort. Both needed a published condition on shipping: a fixed point in the release cadence, at which a gate is passed or not.

---

## 2. What actually happens

```mermaid
flowchart LR
  M["<b>1 Merge</b><br/>PR → review → develop<br/><i>author, reviewer, merger</i>"]
  B["<b>2 Build</b><br/>tag → CI builds, tests, signs<br/><i>any account with write access</i>"]
  P["<b>3 Publish</b><br/>packages · container · announcement<br/><i>whoever pushes the artefact</i>"]
  I["<b>4 Install</b><br/>operator applies the build<br/><i>validator operator, own schedule</i>"]
  V["<b>5 Vote</b><br/>counted at flag ledgers<br/><i>trusted validators</i>"]
  A["<b>6 Activate</b><br/>EnableAmendment<br/><i>arithmetic</i>"]
  M -->|"no gate"| B -->|"no gate"| P -->|"no gate"| I -->|"no gate"| V -->|"&gt;80% held 14 days"| A
```

**The vote tally sits downstream of stages 3 and 4.** An amendment cannot be voted on at all until two things happen in order: a publisher releases a build containing it (stage 3), and each validator operator installs that build (stage 4). From then on that server attaches its vote to every validation message it sends, and the votes are read every 256th ledger — a flag ledger ([amendments](https://xrpl.org/docs/concepts/networks-and-servers/amendments)). Unlike the centralised release management most financial institutions run, there is no release board, no change window, no chair and no called vote. No one opens or closes the ballot: the count accrues ledger by ledger from whichever operators have upgraded, and from what each one's configuration says. Hence "a tally, not a sitting".

**Each operator votes on their own clock.** A validator's vote counts on the first ledger it validates after installing the build that contains the amendment. There is no waiting period for other operators to upgrade, no quorum of installs, and no review window: an operator who installs on the day of publication is voting that day.

**And installing can cast the vote.** If the operator of a trusted validator has not set a vote for that amendment, the server applies the build's built-in default, which is `yes` for bug-fix amendments and can change between releases ([amendments](https://xrpl.org/docs/concepts/networks-and-servers/amendments)), so the install registers a `yes` on that operator's behalf, without anyone deciding anything.

**The release (stage 3) is where the code reaches operators.** Activation (stage 6) is when the rule binds every account. Publication is earlier and narrower: at stage 3 the build becomes downloadable, and at stage 4 each operator chooses when to apply it. Four releases have shipped since 1 August — 3.2.1, 3.3.0, 3.4.0, 3.4.1 — and none carries a binary or an attestation on its GitHub release page: zero assets each. The build arrives as a precompiled package for Ubuntu or RHEL, a container image, or a source build ([installation](https://xrpl.org/docs/infrastructure/installation)).

**The operator's choice is timing, not participation.** Once an amendment activates, a server without the code for that amendment is amendment blocked: it cannot validate ledgers, submit transactions, or vote on later amendments. The operator cannot refuse the amendment and stay a validator. All that can be refused is installing it for now, because every later release carries that code too.

---

## 3. Why the gate is the release

| | Vote | Build | Publication |
|---|---|---|---|
| Discrete in time | no — accrues per ledger | yes, internally | **yes, publicly** |
| Observable from outside | partly | no | **yes** |
| Attributable | diffuse | yes, invisible | **yes, visible** |
| Binary outcome | no — reversible until it closes | yes | **yes** |
| What the operator acts on | no | no | **yes** |

The build cannot be the gate because nobody outside the publisher can see it. Build provenance proves an artefact came from a commit through a builder; it does not prove a threat model exists, or that anyone independent read the amendment. Fixing the build makes it trustworthy, not informative.

Publication is the only event that is public, dated, attributable and binary — and the last at which evidence can still change what gets installed.

---

## 4. The manifest

Every `xrpld` release that carries an amendment also publishes a manifest, at the moment the build becomes installable. A release distributed without one is defective on the day it ships, not the day someone notices.

```mermaid
flowchart TD
  R["Release 3.4.1<br/>digest · date"] --> M["Manifest"]
  M --> C["Conformance<br/>requirement → artefact → pass / fail / waived"]
  M --> T["Attestation<br/>what it does, what was analysed, residual risk"]
  M --> H["Threat model and invariants"]
  M --> Vf["Verification<br/>what was proved, how, what remains unproved"]
  M --> Te["Testnet<br/>soak, bounty, findings, resolution"]
  M --> W["Waivers<br/>disabled check, owner, expiry"]
  M --> S["Signatories<br/>named, dated, per requirement"]
```

The conformance statement is what turns a document into a test. Without it, "met the requirements" is a judgement about a team; with it, it is a comparison against a published list.

---

## 5. The eight artefacts

Each gate names evidence that must exist; the manifest assembles them. The numbers are identifiers, not a sequence.

| # | Artefact | Produced by | Already anchored in |
|---|---|---|---|
| 0 | Security considerations, with sufficiency criteria | Author | XLS-0001 §4.3 mandates the section; only the test is missing |
| 1 | Threat model and invariant schedule | Author, openly challenged | §4.4.3.2.9 defines invariants |
| 2 | Review with separation of duties | Reviewer ≠ author; no self-merge | SSDF PW.7 |
| 3 | Adversarial test matrix and results | Tester | §4.3 mandates a Test Plan |
| 4 | Testnet soak with independent testers | Tester, community | SSDF PW.8 |
| 5 | The manifest itself | Publisher | — |
| 6 | Post-activation monitoring and reversal plan | Operator, publisher | SSDF RV.1–2 |
| 7 | Issuance: two-person, protected tag, provenance | Release role | SSDF PS.2; SLSA v1.2 |

The process already asks for most of the specification side: a mandatory `Security Considerations` section, a `Test Plan`, invariants per ledger entry, freeze and pseudo-account rules ([XLS-0001](https://github.com/XRPLF/XRPL-Standards/blob/master/XLS-0001-xls-process/README.md)). What it does not ask for is a standard of sufficiency, a named adversary, a test that tries to break the amendment, or anything at all at the point of shipping. The gap is not documentation, it is the last mile.

**One ordering rule applies across amendments, because they depend on each other.** A fix is an amendment like any other. Where a fix changes how an existing amendment behaves, that amendment cannot begin its countdown until the fix has merged and been voted through. The lending fixes (`fixCleanup3_1_3` to `fixCleanup3_4_0`, patch documents under [XLS-0066](XLS-0066-secure-dev.md)) shipped in releases 3.1.3 through 3.4.0 while `LendingProtocolV1_1`, which they repair, had not activated.

---

## 6. Three tiers, by blast radius

A tier says how far a fault in the amendment could spread if it is wrong, not how much work went into it. The classification follows the code surface the amendment touches, because that is what can be read before activation: a serialisation fault can corrupt ledger state, a consensus fault can split the network, a field-validation fault can reject payments. So the tiering follows the amendment, not the reader. There is one ledger and one risk: every participant settles in the same place, and an insurer's policyholder is a bank's counterparty. No sector gradient, no operator-specific variant.

| Tier | Amendments touching | Manifest adds |
|---|---|---|
| **P1** | every release | conformance statement, signatories, known defects, rollback position |
| **P2** | protocol fields, serialisation, ledger state, security-affecting fix amendments | + threat model, adversarial results, testnet summary, waivers |
| **P3** | consensus, cryptography, signing, activation | + independent review attestation, residual risk accepted by name, provenance |

**Declared by the publisher, challenged by any operator.** The tier is stated in the manifest and the release note. Any trusted validator may demand a higher one for a named amendment, on the record; if it is not met, they withhold. No body decides this, and no roster records who may ask.

**A partial tier is a waiver, not a variation** — owner, expiry, public.

---

## 7. How it is enforced

No amendment, no change to `xrpld`, no accreditation body, no new signer. The manifest is published by whoever ships the build and judged by the trusted validators on each operator's UNL, one account at a time. What gives that force is arithmetic.

```
  trusted set: 35 validators        activation needs  >80%  =  29 yes

  ██████████████████████████████░░░░░░░   28 yes  80.0%  fails
  ███████████████████████████████░░░░░░   29 yes  82.9%  holds
                                   ▲
                         seven non-yeses is enough,
                         and absence counts as dissent
```

Support is counted against the whole trusted set, not against those who vote. At 35, seven non-yeses block and six do not; fewer are needed when validators are offline, abstaining, or running a build that cannot vote. The blocking group is not a body. It is whatever residue of the threshold an amendment meets that day, and neglect produces it as readily as refusal.

```mermaid
flowchart TD
  P["Publisher ships a release"] --> M["Manifest published<br/>tier declared"]
  M --> Q{"Each trusted validator<br/>checks conformance"}
  Q -->|"conforms"| Y["Votes yes<br/>records digest and date"]
  Q -->|"does not conform"| N["Votes no, publishes why"]
  N --> B["Support stays at or below 28/35<br/>amendment does not activate"]
```

**A yes attests conformance, it does not endorse the author.** The validator does not redo the work. It checks the pack against criteria published in advance, and records that it is willing to carry what the pack leaves unresolved. Two tests follow: does the pack conform to a published list, and am I willing to carry what remains. Where no pack exists, confidence in the team is the only thing a yes can mean, which is what most votes mean today.

**The duty is owed by all thirty-five: check the evidence before voting yes.** It is owed to everyone who holds or settles on the ledger, not to the publisher, because each validator's yes counts towards activation for the whole network. A yes given without checking is not a private choice; it moves every operator closer to a rule nobody examined. Five obligations, none needing anyone's consent:

- Vote on the manifest, not the publisher.
- Record the basis: version, digest, date, in public.
- Withhold explicitly — configure `no` before installing, because the build's default may be `yes`.
- Keep an exception route for security fixes, agreed in advance.
- Report the omission: a release without a manifest is a public finding with a date.

**Legitimacy comes from the procedure, not the headcount.** Three conditions do the work: the criteria are published before the release they apply to, they apply to every publisher equally, and each decision records its reason. With all three, a validator withholding its vote is exercising a right the protocol already gives it. Without them, the same act is a small group holding an arbitrary veto.

---

## 8. What this proposal does not fix

- **It concentrates the decision on the publisher.** Only the publisher can produce the manifest, and a validator can only judge what appears in it. Nothing compels a release to carry one; what changes is that skipping it becomes a public, dated, attributable act rather than an invisible one.
- **It does not make anyone read.** It makes the evidence available and the omission visible.
- **The veto is symmetric.** The same arithmetic blocks a legitimate fix, which is what the exception route is for.
- **It does not cover the UNL.** Whose votes count is decided by list publication, outside this framework.

---

## 9. How it gets adopted

**Step 1. Produce a P1 manifest for the next release.** No one's permission needed: publish conformance, signatories, known defects and rollback position, and ask operators to assert against it. This is the "clear adoption" that XLS-0001 requires of an Ecosystem XLS before `Final`.

**Step 2. Propose and adopt an Ecosystem XLS covering the three tiers.** One document, three profiles, taken to the idea stage so all thirty-five can shape it. Until adopted, operators apply a published draft by version and say so, which is what makes withholding legitimate in the interim.

**Step 3. Make P2 manifests the default for consensus amendments.** The argument is then one amendment at a time, against an agreed scale, in public.

Where an adopted XLS differs from this document, the XLS governs. This argues for a standard; it does not outrank one.

---

## Sources

- Amendments: default votes, flag ledgers, amendment blocking — <https://xrpl.org/docs/concepts/networks-and-servers/amendments>
- XLS-0001, including §4.3, §4.4.3.2.9 and §4.4.4 — <https://github.com/XRPLF/XRPL-Standards/blob/master/XLS-0001-xls-process/README.md>
- Installation, packages and updates — <https://xrpl.org/docs/infrastructure/installation>
- rippled CONTRIBUTING and RELEASING — <https://github.com/XRPLF/rippled/blob/develop/CONTRIBUTING.md>
- Vulnerability disclosure, xrpld 3.4.1 — <https://xrpl.org/blog/2026/vulnerabilitydisclosurereport-bug-20261009>
- RippleX account of the lending process — <https://dev.to/ripplexdev/the-road-toward-mainnet-a-security-first-approach-to-xrpl-lending-protocol-3bn6>
- Halborn lending re-audit — <https://www.halborn.com/audits/ripple/lending-protocol-re-audit-2769d2>
- Lending attackathon scope — <https://immunefi.com/audit-competition/xrpl-ripple-attackathon/scope/>
- XRPScan validator registry — <https://xrpscan.com/validators>
- NIST SP 800-218 (SSDF); SLSA v1.2; CISA Secure by Design
