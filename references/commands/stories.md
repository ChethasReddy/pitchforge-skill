# Command: stories

**Purpose:** Build, manage, and drill the storybank. Stories are the founder's most reusable asset — the right anecdote at the right moment is often what tips a skeptical investor.

---

## Storybank Structure

Each story has:
```
### [Story Title]
Hook: [one-line attention-grabber]
Full text (STAR format): [Situation → Task → Action → Result — 60-90 seconds]
Earned secret: [what this story proves the founder knows that others don't]
Strength: [1-5]
Best for: [list of Q types this story answers — e.g., "why-you, founder-market-fit, why-now"]
Anti-investor: [investor types for whom this story would backfire]
Last used: [investor name, date]
Freshness: [live / stale / overused]
```

---

## Modes

Ask: "(a) Add a new story · (b) Review/score existing stories · (c) Map stories to my investor list · (d) Run a retrieval drill · (e) Extract narrative themes (run `narrative`)"

---

## Adding a New Story

Guide with:
1. "What happened? Give me the raw story — don't polish it yet."
2. "What's the one sentence that would make an investor lean forward?" (the hook)
3. "What does this story prove you know — the thing others in this space wouldn't know?" (the earned secret)
4. "When would you tell this — what investor question does it answer?"
5. "Who should you NOT tell this to, and why?"

After gathering: generate the formatted story entry, score its strength (1-5), and suggest which storybank slots it fills.

---

## Story Review

For each existing story:

```
### [Title] — Strength: [N/5] | Freshness: [live/stale/overused]

Hook quality: [1-5] — [note]
Earned secret quality: [1-5] — [note]
Best moment in story: [what to keep]
Weakest moment: [what to cut or sharpen]
Suggested revision: [...]
```

---

## Story-to-Question Mapping

For each story, map to investor questions. Show the matrix:

```
## Story-to-Question Matrix

| Story | Why-you | Why-now | Moat | Traction | Team | Market |
|-------|---------|---------|------|----------|------|--------|
| [Title] | Strong | Workable | Gap | — | Strong | — |
[...]

Coverage gaps (Q types with no Strong story): [...]
Conflict: [Q types where 2+ stories compete — recommend keeping the one with the stronger earned secret]
```

---

## Retrieval Drill

Run rapid-fire question → story matching:

```
Question: "[investor Q]"
Best story: [title] | Fit: [Strong/Workable/Stretch/Gap]
[→ wait for founder to tell it]
Feedback: [what worked / what to cut]
Alternative: [if another story would have been better]
```

---

## State Update

Write updated storybank to `pitch_state.md` after every `stories` session.
