# Assurance Before Activation

**A proposal for gating XRPL changes at publication**
Chris Lethaby (Vinylwasp), with Hermes + DeepSeek 4.1 Flash 1017 · 2026-12-03

The XRP Ledger has one control between a change being written and a change becoming law: a validator vote. Everything a regulated institution would call assurance — a threat model, an adversarial test, an independent review, a record of what was accepted and by whom — is optional, unpublished, or absent.

This proposes moving that control to where it can be exercised: the public release. No protocol change, no new authority, and it can be adopted by the people who already hold the votes.

---

## 1. What went wrong

**Batch, February 2026.** A critical authentication bypass sat one vote from activation: `return tesSUCCESS` where the loop needed `continue`, CWE-305, eight months in the codebase, past two pull requests and devnet testing. No threat model existed, no adversarial test covered it, no reviewer was tasked with security. It was found by an external researcher during the voting window.

**Lending, December 2026.** Two audits, a diff re-audit, a $200,000 bounty with 131 researchers and 94 findings, an AI red team, fuzzing, community testing, a Lean 4 verification programme. The final round found defects in November, after both amendments had entered their countdown. Votes were withdrawn on 1 December, voiding activation dates of 9 and 11 December.

The first had no controls. The second had nearly all of them and still could not govern, because nothing said what evidence a validator was entitled to see, or when. Neither failure needed more effort. Both needed a published condition on shipping.

---

## 2. What actually happens

```
  1 MERGE            2 BUILD              3 PUBLISH            4 ACTIVATION
  ─────────          ─────────            ─────────            ────────────
  PR → review        tag → CI             packages,            tally crosses
  → develop          → sign → artefact    containers,          → EnableAmendment
                                          announcement         → new rules

  who: author,       who: any account     who: whoever        who: arithmetic
       reviewer,          with write           pushes the
       merger              access              artefact

  gate: none         gate: none           gate: none           gate: 80% / 14 days
```

**The vote is a tally, not a sitting.** Votes ride with every validation message and are counted at flag ledgers, every 256th. A validator can vote on its first validation after installing. There is no quorum of installs, no scheduled review, no moment at which the electorate considers what it has been given.

**And installing can be voting.** Where an operator configures nothing, "the server uses a default vote defined by the source code", and that default can change between releases. For bug-fix amendments it is yes. A validator that upgrades and decides nothing has voted, in the same action that put the code on the machine.

**The release is where a change becomes real.** An amendment arrives inside a build, from a package registry, on the operator's schedule. Four releases since 1 August — 3.2.1, 3.3.0, 3.4.0, 3.4.1 — and not one carries a binary or an attestation on its GitHub release page: zero assets each.

So the operator's decision is not *whether* to run the code. Once an amendment activates, a server without it is amendment blocked and cannot validate, submit or vote. The decision is *when*, and what they know when they do it.

---

## 3. Why the gate is the release

| | Vote | Build | Publication |
|---|---|---|---|
| Discrete in time | no — rolling tally | yes, internally | **yes, publicly** |
| Observable from outside | partly | no | **yes** |
| Attributable | diffuse | yes, invisible | **yes, visible** |
| Binary outcome | no — reversible until close | yes | **yes** |
| What the operator acts on | no | no | **yes** |

The build cannot be the gate because nobody outside the publisher can see it. Provenance proves an artefact came from a commit through a builder; it does not prove a threat model exists or that anyone independent read the change. Fixing the build makes it trustworthy, not informative.

Publication is the only event that is public, dated, attributable and binary — and the last at which evidence can still change what gets installed.

---

## 4. The manifest

Every release carries a manifest, published at the moment the build becomes installable. A release distributed without one is defective on the day it ships, not the day someone notices.

```
MANIFEST  xrpld 3.4.1 · digest 9f2c… · published 2026-10-10
┌──────────────────────────────────────────────────────────────┐
│ conformance   requirement → artefact → pass | fail | waived  │
│ attestation   what it does, what was analysed, residual risk │
│ threat model  adversary, surfaces, invariants                │
│ verification  what was proved, how, what remains unproved    │
│ testnet       soak, bounty, findings, resolution             │
│ waivers       each disabled check, owner, expiry             │
│ guidance      what to watch after activation                 │
│ signatories   named, dated, per requirement                  │
└──────────────────────────────────────────────────────────────┘
```

The conformance statement is what turns a document into a test. Without it, "met the requirements" is a judgement about a team; with it, it is a comparison against a list.

---

## 5. The eight artefacts

Gates are identifiers, not stages: each names evidence that must exist, and the manifest assembles them.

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

The process already asks for most of the specification side: a mandatory `Security Considerations` section, a `Test Plan`, invariants per ledger entry, freeze and pseudo-account rules. What it does not ask for is a standard of sufficiency, an adversary, a test that tries to break the thing, or anything at all at the point of shipping. The gap is not documentation. It is the last mile.

One ordering rule spans amendments, because they form a graph: while a patch that changes a parent's behaviour is unmerged or unvoted, the parent cannot hold or enter a countdown. The lending fixes activated while the amendments they fix never did.

