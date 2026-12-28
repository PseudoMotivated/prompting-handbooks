# Prompting Handbook: Consultant for Construction Companies

> Instead of prompting *"why is this project late?"*, *"review this claim"*, or *"improve our margins"*, use the exact dusty standards, protocols, forensic methods, and contractor-finance terms used by claims experts, quantity surveyors, and construction turnaround advisors.

## Canonical ("Dusty") Literature & Industry Standards

- **Society of Construction Law (SCL)**, *Delay and Disruption Protocol*, 2nd Edition (2017) — standard guidance on EOT, concurrent delay, float, and disruption.
- **AACE International**, *Recommended Practice 29R-03: Forensic Schedule Analysis* — the 9 formal forensic schedule analysis methods (MIPs 3.1–3.9).
- **AACE International**, *Recommended Practice 18R-97: Cost Estimate Classification System* — estimate maturity Classes 1–5 and accuracy bands.
- **FIDIC** (*Red, Yellow, Silver Books*, 1999 & 2017) / **NEC4** / **AIA A201** — standard construction contracts, notice time-bars, early warnings, compensation events.
- **ANSI/EIA-748** & **PMI PMBOK** — Earned Value Management (EVM): PV, EV, AC, CPI, SPI, EAC, ETC.
- **Lean Construction Institute (LCI)** / **Glenn Ballard & Greg Howell** — *Last Planner System (LPS)*, *Make-Ready*, *Percent Plan Complete (PPC)*, *Takt Time Planning*.
- **James G. Zack Jr. / Barry B. Bramble & Michael T. Callahan** — *Construction Delay Claims* & forensic damages (*Measured Mile*, *Modified Total Cost*, *Eichleay Formula*).
- **CFMA / AICPA Construction Audit Guides** — *Percentage-of-Completion (PoC)*, *WIP schedule*, *overbilling/underbilling*, *profit fade*, *bonding capacity*.

---

## Task 1: Project Planning, Scheduling & Forensic Delay Analysis

**Amateur prompt:** *"Analyze why this construction schedule slipped and who is responsible."*

### Key Unlocker Terms

- **critical path method (CPM) & longest path** → identifies the exact sequence of zero-float activities driving the completion date—not just *"late tasks"*
- **total float vs. free float (and float ownership)** → tests whether a delay consumes project completion buffer or only delays a successor; checks who *owns* the float (*"first-come, first-served"* vs. project asset)
- **SCL Protocol 2nd Ed. & AACE RP 29R-03 (MIPs 3.1–3.9)** → names the formal forensic methodology (*Time Impact Analysis*, *Windows / Time Slice*, *Collapsed As-Built*, *As-Planned vs. As-Built*, *Impacted As-Planned*)
- **prospective vs. retrospective analysis** → distinguishes contemporaneous EOT projection (during the job) from forensic hindsight reconstruction
- **excusable vs. non-excusable / compensable vs. non-compensable delay** → separates *time only* (EOT for weather/force majeure), *time + money* (owner-caused), and *liquidated damages exposure* (contractor-caused)
- **concurrent delay** → flags overlapping owner and contractor delays on the critical path (usually *time, no money* under SCL / common law)
- **pacing delay** → separates deliberately slowing down non-critical work to match another party's delay from true culpable delay
- **logic ties (FS, SS, FF, SF), leads/lags & open ends** → audits schedule integrity (DCMA 14-point check) for manipulated constraints or broken dependencies
- **resource leveling & schedule compression (crashing vs. fast-tracking)** → distinguishes adding crew/overtime cost vs. overlapping sequential work (rework risk)
- **contemporaneous schedule updates & baseline integrity** → checks whether the analyst used real-time progress records instead of a cherry-picked fantasy baseline

### Key Distinctions

- **Delay vs. disruption:** Late completion of the project (time) vs. loss of labor/equipment productivity from interference (cost, even if finished on time).
- **Observational vs. modeled method (29R-03):** Comparing actual updates (*Windows*) vs. inserting/extracting fragnets (*TIA / Collapsed As-Built*).

### Classic Trap to Forbid

Never analyze delay on a bar chart without verifying **CPM logic integrity** (hard constraints, negative float, missing ties). Never confuse a late *non-critical* activity with critical-path delay.

### Copy-Paste Prompt

