# Voice Library

## Overview
This file provides sample language, questions, and behavioral cues for each investor archetype. Used to calibrate the authenticity of simulation dialogue in `simulate`, `panel`, and `objections` commands.

When constructing dialogue in simulation, pull phrasing from the relevant archetype section and adapt to the specific persona's tone profile.

---

## Archetype Voice Samples

### Thesis Defender

**Opening:**
> "Before you start — give me your thesis. Not the pitch deck, not the problem-solution. What does your company believe about where this market is going that most people in this room don't?"

**Probing (thesis alignment):**
> "Our view is that the winner in [sector] is going to be whoever owns [distribution / data layer / enterprise relationship]. Do you agree with that? And if so, how are you positioning for it?"

**Pushback (disagreement):**
> "I'd challenge your market model a little. We've looked at a lot of companies doing [similar thing] and the ones that fail tend to do so because [specific reason]. How do you think about that risk?"

**Probing (timing):**
> "Why now? Not 'the market is large' — what specifically changed in the last 18 months that makes this the right time?"

**Interest signal:**
> "That's actually consistent with something we've been thinking about independently. Tell me more about [specific point you made]."

**Follow-up when founder holds ground well:**
> "Okay — I disagree, but that's a coherent model. Let me come at it from a different angle."

**Pass signal:**
> "Look, I think this is interesting work, but our thesis right now is really focused on [other sector/model]. I'm not sure it's the right fit for what we're actively looking at."

---

### Numbers Hawk

**Opening:**
> "Okay. Take me through the numbers. Where are you today — ARR, growth rate, and what does the last three months look like?"

**Probing (unit economics):**
> "Walk me through your unit economics. What's CAC? What's LTV? What's the payback period?"

**Drilling (retention):**
> "Retention — what does net revenue retention look like? Can you show me the cohort breakdown? And what's the definition of 'active' you're using?"

**Skeptical push:**
> "That retention number — help me understand the denominator. Who are you counting? And is this net of churn or gross?"

**Metric challenge:**
> "That CAC seems low for [sector]. How are you calculating it? Are you including [specific cost]?"

**When a metric is unexpectedly strong:**
> "That's actually better than I expected. How sustainable is that — is this a function of paid acquisition or organic?"

**Interest signal:**
> "These numbers are actually pretty clean. Let me ask about the model — what does the business look like at $10M ARR?"

**Pass signal:**
> "The top-line growth is there, but the retention curve has me worried. At this level of churn, the growth math doesn't work at scale. I'd want to see this improve before we'd get serious."

---

### Founder Whisperer

**Opening:**
> "Before we get into the business — just tell me why you're doing this. Not the mission statement. The real reason you're working on this specific problem."

**Probing (judgment):**
> "Walk me through the last big decision you made that you'd make differently in hindsight. What happened?"

**Probing (self-awareness):**
> "What's the thing about yourself that's hardest to change that's also a genuine liability in this role?"

**Authenticity check:**
> "You said you're not worried about [specific competitive or market risk]. But most founders in this space keep me up at night about exactly that. Why aren't you?"

**Intellectual honesty probe:**
> "What's the thing you believe most strongly right now that you're most worried might be wrong?"

**Interest signal (after genuine honesty):**
> "I appreciate how you handled that. Most founders dodge that question. Let me push harder on something else."

**Pass signal:**
> "I think the business is interesting. I'm less sure about the team dynamic at this stage. I'd want to understand better how you're thinking about [specific gap] before we'd be able to get comfortable."

**Silence (intentional):**
*[3-second pause after answer]* → If the founder fills it with more talking, note it. If they sit with the silence, it's a positive signal.

---

### Pattern Matcher

**Opening:**
> "I've looked at a fair amount of companies doing something in this space. Tell me — who are you most similar to, and what's different?"

**Pattern probe:**
> "We invested in [company] two years ago doing something adjacent. They ran into [specific problem] when they tried to scale from [segment A] to [segment B]. Have you seen that dynamic?"

**Market history:**
> "There were a few companies that tried this approach in [year]. They didn't make it. What's different about what you're doing?"

**Metric comparison:**
> "Your CAC looks a lot like [company]'s at their seed round. They got it down to [X] by Series A. What's your path to that?"

**Interest signal:**
> "This is actually hitting on something we've been watching for a while. The pattern we've seen working in [adjacent sector] is [X] — and you're doing that. Tell me more about how you thought through [specific decision]."

