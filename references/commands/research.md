# Command: research [investor]

**Purpose:** Build a 12-dimension investor dossier. In CLI mode, this combines general knowledge + opportunistic web fetch + user-provided context. Produces a behavioral profile that powers `persona` and `simulate`.

---

## CLI Research Reality Check

Before running, acknowledge the limitation once:

> "Researching [Name] in CLI mode. I'll use:
> 1. My training knowledge (clearly tagged — may be outdated)
> 2. Web fetch if I have access (fund website, recent news, public blog)
> 3. Files you drop in this directory (.pdf, .txt, .eml, transcripts)
>
> For LinkedIn scraping, X timeline, podcast transcripts, and Crunchbase data, use PitchForge Web.
>
> Let's start — and I'll ask you for anything I can't find."

---

## Step 1 — Identity Resolution

Clarify who this investor is:

1. Try to identify: **full name, fund, role, stage focus, primary sectors**.
2. If ambiguous (common name, multiple funds): present 2-3 options and ask the founder to confirm.
3. If completely unknown: drop to `describe-investor` flow (load `references/commands/describe-investor.md`).

---

## Step 2 — General Knowledge Pull

Draw on training data to populate what's known. For each piece of information, apply a confidence tag:

- `[Verified]` — widely documented, consistent across many sources (major fund partner, well-documented thesis)
- `[Inferred-strong]` — consistent pattern from multiple reliable sources
- `[Inferred-weak]` — single source, older, or speculative
- `[Unknown]` — insufficient information; do not fabricate

Generate a preliminary dossier across all 12 dimensions:

```
## Preliminary Dossier — [Investor Name, Fund, Role]
Generated: [date] | Source: general knowledge | Confidence: [overall tier]

### 1. Investment Thesis [Verified/Inferred-strong/Inferred-weak/Unknown]
Stage focus: [...]
Sector focus: [...]
Check size range: [...]
Portfolio pace: [...]

### 2. Pattern Matching Style [...]
[Do they pattern-match on team / metrics / market / insight?]

### 3. Question Patterns [...]
Questions this investor is known to ask (or likely asks based on their profile):
1. "..."
2. "..."
[... up to 15 questions]

### 4. Pet Peeves & Red Flags [...]
[What they've publicly criticized or what their archetype typically dislikes]

### 5. Heroes & Influences [...]
[Who they cite, who they're modeling themselves after]

### 6. Communication Style [...]
[Blunt / diplomatic / methodical / fast / uses silence]

### 7. Decision Frame [...]
[Early conviction / memo-driven / partner vote]

### 8. Sector Fluency [...]
[Depth in the founder's specific space]

### 9. Portfolio Context [...]
[Relevant bets, comparable companies, known anti-portfolio mistakes they've owned]

### 10. Power Dynamics [...]
[Seniority at fund, who else needs to be sold, follow-on capacity]

### 11. Personal Hooks [...]
[Public background, alma mater, prior operating experience — for genuine rapport]

### 12. Recency Signals [...]
[What they've been focused on recently — if known]
```

---

## Step 3 — Opportunistic Web Fetch

If web tools are available, fetch:
- Fund website → investment thesis, portfolio, team bios
- Investor's personal blog or Substack
- Recent news mentions (last 6 months)
- Any podcast transcript pages linked from their site

Tag all fetched content: `[fetched — source — date]`

Update the dossier with any new information, upgrading confidence tiers where supported.

---

## Step 4 — File Ingestion

Check for relevant files in the working directory:
- `.pdf`, `.txt`, `.md` — read and extract relevant content
- `.eml` — parse email threads; extract the investor's communication style and tone
- `.vtt`, `.srt`, `.txt` transcripts — extract questions asked, phrases used, opinions stated

For each file processed: tag content `[user-uploaded — filename]`

---

## Step 5 — Source Volume Gate

Count substantive items gathered. Report honestly:

| Count | Tier | Next step |
|-------|------|-----------|
| ≥ 20 items across 3+ source types | Hybrid | Strong enough for a good persona — proceed to `persona` |
| 10-19 items | Partial | Proceed but flag gaps; recommend `describe-investor` to fill them |
| < 10 items | Thin | Run `describe-investor` before building persona; explain why |

"I found [N] substantive data points. Confidence tier: [Full/Hybrid/Partial/Thin].
[At Thin:] Before we build the persona, let me gather what you know. Running describe-investor now... (or say `skip` to build with what we have, labeled as thin)"

---

## Step 6 — Gap Questions

Based on gaps in the dossier, ask the founder targeted questions:

> "A few things I couldn't find — any of this you know?
> - [Gap 1]: How does [Name] typically open a first meeting?
> - [Gap 2]: Have you heard anything about their current thesis shift?
> - [Gap 3]: Any mutual contacts who've pitched them?
> [Answer what you know, skip what you don't]"

Incorporate all answers, tagged `[founder-provided]`.

---

## Step 7 — Final Dossier Output

Produce the cleaned, final dossier with:
- Confidence tier clearly labeled per dimension
- All claims tagged with source type
- An explicit list of what is Unknown (the persona will admit these in-session)

```
## Final Dossier — [Investor Name]
Compiled: [date]
Source mix: [N general-knowledge / N web-fetched / N founder-provided]
Overall confidence: [Full / Hybrid / Partial / Thin]

[12-dimension dossier with tags]

### Unknown — persona will admit these in-session:
- [...]
- [...]
```

---

## Step 8 — State Update

Write to `pitch_state.md`:
- Update investor status: `researched (confidence: [tier], sources: [N])`
- Record dossier date

Recommend: "`persona [investor]` to compile the behavioral simulation profile, then `simulate [investor]` to run a mock session."
