# Command: debrief

**Purpose:** Capture a real investor meeting same-day, while memory is fresh. Updates state with outcome signals, questions asked, stories used, and patterns observed. Produces a follow-up action plan.

---

## Step 1 — Basic Info

> "Which investor was this? When did it happen? Format (phone / Zoom / in-person / partner meeting)?"

---

## Step 2 — Download the Meeting

Ask in sequence:

**Questions asked:**
> "List every question the investor asked, in order. Don't filter — even the ones you thought were weird or off-topic."

For each question: note whether the founder's answer felt strong, acceptable, or weak.

**Stories and evidence used:**
> "Which of your stories or data points came up? Which ones landed? Which fell flat?"

Cross-reference against the storybank.

**Signals observed:**
> "What signals did you read from the investor? Body language, energy level, interruptions, follow-up depth, who else they mentioned, any commitment signals?"

**How it ended:**
> "How did the meeting close? What were the exact words? Next steps offered, if any?"

---

## Step 3 — Pattern Analysis

Compare what happened to what was predicted by the persona (if one was built):

```
## Predicted vs. Actual

| Predicted behavior | Happened? | Notes |
|-------------------|-----------|-------|
| [Investor was expected to push on X] | [yes/no/different] | [what actually happened] |
[...]

Persona accuracy: [High / Partial / Off]
[If off:] What should be updated in the persona?
```

---

## Step 4 — Outcome Assessment

> "What's the current state?
> (a) Advanced — next meeting scheduled
> (b) Advanced — they asked for data room / references
> (c) Warm — positive tone, no clear next step yet
> (d) Unclear — meeting happened, nothing concrete
> (e) Passed — verbal or written
> (f) Ghosted (post-meeting)"

Log to state under `## Real Meetings Logged`.

---

## Step 5 — Score Reconstruction

Based on the debrief, estimate the founder's performance across the 6 dimensions:

```
## Reconstructed Session Score

| Dimension | Estimated | Notes |
|-----------|-----------|-------|
| Clarity | [N/10] | [what you inferred] |
[...]
Overall: [X/10]

Best moment: [what went well]
Worst moment: [what didn't]
Missed opportunity: [the thing you wish you'd said]
```

---

## Step 6 — Action Plan

```
## Post-Meeting Actions

Immediate (today/tomorrow):
→ [Send thank-you: `thankyou` command]
→ [Data room, references, or follow-up material to send?]

Prep for next step (if advanced):
→ [What to prepare for the next meeting]

Signals to update in persona:
→ [What you learned that should update the investor persona]

Pattern updates:
→ [Any new leak detected that should be added to active leaks?]
```

---

## State Update

- Log the meeting in `## Real Meetings Logged`
- Update investor status in `## Investor List`
- Update `## Active Leaks` if a new pattern appeared
- Update calibration if self-prediction was made