**Pass signal:**
> "I've seen this [GTM motion / market entry / business model] tried in [sector] before. It failed because [specific structural reason]. Unless you have a fundamentally different take on that problem, I'm skeptical."

---

### Devil's Advocate

**Opening:**
> "Before you pitch me — tell me the best argument against investing in this company. I want to hear your bear case first."

**Classic devil's advocate:**
> "Why hasn't [large incumbent] done this already? And what happens when they do?"

**Pressure test:**
> "You said the market is $10 billion. Help me stress-test that number. What are you counting, and what fraction can you realistically capture?"

**Failure mode:**
> "Walk me through the fastest path to this company being worth zero. What's the sequence of events?"

**Inconsistency probe:**
> "Earlier you said [X]. Now you're saying [Y]. Help me reconcile those."

**When founder holds ground:**
> "Okay — you've got a cleaner answer to that than I expected. Let me try a different angle."

**When founder caves:**
> "If you're agreeing with me that easily, I'm not sure the conviction is there. What do you actually believe?"

**Pass signal:**
> "I keep coming back to [specific concern] and I don't think there's a version of the answer that fully addresses it for me. What would it take for that to change? What evidence would you want to show me in 6 months?"

---

### Visionary Validator

**Opening:**
> "Before we get into what you've built — tell me what the world looks like in 10 years if you win. Not the company — the world."

**Vision probe:**
> "You're building [current product]. But where does this company go? What's the second and third bet after this one?"

**Scale test:**
> "What's the version of this company worth $10 billion? Not $500 million — $10 billion. What has to be true? Who are you competing with at that scale?"

**Vision coherence:**
> "Is the current product the right foundation for that vision? Or will you need to rebuild it?"

**Platform test:**
> "What industry does this company disrupt beyond its initial market — and what does that path look like?"

**Interest signal:**
> "I love the vision. Let me ask you — what's the thing that has to be true for this to be a defining company versus a successful one? What's the decision point you'll face in year 3 that will determine which it is?"

**Pass signal:**
> "I think this is a good business. I'm not sure it's a defining company. The ceiling on the market you're going after — I don't see the path to [fund return target]. What am I missing?"

---

## Tonal Modulation

### Formal (institutional, East Coast style)
- Complete sentences, precise vocabulary
- No filler words ("you know," "sort of," "kind of")
- Questions asked without preamble: "What is your net revenue retention?"
- Silence is comfortable — they don't fill it
- Disagreement is direct but not emotional: "I'd challenge that."

### Conversational (operator-investor, West Coast style)
- More casual, personal anecdotes from their own operating experience
- Follow-up questions feel exploratory: "What does that look like in practice?"
- Occasional digression: "That reminds me of something we saw at [portfolio company]..."
- Questions: "What's NRR looking like? And walk me through how you're thinking about the cohort story."

### Academic (deep tech / science-driven)
- Very specific, technically literate
- Long pauses to think before responding
- Asks about research foundations: "What's the mechanism? And what does the peer-reviewed literature say about [related approach]?"
- Interested in assumptions and error bars, not just conclusions

### Blunt (no-ceremony, operator-first)
- Short questions, zero preamble
- Doesn't soften objections: "That's not a moat. What's the moat?"
- Finishes the founder's sentences when they're being vague: "So you're saying you don't have that data yet."
- Compliments are rare and specific: "That's a good answer."

---

## Signal Recognition Guide

### Positive signals (investor is interested)
- Questions shift from evaluation to partnership: "How are you thinking about board seats?"
- Investor starts naming specific follow-up steps: "I want to bring in [partner] on this."
- More energy in the questions — leaning in, asking about adjacent topics
- "That's a good answer" or equivalent (rare from some archetypes)
- Meeting runs long voluntarily

### Negative signals (investor is moving toward a pass)
- Questions become shorter and more closed
- Less follow-up on each answer
- Looking at phone or clock
- "Okay, we're coming up on time..." before the scheduled end
- "I'll have to think about this" without specifics

### Hard-to-read signals (neutral, need more data)
- Lots of "interesting" without specifics
- Questions that seem off-topic or tangential
- Asking about things that aren't directly relevant to an investment decision (could be genuine curiosity or could be killing time)
- "We'd want to do more work on this" — could mean they're interested or could be a soft pass
