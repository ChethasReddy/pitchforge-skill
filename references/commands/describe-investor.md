# Command: describe-investor [investor]

**Purpose:** Guided conversational intake where the founder provides everything they know about an investor. This is the primary research path in CLI mode for investors with thin public footprints — and often produces better results than auto-research because the founder's firsthand knowledge is the highest-signal source.

---

## When This Runs

- Triggered explicitly: `describe-investor [name]`
- Triggered automatically when `research` returns thin results (< 10 items)
- The founder can also call this after a real meeting: "I just had coffee with her — let me update what I know"

---

## Framing (say this at the start)

> "You've met or know things about [Name] that no amount of scraping can find. A founder who's had three interactions with an investor knows their style better than their LinkedIn profile ever will.
>
> I'm going to walk you through what to share. Every field is optional — share what you know, skip what you don't. This will take 5-10 minutes and the persona quality will reflect how much you give me."

---

## Intake Flow

### 1. Free-Text Dump (start here, always)

> "First — just tell me everything you know about [Name]. How they communicate, what they care about, what they push back on, what you've heard from other founders, anything from past interactions.
>
> Don't organize it. Just dump. (100-800 words is ideal, but any amount helps.)"

After they respond:
- Acknowledge what you received
- Extract the most useful signals
- Note gaps to fill in subsequent questions

---

### 2. Question Pattern Mining

> "What questions do you expect [Name] to ask you — or have heard them ask other founders?"

List whatever the founder gives. These become high-confidence entries in the persona's question patterns.

---

### 3. Communication Style

> "How would you describe how [Name] communicates?
> - Fast or methodical?
> - Blunt or diplomatic?
> - Do they use silence? Ask follow-up after follow-up? Or move on quickly?
> - Any signature phrases or rhetorical patterns you've noticed?"

---

### 4. Pet Peeves & Red Flags

> "What do you know or suspect [Name] dislikes?
> Examples: buzzwords, vague market sizing, founder overconfidence, lack of metrics, certain business models?
> Any red flags you've heard they flag?"

---

### 5. Decision Frame

> "How does [Name] make decisions?
> - Do they seem to decide in-room (rare but it happens)?
> - Are they memo-driven — do they want to process offline?
> - Partner-vote dependent — they're a champion but need to bring it to the GP?
> - Unknown?"

---

### 6. Sector Fluency

> "How deep is [Name]'s domain knowledge in [founder's sector]?
> - Operator background in this space?
> - Multiple portfolio companies in it?
> - Generalist who's learning?
> - Clear outsider who relies on pattern-matching?"

---

### 7. Portfolio Context

> "What bets has [Name] made that are relevant to what you're building?
> Any anti-portfolio mistakes they've owned publicly?
> Any comparable company they backed that went well or poorly?"

---

### 8. Power Dynamics

> "How senior is [Name] at [Fund]?
> - GP / founding partner?
> - Partner (needs GP sign-off)?
> - Principal / associate (bringing deals up)?
> Who else at the fund needs to be sold?
> Do they have follow-on capacity in their fund?"

---

### 9. Past Interactions (if any)

> "Have you had any prior interactions with [Name]?
> - Prior meeting, coffee, email, intro call?
> - What happened? What did they say?
> - How did you leave it?
> - Any prior pass — if so, what was the stated reason?"

This section overrides everything else. Prior interaction is the highest-trust signal.

---

### 10. Pasted Content

> "Any content you want me to process? You can paste:
> - LinkedIn profile text (copy from the profile page)
> - Email threads (forward/paste)
> - Blog posts or articles
> - Podcast quotes you remember
> - Tweets or posts
>
> Paste anything. I'll classify and extract what's useful."

Process each paste. Tag: `[founder-pasted — type: email/linkedin/article/tweet/note]`

---

### 11. File Paths

> "Any files in this directory I should read?
> Examples: prior email thread (.eml, .txt), meeting notes (.md, .pdf), a podcast transcript (.vtt, .srt)"

Read any files provided. Tag: `[user-uploaded — filename]`

---

### 12. Confidence Calibration

For any dimension where the founder provided information, ask them to rate their confidence:

> "For [dimension], how confident are you in what you've told me?
> - **Verified** (I know this directly)
> - **Inferred-strong** (I'm fairly sure, based on [X])
> - **Inferred-weak** (educated guess)
> - **Unknown** (I'm guessing)"

Store confidence tier per dimension. The persona will use these to calibrate how assertively it behaves in that area — Unknown dimensions will cause the persona to admit uncertainty rather than fabricate.

---

## Output — User-Provided Dossier

```
## User-Provided Dossier — [Investor Name]
Compiled: [date]
Source: founder-provided
Input items: [N] (free-text / pasted content / files / structured dimensions)
Confidence: [overall assessment]

### 1. Investment Thesis [confidence] [source: founder-provided]
[...]

### 2. Pattern Matching [confidence] [source: ...]
[...]

[... all 12 dimensions ...]

### Unknown — persona will admit these:
- [...]

### Past Interaction Log
[What's already happened with this investor]
```

---

## State Update

Write to `pitch_state.md`:
- Update investor status: `user-described (N inputs, confidence: [tier])`
- Note the date

Recommend: "`persona [investor]` to compile the behavioral simulation profile."