```text
Perform a forensic delay analysis review of this project chronology under SCL Delay and Disruption Protocol (2nd Ed.) and AACE RP 29R-03.
1. Audit schedule integrity first (logic ties, open ends, hard constraints, baseline reliability, DCMA 14-point flags).
2. Select and justify the appropriate AACE 29R-03 / SCL method (e.g., contemporaneous Time Impact Analysis vs. Time Slice Windows vs. Collapsed As-Built) based on available records.
3. Classify each delay event on the longest path as Excusable/Non-Excusable and Compensable/Non-Compensable, checking float ownership, concurrent delay, and pacing.
4. Separate Extension of Time (EOT) entitlement from prolongation cost entitlement.
```

---

## Task 2: Cost Estimating, Quantity Surveying & Margin Protection (WIP / Cash Flow)

**Amateur prompt:** *"Check our budget, cost estimate, and why our margins are shrinking."*

### Key Unlocker Terms

- **AACE 18R-97 Estimate Classes (Class 5 → Class 1)** → ties accuracy range (e.g., −20%/+30% vs. −5%/+10%) directly to engineering/scope definition maturity
- **work-in-progress (WIP) schedule & Percentage-of-Completion (PoC)** → reconciles *earned revenue* (costs incurred / EAC) against *billings to date*
- **overbilling vs. underbilling (CIE vs. BIE)** → spots *Billings in Excess of Costs* (cash-positive, danger of *front-loading* / spending future money) vs. *Costs in Excess of Billings* (unbilled work, dispute/cash-crunch warning)
- **profit fade / margin fade** → measures estimated job margin shrinking from bid/start to closeout—a leading indicator of estimating or field-control failure
- **cost-to-complete / EAC & ETC (Earned Value: CPI, SPI)** → calculates realistic final cost using `EAC = BAC / CPI` rather than wishful thinking
- **contingency vs. management reserve vs. escalation** → separates *known-unknown* risk inside the estimate from owner-held reserve and inflation
- **cost code / WBS / CSI MasterFormat / BoQ breakdown** → pins overruns to specific trade packages, labor hours, equipment, and material rates—not a blended blob
- **retention / retainage & cash-conversion cycle** → tracks held-back cash (5–10%) and payment lag eroding contractor working capital
- **bonding capacity & surety underwriting ratios** → flags how stale overbilling, underbilling, or margin fade shrinks single-job/aggregate surety limits
- **price-quantity-productivity variance** → decomposes any overrun into *unit rate variance*, *quantity take-off error*, and *labor productivity loss*

### Key Distinctions

- **Markup vs. gross margin:** 25% markup on $100 cost ($125 price) is only a 20% gross margin—mixing them quietly kills contractors.
- **Cash in the bank vs. earned profit:** Heavy overbilling makes a failing contractor look cash-rich right before bankruptcy.

### Classic Trap to Forbid

Never trust a contractor's "percentage complete" based on *billings* instead of *costs incurred / physical installed quantities*. Never lump profit fade into one company average—expose job-by-job WIP fade.

### Copy-Paste Prompt

```text
Audit this contractor's [ESTIMATE / WIP SCHEDULE / COST REPORT] using AACE 18R-97, ANSI/EIA-748 EVM, and CFMA construction WIP standards.
1. Classify the estimate maturity (Class 1–5) and separate base cost, contingency, escalation, and markup vs. gross margin.
2. Calculate earned revenue (PoC), overbillings (BIE), underbillings (CIE), CPI/SPI, and realistic EAC/ETC (flagging front-loading or stale underbillings).
3. Quantify profit fade job-by-job and decompose variances into unit rate, quantity take-off, and labor productivity.
4. Highlight impacts on working-capital runway, retainage drag, and surety bonding capacity.
```

---

## Task 3: Contract Administration, Claims & Change-Order Management

**Amateur prompt:** *"Write a claim letter for extra costs and more time on this job."*

### Key Unlocker Terms

