# XRPL Amendment Security Governance

**Version:** 3.2
**Date:** 2026-12-02
**Author:** Chris Lethaby (Vinylwasp), with Hermes + Deepseek4.1 Flash 1017
**Status:** Community proposal
**Scope:** Amendment lifecycle from specification to validator activation, and the twelve months after

---

## Revision History

| Version | Date | Change |
|---------|------|--------|
| 4.1 | 2026-12-03 | Three assurance tiers, P1–P3, keyed to change class rather than to sector. Tier declared by the publisher per release, challenged per amendment by any operator. Precedence clause added: an adopted XLS governs. |
| 4.0 | 2026-12-03 | The gate is the publication. Build and publish split into separate events; the manifest becomes a condition of publication; Gate 5 re-addressed to the release; Gate 7 becomes the issuance control; withholding clause added. Gate numbers unchanged. |
| 1.0 | 2026-02 | First draft after the XLS-0056 Batch finding. Six gates, gap analysis, adoption roadmap. |
| 2.0 | 2026-03-25 | Rewritten from first principles. Change classification, separation of duties, gap analysis, standards alignment table. |
| 3.0 | 2026-12-02 | Conformance revision. Every gate bound to a published practice clause; Gate 6, dependency and waiver rules added; evidence pack made a precondition; roadmap re-cut by consent required. |
| 3.2 | 2026-12-02 | Three events, not one. Merge, build and activation separated, with the evidence for each; Gate 7 added for release integrity; Gate 2 re-based on the measured review record rather than the 2025 cases, which re-checked as having approvals before merge. |
| 3.1 | 2026-12-02 | XLS process alignment. Gates re-anchored to XLS-0001; Gate 0 supplies sufficiency criteria for a section the process already mandates; dependency rule re-based on §4.4.4. Change log in the appendix. |

---

## Definitions

These six terms carry the whole framework, and each is used in a specific sense.

| Term | Meaning |
|------|---------|
| **Class A amendment** | Consensus, cryptographic or authentication change. Receives every gate. |
| **Evidence pack** | The per-amendment artefact described in Gate 5. Published as part of a manifest. |
| **Manifest** | The evidence pack for a given release, published with it. A release distributed without one is defective. |
| **Tier** | P1, P2 or P3. The assurance level a release declares, set by the class of the most demanding change it carries. The minimum referred to elsewhere in this document is the minimum for the declared tier. |
| **Publication** | The first moment a build is available to operators under a version identifier — package repository, container registry or announcement, whichever comes first. |
| **Withholding** | A published commitment by operators not to vote yes on amendments first carried in a release until its manifest exists. The only enforcement this framework has, and it needs no protocol change. |
| **Invariant** | A state property that must hold after every transaction (e.g. vault assets equal shares × price within one unit). Distinct from a test: a test checks one input, an invariant constrains all of them. |
| **Waiver** | A time-bounded, owned, published decision to disable or downgrade a consensus-critical check. |
| **Supported transition** | The change that moves an amendment from "in the binary" to "available to vote on" (`Supported::no` → `Supported::yes`). |
| **Signoff** | A named individual accepting the artefact for a gate, with a date. Not a team, not a label. |

---

## Why This Exists

On 19 February 2026, an external researcher found a critical authentication bypass in the Batch amendment (XLS-0056) during the validator voting window, one vote from irreversible mainnet activation. The bug was a `return tesSUCCESS` instead of `continue` in a signer validation loop, a textbook CWE-305 that had survived 8 months in the codebase, two PRs, and functional testing on devnet. No threat model existed. No adversarial tests were written. No independent security reviewer looked at it. The amendment nearly activated on a ledger securing ~$66bn on-ledger (read 2026-12-02).

