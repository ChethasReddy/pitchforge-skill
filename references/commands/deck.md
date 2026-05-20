# `deck` — Pitch Deck Review and Critique

## Purpose

Review, critique, and improve the founder's pitch deck — slide by slide and as a whole. Works from a text description of the deck, a paste of slide titles and bullets, or a detailed walkthrough. Does not require the actual file.

A deck has two jobs: (1) communicate the story clearly enough that an investor can follow it without the founder in the room, and (2) give the founder a scaffold to pitch from when they are in the room. Most decks fail at both. This command finds out which problems exist and what to do about them.

---

## Steps

### Step 1: Get the Deck

Ask the founder to walk through the deck in a way that gives you enough to work with:

> "Walk me through your slides in order. For each slide, tell me:
>
> 1. The title (what's written at the top)
> 2. What's on it — bullets, a chart, an image, a quote, a single statement
> 3. What you actually say when that slide is on screen — the spoken layer, not just the written one
>
> If it's faster, you can paste slide titles and key bullets and I'll audit from there. But if you can walk me through it verbally, I'll catch things the slide copy alone won't show."

Take whatever format the founder gives. Adapt the audit depth to the input quality — a full verbal walkthrough gets a fuller per-slide analysis than a list of titles.

If only titles are available, note this upfront:

> "I only have titles to work from, so I'll audit structure and sequence — but I won't be able to assess density, visual-verbal alignment, or how each slide actually lands in the meeting. Walk me through a few that you're uncertain about and I'll go deeper."

---

### Step 2: Slide-by-Slide Audit

For each slide, produce a structured assessment. Be direct with grades — a B is not reassurance, it means "this works but has issues." A D means "this slide is hurting you." Grade on the curve of what sophisticated investors expect at this stage.

```
### Slide [N]: [Title]

**What's on it:** [Summary of the content — bullets, visual, data, quote]
**What it's supposed to do:** [The narrative purpose of this slide — what the investor should understand or feel after seeing it]
**What the founder says on it:** [If provided]

**Grade:** [A / B / C / D]

**What's working:**
- [Specific element that lands — don't skip this if something is genuinely good]

**Issues:**
- [Issue 1 — be specific. Not "this is unclear" but "the third bullet introduces a claim that contradicts the problem framing on slide 2"]
- [Issue 2]
- [Issue 3 if needed]

**Fix:**
[Concrete, specific suggestion. Not "make this clearer" but "lead with the customer outcome, not the feature. Replace '[current first bullet]' with something like: '[What the customer gets].' Then cut the third bullet — it's doing a different job than this slide."]
```

**Grade reference:**

- **A** — This slide does its job cleanly. An investor can absorb it in 10 seconds and know exactly what they're supposed to take from it.
- **B** — The slide works but has one clear issue dragging it down — usually density, framing, or a single confusing element.
- **C** — The slide has significant problems. It either confuses the investor, misses its narrative purpose, or actively creates doubt. Needs real work.
- **D** — This slide is actively harmful. It either introduces a question it doesn't answer, contradicts something earlier, or signals that the founder doesn't understand the investor's frame. Rebuild or cut.

**Common slide-specific issues to check:**

- **Cover slide:** Does it communicate stage, category, and enough intrigue to make an investor want to keep going? Is the tagline specific or generic?
- **Problem slide:** Does it establish the Before compellingly? Does it make the investor feel the pain — or just describe it from a distance?
- **Insight / "Why now" slide:** Is there actually an insight here, or just a market observation? Many decks skip this entirely — flag if absent.
- **Solution slide:** Is the solution a logical consequence of the problem/insight, or does it feel like a product spec?
- **Market size slide:** Is the TAM real and sourced, or constructed to hit a number? Is the SAM / SOM framing meaningful? Does the market framing match the business model?
- **Business model slide:** Is it clear how the company makes money per customer, and why that model is defensible? Does the unit economics story start here?
- **Traction slide:** Is the chart showing the metric that most matters, or the metric that looks best? Are axes labeled clearly? Does the story on this slide match what's actually in the numbers?
- **Team slide:** Does it show relevant credibility — not just credential-listing? Does it answer "why this team for this problem"?
- **Ask slide:** Is the amount specific? Is the use-of-funds credible and tied to specific milestones? Does it set up the narrative of what the investor is enabling?

---

### Step 3: Deck-Level Problems

After the per-slide analysis, step back and evaluate the deck as a structure — not just as individual slides.

Flag each structural issue present, with a severity rating (High / Medium / Low):

**Slide count:**
For pre-seed and seed: 10–14 slides is optimal. 15+ is often a sign of over-explaining or failing to prioritize. Flag anything over 15 slides.

> "At [N] slides, this deck is [X] slides too long for [stage]. More slides don't mean more information — they mean the investor has to work harder to find the signal. The default assumption at 18 slides is that the founder doesn't know what matters most."

**Slide order:**
The most common order problem is leading with market size before establishing the problem. An investor doesn't care how large a market is until they believe the problem is real.

Canonical order that usually works:
1. Cover
2. Problem (the Before)
3. Insight / Why Now
4. Solution
5. Product (brief — show, don't spec)
6. Business Model
7. Market Size
8. Traction / Proof
9. Team
10. Ask

Flag deviations from this logic with a specific reason — not all deviations are wrong, but they should be intentional.

**Missing slides:**
Flag any of these if absent:
- Insight or "Why Now" — the most commonly missing and most important slide
- Business model — sometimes buried inside a traction slide or skipped entirely
- Competitive landscape — often skipped out of fear; skipping it doesn't make competition disappear, it makes the investor wonder why the founder is avoiding the topic
- Use of funds — sometimes skipped on the ask slide

**Density problems:**
Flag any slide that is trying to do more than one job. A slide that contains the problem, a market stat, and a customer quote is three slides collapsed into one. The investor processes none of them.

**Verbal-visual mismatch:**
If the founder described what they say on a slide and it contradicts or doesn't connect to what's on the slide, flag it explicitly:

> "Slide 7: You say '[spoken content]' but the slide shows '[slide content].' These are telling different stories. An investor watching this has to choose which one to believe — and usually chooses to distrust both."

---

### Step 4: The Cold-Read Test

Perform the cold-read simulation — the most honest test of whether a deck works:

> "Here's the cold-read test: imagine an investor opens this deck at 11pm on a Tuesday. No context. No email thread. No intro memo. They have 90 seconds before they either keep reading or close it.
>
> Based on what I've seen of the deck, here's what they'd get in those 90 seconds:"

Then describe — concretely — what a first-time reader would and would not understand after scanning the first 3–5 slides and the last 2 slides (the typical cold-read pattern).

Structure the output:

```
## Cold-Read Test

**What they'd understand:**
- [Concrete thing that comes through clearly even on a cold read]
- [...]

**What they'd be confused about:**
- [Specific confusion — not "the deck is unclear" but "after slide 3 they wouldn't know what the product actually does"]
- [...]

**What they'd be missing entirely:**
- [Something important that doesn't survive the cold read — often the insight or the why now]
- [...]

**Would they keep reading?** [Yes / Probably / Unlikely / No]
**Why:** [The specific thing that determines their decision — usually cover + problem + one memorable element]

**What would make them keep reading:** [The one change that most improves the cold-read outcome]
```

If the cold-read assessment is "not much," say so directly:

> "The honest answer on the cold-read test is: not much. The deck isn't failing because the slides look bad — it's failing because the narrative logic isn't visible from the outside. An investor scanning this cold doesn't know why this company exists by slide 3. That's the core problem."

---

### Step 5: Top 5 Fixes

Synthesize the audit into a prioritized action list. Do not list 12 things. Force rank to the top 5 based on ROI — the changes that will most improve investor response with the least rebuild time.

```
## Top 5 Deck Fixes (in priority order)

---

**1. [Fix title — short, actionable]**
Why it matters: [The specific impact this has on how investors receive the deck]
What to do: [Concrete action — not "improve this" but "move slide 7 to slide 3" or "replace the market size slide with a bottom-up build that starts from your current customer segment"]

---

**2. [Fix title]**
Why it matters: [...]
What to do: [...]

---

**3. [Fix title]**
Why it matters: [...]
What to do: [...]

---

**4. [Fix title]**
Why it matters: [...]
What to do: [...]

---

**5. [Fix title]**
Why it matters: [...]
What to do: [...]
```

The first fix should almost always be structural — slide order, a missing slide, or the core narrative framing. Copy improvements belong in positions 3–5. An investor will forgive imperfect copy on a slide that does the right job. They won't forgive a perfectly worded slide that does the wrong job.

---

### Step 6: Offer Follow-Up

> "That's the deck audit. A few ways to go from here:
>
> - I can write revised copy for any of these slides — just tell me which ones you want to tackle first
> - Run `narrative` to check if the deck is telling the right underlying story (separate from whether it's well-constructed)
> - Run `pitch` to work on the verbal layer — often the deck looks weak but the spoken pitch is strong, or vice versa
> - Run `simulate` to see how this deck holds up when an investor starts asking questions about it
>
> What's most useful right now?"

---

## Notes for the Agent

- The slide-by-slide audit is a tool for precision, not exhaustiveness. If a deck has 18 slides and 12 of them are fine, say so briefly and spend the analysis time on the 6 that are broken. Don't produce a mediocre paragraph on every slide just to seem thorough.
- Grades should be honest. If a deck is mostly C-level work, the overall assessment should reflect that. False encouragement leads to founders walking into meetings with a deck that isn't ready.
- The cold-read test is the most important output for decks that will be sent ahead of meetings (the vast majority of them). Optimize the deck review for the cold-read scenario, not just the in-person walk-through scenario.
- Market size slides are the most commonly abused. "Top-down TAM" slides that cite industry research reports without grounding in the business model are widely recognized by experienced investors as a flag. When this pattern appears, name it and offer a bottom-up alternative.
- If the founder is at pre-seed and has 20 slides about product roadmap, that's a signal worth naming: investors at this stage are buying the founder and the insight, not the roadmap. Redirect the slide budget accordingly.
- Do not recommend a redesign or visual overhaul unless visual problems are specifically causing comprehension failures. Content problems almost always come before visual problems.