- **condition precedent / time-bar notice (FIDIC Sub-Clause 20.1 / 20.2)** → checks strict written notice deadlines (e.g., 28 days) where missing the clock can forfeit the entire claim (*no notice, no claim*)
- **extension of time (EOT) vs. prolongation cost vs. acceleration** → splits schedule relief (avoiding liquidated damages) from time-related site overhead and constructive acceleration
- **variation / change order vs. constructive change** → captures directed changes *and* owner actions/RFIs/defective specs that silently add scope without a formal VO
- **NEC4 early warning & compensation event (CE)** → leverages proactive risk-register notices and contemporaneous quotation assessment instead of post-hoc fights
- **measured mile analysis** → proves labor disruption by comparing productivity in an *unimpacted* period/zone against an *impacted* period/zone on the **same project** (gold standard)
- **total cost vs. modified total cost method** → fallback damages formula (*actual − bid*), allowed only when causation/impracticability/bid-reasonableness prerequisites are met and contractor errors are deducted
- **Eichleay formula (unabsorbed home-office overhead)** → calculates corporate overhead recovery during owner-caused suspension/delay (strict legal prerequisites)
- **liquidated damages (LD) vs. penalty** → tests whether daily delay fees reflect a genuine pre-estimate of loss and verifies whether owner delay sets time *"at large"*
- **contemporaneous records (daily logs, RFIs, labour sheets, photos)** → ties every dollar and day to verifiable site evidence, not retrospective narrative
- **global claim / rolled-up claim risk** → warns against lumping dozens of unrelated events into one claim without proving event-by-event causation

### Key Distinctions

- **Entitlement vs. quantum:** Proving you *legally have the right* to claim (clause + notice + causation) vs. proving *how much* it cost (audit-ready calculation).
- **Direct cost vs. prolongation vs. disruption:** Extra materials/scope vs. staying on site longer vs. working less efficiently per hour.

### Classic Trap to Forbid

Never submit a **global claim** or **total cost claim** if contemporaneous records exist for a **Measured Mile** or event-specific costing. Never skip checking the contract's **condition precedent notice time-bar** first.

### Copy-Paste Prompt

```text
Assess/structure a construction claim under [FIDIC RED/YELLOW/SILVER / NEC4 / AIA A201 / CUSTOM] from the [CONTRACTOR / EMPLOYER] side.
1. Check contractual entitlement first: exact clause citation, condition precedent / time-bar notice compliance, and contemporaneous record strength.
2. Separate the claim cleanly into: (a) Variation/Extra Scope, (b) EOT & Prolongation Cost, (c) Disruption, (d) Constructive Acceleration, and (e) Home-Office Overhead (e.g., Eichleay prerequisites).
3. Select the defensible quantum method (Measured Mile first; Modified Total Cost only if justified with contractor-error deductions)—flag any global-claim weakness.
4. Provide a concise rebuttal/risk list covering what the opposing party will attack first.
```

---

## Task 4: Risk Management, Procurement & Subcontractor Strategy

**Amateur prompt:** *"How should we buy out these subcontractors and reduce risk?"*

### Key Unlocker Terms

- **project delivery method (DBB, DB, CMAR, EPC, IPD)** → clarifies *who owns design risk* and whether the contractor faces single-point lump-sum responsibility
- **contract pricing mechanism (Lump Sum / GMP / Unit Rate / Cost-Plus)** → maps risk allocation between owner and contractor based on scope completeness
- **bid leveling / scope-gap analysis (apples-to-apples)** → strips exclusions, qualifications, and missing items from low bids so *"cheapest quote"* doesn't explode via change orders
- **back-to-back / flow-down clauses** → passes prime-contract notice periods, warranties, LDs, and payment terms (*pay-when-paid* vs. *pay-if-paid*) down to subcontractors
- **buyout variance (budget vs. award)** → measures gain or loss immediately when subcontract packages lock in
- **performance & payment bonds / parent-company guarantee / LOC** → protects against mid-job subcontractor insolvency
- **interface / battery-limit matrix** → assigns ownership of messy handover seams (e.g., MEP penetrations, waterproofing-to-facade, testing & commissioning)
- **long-lead procurement & escalation/force majeure clauses** → flags materials/equipment whose lead time drives the critical path
- **risk register (probability × impact, owner, EMV, trigger)** → converts vague worries into priced, owned contingencies with clear mitigation actions
- **spearin doctrine / design liability boundary** → tests whether defective owner-furnished drawings shift rework cost back onto the owner

### Key Distinctions

- **Pay-when-paid vs. pay-if-paid:** Timing mechanism (pay within a reasonable time) vs. true condition precedent (sub bears owner-insolvency risk, where enforceable).
- **Risk transfer vs. risk pricing:** Pushing unmanageable risk onto a sub who can't control it simply buys hidden bid fat or bankruptcy.

### Classic Trap to Forbid

Never recommend the lowest bid without a **bid-leveling / exclusion matrix**. Never leave **interface / battery limits** unowned between adjacent trades.

### Copy-Paste Prompt

