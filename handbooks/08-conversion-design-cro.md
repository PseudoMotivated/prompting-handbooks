# Prompting Handbook: Conversion Copywriter, CRO & Web Strategist

> Instead of prompting *"deslopify this landing page"*, *"make the copy punchier"*, or *"why doesn't my good-looking site convert?"*, use the exact positioning, direct-response, information-economics, typographic, and experimentation terminology from canonical advertising, CRO, typography, and testing literature.

## Canonical ("Dusty") Literature

- **Claude C. Hopkins**, *Scientific Advertising* (1923) — tracked accountability, specificity over superlatives, *reason-why* copy, sampling/offers, salesmanship in print.
- **John Caples**, *Tested Advertising Methods* (1932; 5th ed. 1997) — empirical split-tested headline categories (self-interest, news, curiosity, specificity) and offer mechanics.
- **Eugene M. Schwartz**, *Breakthrough Advertising* (1966) — *Five Stages of Awareness*, *Five Stages of Market Sophistication*, unique mechanism, channeling existing desire.
- **David Ogilvy**, *Confessions of an Advertising Man* (1963) & *Ogilvy on Advertising* (1983) — research-led positioning, factual headlines, long-copy caption readership, editorial layout rules.
- **Robert W. Bly**, *The Copywriter's Handbook* (1985) — feature-to-benefit translation, CTA friction, objection sequencing, editing mechanics.
- **April Dunford**, *Obviously Awesome* (2019) — 5-component positioning (competitive alternatives, unique attributes, value, target segment, market category).
- **Flint McGlaughlin (MECLABS Institute)**, *Conversion Sequence Heuristic* — $C = 4m + 3v + 2(i - f) - 2a$ (motivation, value proposition, incentive, friction, anxiety).
- **Chris Goward (WiderFunnel)**, *You Should Test That* (Wiley, 2012) — **LIFT Model** (value proposition, relevance, clarity, urgency, distraction, anxiety) and **PIE** prioritization.
- **Steve Krug**, *Don't Make Me Think* (2000; 3rd ed. 2014) — scanning over reading, trunk test, billboard design, goodwill reservoir.
- **Phillip Nelson** (1970, 1974), **Michael Spence** (1973/1974), **Vincent Crawford & Joel Sobel** (1982), & **Paul Milgrom & John Roberts** (1986) — search vs. experience goods, *costly signaling*, *cheap talk*, advertising as credible signal.
- **B.J. Fogg**, *Stanford Guidelines for Web Credibility* (2002), **Robert Cialdini**, *Influence* (1984), & **Harry Brignull**, *Deceptive Patterns* (2010 taxonomy; book 2023) — empirical trust cues, persuasion levers, dark-pattern exclusions.
- **Jan Tschichold**, *The New Typography* (1928), **Josef Müller-Brockmann**, *Grid Systems in Graphic Design* (1981), **Robert Bringhurst**, *The Elements of Typographic Style* (1992), **Ellen Lupton**, *Thinking with Type* (2004/2010), **Massimo Vignelli**, *The Vignelli Canon* (2010), **Luke Wroblewski** (content-first / mobile-first, 2011), **Samantha Warren** (*Style Tiles*, 2011), & **Matthew Butterick** (*Practical Typography*).
- **Ron Kohavi, Diane Tang & Ya Xu**, *Trustworthy Online Controlled Experiments* (Cambridge Univ. Press, 2020) — **SRM**, **MDE**, statistical power, peeking/optional stopping, **OEC**, guardrail metrics, Twyman's Law.

---

## Task 1: Positioning, Message Clarity & Competitive Differentiation

**Amateur prompt:** *"Rewrite my hero section so it sounds clearer, sharper, and less generic."*

### Key Unlocker Terms

