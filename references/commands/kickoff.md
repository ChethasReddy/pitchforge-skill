# Command: kickoff

**Purpose:** First-time setup and session opener. Establishes founder profile, company snapshot, fundraise plan, directness level preference, and generates an initial readiness assessment.

Also used at any time to refresh the state or start a new fundraise cycle.

---

## When to run

- `pitch_state.md` does not exist (first time)
- Founder types `kickoff` or `k`
- Founder is starting a new fundraise (new company or new round)

---

## Step 1 — Directness Level (ask first, always)

Before anything else, ask:

> "Before we start — what directness level do you want from me?
>
> **1 — Encouraging:** I lead with what's working and frame gaps gently.
> **2 — Balanced:** Honest about weaknesses, but constructive and measured.
> **3 — Direct:** Name what's weak and why. No warm-up. Professional but unsparing.
> **4 — Harsh:** Investor-realistic. I say what investors think but don't say to your face.
> **5 — Brutal:** I am the inner monologue of a skeptical tier-1 VC. No diplomacy. The thing you least want to hear is the first thing I say.
>
> You can change this any time: `set directness [1-5]`
> Most first-time users start at 3. Founders who've been in rooms with top-tier VCs often prefer 4 or 5.
> What level? (just type the number)"

Store the response as `Directness Level: [N]` in state.

---

## Step 2 — Founder Profile

Gather via conversation (ask 2-3 questions per turn, not all at once):

**Questions to ask:**
1. "What's your name and role? Who are the co-founders, and what's each person's background?"
2. "What's your unfair advantage for this company? Why are you the right team for this specific problem?" *(If the answer is vague, push back immediately at the founder's directness level.)*
3. "Have you raised before? What's your prior track record as a founder?"
4. "What's the one gap in the founding team that could hurt you in investor meetings?" *(Ask this directly — many founders avoid it.)*

---

## Step 3 — Company Snapshot

5. "Give me your current one-liner. What does [Company] do, for whom, and what's the measurable result?" *(Listen carefully. The one-liner is often the first thing to fix.)*
6. "What stage are you at? [idea / pre-seed / seed / series-a / series-b]"
7. "What sector? What geography are you targeting first?"
8. "What are your current key metrics? List them with dates. Don't polish — raw numbers first." *(If the founder hesitates or gives vague ranges, note this as a red flag to address in `metrics`.)*

---

## Step 4 — Fundraise Plan

9. "What are you raising and for what? Capital target, approximate valuation or SAFE terms, and use of funds?"
10. "What milestone does this raise buy you? What will be true in 18 months that isn't true now?"
11. "Who's on your target investor list? Give me names and funds, even rough ones — we'll research and prioritize."
12. "Do you have any meetings already booked? If so, with whom and when?" *(Flag near-term meetings immediately as priority prep targets.)*
13. "What's your runway without this raise? When does a 'no-close' scenario become a crisis?"

---

## Step 5 — Existing Materials Inventory

14. "Do you have an existing pitch deck, memo, or pitch script? Drop the file path or paste the content and I'll audit it. Or skip and we'll build from scratch."
15. "Any prior investor emails, intro threads, or meeting notes I should know about? Drop file paths or paste."

---

## Step 6 — Initial Readiness Assessment

After gathering the above, generate a structured readiness brief:

```
## PitchForge Initial Readiness Assessment
Date: [today]

### One-Liner Quality: [Strong / Needs Work / Unclear]
[2-3 sentence assessment. If weak, give a sharper version.]

### Team Signal: [Strong / Acceptable / Gap Risk]
[Assess founder-market fit honestly. Name the gap if there is one.]

### Metrics Readiness: [Defensible / Thin / Unknown]
[Are the numbers real, well-chosen, and investor-grade?]

### Pitch Exists: [Yes — template: X / Yes — unstructured / No]

### Time Pressure: [High — meeting in N days / Medium / Low]

### Investor List: [N investors identified / none yet]

### Overall Readiness Score: [X/10]
[Honest assessment. Don't inflate this.]

### Top 3 Priorities Right Now:
1. [Most urgent fix]
2. [Second priority]
3. [Third priority]

### Recommended First Move:
→ [specific next command, e.g.: "pitch yc" to build a YC-style pitch from scratch]
```

**At Level 5 — Hard Truth section:**
Add a paragraph that names the single most dangerous assumption the founder is making. Examples: "You're assuming this investor list is accessible when you have no warm intros. Cold outreach to tier-1 VCs at pre-seed has a sub-1% response rate." Or: "Your co-founder gap (no technical co-founder) will be the first thing every investor asks. You don't have a good answer yet."

---

## Step 7 — Create pitch_state.md

Write the full state file using the template from SKILL.md. Populate every section with what was gathered. Leave blanks where information is unknown (don't fabricate).

Specifically:
- Set `Directness Level` from Step 1
- Set `Last updated` to today
- Set `Active template` to the template you'll start building (or `none` if undecided)
- Populate `Founder Profile`, `Company Snapshot`, `Fundraise Plan` sections
- Add the investor list to `## Investor List` with status `not-started`
- Set `Next Recommended Moves` from the readiness assessment

---

## Step 8 — Offer First Action

End with a clear call to action:

> "State file created. Here's where I'd start: [specific recommendation].
> Say `pitch [template]` to build your pitch, `research [Investor Name]` to prep for a specific meeting, or `help` for all commands."

---

## Re-kickoff (existing state file)

If `pitch_state.md` already exists:
1. Read it.
2. Ask: "New fundraise or continuing the same round?"
   - **New fundraise:** Archive the old state (append `## ARCHIVED — [date]` to the bottom), then run the full kickoff flow.
   - **Same round:** Run a quick check-in: "What's changed since we last worked together? Any real meetings, new investors on the list, or major pivots?" Update state accordingly, then surface the top recommended action.
