# Prompting Handbook: Financial Analyst / Equity & Valuation Specialist

> Instead of prompting *"is this company a good buy?"* or *"value this business"*, use the exact corporate finance, forensic accounting, and credit-analysis terms from the classic treatises.

## Canonical ("Dusty") Literature

- **Tim Koller, Marc Goedhart & David Wessels (McKinsey & Co.)**, *Valuation: Measuring and Managing the Value of Companies* (Wiley, 7th ed.) — ROIC, growth, economic profit, DCF mechanics.
- **Aswath Damodaran**, *Damodaran on Valuation* / *Investment Valuation* — FCFF vs. FCFE, cost of capital, intrinsic valuation.
- **Benjamin Graham & David Dodd**, *Security Analysis* — margin of safety, normalized earnings power, balance-sheet scrutiny.
- **Howard M. Schilit**, *Financial Shenanigans* — earnings manipulation, cash-flow distortions, aggressive revenue recognition.
- **Messod D. Beneish** — *Beneish M-Score* (1999) forensic earnings-manipulation screening ratios.
- **Stephen H. Penman**, *Financial Statement Analysis and Security Valuation* — residual earnings, operating vs. financing reformulation.

---

## Task 1: Company Valuation (DCF, Comps, SOTP)

**Amateur prompt:** *"Build a valuation for this company and tell me what it's worth."*

### Key Unlocker Terms

- **FCFF vs. FCFE** → keeps cash flows matched to the right discount rate (*FCFF* → WACC → Enterprise Value; *FCFE* → Cost of Equity → Equity Value)
- **ROIC vs. WACC spread** → verifies whether growth actually creates value or destroys it (growth with ROIC < WACC destroys value)
- **enterprise value (EV) to equity value bridge** → systematically reconciles debt, cash, minority interest, preferred stock, leases, and pensions
- **terminal value consistency** → checks that perpetual growth rate (*g*) ≤ long-term nominal GDP and matches reinvestment rate (*g / RONIC*)
- **exit multiple vs. perpetuity growth cross-check** → exposes aggressive terminal assumptions by converting one into the other
- **mid-year convention** → stops undervaluing evenly earned annual cash flows by discounting them at year-end
- **treasury stock method (TSM)** → accurately calculates diluted share count from options and RSUs
- **normalized working capital & maintenance vs. growth capex** → strips out one-time timing swings and expansion spend when estimating steady-state FCF
- **trading comps vs. precedent transactions** → separates minority public multiples from control-premium M&A multiples
- **sum-of-the-parts (SOTP) & conglomerate discount** → values distinct business segments separately when blended multiples lie

### Key Distinctions

- **Price vs. value:** What the market quotes today vs. risk-adjusted present value of future cash flows.
- **EV multiples vs. Equity multiples:** Never put an equity numerator (P/E) against an operating denominator (EBITDA).

### Classic Trap to Forbid

Never let terminal value exceed ~70–80% of EV without stress-testing *g* and *RONIC*. Never mix FCFF with Cost of Equity or omit stock-based compensation as a real economic expense.

### Copy-Paste Prompt

```text
Build a rigorous valuation critique/model for [COMPANY] using McKinsey Valuation (Koller) and Damodaran conventions.
1. Choose and justify FCFF (discounted at WACC) vs. FCFE (discounted at Cost of Equity) and show the full EV-to-equity bridge.
2. Check ROIC vs. WACC spread, reinvestment rate consistency (g = ROIC × Reinvestment Rate), and treat SBC as a real expense.
3. Cross-check terminal value using BOTH perpetuity growth and implied exit multiple, flagging sensitivity to WACC ±100 bps and g ±50 bps.
4. Separate maintenance vs. growth capex and apply the treasury stock method for diluted shares.
```

---

## Task 2: Financial Statement Analysis & Earnings Quality

**Amateur prompt:** *"Analyze these financials and tell me how the business is doing."*

### Key Unlocker Terms

