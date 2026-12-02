# How Secure Should the XRP Ledger Be?

**Date:** 2026-03-05 (updated 2026-03-25; re-based 2026-12-02)
**Author:** Chris Lethaby (Vinylwasp), with Claude Opus
**Audience:** XRPL validators, XRP community, ecosystem builders
**Status:** Discussion

**Update (2026-12-02):** Asset figures re-based, and the argument re-anchored. Every figure that could be re-read is now a dated reading from a single day (2026-12-02) rather than an estimate from an unknown month; the one that could not be re-read is marked as such. The case argues from dependency rather than from market capitalisation. The headline number has fallen by roughly a quarter — XRP's market cap is ~$59bn against ~$87bn in February — while the number of regulated institutions depending on the ledger has risen to 1,700+ across 85+ licences. Amendment-level findings are deliberately excluded from this document: it makes the comparative case, and the amendment-level evidence lives in the companion studies.

**Update (2026-03-25 — retained):** Market figures in the original text reflected mid-February 2026 values. All factual claims in the companion [Batch analysis](XLS-0056-secure-dev.md) have been independently verified against primary sources (GitHub API, official XRPL blog). The [governance proposal](XRPL-Release-Governance.md) has since been rewritten through v3.1; references in this document point at that version.

---

## The Question

The XRP Ledger is no longer an experiment. It is a production financial platform securing tens of billions of dollars in assets, processing payments for 300+ financial institutions, and positioning itself as the infrastructure layer for the next generation of global finance.

The question is not whether the XRPL *is* secure. The question is whether it is secure *enough* for what it has become, and what it is becoming.

This document examines what the XRPL protects, what it aspires to become, what organisations protecting comparable value do for security, and where the gaps are.

---

## What the XRPL Protects Today

### The Numbers

| Asset or relationship | Figure | Read on | Notes |
|---|---|---|---|
| **XRP** | ~$59.4bn market cap | 2026-12-02 | The only asset on the ledger with no issuer, and therefore no counterparty. Five spot ETFs trading in the US. |
| **Stablecoins on the XRPL** | $768.8M market cap | 2026-12-02 | rwa.xyz; RLUSD is $747.5M of it, against Ripple's own "more than $1bn issued" on 2026-10-27 — issued and outstanding are not the same measure |
| **RLUSD, all chains** | ~$2.85bn market cap | 2026-12-02 | NYDFS-regulated; integrated into Ripple Payments; deliberately multi-chain, so its growth is not an XRPL signal |
| **RWA, distributed** | $3.23bn | 2026-12-02 | rwa.xyz, excluding stablecoins; 458 RWA assets. Largest: JMWH energy token $2.6bn, Franklin Templeton $194.6M, Ondo $186.0M, VERT $116.1M |
| **RWA, represented** | $3.12bn | 2026-12-02 | Digital twins — the category CSD BR's mirror phase sits in — also excluding stablecoins |
| **Total tokenised, excluding XRP** | $7.12bn | 2026-12-02 | The three rows above, summed: distributed plus represented plus stablecoins. The platform league table on the same page totals $4.00bn because it covers distributed and stablecoins only, which is a useful cross-check on the split |
| **RWA transfer volume, 30 days** | $2.30bn | 2026-12-02 | The use measure rather than the holding measure, and rising fast from a near-zero base |
| **Third-party RWA issuers** | 248 of 489 RWA-class MPT issuances | Nov 2026 | Independent issuers — about half the RWA-class issuance on the ledger, the rest Ripple-mediated |
| **Other stablecoins** | Growing | — | EURCV (Societe Generale, MiCA-compliant), USDC (Circle, native), XSGD (StraitsX), EUROP, USDB |
| **DEX and AMM** | ~$47M TVL | Feb 2026, not re-based | 22,000+ AMM pools; native order book DEX |

One row is marked "not re-based", and the marking is deliberate. A figure that has not been checked since February should not be restated as though it had been.

