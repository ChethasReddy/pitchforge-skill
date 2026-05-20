# `help` — PitchForge Command Guide

## Purpose

Show the founder what PitchForge can do and guide them to the right command for their current situation. Not a flat list — a decision-tree oriented guide that meets you where you are in the fundraise.

---

## Step 1 — Situational Router

**Ask the founder:**

```
What do you need right now?

A) I'm starting from scratch — I need to build a pitch
B) I have a pitch but I'm not sure it's good
C) I have a meeting coming up and need to prepare
D) I just had a meeting and need to debrief
E) I'm deep in a fundraise and need tactical help
F) Show me everything
```

Then route to the relevant path below.

---

## Step 2 — Paths by Situation

### Path A — Building from Scratch

You have a company but not yet a pitch. Or your pitch is so early it's basically a draft. Start at the foundation and build up.

```
Step 1 → `kickoff`
         Builds your founder profile, company snapshot, and pitch state file.
         This is the foundation everything else runs on. Don't skip it.

Step 2 → `research`
         Get the investor research protocol before you pick who to target.
         Knowing your investor landscape shapes the pitch you build.

Step 3 → `describe-investor [name/fund]`
         Before writing the pitch, understand who you're writing it for.
         Run this for 2-3 of your top target investors.

Step 4 → `pitch [template]`
         Generate your first full pitch draft in a chosen template.
         If unsure which template: run `describe-investor` first — it tells
         you which template fits that investor's mental model.

Step 5 → `audit`
         Immediately check the pitch for structural anti-patterns.
         Fix what's flagged before you practice.

Step 6 → `q-and-a`
         Build your Q&A bank while the pitch is fresh.
         You'll need this before any real meeting.

Step 7 → `simulate [persona]`
         Practice with a realistic investor persona before any real meeting.
```

**Time estimate:** 3-5 sessions to have a pitch ready for real meetings.

---

### Path B — Checking an Existing Pitch

You have something built but you're not confident it's working. The pitch may have structural issues, weak metrics, or a story that doesn't land.

```
Start here → `audit`
             Systematic anti-pattern check. Flags weak spots across all
             8 scoring dimensions. Run this first — it tells you where
             to go next.

Based on what audit surfaces:

If numbers feel weak →    `metrics`
                          Pressure-tests every metric in the pitch.
                          Surfaces vanity metrics, missing benchmarks,
                          and unsupported claims.

If the logic feels off →  `narrative`
                          Diagnoses and repairs the underlying story
                          structure. Use this when the pitch feels like
                          a feature list instead of a business case.

If one section is soft → `objections [dimension]`
                          Deep drill on a specific scoring dimension.
                          Run with: moat, traction, market, team,
                          financials, problem, solution, or narrative.

If you're targeting a    `translate [from] [to]`
different firm type →    Adapts the pitch for a different template
                          or investor archetype. Useful when you're
                          moving from seed-stage narrative investors
                          to growth-stage thesis investors.

If stories feel thin →    `stories`
                          Surfaces and sharpens the 3 core founder
                          stories: origin, customer, and vision.
```

**Rule of thumb:** Run `audit` first. Always. It tells you the right order for everything else.

---

### Path C — Meeting Coming Up

You have a specific meeting scheduled. The clock is ticking. Here's what to do and when.

```
48-72 hours out →
  `describe-investor [name/fund]`
   Build or refresh the investor dossier. Know their thesis, their
   portfolio, their red flags, their typical questions, and what
   they've passed on before.

  `enrich`
   If you have new intel — a recent article they wrote, a portfolio
   company announcement, a tweet thread — add it to the dossier.

24 hours out →
  `q-and-a`
   Generate your 25 Q&A pairs with rehearsed answers tailored to
   this investor's known interests and thesis. Run this after
   `describe-investor` so the questions are calibrated.

Night before →
  `simulate [persona]`
   Full mock meeting with a persona built for this investor type.
   Treat it like the real thing. Record your responses and review.

  `hype`
   Pre-meeting psychological warmup. Run this last — after the
   practice, after the prep. It's a focus ritual, not a prep tool.

Morning of / 30 min before →
  `hype`
   Run it again. Final send-off. Get your head right.
```