- **operating vs. financing reformulation** → separates core business assets/profits from capital-structure noise (Penman)
- **accrual anomaly / cash conversion (CFO / Net Income)** → checks whether reported profits actually turn into cash
- **working capital days (DSO, DIO, DPO)** → detects channel stuffing (rising DSO), obsolete inventory (rising DIO), or supplier squeezing (rising DPO)
- **Beneish M-Score indicators** → screens DSRI, GMI, AQI, SGI, DEPI, SGAI, LVGI, and TATA for earnings manipulation risk
- **Schilit's financial shenanigans** → hunts premature revenue, bogus revenue, shifting expenses forward, or hiding liabilities off-balance-sheet
- **GAAP/IFRS vs. Non-GAAP bridge** → audits "adjusted EBITDA" add-backs for recurring "one-time" restructuring or SBC
- **effective tax rate vs. statutory rate** → flags unsustainable tax benefits propping up EPS
- **deferred revenue & RPO (remaining performance obligations)** → separates billed-but-unearned cash from true forward demand
- **gross-to-net / capitalized software costs** → catches expenses quietly shifted onto the balance sheet to inflate EBITDA
- **DuPont decomposition** → splits ROE into *net margin × asset turnover × financial leverage* to separate skill from debt

### Key Distinctions

- **Accounting earnings vs. economic cash flow:** Accruals can be managed; free cash flow is much harder to fake.
- **Operating leverage vs. financial leverage:** Fixed-cost sensitivity vs. debt-interest sensitivity.

### Classic Trap to Forbid

Never take "Adjusted EBITDA" or management's "non-recurring" labels at face value. Always reconcile Net Income → Cash Flow from Operations → Free Cash Flow.

### Copy-Paste Prompt

```text
Conduct an earnings-quality and forensic review of [COMPANY]'s financial statements using Schilit (Financial Shenanigans) and Penman principles.
1. Reconcile Net Income to CFO and FCF, checking cash conversion and accrual bloat.
2. Calculate/trend DSO, DIO, DPO, deferred revenue, and DuPont ROE decomposition.
3. Audit every Non-GAAP adjustment and capitalized cost (software, R&D, leases) for recurring "one-time" abuse.
4. Screen against the Beneish M-Score risk dimensions and flag the top 3 red flags or accounting distortions with line-item references.
```

---

## Task 3: Credit, Liquidity & Downside Risk

**Amateur prompt:** *"Is this company safe or risky?"*

### Key Unlocker Terms

- **interest coverage (EBIT / Interest & EBITDA−CapEx / Interest)** → tests ability to pay debt service out of real operating cash
- **net leverage (Net Debt / EBITDA)** → measures debt load relative to recurring earning power
- **fixed-charge coverage ratio (FCCR)** → includes leases, mandatory amortization, and cash taxes—not just interest
- **debt maturity wall & refinancing risk** → maps when principal comes due against current liquidity
- **maintenance vs. incurrence covenants** → separates quarterly tripwire defaults from action-triggered limits (bond-style)
- **headroom / covenant cushion** → quantifies how far EBITDA can fall before breaching a covenant
- **liquidity runway (cash + undrawn revolver − restricted cash)** → checks immediate survival under stress
- **structural subordination** → tracks whether cash flows sit behind subsidiaries' creditors
- **sensitivity / downside / break-even scenario** → models revenue/margin shock rather than linear extrapolation
- **off-balance-sheet obligations** → catches operating leases, guarantees, litigation, and factoring programs

### Key Distinctions

- **Solvency vs. liquidity:** Long-term assets > liabilities vs. having cash to pay Tuesday's payroll and maturities.
- **Base case vs. stress case:** Most likely path vs. correlated downturn where revenue drops *and* refinancing freezes.

### Classic Trap to Forbid

Never measure safety using EBITDA alone when capex or working capital eats the cash. Never ignore debt maturity timing.

### Copy-Paste Prompt

```text
Evaluate creditworthiness, liquidity, and downside risk for [COMPANY].
1. Compute net leverage, EBIT interest coverage, (EBITDA − CapEx)/Interest, and fixed-charge coverage.
2. Map the debt maturity wall, available liquidity (excluding restricted cash), and any structural subordination or off-balance-sheet obligations.
3. Audit maintenance vs. incurrence covenants and estimate exact EBITDA decline required to breach them (headroom).
4. Run a severe downside stress test (revenue −[X]%, margin −[Y] bps) and report liquidity runway and covenant status.
```

---

## Task 4: Investment Memos & Thesis-Driven Recommendations

**Amateur prompt:** *"Write a memo explaining why this is a good investment."*

### Key Unlocker Terms

- **variant perception** → states what the market believes, what you believe differently, and *why* you're right
- **margin of safety** → quantifies downside protection relative to intrinsic value (Graham & Dodd)
- **key value drivers & unit economics** → anchors the thesis in 3–5 measurable variables (ARPU, churn, gross margin, utilization, ROIC)
- **pre-mortem / bear case (steel-manned)** → writes the strongest possible argument for losing money *before* pitching the bull case
- **catalysts & time horizon** → specifies what event closes the gap between price and value and when
- **thesis-breaking criteria (kill switch)** → defines observable facts that would prove you wrong and force an exit
- **base rate / outside view** → checks how often similar companies achieved the projected growth or margin
- **implied expectations (reverse DCF)** → derives what growth/margin the *current stock price* already assumes
- **asymmetry / risk-reward skew** → compares probability-weighted upside against permanent capital loss
- **falsifiable KPIs** → lists exact quarterly metrics to monitor