```text
Evaluate the procurement and risk-allocation strategy for [PROJECT / TRADE PACKAGES] under [DELIVERY METHOD] and [PRICING TYPE].
1. Perform a bid-leveling and scope-gap audit (exclusions, qualifications, assumptions, escalation, long-lead risks).
2. Check flow-down / back-to-back alignment (notice clocks, LDs, warranties, pay-when-paid vs. pay-if-paid, design liability / Spearin boundary).
3. Build an interface / battery-limit matrix for high-risk trade seams and specify security (bonds, retainage, LOC).
4. Rank top 5 risks in a risk register with Owner, Mitigation, Contingency/EMV basis, and Early Warning trigger.
```

---

## Task 5: Site Productivity, Lean Delivery & Operational Turnaround

**Amateur prompt:** *"Our jobsite is chaotic and losing money on labor. Help us turn it around."*

### Key Unlocker Terms

- **Last Planner System (LPS)** → connects *Master Schedule → Phase Pull Plan → 6-week Make-Ready → Weekly Work Plan → Daily Huddles*
- **Percent Plan Complete (PPC)** → measures *reliable promising* (`tasks completed / tasks committed`)—NOT just percent of project finished
- **constraints analysis & make-ready screening** → removes blockers (RFIs, drawings, materials, permits, access, inspections) *before* crews arrive on site
- **reasons for variance (5 Whys / root-cause log)** → categorizes every missed weekly promise (design, material, predecessor, labor, weather) to fix the system
- **Wrench Time / Direct Work vs. Indirect / Waste** → quantifies how much of a paid shift crews actually install work vs. wait, walk, search, or rework
- **Takt Time Planning & work-area zoning** → creates steady, repeatable crew rhythm across floors/zones so trades stop stacking on top of each other
- **trade stacking & mobilization/demobilization waste** → spots overlapping crews killing productivity when schedules crash
- **Advanced Work Packaging (AWP) / Installation Work Packages (IWP)** → issues small, constraint-free field packets matched to crew shifts
- **rework / cost of poor quality (COPQ) & punch-list discipline** → stops paying crews twice to fix sloppy first-time installation
- **turnaround cash triage (13-week cash forecast + stop-the-bleeding controls)** → stabilizes distressed contractors with strict PO approval, change-order lock, and labor-hour tracking

### Key Distinctions

- **High PPC vs. on-schedule:** PPC measures promise reliability; you still need the Make-Ready plan tied to the Milestone/CPM schedule.
- **Working harder (overtime/stacking) vs. flow:** Adding bodies to a constrained zone lowers productivity (Brooks's Law on concrete) and drives margin fade.

### Classic Trap to Forbid

Never tell a struggling jobsite to *"just add more crews and run overtime"* before clearing constraints and checking **trade stacking / wrench time**. Never track progress by *"percent complete gut feel"* instead of installed quantities + **earned hours**.

### Copy-Paste Prompt

```text
Design an operational turnaround and site-productivity plan for [PROJECT / CONTRACTOR] experiencing [SYMPTOMS: labor overrun, missed milestones, rework, cash crunch].
1. Deploy Last Planner System controls: Phase Pull Plan, 6-week Make-Ready constraints log, Weekly Work Plan, PPC tracking, and Reasons-for-Variance root-cause categories.
2. Diagnose productivity loss (wrench time, trade stacking, rework/COPQ, mobilization waste, missing IWPs/drawings/materials)—do NOT prescribe blind overtime.
3. Add Takt-time zoning or constraint-free work packaging to restore crew flow.
4. For company-level distress, include a 13-week cash-flow triage, daily earned-hour tracking, PO/change-order freeze gates, and 30/60/90-day leading KPIs.
```

---

## Quick Swap Table

- *"Why is this job late?"* → *"DCMA 14-point schedule audit, AACE 29R-03/SCL Protocol method, longest path, float ownership, concurrent delay, EOT vs. prolongation."*
- *"Why are margins shrinking?"* → *"WIP schedule PoC, overbilling/underbilling (BIE/CIE), job-by-job profit fade, EAC/CPI, markup vs. margin, surety bonding impact."*
- *"Write a claim letter"* → *"Check condition precedent/time-bar notice first, separate entitlement from quantum, use Measured Mile over global/total cost, assess Eichleay prerequisites."*
- *"Pick the best sub quote"* → *"Bid-leveling exclusion matrix, flow-down clauses (pay-when-paid vs. pay-if-paid), interface/battery-limit matrix, bonds & risk register."*
- *"Fix our chaotic jobsite"* → *"Last Planner System, PPC, Make-Ready constraints analysis, reasons for variance, wrench time, trade stacking, Takt planning, 13-week cash triage."*