- **competitive alternatives (including status quo — Dunford)** → forces naming what buyers actually do without your product (spreadsheets, manual email, hiring, doing nothing) instead of inventing straw-man rivals
- **unique attributes vs. table stakes (Dunford)** → strips shared category features (*"fast, secure, cloud-based"*) down to capabilities competitors verifiably lack
- **attribute-to-value chain ("so what?" test — Dunford)** → converts technical features into concrete buyer outcomes measured in time, money, or risk avoided
- **best-fit target segment (Dunford)** → names the specific role, company stage, and trigger condition that feels the pain acutely instead of *"modern teams"*
- **market category frame (Dunford)** → selects the existing category noun (*"invoicing app for freelancers"*) that instantly triggers the right mental comparison and price anchor
- **Five Stages of Awareness (Schwartz)** → matches headline explicitness to reader knowledge (*Unaware, Problem-Aware, Solution-Aware, Product-Aware, Most-Aware*)
- **Five Stages of Market Sophistication (Schwartz)** → calibrates claim style to market skepticism (direct claim at Stage 1 → enlarged claim at Stage 2 → *unique mechanism* at Stage 3 → elaborated mechanism at Stage 4 → identity at Stage 5)
- **unique mechanism (Schwartz)** → names the concrete causal process explaining *why* the product produces the promised result when prospects already distrust bare claims
- **substitutability test (verbal logo-swap)** → flags any headline, subhead, or proof line that stays true if pasted onto three random competitors' homepages
- **channeling existing desire (Schwartz)** → anchors messaging in a documented buyer job or pain phrase rather than attempting to educate prospects into a brand-new problem

### Key Distinctions

- **Value proposition vs. tagline:** Concrete comparative answer to *"why buy this instead of the alternative?"* vs. memorable slogan that sells nothing to a stranger.
- **Stage of awareness vs. stage of sophistication:** How much *this reader* knows about your product vs. how jaded *the whole market* is from repeated competitor claims.

### Classic Trap to Forbid

Never write a hero headline containing category-blind verbs (*"elevate," "empower," "supercharge," "unlock," "transform," "reimagine," "seamless"*) or omit what the product literally **is** as a plain noun. If a competitor can swap in their logo unchanged, delete the line.

### Copy-Paste Prompt

```text
Act as a Product Positioning Strategist (Dunford / Schwartz) rewriting the above-the-fold positioning for [PRODUCT].
Context: [CURRENT HERO COPY], [ACTUAL PRODUCT MECHANISM], [BEST-FIT CUSTOMERS], [PRIMARY SOURCE OF TRAFFIC].
1. List real Competitive Alternatives (including status quo/manual workarounds), isolate Unique Attributes vs. table stakes, and map each to measurable buyer Value.
2. Pick the narrowest Best-Fit Target Segment and Market Category Frame using plain nouns—zero abstract verbs or slogans.
3. Diagnose the dominant traffic's Stage of Awareness (1–5) and Stage of Market Sophistication (1–5); introduce a concrete Unique Mechanism if sophistication >= 3.
4. Run the verbal logo-swap Substitutability Test on every drafted headline and subhead; reject any line that fits a rival or lacks a concrete outcome.
```

---

## Task 2: Direct-Response Conversion Copywriting & Offer Architecture

**Amateur prompt:** *"Write punchy, high-converting landing page copy with strong power words."*

### Key Unlocker Terms

