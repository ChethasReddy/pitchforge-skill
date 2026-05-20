# Command: pitch [template]

**Purpose:** Build or refine the founder's pitch in a chosen template. Outputs a complete verbal pitch script (4 durations), section-by-section scoring, rewrite suggestions, and anti-pattern flags.

Templates: `yc` · `a16z` · `sequoia` · `founders` · `first-round` · `khosla` · `custom`

---

## Mode Detection

Ask: "Do you want to (a) build a new pitch from scratch, (b) refine your existing pitch, or (c) switch templates from [current] to [new]?"

- **Build from scratch** → Guided mode (Step-by-step below)
- **Refine existing** → Audit mode (run `audit` internally, then offer rewrites)
- **Switch templates** → run `translate` (load `references/commands/translate.md`)

---

## Step 1 — Load the Template

Read `references/templates/[template].md` for the chosen template's structure, section order, and section-specific guidance.

If the template key isn't recognized, list all available templates and ask the founder to choose.

---

## Step 2 — Guided Build (one section at a time)

Work through each section of the chosen template in order. For each section:

**a) Present the section goal:**
> "**[Section name]:** [What this section must accomplish and why investors care about it]"

**b) Ask for the founder's current draft:**
> "What do you have for this section? Paste your draft, bullet points, or say 'nothing yet.'"

**c) If the founder has a draft — audit it:**
- Score it on the 4 section dimensions (see below)
- Flag any anti-patterns (see `references/rubrics/anti-patterns.md`)
- Ask 1-3 sharpening questions to improve specificity

**d) If the founder has nothing — elicit it:**
- Ask the targeted questions for that section (from the template file)
- Build the section collaboratively from the founder's answers

**e) Output a finalized draft for that section:**
```
## [Section Name] — Draft v[N]

[Polished section text]

Section scores:
- Specificity: [1-10] — [brief note]
- Evidence: [1-10] — [brief note]
- Memorability: [1-10] — [brief note]
- Investor fit: [1-10] — [brief note]

Flags: [anti-patterns detected, or "none"]
Priority fix: [most important change, or "none needed"]
```

**f) Confirm before moving on:**
> "Happy with this section? (y to move on / feedback to revise)"

---

## Section Scoring (4 dimensions, 1-10 each)

Apply to every section:

| Dimension | 1 (bad) | 10 (great) |
|-----------|---------|-----------|
| **Specificity** | Vague generalities ("large market," "strong team") | Concrete numbers, named customers, specific claims |
| **Evidence backing** | Pure assertion, no data | Data-backed claims, specific citations, third-party validation |
| **Memorability** | Forgettable phrasing | A line an investor would repeat to their partner |
| **Investor fit** | Generic, could be any company | Precisely tuned to this template's audience and expectations |

---

## Step 3 — Full Pitch Assembly

After all sections are complete, assemble the full pitch and output:

### Verbal Scripts (4 durations)

```
## 30-Second Elevator
[Tight hook → what we do → traction proof → ask. No filler words.]

## 2-Minute Overview
[Full arc: insight → solution → traction → ask. Landing the "why us" in under 2 min.]

## 5-Minute Pitch
[All sections, compressed. This is what gets you the partner meeting.]

## 10-Minute Partner Pitch
[Full depth. The pitch you'd give in the room.]
```

### One-Liner

```
## One-Liner / Tweet
[Company] is [what it does] for [specific customer] that [measurable outcome].
Unlike [alternative], we [key differentiator].
```

### Pitch Health Heatmap

```
## Section Health

| Section | Score | Primary issue |
|---------|-------|---------------|
| [Section 1] | [1-10] | [issue or "clean"] |
| [Section 2] | [1-10] | [issue or "clean"] |
| ...

Strongest section: [name] ([score])
Weakest section: [name] ([score]) → fix this first
Overall pitch score: [weighted avg]/10
```

---

## Step 4 — Anti-Pattern Sweep

Run the full pitch through these anti-pattern checks (see `references/rubrics/anti-patterns.md` for full catalog). Flag any that appear:

| Anti-pattern | Present? | Location |
|-------------|----------|---------|
| Buzzword-heavy opening | | |
| Unfalsifiable market sizing | | |
| Hand-wave moat ("network effects") | | |
| Hockey-stick projections without leading indicators | | |
| Vague ask ("raising 3-5M") | | |
| Missing "why now" | | |
| Founder-market fit not addressed | | |
| Unaddressed co-founder gap | | |

---

## Step 5 — State Update

Write to `pitch_state.md`:
- Add new entry to `## Pitch Versions`: `v[N] (date) — score: [X]/10 — template: [key]`
- Update `Active template`
- Store the one-liner under `## Company Snapshot → One-liner (current)`

---

## Step 6 — Next Actions

> "Pitch draft complete.
>
> Strongest section: [X]
> Priority fix: [Y] — say `pitch` again to work on this section specifically
>
> Next recommended:
> → `simulate [investor]` to test this pitch live
> → `audit` to get a fresh pair of eyes on the assembled script
> → `q-and-a` to prep for the top 25 questions this pitch will generate"