### Key Distinctions

- **Good company vs. good investment:** Quality determines durability; price determines expected return.
- **Story vs. expectations:** Never pitch a narrative without comparing it against what the market already prices in.

### Classic Trap to Forbid

Do not write a one-sided marketing pitch. Never omit a **reverse DCF / implied expectations** check or **kill criteria**.

### Copy-Paste Prompt

```text
Draft a decision-grade investment memo on [COMPANY] at [PRICE/VALUATION].
1. State the variant perception: what current valuation implies (reverse DCF) vs. our view.
2. Anchor on 3–5 unit-economic / ROIC value drivers and historical base rates.
3. Present a steel-manned Bear Case / Pre-Mortem before the Bull Case, plus probability-weighted Upside/Base/Downside scenarios.
4. Define explicit catalysts, margin of safety, and 3 falsifiable thesis-breaking criteria ("kill switch").
```

---

## Task 5: Capital Allocation, M&A & ROIC

**Amateur prompt:** *"Should the company buy this target / do buybacks / expand?"*

### Key Unlocker Terms

- **accretion / dilution analysis** → tests EPS impact—and flags why *EPS accretion alone does NOT mean value creation*
- **incremental ROIC (ROIIC)** → measures return on *new* dollars deployed, not legacy assets
- **cost vs. revenue synergies (risk-adjusted)** → discounts revenue synergies heavily and deducts integration costs
- **NPV of deal vs. purchase price** → checks whether the present value of standalone + synergies exceeds the acquisition premium paid
- **opportunity cost / hurdle rate** → compares every dollar against debt paydown, buybacks, or organic reinvestment
- **buyback value math (intrinsic value vs. market price)** → clarifies buybacks create value *only* when repurchased below intrinsic value
- **capital structure & tax shield (WACC trade-off)** → balances interest tax deductibility against financial distress costs
- **earn-outs & contingent consideration** → aligns price with uncertain future performance
- **integration risk & dis-synergies** → accounts for customer churn, culture clash, and lost focus
- **payback period & J-curve** → tracks near-term cash drain before returns arrive

### Key Distinctions

- **EPS accretion vs. value creation:** Debt-funded deals look EPS-accretive even when they destroy ROIC and NPV.
- **Legacy ROIC vs. incremental ROIC:** A great historical return can mask terrible marginal capital allocation.

### Classic Trap to Forbid

Never justify an acquisition solely because it is "EPS accretive" or "strategic." Always compare **present value of synergies − integration cost − premium paid**.

### Copy-Paste Prompt

```text
Evaluate this capital allocation decision ([M&A / BUYBACK / CAPEX]) for [COMPANY] using McKinsey Valuation capital-allocation principles.
1. Estimate incremental ROIC (ROIIC) vs. WACC hurdle rate and compare against alternative uses (debt paydown, buyback, organic capex).
2. For M&A, calculate value created = PV(risk-adjusted cost & revenue synergies) − integration costs − acquisition premium; do NOT confuse EPS accretion with NPV.
3. Account for dis-synergies, balance-sheet/leverage impact, and financing-mix trade-offs.
4. Recommend Proceed / Restructure / Pass with explicit hurdle conditions.
```

---

## Quick Swap Table

- *"Value this company"* → *"FCFF/WACC vs. FCFE/Ke, EV-to-equity bridge, ROIC−WACC spread, terminal value consistency, TSM diluted shares."*
- *"How are the financials?"* → *"Reformulate operating vs. financing, reconcile Net Income→CFO→FCF, check DSO/DIO/DPO, audit Non-GAAP, screen Beneish/Schilit."*
- *"Is it safe?"* → *"Fixed-charge coverage, debt maturity wall, covenant headroom, off-balance-sheet obligations, downside stress test."*
- *"Is it a good buy?"* → *"Reverse DCF implied expectations, variant perception, margin of safety, steel-manned pre-mortem, kill-switch KPIs."*
- *"Should they acquire X?"* → *"Incremental ROIC vs. WACC, NPV of risk-adjusted synergies minus premium and integration cost (ignore EPS accretion alone)."*