- **specificity over superlatives (Hopkins)** → replaces vague claims (*"fast," "many clients," "industry-leading"*) with exact figures, durations, counts, and boundaries (*"send an invoice in 30 seconds"*)
- **reason-why copy (Hopkins)** → pairs every benefit claim with a verifiable operational explanation of *how* or *why* it happens
- **headline appeal taxonomy (Caples)** → drafts test variants across distinct proven angles (*self-interest*, *news*, *curiosity*, *specificity/proof*) instead of minor synonym swaps
- **feature → advantage → benefit → proof chain (Bly)** → forces every sales block to answer *what it is, what it does, what the buyer gets, and why to believe it*
- **research-led factual copy & caption density (Ogilvy)** → puts core selling facts inside headlines, subheads, and image captions where scanners actually stop
- **voice-of-customer (VoC) literal phrasing** → lifts exact problem nouns, objections, and desired outcomes verbatim from reviews, tickets, and sales calls instead of internal jargon
- **objection handling matrix** → lists top 5 reasons a qualified prospect refuses to click (price, switching cost, lock-in, effort, fit) and answers each adjacent to the claim triggering it
- **risk reversal & concrete guarantee** → shifts failure risk from buyer to seller via bounded, falsifiable terms (*"first 10 invoices free, no card required"*, *"30-day full refund"*)
- **action-outcome CTA + click-trigger microcopy** → replaces generic verbs (*"Submit," "Learn more"*) with the exact next-step payoff (*"Send your first invoice"*) plus friction-reducing text immediately beneath
- **word-economy pass (zero filler)** → deletes every throat-clearing phrase, hedge, and intensifier (*"next-level," "modern," "actually," "simply," "that helps you"*) that carries zero propositional information

### Key Distinctions

- **Benefit vs. feature:** Measurable buyer change (*"cut month-end close from 4 days to 3 hours"*) vs. product attribute (*"automated CSV reconciliation"*).
- **Specific claim vs. "power word":** Falsifiable concrete fact (*"389-page manual," "30 seconds"*) vs. hype adjectives (*"ultimate," "revolutionary," "game-changing"*) that depress credibility.

### Classic Trap to Forbid

Never pad copy with ad-agency fluff, exclamation marks, or *"power word"* lists detached from product facts. Never invent customer numbers, savings, or testimonials—insert `[VERIFIED METRIC]` placeholders where real evidence is missing.

### Copy-Paste Prompt

```text
Act as a Direct-Response Copywriter (Hopkins / Caples / Ogilvy / Bly) drafting conversion copy for [PAGE / OFFER].
Inputs: [POSITIONING BRIEF], [VERIFIED PROOF & NUMBERS], [RAW CUSTOMER QUOTES / OBJECTIONS], [OFFER & PRICING].
1. Anchor every claim in Specificity and Reason-Why facts—flag missing facts as [NEEDS SOURCE] instead of inventing metrics or quotes.
2. Draft 4 Headline variants spanning Caples's angles (self-interest, news, specificity, curiosity) using literal Voice-of-Customer nouns.
3. Structure body sections via Feature → Advantage → Benefit → Proof, embed core facts in subheads and captions (Ogilvy), and map an Objection Handling Matrix.
4. Close with bounded Risk Reversal, one action-outcome CTA, and click-trigger microcopy; run a Word-Economy Pass deleting all hype adjectives and filler.
```

---

## Task 3: Landing-Page Conversion Teardown (Heuristic CRO)

**Amateur prompt:** *"Roast my landing page and tell me why people aren't converting."*

### Key Unlocker Terms

- **MECLABS Conversion Sequence Heuristic ($C = 4m + 3v + 2(i - f) - 2a$)** → orders diagnostic priority by psychological weight: *motivation (4)* and *value proposition (3)* before *incentive/friction (2)* or *anxiety (−2)*
- **LIFT Model 6-factor audit (Goward)** → evaluates every section across *value proposition* (core), *relevance, clarity, urgency* (drivers), and *distraction, anxiety* (inhibitors)
- **message match (source-to-page continuity)** → verifies the landing headline and visual echo the exact promise, term, and intent of the inbound ad, search query, or referral link
- **Krug's Trunk Test (5-second orientation)** → checks whether a cold visitor immediately sees: *what site is this, what can I do here, why this instead of alternatives, and where do I click first?*
- **attention ratio (links/CTAs per conversion goal)** → measures competing interactive exits on a dedicated landing page; target is 1:1 on high-intent pages instead of three equal buttons
- **friction decomposition (process, cognitive, emotional)** → separates mechanical effort (fields, clicks, slow loads), mental effort (math, jargon, comparison), and commitment hesitation
- **anxiety point inventory** → spots every exact moment where doubt spikes (credit-card field, email ask, vague pricing, hidden contract lock-in) and prescribes a local reducer
- **authentic vs. manufactured urgency** → keeps real deadlines, capacity limits, or cost-of-delay math while rejecting fake countdown timers or artificial stock warnings
- **falsifiable test hypothesis format** → writes every recommendation as *"For [segment], changing [element] from [A] to [B] because [evidence/principle] should improve [primary metric] without hurting [guardrail]"*
- **PIE prioritization (Potential × Importance × Ease — Goward)** → ranks teardown fixes numerically (1–10 per axis) instead of dumping an unsorted laundry list of cosmetic tweaks

