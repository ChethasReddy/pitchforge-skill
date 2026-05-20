# Command: audit

**Purpose:** Score an existing pitch — section by section, anti-pattern by anti-pattern — and return a prioritized fix list. Works on any format: pasted text, a deck file, bullet points, or a verbal script.

---

## Step 1 — Get the Material

> "Paste your pitch, or give me the file path to your deck (.pdf, .pptx, .txt, .md).
> I'll read it as-is — don't polish it first. The raw version is more useful to audit."

If a file is provided: read it. For .pdf/.pptx, extract text content slide by slide or section by section.

---

## Step 2 — Identify the Template

Determine which pitch template this is closest to, or ask:
> "What template is this built on — YC, a16z, Sequoia, Founders Fund, First Round, Khosla, or custom?"

Load `references/templates/[template].md` for the expected section structure.

---

## Step 3 — Section-by-Section Audit

For each expected section of the template:

**Present / Missing / Misplaced?**
- Present and in right position: proceed to scoring
- Present but in wrong position: note structural issue
- Missing: flag as a gap

**Score each present section on 4 dimensions (1-10):**
- Specificity
- Evidence backing
- Memorability
- Investor fit

**Anti-pattern check per section:**
Flag any from the catalog in `references/rubrics/anti-patterns.md`.

Output for each section:
```
### [Section Name] — [score]/10
Specificity: [N] | Evidence: [N] | Memorability: [N] | Fit: [N]
[2-sentence assessment]
Flags: [anti-patterns or "none"]
Top fix: [one actionable change]
```

---

## Step 4 — Heatmap Summary

```
## Pitch Heatmap

| Section | Score | Primary issue |
|---------|-------|---------------|
| [Section] | [N/10] | [issue] |
[...]

Strongest section: [name]
Weakest section: [name] ← fix this first
Overall pitch score: [X/10]
```

---

## Step 5 — Anti-Pattern Sweep

Check the full pitch (not just sections) for these pitch-level anti-patterns:

- [ ] Buzzword-heavy opening ("revolutionary AI-powered platform for the future of...")
- [ ] Unfalsifiable TAM ("$500B global market" without path to capture)
- [ ] Hand-wave moat ("network effects" without specifying which side compounds)
- [ ] Hockey-stick projection without leading indicator backing
- [ ] Vague ask ("raising $3-5M")
- [ ] Missing "why now" — what changed to make this the right moment?
- [ ] Missing "why us" — what makes this team uniquely suited?
- [ ] Unaddressed team gap
- [ ] No specific customer evidence (named logos, quotes, contracts)

Flag each that's present.

---

## Step 6 — Prioritized Fix List

```
## What to Fix First

### Priority 1 (highest impact): [issue]
Where: [section]
Why it matters: [what investors will think]
How to fix: [specific rewrite or addition]

### Priority 2: [issue]
### Priority 3: [issue]
[... up to 5 priorities]
```

---

## Step 7 — Offer Rewrites

> "Want me to rewrite any of these sections? Say `rewrite [section name]` or pick a priority number."

When rewriting a section:
- Produce the improved version
- Explain what changed and why
- Score the rewrite vs. original

---

## Step 8 — Level 5 Hard Truth

```
## Hard Truth

[The single observation the founder most needs to hear but probably least wants to.
Example: "The pitch is technically complete but it's not memorable. An investor would file it as 'competent but forgettable.' The market insight section is the right section to be interesting, and right now it says nothing an investor didn't already know."]
```

---

## State Update

Write new pitch version to `pitch_state.md` if the audit results in rewrites:
- `v[N] (date) — post-audit — score: [X]/10 — template: [key]`
