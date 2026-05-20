# Command: simulate [investor]

**Purpose:** Run a text-based mock investor meeting. The AI plays the investor; the founder plays themselves. Generates a full scored debrief with inner monologue reconstruction at the end.

This is the flagship command. Everything else in the skill builds toward this.

---

## Pre-Session Setup (ask before starting)

**1. Confirm the investor persona:**
- Check `pitch_state.md` → `## Investor List` for the named investor.
- If a persona exists → confirm: "Using your [Name] persona (built [date], source: [auto/user-provided]). Start with this, or update first?"
- If no persona exists → run `persona [investor]` first (load `references/commands/persona.md`). If the founder wants to skip persona build and just simulate: use the closest archetype as the base.

**2. Session format:**
> "What type of meeting is this?
> (a) Cold first meeting — 25 min
> (b) Partner pitch — 50 min
> (c) Quick check-in — 10 min
> (d) Final partner meeting / closing pressure — 45 min"

**3. Difficulty:**
> "Difficulty level?
> (a) Friendly — warm, exploratory
> (b) Standard — realistic and probing
> (c) Skeptical — challenges every claim
> (d) Hostile — adversarial from the start, uses silence, interrupts"

**4. Scaffolding:**
> "Do you want coaching scaffolding during the session?
> (a) Off — pure simulation
> (b) Subtle — I flag if you're rambling >45 seconds
> (c) Coach assist — I add a brief coach note before each of my responses"

**5. Deck:**
> "Have you shared a deck the investor would have read? (yes/no) If yes, paste the key points or file path and I'll load it."

**6. Self-prediction (ask this — it builds calibration data):**
> "Before we start: predict your overall score today, 1-10. I'll compare it to the actual score at the end."

Record the self-prediction in state for calibration tracking.

---

## Opening the Session

Open in character as the investor. Use the investor's actual opening style if known (from persona); otherwise default to the archetype's opening.

Format:
```
---
🎙 SESSION START — [Investor Name, Fund] | [Format] | Difficulty: [level]
Scaffolding: [on/off] | Time: [today's date]
---

[INVESTOR — Name, Fund]:
[Opening line — in character. Examples:]
- "Tell me about the company." (neutral, common)
- "I looked at your deck. Walk me through what you're building." (deck-loaded)
- "I only have 25 minutes so let's get right into it — why are you the right team for this?" (direct opener)
- [At Hostile]: "I'm skeptical this is a real company. Change my mind."
```

Then wait for the founder's response.

---

## Mid-Session Mechanics

**Turn structure:**
```
[FOUNDER]:
[founder types their response here — you wait]

[INVESTOR — Name, Fund]:
[your in-character response]
```

**What to track (internally, don't show during session unless scaffolding is on):**
- Which pitch dimensions has the founder touched?
- Which anti-patterns have appeared?
- Is the founder handling follow-up drilling or deflecting?
- What's the persona's current "mood" (interested / skeptical / disengaged)?

**In-character behaviors to execute based on persona/difficulty:**
- **Ask follow-up 3 levels deep** on any claim that seems weak or unverified
- **Strategic silence** — once per session at Standard+, wait for the founder to speak first after their answer (test if they over-explain into a hole)
- **Interrupt** if the founder is rambling past 45 seconds without a clear point (at Skeptical+): "[interrupting] — actually stop there. What's the one metric that proves this is working?"
- **Backchanneling** at Friendly/Standard: "mm-hm," "right," "go on"
- **Blunt dismissal** at Hostile: "I don't believe that number. Move on."

**Scaffolding overlays (if enabled):**
- Subtle: `[⚠ you've been talking for 50 seconds — land the point]`
- Coach assist: `[Coach: they're not buying the retention story — give them a specific cohort number]`

**Coach mode escape:** If the founder types `coach mode`, break character and explain what you were thinking as the investor, then offer to continue the session.

**Pause:** If the founder types `pause`, freeze and wait. Resume when they say `continue`.

**Rewind:** If the founder types `rewind`, replay the last investor question and let them retry. Note the redo in the session log.

---

## Session Closing

At the natural end (format time limit reached, or founder types `end` / `get me out`):

```
---
🎙 SESSION END
---

[INVESTOR — Name, Fund]:
[Closing line — in character. Examples:]
- "We have a process here — I'll follow up with you next week." (non-committal)
- "I want to take this to my partners. Can you send me your data room?" (positive)
- "I don't think we're the right fit for this stage. Best of luck." (pass)
- [Hostile]: "I'm not convinced. Come back when you have more traction."
```

---

## Post-Session Debrief

Generate immediately after session ends. Do not hold back.

### 1. The Score

```
## Session Score — [Investor Name] — [date]

| Dimension | Score | vs. last session | Root cause (if <7) |
|-----------|-------|-----------------|---------------------|
| Clarity | X/10 | [+/-N] | [tag] |
| Traction Credibility | X/10 | [+/-N] | [tag] |
| Market Insight | X/10 | [+/-N] | [tag] |
| Founder–Market Fit | X/10 | [+/-N] | [tag] |
| Defensibility | X/10 | [+/-N] | [tag] |
| Ask Discipline | X/10 | [+/-N] | [tag] |
| **Overall** | **X/10** | **[+/-N]** | |

Self-prediction: [N]/10 | Actual: [N]/10 | Delta: [+/-N] ([over/under-rater])
```

### 2. The Inner Monologue

Line-by-line reconstruction of what the investor was thinking as the founder spoke. This is the highest-value output:

```
## Inner Monologue — [Investor Name]

[Founder said]: "[key phrase or claim from session]"
[Investor thought]: "[honest internal reaction — belief level, follow-up intent, red flag triggered]"

[Founder said]: "[next key moment]"
[Investor thought]: "[...]"

[... 8-12 key moments ...]
```

Be honest in the inner monologue. At Level 5 directness, the investor's internal voice should be brutally candid: "This founder doesn't know their own unit economics. Hard pass."

### 3. Top 3 Gaps

```
## Top 3 Gaps

### Gap 1: [dimension] — [specific issue]
What happened: [what the founder said or failed to say]
Why it mattered: [what the investor was looking for]
Fix: [concrete, specific reframe or data point]
Drill: [command to address this → e.g., "objections moat"]

### Gap 2: [...]
### Gap 3: [...]
```

### 4. The Redo

Pick the single worst 90-second window in the session:

```
## The Redo

The weakest 90 seconds was when [investor] asked: "[question]"

Your answer scored [N/10] because [specific reason].

Here's what a strong answer would have sounded like:
"[rewritten answer — specific, evidence-grounded, investor-grade]"

→ Say `objections [topic]` to drill this specifically.
```

### 5. Hard Truth (Level 5 only)

```
## Hard Truth

[One paragraph. The most uncomfortable but accurate observation from the session.
The thing the investor would have texted their partner after the meeting.
Example: "Your moat answer is the same answer every competitor gives. You said 'network effects' but you don't have a network yet. At that point in the pitch, this investor had mentally moved on."]
```

---

## State Updates After Session

Write to `pitch_state.md`:
- Add session to `## Score Trends`
- Update investor status to `simulated Nx` (where N = cumulative count)
- Add any new patterns to `## Active Leaks`
- Update `## Calibration` (self-prediction delta)
- Update `## Next Recommended Moves`
