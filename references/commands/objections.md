# Command: objections [topic]

**Purpose:** Run objection drills on a specific topic. Multiple drill modes. Returns scored responses and sharpened answers.

Topics: `moat` · `traction` · `market` · `team` · `ask` · `why-now` · `competition` · `unit-economics` · `all`

---

## Drill Modes

Ask at start:
> "Which drill mode?
> (a) Rapid-fire — 10 objections, 60 seconds each
> (b) Pushback ladder — one objection, drilled 3 levels deep
> (c) Pivot drill — objection doesn't match your prep; bridge to your best material
> (d) Hostile mode — adversarial from the first word
> (e) Silence drill — I ask one question, say nothing for 45 seconds"

---

## Objection Bank (by topic)

Load the relevant subset from `references/objections-catalog.md`.

**Moat objections:**
- "I don't see the moat. What stops a well-funded competitor from copying this in 12 months?"
- "You said network effects — but you don't have a network yet. That's a hope, not a moat."
- "BigCo will do this once it works. Why won't they just copy you?"
- "Your tech advantage is real today. Is it still real in 3 years?"
- "What's your defensibility at $10M ARR? At $100M?"

**Traction objections:**
- "I don't believe your retention numbers. Walk me through the cohort."
- "You're growing 15% MoM but it's early stage growth. Show me what happens when you add sales."
- "Your best customer is also your investor. Does that count?"
- "Revenue is growing but gross margin is declining. What's happening?"
- "These are vanity metrics. What's the one number that tells me this is working?"

**Market objections:**
- "Your market is too small. $2B isn't fundable at this valuation."
- "Every founder TAMs their market at $50B. Show me the real serviceable addressable market."
- "This is a feature, not a company. Microsoft ships this in 18 months."
- "The market exists but it's not growing. Why is now the right time?"

**Team objections:**
- "Why are you the right team for this? Have you ever sold to enterprises before?"
- "You're technical, but who's going to run sales? This company needs a great salesperson."
- "Three co-founders is a lot. How do you make decisions when you disagree?"
- "You've never done this before. Why should I bet on you over someone who has?"

**Ask objections:**
- "Your valuation is too high for where you are."
- "Why are you raising $5M? What does that specifically buy?"
- "You said you have 6 months of runway. That's a distressed raise. What happened?"
- "What's your plan if this round takes 6 months to close?"

**Why-now objections:**
- "This idea has been tried before. What's different now?"
- "What changed in the last 18 months that makes this possible today?"
- "Why hasn't a big tech company solved this already?"

**Competition objections:**
- "Your competitive landscape slide is wrong. You're missing [X]."
- "If [competitor] is raising at a lower valuation, why are you priced higher?"
- "You say you're 10x better. Show me the benchmark data."

---

## Drill Execution

### Rapid-Fire Mode

Fire 10 objections from the relevant topic bank, one at a time. After each founder response:

```
[Objection N/10]: "[objection]"
[FOUNDER]: [waits for response]

Scored: [N/10] — [one sentence on what worked and what didn't]
Sharpened answer: [tighter version in 2-3 sentences]
→ Next objection:
```

Summary after 10:
```
Rapid-fire results:
Average score: [X/10]
Best answer: [objection N] — [what they did right]
Weakest: [objection N] — [root cause tag]
Pattern flag: [if the same root cause appeared 3+ times]
```

### Pushback Ladder Mode

Pick one hard objection. Drill 3 levels deep:

```
Level 1: "[base objection]"
[FOUNDER]: [response]

Level 2 (follow-up): "[tighter follow-up that challenges the response]"
[FOUNDER]: [response]

Level 3 (attack the answer): "[direct challenge to the answer just given]"
[FOUNDER]: [response]

Debrief:
- Level 1 answer: [N/10] — [note]
- Level 2 answer: [N/10] — [note]
- Level 3 answer: [N/10] — [note]
Pattern: [what pattern is the founder falling into under pressure?]
Sharpened response arc: [the 3-answer sequence done well]
```

### Silence Drill Mode

```
[INVESTOR]: "[one question]"

[Then say nothing. Wait for the founder. Count silently to 45. If they keep talking past a natural ending point, note it.]

After 45 seconds:
"[INVESTOR]: Tell me more about that last point."
[One more silence drill]

Debrief:
- Did the founder over-explain? (If yes: note the metric_evasion or status_anxiety root cause)
- Did they hold comfortable silence? (Ideal: answer fully, then stop)
- What should they have done differently?
```

### Pivot Drill Mode

Present an objection that's off the founder's prepared topics:

> "This objection doesn't match what you've prepped. The goal is to bridge smoothly to your strongest material without it feeling forced."

```
[Off-topic objection]: "[something the founder hasn't rehearsed]"
[FOUNDER]: [responds]

Scored: [N/10]
Did they bridge smoothly? [yes/partially/no]
The natural bridge from this objection to their best material:
"[example of a smooth pivot: acknowledge → bridge → redirect]"
```

---

## State Update

Write to `pitch_state.md` if a new pattern is detected:
- Add to `## Active Leaks` if a root cause appears 3+ times across sessions
