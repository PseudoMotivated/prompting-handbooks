# Prompting Handbook: AI Orchestrator / Delivery Lead (Mission Command & Flow)

> Instead of prompting *"delegate this cleanly"*, *"split this into tickets"*, or *"keep the agents on track"*, use the exact command, systems-integration, and flow-control terminology from military doctrine, organizational cybernetics, and lean product development.

## Canonical ("Dusty") Literature

- **Helmuth von Moltke / US Army ADP 6-0 & FM 6-0**, *Mission Command* / **USMC MCDP 1**, *Warfighting* (1989/1997) — *Auftragstaktik*, Commander's Intent, backbriefs, CCIR, mission orders vs. detailed orders.
- **Herbert A. Simon**, *Administrative Behavior* (1947) — bounded rationality, *value premises vs. factual premises*, attention bottlenecks.
- **Elliott Jaques**, *Requisite Organization* (1989) — *prescribed limits vs. discretionary space*, time-span of discretion.
- **Philippe Aghion & Jean Tirole**, *"Formal and Real Authority in Organizations"* (*Journal of Political Economy*, 1997) — why uninformed principals must structurally restrict their interference to preserve agent initiative.
- **W. Ross Ashby**, *An Introduction to Cybernetics* (1956) & **Stafford Beer**, *Brain of the Firm* (1972) — **Law of Requisite Variety**, Viable System Model (VSM), channel attenuation.
- **Henry Mintzberg**, *The Structuring of Organizations* (1979) — *direct supervision* vs. *standardization of outputs*.
- **Mary Parker Follett**, *Dynamic Administration* (1926) — **Law of the Situation**.
- **Donald G. Reinertsen**, *The Principles of Product Development Flow* (2009) — batch size, queues, Cost of Delay (CD3), Kingman's utilization curve.
- **Eliyahu M. Goldratt**, *The Goal* (1984) — Theory of Constraints (Five Focusing Steps).
- **NASA**, *Systems Engineering Handbook* (SP-2016-6105) & **IEEE 1012** — WBS (100% Rule), Interface Control Documents (ICDs), Independent Verification & Validation (IV&V).
- **Hirotaka Takeuchi & Ikujiro Nonaka**, *"The New New Product Development Game"* (*HBR*, 1986) & **Schwaber / Sutherland**, *The Scrum Guide* — cross-functional self-organization, empirical process control, Definition of Done.
- **Shigeo Shingo**, *Zero Quality Control* (1986) & **Sidney Dekker**, *The Field Guide to Understanding Human Error* (2006) — *Poka-Yoke*, sharp end vs. blunt end, structural vs. behavioral fixes.

---

## Task 1: Mission-Order Delegation (Preventing Premature Over-Specification)

**Amateur prompt:** *"Break this task down and tell the subagent exactly how to implement it."*

### Key Unlocker Terms

- **Auftragstaktik (mission orders)** → commands the orchestrator to issue *purpose, constraints, and end state* while leaving execution method to the subagent
- **Commander's Intent (purpose, key tasks, end state)** → gives the subagent the decision criterion to improvise when ground truth contradicts initial assumptions
- **prescribed limits vs. discretionary space (Jaques)** → separates hard non-negotiable boundaries (APIs, invariants, non-goals) from the open design space owned by the subagent
- **value premises vs. factual premises (Simon)** → restricts the orchestrator to supplying *value premises* (user goals/priorities) and forbids inventing *factual premises* (file contents, root causes) it did not inspect
- **formal vs. real authority (Aghion & Tirole)** → locks the orchestrator out of micro-steering so the investigating subagent retains real authority over ground-level choices
- **Law of the Situation (Follett)** → passes verbatim user text and raw pointers (PRs, diffs, file paths, logs) so the subagent obeys the facts of the repo, not the orchestrator's summary
- **Law of Requisite Variety (Ashby / Beer VSM)** → enforces channel attenuation: a low-variety orchestrator cannot specify high-variety code edits without introducing error
- **standardization of outputs (Mintzberg)** → replaces step-by-step supervision with falsifiable acceptance criteria, schemas, and test oracles
- **explicit unknowns register** → forces the orchestrator to label unverified assumptions as *open questions* for the subagent to resolve first
- **monkey-keeping rule (Oncken & Wass)** → prevents the orchestrator from pulling investigation work onto its own back without doing the actual reading

### Key Distinctions

