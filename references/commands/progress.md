# Command: progress

**Purpose:** Surfaces score trends, calibration data, real-vs-mock correlation, pattern flags, and next recommended moves. The weekly review command.

---

## Output Structure

### 1. Score Trends (last 8 sessions)

```
## Score Trends

| Dimension | Earliest | → | Latest | Trend | Status |
|-----------|---------|---|--------|-------|--------|
| Clarity | X | → | Y | +N | ✅ improving |
| Traction | X | → | Y | 0 | ⚠ stuck |
| Market Insight | X | → | Y | +N | ✅ improving |
| Founder-Market Fit | X | → | Y | -N | 🔴 declining |
| Defensibility | X | → | Y | 0 | ⚠ stuck |
| Ask Discipline | X | → | Y | +N | ✅ improving |

Overall: [X/10] → [Y/10] | Net change: [+/-N]
```

Flag any dimension that hasn't moved in 3+ sessions as **stuck** — recommend targeted drill.

---

### 2. Calibration Report

```
## Calibration

Self-assessment accuracy:
- Predictions made: [N]
- Average predicted score: [X]
- Average actual score: [Y]
- Delta: [+/-N] ([over-rater if positive, under-rater if negative])

Interpretation:
[Over-rater by >1.5]: "You consistently think you performed better than the score shows.
This usually means you're evaluating your intent, not your impact. The investor hears the answer, not the answer you meant to give."
[Under-rater by >1.5]: "You're harder on yourself than the evidence warrants. This can cause you to under-project confidence in real meetings."
[Within 0.5]: "Well-calibrated. Your self-model is accurate."

Practice-to-real correlation: [coefficient, or "insufficient data — log more real meetings"]
[If < 0.5]: "Your mock scores aren't predicting real outcomes. This could mean your difficulty setting is too easy, or you're practicing the wrong things."
[If > 0.7]: "Strong correlation — your practice is predictive."
```

---

### 3. Pattern Flags (Active Leaks)

```
## Active Leaks

[For each pattern that has appeared in 3+ sessions:]

### [Pattern Name] — seen [N] times across [N] sessions
Root cause: [tag]
Last appeared: [session with investor, date]
What it looks like: [specific description of the behavior]
Fix: [drill command or specific exercise]
```

---

### 4. Real-Meeting Log

```
## Real Meetings

| Date | Investor | Outcome | Predicted by mock? | Notes |
|------|----------|---------|---------------------|-------|
| [date] | [Name, Fund] | [advanced/passed/ghosted] | [yes/no/partial] | [notes] |

Outcomes summary:
- Advanced to next round: [N]
- Passed: [N] (stated reasons: [...])
- Ghosted: [N]
- Term sheet: [N]

[If passes have consistent stated reasons:] "You've had [N] passes citing [same reason]. This is the signal to fix — it's being caught in real meetings and not being resolved in practice."
```

---

### 5. Investor Coverage Map

```
## Investor Coverage

| Investor | Status | Last activity | Priority |
|----------|--------|---------------|---------|
| [Name, Fund] | not-started | — | High (meeting in N days) |
| [Name, Fund] | researched | [date] | Medium |
| [Name, Fund] | simulated 3x | [date] | Ready |
| [Name, Fund] | pitched — passed | [date] | (closed) |
```

---

### 6. Next Recommended Moves

```
## Next Moves

1. [Most impactful action — specific command and investor]
2. [Second priority]
3. [Third priority]

Time-sensitive:
[If meeting in < 5 days]: ⚠ [Investor] meeting in [N] days. Priority: simulate once more at Hostile difficulty.
```

---

### 7. Hard Truth (Level 5 only)

```
## Hard Truth

[The brutal observation the founder most needs to hear.
Examples:
- "You've run 12 mock sessions in 3 weeks and your Defensibility score hasn't moved. You don't have a moat. You need to build one, not practice explaining the one you don't have."
- "Your real meeting outcomes (2 passes, 1 ghost) are tracking worse than your mock scores. The sessions are too easy. You're in a practice comfort zone."
- "Your Clarity score is 8/10 but your real meetings keep going to a second conversation then dying. The pitch gets you in the room but something in the meeting isn't working. Run a debrief."]
```