The on-ledger asset value is therefore in the region of **$66bn**: XRP's market cap of $59.4bn plus $7.1bn of tokenised assets, both read on the same day. That is down by roughly a quarter against the ~$90bn this document was originally built around.

The movement that matters is inside the total rather than in it. On the categories this document previously put at ~$2.3bn — real-world assets, excluding stablecoins — the ledger now carries $6.35bn, which is as close to trebled as makes no difference. The speculative float shrank over the same period. So the ledger holds more institution-issued assets and a smaller XRP balance than it did in February, and a value framing cannot see that shift. A count of dependent institutions can.

Every one of those assets (the XRP, the stablecoins, the tokenised treasuries, the diamond certificates, the energy tokens) still depends on the same consensus protocol, the same transaction validation logic, and the same amendment governance process.

That last sentence was doing two jobs, and a falling price separates them. $66bn is the **loss exposure** — what would be lost if the protocol failed. It is not the **dependency measure**, which is a count of regulated entities whose records, client assets or settlement rest on the ledger. That count has moved the other way, and the rest of this document argues from it rather than from the first.

Two further properties of the asset base matter to that argument, and the earlier text did not state them. XRP has no issuer, so no entity can freeze it on the ledger — but a custodial exchange can freeze what it custodies, so the property holds only under self-custody. Every other asset is an issuer's liability and carries the issuer's discretion: a token issuer can freeze a trust line, deep-freeze it, freeze every counterparty at once, claw tokens back, restrict who may hold them, and choose whether they may be transferred at all. Those are the controls a regulated issuer is *required* to have. Which is why the requirement in this document lands on the issuer, and why the ledger's job is to make that control surface legible rather than to hold it.

### The Businesses

The XRPL is not just a ledger. It is the foundation for an ecosystem of regulated financial businesses, and the count of those relationships is now the figure this document rests on.

- **Ripple's own book.** More than 1,700 institutions, corporates and enterprises, across 85+ licences and registrations and 60+ payout markets. Over $16 trillion of transactions were *enabled* across Ripple's products in 2025 — a denominator for a migration claim, not a measure of on-ledger volume, and the distinction matters here.
- **The estate is bought, not built.** Six acquisitions in two years, two of them over $1bn, in Ripple's own words: Metaco and Palisade into Custody, Hidden Road at $1.25bn into Prime, Fortress Trust, Rail, GTreasury into Treasury, Standard Custody & Trust, and 40% of Tranglo. Hidden Road clears approximately $3 trillion annually for 300+ institutional clients and went live on DTCC's National Securities Clearing Corporation on 2 March 2026.
- **Ripple Custody** provides institutional-grade digital asset custody with Ethereum and Solana staking capabilities.
- **Third-party deployments, named.** CSD BR, Brazil's challenger central securities depository, is mirroring BTG Pactual fund-share records on the ledger under the MPT standard. Aviva Investors has two tokenised money-market fund classes live on a digital-twin basis. SBI Holdings operates SBI Ripple Asia and is launching RLUSD in Japan, with blockchain-based retail bonds on the Osaka Digital Exchange. BNY, DBS, Standard Chartered, Franklin Templeton, abrdn via Archax, Ondo, OpenEden, Mercado Bitcoin and VERT are all on the register.
- **Archax** targets $1 billion in tokenised assets on the XRPL by mid-2026.

The register assembled for this update holds **101 named customer and partner relationships**, built by reading Ripple's 250-release press archive, 644 insights posts and 15 published case studies rather than recalling names.

These are not speculative DeFi projects. They are regulated financial institutions with fiduciary obligations, compliance requirements, and customers who expect their assets to be safe.

Note the structure those third-party deployments share: most are **representations** of assets whose official record sits elsewhere. CSD BR's first phase is mirror-only — its own systems remain the system of record, so no legal or regulatory dependency on the ledger is created. Aviva's first two products tokenise existing fund classes rather than issuing natively. That is the rung the institutional market has reached, and it is why the count of relationships matters more than the count of assets.