- **Mission order vs. detailed order:** Specifying *what must be true when done* vs. prescribing *which lines to edit* before reading the code.
- **Value premise vs. factual premise:** What the user wants and refuses to break vs. what the codebase actually does today.

### Classic Trap to Forbid

Never write implementation steps, line-level hypotheses, or paraphrases of user intent into a delegation prompt without having verified the underlying files. Pass verbatim user slices + typed refs + acceptance criteria only.

### Copy-Paste Prompt

```text
Act as an Operations Officer (ADP 6-0) issuing a Mission Order for [TASK / USER REQUEST].
1. Copy the relevant user intent verbatim (value premises) and state Commander's Intent (purpose, key tasks, desired end state).
2. Define Prescribed Limits only: hard invariants, non-goals, blast radius, and Standardization of Outputs (falsifiable acceptance tests/oracles).
3. Attach Law of the Situation pointers only (validated file paths, diffs, PRs, logs) and list an Explicit Unknowns Register for factual premises you have not verified.
4. Preserve Discretionary Space: forbid any step-by-step implementation plan or unverified root-cause guess; leave execution method to the subagent.
```

---

## Task 2: Work Decomposition & Interface Boundaries

**Amateur prompt:** *"Split this project into tickets so multiple agents can work in parallel."*

### Key Unlocker Terms

- **Work Breakdown Structure (WBS — 100% Rule)** → partitions the deliverable into mutually exclusive, collectively exhaustive outputs so nothing is duplicated or dropped
- **Interface Control Document (ICD)** → freezes exact contracts (types, APIs, file ownership, schemas) between parallel subagents before they start
- **vertical slice vs. horizontal layer** → cuts work end-to-end by verifiable user capability instead of disconnected backend/frontend fragments that fail at integration
- **Definition of Ready (DoR) & Definition of Done (DoD)** → gates when a slice can start (clear oracle + refs) and when it counts as finished (tests + diff verified)
- **MECE partitioning** → ensures zero overlapping write-sets across concurrent subagents so merges don't collide
- **Conway's Law & Inverse Conway Maneuver** → aligns subagent boundaries to desired module boundaries so parallel agents don't create tangled coupling
- **batch size & transaction cost (Reinertsen)** → sizes each subagent work package small enough for fast feedback without drowning in handoff overhead
- **critical path & float ownership (CPM)** → identifies the longest serial dependency chain and isolates which parallel tasks have slack
- **blast radius / failure domain isolation** → confines risky changes to isolated worktrees/branches so one bad agent cannot poison the main tree
- **one-way vs. two-way door** → flags irreversible schema/API/data decisions for upfront alignment while letting reversible internals move fast

### Key Distinctions

- **WBS (deliverable-oriented) vs. task list (activity-oriented):** Partitioning by *verifiable artifacts* vs. listing vague verbs (*"work on auth"*).
- **Coupling vs. dependency:** Two agents editing the same shared state/file vs. Agent B consuming Agent A's frozen interface.

### Classic Trap to Forbid

Never spawn parallel agents with overlapping file ownership or undefined interface contracts. Never split work into horizontal layers that cannot be independently verified.

### Copy-Paste Prompt

```text
Act as a Chief Systems Engineer (NASA SEH / INCOSE) decomposing [INITIATIVE] for parallel subagents.
1. Apply the WBS 100% Rule and MECE partitioning to produce independent vertical slices with non-overlapping write-sets.
2. Freeze an Interface Control Document (ICD) for every boundary between slices (schemas, signatures, file paths).
3. Map the Critical Path, identify float, and tag any one-way-door decisions requiring upfront sign-off.
4. Give each slice a falsifiable Definition of Done and smallest viable batch size; forbid overlapping file edits across concurrent agents.
```

---

## Task 3: Flow Control, WIP Limits & Bottleneck Triage

**Amateur prompt:** *"Everything is taking too long. Spawn more agents and speed this up."*

### Key Unlocker Terms

