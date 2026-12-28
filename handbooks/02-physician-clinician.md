# Prompting Handbook: Physician / Clinical Diagnostician

> Instead of prompting *"what could this be?"* or *"give me the best treatment"*, use the exact clinical reasoning and evidence-based medicine terms taught in medical education and diagnostic treatises.

## Canonical ("Dusty") Literature

- **Gordon Guyatt, Drummond Rennie, Maureen Meade & Deborah Cook**, *Users' Guides to the Medical Literature* (JAMA / McGraw-Hill, 3rd ed.) — the foundational EBM manual for diagnosis, therapy, and risk.
- **David L. Sackett et al.**, *Evidence-Based Medicine* — pretest probability, likelihood ratios, NNT/NNH.
- **Scott D.C. Stern, Adam S. Cifu & Diane Altkorn**, *Symptom to Diagnosis: An Evidence-Based Guide* (McGraw-Hill, 4th ed.) — structured differential diagnosis.
- **Pat Croskerry**, clinical reasoning & cognitive debiasing literature — diagnostic errors, anchoring, premature closure.
- **Judith L. Bowen** / medical education classics — *illness scripts*, *semantic qualifiers*, and *summary statements*.

---

## Task 1: Differential Diagnosis & Clinical Reasoning

**Amateur prompt:** *"Here are the patient's symptoms. What do they have?"*

### Key Unlocker Terms