The [detailed analysis](https://github.com/vinylwasp/XRPL-contribs/blob/main/XLS-0056-secure-dev.md) is published separately. This document proposes what should change.

### Second case: the lending amendments (December 2026)

Version 2.0 was written from the Batch finding. The XLS-65 Single Asset Vault and XLS-66 Lending Protocol supply a second, cleaner case, because this time the work was done and still failed to be governable.

Between February 2025 and November 2026 those amendments received two third-party audit engagements plus a diff-based re-audit, a $200,000 bounty programme with 131 researchers and 94 valid findings, an internal AI red team, multi-week fuzzing, two rounds of independent community testing, and a Lean 4 formal-verification programme. The final verification round found defects in November 2026, after both amendments had entered their activation countdown; the votes were withdrawn on 1 December 2026, voiding activation dates of 9 and 11 December.

Two things about that record matter here. First, the controls existed — the failure was sequencing and disclosure, not absence. Second, the amendments now have children: four fix amendments activated while the parents they fix never did, and the parents were allowed to count down regardless. Neither problem is addressed by gates drawn as a line, which is why this framework adds an ordering rule and a post-activation gate.

The evidence for this section is the public record: the [RippleX process account](https://dev.to/ripplexdev/the-road-toward-mainnet-a-security-first-approach-to-xrpl-lending-protocol-3bn6), the [Halborn re-audit](https://www.halborn.com/audits/ripple/lending-protocol-re-audit-2769d2), the [Immunefi programme](https://immunefi.com/audit-competition/xrpl-ripple-attackathon/scope/), the [xrpld 3.3.0 notes](https://xrpl.org/blog/2026/xrpld-3.3.0), and the [withdrawal](https://x.com/XRPLOperations/status/2127809412936925343).

This is a community proposal, not a mandate. XRPL is an open-source project with diverse contributors: Ripple engineers, external developers like @dangell7 (Transia-RnD), community validators (Anodos Labs, Alloy Networks), the XRPL Foundation, wallet teams, and independent researchers. Any governance framework must work for all of them.

---

## What Already Works

Before proposing changes, acknowledge what exists:

- **XLS-0001, XLS Process and Guidelines** (`Living`, merged 2025-12-02, §4.4.4 added 2026-11-24) formalises the standards process itself: four categories, an eight-status lifecycle, a template that already requires `Security Considerations`, a `Test Plan` for rippled-affecting specifications, per-entry `Invariants`, and freeze and pseudo-account sections, plus a patch model for later amendments
- **CONTRIBUTING.md** defines a clear branch model (develop/release/master), PR expectations, XLS requirements for amendments, and code style standards — including a two-approval rule
- **SECURITY.md** defines a responsible disclosure process with 24-hour triage SLA and a Ripple-sponsored bug bounty
- **clang-tidy** runs on every PR and daily against develop/release branches
- **QE labels** (`QE test required`, `QE test desired`, `QE signed off`) exist for quality engineering triage
- **Discussion #5379** (bthomee, April 2025) proposes formalising the release process into quarterly releases with frequent patches
- **Amendment gating** (`Supported::no` / `Supported::yes`) provides a mechanism to include code without activating it
- **Code coverage** is tracked on PRs via Codecov

The gap is not tooling or process structure. It is security-specific process: no threat modelling, no adversarial testing requirement, no security review role, no structured evidence for validators, and no gate between "code merged" and "amendment enters voting."

One correction to the previous version: CONTRIBUTING.md already requires approvals from at least two reviewers. The rule exists and was not applied to the lending implementation. A policy that is not enforced is itself a finding, which is why Gate 2 is written as repository configuration rather than as policy.

---

## The XRPL Amendment Problem

XRPL amendments are unique in software:

1. **Irreversible.** Once more than 80% of *trusted* validators have supported it for two consecutive weeks, the amendment activates permanently. Only votes from validators a server trusts are counted, and a validator can vote from the first ledger after it installs the build. There is no rollback. The only remedy is a new amendment that undoes the change (requiring another 80% vote).

2. **Decentralised activation, and no sitting.** No single entity controls activation, but there is also no moment at which validators decide. Votes travel with validation messages and are tallied on flag ledgers; a validator can vote from its first validation after installing, and where no vote is configured the build's default vote applies. This framework cannot mandate validator behaviour. It can put the evidence where the decision is actually taken — publication — and give operators a reason to withhold until it exists.

3. **The gap is at publication.** Code is built centrally and activated decentrally, but the handover between them is a publication, not a vote: a build appears in the package repositories and operators install it, often before any tally has opened. The gap is that nothing is required to accompany it.

4. **Diverse contributors.** The Batch amendment's primary author (@dangell7) is an external contributor from Transia-RnD. The fix PR was by a Ripple core developer (@ximinez). The spec update was by another core developer (@mvadari). The bug was found by an external researcher (Pranamya Keshkamat) and an AI tool (Cantina Apex). The development community is not a single team with a single process.

5. **Amendments form a graph, not a list.** Defects found after release are fixed by further amendments, which require their own supermajority. The parent can be counting down while its fix is a draft. The assumption of one amendment, one lifecycle, is wrong: reality is a tree with parents, children and siblings, and no rule governing their order.

Any governance framework must respect these realities.

---

## Four Events, Not One

The gates below read as a single sequence of checkpoints, which makes the process look uniform. It is not. Consensus-affecting change crosses four separate events, each with its own actors, its own failure mode, and its own set of people who can cause it. Build and publish are separated because they are separated in fact: one is invisible from outside, the other is the only event anyone can check.

| Event | What happens | Who acts | Control in this framework |
|---|---|---|---|
| **1. Merge** | Code enters the repository | Author, reviewer, merger | Gates 2 and 3, partly |
| **2. Build** | A tag is pushed; CI builds, tests and signs | Any account with write access | **Gate 7**, added in 3.2; nothing before it |
| **3. Publish** | Packages, containers and the announcement appear; operators begin installing | Whoever pushes the artefact | **Gate 5** — the manifest the publication must carry |
| **4. Activation** | The tally crosses; the amendment enables | Validators, by arithmetic | Gate 6 |

Event 2 is described below as it stood on 2026-12-02. Event 3 did not exist in the framework before 4.0, and is where the gate now sits.

### Event 1: who can land code

Review happens. Across the 500 most recent merges (11 August to 1 December 2026) every one of the last 100 carried an approving review before merge; 241 of the 500 were merged by their author; fifteen accounts merged anything, and two of them performed 349. There is no `CODEOWNERS` file, so no review is required from anyone with security responsibility, and the default branch carries no readable protection rule — while `ripple/smart-escrow` carries a ruleset requiring an approving review, last-push approval, signed commits and squash-only merges. The controls exist and are pointed at a side branch.

### Event 2: who can build a binary

The release path is one workflow, triggered by a tag. `on-tag.yml` fires on any push of a tag matching `[0-9]+.[0-9]+.[0-9]*` and then builds and tests, uploads the libxrpl Conan recipe, builds DEB and RPM packages, signs the RPMs with a private key held in repository secrets (`NEXUS_PACKAGES_PRIVATE_KEY`), publishes to the XRPLF repositories, and pushes the container image to Docker Hub with a token.

Nothing in that chain requires a second person. The tag is not a protected ref, the publish job declares no protected environment, and the key is available to whatever the workflow runs — and the workflow runs from whatever commit the tag points at. GitHub release `3.4.1` carries no assets at all: distribution is the package repositories, the Conan remote and Docker Hub, none of which the repository records.

So the separation the merge gate establishes is erased one step later. The person who merged the code can tag it; the tag signs and publishes by itself. That is the default configuration rather than a hypothetical, and it takes one account with write access to exercise. Unchanged as of 2026-12-02.

### Event 3: who can publish

A build becomes real to an operator when it becomes installable: packages in the XRPLF repositories, the Conan remote, the container image, or the announcement that sends people looking. Whichever lands first, that is publication, and it is the moment the operator's decision window opens and begins to close. Nothing is required to accompany it today. The release note names the version and, sometimes, the amendments; the GitHub release object carries no assets at all.

Publication is also the only one of the four events that is public, dated, attributable and binary — published or not — which is why the gate belongs here rather than at the vote.

### The two events not on the list

Two further events deserve naming, and both are already half-covered.

**The `Supported` transition** is a code change like any other, merged by one person, and it is what makes an amendment voteable. Gate 5 imposes a precondition on publication, which is the step that follows it, and Gate 2 puts it in its own change class, but neither sits in the repository's own settings, which is where it would have to be enforced.

**UNL publication** is the one act that decides whose votes count, and it sits outside every gate here. That is a boundary rather than a gap: this framework governs the code path, and the validator list is a separate trust root held by the organisations that publish one. Saying so is better than implying coverage the framework does not have.

## The Gate Is the Publication

Four changes. None renumbers a gate, because three case studies cite Gates 0–5 by number and would otherwise have to be rewritten for tidiness.

1. **Build and publish are separate events.** The build is internal, attested and unauditable from outside; provenance proves an artefact came from a commit through a builder, not that the pack is complete or honest. Gate 7 governs the build. Publication is the event the framework gates.

2. **The manifest is a condition of publication, not an accompaniment.** Contents: the artefacts from Gates 0–4, the assessment, unresolved concerns each with an owner, residual risk and who accepted it, and named signatories. A release distributed without one is defective by definition — on the day it ships, not on the day someone notices.

3. **Gate 5 changes addressee and timing.** It stops being "structured evidence for validators before they vote" and becomes "the manifest published with the release". Gate 7 stops being an appendix and becomes the issuance control the manifest depends on. Gate 6 is unchanged.

4. **The operator's decision moves to adoption.** They cannot decline the build and remain a validator; the protocol settles that at activation. What they choose is *when* to install, between publication and the date the tally forces it. That is a real choice with a real deadline, unlike a vote many operators cast by default.

**The quorum is the enforcement, and it is dynamic.** More than 80% of trusted validators must support an amendment, and support is counted against the whole trusted set rather than against those who happen to vote. With 35 on the UNL, 29 must actively vote yes, so seven non-yeses block and six do not. But seven is the worst case — the figure when every validator is present and would otherwise vote yes. Absence counts the same as dissent, so fewer explicit noes suffice whenever some validators are offline, abstaining, or running a build that cannot vote; a smaller UNL needs fewer still. The blocking set is not a body. It is whatever residue of the threshold the amendment happens to meet on the day, and it can be produced by neglect as easily as by refusal. No protocol change, no accreditation body, no new signer: the manifest is published by whoever ships the build, and judged by each member on their own account. What operators add is a published commitment not to vote yes on anything first carried in a release until its manifest exists — and it is not hypothetical, because in September 2026 Batch was days from activation when votes were withdrawn and the clock reset.

**The vote is a CAB decision, not a vote of confidence.** A CAB does not redo the work: it checks the pack against entry criteria published in advance, and records acceptance of the residual risk. A validator's yes should be two tests — that the manifest met the tier the release declared, and that this operator will carry what remains. The first is checkable only against a published, versioned list, which is why Gate 5 opens with the conformance statement; where no list exists, confidence in the team is the only thing a yes can mean. The second is attributable only if it is minuted: the protocol keeps a bit in a validation message, so the basis — manifest version and digest — has to be published by the operator.

**What membership obliges.** The duty is owed by all thirty-five, not by the ones who happen to feel strongly. A validator on the UNL is not a passenger on someone else's decision, and five obligations follow — none of which needs anyone's consent:

- **Vote on the manifest, not the publisher.** A yes asserts conformance with the declared tier and accepts the residual risk.
- **Record the basis.** Version, digest and date, in public.
- **Withhold explicitly, and on the build.** Configure `no` before installing, because a default vote may be yes and abstaining afterwards is consent; and write the commitment against the whole build, since the manifest is what says which amendments it carries.
- **Keep an exception route for fixes.** Agree in advance the reduced pack that will satisfy the quorum in an emergency, so the block is never what delays a patch.
- **Report the omission.** A release without a manifest is a public finding with a date.

**What it does not fix.** The gate concentrates the decision in the publisher, and nothing physically stops a release going out without its manifest; what changes is that the omission is public, dated and attributable. The veto is symmetric too — the same arithmetic blocks a legitimate fix — which is what the exception route is for, and why the judgement of whoever withholds is the thing being trusted.

**Legitimacy is procedural, not electoral.** Criteria published before the first release they apply to, applied equally to every publisher, decisions attributable. Whoever withholds, and however many, is exercising a protocol right if those three hold; if they do not, the same act is an oligarchy with a veto. Membership of the list can reasonably come to depend on it — the draft UNL application guide already asks for "active and correct participation" in governance, and *correct* is a definition, not a disposition.

Which is why the baseline has to go to all thirty-five through the idea stage of the standards process rather than be written by the operators who feel most strongly. A standard adopted by a faction is a faction's standard, and the first question asked of it will be who agreed to it. Until an XLS is adopted, the commitment is version-pinned: operators apply a published draft, by version, and say so.

## Proposal: Eight Gates for Amendments

Eight checkpoints from specification to publication and beyond. Each gate defines what evidence must exist and which published practice it implements. The gates apply to **amendment code** (consensus-affecting changes). Non-amendment changes continue with the existing PR review process, except where Change Classification escalates them.

```
XLS Spec ──> Threat ──> Code ──> Verification ──> Testnet ──> Build ──> Publish ──> Activation
  Draft       Model     Review                    Validation  Release   Manifest    Monitoring
 (Gate 0)   (Gate 1)  (Gate 2)    (Gate 3)       (Gate 4)  (Gate 7)   (Gate 5)     (Gate 6)
```

Gate 7 is numbered last because renumbering would break every cross-reference in the series. It runs between Gates 4 and 5: the build precedes publication, and Gate 5 is what publication must carry.

**Normative order.** Gates are numbered, but only some are strictly ordered: 0 and 1 precede code; 2 precedes merge; 3 and 4 precede the `Supported` transition; 7 precedes publication; 5 is a precondition on publication; 6 begins at activation. R1 adds one ordering rule across amendments, below.

### Gate 0: Specification includes security considerations

**What changes:** The evidence, not the requirement, which already exists. XLS-0001 §4.3 makes a `Security Considerations` section mandatory for every XLS from `Draft` onward: "XLS submissions missing the `Security Considerations` section will be rejected", and "An XLS cannot proceed to status `Final` without a `Security Considerations` discussion deemed sufficient by the reviewers".

What does not exist is any statement of what makes such a discussion sufficient, or of who the "reviewers" are. §4 removed the `Review` and `Last Call` statuses on the explicit grounds that "we do not have formal processes established for review for XLSes", and §7.1.2 has editors disclaim any judgement of correctness: publishing "is not an endorsement or a statement of technical soundness". The requirement is unconditional; the test has no referent.

Gate 0 supplies the test. A sufficient section answers, in this order:

- **Trust boundaries.** Which components trust which inputs, and which are unauthenticated.
- **Authentication and authorisation model.** Who can do what, and how it is verified.
- **Abuse scenarios.** The cases the author has considered, written from the attacker's position.
- **Properties to preserve.** What the amendment promises will remain true, and across which ledger objects (see Gate 1).
- **Compliance semantics.** Pseudo-account custody, freeze and deep freeze, clawback, credentials. XLS-0001 §4.4.3.2.7 and §4.4.3.2.8 already require these sections; the vault and lending specifications satisfied neither at `Draft`, which is why freeze and credential checks arrived as `fixCleanup3_3_0` and `fixCleanup3_4_0`.

**Normative status.** The specification either merges before the implementation and is normative for behaviour, with deviations recorded as amendments to the specification; or the project states plainly that the code is normative and the specification is descriptive documentation, in which case Gate 0 becomes a design-review gate rather than a specification gate. What is not acceptable is a specification reconstructed from the implementation while still reading as normative.

**What this would have caught:** The Batch spec defined ~15 preflight failure conditions but had no security considerations section. The inner/outer transaction authentication boundary (who validates inner transaction signers, and what happens when validation short-circuits) was never formally described. Batch predates XLS-0001, so its specification was never subject to the requirement; under the current process it would have been rejected at `Draft`. The lending case adds the inverse failure: both XLS-65 and XLS-66 were rewritten "from code" in November 2026, ten months after the implementation shipped, so the specification could not have constrained it.

**How to implement:** Do not add a section to the XLS template — it is already there. Publish a sufficiency checklist that maps onto the existing section, name the role that applies it (Gate 2's independent reviewer, not the XLS Editor, whose neutrality XLS-0001 §7.1.2 protects), and record the outcome in the pull request that moves the specification to `Draft`.

**Basis:** SSDF PO.1.1 (identify and document security requirements for processes and infrastructure; maintain over time); SSDF PW.2.1 (design reviewed by qualified people not involved in the design); SAMM Design / Security Requirements; ENISA SR-2 (product security requirements).

**Effort:** Low, plus the political cost of settling normative status.

### Gate 1: Threat model exists and is open to community contribution

**What changes:** Before implementation begins on a Class A amendment (consensus/cryptographic/authentication), a structured threat analysis is published as a public document (GitHub issue, spec addendum, or dedicated file). The threat model is open for community contribution for a minimum of 14 days.

Anyone can contribute: security researchers, competing implementation teams, academics, community members. Contributions are publicly attributed.

The threat model uses any recognised methodology (STRIDE, attack trees, misuse cases) applied to the trust boundaries identified in Gate 0. It must include "evil user stories" written from the attacker's perspective.

**Invariant schedule.** Gate 1 produces two artefacts, not one. The second is an invariant schedule: the state properties that must hold after every transaction, written so each can be tested and, where feasible, proved. A threat model alone finds the authorisation half of the defect space; arithmetic and bookkeeping defects only appear when the required state properties are written down.

The lending case is the argument. The defects that survived three audits were not authentication failures: an inverted cover rate accepted, an `AssetsMaximum` cap bypassed through interest accrual, phantom collateral in an accounting invariant, and share conversions rounded to nearest so one depositor could dilute the others. None of those is a STRIDE output; all of them are invariant violations.

**Anchor in XLS-0001.** The template already asks for this. §4.4.3.2.9 requires an `Invariants` section per ledger entry, defined as "logical statements that MUST be true of a ledger entry's state before and after the execution of any transaction (whether successful or not)", using `<object>` for the state before and `<object>'` for the state after.

The vault and lending specifications complied with that requirement and still missed the defects that mattered, because the unit of analysis is the entry and the failures were between entries: loan scale against vault scale, grace period against the vault's redemption date, impairment against share price. A per-object invariant cannot express "these two objects agree". Gate 1 therefore asks for two schedules — per-object, which the template requires, and cross-object, which it does not.

**What this would have caught:** "As an attacker, I submit a Batch where the first BatchSigner controls a non-existent account, followed by signers for victim accounts with forged signatures." This is the exact vulnerability that shipped. It is a natural output of STRIDE spoofing analysis on the signer validation loop.

**How to implement:** Publish a threat model template and an invariant schedule template. The spec author or a designated facilitator initiates the process. Community contributions are tracked in the public document. The XRPL Foundation or Ripple could offer small grants ($500-$1,000) for substantive threat model contributions.

**Basis:** SSDF PW.1.1 (use risk modelling — threat modelling, attack modelling or attack surface mapping — to assess security risk); SAMM Design / Threat Assessment (streams: Application Risk Profile, Threat Modeling); SAMM Design / Security Requirements; ENISA SR-1 (threat model).

**Effort:** Medium. Process design, two templates, community coordination.

### Gate 2: Code review with separation of duties

**What the record shows.** Review and approval happen, and happen consistently: across the 500 most recently merged pull requests (11 August to 1 December 2026), every one of the last 100 carried at least one `APPROVED` review before merge. The three cases that prompted this gate — PR #5060, #5224 and #5270 — also carried approvals before merge, on re-check. The problem is not that nobody approves.

The problem is what the approval means.

1. **No specialism.** There is no `CODEOWNERS` file, and no rule requiring a reviewer with security responsibility. A code-correctness approval satisfies the requirement. In the lending case, four approvals arrived within eighteen hours on 18,785 lines.
2. **No independence from the feature team.** An approval from a teammate counts. XLS-0056's Batch approvals came from maintainers, none of whom was tasked with security review.
3. **Concentration.** Two accounts performed 349 of those 500 merges; fifteen accounts merged at all. Every merge had an approver who was not the author, so the platform rule held; but the people who can land code also review, tag and triage it.

**What changes:** four rules for amendment PRs, two of which are already met in practice and two of which are not.

1. **A named security reviewer.** One approval must come from a reviewer on a published security-review roster, and the approval must say so. This is the rule that would have changed the lending merge: not more approvals, the right one.
2. **Separation from the feature team.** At least one approver must be outside the team that wrote the change. (XLS-0056: all Batch PRs were reviewed within a closed loop of three developers.)
3. **No author-merge on amendment paths.** The author cannot be the merger. This is not a GitHub setting — neither branch protection nor rulesets can express it — so it needs a required status check that reads `merged_by`. In the last 500 merges, 241 were author-merges.
4. **Reviewer concerns block merge.** Unresolved change requests must be resolved or explicitly waived in writing. (XLS-0056: @dangell7's "This doesn't seem right" was never resolved.)

**Enforcement.** Branch protection and rulesets on `develop` and `release/*`: two approving reviews, dismissal of stale approvals on push, and a required code-owner review through `CODEOWNERS`. This repository already demonstrates that it can do this — the ruleset guarding `ripple/smart-escrow` requires an approving review, last-push approval, signed commits and squash-only merges, while the default branch has no readable rule of any kind. The capability is present; it is applied to a side branch.

**The supported transition.** The change that flips an amendment to `Supported::yes` is a separate change class with its own required review. It may not be labelled trivial, and it may not be merged by its author. In the lending case this transition was a three-line PR, self-merged, labelled trivial — and it, not the implementation PR, is what put the amendment in front of validators.

**How to implement:** GitHub rulesets on `develop` and `release/*`; a `CODEOWNERS` entry for amendment paths; one status check for author-merge. Discussion #5379 already proposes branch model changes; this adds review requirements.

**Basis:** NCSC, Protect your code repository ("All code is reviewed before it is merged into the master version of the code repository. Extra care is taken if these code changes were submitted by an individual outside the development team."); SSDF PW.7.1, PW.7.2; SAMM Implementation / Secure Build.

**Effort:** Low. Repository configuration, one `CODEOWNERS` file, one check.

### Gate 3: Adversarial testing, not just functional testing

**What changes:** Amendment PRs must include:

- **Adversarial test cases** derived from the threat model (Gate 1) and the invariant schedule. These test what an attacker would try and what the ledger must never allow, not what the feature should do.
- **Static analysis** using security-focused tooling (Semgrep, CodeQL, or equivalent) in addition to the existing clang-tidy. Custom rules for authentication/authorisation patterns are particularly valuable.
- **Combinatorial edge-case coverage** for state spaces identified in the threat model.

Code coverage alone is insufficient. PR #5060 had 94% patch coverage. The vulnerable code was executed. The logic was wrong.

**Verification as a distinct activity.** For Class A amendments, add machine-checked verification of the Gate 1 invariant schedule, with three requirements: the property list is published *before* the implementation merges; the artefact states what was modelled, what was mechanically bridged to the implementation, what was assumed and what remains unproved; and every finding marked fixed is re-verified against the release candidate before the evidence pack is published. A model of a component is not the component, and the scope statement is what stops a reader assuming otherwise.

**Waivers.** Disabling, or downgrading to log-only, any invariant that guards a consensus-critical path requires a published waiver naming the invariant, the reason, the compensating control, the owner and an expiry no later than the next minor release. Waivers are enumerated in a register published with each release and reproduced in the evidence pack. A waiver past its expiry blocks the release.

The lending case again: the transaction-invariant framework was disabled for a performance regression in June 2026, with the logic commented out rather than reverted, appeared as one line in the 3.3.0 release notes, and enforcement returned only in pieces months later.

**Closure rule.** The gate is passed when every critical and high finding is either fixed with a re-verification artefact or risk-accepted in public by a named individual with a stated rationale and an expiry. Finding counts are floors, never the sufficiency test.

**What this would have caught:** A test matrix of {existent account, non-existent account} x {valid key, invalid key} x {first signer, middle signer, last signer} produces 18 cases. The bug triggers on any test with a non-existent matching-key signer followed by any other signer.

**How to implement:**
- Add a security SAST tool to CI (CodeQL via GitHub Actions is free for open-source). This complements clang-tidy, which catches code quality issues but not authentication logic flaws.
- Publish adversarial test and invariant schedule templates for amendment PRs.
- Extend the existing `QE test required` label to `Security test required` for amendment PRs.

**Basis:** SSDF PW.8.1 (determine whether executable testing is warranted and which types); SSDF PW.8.2 (scope the testing, design the tests, perform the testing, and document the results, including recording and triaging all discovered issues); SAMM Verification / Security Testing (streams: Scalable Baseline, Deep Understanding); NCSC, Continually test your security; ENISA SVV-1 (security requirements testing). Waiver clause: SSDF RV.2.1 and RV.2.2 (analyse the weakness; plan and implement the response, including documented risk acceptance); SAMM Governance / Policy and Compliance.

**Effort:** Medium to High. CI configuration, templates, proof work, reviewer training.

### Gate 4: Testnet validation with independent scrutiny

**What changes:** Before the binary containing an amendment is released to production validators, the amendment must be:

1. **Deployed to a test network** with the amendment force-enabled
2. **Subjected to a bug bounty** specifically scoped to the amendment's attack surface
3. **Tested by independent parties** (not just the feature team)
4. **Soaked for a minimum period** (28 days for consensus-affecting amendments)

**The testnet problem:** XRPL's current test network architecture has a gap:

- **Testnet** mirrors mainnet amendment status (follows, does not lead). It cannot serve as a pre-activation validation environment.
- **Devnet** is a development environment with force-enabled amendments and periodic resets. It is not structured for sustained security testing.

**Proposed solution:** Use devnet as the testnet validation environment for amendments, with the following additions:

- Stabilise devnet resets during the soak period (no resets while a bounty is active)
- Publish clear "how to test this amendment on devnet" guides for researchers
- Run amendment-scoped bug bounties on devnet before releasing the binary

Alternatively, create a dedicated "staging net" (similar to Ethereum's Sepolia) for pre-activation testing. This is higher effort but provides a clean separation.

**Test deployed behaviour.** A Gate 4 programme publishes three things alongside its scope: an impact taxonomy mapped to the risk classes this amendment introduces; the deployment under test, with the amendment force-enabled; and the soak duration. A source-code competition may satisfy the code-review portion of this gate but may not satisfy the deployed-behaviour portion.

The lending bounty is the cautionary case, not because it was poor but because it was large. It ran against a 35,498-line source snapshot and closed before the implementation merged. Its impact taxonomy was fund-loss shaped — ten impacts framed around theft, permanent freezing and unclaimed yield, with the low end defined as griefing "with no economic damage" — and 23 of 94 valid findings were advisory "insights". It produced 131 researchers and could not have found the rounding defect that stopped the launch, because nothing in its taxonomy created a home for it.

**What this would have caught:** The Batch vulnerability was exploitable on devnet for 4-8 months. A single adversarial transaction would have triggered it. The Anodos Labs testing on devnet was functional only (and declared the amendment "technically sound and ready for mainnet"). No adversarial transactions were submitted by anyone. In the lending case the same shape recurs: independent testing happened, but after the mainnet release.

**Evidence of independent engagement is critical.** "We ran a bounty and nobody submitted" is not evidence of security. It is evidence of non-engagement. The gate requires affirmative evidence that independent parties actively tested the amendment:

- Minimum 5 unique researchers registered or submitted reports
- At least 2 independent testing reports
- At least 1 security researcher attestation

These are floors, not sufficiency tests. When engagement thresholds are not met, extend the bounty period, increase rewards, and document the outcome honestly. When they are exceeded — as they were by an order of magnitude in the lending case — that is still not evidence that the risk classes were covered.

**Bug bounty economics:** The existing Ripple-sponsored bug bounty (SECURITY.md) covers rippled and client libraries. For amendment-scoped bounties:

- Scope derived from the Gate 1 threat model and invariant schedule
- Reward tiers from informational ($500) to critical ($100,000+)
- An "informational / participation" tier incentivises researchers to engage and document their methodology even when they find nothing
- Funding source: Ripple, XRPL Foundation, or community grants (this needs ecosystem buy-in)

**Basis:** SSDF PW.8.2 (scope and design the testing; document and triage results); NCSC, Continually test your security ("Specialist penetration & vulnerability testing has been scoped to cover key components of specific concern to the business."); ENISA section 3.5 (quality of products and practices for suppliers and service providers).

**Effort:** High. Process design, bounty programme, community coordination, infrastructure.

### Gate 5: The release manifest

**What changes:** Every release carries a manifest, published at the same moment the build becomes installable. Per amendment, it contains:

- **Conformance statement:** each requirement of the declared tier, the artefact satisfying it, and pass or fail — so that an operator's yes can be checked against a list rather than inferred from prose
- **Security attestation summary:** What the amendment does, what security analysis was performed, what threats were identified and mitigated, what residual risks exist, and who signed each gate
- **Threat model and invariant schedule:** The full community-contributed artefacts from Gate 1
- **Verification statement:** What was proved, by what method, what was modelled and bridged, and what remains unproved
- **Testnet validation summary:** Soak period, bounty engagement, impact taxonomy, findings, resolution status
- **Waiver register:** Every disabled or downgraded check, with owner and expiry
- **Validator guidance:** What to test on your own infrastructure, what to monitor after activation, how to disable if issues are found

This is not an approval gate, and it does not make voting sovereign or otherwise. It is a condition of publication: the thing an operator can read before deciding when to install, and the thing a withholding operator can point at when asked why they have not voted.

**The manifest is a precondition on publication, not a summary of it.** The schema is published before it is first used, each earlier gate produces an input into it, and it must exist and be linked from the release notes **before** the build is distributed. A manifest that summarises gates already passed is the softest artefact in the chain, and in the lending case it was never produced at all.

**What this would have changed:** Validators voting on the Batch amendment had no structured security information. No threat model. No testnet validation summary. No bounty results. They were voting based on the spec, the code, and community sentiment. The lending validators were in the same position nine months later: a spec, release notes and a blog post, with the audit and retrospection arriving months after voting opened.

**How to implement:** Generate the manifest from the gate artefacts rather than writing it fresh, publish it in the XRPL-Standards repository, and link it from the release notes and the tag. Announce through validator channels on the same day the packages appear.

**Basis:** CISA et al., Secure by Design (take ownership of customer security outcomes; embrace radical transparency and accountability, demonstrated to customers and the public); SSDF PS.3.1 (securely archive the necessary files and supporting data, including integrity and provenance information, for each release); SSDF PS.3.2 (collect, safeguard, maintain and share provenance data, preferably in standards-based formats); SAMM Governance / Policy and Compliance. The pack is also the artefact a regulated adopter needs in order to meet its own obligations: Commission Delegated Regulation (EU) 2024/1774, Article 16(8), requires source code "coming from open-source projects" to be analysed and tested "prior to their deployment in the production environment", and the pack is what makes that possible for a change the adopter did not write and cannot schedule.

**Effort:** Low per amendment once the schema exists. Medium to establish it.

### Gate 6: Post-activation monitoring and reversal plan

An amendment is irreversible, so the period after activation is where residual risk lands. It was the one phase with no control at all.

**What changes:** Before activation, the evidence pack states:

- The telemetry that will confirm the amendment is behaving as specified
- The anomaly thresholds that trigger review, and who is called
- The supersession plan if a defect is found — what the follow-up amendment would change, and what the interim mitigation is
- The named owner for the twelve months after activation

For twelve months after activation the amendment owner reports incidents and near-misses to the validator community on a fixed cadence. A defect found in that window is treated as a disclosure event under SECURITY.md, not as an ordinary bug fix, and the root cause is reviewed for the class rather than the instance.

**Why this is not optional:** the lending launch was stopped by a control that ran late — formal verification, in its final round, after the countdown had begun. That outcome was better than activation, but it depended on someone running the check rather than on a rule requiring it. Gate 6 is the rule for the period when there is no longer a vote to withdraw.

**Basis:** SSDF RV.3.1 (analyse identified vulnerabilities to determine their root causes); SSDF RV.3.3 (review the software for similar vulnerabilities to eradicate a class of vulnerabilities); NCSC, Plan for security flaws (a clear disclosure process; a regular feed of vulnerability information about the technologies you depend on); ENISA section 3.4 (vulnerability handling); CISA et al., Secure by Design.

**Effort:** Medium. Telemetry design, an owner rota, a reporting cadence.

---

### Gate 7: Release integrity

**What changes:** The artefact the manifest governs is produced by a path that needs a second person and leaves a record anyone can check.

1. **Protected tags.** Creation of `refs/tags/v*` restricted to a release role, and the workflow verifies that the tagged commit is an ancestor of `develop` or `release/*` instead of trusting whoever pushed the tag.
2. **A protected environment on the publish job.** The signing key, registry credentials and Docker token scoped to an environment with required reviewers, so that a tag push alone cannot sign.
3. **Two-party release.** The tagger is neither the merger of the release commit nor the author of the amendment being released.
4. **Provenance.** Build provenance attached to each artefact (SLSA v1.2, build level 2 or better), so a validator can verify origin and inputs rather than trusting the registry.
5. **A statement on reproducibility.** Either a reproducible build, or an explicit note saying the binary is not reproducible and the validator is trusting the publisher. Silence is the one option that should not be available.

**What this guards against:** an event that has not happened, which is why it reads differently from the other gates. The justification is not an incident. It is that the key which signs the package is available to any workflow run from any tagged commit, and a validator installing that package has no way to tell a release built from `develop` from one built anywhere else.

**How to implement:** tag rulesets, one environment with reviewers, `actions/attest-build-provenance` on the package job, and a paragraph in SECURITY.md stating what the signature proves and what it does not.

**Basis:** SSDF PS.2.1 (provide a mechanism for verifying software release integrity), PS.3.1 and PS.3.2 (archive and attest provenance); SLSA v1.2 build levels 2 and 3; NCSC guidance on artefact integrity.

**Effort:** Medium. Repository settings and one workflow change, plus a decision on reproducibility.

## Amendment Dependencies

An amendment must not hold, or enter, a voting countdown while any amendment that changes its behaviour is unreleased, in draft, or unvoted. Where such an amendment exists the parent is marked blocked in the amendment metadata, and the block is stated in the release notes.

This is not an additional gate; it is an ordering rule across amendments, and it sits between Gate 3 and Gate 4.

The lending case is the whole argument. `fixCleanup3_1_3` through `fixCleanup3_4_0` activated while `SingleAssetVault` and `LendingProtocol` never did; `fixCleanup3_5_0` is a draft and `fixCleanup3_6_0` an open pull request. The parents were nonetheless permitted to count down to activation dates of 9 and 11 December, with the fixes outstanding. The votes were withdrawn rather than the rule being applied.

**Status in XLS-0001.** The patch model itself is now formal. §4.4.4, added 24 November 2026, defines when a change is a patch rather than a new XLS, how patches are numbered and laid out, what each patch document must contain, and how the parent specification stays live. What it does not define is *ordering*: a patch may reach `Final` and activate while the parent it patches has never been voted on, which is the position `fixCleanup3_1_3` through `fixCleanup3_4_0` occupy today. The dependency rule is therefore an addition to §4.4.4 rather than a new convention, and it can be stated in one paragraph: while a patch that changes a parent's behaviour is unmerged or unvoted, the parent cannot hold or enter a countdown.

*Basis: SSDF RV.2.2 (plan and implement risk responses, including documented risk acceptance) and ENISA section 3.4 (vulnerability handling before delivery) — an inference from principle, not an explicit clause in any framework.*

---

## Change Classification

Not every change needs all eight gates. Amendments get the full treatment. Other changes get proportional scrutiny:

| Class | Description | Required Gates | Tier |
|-------|-------------|----------------|---|
| **A. Consensus / Cryptographic** | Transaction validation, signing, key handling, amendment activation | All 8 | P3 |
| **B. Protocol / Ledger State** | New ledger objects, protocol fields, serialisation, network messages | 0, 1 (scoped), 2, 3, 4, 5, 6 | P2 |
| **C. Client / Integration** | SDK changes, tooling, documentation | 0, 2, 3 | P1 |
| **D. Maintenance** | Bug fixes, dependency updates, refactoring | 2, 3 | P1 |
| **F. Security-affecting fix** | Any change that alters validation, accounting, authorisation or freeze behaviour of an existing amendment, including fix amendments | Inherits the parent's class; never below B | P2 or higher |

Gate 7 is a property of a release rather than of a change: every release shipping a Class A, B, C or F change passes it once, so the rows below list only the gates that attach to the change itself.

The PR author proposes a classification. A maintainer (not the author) confirms it. If a Class C/D change touches consensus-critical paths (`src/ripple/app/tx/`, `src/ripple/consensus/`, `src/ripple/protocol/`), it escalates to Class B minimum. Any change modifying authentication/signing logic is Class A.

Class F exists because the loophole is real: a fix amendment is a bug fix by intent and an amendment by effect. In the lending case the security-relevant work moved through six fix amendments, each a small diff carrying a large behavioural consequence, and none of them was routed as a security change.

---

## Assurance Tiers

Three tiers, applied to the change rather than to the reader. The ledger is a single system carrying one aggregate risk: an insurer's policyholder is a bank's counterparty and both settle on the same ledger, so what a change needs is set by what it can do to that system, not by which regulated sector its consumers happen to sit in. There is no sector gradient inside a tier, and no operator-specific variant. One scale, applied evenly.

| Tier | Declared for | What the manifest adds |
|---|---|---|
| **P1 Baseline** | Every release, whatever it carries | Conformance statement, named signatories, known defects, stated rollback position |
| **P2 Regulated** | Class B and F — protocol fields, serialisation, ledger state, and security-affecting fixes | P1 + threat model, adversarial test results, testnet summary, waiver register |
| **P3 Critical** | Class A — consensus, cryptographic, signing, activation | P2 + independent review attestation, residual risk accepted by name, build provenance |

The gate set does not change: each class already specifies its gates, and Gate 7 attaches to every release. The tiers name the manifest those gates must produce, so that "the pack" is a thing an operator can demand by name rather than a paragraph in a proposal.

**Declared by the publisher, challenged by anyone.** The tier is stated in the manifest and in the release note. Any operator may demand a higher tier for a named amendment; the demand is public, the reason is recorded, and if the tier is not met the operator withholds. No body decides this, no roster records who may ask, and the same amendment may be challenged by one operator and accepted by thirty-four.

**A partial tier is a waiver, not a variation.** Where a requirement of the declared tier is not met, it is recorded as a waiver with an owner and an expiry, under the same rules that govern disabled checks. A tier met by waiver is a tier that has been paid for in public.

**Precedence.** Where an adopted XLS differs from this framework on any of the above, the XLS governs. This document argues for a standard; it does not outrank one.

---

## Separation of Duties

The question is not whether code is reviewed. It is whether one person controls more than one step. Across the four events the same roles recur.

| Act | Who does it now | A second person required? |
|---|---|---|
| Write the change | Author | — |
| Approve it | A reviewer, not the author | Yes, by platform rule |
| Merge it | Often the author | No |
| Tag the release | Any account with write access | No |
| Sign the build | CI, using a key any workflow run can read | No |
| Publish to the registries | CI, same | No |
| Vote the amendment | Validators, independently | Yes, by consensus |

Gate 2 covers the first three rows. Gate 7 covers the next three. The last row is the one the whole framework exists to inform.

The separation does not degrade gradually; it stops at the repository boundary. Inside it, the platform enforces that an approver is not the author. One step later the same person can create the tag that makes the pipeline sign, and nothing asks anyone else.

For a validator the consequence is concrete: the binary being installed was built from a commit nobody outside the releasing organisation can verify, signed with a key whose custody is indistinguishable from "anyone with write access", and published to a registry the repository does not record. Gate 7 is the smallest set of changes that makes that sentence untrue.

---

## Relationship to the XLS Process (XLS-0001)

XLS-0001, *XLS Process and Guidelines*, is a `Living` Meta XLS authored by Mayukha Vadari (@mvadari) and Vito Tumas (@Tapanito). Proposed on 2025-09-22 and merged on 2025-12-02, it was extended on 2026-11-24 with §4.4.4, which defines how a later amendment patches an existing one. It defines the four categories, the eight-status lifecycle, the content template every amendment specification must satisfy, and the patch model. This framework does not replace it, and nothing here requires amending it to be useful.

One caution for readers: the rendered page at `xls.xrpl.org` does not yet include §4.4.4 and still reports an `updated` date of 2025-12-02. The repository is ahead of the site. Every clause reference in this document was checked against `XRPL-Standards` at commit `752405f` (2026-11-30), and a reader citing XLS-0001 should cite the repository, not the page.

### What XLS-0001 already provides

| Provision | Section | Gate | What it gives this framework |
|---|---|---|---|
| Four categories: `Amendment`, `System`, `Ecosystem`, `Meta` | §3 | all | Bounds which specifications the gates apply to: Amendment XLSes, plus System XLSes that change `rippled` behaviour |
| Lifecycle: `Idea` → `Proposal` → `Draft` → `Final`, with `Living`, `Deprecated`, `Stagnant`, `Withdrawn` | §4 | all | The status vocabulary a gate can attach to, without inventing one |
| `Security Considerations` mandatory; submissions without it are rejected; `Final` requires a discussion "deemed sufficient by the reviewers" | §4.3 | 0 | Gate 0's requirement already exists. Only the sufficiency test is missing |
| `Test Plan` mandatory for specifications that affect `rippled` | §4.3 | 3 | Gate 3's anchor, and the natural home for an adversarial matrix |
| `Invariants`, per ledger entry: "logical statements that MUST be true of a ledger entry's state before and after the execution of any transaction" | §4.4.3.2.9 | 1 | Gate 1's invariant schedule already has a home and a notation |
| `Pseudo-Account`: whether one is used, how its `AccountID` is derived, its purpose | §4.4.3.2.7 | 0 | The structural question behind vault share custody and broker fee collection |
| `Freeze/Lock`: "If the protocol holds assets on behalf of other users, it must comply with the existing compliance features `Freeze`, `Deep Freeze` for IOUs and `Locking` for MPTs" | §4.4.3.2.8 | 0 | A MUST that the vault and lending specifications did not satisfy at `Draft` |
| `Final` for `rippled`-related XLSes requires the `rippled` PR merged | §4 | 5 | Couples spec finality to code, and leaves the gap this framework occupies: code can ship while the spec is still `Draft` |
| `Stagnant` after six months of inactivity in `Draft` | §4 | dep. | A lever the dependency rule can reuse rather than invent |
| `Withdrawn` is final and the number cannot be reused | §4 | dep. | Why a superseded amendment must be a patch, not a renumbering |
| Patch model: patch vs new XLS, parent selection, `x.y` / `x.y.z` numbering, fix and feature layouts, reserved numbers, index rules | §4.4.4 | dep. | The structure this framework's dependency rule can now attach to, instead of inventing one |
| Patch documents use the standard Amendment sections, including their own `Security Considerations`; CI validates nested files with the same preamble checks | §4.4.4.6 | 0 | Every fix amendment that carries behaviour is already obliged to state its security implications |
| `implementation:` header required for an `Amendment` or `System` proposal to be considered `Final` | §4.3.1 | 5 | A second, structural coupling between spec and code that the gates can lean on |

### What XLS-0001 explicitly does not do

Three disclaimers in §7.1.2 are load-bearing:

- Editors "do not assert correctness": publishing "is not an endorsement or a statement of technical soundness".
- Editors "do not decide winners" and "do not manage", including tracking implementation status.
- The `Review` and `Last Call` statuses were deliberately removed, because "we do not have formal processes established for review for XLSes".

So this framework cannot ask an XLS Editor to gate anything, and any review role it creates has to sit outside the editor function. That is a constraint on the design, and a healthy one: the editors' neutrality is what makes the repository trustworthy.

The tension is internal: §4.3 makes `Final` contingent on a discussion "deemed sufficient by the reviewers", while §4 removes the review stage and §7.1.2 disclaims editorial judgement. The phrase has no referent, and supplying one — a checklist plus a named role — is the cheapest useful contribution this document can make.

### Anchors and gaps

Four gates have no anchor in XLS-0001 at all: Gate 2, because code review is governed by CONTRIBUTING.md rather than the standards process; Gates 4, 6 and 7, which are outside it entirely. Gate 5's evidence pack is the artefact that discharges §4.3's `Final` condition, and `Supported::yes` is not an XLS status.

Two structural points carry through the framework, and both are argued where they arise. The template's unit of analysis is the ledger entry, so a per-object invariant cannot express two objects agreeing; that is [Gate 1](#gate-1-threat-model-exists-and-is-open-to-community-contribution)'s cross-object schedule. And §4.4.4 gives patches a number, a document, a status and a validation harness, but no relationship to activation — which is why `fixCleanup3_4_0` is `Final` and activated while `SingleAssetVault`, the amendment it patches, never did, and why the ordering rule in [Amendment Dependencies](#amendment-dependencies) belongs in a new subsection of §4.4.4 rather than a separate Meta XLS.

### What this means for adoption

Of the eight gates, four need nothing from the standards process: Gates 2, 3, 4 and 7 are repository settings and testing practice on the `rippled` side. Gate 0 needs only a sufficiency checklist applied to a section the template already requires, and a named reviewer to apply it. Gates 1, 5 and 6 need artefacts that XLS-0001 either does not define or expressly declines to manage, which is why the Gate 0 checklist and Gates 1, 5 and 6 sit in Tranche 2, and the §4.4.4 ordering clause sits in Tranche 3.

---

## XLS-0056 Gap Analysis

Every control in this framework assessed against the Batch amendment's actual development lifecycle. Rows marked † are controls with no counterpart in the Batch record.

| Control | Gate | Evidence in XLS-0056 | Severity |
|---------|------|---------------------|----------|
| Security considerations in spec | 0 | Absent | Critical |
| Threat model | 1 | Absent | Critical |
| Community threat contribution window | 1 | Absent | Critical |
| Evil user stories | 1 | Absent | Critical |
| Invariant schedule † | 1 | Absent | Critical |
| Independent code reviewer | 2 | Absent as a security role: approvals came from maintainers, none tasked with security | High |
| Formal GitHub approval | 2 | Met: PR #5060 carried eight approvals | Moderate |
| No self-merge | 2 | Violated (PR #6069, PR #452) | Critical |
| Reviewer concern resolution | 2 | Violated ("This doesn't seem right") | High |
| Security-focused SAST | 3 | Absent (clang-tidy only) | High |
| Adversarial test matrix | 3 | Absent | Critical |
| Verification scope statement † | 3 | Absent | High |
| Waiver register and expiry † | 3, 6 | Absent | High |
| Testnet validation with soak period | 4 | Absent | Critical |
| Amendment-scoped bug bounty | 4 | Absent (bounty ran in voting window) | Critical |
| Independent tester engagement | 4 | Absent | Critical |
| Security attestation for validators | 5 | Absent | Critical |
| Validator guidance document | 5 | Absent | High |
| Post-activation monitoring † | 6 | Absent | High |
| Parent/child dependency rule † | — | Not applicable (no fix amendments existed) | n/a |

**11 Critical, 7 High.** The amendment reached validator voting one vote from irreversible activation with eleven critical controls absent. It was reviewed and approved as ordinary code; the gap is that no requirement in it asked for anything else.

---

## Adoption Roadmap

The roadmap is ordered by who has to agree, not by elapsed time: half of the original Phase 1 needed no one's permission and has been available throughout — and, a year later, branch protection, APPROVED-status enforcement and no-self-merge are still absent.

### Tranche 1: Adopt unilaterally now

Repository settings and publication conventions. No dependency on any other party.

| Action | Gate |
|--------|------|
| Branch protection: two approvals, dismissal on new commits, unresolved change requests block merge; `CODEOWNERS` for amendment paths | 2 |
| Author-merge check on amendment paths (a status check, not a setting) | 2 |
| Protected `v*` tags; publish job moved behind an environment with required reviewers | 7 |
| `actions/attest-build-provenance` on the package job; SECURITY.md states what the signature proves | 7 |
| Separate change class and review for the `Supported` transition | 2 |
| Classification label required on amendment PRs; Class F added to the template | all |
| Waiver register published with each release, with owner and expiry | 3, 6 |
| Signoff fields in the evidence pack schema; named signatory per gate | all |
| Dependency metadata on amendments; the block stated in release notes | — |

### Tranche 2: Next amendment cycle

Needs an author workflow, a pack template and one pilot.

| Action | Gate |
|--------|------|
| Evidence pack in force as a precondition on the supported transition | 5 |
| Gate 0 sufficiency checklist applied to the existing mandatory `Security Considerations` section, with a named reviewer outside the XLS Editor role | 0 |
| Verification gate: property list, scope statement, re-verification of closed findings | 3 |
| Invariant schedule template, reviewer training, and the cross-object properties the template omits | 1 |
| Gate 4 deployed-behaviour testing; bounty impact taxonomy annex; 28-day soak | 4 |
| Closure rule replacing engagement-count sufficiency | 3, 4 |
| Post-activation telemetry, owner rota and reporting cadence | 6 |

### Tranche 3: Needs community consent

Standards process and cross-repository coordination.

| Action | Gate |
|--------|------|
| Normative status of the specification (or an explicit statement that code is normative) | 0 |
| Dependency rule enforcement in release tooling | — |
| Release-ordering clause for §4.4.4: a parent cannot count down while a behaviour-changing patch is unmerged or unvoted | — |
| Validator attestation format; annual conformance statement | all |
| SLSA Build L3 for rippled binaries, with provenance published in a standards-based format | 5 |
| Continuous fuzzing for consensus-critical paths | 3 |
| OpenSSF Scorecard targets | all |
| Annual security contributor recognition | all |

---

## How This Relates to Discussion #5379

@bthomee's release process proposal (April 2025) addresses release mechanics: quarterly versions, patch releases, automated tagging, branch management. This framework addresses security process: what evidence must exist before code reaches validators. They are complementary:

- #5379 defines **how** code moves through branches to become a release
- This framework defines **what security evidence** must accompany that code

The two can be adopted independently or together. Tranche 1 of this framework (branch protection, review requirements) aligns naturally with #5379's branch management proposals.

---

## Conformance Matrix

Each row names the clause that carries the control, so a reviewer can check the control against the standard rather than against this document's description of it. A dash means the framework genuinely says nothing; those cells are left empty deliberately rather than mapped by analogy.

| Control | NIST SSDF v1.1 | OWASP SAMM | NCSC (8 principles) | CISA Secure by Design | ENISA 2023 | SLSA v1.2 |
|---------|----------------|------------|---------------------|-----------------------|------------|-----------|
| Security requirements in spec | PO.1.1, PW.1.1 | Design: Security Requirements | Secure development is everyone's concern | Take ownership | SR-2 | — |
| Threat model | PW.1.1 | Design: Threat Assessment | — | — | SR-1 | — |
| Design review by an independent party | PW.2.1 | Design: Secure Architecture | — | Take ownership | SD-1 | — |
| Secure coding standard | PW.5.1 | Implementation: Secure Build | Produce clean and maintainable code | — | SD-3 | — |
| Independent code review | PW.7.1, PW.7.2 | Implementation: Secure Build | Protect your code repository | — | — | — |
| No self-merge / branch protection | PW.7.1 | Implementation: Secure Build | Protect your code repository | — | — | Source track |
| SAST and code analysis | PW.7.1, PW.8.1 | Verification: Security Testing | Continually test your security | — | SVV-1 | — |
| Adversarial testing | PW.8.2 | Verification: Security Testing | Continually test your security | — | SVV-1 | — |
| Formal verification | PW.8.1, PW.8.2 | Verification: Security Testing | Continually test your security | — | — | — |
| Testnet soak / deployed testing | PW.8.2 | Verification: Security Testing | Continually test your security | — | — | — |
| Waiver and risk acceptance | RV.2.1, RV.2.2 | Governance: Policy and Compliance | Plan for security flaws | Radical transparency | 3.4 | — |
| Signed builds and provenance | PS.2.1, PS.3.2 | Implementation: Secure Build | Secure the build and deployment pipeline | — | 3.2 | Build L2 / L3 |
| Evidence for acquirers | PS.3.1, PS.3.2 | Governance: Policy and Compliance | Plan for security flaws | Radical transparency | SUM-1 | Provenance |
| Vulnerability disclosure | RV.1.1, RV.1.3 | Operations: Incident Management | Plan for security flaws | Take ownership | 3.4 | — |
| Post-activation response | RV.3.1, RV.3.3 | Operations: Incident Management | Plan for security flaws | Radical transparency | DM-1 | — |
| Accountable owner and policy | PO.1.1 | Governance: Policy and Compliance | Secure development is everyone's concern | Lead from the top | 3.1 | — |

**Adoption status of this matrix:** rows for Gate 2, the waiver register and the standards table are *adopted* on acceptance of this document. Rows for Gates 3, 4, 5 and 6 are *aspirational* until Tranche 2 completes. The matrix is re-checked at each version bump of any referenced standard; the version of each is named in the column header for that reason.

Two notes on currency. SLSA v1.0 and v1.1 are marked retired by the SLSA project; v1.2 is current and reintroduces a Source track, which is why branch protection now maps to it. SAMM is cited by practice and stream rather than by version, so that a SAMM release does not invalidate the table.

---

## Sources

### XRPL

- [XLS-0056 Security SDLC Analysis](https://github.com/vinylwasp/XRPL-contribs/blob/main/XLS-0056-secure-dev.md)
- [XRPL Supply Chain Security Analysis](https://github.com/vinylwasp/XRPL-contribs/blob/main/XRPL-Supply-Chain-Security-Analysis.md) (companion: examines the build chain, dependency chain, and distribution chain in depth)
- [XRPL Vulnerability Disclosure Report (Feb 2026)](https://xrpl.org/blog/2026/vulnerabilitydisclosurereport-bug-feb2026)
- [XLS-0001: XLS Process and Guidelines](https://xls.xrpl.org/xls/XLS-0001-xls-process.html) — `Living`; merged 2025-12-02, §4.4.4 added 2026-11-24. **Cite the repository at `XRPL-Standards@752405f`, not the hosted page**: the site omits §4.4.4. Categories (§3), lifecycle (§4), template (§4.3, §4.4), patches (§4.4.4), editor scope (§7)
- [rippled CONTRIBUTING.md](https://github.com/XRPLF/rippled/blob/develop/CONTRIBUTING.md) — two-approval rule
- [rippled SECURITY.md](https://github.com/XRPLF/rippled/blob/develop/SECURITY.md)
- [Discussion #5379: Revisiting the release process](https://github.com/XRPLF/rippled/discussions/5379)
- [PR #5060, Batch (XLS-56)](https://github.com/XRPLF/rippled/pull/5060)
- [PR #6069, fixBatchInnerSigs](https://github.com/XRPLF/rippled/pull/6069)

### Regulation

- [Commission Delegated Regulation (EU) 2024/1774 (DORA ICT risk management RTS), Art. 16](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202401774) — source-code review and pre-deployment testing, including open-source code

### Standards

Checked at source, 2 December 2026.

- [NIST SP 800-218: SSDF v1.1](https://csrc.nist.gov/publications/detail/sp/800-218/final) — practice IDs PO/PS/PW/RV
- [OWASP SAMM](https://owaspsamm.org/) — [Threat Assessment](https://owaspsamm.org/model/design/threat-assessment/), [Security Requirements](https://owaspsamm.org/model/design/security-requirements/), [Secure Build](https://owaspsamm.org/model/implementation/secure-build/), [Security Testing](https://owaspsamm.org/model/verification/security-testing/), [Policy and Compliance](https://owaspsamm.org/model/governance/policy-and-compliance/)
- [NCSC: Secure development and deployment guidance](https://www.ncsc.gov.uk/collection/developers-collection) — eight principles, including [Protect your code repository](https://www.ncsc.gov.uk/collection/developers-collection/principles/protect-your-code-repository), [Secure the build and deployment pipeline](https://www.ncsc.gov.uk/collection/developers-collection/principles/secure-the-build-and-deployment-pipeline), [Continually test your security](https://www.ncsc.gov.uk/collection/developers-collection/principles/continually-test-your-security), [Plan for security flaws](https://www.ncsc.gov.uk/collection/developers-collection/principles/plan-for-security-flaws)
- [CISA: Secure by Design](https://www.cisa.gov/resources-tools/resources/secure-by-design) (joint guidance: take ownership, radical transparency, lead from the top)
- [ENISA: Good Practices for Supply Chain Cybersecurity (June 2023)](https://www.enisa.europa.eu/sites/default/files/publications/Good%20Practices%20for%20Supply%20Chain%20Cybersecurity.pdf) — sections 3.1-3.5, mapping to IEC 62443-4-1 practice IDs
- [SLSA v1.2: Build track basics](https://slsa.dev/spec/v1.2/build-track-basics) — levels L0-L3
- [OpenSSF Scorecard](https://securityscorecards.dev/) — branch protection, signed releases, SAST, fuzzing

### Evidence for the lending case

- [RippleX: The Road Toward Mainnet — A Security-First Approach](https://dev.to/ripplexdev/the-road-toward-mainnet-a-security-first-approach-to-xrpl-lending-protocol-3bn6)
- [Halborn: Lending Protocol re-audit](https://www.halborn.com/audits/ripple/lending-protocol-re-audit-2769d2)
- [Immunefi Attackathon: XRPL Lending Protocol (scope and impact taxonomy)](https://immunefi.com/audit-competition/xrpl-ripple-attackathon/scope/)
- [Common Prefix: Formal Verification of XRPL](https://www.commonprefix.com/blog/formal-verification-of-xrpl-foundations-and-first-proofs)
- [xrpld 3.3.0 release notes](https://xrpl.org/blog/2026/xrpld-3.3.0) — invariant disablement
- [PR #7409: Disable transaction invariants](https://github.com/XRPLF/rippled/pull/7409)
- [PR #5270: Lending Protocol implementation](https://github.com/XRPLF/rippled/pull/5270)
- [PR #5632: Change LendingProtocol feature to supported](https://github.com/XRPLF/rippled/pull/5632)
- [XRP Ledger Operations statement, 1 December 2026](https://x.com/XRPLOperations/status/2127809412936925343)

---

## Appendix: change log for 3.0 and 3.1

### 3.0 — conformance revision

Every gate bound to a published practice clause; Gate 6 added; dependency and waiver rules added; the evidence pack made a precondition on the `Supported` transition rather than a summary of gates already passed.

| Ref | Change | Gate | Basis |
|-----|--------|------|-------|
| R1 | Amendment dependency rule: no countdown while a fixing amendment is unreleased or unvoted | new | SSDF RV.2.2; ENISA §3.4 *(inference — see note)* |
| R2 | Evidence pack becomes a precondition on the `Supported` transition, not a Gate 5 summary | 5 → 2 | CISA SbD principles 1–2; SSDF PS.3.1, PS.3.2 |
| R3 | Verification gate: published property list, scope statement, re-verification of closed findings | 3 | SSDF PW.8.1, PW.8.2; SAMM Security Testing |
| R4 | Invariant schedule required alongside the threat model | 1 | SSDF PW.1.1; SAMM Threat Assessment, Security Requirements |
| R5 | Waiver policy and enumerated waiver register for disabled invariants | 3, 6 | SSDF RV.2.1, RV.2.2; SAMM Policy and Compliance |
| R6 | Separation of duties expressed as repository configuration, not policy | 2 | NCSC: Protect your code repository; SSDF PW.7.1, PW.7.2 |
| R7 | Gate 4 tests deployed behaviour; bounty impact taxonomy annex; soak required | 4 | NCSC: Continually test your security; ENISA §3.5 |
| R8 | Engagement volume thresholds demoted to floors; closure rule added | 3, 4 | SSDF PW.8.2, RV.2.2; SAMM Security Testing |
| R9 | Named owner and signed artefact per gate; public conformance statement | all | CISA SbD; SSDF PO.1.1 |
| R10 | Specification normative before implementation, or state that code is normative | 0 | SSDF PW.1.1, PW.2.1; SAMM Security Requirements |
| R11 | New Gate 6: post-activation monitoring, telemetry and reversal plan | new | SSDF RV.3.1, RV.3.3; NCSC: Plan for security flaws |
| R12 | Standards Alignment table rebuilt against current versions, with clause-level mapping | all | SLSA v1.2; SSDF scope |

Removed in 3.0: the v2.0 Standards Alignment table (wrong practice IDs, retired SLSA version, three standards missing); the "pilot full Gate 4" framing; the use of engagement counts as a sufficiency test; "N/A" cells.

*R1 is an inference. No published framework governs versioned amendment graphs; the rule is derived from SSDF RV.2.2 — plan and implement a risk response, and record risk acceptance explicitly — and from ENISA's placement of vulnerability handling before delivery. It is marked as such so it is not mistaken for an explicit requirement.*

### 3.1 — alignment with XLS-0001

v3.0's Gate 0 proposed adding a `Security Considerations` section without noticing that XLS-0001 has required one since it merged on 2 December 2025. The framework duplicated a requirement and left the real gap — what *sufficient* means, and who decides — untouched. A second correction landed during review: §4.4.4, added 24 November 2026, gives patches documents, numbers and their own `Security Considerations`. An earlier draft said patches had no status, which was true of the page at xls.xrpl.org and false of the repository. Every clause reference here is taken from the repository at `752405f`, because the site lags it.

| Ref | Change | Gate | Basis |
|-----|--------|------|-------|
| R13 | Gate 0 re-scoped from "require a security section" to "define sufficiency and name the reviewer": the requirement already exists, the test does not | 0 | XLS-0001 §4.3 |
| R14 | Gate 1's invariant schedule anchored to the template's `Invariants` section and extended to cross-object properties, because the template's unit of analysis is the ledger entry | 1 | XLS-0001 §4.4.3.2.9 |
| R15 | Freeze, pseudo-account and invariant content reclassified as non-conformance with existing template MUSTs, not as missing requirements | 0, 1 | XLS-0001 §4.4.3.2.7, §4.4.3.2.8, §4.4.3.2.9 |
| R16 | New section mapping all seven gates to XLS-0001, including the three things the process explicitly declines to do | all | XLS-0001 §7.1.2 |
| R17 | Dependency rule re-based on §4.4.4: the process now defines patches as documents, but says nothing about activation order, so enforcement needs a release-ordering rule rather than a convention | new | XLS-0001 §4.4.4 |
| R18 | XLS-0001 added to "What Already Works"; v3.0 omitted the most important existing artefact in the process | all | XLS-0001 |

### 3.2 — three events, and the release gap

The gates were drawn as one sequence and reviewed as one. They are three: merge, build and publish, activation. The first and third were covered. The second — the tag-triggered build that signs and publishes the packages validators install — was covered by nothing.

Gate 2 was also re-based. Its evidence was three pull requests from 2025 described as merged without approval. Re-checked against the review record, all three carried approvals before merge: PR #5060 eight, #5224 three, #5270 four. The gate survives on a different argument — approvals exist, security review does not; 241 of the last 500 merges are author-merges; no `CODEOWNERS` file requires anyone in particular to review anything — and the 2025 merge that had 212 review comments and five change requests is now evidence of the opposite of what it was cited for.

| Ref | Change | Gate | Basis |
|-----|--------|------|-------|
| R19 | Gate 2 re-based on the measured review record, with four restated rules | 2 | SSDF PW.7.1, PW.7.2 |
| R20 | New section separating the three events and their actors | all | — |
| R21 | New Gate 7: release integrity — protected tags, protected environment, two-party release, provenance, a reproducibility statement | 7 | SSDF PS.2.1, PS.3.1–3.2; SLSA v1.2 L2–L3 |
| R22 | "Separation of Duties" section replaced: it restated Gate 2, and the cross-event view was the thing missing | 2, 7 | NCSC, Protect your code repository |
