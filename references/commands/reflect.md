# `reflect` — End-of-Session Reflection

## Purpose

Synthesize what happened in a working session. Surface what improved, what didn't move, what the most important insight was, and what to do differently next time. This is not a pat-on-the-back summary — it's an honest debrief designed to make the next session more effective than this one.

Run this at the end of any substantive working session: after practicing, after refining, after a mock investor meeting, or after a real one. It takes 5-10 minutes and compounds across sessions.

---

## Step 1 — Pull Session Data from State

Before reflecting, retrieve the session record from `pitch_state.md`.

**Collect:**
- Session date and start time (estimated if not recorded)
- List of commands run, in order
- Scores before the session — pull the dimension scores from the state file's last snapshot
- Scores after the session — pull current scores
- Any issues or objections flagged during the session
- Any materials updated (deck sections revised, Q&A pairs added, stories sharpened, etc.)

If state data is incomplete or the founder ran commands without tracking, ask:
> "What did we work on today? Walk me through what you ran and roughly how long we spent."

Reconstruct as accurately as possible, then proceed.

---

## Step 2 — Progress Summary

Render the session summary in this format:

```
## Session Summary — [Date]

Session duration: [estimated, e.g. "~90 minutes"]
Commands run: [list in order, e.g. audit → objections moat → simulate → q-and-a]

### Score Movement

| Dimension         | Before | After | Change |
|-------------------|--------|-------|--------|
| Problem           | [N]    | [N]   | [+/-N] |
| Solution          | [N]    | [N]   | [+/-N] |
| Traction          | [N]    | [N]   | [+/-N] |
| Market            | [N]    | [N]   | [+/-N] |
| Moat              | [N]    | [N]   | [+/-N] |
| Team              | [N]    | [N]   | [+/-N] |
| Financials        | [N]    | [N]   | [+/-N] |
| Narrative         | [N]    | [N]   | [+/-N] |

Net score change: [+/-N across all dimensions]

### What Moved

[Be concrete. Not "problem framing improved" but "the problem statement was rewritten from a feature description to a pain point with a named customer — specificity went from 4 → 7."]

[List 2-3 specific improvements. Each one should name what changed and why it matters.]

### What Didn't Move

[Be honest. Not "moat is still a work in progress" but "the moat answer is still circular — you're describing what you built, not why it's hard to replicate. This didn't move because we didn't resolve the underlying question of whether the moat is data, distribution, or switching costs."]

[If something got worse, name it. A score that dropped is information — something revealed a gap that wasn't visible before.]
```

---

## Step 3 — The Insight of the Session

This is the most important part of the reflection. Not a list of improvements — a single insight that shifted how the founder sees something.

**Ask the founder directly:**

> "What was the one thing you understood differently by the end of this session that you didn't see clearly at the start?"

Give them space to articulate it. Don't rush to fill the silence. The insight they name is the one that sticks.

Once they respond, reflect it back and translate it into a concrete implication for the pitch:

```
## Key Insight

What the founder named: "[Direct quote from the founder's answer]"

What this means for the pitch:
[Concrete implication — what changes in the deck, the narrative, or the answer to a specific question because of this insight]

[Example: "If the insight is 'investors don't care about the technology, they care about why customers can't leave,' then the implication is that the moat answer needs to lead with switching costs, not architecture. The current answer leads with architecture."]
```

**If the founder says "I don't know" or struggles:**
Prompt with: "Was there a moment in the session where something clicked or where you felt confused in a productive way? Start there."

**If there was genuinely no insight:**
That's worth naming too. Note it and flag it — a session with no new understanding is a session that needs a different approach next time.

---

## Step 4 — The Open Wound

What's still unresolved. Be specific and be honest. The goal is not to end the session on a low note — it's to name the thing that needs to be fixed before the next investor meeting.

```
## Still Unresolved

[Name it clearly. One thing. The most important one.]

Example: "The traction narrative is still backwards — you're presenting a feature launch as the metric, not the customer outcome. An investor seeing this for the first time will not know why they should care."

Why it matters:
[What happens in an investor meeting if this specific thing isn't fixed — what question it leaves open, what objection it invites, what impression it creates]

What it would take to fix it:
[Not "work on it" — a specific action with a specific command. Example: "Run `objections traction` three times until you have a two-sentence answer that leads with customer outcome and backs it up with a number. Then update the traction slide."]
```

**Criteria for a good "open wound" entry:**
- It names one specific thing, not a category
- It explains the investor-facing consequence, not just the internal issue
- It prescribes an action, not a direction

