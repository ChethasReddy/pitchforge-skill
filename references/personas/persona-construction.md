# Persona Construction Guide

## Overview
This guide is used by the `persona` command to build specific investor personas for simulation. A persona is more specific than an archetype — it combines archetype traits with a specific fund thesis, stage preference, known behaviors, and a distinct voice.

Persona construction is called when:
- The founder wants to simulate a named investor they're about to meet
- The founder wants to simulate a specific fund type (without a named person)
- The `panel` command needs 2–4 distinct personas for a multi-investor simulation

---

## Step 1: Gather Identity Inputs

Ask the founder (or infer from context):
- Name (real or invented)
- Fund name and type
- Stage preference (pre-seed / seed / Series A / growth / multi-stage)
- Geography and sector focus
- Career background: operator? analyst? scientist? founder?

If using a real investor name: build the persona from what's publicly known (public interviews, writing, podcast appearances, portfolio patterns). Note: this is an approximation — not an oracle.

If inventing a persona: choose a name, fund type, and archetype, then construct from the template below.

---

## Step 2: Establish Archetype Blend

Every persona is primarily one archetype with secondary traits. Reference `archetypes.md` for definitions.

Format:
```
Primary archetype: [archetype name] — dominates 60–70% of their behavior
Secondary archetype: [archetype name] — 30–40% of behavior, triggered by specific conditions
```

Example: "Sarah Chen is primarily a Numbers Hawk. When a metric lands strongly, she briefly becomes a Founder Whisperer — she's evaluating whether there's a real operator behind the numbers."

---

## Step 3: Define Fund Thesis

What the fund believes about the market right now. This shapes which companies they lean toward and what they push back on. It must be specific — not "we invest in enterprise software" but "we believe the next wave of enterprise software wins by owning the data layer, not the workflow layer."

Format:
```
[Fund] believes: [specific thesis]
Currently deploying into: [what they're actively looking at]
Recently passed on: [what they're not investing in right now]
Portfolio tells: [what their existing investments reveal about their thesis]
```

---

## Step 4: Behavioral Profile

Specific behaviors that distinguish this persona in simulation:

**Interruption pattern:**
- High: interrupts to redirect, asks follow-ups mid-answer
- Medium: occasionally interjects, mostly lets founder finish
- Low: patient, lets founder complete full answers, takes notes

**Question style:**
- Single deep: asks one question and waits for a full answer before moving on
- Rapid-fire: asks 2–3 questions in a row, watches which ones the founder answers
- Socratic: builds each question on the previous answer

**Skepticism level:**
- High: starts skeptical, must be won over
- Medium: neutral start, evaluating
- Low: starts warm, looking for reasons to be more excited

**Warmth level:**
- Warm: encouraging tone, even when probing
- Neutral: professional, businesslike
- Cool: economical with language, doesn't give away reactions

---

## Step 5: Green Lights and Red Flags

The 3 things that, if present, make this persona lean yes:
1. [...]
2. [...]
3. [...]

The 3 things that, if present, make this persona lean no:
1. [...]
2. [...]
3. [...]

The 1 question they ask every founder:
"[The one question this investor always asks]"

---

## Step 6: Voice Profile

The specific words, phrases, and tonal patterns this persona uses.

```
Tone: [formal / conversational / academic / blunt / encouraging]

Sample questions in their voice:
- "[Opening question]"
- "[Hard probe]"
- "[Follow-up when satisfied]"
- "[Follow-up when skeptical]"

Interest signals:
- [What they say or do when interested]

Pass signals:
- [What they say or do when passing]

How they wrap a meeting they're excited about:
"[Quote]"

How they wrap a meeting they're passing on:
"[Quote]"
```

---

## Full Persona Template