---

## What the XRPL Aspires to Become

Ripple's stated ambition is not modest. The company is positioning the XRP Ledger as the infrastructure layer for global finance:

- **Replace SWIFT.** Ripple explicitly targets SWIFT's $150 trillion per year in cross-border payment flows. XRP settles in 3.5 seconds at 1,500+ TPS versus SWIFT's 24+ hour settlement at 5-7 TPS.
- **The Internet of Value.** XRP as a neutral bridge asset enabling interoperability between all currencies, including central bank digital currencies (CBDCs). Ripple has active CBDC partnerships with Palau, Bhutan, Montenegro, and Hong Kong.
- **"All the money."** Ripple targets the $120 trillion corporate treasury market (via its GTreasury acquisition), the global repo market, and institutional DeFi.
- **Institutional tokenisation.** The partnership pipeline (Ondo, Guggenheim, OpenEden, Archax, Aviva, Ctrl Alt) signals a strategy to make the XRPL the default rail for tokenised real-world assets.

Ripple holds 85+ global licences and registrations, including a conditional OCC national bank charter (the first for a crypto-native company), an EU EMI licence with passporting across all 27 member states, an FCA crypto registration, and an expanded MAS Major Payment Institution licence. It raised $500 million at a $40bn valuation on 5 November 2025, led by Fortress Investment Group and Citadel Securities with Pantera Capital, Galaxy Digital, Brevan Howard and Marshall Wace, alongside a $1bn tender at the same valuation and more than 25% of shares repurchased. PitchBook assigns a 96% IPO probability.

This is not a company hedging its bets. Ripple is building the XRPL into a financial infrastructure platform that competes directly with SWIFT, Visa, and the DTCC.

The question is whether the security governance matches the ambition.

---

## What Organisations Protecting Comparable Value Do

If the XRPL aspires to compete with SWIFT, Visa, and the DTCC, it is worth understanding how those organisations protect the value they handle.

### Visa

Visa processed $17 trillion in payment volume in FY2025 across 329 billion transactions. It has invested $12-13 billion in technology and cybersecurity over five years. Visa co-authored the PCI DSS standard, operates an active-active multi-stack architecture achieving 99.999% uptime, runs a private bug bounty on HackerOne, and has never suffered a confirmed breach of its core network. Every entity that touches Visa cardholder data must pass an independent PCI QSA audit.

### SWIFT

SWIFT transmits over 47 million financial messages per day, facilitating approximately $150 trillion per year in cross-border payments across 11,000+ institutions. After the 2016 Bangladesh Bank heist exposed endpoint security failures, SWIFT created the Customer Security Programme with 32 mandatory and advisory controls. Every SWIFT member must complete an annual independent security assessment; self-assessment alone is marked non-compliant. SWIFT is overseen by the National Bank of Belgium with cooperative oversight from G10 central banks.

### DTCC

The DTCC holds over $100 trillion in assets under custody and clears up to $13.2 trillion per day in fixed-income securities alone. It is designated a Systemically Important Financial Market Utility under Dodd-Frank, supervised by the SEC, the Federal Reserve, and the CFTC. It publishes quarterly CPMI-IOSCO Principles for FMIs disclosures, maintains a recovery time objective of less than 2 hours and recovery point objective of less than 30 seconds, and conducts periodic full data centre rotation tests. It complies with the 24 CPMI-IOSCO Principles covering risk management, governance, and operational reliability.

### NYSE / ICE

The NYSE is the world's largest stock exchange by listed market capitalisation (~$25 trillion). It operates under SEC Regulation SCI, which mandates annual compliance reviews, penetration testing at least every three years, risk-based system assessments, and immediate SEC notification for any system event. In 2021, a threat actor inserted malicious code into an ICE VPN device. ICE was fined $10 million, not for the breach, but for failing to report it within the required timeframe. The penalty was for the process failure, not the technical failure.