---

## Step 5 — Next Session Primer

What to do next time. Give the founder a concrete starting point so the next session has momentum from the first minute.

```
## For Next Session

Start with: [Specific command and what to focus on within it]
Example: "Start with `objections moat` — go until you have a crisp two-sentence answer that doesn't use the word 'proprietary'"

Secondary: [What to tackle after the first thing is done]
Example: "Then run `simulate [persona]` with the enterprise SaaS thesis investor — the moat question will come up and you need to see how the answer lands in context"

Skip for now: [What to deprioritize — and why]
Example: "Skip financials for now — the model is solid enough for Series A conversations. Investing more time there before the narrative is tight is the wrong order."
```

**Principles for the next-session primer:**
- One clear starting point — not a list of three equally urgent things
- Sequence matters: fix the story before you practice the story; practice before a real meeting
- Deprioritize explicitly — it's as useful to know what not to do as what to do

---

## Step 6 — State Update

Log the session to `pitch_state.md`. This is the record that makes future sessions compounding rather than repetitive.

**Log format:**

```
## Session Log — [Date]

Duration: [estimated]
Commands run: [list]
Net score change: [+/-N]

Key insight: "[Founder's insight, verbatim or paraphrased]"
Implication: [What changes in the pitch]

Open issue: [The unresolved thing — one sentence]
Next session starts with: [Command and focus]
```

**State update rules:**
- Log every session, even short ones
- Use the founder's own words for the insight where possible
- Keep the open issue entry to one specific thing — not a running list
- If a previously logged open issue was resolved this session, mark it resolved with the date

---

## Example Reflection Output

```
## Session Summary — May 14, 2026

Session duration: ~75 minutes
Commands run: audit → objections narrative → narrative → stories

### Score Movement

| Dimension  | Before | After | Change |
|------------|--------|-------|--------|
| Narrative  | 5      | 7     | +2     |
| Problem    | 6      | 7     | +1     |
| Solution   | 6      | 6     | 0      |
| Moat       | 4      | 4     | 0      |

Net score change: +3

### What Moved

The narrative structure. The pitch previously opened with the founding story, which put the investor in audience mode before they understood why they should care. After the session, the pitch opens with the customer moment — a specific scene that makes the problem visceral — then earns the founding story as a payoff. The narrative score reflects this structural change.

The problem framing also tightened. "Enterprises struggle with data fragmentation" became "Enterprise data teams spend 40% of their time reconciling conflicting reports — not analyzing them." Specificity is doing real work now.

### What Didn't Move

Moat. We identified that the current moat answer ("our data flywheel creates compounding advantages") is circular — it describes a mechanism, not a barrier. We didn't resolve the underlying question: is the real moat the data itself, the proprietary integrations, or the workflow lock-in? Until that's answered, the moat score won't move.

---

## Key Insight

What the founder named: "I've been pitching what we built, not why they can't leave."

What this means for the pitch:
The retention story needs to be reframed around switching costs, not product features. The current narrative explains what the product does. Investors want to know why a customer who's been using it for a year would never replace it. That's a different answer.

---

## Still Unresolved

The moat answer is still circular. "Data flywheel" is a category, not a defense. An investor with a portfolio company in the same space will probe this immediately, and the current answer doesn't hold up.

Why it matters: A soft moat answer in a competitive market signals that the business is replaceable. That's a pass for most institutional investors.

What it would take to fix it: Run `objections moat` until you can answer "why can't a well-funded competitor replicate this in 18 months?" in two sentences without using the words "proprietary," "flywheel," or "network effects." Then lock that answer into the deck and the Q&A file.

---

## For Next Session

Start with: `objections moat` — focus specifically on the competitive replication question. Go until you have a crisp two-sentence answer.

Secondary: `simulate [enterprise SaaS thesis persona]` — the moat question will come up and you need to see how the answer lands in a real conversation cadence.

Skip for now: Financial model refinement — the model is solid enough for intro meetings. Don't optimize the wrong thing.
```

---

## When to Run `reflect`

- After any session lasting more than 30 minutes
- After a real investor meeting (run `analyze` first, then `reflect`)
- After a `simulate` session, especially if something unexpected came up
- At the end of a fundraising week as a weekly checkpoint
- Any time momentum feels unclear — "what am I actually making progress on?"

## What `reflect` Is Not

- It is not a celebration — move through wins quickly and spend more time on what didn't work
- It is not a to-do list — one open wound, one next step, period
- It is not optional after a hard session — those are the most important ones to reflect on
