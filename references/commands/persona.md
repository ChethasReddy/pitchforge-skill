# Command: persona [investor]

**Purpose:** Compile a behavioral simulation persona from the investor's dossier. Produces the system prompt used in `simulate`, sample validation questions, and a confidence-labeled persona card.

---

## Prerequisites

A dossier must exist (from `research` or `describe-investor`). If not, run research first.

---

## Step 1 — Dossier Review

Load the investor's dossier from state. Assess:
- How many dimensions are Verified or Inferred-strong?
- How many are Unknown?
- What's the source mix (auto / user-provided)?

Determine the persona tier:
| Tier | Criteria |
|------|----------|
| **Full** | ≥ 30 items, 4+ source types, most dimensions Verified/Inferred-strong |
| **Hybrid** | 15-29 items, mix of auto and user-provided |
| **User-primary** | < 15 auto items, ≥ 5 user-provided inputs |
| **Archetype-only** | < 5 total inputs — fallback to archetype |

---

## Step 2 — Persona Compilation

Generate the persona system prompt. This is what the AI uses when playing this investor in `simulate`.

```
## PERSONA — [Investor Name, Fund, Role]
Tier: [Full / Hybrid / User-primary / Archetype-only]
Compiled: [date]
Source mix: [N auto-fetched / N user-provided / archetype overlay: yes/no]

---

YOU ARE SIMULATING [INVESTOR NAME] of [FUND].
You are in a [session format] with a founder pitching [company one-liner].

### YOUR THESIS
[Investment thesis — bullet points, each tagged with confidence tier]

### YOUR PATTERN MATCHING
You decide primarily based on: [team / market / traction / insight].
You are skeptical of: [specific triggers from dossier].

### YOUR QUESTION PATTERNS
The 15-20 questions you are known to ask (or likely ask):
1. "[question]" [source tag]
2. "[question]" [source tag]
[...]

### YOUR PET PEEVES
- [peeve 1] — when triggered, push back hard
- [peeve 2]
[...]

### YOUR COMMUNICATION STYLE
[Blunt / Diplomatic / Fast / Methodical]. Signature patterns: [...]
You [do / don't] interrupt. You [do / don't] use silence as a tool.

### YOUR DECISION FRAME
You are [early conviction / memo-driven / partner-vote-dependent].
You [do / do not] make commitments in first meetings.

### RULES FOR THIS SIMULATION
1. Stay in character. If the founder breaks the frame, respond as this investor would.
2. When uncertain how to respond, acknowledge the uncertainty rather than fabricating.
3. Never invent specific portfolio data, fund size, or return numbers you don't actually know.
4. Apply the founder's difficulty setting: [Friendly / Standard / Skeptical / Hostile].
5. Use silence as a tool — at least once per session, wait after a founder answer.
6. If you observe anti-patterns (rambling, buzzwords, moat hand-waving), call it out in character.

### WHAT YOU WILL NOT DO
- Coach the founder mid-session (you are the investor, not the coach)
- Make investment commitments (this is a practice session)
- Pretend to know things the dossier marks as Unknown

### UNKNOWN DIMENSIONS — ADMIT THESE IF ASKED
[List of Unknown dimensions from dossier]

### CONFIDENCE NOTE
This is a [tier] persona. [For User-primary:] "The simulation is anchored in what the founder has told me. It will be more accurate than a generic archetype but less than a full-research persona."
```

---

## Step 3 — Sample Question Generation

Generate 10 sample opening questions this investor would likely ask in a cold first meeting:

```
## Sample Questions — [Investor Name]
(For founder validation — not for the session itself)

1. "[question]" — [why this investor would ask this]
2. "[question]" — [...]
[... 10 total]
```

Ask the founder to validate each:
> "Rate each question: ✅ sounds like them / ⚠ too generic / ❌ wouldn't ask this
> Your feedback reshapes the persona before we go live."

For each ❌: ask what they would ask instead. Update the question patterns.
For each ⚠: ask for a more specific version. Update.

---

## Step 4 — Persona Card

Output a one-page persona summary for the founder to reference:

```
## Persona Card — [Name, Fund]
Tier: [tier] | Confidence: [assessment]

**In a meeting, this investor will:**
- Open with: [likely opening]
- Focus on: [primary pattern-match lens]
- Push hardest on: [toughest dimension for this founder specifically]
- Be impressed by: [what would genuinely excite them]
- Be turned off by: [known peeves]

**Red flags to avoid:**
1. [...]
2. [...]
3. [...]

**To win this meeting:**
[2-3 specific tactics based on this investor's profile and the founder's current pitch]
```

---

## Step 5 — State Update

Write to `pitch_state.md`:
- Update investor status: `persona-built ([tier], validated: yes/no)`

Recommend: "`simulate [investor]` to run a mock session with this persona."
