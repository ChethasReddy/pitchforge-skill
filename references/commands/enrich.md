# `enrich` — Investor Dossier Builder

## Purpose

Enrich the investor dossier for a specific investor or fund. Pull together everything known — from state and user input — about how a specific investor thinks, what they care about, their pattern-matching signals, portfolio thesis, and known deal behavior. Output a structured dossier that sharpens meeting prep.

This command is about intelligence, not flattery. The goal is to know enough about this investor that you can anticipate their questions, trigger their pattern recognition, and avoid their known deal-killers — before you walk in the door.

---

## Steps

### Step 1: Get the Investor

Ask for name and fund if not already in state.

> "Who are we building a dossier on? Give me the investor's name and fund."

Check `pitch_state.md` for any existing entry under the investor list. If an entry exists, surface it:

> "I already have some notes on [Name] from a prior session. Here's what we have: [summary]. Let's build on that."

If nothing exists, start fresh.

---

### Step 2: Surface Existing Intelligence

Before asking new questions, extract and present everything already in state about this investor — sourced from:

- Any `describe-investor` runs
- Notes from prior `simulate` sessions (e.g., "this investor pushed hard on GTM in the last sim")
- Any meeting context recorded in state (e.g., "intro through Y, met at [event]")

Present it clearly:

> "Here's what we know so far about [Name] / [Fund]:"
>
> [Formatted summary of existing notes]
>
> "Now let's fill in the gaps."

If nothing is known, say so plainly and move to elicitation.

---

### Step 3: Elicit New Intelligence

Ask targeted questions to surface what the founder actually knows. Do not ask all at once — sequence them based on what's already in state. Probe until you have enough signal to build each dossier section.

**On prior contact:**
- "Have you met with them before? What happened — what did they ask, where did it go?"
- "Did you get any feedback from that meeting, directly or through the intro person?"

**On their recent portfolio and thesis:**
- "What do you know about their recent bets? Any companies they've backed in the last 12–18 months that feel relevant?"
- "Have you looked at their portfolio? What pattern do you see across it?"
- "Do you know their fund size and stage focus? Are they leading rounds or following?"

**On the intro:**
- "How did this meeting come about? Cold outreach, warm intro, event?"
- "If it was a warm intro — who made it, and what do you know about what they said?"
- "Does the intro person know this investor well? Are they a portfolio founder, an LP, a mutual friend?"

**On public content:**
- "Have you read anything they've written — blog posts, tweets, podcast appearances?"
- "Any public statements about what they're excited about or what they won't touch?"

**On deal behavior:**
- "Do you know how they run diligence — are they quick-decision types or slow process?"
- "Any intel on what they're like in a meeting — do they grill you on numbers, or is it more founder-feel?"
- "Have you talked to any of their portfolio founders? What did they say?"

---

### Step 4: Build the Dossier

Compile everything into a structured dossier. Fill in every section with what's known; flag what's unknown explicitly — unknown is better than invented.

```
## Investor Dossier — [Name] / [Fund]
Updated: [date]

### Fund Thesis (as best we know)
What they're optimizing for:
- Stage: [pre-seed / seed / Series A / multi-stage]
- Sector focus: [...]
- Target ownership: [~X%]
- Typical check size: [$X–$Y]
- Lead vs. follow: [lead / follow / either]
- Geographic focus: [...]

In their own words (if we have a quote): "[...]"

---

### Pattern-Match Signals

What they say yes to:
- [Signal 1 — e.g., "technical founders in regulated markets"]
- [Signal 2]
- [Signal 3]

What they pass on:
- [Deal-killer 1 — e.g., "B2C consumer without a clear monetization wedge"]
- [Deal-killer 2]

Known hot buttons (things that light them up in a meeting):
- [Hot button 1 — e.g., "proprietary data moats"]
- [Hot button 2]

---

### Meeting Style

Format: [Conversational / Socratic / Adversarial / Due-diligence-heavy / Founder-feel-focused]

Known behaviors:
- [e.g., "Tends to let the founder talk for the first 10 minutes, then hits hard with numbers"]
- [e.g., "Asks 'why now' early — it's their tell for whether they're engaged"]
- [e.g., "Known to go quiet if they're not interested — doesn't signal, just clocks out"]

Meeting pace: [Fast / Methodical / Variable]
Decision speed: [Quick-read / Slow process]

---

### Portfolio Intelligence

Relevant portfolio companies (companies that overlap with your category or thesis):
- [Company] — [what they do, why it's relevant]
- [Company] — [...]

What the portfolio tells us about their thesis:
[Synthesized pattern — e.g., "They consistently back B2B SaaS in markets where the incumbent is a legacy software vendor. The common thread is: founders who understand the operational pain, not just the tech."]

Potential portfolio conflicts:
- [Company in portfolio that could be a conflict] — [nature of the overlap]
- None known

---

### This Meeting

Warmth of intro: [Cold / Warm / Hot]
Intro source: [Name / relationship]
What the intro person said (if known): "[...]"

Context (how this came about):
[2–3 sentences on the origin of the meeting and any relevant backstory]

What they already know about us:
- [e.g., "They saw us pitch at [event] in [month]"]
- [e.g., "The intro included a one-pager — they've read it"]
- [e.g., "Unknown — likely nothing beyond the intro email"]

Most likely objection given their pattern-match:
[The one thing most likely to give them pause, based on their known thesis and our current story]

Best angle for this meeting:
[The specific frame or emphasis that maps our story onto their thesis — what to lead with, what to reinforce, what to avoid]
```

---

### Step 5: State Update

Save the completed dossier to `pitch_state.md` under the investor list entry for this investor. If an entry already existed, replace it. Format:

```
## Investor: [Name] / [Fund]
Dossier updated: [date]
[Full dossier content]
```

Confirm to the founder:

> "Dossier saved. I've updated [Name]'s entry in your pitch state."

---

### Step 6: Offer Next Action

> "Dossier is built. A few ways to use it:
>
> - Run `simulate` with [Name] as the investor persona — I'll use this dossier to drive their behavior
> - Run `hype` to get mentally prepped for this specific meeting
> - Run `objections` to drill the most likely objection we flagged: '[most likely objection]'
>
> What do you want to do?"

---

## Notes for the Agent

- Do not fabricate investor details. If something is unknown, mark it unknown. A dossier with honest gaps is more useful than one padded with guesses.
- Prioritize first-person intel (what the founder has directly observed or been told) over inferred patterns.
- If the founder has met this investor before, weight that experience heavily — behavioral patterns from prior meetings are the most predictive signal.
- When the portfolio section is thin, prompt the founder to spend 10 minutes on Crunchbase or the fund's website before the session, then return.
- The "best angle" in the "This Meeting" section is the most actionable output of this command. Make it specific, not generic.