---

## 6. Three tiers

The ledger is one system carrying one aggregate risk: an insurer's policyholder is a bank's counterparty, and both settle on the same ledger. So the tier follows the change, not the reader. There is no sector gradient and no operator-specific variant.

| Tier | For | Manifest adds |
|---|---|---|
| **P1** | every release | conformance statement, signatories, known defects, rollback position |
| **P2** | protocol fields, serialisation, ledger state, security fixes | + threat model, adversarial results, testnet summary, waivers |
| **P3** | consensus, cryptography, signing, activation | + independent review attestation, residual risk accepted by name, provenance |

**Declared by the publisher, challenged by anyone.** The tier is stated in the manifest and the release note. Any operator may demand a higher one for a named amendment, on the record; if it is not met they withhold. No body decides this, and no roster records who may ask.

**A partial tier is a waiver, not a variation** — owner, expiry, public.

---

## 7. How it is enforced

No protocol change, no accreditation body, no new signer. The manifest is published by whoever ships the build and judged by the quorum, each member on their own account. What gives that force is arithmetic.

```
  35 trusted validators          activation needs >80%  =  29 yes

  ██████████████████████████████░░░░░░░   28 yes  80.0%  fails
  ███████████████████████████████░░░░░░   29 yes  82.9%  holds
                                   ▲
                         seven non-yeses is enough,
                         and absence counts as dissent
```

Support is counted against the whole trusted set, not against those who vote. At 35, seven non-yeses block and six do not; fewer are needed when validators are offline, abstaining, or running a build that cannot vote. The blocking set is not a body. It is whatever residue of the threshold an amendment meets on the day, and neglect produces it as readily as refusal.

```
  publisher ──declares tier──► manifest ──► operator: does it conform?
                                                │
                        ┌───────────────────────┴──────────────┐
                        ▼                                      ▼
                   yes: assert, record                   no: withhold, publish
                   (digest, date)                        (reason, version)
```

**A yes is a change advisory decision, not a vote of confidence.** A CAB does not redo the work: it checks the pack against entry criteria published in advance and records its acceptance of residual risk. Two tests — conformance against a published list, and willingness to carry what remains. Where no pack exists, confidence in the team is the only thing a yes can mean, which is what most votes mean today.

**The duty is owed by all thirty-five**, not by the ones who feel strongly. Five obligations, none needing anyone's consent:

- Vote on the manifest, not the publisher.
- Record the basis: version, digest, date, in public.
- Withhold explicitly — configure `no` before installing, because a default vote may be yes.
- Keep an exception route for security fixes, agreed in advance.
- Report the omission: a release without a manifest is a public finding with a date.

**Legitimacy is procedural, not electoral.** Criteria published before the first release they apply to, applied equally to every publisher, decisions attributable. Whoever withholds is exercising a protocol right if those three hold; if they do not, the same act is an oligarchy with a veto.

---

## 8. What this does not fix

- **It concentrates the decision in the publisher.** Nothing physically stops a release going out without its manifest; what changes is that the omission is public, dated and attributable.
- **It does not make anyone read.** It makes the evidence available and the omission visible.
- **The veto is symmetric.** The same arithmetic blocks a legitimate fix, which is what the exception route is for.
- **It does not cover the UNL.** Whose votes count is decided by list publication, outside this framework.

---

## 9. How it gets adopted

1. **P1 against the next release.** No one's permission needed: publish conformance, signatories, known defects, rollback position, and ask operators to assert against it. This is the "clear adoption" an Ecosystem XLS needs before `Final`.
2. **An Ecosystem XLS for the tiers.** One document, three profiles, taken to the idea stage so all thirty-five can shape it. Until adopted, operators apply a published draft by version and say so — which is what makes withholding legitimate in the interim.
3. **P2 as the default for consensus changes.** The argument is then one amendment at a time, against an agreed scale, in public.

Where an adopted XLS differs from this document, the XLS governs. This argues for a standard; it does not outrank one.

---

## Sources

- Amendments: default votes, flag ledgers, amendment blocking — <https://xrpl.org/docs/concepts/networks-and-servers/amendments>
- XLS-0001 — <https://github.com/XRPLF/XRPL-Standards/blob/master/XLS-0001-xls-process/README.md>
- rippled CONTRIBUTING, RELEASING — <https://github.com/XRPLF/rippled/blob/develop/CONTRIBUTING.md>
- Vulnerability disclosure, xrpld 3.4.1 — <https://xrpl.org/blog/2026/vulnerabilitydisclosurereport-bug-20261009>
- RippleX lending process account — <https://dev.to/ripplexdev/the-road-toward-mainnet-a-security-first-approach-to-xrpl-lending-protocol-3bn6>
- Halborn lending re-audit — <https://www.halborn.com/audits/ripple/lending-protocol-re-audit-2769d2>
- Lending attackathon scope — <https://immunefi.com/audit-competition/xrpl-ripple-attackathon/scope/>
- XRPScan validator registry — <https://xrpscan.com/validators>
- NIST SP 800-218 (SSDF); SLSA v1.2; CISA Secure by Design