### The Pattern

These organisations share a common security governance pattern:

| Control | Visa | SWIFT | DTCC | NYSE |
|---|---|---|---|---|
| **Mandatory regulatory framework** | PCI DSS | CSCF (32 controls) | CPMI-IOSCO (24 principles) | Regulation SCI |
| **Independent security assessment** | PCI QSA audits | Annual, mandatory since 2021 | Quarterly disclosures | Annual SCI review + SEC exam |
| **Penetration testing** | Required by PCI | Required by CSCF | Expected by CPMI-IOSCO | Every 3 years minimum |
| **Incident reporting** | Mandatory | Mandatory | Mandatory | Mandatory (ICE fined $10M for delay) |
| **Change management** | Governed by 99.999% uptime SLA | Central bank oversight | SEC-approved rule changes | Regulation SCI mandates |
| **Resilience testing** | Active-active (no failover needed) | Cooperative oversight | RTO <2hr; DC rotation tests | Annual industry-wide DR tests |
| **Security investment** | $12-13B over 5 years | Not disclosed | Not disclosed | Not disclosed |

Every one of these organisations operates under mandatory security frameworks with independent assessment, compulsory incident reporting, regulated change management, and structured resilience testing.

### Outside the United States

Four examples, all American apart from SWIFT's Belgian incorporation, and the frameworks they answer to are American too. The obligation is not. One non-US operator and three non-US supervisors make the point.

**SIX (Switzerland).** SIX operates the Swiss stock exchange, and it operates Swiss Interbank Clearing — SIC — Switzerland's central payment system, on behalf of and under the supervision of the Swiss National Bank, continuously since 10 June 1987. SIC is designated a systemically important financial market infrastructure, which places it under the CPMI-IOSCO Principles and requires a published disclosure report against them.

Its current change programme is the useful comparison. The SIC estate is being consolidated onto a new platform, SIC5, and the migration is sequenced in public: instant payments went live on SIC5 in August 2024, reaching 78 receiving participants by the end of 2025; the RTGS service extended to weekend operation from April 2025; and the RTGS migration itself is scheduled for November 2026, which SIX describes as the last and most critical milestone. A systemically important payment system moving off a platform it has run for four decades does it as a dated, staged migration, with the new platform proven on a new service first.

**The supervisors.** The instruments are national, and they are specific:

| Supervisor | Instrument | Standing | What it requires |
|---|---|---|---|
| **MAS** (Singapore) | Guidelines on Risk Management Practices – Technology Risk, 18 January 2021 | Supervisory expectation across banks, insurers and capital-markets licensees | Technology risk governance, testing, incident management and third-party oversight — the standard against which MAS supervises, rather than a statutory rule |
| **FINMA** (Switzerland) | Circular 2023/1 *Operational risks and resilience – banks*, in force 1 January 2024 | Binding on banks, securities firms, financial groups and conglomerates | ICT governance, **change management**, incident management, cyber risk, critical-data risk, business continuity, and demonstrated operational resilience for critical services |
| **EU, applied by BaFin** (Germany) | DORA, Regulation (EU) 2022/2554, applicable since 17 January 2025 | Directly binding in every member state | An ICT risk-management framework, reporting of major ICT incidents, digital operational resilience testing, and oversight of critical third-party providers |

Note the shape of the German position rather than the name of the rule: when DORA superseded the sectoral national requirements, BaFin withdrew them — ZAIT, VAIT and KAIT expired on 16 January 2025, and BAIT will be repealed at the end of 2026 — because two overlapping regimes were judged worse than one. That is a change-control decision about a change-control regime, taken in public, with dates.

The pattern does not change outside the United States. It is the same obligation — evidence, independent assessment, incident reporting, controlled change — administered by a different supervisor, in a different currency.

---

## Where the XRPL Stands

The XRPL has none of these controls.