**The most common mistake:** Spending all the prep time on the deck and not enough on the person. The deck is a prop. The investor is the audience. Know them.

---

### Path D — Post-Meeting Debrief

The meeting happened. Now make it count — extract every lesson and set up the right next move.

```
Right after → `analyze`
              Decode what happened in the meeting. Bring notes,
              your impression of the signal, specific questions
              they asked, and what landed vs. what didn't.
              This is your primary debrief tool.

If they sent → `feedback [text]`
written notes  Decode written investor feedback. Investors rarely
               say what they mean in writing. This tool translates
               the subtext.

After analyze → `debrief`
                Broader session learning. Surfaces patterns across
                multiple meetings, not just this one. Use after 2+
                meetings to identify recurring objections.

Next step →    `thankyou`
               Write the post-meeting follow-up email. Calibrated
               to the actual signal from the meeting — not a
               generic "great to meet you."

End of day →   `reflect`
               Synthesize what you learned from the full session.
               Surfaces the key insight, the open wound, and what
               to work on before the next meeting.
```

**Sequence matters:** analyze → thankyou → reflect. Do them in order.

---

### Path E — Deep in a Fundraise

You're running active conversations with multiple investors. The pitch is built. Now you need tactical support on the process, the terms, and the specific situations you're navigating.

```
Check your status → `progress`
                    Where you stand across all active investor
                    conversations. Tracks signal strength, last
                    contact, next steps, and round composition.

If you have terms → `term-sheet`
                    Decode and analyze a term sheet. Explains what
                    each clause means in plain language, flags
                    unusual provisions, and helps you understand
                    the economics of what you're being offered.

If diligence starts → `dd-prep`
                      Prepares you for investor due diligence.
                      Covers what they'll ask for, in what order,
                      what to have ready, and how to manage the
                      data room without losing momentum.

If you have a        → `panel`
partner meeting        Multi-investor panel simulation. Practice
                       answering in a room where multiple people
                       are asking questions simultaneously, with
                       different and sometimes conflicting agendas.

If a specific         → `decode [question]`
question keeps           Decode an investor question's hidden
coming up               meaning. Every "how do you think about
                         competition?" has a subtext. This tool
                         translates it.
```

**At this stage, process discipline matters as much as pitch quality.** Use `progress` weekly to make sure you're moving all conversations forward, not just the ones with the most recent activity.

---

### Path F — Full Command List

All 27 commands, grouped by phase.

