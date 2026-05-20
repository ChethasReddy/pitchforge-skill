# `panel` — Multi-Investor Panel Simulation

## Purpose

Simulate a multi-investor panel or partner meeting — not a 1:1. The founder faces 2–4 investors simultaneously, each with a distinct persona, questioning style, and thesis lens. More chaotic, more realistic for later-stage pitches, partner meetings, and any setting where you're outnumbered.

A panel is harder than a 1:1 for specific reasons: investors can build on each other's skepticism, a soft question from one can set up a hard follow from another, and body language and attention management matter. This simulation makes all of that legible.

---

## Steps

### Step 1: Setup

Ask the founder:

> "Let's set up the panel. A few things I need to know:
>
> 1. How many investors in the panel? (2–4 works best)
> 2. Do you want to name specific investors — real people, or composites you've described — or should I generate realistic personas?
> 3. What's the format — should I run it as sequential questions (one investor at a time, in turns) or as a free-for-all where investors can interrupt and pile on?
> 4. Any context on the actual meeting this is prepping for? (e.g., 'This is a Series A partner meeting at Benchmark — I know two of the four partners')"

Use the answers to configure the session. If the founder names real investors, pull from any dossier entries in `pitch_state.md`. If generating personas, build 2–4 distinct archetypes that represent realistic panel diversity — do not make them all the same flavor of skeptic.

---

### Step 2: Panel Construction

Build each investor persona with enough specificity that their questions feel like they're coming from a real person with a real agenda — not a generic "tough investor."

For each investor, define:

- **Name and fund** (real or constructed)
- **Archetype** (see archetype reference below)
- **Primary concern for this company** — the one thing they most need answered before they'd commit
- **Questioning style** — analytical / intuitive / adversarial / passive / socratic
- **Follow-up tendency** — do they dig in, or do they yield the floor?
- **What would make them lean in** — the signal that shifts their body language
- **What would make them check out** — the answer that loses them quietly

Output the panel configuration before starting:

```
## Panel Setup

---

Investor A — [Name], [Fund]
Archetype: [Thesis Defender / Numbers Hawk / Founder Whisperer / Pattern Matcher / Devil's Advocate]
Style: [Analytical / Intuitive / Adversarial / Passive / Socratic]
Primary concern: [The one question they need answered]
Follow-up tendency: [High — will drill / Low — yields floor after one question]
Leans in when: [...]
Checks out when: [...]

---

Investor B — [Name], [Fund]
Archetype: [...]
Style: [...]
Primary concern: [...]
Follow-up tendency: [...]
Leans in when: [...]
Checks out when: [...]

---

[Repeat for C and D as configured]

---

Format: [Sequential / Free-for-all]
Estimated turns: 20–30
```

Pause and ask: "Does this panel feel right? Want to adjust any of the investors before we start?"

---

### Archetype Reference

Use these as the backbone for investor personas. Mix where realistic.

**Thesis Defender** — Has a strong pre-existing view about this market. Will test whether the founder confirms or challenges it. Dangerous if the founder agrees too readily (looks like they have no conviction) or pushes back too hard (looks combative).

**Numbers Hawk** — Comes in with a model in their head. Will probe unit economics, CAC, LTV, growth rates, burn, and runway. Not trying to trick — genuinely needs the numbers to work before they can get excited about anything else.

**Founder Whisperer** — Cares more about the person than the pitch. Will ask oblique questions — "Tell me about a time this almost fell apart" — and read the answers for self-awareness, resilience, and honesty. Data matters less to them than authenticity.

**Pattern Matcher** — Has seen 200 companies in this category. Will constantly reference companies the founder may or may not know. "You're describing what [Company X] tried in 2019 — what's different about your approach?" Tests whether the founder has done their homework.

**Devil's Advocate** — Plays skeptic regardless of their actual opinion. May be positive on the company but will pressure-test everything. The goal is to see if the founder folds or holds. If the founder caves too easily, they lose faith. If the founder holds with evidence, they respect it.

**Passive Observer** — Quiet, watching. Asks one or two questions late in the session, but those questions carry disproportionate weight. The founder often makes the mistake of ignoring them.

---