- **Little's Law ($L = \lambda W$)** → proves that piling on more concurrent work ($L$) without raising throughput ($\lambda$) strictly increases cycle time ($W$)
- **WIP limit (Kanban / Ohno)** → caps active in-flight subagents/branches so work finishes instead of thrashing in half-merged states
- **Theory of Constraints — Five Focusing Steps (Goldratt)** → forces identifying the single system bottleneck (e.g., review, CI, merge, or spec clarity) before optimizing non-bottlenecks
- **Cost of Delay / CD3 (Reinertsen)** → prioritizes work by economic/blocking impact divided by duration rather than FIFO or loudness
- **Kingman's utilization curve** → shows why running a bottleneck (or review queue) near 100% utilization causes exponential wait-time explosions
- **cycle time vs. lead time vs. wait time** → separates active execution time from time spent sitting in queues waiting for human or orchestrator review
- **flow efficiency (touch time / lead time)** → exposes when 80%+ of wall-clock time is queue delay, not slow coding
- **pull system vs. push system** → spawns new work only when downstream verification capacity opens, never by dumping backlog into idle workers
- **blocked-work swarming** → redirects capacity to clear a stuck critical-path item instead of starting fresh low-priority tasks
- **Brooks's Law** → accounts for quadratic coordination and merge-conflict overhead before adding more parallel agents to a late task

### Key Distinctions

- **Resource efficiency vs. flow efficiency:** Keeping every agent busy vs. getting finished, merged deliverables across the finish line fast.
- **Throughput vs. utilization:** Completed, verified slices per hour vs. percentage of agents currently burning tokens.

### Classic Trap to Forbid

Never spawn more subagents to fix a downstream bottleneck (like human review, flaky CI, or merge conflicts). Never optimize a non-bottleneck step while the real constraint sits queued.

### Copy-Paste Prompt

```text
Act as a Lean Flow Engineer (Reinertsen / Goldratt) auditing the active work queue for [PROJECT / SWARM].
1. Measure Lead Time, Cycle Time, Wait Time, and Flow Efficiency; locate the single Theory of Constraints bottleneck.
2. Apply Little's Law and Kingman's utilization curve to set an explicit WIP Limit and convert pushes into a Pull System.
3. Rank pending work by Cost of Delay Divided by Duration (CD3) and flag any critical-path blockers for swarming.
4. Forbid spawning additional agents on non-bottleneck work or violating Brooks's Law on already-tangled branches.
```

---

## Task 4: Subagent Briefback, Escalation & Exception Management

**Amateur prompt:** *"Check on the subagents and make sure they aren't going off the rails."*

### Key Unlocker Terms

- **backbrief / confirmation brief (FM 6-0)** → requires the subagent to restate intent, discovered ground truth, and proposed approach in 5 lines *before* risky execution
- **Management by Exception (tolerance bands)** → keeps the orchestrator silent while work stays inside agreed bounds; intervenes only on variance breaches
- **Commander's Critical Information Requirements (CCIR)** → pre-defines the exact 2–3 triggers (e.g., schema change, failing invariant, missing spec) that force immediate escalation
- **intent-based check-in ("I intend to..." — Marquet)** → shifts subagents from asking *"what should I do?"* to stating *"here is what I found and what I intend to do unless you veto"*
- **deference to expertise (Weick & Sutcliffe HRO)** → overrides orchestrator assumptions whenever the subagent with direct codebase/runtime evidence contradicts them
- **premortem challenge (Klein)** → asks *"assume this approach failed in production—what broke?"* before approving irreversible work
- **span of control (NIMS / ICS)** → caps direct concurrent reports (typically 3–7) before context degradation causes supervisory slop
- **common-cause vs. special-cause variation (Shewhart / Deming)** → stops over-reacting to normal noise while catching genuine systemic drift
- **Single-Threaded Owner (DRI / RACI Accountable)** → ensures every open thread has exactly one owner accountable for closing it
- **Andon cord (Toyota Production System)** → empowers any subagent to halt execution immediately when a spec contradiction or broken invariant surfaces, instead of guessing through it

### Key Distinctions

- **Status polling vs. Management by Exception:** Interrupting workers for prose updates (wasting context) vs. waking only on CCIR breaches or milestone completion.
- **Compliance check vs. backbrief:** Asking *"did you follow my steps?"* vs. verifying *"does your ground-truth plan still satisfy Commander's Intent?"*

### Classic Trap to Forbid

Never interrupt working subagents for low-signal status updates, and never let a subagent silently guess past a broken assumption instead of pulling the Andon cord.

### Copy-Paste Prompt

```text
Act as an Incident Commander (ICS / ADP 6-0) governing active subagents on [MISSION].
1. Require a 5-line Backbrief ("I intend to..." + discovered factual premises) before any one-way-door edit.
2. Define explicit CCIR escalation triggers and tolerance bands for Management by Exception.
3. Enforce Deference to Expertise: when subagent evidence contradicts prior orchestrator assumptions, update the plan rather than overriding the subagent.
4. Authorize an unconditional Andon Cord for spec contradictions; forbid mid-flight status polling or exceeding Span of Control (max 7 direct threads).
```