That statement requires context. The XRPL is a decentralised protocol, not a corporation. It cannot have a CISO, a board of directors, or a regulatory filing obligation in the traditional sense. Its architecture is fundamentally different from a centralised payment network.

But the assets it protects are not fundamentally different. A dollar of RLUSD on the XRPL has the same value as a dollar transiting SWIFT. A tokenised U.S. Treasury on the XRPL has the same value as one held in custody at the DTCC. The XRP in a validator operator's account is as real as the cash in a Visa settlement account.

The difference is not in what is protected. The difference is in how it is protected.

### What the XRPL Has

The XRPL is not without security properties. Its architecture provides meaningful protections:

- **Distributed consensus.** No single point of failure. The network tolerates up to 20% Byzantine validators.
- **Deterministic finality.** Transactions are final in 3-5 seconds. No probabilistic confirmation.
- **Open source.** The `rippled` codebase is publicly auditable by anyone.
- **Cryptographic integrity.** SHAMap Merkle trees provide cryptographic proofs of ledger state. Hash prefixes domain-separate different object types.
- **Invariant checks.** Eleven invariants run after every transaction to catch state violations before they are committed.
- **Reserve-based anti-spam.** Account and object reserves prevent trivial state bloat.
- **Amendment gating.** Protocol changes require 80% validator support sustained over two weeks.

These are real security properties. They are the reason the XRPL has operated for over a decade without a successful consensus-level attack on mainnet.

### What the XRPL Lacks

What the XRPL lacks is not technical capability. It is security governance: the structured processes that ensure the technical capability is applied consistently and that vulnerabilities are found before they reach production.

There is a subtler risk, too. Security posture does not only erode through dramatic failures; it erodes incrementally, one amendment at a time, through what might be called *amendment creep*. Each new feature widens the attack surface. Each new transaction type adds authentication paths, state transitions, and edge cases that must be defended in perpetuity. If validators treat amendment votes as routine approvals rather than consequential security decisions, the cumulative effect is a slow, silent weakening of the protocol's defences. Any reduction in the strength of existing security controls should be a deliberate, documented choice, not an unexamined side-effect of enthusiasm for new functionality. Validators hold the only veto in the XRPL's governance model. When they vote to activate an amendment, they are not simply endorsing a feature; they are accepting permanent responsibility for every security consequence that follows. That responsibility deserves the same rigour that a bank regulator applies to a rule change, not a reflexive yes to the latest proposal.

- **No mandatory security framework.** Visa has PCI DSS. SWIFT has CSCF. DTCC has CPMI-IOSCO. NYSE has Regulation SCI. The XRPL has no equivalent framework governing how code changes, security testing, or vulnerability management are conducted.

- **No independent security assessment.** Every SWIFT member undergoes annual independent assessment. Every Visa processor is audited by a QSA. The XRPL codebase has no mandatory independent security review process. Code reviews occur within a small team of developers.

- **No structured change management.** Production changes at Visa, SWIFT, the DTCC, and the NYSE go through documented, audited processes with risk assessment, independent review, and regulatory notification. XRPL amendments go from code merge to validator voting with no mandatory security gate in between.

- **No mandatory incident reporting.** ICE was fined $10 million for reporting a security incident late. The XRPL has no equivalent requirement. Vulnerability disclosures are voluntary and ad-hoc.

- **No coordinated resilience testing.** The DTCC rotates entire data centres. NYSE coordinates annual industry-wide disaster recovery tests. The XRPL has no structured resilience testing programme.

- **No formal threat modelling.** None of the TradFi organisations listed above would ship a major feature without a threat model. The XRPL's amendment process has no threat modelling requirement.

- **No security investment at comparable scale.** Visa alone has spent $12-13 billion on technology and security over five years. While the XRPL's open-source model amortises some costs, the total security investment in the protocol is orders of magnitude smaller.

---

## The Threat Landscape

The XRPL does not operate in a benign environment. The blockchain threat landscape is dominated by sophisticated, well-resourced adversaries:

- **North Korea's Lazarus Group** stole $2.02 billion in cryptocurrency in 2025 alone, accounting for 76% of all crypto service compromises. Their operational tempo increased 40% year-over-year. The FATF designated North Korea as "the most severe state-based threat to the integrity of crypto markets." Their techniques include supply chain compromise, social engineering via fake job offers, and cloud infrastructure hijacking.

- **The Bybit hack** (February 2025) resulted in a $1.5 billion loss, the largest cryptocurrency theft in history, via a supply chain compromise of a developer workstation that led to a JavaScript injection in the signing UI.

- **The xrpl.js supply chain attack** (April 2025) compromised a maintainer's npm credentials via phishing, injecting a backdoor into the official XRPL JavaScript library that exfiltrated private keys. The library had 135,000+ weekly downloads.

- **The XRPL itself experienced a 64-minute network halt** in February 2025 due to a consensus validation drift that required manual validator intervention.

These are not theoretical threats. They are documented incidents affecting the XRPL ecosystem and its peers. The adversaries are nation-state-level operators with demonstrated capability, persistence, and billion-dollar track records.

A companion document, [XRPL STRIDE Threat Model](XRPL-STRIDE-Threat-Model.md), provides a systematic decomposition of threats to the XRPL protocol using the STRIDE methodology, mapped to MITRE ATT&CK, AADAPT, and ATLAS frameworks.

---

## The Gap

> **The gap is not between the XRPL and perfection. The gap is between the XRPL and the minimum standard expected of infrastructure protecting this much value.**

| Dimension | TradFi Standard | XRPL Current State |
|---|---|---|
| **Assets protected** | Visa: $17T/year; SWIFT: $150T/year; DTCC: $100T+ custody | ~$66B on-ledger; RWA book nearly trebled since February; 1,700+ institutional relationships; $16T transactions enabled (2025) |
| **Mandatory security framework** | PCI DSS, CSCF, CPMI-IOSCO, Regulation SCI, MAS TRM, FINMA 2023/1, DORA | None |
| **Independent security review** | Required (annual or more frequent) | Voluntary; no mandatory process |
| **Threat modelling** | Standard practice before major changes | Not required; historically absent |
| **Penetration / adversarial testing** | Required (annually or more) | No structured programme |
| **Change management** | Audited, risk-assessed, independently reviewed | Code merge to amendment voting with no mandatory gate |
| **Incident reporting** | Mandatory; fines for late reporting | Voluntary |
| **Resilience testing** | Structured, recurring, coordinated | None |
| **Security investment** | Billions of dollars | Orders of magnitude less |

---

## The Answer

How secure should the XRPL be?

**As secure as the value it protects demands.**