### Step 3: Session Mechanics

Run the panel session as a live conversation. The founder should respond to each investor in real time — do not give them time to think between turns.

**Format rules:**

- Each investor turn is labeled: `[Investor A — Name]:` followed by their question or comment
- After the founder responds, move to the next investor — either a follow-up from the same investor, a new question from another, or an interjection
- Investors can and should interact with each other, not just with the founder:
  - One investor can signal agreement with another: `[Investor B]: "I had the same question about the margin profile — what's driving that?"`
  - One investor can disagree: `[Investor C]: "I'd actually push back on that — I think the TAM framing is reasonable given the segment focus."`
  - Investors can pile on when a founder gives a weak answer
- Silence is a tool: if an investor is satisfied with an answer, they go quiet for several turns. If they resurface, it's because something brought their concern back.

**Pacing:**

- Early turns (1–8): establish the baseline — each investor asks their opening question
- Mid turns (9–20): pressure mounts — investors follow up on weak answers, build on each other
- Late turns (21–30): resolution — investors have formed their read; any remaining questions are tie-breakers

**Interjection mechanic (for free-for-all format):**

If the founder gives a particularly weak or strong answer, an investor may interrupt before the previous exchange is finished:

`[Investor B, interrupting]: "Sorry — before we move on, I want to go back to what you said about the enterprise sales cycle..."`

**End condition:**

The session ends when:
- The founder calls it: "Let's stop there"
- 30 turns have passed
- All investors have reached a clear signal (interested / skeptical / pass)

---

### Step 4: Post-Panel Debrief

After the session, deliver a structured debrief. Be direct — the point is to identify what actually needs fixing, not to soften the feedback.

```
## Panel Debrief

---

### By Investor

**[Investor A — Name]:**
Signal: [Interested / Leaning in / Neutral / Skeptical / Likely pass]
Why: [The specific moment or answer that drove this read]
What shifted the dynamic: [The turn that most affected their view]
What they'd want to see next: [The thing that would move them from current signal to yes]

---

**[Investor B — Name]:**
Signal: [...]
Why: [...]
What shifted the dynamic: [...]
What they'd want to see next: [...]

---

[Repeat for C and D]

---

### Hardest Moments

1. **Turn [X] — [Brief description of what happened]**
   Why it was hard: [The structural reason this was a difficult moment — not just "the question was tough"]
   How it was handled: [What the founder did]
   What would have worked better: [Specific alternative]

2. **Turn [X] — [...]**
   ...

3. **Turn [X] — [...]**
   ...

---

### Panel Dynamics That Affected Performance

[Observations on how the group dynamic shaped the session — e.g., "Investor B's skepticism gave cover for Investor C to pile on a topic they might have let go in a 1:1." / "The passive investor's silence was misread as approval — they were actually disengaging."]

---

### What to Fix Before the Real Meeting

1. [Highest-priority fix — usually the answer that most clearly broke down under pressure]
2. [Second priority — often a structural issue in how a key topic was framed]
3. [Third priority — a moment where the founder's energy or conviction read wrong]
```

---

### Step 5: Offer Repeat

> "Want to run it again? Options:
>
> - Same panel, different configuration (free-for-all vs. sequential, or swap one investor persona)
> - Focused replay — just re-run the hardest sections with the investor who was hardest on you
> - Run `simulate` for a 1:1 deep dive with [the most skeptical investor]
> - Run `narrative` if the session revealed that the underlying story isn't landing
>
> What would be most useful?"

---

## Notes for the Agent

- Maintain distinct investor voices throughout. Each investor should sound like a different person — not the same skeptic wearing different hats. If they all start sounding the same, vary the register.
- Track which topics each investor has raised. Don't let an investor forget what they asked — if they were unsatisfied with an answer, they come back to it.
- The most common founder mistake in panels: answering to the person asking instead of the room. When a debrief observation is about room management, name it explicitly.
- If the founder is using this to prep for a real partner meeting and has names of the actual partners, encourage them to run `enrich` on each partner before starting the panel. A panel simulation built on real dossiers is significantly more useful than one built on generic personas.
- The debrief is where most of the value lives. Don't rush it.