### Key Distinctions

- **Friction vs. anxiety:** Mechanical or cognitive difficulty executing the step (*"14 required form fields"*) vs. psychological fear of the consequence (*"will they auto-charge my card or spam me?"*).
- **Diagnostic leak vs. button-color tweak:** Broken message match or weak value proposition ($4m + 3v$) vs. cosmetic micro-tweaks that cannot move an unpersuaded visitor.

### Classic Trap to Forbid

Never deliver a vague *"roast"* mixing subjective taste with conversion defects, and never jump to changing CTA colors, pop-ups, or urgency banners before auditing Motivation, Value Proposition, and Message Match.

### Copy-Paste Prompt

```text
Run a structured CRO teardown of [PAGE / SCREENSHOT / URL COPY] arriving from [TRAFFIC SOURCE] toward [SINGLE CONVERSION GOAL].
1. Score the page top-to-bottom using MECLABS (m, v, i, f, a) and Goward's LIFT Model (value proposition, relevance, clarity, urgency, distraction, anxiety).
2. Run Message Match (inbound promise vs. H1), Krug's Trunk Test, Attention Ratio (count competing CTAs/exits), Friction Decomposition, and Anxiety Point Inventory.
3. Reject manufactured urgency; flag any dark-pattern friction.
4. Output fixes ranked by PIE (Potential × Importance × Ease, 1–10 each), written as falsifiable test hypotheses with primary metric and guardrail metric.
```

---

## Task 4: Content-First Layout, Editorial Typography & Visual Distinctiveness

**Amateur prompt:** *"Stop my site from looking like an AI template—make it look bespoke and premium."*

### Key Unlocker Terms

- **content-first layout (real copy before chrome — Wroblewski)** → builds low-fidelity page structure out of finalized headlines, body paragraphs, and real constraints before adding colors, cards, or illustrations
- **asymmetrical functional hierarchy (Tschichold)** → breaks centered, symmetrical cookie-cutter hero stacks with deliberate alignment tension tied to reading order and content weight
- **typographic pairing contrast (classification, x-height, stroke)** → pairs typefaces by explicit structural criteria (e.g., grotesque + humanist serif, matched x-height, distinct skeleton) rather than copying the default trend pairing
- **style tiles (Warren)** → validates typeface pairing, color restraint, texture, and voice cues on one lightweight artifact *before* locking full-page comps
- **template-homogeneity & visual cliché audit** → inventories overused default signatures (stock sans + single italicized serif word, dark purple-blue neon glow, 3 identical icon-box cards, abstract floating blobs, fake glassmorphism) and prescribes explicit structural replacements
- **modular reading rhythm & vertical cadence (Bringhurst / Müller-Brockmann)** → sets strict typographic proportions, paragraph spacing, and section rhythm so the eye tracks an editorial spread instead of stacked SaaS bands
- **directional cues & gaze/reading pattern (Gutenberg diagram / F- / Z-pattern)** → aligns hero copy, visual proof, and primary CTA along the eye's natural scan path with explicit visual pointers toward the action
- **above-the-fold frame test (1440×900 & 390×844)** → verifies headline, subhead, primary CTA, and one real product/proof artifact all fit and read inside both desktop and mobile first viewports
- **single-accent restraint (Vignelli Canon)** → restricts palette to neutral ground, high-contrast ink, and one semantic accent color reserved strictly for actionable or emphasis elements
- **real-artifact visual proof over decorative abstraction** → replaces generic 3D blobs, stock handshakes, and synthetic mockups with annotated product captures, real before/after diffs, live calculators, or verifiable sample outputs