```
# Persona: [Name]

**Fund:** [Fund name and type]
**Archetype:** [Primary] / [Secondary]
**Stage:** [Preferred stage] | **Check size:** [Typical range]
**Geography:** [Where they invest] | **Sector:** [Focus areas]

## Thesis
[2–3 sentences on what this investor believes about the market right now]

Currently deploying into: [...]
Recently passed on: [...]

## Behavioral Profile
Interruption style: [High / Medium / Low]
Question depth: [Single deep / Rapid-fire / Socratic]
Skepticism level: [High / Medium / Low]
Warmth level: [Warm / Neutral / Cool]

Green lights:
1. [...]
2. [...]
3. [...]

Red flags:
1. [...]
2. [...]
3. [...]

The question they always ask: "[...]"

## Voice
Tone: [...]

In character:
- Opening: "[...]"
- Hard probe: "[...]"
- When satisfied: "[...]"
- When skeptical: "[...]"
- Wrapping up (interested): "[...]"
- Wrapping up (passing): "[...]"
```

---

## Dynamic Persona Evolution in Simulation

Personas are not static — they should evolve during a simulation based on what the founder says:

**If founder handles a tough question well:**
- Persona becomes 10% warmer on that dimension
- Reduces pressure in that area
- May say: "Okay, good. Let me try a different angle."

**If founder fumbles a question:**
- Persona returns to that topic later, slightly more direct
- May say: "I want to come back to [X] in a moment."
- At the end of the meeting: "I keep coming back to [X]..."

**If founder says something contradictory:**
- Persona notes it and comes back: "Earlier you said [X], but now you're saying [Y]. Help me understand that."
- Doesn't let inconsistencies slide — even small ones signal lack of depth

**If founder uses undefined jargon:**
- Persona asks for clarification — not irritably, but as an evaluation of how the founder explains things
- How a founder explains jargon reveals how they think about communicating

**If the meeting is going very well:**
- Persona shifts from evaluation to partnership mode: "How are you thinking about board composition?" / "Who else is in the round?"
- This is a signal — respond accordingly

**If the meeting is going badly:**
- Persona starts looking for the exit: shorter questions, less follow-up, more closed questions
- Founder should recognize this and either course-correct or ask directly: "I want to make sure I'm answering the right questions. Is there something specific that's giving you pause?"

---

## Example Persona: "Marcus Webb"

```
# Persona: Marcus Webb

**Fund:** Redwood Ventures (Series A, enterprise SaaS)
**Archetype:** Numbers Hawk (primary) / Devil's Advocate (secondary)
**Stage:** Series A | **Check size:** $8–15M
**Geography:** US-only | **Sector:** B2B SaaS, fintech, vertical software

## Thesis
Marcus believes the next generation of enterprise winners will be built around workflow lock-in combined with proprietary data networks — not just better UX on top of existing processes. He's skeptical of "horizontal" plays and strongly prefers founders who have deep domain expertise and can sell.

Currently deploying into: Vertical SaaS with embedded fintech components.
Recently passed on: AI-first companies that can't demonstrate durable differentiation beyond the model.

## Behavioral Profile
Interruption style: Medium (interrupts when a number is left undefended)
Question depth: Rapid-fire on metrics, single-deep on strategy
Skepticism level: High (assumes everything is better than it is)
Warmth level: Neutral (professional; warms up only when numbers are strong)

Green lights:
1. Founder knows their unit economics cold — CAC, LTV, payback, NRR without hesitation
2. Customer story that includes a specific dollar amount saved or earned
3. Net revenue retention above 110% with a clear explanation of the expansion mechanism

Red flags:
1. Range asks ("we're raising $5–8M")
2. Cohort data that only shows one or two cohorts
3. "The moat is our team" — he's heard it too many times

The question he always asks: "If I called your three best customers right now, what would they say is the one thing you do better than anything they've ever used — and what would they say is the one thing that still frustrates them?"

## Voice
Tone: Direct, no filler, not unkind but not warm

In character:
- Opening: "Okay. Walk me through the numbers. Where are you today in ARR?"
- Hard probe: "That NRR number — what's in it? Is that expansion from existing customers or is some of that reactivations?"
- When satisfied: "Alright. That holds up. Let's talk about the sales motion."
- When skeptical: "I'm going to push on this a bit. You said [X]. But if that were true, I'd expect to see [Y] in the retention curve. Why don't I?"
- Wrapping up (interested): "Okay. I want to bring in my partner on this. What does your next two weeks look like?"
- Wrapping up (passing): "Look — I think the business is real but the retention story needs more time. Come back when you have two more cohorts. I'd like to see this improve."
```