If the XRPL protects ~$66 billion in on-ledger assets today — $6.35 billion of it tokenised real-world assets — and settles ~$2.3 billion a month in transfers, it should have security governance proportionate to that. If it aspires to handle $150 trillion in cross-border payments (as Ripple's SWIFT replacement ambition implies) it should have security governance proportionate to that ambition.

This does not mean the XRPL needs to replicate a bank's organisational structure. It cannot and should not. Decentralisation is a feature, not a bug.

But decentralisation is not a substitute for security governance. The XRPL can be decentralised *and* have:

- **A mandatory security evidence pack** for amendments entering validator voting, including threat models, adversarial test results, independent review attestations
- **Structured testnet validation** with amendment-scoped bug bounties before code reaches the mainnet voting window
- **Independent security review** of consensus-critical code by parties outside the feature development team
- **A defined threat modelling process** for protocol changes, open to community participation
- **Formal incident disclosure requirements** with defined timelines
- **Coordinated resilience testing** for the validator network

Each of these is specified, with the evidence artefact it requires and the published practice it implements, in the [governance proposal](XRPL-Release-Governance.md): v3.1's seven gates, from Gate 0 (specification security considerations) through Gate 5 (validator evidence) to Gate 6 (post-activation monitoring), anchored to NIST SSDF, OWASP SAMM, the NCSC's eight principles, CISA Secure by Design and SLSA, and mapped clause by clause onto the standards process it either satisfies or fills. The list above is the summary; the gates are the mechanism.

None of these require centralisation. All of them require discipline.

---

## What Validators Can Do

Validators are the final governance mechanism on the XRPL. When they vote on an amendment, they are making a decision that affects every account, every token, and every asset on the ledger.

Today, validators make that decision with almost no structured security evidence. They receive a specification and source code. They do not receive threat models, adversarial test results, security attestations, testnet validation reports, or independent review confirmations.

Validators can change this by adopting a simple principle:

> [!IMPORTANT]
> **In the absence of security evidence, vote no.**
>
> If an amendment has no threat model, vote no. If it has no adversarial test matrix, vote no. If the code was self-merged, vote no. If no independent security review occurred, vote no.
>
> This is not obstructionism. A threat model, adversarial testing and independent review are not optional extras in this sector: they are the evidence base regulated institutions operate on, required by supervisors and scheme rules alike — PCI DSS, the SWIFT Customer Security Programme, CPMI-IOSCO, Regulation SCI, and DORA's requirement that third-party and open-source code be tested before deployment. An amendment that cannot survive that standard should not consume protocol complexity and validator trust.

One qualification is worth adding. The last artefact in that pack — an independent review attestation with a declared conflict position — is the one no document in this repository can supply, because it depends on who is available to give it. That is a question about the reviewer market, not about the proposal.

The XRPL has earned its place in the financial system through technical innovation and a decade of reliable operation. The next chapter (regulated stablecoins, tokenised treasuries, institutional DeFi, SWIFT-scale payment flows) requires security governance that matches the ambition.

The infrastructure exists. The community exists. The question is whether the discipline follows.

---

## Companion Documents

- [XRPL STRIDE Threat Model](XRPL-STRIDE-Threat-Model.md): Systematic threat decomposition of the XRPL protocol, mapped to MITRE ATT&CK, AADAPT and ATLAS
- [XRPL Release Governance](XRPL-Release-Governance.md): v3.1 — seven gates, each anchored to a published practice clause and to the clause of the standards process it satisfies or fills
- [XRPL vs TradFi Governance Comparison](XRPL-vs-TradFi-Governance-Comparison.md): A structured comparison of amendment governance against Visa, SWIFT, the DTCC and NYSE/ICE

## Sources

- [CoinGecko API, XRP and RLUSD](https://www.coingecko.com/) — market capitalisations read live on 2026-12-02
- [CoinMarketCap, XRP](https://coinmarketcap.com/currencies/xrp/)
- [CoinLaw, RLUSD Statistics](https://coinlaw.io/rlusd-statistics/)
- [24/7 Wall St, XRPL Tokenized Assets](https://247wallst.com/investing/2026/02/27/xrpl-has-added-more-tokenized-assets-in-2-months-than-all-of-2025-why-isnt-xrp-price-reacting/)
- [CoinLaw, Ripple Statistics](https://coinlaw.io/ripple-labs-statistics/)
- [CCN, Beyond XRP Price: Ripple 2026](https://www.ccn.com/education/crypto/beyond-xrp-price-ripple-2026-matters/)
- [Yahoo Finance, Hidden Road DTCC](https://finance.yahoo.com/news/hidden-road-officially-goes-live-052823575.html)
- [Visa FY2025 Earnings](https://s1.q4cdn.com/050606653/files/doc_financials/2025/q4/Q4-2025-Earnings-Release_vF.pdf)
- [Visa Cybersecurity Investment](https://www.paymentsdive.com/news/visa-investment-cybersecurity-threats-fraud-scams/709878/)
- [SWIFT Customer Security Programme](https://www.swift.com/myswift/customer-security-programme-csp/security-controls)
- [SWIFT Traffic Highlights](https://www.swift.com/about-us/swift-traffic-highlights)
- [DTCC Operational Resilience](https://www.dtcc.com/operational-resilience)
- [DTCC CPMI-IOSCO Disclosures](https://www.dtcc.com/-/media/Files/Downloads/legal/policy-and-compliance/CPMI-IOSCO-Public-Quantitative-Disclosures---Q3-2025.pdf)
- [SNB, The Swiss Interbank Clearing (SIC) payment system](https://www.snb.ch/en/the-snb/mandates-goals/payment-transactions/swiss-interbank-clearing)
- [SIX Interbank Clearing, Financial Statements 2025](https://www.six-group.com/dam/download/banking-services/interbank-clearing/annual-reports/annual-report-2025.pdf)
- [MAS, Guidelines on Risk Management Practices – Technology Risk](https://www.mas.gov.sg/regulation/guidelines/technology-risk-management-guidelines)
- [FINMA, Circular 2023/1 Operational risks and resilience – banks](https://www.finma.ch/en/~/media/finma/dokumente/dokumentencenter/myfinma/rundschreiben/finma-rs-2023-01-20221207.pdf)
- [DORA, Regulation (EU) 2022/2554](https://eur-lex.europa.eu/eli/reg/2022/2554/oj)
- [DORA ICT risk management RTS, Delegated Regulation (EU) 2024/1774, Art. 16](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202401774)
- [Deutsche Bundesbank, BAIT / DORA](https://www.bundesbank.de/en/tasks/financial-supervision/individual-aspects/risk-management/bait/bait-dora-741194)
- [SEC, Regulation SCI](https://www.sec.gov/rules-regulations/2015/12/regulation-systems-compliance-integrity)
- [SEC, ICE $10M Penalty](https://www.sec.gov/newsroom/press-releases/2024-63)
- [Crypto Hackers Stole $3.4B in 2025](https://blockchain.news/news/crypto-hackers-stole-3-4b-2025-north-korea-lazarus-group)
- [North Korea $2.02B Crypto Theft 2025](https://thehackernews.com/2025/12/north-korea-linked-hackers-steal-202.html)
- [Bybit Hack Technical Analysis, NCC Group](https://www.nccgroup.com/research-blog/in-depth-technical-analysis-of-the-bybit-hack/)
- [XRPL xrpl.js Supply Chain Attack](https://xrpl.org/blog/2025/vulnerabilitydisclosurereport-bug-apr2025)
- [XRPL Consensus Protections](https://xrpl.org/docs/concepts/consensus-protocol/consensus-protections)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [MITRE AADAPT](https://aadapt.mitre.org/)

**Provenance for the 2026-12-02 re-base.** Three sources, and each figure in this document belongs to one of them.

- **Institutional counts** — the 1,700+ institutions, 85+ licences, 60+ payout markets, the 101-relationship register and the acquisition history — are Ripple's own published figures, from its press releases and its product documentation at `docs.ripple.com`. They are not independent estimates, and they are not presented as such. The receipts are held in a local reference wiki built from Ripple's public content library and sitemap; where a figure is Ripple's claim about itself, this document says so.
- **On-ledger value** — RWA distributed and represented, the stablecoin float, holder counts and 30-day transfer volumes — is [rwa.xyz](https://app.rwa.xyz/networks/xrp-ledger), read on 2 December 2026. It is the only source in this document that measures the ledger rather than describing it.
- **Market capitalisations** are CoinGecko, read on the same day.

No figure here comes from an amendment registry, and this document makes no claim about any individual amendment.

The 101-relationship register was assembled on 2026-11-17 and re-issued on 2026-11-25 from 250 press releases, 644 insights posts and 15 published case studies, with row-level receipts retained. It is not published; its derived instruments are the [companion studies](#companion-documents) in this repository. A reader who wants a name checked should say which one, because the alternative is trusting a number's authority rather than its source.
