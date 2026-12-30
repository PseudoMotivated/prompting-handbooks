# Prompting Handbooks

**Stop writing adjectives. Prompt with the field's exact terminology.**

Eight practitioner-grade prompting handbooks covering **40 core tasks** and **400 unlocker terms** grounded strictly in canonical textbooks, industry standards, and established protocols—no speculative preprints.

---

## The Core Idea

Amateurs ask an LLM to *"make it realistic"* and get generic output. Experts use `procedural noise`, `normal mapping`, and `roughness`—and unlock real craft. *(Inspired by [@nabushhh's post](https://x.com/nabushhh/status/2136202950720860654).)*

| Instead of saying… | Prompt with… |
| :--- | :--- |
| *"Make this contract airtight"* | `MSCD categories of contract language`, `conditions precedent`, `exclusive remedy`, `survival` |
| *"What could this patient have?"* | `semantic qualifiers`, `illness script`, `most-likely vs. must-not-miss`, `cognitive bias audit` |
| *"Is this company a good buy?"* | `reverse DCF`, `ROIC vs. WACC spread`, `margin of safety`, `steel-manned pre-mortem` |
| *"Make this system faster"* | `USE / RED methods`, `Little's Law`, `Amdahl's Law`, `p99 tail latency`, `N+1 selectivity` |
| *"Make this UI look clean"* | `3-tier visual hierarchy`, `Gestalt proximity`, `Tufte data-ink ratio`, `WCAG 4.5:1 contrast` |
| *"Why is this construction job late?"* | `AACE 29R-03`, `SCL Protocol 2nd Ed.`, `longest path`, `float ownership`, `concurrent delay` |
| *"Delegate this to subagents cleanly"* | `Auftragstaktik`, `Commander's Intent`, `prescribed limits`, `ICD`, `Little's Law`, `Poka-Yoke` |
| *"Deslopify this landing page"* | `competitive alternatives`, `Schwartz sophistication`, `MECLABS`, `costly signaling`, `SRM / MDE` |

---

## Handbooks

Pick the profession matching your task. Every handbook contains **5 high-frequency tasks**, **10 unlocker terms per task**, **practitioner distinctions**, **classic traps to forbid**, a **copy-paste prompt template**, and a **quick swap table**.

| # | Profession | Top 5 Tasks Covered | Anchor Literature |
| :- | :--- | :--- | :--- |
| 01 | [Corporate & Commercial Lawyer](handbooks/01-corporate-lawyer.md) | Contract drafting · Risk allocation · Due diligence · Disputes · Compliance | Ken Adams (*MSCD*), Stark, Farnsworth, ABA Deal Points, FRCP |
| 02 | [Physician / Clinical Diagnostician](handbooks/02-physician-clinician.md) | Differential diagnosis · Test interpretation · Treatment plans · Triage · Patient comms | Guyatt & Sackett (*Users' Guides*), Stern, Croskerry, Bowen |
| 03 | [Financial Analyst / Valuation](handbooks/03-financial-analyst.md) | Valuation · Earnings quality · Credit/downside risk · Investment memos · Capital allocation | McKinsey *Valuation*, Damodaran, Graham & Dodd, Schilit, Beneish |
| 04 | [Software Architect / Systems](handbooks/04-software-architect.md) | Distributed architecture · Debugging/RCA · Performance · APIs/schemas · Resilience | Kleppmann (*DDIA*), Gregg (*USE/RED*), Nygard (*Release It!*) |
| 05 | [UX / Product & Human-Factors](handbooks/05-ux-product-designer.md) | Visual hierarchy · Navigation/IA · Friction reduction · Usability audit · Design systems | Norman, Nielsen, Tufte, Card/Moran/Newell, WCAG 2.2 |
| 06 | [Construction Company Consultant](handbooks/06-construction-consultant.md) | Delay analysis · Estimating & WIP · Claims & contracts · Procurement risk · Lean/turnaround | SCL Protocol (2nd Ed.), AACE 29R-03/18R-97, FIDIC/NEC4, LPS, CFMA |
| 07 | [AI Orchestrator / Delivery Lead](handbooks/07-orchestrator-delivery-lead.md) | Mission-order delegation · Decomposition/ICDs · Flow/WIP · Briefbacks · IV&V & post-mortems | ADP 6-0, Simon, Jaques, Aghion & Tirole, Beer, Reinertsen, NASA SEH, Shingo |
| 08 | [Conversion Copywriter, CRO & Web Strategist](handbooks/08-conversion-design-cro.md) | Positioning · Direct-response copy · CRO teardowns · Content-first typography · Trust & A/B testing | Hopkins, Caples, Schwartz, Ogilvy, Dunford, MECLABS, LIFT, Fogg, Nelson, Bringhurst, Kohavi |

---

## How to Use (60 Seconds)

1. Open the handbook and jump to the task closest to your problem.
2. Pick **3 to 5 unlocker terms**—precision beats three paragraphs of adjectives.
3. Paste the **Classic Trap to Forbid** line so the model skips its laziest shortcut.
4. Start from the **Copy-Paste Prompt** and plug in your jurisdiction, data, or artifact.

---

<details>
<summary><strong>Anatomy of each handbook</strong></summary>

Every task section follows the same predictable layout so you can scan fast and find what you need without re-reading prose:

- **Amateur prompt** — the vague phrasing to replace
- **10 key unlocker terms** — formatted as `term → what it forces the model to do`
- **Key distinctions** — pairs experts separate (*deductible vs. tipping basket*, *sensitivity vs. specificity*, *total float vs. free float*)
- **Classic trap to forbid** — the exact mistake to block in the prompt
- **Copy-paste prompt** — ready-to-use template built from those terms
- **Quick swap table** — end-of-file cheat sheet mapping everyday phrasing to expert phrasing

</details>

<details>
<summary><strong>Source criteria ("dusty stuff only")</strong></summary>

Every term is pulled from established textbooks, professional standards, and canonical industry protocols—things that have survived decades of practice.

- Included: published treatises, ANSI/ISO/WCAG standards, court-tested frameworks, classic HCI and engineering books, industry protocols (SCL, AACE, FIDIC, NEC4, CFMA).
- Excluded: obscure preprints, viral prompt hacks, unvalidated frameworks, or terminology invented purely for hype.

</details>

<details>
<summary><strong>Design notes (how this repo applies Handbook 05)</strong></summary>

This README practices [Handbook 05: UX / Product & Human-Factors Designer](handbooks/05-ux-product-designer.md):

- **Visual hierarchy:** title → one-line promise → proof table → directory → progressive details.
- **Tufte data-ink ratio:** zero badge walls, zero decorative banners, every line earns its pixels.
- **Information scent:** plain nouns in file names and table cells so you know what is behind every link before clicking.
- **Progressive disclosure:** secondary metadata lives inside `<details>` blocks to keep the main scroll calm.
- **Accessibility:** strict heading hierarchy (`h1` → `h2`), descriptive link text, and markup that reads cleanly in light mode, dark mode, mobile, and plain text.

</details>

---

## Template & Reproduction

- [template/handbook-template.md](template/handbook-template.md) — domain-neutral Markdown schema for any field (5 tasks × 10 terms).
- [REPRODUCE.md](REPRODUCE.md) — terse, end-to-end protocol to generate new handbooks.
- [resources/](resources/) — local source record ([source-tweet.md](resources/source-tweet.md)), recursive query log ([search-log.md](resources/search-log.md)), and the copied [Pathfinder](resources/pathfinder/SKILL.md) domain primes.

---

## Contributing

Want to add a profession or tighten a dusty reference? Read [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