```
## All Commands

### Foundation
kickoff              Start here. Build your founder profile, company snapshot,
                     and pitch state. Everything else depends on this.

pitch [template]     Generate a full pitch in a chosen template. Templates:
                     narrative, thesis-driven, traction-led, market-map,
                     problem-first, founder-story. Run `describe-investor`
                     first to pick the right one.

research             Get the investor research protocol. Covers how to find,
                     qualify, and prioritize investors before you reach out.


### Refinement
audit                Systematic anti-pattern check of the current pitch.
                     Scores all 8 dimensions and flags specific weaknesses.
                     Run this before any other refinement command.

metrics              Pressure-test every metric in the pitch. Flags vanity
                     metrics, missing context, and unsupported claims. Gets
                     your numbers investor-ready.

narrative            Build or repair the underlying story logic. Diagnoses
                     structural problems: wrong opening, missing stakes,
                     circular logic, buried insight.

objections [dim]     Drill a specific scoring dimension. Dimensions: problem,
                     solution, traction, market, moat, team, financials,
                     narrative. Run until you have a crisp answer you'd be
                     confident delivering in a live meeting.

translate [f] [t]    Adapt the pitch for a different template or investor
                     archetype. Useful when moving from narrative to
                     thesis-driven, or from seed-stage to growth-stage
                     framing.

stories              Surface and sharpen the 3 core founder stories: the
                     origin story (why you), the customer story (why now),
                     and the vision story (why this matters at scale).


### Investor Intelligence
describe-investor    Build an investor dossier for a specific person or fund.
[name/fund]          Covers thesis, portfolio, red flags, typical questions,
                     and what they've passed on before. Run before every
                     first meeting.

enrich               Add new intelligence to an existing dossier. Use when
                     you find new information: a recent article, a portfolio
                     announcement, a public statement about their thesis.

persona [archetype]  Build a specific investor persona for simulation. Use
                     when you want to practice with a particular type of
                     investor (enterprise SaaS thesis, consumer-focused,
                     late-stage growth, etc.).


### Practice
simulate [persona]   Full mock investor meeting with a chosen persona.
                     Treat it like the real thing. Surfaces what lands,
                     what doesn't, and what questions you're not ready for.

panel                Multi-investor panel simulation. Practice for partner
                     meetings where multiple people ask questions with
                     different agendas simultaneously.

q-and-a              Generate 25 Q&A pairs with rehearsed answers. Calibrated
                     to the investor you're preparing for if run after
                     `describe-investor`. Builds your answer bank for the
                     live meeting.

objections [dim]     See Refinement above. Also used as a practice drill —
                     run it repeatedly until the answer is automatic.

decode [question]    Decode an investor question's hidden meaning. What does
                     "how do you think about competition?" actually mean?
                     What are they looking for? What are they worried about?


### Meeting Prep
hype                 Pre-meeting psychological warmup. Builds focus,
                     confidence, and clarity before you walk into the room.
                     Run the night before and again 30 minutes before.


### Post-Meeting
analyze              Debrief a real meeting that happened. Bring your notes
                     and impressions. Surfaces what landed, what the signal
                     was, what to fix, and what to do next.

feedback [text]      Decode written investor feedback. Translates the subtext
                     of what they actually said vs. what they meant.

thankyou             Write the post-meeting follow-up email. Calibrated to
                     the actual signal — strong interest, ambiguous, soft
                     pass, or materials requested. Not a generic template.


### Fundraise Management
progress             Status across all active investor conversations. Tracks
                     signal strength, last contact, next steps, and overall
                     round composition. Use weekly.

debrief              Broader learning from a session or series of meetings.
                     Surfaces patterns across multiple conversations —
                     recurring objections, consistent gaps, what's working.

reflect              End-of-session synthesis. Surfaces what improved, what
                     didn't, what the key insight was, and what to work on
                     next. Run at the end of every substantive session.


### Late Stage
term-sheet           Decode and analyze a term sheet. Plain-language
                     explanation of every clause, flag on unusual provisions,
                     and analysis of the economics of the offer.

dd-prep              Prepare for investor due diligence. Covers what they'll
                     ask for, in what order, how to organize the data room,
                     and how to manage the process without losing momentum.


### Meta
help                 This guide. Decision-tree oriented — meets you where
                     you are in the fundraise.
```

---

## Step 3 — Close

After routing and showing the relevant path:

```
What would you like to do? Type any command name or describe what you need and I'll point you to the right one.
```

If the founder describes a situation rather than asking for a command, match them to the right path above and suggest a specific starting command with a one-sentence rationale for why to start there.

---

## Quick Reference — When to Use What

| Situation | Start with |
|---|---|
| Never pitched before | `kickoff` |
| Pitch exists, not sure if it's good | `audit` |
| Meeting in 48+ hours | `describe-investor` |
| Meeting tonight or tomorrow | `hype` |
| Just finished a meeting | `analyze` |
| Need to follow up after a meeting | `thankyou` |
| Investor passed, not sure why | `feedback` |
| Same objection keeps coming up | `decode [question]` |
| Running 5+ active conversations | `progress` |
| Received a term sheet | `term-sheet` |
| Diligence starting | `dd-prep` |
| End of a working session | `reflect` |
| Not sure what's wrong | `audit` |

---

## Notes on Command Sequencing

Some commands depend on others having run first:

- `pitch` works better after `describe-investor` — the template choice depends on the investor
- `simulate` works better after `q-and-a` — your answers are more rehearsed
- `enrich` requires an existing dossier from `describe-investor`
- `reflect` requires a session to have happened — run it last
- `thankyou` requires a meeting to have happened — run `analyze` first if you want the email calibrated to what actually occurred
- `objections [dim]` is more useful after `audit` has identified which dimension is weakest

**The general sequence:**
foundation → refinement → investor intelligence → practice → meeting → debrief → back to refinement