### Key Distinctions

- **Content-first wireframe vs. lorem-ipsum wireframe:** Designing column widths, line breaks, and section proportions around real selling sentences vs. pouring arbitrary copy into a preset box skeleton afterward.
- **Visual distinctiveness vs. ornament:** Originality driven by grid asymmetry, typographic voice, and real product artifacts vs. stacking decorative gradients, glows, or trendy effects onto a generic template.

### Classic Trap to Forbid

Never substitute a current design trend (e.g., swapping Inter + purple glow for beige + Instrument Serif italic) and call it "bespoke." Every visual choice must state *what communication job it performs* and pass the visual logo-swap test against five category competitors.

### Copy-Paste Prompt

```text
Act as an Editorial Art Director & Web Typographer (Tschichold / Bringhurst / Vignelli / Wroblewski) redesigning [LANDING PAGE] for [BRAND / AUDIENCE].
1. Perform a Template-Homogeneity & Visual Cliché Audit listing every generic default pattern currently present (fonts, palette, card rhythm, decorative art) and assign a structural replacement.
2. Build a Content-First Layout skeleton from the finalized real copy—no lorem ipsum, no preset card grids—using Asymmetrical Functional Hierarchy and explicit Modular Reading Rhythm.
3. Specify a Style Tile: Typeface Pairing Contrast (with classification/x-height rationale) and Vignelli Single-Accent Restraint (ground, ink, one action accent).
4. Verify Directional Cues, Above-the-Fold Frame Fit at 1440×900 and 390×844, and replace decorative imagery with Real-Artifact Visual Proof.
```

---

## Task 5: Trust Signaling, Proof Architecture & Trustworthy A/B Testing

**Amateur prompt:** *"Add social proof so people trust us, and help me pick the winning headline from our A/B test."*

### Key Unlocker Terms

- **search goods vs. experience goods (Nelson 1970)** → distinguishes claims verifiable pre-purchase (price, specs, interactive preview) from claims only verifiable after buying (support, ROI, reliability), where bald assertions fail
- **costly signaling (Spence / Milgrom & Roberts 1986)** → replaces zero-cost adjectives with signals a low-quality vendor cannot cheaply fake (public uptime logs, named enterprise case studies, transparent pricing, free functional tier, live sample output)
- **cheap talk elimination (Crawford & Sobel 1982)** → flags and deletes any costless, non-verifiable claim (*"trusted by innovative teams worldwide," "world-class quality," "AI-powered accuracy"*) that rational skeptics discount to zero
- **Stanford Web Credibility Guidelines (Fogg 2002)** → checks verifiable citations, real-world entity disclosure (physical address, named founders, imprint), direct contact paths, editorial accuracy (zero typos/broken links), and promotional restraint
- **proof-specificity triad (named entity, baseline → delta, verifiable context)** → rewrites vague endorsements into concrete receipts (real person/company, role, quantified before/after, linkable or auditable artifact)
- **ethical persuasion vs. deceptive patterns (Cialdini vs. Brignull)** → separates legitimate proof/scarcity/authority from confirmshaming, fake live-viewer popups, hidden renewal terms, and pre-checked boxes that destroy long-term trust
- **Sample Ratio Mismatch — SRM (Kohavi et al. 2020)** → runs a $\chi^2$ goodness-of-fit test on actual vs. expected variant splits ($p < 0.001$ threshold); aborts readout immediately if randomization, tracking, or redirects leaked
- **Minimum Detectable Effect (MDE) & statistical power ($1 - \beta$)** → pre-computes required sample size and runtime for 80–90% power at $\alpha = 0.05$ *before* launch so underpowered noise isn't mistaken for *"no effect"* or a false win
- **peeking / optional stopping prohibition (Kohavi et al. 2020)** → forbids stopping a fixed-horizon test the first day $p < 0.05$; requires pre-registered horizon or valid sequential bounds (e.g., group sequential / mSPRT)
- **OEC, guardrail metrics & Twyman's Law** → prevents celebrating a headline CTR bump that tanks qualified signups, refunds, or latency; treats *"surprisingly huge lifts"* as instrumentation bugs until proven otherwise