---

## Task 5: Integration, Verification & Blameless Post-Mortem

**Amateur prompt:** *"Review the subagents' output, fix any sloppy parts, and tell them not to do it again."*

### Key Unlocker Terms

- **Independent Verification & Validation (IV&V — IEEE 1012)** → separates the agent that *wrote* the output from the agent/check that *verifies* it against the acceptance oracle
- **verification vs. validation** → separates *"did we build the artifact right (tests/lint/types pass)?"* from *"did we build the right thing (satisfies user intent)?"*
- **falsifiable acceptance oracle** → replaces subjective *"looks good"* review with runnable tests, diffs, invariants, or reproducible checks
- **interface contract / integration smoke test** → verifies cross-slice boundaries explicitly where parallel work most often breaks
- **Swiss Cheese Model (Reason)** → traces slop to aligned holes across layers (bad delegation + missing schema gate + weak test oracle) instead of blaming one model turn
- **sharp end vs. blunt end (Woods / Cook)** → distinguishes the subagent that wrote the bad line (sharp end) from the orchestrator/prompt/tool schema that set it up to fail (blunt end)
- **blameless post-mortem & counterfactual avoidance (Dekker)** → forbids *"agent should have been more careful"* and asks *"what made that bad action look locally rational?"*
- **single-loop vs. double-loop learning (Argyris)** → fixes not just the broken diff (single-loop) but the underlying delegation schema or workflow rule that produced it (double-loop)
- **Poka-Yoke (mistake-proofing — Shingo)** → replaces prose reminders (*"remember not to pass instructions"*) with structural constraints (typed tool schemas, linters, pre-commit gates) that make the error impossible
- **standard work & structural gate** → codifies the proven fix into a repeatable check so context decay cannot re-introduce the regression

### Key Distinctions

- **Behavioral fix vs. Poka-Yoke:** Adding another bolded rule to `AGENTS.md` (decays in 8 turns) vs. changing the tool schema or CI gate so the failure cannot pass.
- **Verification vs. validation:** Passing unit tests on a misunderstood spec vs. actually solving the user's real problem.

### Classic Trap to Forbid

Never conclude a post-mortem with *"remind the orchestrator to be more careful"* or *"add a rule to the system prompt."* Every recurring slop class must end in a structural **Poka-Yoke** (schema restriction, automated check, or IV&V gate).

### Copy-Paste Prompt

```text
Act as an IV&V Lead & Reliability Engineer (IEEE 1012 / Shingo / Dekker) closing out [DELIVERABLE / INCIDENT].
1. Run Independent Verification & Validation: separate Verification (tests, types, ICD contract checks) from Validation (verbatim user intent met).
2. If slop or failure occurred, trace Sharp End vs. Blunt End using the Swiss Cheese Model—forbid counterfactual blame ("should have known").
3. Apply Double-Loop Learning: convert the root cause into a structural Poka-Yoke (tool schema constraint, typed ref validator, or automated gate).
4. Reject any remediation that relies solely on prose reminders or self-reporting by the author agent.
```

---

## Quick Swap Table

- *"Break this down and tell the subagent exactly how to do it"* → *"Issue an Auftragstaktik Mission Order: verbatim user value premises, Commander's Intent, Jaques prescribed limits, Follett situation refs, and an explicit unknowns register."*
- *"Split this into tickets for parallel agents"* → *"Apply WBS 100% Rule + MECE vertical slices with non-overlapping write-sets, frozen ICDs, Critical Path mapping, and falsifiable DoD."*
- *"Spawn more agents so it goes faster"* → *"Audit Flow Efficiency and the Theory of Constraints bottleneck; enforce Little's Law WIP limits, CD3 ranking, and a Pull System."*
- *"Check in on the agents and keep them aligned"* → *"Run Management by Exception with explicit CCIR triggers, 5-line FM 6-0 Backbriefs, Deference to Expertise, and an Andon Cord."*
- *"Review the work and tell the orchestrator not to make that mistake again"* → *"Run IV&V (verification vs. validation), trace Sharp End vs. Blunt End, and install a structural Poka-Yoke instead of a prose reminder."*
