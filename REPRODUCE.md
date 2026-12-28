# Reproduction Protocol

Target reader: omnimath. Zero prose filler. Execute sequentially per domain.

## Inputs

- Seed pattern: [`resources/source-tweet.md`](resources/source-tweet.md) (`term → causal mechanism`).
- Local domain primes: [`resources/pathfinder/SKILL.md`](resources/pathfinder/SKILL.md) and [`resources/pathfinder/domains/`](resources/pathfinder/domains/).
- Output schema: [`template/handbook-template.md`](template/handbook-template.md).
- Query log from the reference run: [`resources/search-log.md`](resources/search-log.md).

## Pipeline

1. **Select $N$ domains and $K = 5$ modal tasks per domain.**
   Maximize information density across orthogonal epistemologies. Exclude edge-case tasks; pick the five operations where practitioners spend the most billable or cognitive bandwidth.

2. **Load the Pathfinder prime (zero-cost local prior).**
   Map each domain to the closest file(s) in `resources/pathfinder/domains/` (cap: 3 files per domain). Extract its existing *Distinctions*, *Named Methods*, and *Classic Traps* as the seed ontology.

3. **Pass 1 — Breadth search (canonical corpus).**
   Query for the field's *dusty* authoritative layer: standard treatises, statutory/contractual regimes, professional-body protocols, ANSI/ISO/WCAG/GAAP-class standards, foundational 1950–2017 texts. Explicitly exclude recent speculative preprints and hype terminology.

4. **Pass 2 — Recursive depth search (unlocker primitives).**
   For each candidate task, take the specialist nouns surfaced in Pass 1 and query one level deeper to capture:
   - operational decompositions (e.g., *FCFF/WACC vs. FCFE/Kₑ*, *MIPs 3.1–3.9*, *USE vs. RED*),
   - quantitative bounds / decision thresholds (e.g., *Amdahl*, *Little*, *LR+/LR−*, *ARR/NNT*, *Class 1–5 accuracy bands*, *WCAG 4.5:1*),
   - legal/structural failure modes (e.g., *condition precedent time-bar*, *sandbagging*, *dual-write*, *spectrum bias*).

5. **Pass 3 — Edge verification.**
   Re-query any zero-result or ambiguous conjunction by splitting terms (see query 5 → 7 in [`resources/search-log.md`](resources/search-log.md)). Confirm exact standard numbers, edition labels, and named authors.

6. **Compile against the neutral template.**
   Instantiate [`template/handbook-template.md`](template/handbook-template.md):
   - 5 tasks × 10 unlocker terms = 50 terms/domain.
   - Every term entry obeys `**term** → functional constraint forced on the model`.
   - 2 orthogonal distinctions/task.
   - 1 concrete, falsifiable trap prohibition/task.
   - 1 copy-paste prompt template invoking the terms directly.
   - 1 five-row quick-swap table.

7. **Repository presentation pass.**
   Apply [`handbooks/05-ux-product-designer.md`](handbooks/05-ux-product-designer.md) to the root `README.md`: 3-tier hierarchy, Tufte data-ink ratio, high information scent, progressive disclosure (`<details>`), strict heading semantics.

## Quality Gate

Reject any entry that fails one of these checks:

- **Mechanism test:** Does naming the term alter the model's computational/analytical path, or is it merely stylistic polish? Keep only the former.
- **Lindy test:** Would a senior practitioner recognize the term unchanged 10 years ago and 10 years from now?
- **Orthogonality test:** Do two terms inside the same task collapse to the same operation? Merge or replace one.
- **Zero-slop test:** No adjectives without operational definitions (*"clean"*, *"robust"*, *"thorough"*, *"realistic"*).
