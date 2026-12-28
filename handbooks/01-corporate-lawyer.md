# Prompting Handbook: Corporate & Commercial Lawyer

> Instead of prompting *"make this contract airtight"* or *"spot the legal issues"*, use the exact functional terms that courts, deal partners, and treatises rely on.

## Canonical ("Dusty") Literature

- **Kenneth A. Adams**, *A Manual of Style for Contract Drafting* (ABA, 5th ed.) — the standard taxonomy of contract language.
- **Tina L. Stark**, *Drafting Contracts: How and Why Lawyers Do What They Do* (Aspen, 3rd ed.) — translating business deals into enforceable provisions.
- **E. Allan Farnsworth**, *Contracts* / *Restatement (Second) of Contracts* — common-law contract formation, breach, and remedies.
- **ABA Mergers & Acquisitions Committee**, *Private Target M&A Deal Points Study* — market norms for caps, baskets, survival, and sandbagging.
- **Federal Rules of Civil Procedure (FRCP)** & **IRAC** legal analysis method — pleadings, discovery, burdens, and issue framing.

---

## Task 1: Drafting & Reviewing Commercial Contracts

**Amateur prompt:** *"Rewrite this agreement so it's clear, fair, and protects us."*

### Key Unlocker Terms

- **categories of contract language** → separates obligations (*shall*), prohibitions (*shall not*), discretion (*may*), conditions (*if/must*), policy, and representations instead of mushy *"will"*
- **operative verbs & defined terms** → forces every obligation to trace back to a single unambiguous actor and capitalized definition
- **conditions precedent** → makes one party's duty legally contingent on another event actually occurring first
- **deemed / notwithstanding** → flags legal fictions and override clauses that silently trump other sections
- **ambiguity vs. vagueness** → distinguishes two-meaning sentences (semantic/syntactic ambiguity) from judgment-call standards (*commercially reasonable efforts*)
- **efforts standards hierarchy** → pins down *best efforts*, *reasonable best efforts*, and *commercially reasonable efforts* under the governing jurisdiction
- **order of precedence** → decides whether the SOW, MSA, schedule, or DPA wins when terms conflict
- **integration / merger clause** → cuts off prior emails, pitch decks, and verbal promises
- **survival clause** → keeps confidentiality, indemnity, IP, and limitation of liability alive after termination
- **assignment & change of control** → stops a counterparty from flipping the contract to a competitor or buyer

### Key Distinctions

- **Obligation vs. condition:** Breaching an obligation triggers damages; failing a condition excuses performance.
- **Void vs. voidable:** Void never existed; voidable stands until a party elects to rescind.
- **"Shall" vs. "may":** Mandatory duty vs. optional permission.

### Classic Trap to Forbid

Never leave *"will"* as a catch-all verb, never assume US law applies without naming the governing jurisdiction, and never skip the definitions clause or boilerplate.

### Copy-Paste Prompt

```text
Review this contract under [JURISDICTION] law using Ken Adams's categories of contract language.
1. Check every "will", "shall", "may", and "must" for misaligned obligation, discretion, or condition precedent.
2. Flag syntactic/semantic ambiguity, unanchored defined terms, and vague efforts standards.
3. Audit the order of precedence, integration/merger clause, survival clause, and assignment/change-of-control triggers.
4. Return a table: Clause | Defect Category | Legal Consequence | Exact Redline.
```

---

## Task 2: Allocating Risk & Liability

**Amateur prompt:** *"Make sure we don't get screwed if something goes wrong."*

### Key Unlocker Terms