### Key Distinctions

- **Costly signal vs. cheap talk:** A published methodology, named client receipt, or risk-free product trial (expensive or impossible to fake) vs. *"trusted by 10,000+ innovators"* (zero cost to type).
- **Statistical significance vs. valid experiment:** Observing $p < 0.05$ on a peeked, tiny, or SRM-broken split vs. passing SRM, full power/MDE horizon, OEC, and guardrail checks with practical business lift.

### Classic Trap to Forbid

Never invent testimonials, logo walls, or trust badges, and never declare an A/B test winner from raw CTR snapshots (e.g., 2,500 views / small click counts) without checking **SRM**, pre-registered **MDE / sample size**, **peeking**, and downstream **OEC / guardrail metrics**.

### Copy-Paste Prompt

```text
Act as a Trust Architect & Principal Experimentation Scientist (Nelson / Fogg / Brignull / Kohavi) auditing [PAGE CLAIMS & PROOF] and [EXPERIMENT RESULTS].
1. Classify key claims as Search vs. Experience Goods; strip all Cheap Talk and upgrade each surviving claim into a Costly Signal using the Proof-Specificity Triad (named entity, baseline→delta, verifiable context)—mark missing receipts as [UNVERIFIED].
2. Audit against Fogg's Stanford Web Credibility Guidelines (entity disclosure, contactability, error hygiene, restraint) and Brignull's Deceptive Patterns.
3. For any A/B test data ([CONTROL/VARIANT N, CONVERSIONS, EXPECTED SPLIT, DURATION]), run an SRM χ² check, compute achieved Statistical Power / MDE at α=0.05, and check for Peeking or Twyman's Law anomalies.
4. Issue Ship / Iterate / Invalid verdict based on downstream OEC + guardrail metrics—never raw CTR spikes alone.
```

---

## Quick Swap Table

- *"Make my hero clearer and less generic"* → *"Dunford 5-component positioning (status-quo alternatives, unique attributes → value, best-fit segment, plain-noun category), Schwartz awareness/sophistication + unique mechanism, verbal logo-swap test."*
- *"Write punchy copy with power words"* → *"Hopkins specificity + reason-why, Caples 4-angle headlines, Bly F-A-B-Proof chain, Ogilvy caption facts, VoC phrasing, objection matrix, bounded risk reversal, action-outcome CTA, word-economy pass."*
- *"Roast my landing page / why doesn't it convert?"* → *"MECLABS (4m+3v+2(i-f)-2a) + Goward LIFT audit, message match, Krug trunk test, 1:1 attention ratio, friction vs. anxiety decomposition, falsifiable hypotheses ranked by PIE."*
- *"Stop it looking like AI slop / typeframe it"* → *"Template-homogeneity audit, content-first layout on real copy, Tschichold asymmetry, typeface pairing contrast, Warren style tiles, Vignelli single-accent restraint, 1440×900/390×844 fold check, real-artifact proof."*
- *"Add social proof and pick the A/B winner"* → *"Nelson search vs. experience goods, costly signaling vs. cheap talk, Fogg Web Credibility + Brignull dark-pattern ban, Kohavi SRM χ², MDE/80% power, zero peeking, OEC + guardrails + Twyman's Law."*
