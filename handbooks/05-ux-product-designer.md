# Prompting Handbook: UX / Product & Human-Factors Designer

> Instead of prompting *"make the UI look clean and intuitive"*, use the exact visual-perception, cognitive-ergonomics, and usability terms from the founding HCI and design literature.

## Canonical ("Dusty") Literature

- **Don Norman**, *The Design of Everyday Things* (Basic Books, rev. ed.) — affordances, signifiers, conceptual models, *Gulf of Execution / Gulf of Evaluation*, error types (slips vs. mistakes).
- **Jakob Nielsen**, *Usability Engineering* & **10 Usability Heuristics** (NN/g, 1994) — heuristic evaluation, severity ratings, error prevention.
- **Edward Tufte**, *The Visual Display of Quantitative Information* — *data-ink ratio*, *chartjunk*, *small multiples*, high-density clarity.
- **Stuart Card, Thomas Moran & Allen Newell**, *The Psychology of Human-Computer Interaction* (1983) — **GOMS / KLM**, cognitive load, human processor limits.
- **Paul Fitts** (Fitts's Law), **William Hick & Ray Hyman** (Hick-Hyman Law), **Max Wertheimer / Gestalt Psychology**, **Josef Müller-Brockmann** (grid systems), **WCAG 2.2** (accessibility).

---

## Task 1: Making Interfaces Visually Clear, Balanced & Scannable

**Amateur prompt:** *"Make this screen look modern, clean, and professional."*

### Key Unlocker Terms

- **visual hierarchy (primary / secondary / tertiary)** → forces deliberate rank order via scale, weight, luminance contrast, and position instead of *"everything bold"*
- **luminance / value contrast (WCAG AA/AAA)** → guarantees legibility (4.5:1 body text, 3:1 large text/UI) rather than trendy low-contrast grey-on-grey
- **typographic scale & modular ratio** → limits the UI to a small fixed set of sizes/weights with consistent *line-height* (leading) and *measure* (45–75 chars/line)
- **whitespace (macro vs. micro)** → uses space as an active grouping tool instead of cluttering everything with boxes and borders
- **Gestalt grouping (proximity, similarity, closure, figure-ground)** → lets spacing and alignment show relationships without extra divider lines
- **baseline & column grid (Josef Müller-Brockmann)** → locks every element onto shared alignment axes
- **data-ink ratio & eliminating chartjunk (Tufte)** → strips decorative borders, redundant legends, drop shadows, and non-informative gradients
- **squint test / greyscale hierarchy check** → verifies the eye still lands on the primary action with color removed
- **alignment & CRAP (contrast, repetition, alignment, proximity)** → cleans up ragged edges and inconsistent spacing tokens
- **visual density / information scent** → matches compactness to task type (calm onboarding vs. dense power-user table)

### Key Distinctions

- **Legibility vs. readability:** Telling individual characters apart vs. comfortably reading paragraphs at length.
- **Typeface vs. font:** The family (e.g., Inter) vs. a specific weight/size/style instance.

### Classic Trap to Forbid

Never add boxes, borders, or heavy drop shadows to separate items when spacing (proximity) can do it. Never rely on color alone to convey meaning or status.

### Copy-Paste Prompt

```text
Critique/redesign the visual layout of [SCREEN/COMPONENT] using Gestalt principles, Müller-Brockmann grids, and Tufte's data-ink ratio.
1. Establish a strict 3-tier visual hierarchy (primary, secondary, tertiary) using scale, weight, and luminance contrast—NOT extra borders or shadows.
2. Check typography: fixed type scale, measure (45–75 chars), leading, and WCAG 2.2 contrast ratios (4.5:1 body / 3:1 UI).
3. Replace box-soup with Gestalt proximity and a consistent spacing token grid.
4. Run a greyscale squint test description: what draws the eye first, second, and third?
```

---

## Task 2: Intuitive Navigation, Flows & Information Architecture

**Amateur prompt:** *"Make the navigation easy to understand."*

### Key Unlocker Terms

- **mental model vs. system model** → organizes menus around how *users* think about their goals, not your backend database or org chart
- **information scent** → makes link/nav labels predict what's on the next page before clicking
- **progressive disclosure** → shows essential controls up front and moves rare/advanced options one level deeper
- **Fitts's Law** → makes frequent/primary targets large and close to the cursor/thumb; pushes destructive targets away
- **Hick-Hyman Law** → reduces choice count or groups options logically to cut decision time
- **recognition rather than recall** → shows options and current state visibly so users don't memorize codes or past screens
- **breadcrumb / orientation / location cues** → answers *"where am I, how did I get here, and where can I go?"*
- **Jakob's Law (external consistency)** → reuses familiar platform conventions unless breaking them buys massive advantage
- **breadth vs. depth trade-off** → balances flat crowded menus against deeply buried sub-menus
- **card sorting / tree testing** → validates menu taxonomy with real user grouping rather than internal debate

### Key Distinctions

- **UX vs. UI:** The end-to-end flow and task structure vs. the visual surface.
- **Wireframe vs. mockup vs. prototype:** Structure vs. appearance vs. interactive behavior.

### Classic Trap to Forbid

Never mirror your internal org chart or microservices in the navigation bar. Never use clever/vague labels when plain nouns carry stronger information scent.

### Copy-Paste Prompt

```text
Redesign the navigation and information architecture of [PRODUCT/FLOW] around the user's mental model.
1. Evaluate breadth vs. depth and apply progressive disclosure to separate primary tasks from rare/advanced settings.
2. Rewrite labels for high information scent (plain verbs/nouns, zero internal jargon) and Jakob's Law conventions.
3. Apply Fitts's Law (primary vs. destructive target size/placement) and Hick-Hyman Law (chunking choices).
4. Verify orientation cues ("where am I / what's next / how do I go back?") at every step.
```

---

## Task 3: Reducing Friction, Errors & Cognitive Load

**Amateur prompt:** *"Make this form/checkout smoother."*

### Key Unlocker Terms

- **Gulf of Execution & Gulf of Evaluation (Norman)** → shrinks the gap between *"what do I click to do X?"* and *"did X actually work?"*
- **affordances vs. signifiers** → ensures every interactive element *looks* clickable/draggable/editable without hidden hover-only clues
- **slips vs. mistakes (Norman)** → prevents *slips* (wrong button, typo) via constraints/undo, and *mistakes* (wrong mental model) via clear framing/defaults
- **forcing functions & interlocks** → blocks impossible or destructive actions structurally before they happen
- **poka-yoke / smart defaults** → pre-fills safe, common choices instead of forcing manual entry
- **recognition, undo & reversibility** → prefers easy *Undo* over annoying *"Are you sure?"* confirmation modals
- **inline validation & constructive error messages** → explains *what broke, why, and how to fix it* right beside the field (never blame the user)
- **working-memory load (chunking)** → avoids asking users to remember info across tabs or screens (e.g., mask/format card numbers, dates)
- **GOMS / KLM interaction cost** → counts keystrokes, clicks, pointer moves, and mental pauses to cut wasted steps
- **input constraints & forgiving parsing** → accepts pasted phone numbers/spaces/dashes instead of rejecting valid user formatting

### Key Distinctions

- **Slip vs. mistake:** Accidental execution error vs. flawed plan/understanding.
- **Confirmation dialog vs. undo:** Interrupting every action vs. letting users reverse harmless errors effortlessly.

### Classic Trap to Forbid

Never wipe a user's form inputs after a validation error. Never use modal *"Are you sure?"* prompts for trivial reversible actions—and never rely on placeholder text as the only field label.

### Copy-Paste Prompt

```text
Audit this [FORM / FLOW / INTERACTION] to cut friction and errors using Don Norman's framework and KLM-GOMS.
1. Map the Gulf of Execution (unclear signifiers/affordances) and Gulf of Evaluation (missing/delayed feedback).
2. Count unnecessary clicks, keystrokes, tab-switches, and working-memory jumps.
3. Classify likely errors as slips vs. mistakes; fix with smart defaults, forcing functions, forgiving input parsing, and undo (not spammy confirm dialogs).
4. Rewrite error copy to state: what happened, why, and exact next action—preserving user input.
```

---

## Task 4: Usability Evaluation & Diagnosing User Failures

**Amateur prompt:** *"Tell me what's wrong with this UX."*

### Key Unlocker Terms

- **Nielsen's 10 Usability Heuristics** → systematic audit across status visibility, real-world match, user control, consistency, error prevention, recognition, flexibility, minimalism, error recovery, and help
- **usability severity rating (0–4)** → scores each issue by *frequency*, *impact*, and *persistence* so teams fix catastrophic flaws before cosmetic nitpicks
- **cognitive walkthrough** → steps through a first-time user's goal asking: *Will they see the action? Understand it links to the goal? Interpret the feedback?*
- **task completion, time-on-task & error rate** → measures objective usability instead of subjective *"I like it"* opinions
- **think-aloud protocol (silent facilitation)** → observes where users hesitate or misinterpret without leading or explaining
- **discoverability vs. learnability** → separates *"can a newcomer find it?"* from *"can a repeat user get fast?"*
- **edge-case / empty / error / loading states** → audits the non-happy paths that usually break real-world UX
- **accessibility barrier audit (keyboard, screen reader, focus order)** → catches silent traps for non-mouse and low-vision users
- **dark pattern / coercion check** → flags confirmshaming, hidden fees, or forced continuity that erodes trust
- **root-cause behavioral insight vs. symptom** → ties every critique to a named heuristic or cognitive principle, not personal taste

### Key Distinctions

- **Personal taste vs. heuristic defect:** *"I don't like blue"* vs. *"fails WCAG 4.5:1 contrast and violates visibility of system status."*
- **Opinion survey vs. observed behavior:** Asking what users *say* they'd do vs. watching them attempt a real task.

### Classic Trap to Forbid

Never run a vague *"roast this UI"* critique full of aesthetic opinions. Every finding must cite a specific **heuristic / cognitive law**, a **severity score (0–4)**, and a concrete **fix**.

### Copy-Paste Prompt

```text
Run a formal usability audit of [SCREEN/FLOW] using Jakob Nielsen's 10 Usability Heuristics and a cognitive walkthrough.
1. Evaluate each step for a first-time user: action visibility, label-to-goal match, and feedback clarity.
2. Output a prioritized list ranked by Nielsen Severity (0–4: cosmetic → usability catastrophe), considering frequency, impact, and persistence.
3. Cover happy path plus empty, loading, partial, error, and keyboard/screen-reader states.
4. Tie every issue to a named heuristic/principle—no personal taste—and give a minimal fix.
```

---

## Task 5: Scalable Design Systems, States & Accessibility

**Amateur prompt:** *"Make this component reusable and accessible."*

### Key Unlocker Terms

- **design tokens (primitive → semantic → component)** → decouples raw hex/px values from intent (`--color-danger-bg`, `--space-md`) for theming and consistency
- **component state matrix** → forces explicit design of *default, hover, focus-visible, active, disabled, loading, empty, error, selected*
- **WCAG 2.2 POUR (Perceivable, Operable, Understandable, Robust)** → anchors accessibility in testable compliance criteria, not guesswork
- **focus management & keyboard trap prevention** → guarantees logical `Tab` order, visible `:focus-visible` ring, and `Esc` closing modals with focus return
- **ARIA semantics vs. native HTML** → prefers native `<button>`, `<label>`, `<dialog>` over fragile `div` soup with mismatched ARIA roles
- **target size & touch ergonomics** → meets WCAG 2.2 minimum target size (24×24px AA; 44×44px recommended touch)
- **responsive breakpoints & fluid layout** → handles narrow mobile viewports, text zoom (200%), and long localized strings without clipping
- **API surface / variant discipline** → limits boolean prop explosion using composable slots and semantic variants
- **prefers-reduced-motion & non-color cues** → pairs icons/patterns/text with color and respects motion sensitivity
- **content resilience (overflow, truncation, zero/huge values)** → tests 1-char names, 80-char German strings, and 10,000-item lists

### Key Distinctions

- **Visual consistency vs. semantic token:** Hardcoding `#D93025` everywhere vs. binding `--status-critical` so dark mode and rebrands work cleanly.
- **Native semantics vs. ARIA patching:** Real `<button>` gives keyboard/focus/screen-reader support free; `<div onClick>` breaks them all.

### Classic Trap to Forbid

Never remove `:focus-visible` outlines for aesthetics. Never ship a component with only the "happy-path populated default" state designed.

### Copy-Paste Prompt

```text
Specify a production-ready, accessible design-system component for [COMPONENT].
1. Define primitive → semantic → component design tokens (no hardcoded hex/px).
2. Complete the full state matrix: default, hover, focus-visible, active, disabled, loading, empty, error, and selected.
3. Audit against WCAG 2.2 AA (POUR): native HTML semantics, keyboard/focus management, contrast, target size, non-color cues, and prefers-reduced-motion.
4. Test content resilience (long localized text, truncation, 200% zoom, extreme values) and minimal variant/slot API.
```

---

## Quick Swap Table

- *"Make it look clean"* → *"3-tier visual hierarchy, Gestalt proximity over boxes, Müller-Brockmann grid, Tufte data-ink ratio, WCAG 4.5:1 contrast, squint test."*
- *"Easy navigation"* → *"Mental model alignment, information scent, progressive disclosure, Fitts's Law, Hick-Hyman Law, Jakob's Law."*
- *"Smoother form"* → *"Shrink Gulf of Execution/Evaluation, affordances vs. signifiers, slips vs. mistakes, smart defaults, undo, inline validation."*
- *"What's wrong with this UX?"* → *"Nielsen's 10 heuristics + cognitive walkthrough, severity 0–4, empty/error/keyboard states, zero personal taste."*
- *"Reusable & accessible"* → *"Semantic design tokens, full state matrix, WCAG 2.2 POUR, native HTML/focus management, content-resilience stress test."*