- **indemnification (third-party vs. direct)** → shifts specific losses—and clarifies whether it covers only outside lawsuits or internal breach claims too
- **indemnification basket (deductible vs. tipping)** → sets the minimum loss floor; *deductible* pays only the excess, *tipping* pays dollar one once crossed
- **de minimis threshold** → ignores tiny individual claims before they even count toward the basket
- **liability cap & super-cap** → splits ordinary breach caps (e.g., 12 months' fees) from elevated caps for data/IP/confidentiality
- **carve-outs** → isolates uncapped risks (fraud, willful misconduct, IP infringement, payment obligations)
- **consequential damages waiver** → excludes indirect/lost-profit damages—and forces you to define what counts as *direct* damages
- **representations vs. warranties** → distinguishes statements of past/present fact (fraud/rescission exposure) from promises of future conformity (contract damages)
- **knowledge qualifier (actual vs. constructive)** → limits a rep to what named executives *actually knew* vs. *should have known after due inquiry*
- **material adverse effect / change (MAE/MAC)** → allocates catastrophic downside between signing and closing, with explicit carve-outs
- **exclusive remedy clause** → stops a counterparty from stacking tort or statutory claims on top of contractual remedies

### Key Distinctions

- **Deductible vs. tipping basket:** $100k loss over a $50k deductible pays $50k; over a $50k tipping basket pays $100k.
- **Indemnity vs. warranty:** Indemnity shifts specific known risks regardless of causation rules; warranty promises conformity and triggers damages/mitigation.

### Classic Trap to Forbid

Do not blindly waive "indirect and consequential damages" while also trying to recover lost revenue or third-party indemnity losses without an explicit carve-out.

### Copy-Paste Prompt

```text
Redline the risk-allocation architecture of this [MSA / SPA] from the [BUYER / SELLER / VENDOR / CUSTOMER] perspective.
Analyze: (1) third-party vs. direct indemnity scope, (2) de minimis, deductible vs. tipping basket, (3) general cap vs. super-cap vs. uncapped carve-outs, (4) consequential damages waiver interactions, (5) representations/warranties, knowledge qualifiers, and survival periods, (6) exclusive remedy language.
Flag any internal contradiction where a carve-out fails to pierce the cap or damages waiver.
```

---

## Task 3: Legal Due Diligence (M&A / Financing)

**Amateur prompt:** *"Check these documents for red flags."*

### Key Unlocker Terms

- **change-of-control / anti-assignment consent** → spots contracts that terminate or require counterparty approval upon acquisition
- **exclusivity & MFN (most-favored-nation)** → uncovers hidden pricing locks or growth-blocking non-competes
- **IP chain of title & work-made-for-hire** → verifies every founder, contractor, and employee validly assigned IP without open-source copyleft taint
- **encumbrances, liens & UCC filings** → checks whether assets are actually free to sell or pledged to lenders
- **materiality threshold & disclosure schedules** → separates deal-breaking exposures from routine operational noise
- **pending, threatened, or contingent liabilities** → catches litigation, regulatory inquiries, tax audits, and warranty tails
- **sandbagging (pro vs. anti)** → determines whether the buyer can still claim indemnity for issues discovered in diligence
- **key-person & termination-for-convenience** → quantifies how much revenue can walk out the door tomorrow
- **related-party transactions** → flags non-arm's-length leases, loans, or IP licenses
- **statutory/regulatory license transferability** → checks whether operating permits survive the transaction structure (asset vs. stock deal)

### Key Distinctions

- **Asset deal vs. stock/share deal:** Asset deals cherry-pick liabilities but trigger more assignment consents; stock deals preserve contracts but inherit hidden liabilities.
- **Pre-closing covenant vs. closing condition:** A promise to act between signing and closing vs. a gate that allows walk-away if unmet.

### Classic Trap to Forbid

Do not produce an undifferentiated summary of every clause. Group findings by **deal impact**: *walk-away*, *price adjustment / escrow*, *closing condition / consent*, or *post-closing remediation*.

### Copy-Paste Prompt

```text
Perform a [BUY-SIDE / SELL-SIDE] legal due diligence triage of the attached documents for a [STOCK / ASSET] deal in [JURISDICTION].
Screen specifically for: change-of-control/anti-assignment, IP chain of title, MFN/exclusivity, liens/encumbrances, termination-for-convenience, related-party deals, and contingent liabilities.
Classify each finding as: (1) Deal-breaker, (2) Price/Escrow/Special Indemnity item, (3) Closing Consent/Condition, or (4) Post-Closing Fix. Cite exact clause numbers.
```

---

## Task 4: Dispute Resolution & Litigation Strategy

**Amateur prompt:** *"Give me arguments to win this dispute."*

### Key Unlocker Terms

- **IRAC (issue, rule, application, conclusion)** → forces disciplined legal reasoning tied to actual elements of a claim
- **elements of a cause of action** → checklists every fact required to win (e.g., duty, breach, causation, damages)
- **affirmative defenses** → attacks the claim even if the facts are true (statute of limitations, waiver, estoppel, laches, unclean hands)
- **burden & standard of proof** → names who must prove what and how convincingly (*preponderance*, *clear and convincing*, *beyond a reasonable doubt*)
- **standing & ripeness** → checks whether the party is legally allowed to sue right now
- **spoliation & litigation hold** → prevents destruction of discoverable evidence and adverse-inference sanctions
- **mitigation of damages** → cuts recoverable loss by what the claimant reasonably could have avoided
- **liquidated damages vs. unenforceable penalty** → tests whether a fixed fee reflects a reasonable pre-estimate of loss
- **forum selection, choice of law & arbitration** → pins down *where*, *under whose law*, and *privately vs. publicly* the fight happens
- **holding vs. dicta** → separates binding court rules from non-binding commentary

### Key Distinctions

- **Procedural vs. substantive defense:** Winning on jurisdiction/limitation/pleading standard vs. winning on the merits.
- **Compensatory vs. consequential vs. punitive damages:** Direct benefit-of-the-bargain vs. foreseeable knock-on vs. punishment.

### Classic Trap to Forbid

Never argue fairness (*"it's unfair"*). Never skip the limitation period or dispute-escalation notice requirement (mediation/arbitration pre-condition).

### Copy-Paste Prompt

```text
Analyze this dispute under [JURISDICTION] law using strict IRAC.
1. List the governing causes of action and check whether every required element is supported by evidence.
2. Identify procedural bars (standing, jurisdiction, limitation period, mandatory notice/escalation clause) and affirmative defenses.
3. Assess damages (expectation, reliance, consequential, liquidated damages enforceability, and duty to mitigate).
4. State the burden/standard of proof and flag the single weakest evidentiary link on each side.
```

---

## Task 5: Regulatory & Compliance Alignment

**Amateur prompt:** *"Make sure this policy follows the law."*

### Key Unlocker Terms

- **sources of law hierarchy** → separates binding statute/regulation from non-binding agency guidance or industry standards
- **scope & applicability trigger** → tests revenue, headcount, data volume, or nexus thresholds before assuming a rule applies
- **safe harbor & exemptions** → identifies built-in legal pathways that reduce liability or eliminate compliance burdens
- **controller vs. processor (fiduciary vs. arm's-length)** → assigns the correct statutory role before drafting obligations
- **extraterritorial reach / nexus** → catches foreign laws triggered by customers, servers, or payments
- **strict liability vs. negligence / scienter** → distinguishes zero-excuse violations from intent- or care-based standards
- **audit trail & contemporaneous documentation** → builds proof that satisfies regulators during enforcement
- **notice & breach-reporting deadlines** → tracks statutory clocks (e.g., 72 hours) and mandatory recipients
- **materiality & escalation governance** → defines who owns sign-off, board reporting, and exception approval
- **administrative penalties vs. private right of action** → separates government fines from customer class-action risk

### Key Distinctions

- **Binding rule vs. supervisory guidance:** Enforceable statutory duty vs. interpretive expectation.
- **Substantive requirement vs. evidentiary compliance:** Actually doing the thing vs. being able to prove you did it.

### Classic Trap to Forbid

Do not blend multiple jurisdictions' laws into one generic checklist. Do not cite rules without flagging their effective date and applicability threshold.

### Copy-Paste Prompt

```text
Conduct a regulatory gap analysis of this [PRODUCT / POLICY / WORKFLOW] under [SPECIFIC STATUTE/FRAMEWORK] in [JURISDICTION] as of [DATE].
1. Confirm applicability triggers, nexus, and statutory role (e.g., controller/processor, regulated entity/vendor).
2. Map each binding statutory duty separately from agency guidance or best practice.
3. Identify safe harbors, exemptions, statutory notice clocks, and required contemporaneous records.
4. Distinguish administrative fine exposure from private right of action risk.
```

---

## Quick Swap Table

- *"Make it airtight"* → *"Audit every obligation/condition/discretion under MSCD categories and verify exclusive remedy and survival."*
- *"Protect us from liability"* → *"Draft asymmetric cap, super-cap, tipping/deductible basket, carve-outs, and consequential damages carve-back."*
- *"Find red flags"* → *"Triage change-of-control, IP chain of title, liens, MFN, and contingent liabilities by deal impact."*
- *"Help me win this fight"* → *"Run IRAC on elements, affirmative defenses, limitation period, burden of proof, and mitigation."*
- *"Check compliance"* → *"Separate binding statute from guidance, test applicability nexus, list safe harbors and statutory clocks."*
