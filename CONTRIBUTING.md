# Contributing

Contributions are welcome—especially new professions or sharper canonical references.

## Standards for Every Handbook

1. **Dusty, canonical sources only.** Cite established textbooks, standards, or industry protocols (e.g., ASTM, AACE, WCAG, GAAP/IFRS, FRCP). Do not cite speculative preprints or trendy prompt hacks.
2. **Pick the top 5 most-done tasks** in the profession—not edge-case novelties.
3. **10 unlocker terms per task** written as:
   ```markdown
   - **exact term** → crisp explanation of what it forces the model to do
   ```
4. **Include Practitioner Distinctions** (2 pairs per task) and **one Classic Trap to Forbid**.
5. **Ship a Copy-Paste Prompt** that directly uses the unlocker terms and names concrete inputs (`[JURISDICTION]`, `[COMPANY]`, `[SCREEN]`).
6. **End with a Quick Swap Table** mapping 5 naive prompts to expert prompts.

## File Naming

Place new handbooks in `handbooks/` using the next two-digit prefix and plain lowercase nouns:

```text
handbooks/07-structural-engineer.md
```

Then add one row to the directory table in the root [README.md](README.md) and [handbooks/README.md](handbooks/README.md).

## Pull Requests

Keep diffs focused: one profession per PR, or one targeted accuracy fix per PR. Name the canonical source behind every new or changed term.
