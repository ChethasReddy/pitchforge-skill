# Command: q-and-a

**Purpose:** Generate the top 25 questions an investor will ask about the current pitch, plus a rehearsed answer for each. Produces a Q&A prep document.

---

## Step 1 — Inputs

Load from state:
- Current pitch (template and score)
- Active investor list (to personalize questions by investor type)
- Active leaks (to front-load questions that target known weaknesses)

---

## Step 2 — Question Generation

Generate 25 questions calibrated to:
- The company's stage (pre-seed vs. seed vs. Series A gets different depth)
- The chosen pitch template
- The founder's known weak dimensions (from score trends)
- The top investors on the list (if specific investors are known)

Questions are organized by dimension:

```
## Q&A Prep — [Company] — [Date]
Template: [active] | Stage: [stage] | Generated for: [investor types or "general"]

### Clarity (5 questions)
1. "What does [company] do in one sentence?"
2. "Who is the customer, exactly?"
3. "What changes in their life or workflow because of you?"
4. "Explain this to me as if I know nothing about [sector]."
5. "If I met your customer on the street, how would they describe you?"

### Traction Credibility (5 questions)
6. "What are your key metrics right now?"
7. "Walk me through user/revenue retention by cohort."
8. "What does your growth look like? Show me the curve."
9. "What's your best customer story — what problem were they having before you?"
10. "What's the one metric that tells you product-market fit is real?"

### Market Insight (4 questions)
11. "Why is now the right time for this company?"
12. "What do you know about this market that most people don't?"
13. "Who's tried this before, and why did they fail?"
14. "How big is the real market — not the IDC report, the actual number you can capture?"

### Founder–Market Fit (4 questions)
15. "Why are you the right team for this?"
16. "What's your unfair advantage?"
17. "Have you ever sold to [target customer type] before?"
18. "What did you learn in your last 6 months that surprised you?"

### Defensibility (4 questions)
19. "What's the moat?"
20. "If a well-funded competitor copies this tomorrow, why do you still win?"
21. "What gets harder to replicate as you scale?"
22. "Why won't [BigCo] just build this once you prove it works?"

### Ask Discipline (3 questions)
23. "What are you raising, and why that amount?"
24. "What does this capital buy you — what milestone does it fund?"
25. "What happens if you only raise half?"
```

---

## Step 3 — Rehearsed Answers

For each question, generate a strong rehearsed answer based on the founder's current pitch content:

```
**Q25: "What happens if you only raise half?"**

Strong answer:
"We'd cut the [X] workstream and focus entirely on [core customer segment]. 
The $[Y]M case still funds us to [specific milestone — e.g., $1M ARR], which is the inflection point for our Series A.
It's not the plan, but it's a real plan."

Why this works: specific, shows you've thought about it, names the milestone
Don't say: "We'd make it work somehow" (vague), or "We'd need to close the round" (circular)
```

---

## Step 4 — Output Format

Produce the full Q&A doc as a downloadable markdown block:

```
# Q&A Prep — [Company] — [Date]

## Quick answers (for rapid-fire practice)
[List of 25 Q → one-sentence answer]

## Full rehearsed answers
[Full treatment for each Q]

## The 5 hardest questions for this company right now
[Callout of the 5 most dangerous Qs based on known weaknesses]
```

---

## Step 5 — Drill Option

> "Want to run rapid-fire on these? I'll ask all 25 — you answer in 60 seconds each. Or pick the 5 hardest and go deep."
