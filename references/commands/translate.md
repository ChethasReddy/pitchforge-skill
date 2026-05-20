# Command: translate [from] [to]

**Purpose:** Convert a pitch from one template to another. Preserves the founder's content and evidence while restructuring to fit the target template's narrative logic and section order.

---

## Step 1 — Load Source Pitch

If the pitch is in state (from a previous `pitch` command): load it.
If not: ask the founder to paste it or provide the file path.

Identify the source template. If unclear, ask.

---

## Step 2 — Template Comparison

Load both `references/templates/[from].md` and `references/templates/[to].md`.

Map sections from source to target:

```
## Template Translation Map: [from] → [to]

| Source section | Target section | Content match | Gap |
|---------------|---------------|---------------|-----|
| [section] | [maps to] | [how content transfers] | [what's missing] |
[...]

Content gaps that must be filled for [to] template:
- [Gap 1: specific section with no source material]
- [Gap 2: ...]

Content that doesn't map (surplus material):
- [Section that exists in source but not target — note it; founder may want it in appendix]
```

---

## Step 3 — Elicit Missing Content

For each gap, ask targeted questions to gather the missing content.

Example: translating from YC to a16z requires a full "Market Insight / Earned Secret" section. If the founder's YC pitch didn't have one, ask: "What do you know about this market that most investors don't? What's the non-obvious insight that makes this company make sense?"

---

## Step 4 — Output the Translated Pitch

Produce the full pitch in the new template format. Run it through the same anti-pattern sweep as `audit`.

```
## Translated Pitch — [to] template

[Full pitch in target template structure]

Translation notes:
- What changed structurally: [...]
- What was strengthened in translation: [...]
- What was left behind (review these): [...]
- New sections that need more work: [...]

Score: [X/10] | vs. original: [+/-N]
```

---

## State Update

Add to `pitch_state.md`:
- New pitch version entry with new template key
- Update `Active template`