- **semantic qualifiers** → translates messy complaints into paired clinical opposites (*acute vs. chronic*, *intermittent vs. constant*, *localized vs. diffuse*, *sharp vs. dull*, *exertional vs. rest*)
- **problem representation / summary statement** → compresses demographics, time course, and syndrome into one diagnostic sentence
- **illness script** → compares *enabling conditions* (risk factors), *pathophysiology*, and *clinical features* for each candidate disease
- **differential diagnosis ranked by likelihood AND acuity** → separates *most probable* from *must-not-miss* (life/limb/vision-threatening)
- **base rate / pretest probability** → anchors probability in actual epidemiology before over-weighting dramatic findings
- **pertinent positives & pertinent negatives** → names both what supports a hypothesis and what actively argues against it
- **cognitive bias audit (anchoring, premature closure, availability, zebra retreat)** → forces deliberate challenge to the leading hypothesis
- **OPQRST / SOCRATES structured history** → ensures onset, provocation, quality, radiation, severity, and timing aren't skipped
- **diagnostic pause / time-out** → explicitly asks *"what else could explain this?"* before locking in a plan
- **parsimony (Occam's razor) vs. Hickam's dictum** → weighs whether one disease explains everything or multiple coexist (especially in older/multimorbid patients)

### Key Distinctions

- **Sign vs. symptom:** Objective exam finding vs. subjective patient experience.
- **Most likely vs. must-not-miss:** Common benign cause vs. low-probability catastrophe.

### Classic Trap to Forbid

Never jump to a single diagnosis. Never omit *pertinent negatives* or forget to re-check for anchoring and premature closure.

### Copy-Paste Prompt

```text
Act as a clinical reasoning consultant (for educational/clinician review, not direct patient care).
1. Rewrite the case as a one-sentence problem representation using semantic qualifiers.
2. Build a differential diagnosis grouped into: (a) Most Likely, (b) Must-Not-Miss / High-Acuity, and (c) Less Common to Consider.
3. For each entry, compare against its illness script: enabling conditions, pertinent positives, pertinent negatives, and discriminating features.
4. Audit the leading hypothesis for anchoring, premature closure, and base-rate neglect.
```

---

## Task 2: Interpreting Diagnostic Tests & Labs

**Amateur prompt:** *"This test came back positive/abnormal. Does the patient have the disease?"*

### Key Unlocker Terms

- **pretest probability** → forces an explicit estimate of disease odds *before* reading the test result
- **sensitivity & specificity** → separates catching disease (*SnNOut*: high sensitivity rules out) from confirming it (*SpPIn*: high specificity rules in)
- **likelihood ratio (LR+ / LR−)** → measures how strongly the test shifts probability, independent of prevalence
- **post-test probability (Bayes / Fagan nomogram)** → calculates what the result actually means for *this* patient
- **positive & negative predictive value (PPV/NPV)** → highlights why low-prevalence screening produces mostly false positives
- **spectrum bias & test limitations** → flags when sensitivity/specificity differ in early, mild, or atypical disease
- **test threshold vs. treatment threshold** → decides whether a test will actually change management at all
- **reference range vs. clinical decision limit** → distinguishes statistical population tails (5% "abnormal") from actionable cutoffs
- **incidentaloma / overdiagnosis** → accounts for harmless findings triggered by fishing-expedition testing
- **paired / serial trends (delta)** → weighs change over time against a single snapshot lab value

### Key Distinctions

- **Screening vs. diagnostic test:** Asymptomatic population testing vs. symptomatic confirmation.
- **Abnormal value vs. clinically significant finding:** Outside the 95% reference interval vs. actually requiring action.

### Classic Trap to Forbid

Never treat a positive test as a diagnosis without applying **pretest probability + LR**. Never order a test that sits outside the test-treatment threshold.

### Copy-Paste Prompt

```text
Interpret this test result using Users' Guides to the Medical Literature diagnostic principles.
1. Estimate the pretest probability and state its basis (epidemiology, history, exam).
2. Give the test's sensitivity, specificity, LR+, and LR− (flag uncertainty if approximate).
3. Calculate or estimate the post-test probability using Bayes' rule / Fagan nomogram logic.
4. Check spectrum bias, false-positive/overdiagnosis risk, and whether the result crosses the test or treatment threshold.
```

---

## Task 3: Evidence-Based Treatment & Medication Planning

**Amateur prompt:** *"What is the best treatment for this condition?"*

### Key Unlocker Terms

- **PICO question** → frames *Patient, Intervention, Comparison, Outcome* before weighing options
- **absolute risk reduction (ARR) vs. relative risk reduction (RRR)** → punctures headline hype (*"50% reduction"* may be 2% → 1%)
- **number needed to treat (NNT) & number needed to harm (NNH)** → converts clinical trial ratios into concrete patients-treated-per-event
- **natural history** → compares treatment against what happens if left untreated
- **first-line vs. second-line vs. salvage** → orders therapies by guideline hierarchy and risk-benefit ratio
- **patient-oriented outcomes vs. surrogate endpoints** → prioritizes mortality, stroke, and quality of life over lab numbers alone
- **contraindications (absolute vs. relative)** → screens renal/hepatic dosing, allergies, drug-drug interactions, and pregnancy
- **step-up vs. step-down strategy** → clarifies escalation and de-escalation criteria
- **deprescribing / stopping rules** → defines *when* to discontinue a drug, not just when to start it
- **minimal clinically important difference (MCID)** → separates statistically significant trial noise from change a patient can feel

### Key Distinctions

- **Side effect vs. allergy vs. intolerance:** Expected pharmacological effect vs. immune-mediated reaction vs. subjective poor tolerance.
- **Surrogate marker vs. clinical outcome:** Lowering a lab number vs. preventing real morbidity or death.

### Classic Trap to Forbid

Never cite relative risk reduction without baseline risk and ARR/NNT. Never omit contraindications, monitoring, or stopping rules.

### Copy-Paste Prompt

```text
Compare treatment options for [CONDITION] in a [PATIENT PROFILE] using a strict PICO frame.
1. Compare top options against natural history / standard of care.
2. Report patient-oriented outcomes vs. surrogate endpoints, giving ARR, NNT, and NNH where available (never RRR alone).
3. List absolute/relative contraindications, renal/hepatic/interaction adjustments, required monitoring, and explicit stopping/de-escalation rules.
4. Flag guideline disagreements or low-certainty evidence.
```

---

## Task 4: Acuity Triage, Red Flags & Risk Stratification

**Amateur prompt:** *"Is this serious or can it wait?"*

### Key Unlocker Terms

- **ABCDE primary survey** → checks Airway, Breathing, Circulation, Disability, Exposure before minor complaints
- **red flags** → isolates specific symptoms/signs that mandate urgent or emergent evaluation
- **emergency vs. urgent vs. routine disposition** → maps findings to exact timeframe (now/ED, today/clinic, scheduled)
- **validated clinical decision rules** → invokes structured risk scores (e.g., Wells, PERC, HEART, Centor, Ottawa) instead of gut feel
- **hemodynamic stability & vital-sign trends** → catches compensated shock before hypotension appears
- **safety-netting** → specifies exact warning signs, expected course, and trigger to return immediately
- **time-sensitive therapeutic window** → highlights conditions where minutes/hours change outcome (stroke, sepsis, ACS, testicular torsion)
- **atypical presentations in high-risk hosts** → adjusts red-flag sensitivity for elderly, diabetic, immunocompromised, or pregnant patients
- **diagnostic uncertainty documentation** → states plainly what has *not* yet been ruled out
- **disposition mismatch check** → verifies the patient can actually access follow-up and execute the safety net

### Key Distinctions

- **Normal vitals vs. reassuring trajectory:** One normal snapshot doesn't clear a deteriorating trend.
- **Low probability vs. safe to discharge:** Even a 2% risk of a catastrophic event may still require ruling out.

### Classic Trap to Forbid

Never give false reassurance (*"probably nothing"*). Never discharge a plan without explicit **safety-netting** criteria and a timeframe.

### Copy-Paste Prompt

```text
Perform an acuity triage and risk stratification review for this case presentation.
1. Run an ABCDE stability screen and identify time-sensitive therapeutic windows.
2. List specific red flags present and absent (including atypical risk for elderly/diabetic/immunocompromised hosts).
3. Apply any relevant validated clinical decision rule / score and note what data is missing to score it.
4. Recommend disposition tier (emergent / urgent / routine) with explicit safety-netting instructions (what to watch for, exact trigger, exact action, expected course).
```

---

## Task 5: Clinical Communication & Shared Decision-Making

**Amateur prompt:** *"Explain this diagnosis to the patient in a nice way."*

### Key Unlocker Terms

- **shared decision-making (SDM)** → presents reasonable options including doing nothing, aligned with the patient's own values
- **SPIKES protocol** → structures difficult news (Setting, Perception, Invitation, Knowledge, Empathy, Strategy/Summary)
- **teach-back method** → asks the patient to restate the plan in their own words to confirm comprehension
- **natural frequencies (icon arrays)** → states *"3 out of 100 people"* instead of *"3%"* or *"0.03"* to avoid denominator neglect
- **framing bias control** → shows both survival and mortality frames (*"95% survive / 5% die"*)
- **chunk-and-check** → delivers 2–3 key points at a time instead of an overwhelming monologue
- **SBAR handoff** → structures clinician-to-clinician communication (*Situation, Background, Assessment, Recommendation*)
- **health-literacy / plain-language register** → strips jargon without stripping clinical accuracy
- **uncertainty normalization** → states honestly what is known, what is uncertain, and how the team will track it
- **values elicitation** → surfaces trade-offs that matter to the patient (length of life vs. side effects vs. independence)

### Key Distinctions

- **Informed consent vs. shared decision-making:** Legal signature on a risk list vs. collaborative weighing of trade-offs.
- **Relative risk vs. natural frequency:** *"Doubles the risk"* vs. *"goes from 1 in 1,000 to 2 in 1,000."*

### Classic Trap to Forbid

Never dump medical jargon or percentages alone. Never hide trade-offs or forget to end with **teach-back** and **safety-netting**.

### Copy-Paste Prompt

```text
Draft two communications for this clinical scenario:
1. Patient-facing explanation using plain language, chunk-and-check structure, natural frequencies (e.g., X in 100 with both positive and negative framing), shared decision-making options (including watchful waiting), SPIKES empathy cues if sensitive, and a teach-back prompt.
2. Clinician-to-clinician handoff in strict SBAR format (Situation, Background, Assessment, Recommendation) with explicit open risks.
```

---

## Quick Swap Table

- *"What could this be?"* → *"Problem representation with semantic qualifiers, illness-script differential ranked by likelihood and acuity, cognitive bias audit."*
- *"Does a positive test mean they have it?"* → *"Estimate pretest probability, apply LR+/LR−, compute post-test probability, check overdiagnosis/spectrum bias."*
- *"What's the best treatment?"* → *"PICO comparison of patient-oriented outcomes using ARR, NNT, NNH, natural history, contraindications, and stopping rules."*
- *"Is this dangerous?"* → *"ABCDE screen, red flags, validated decision rule, disposition tier, and explicit safety-netting."*
- *"Explain this nicely"* → *"Shared decision-making with natural frequencies, balanced framing, chunk-and-check, and teach-back."*
