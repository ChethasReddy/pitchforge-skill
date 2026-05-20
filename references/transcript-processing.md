# Transcript Processing

## Overview
Used by the `analyze` and `debrief` commands when processing a real meeting transcript or the founder's verbal account of a meeting. Defines how to convert raw meeting recollection into structured signal.

---

## Input Modes

### Mode A: Verbatim transcript
The founder has a recording transcript or detailed notes. Process directly.
- Extract each investor question as a distinct item
- Note any non-verbal cues mentioned (pauses, interruptions, topic changes)
- Preserve exact wording — paraphrase only when clarifying ambiguity

### Mode B: Founder's recollection
The founder is narrating from memory. This is the most common mode.
- Prompt for specific questions before summarizing: "Do you remember the exact words they used?"
- Memory is filtered through the founder's experience — they often remember questions they felt good about more clearly than questions they fumbled
- When the founder says "they asked about our go-to-market" — probe: "What specifically did they say?"

### Mode C: Email / written follow-up
The investor sent follow-up questions or feedback in writing. See `feedback.md` for decoding; use this file for the structural processing.

---

## Question Extraction

For each investor question or comment reported, extract:
- **Verbatim quote** (or closest available approximation)
- **Timing in the meeting:** early / middle / late
- **Tone:** curious / skeptical / analytical / warm / neutral / adversarial
- **Type:** opening probe / follow-up / challenge / buying signal / pass signal / clarification

---

## Signal Classification

Classify each question or comment by signal type:

| Signal type | Definition | Example |
|-------------|-----------|---------|
| **Genuine curiosity** | Open-ended, exploring, no agenda | "How did you think about pricing?" |
| **Soft probe** | Testing a hypothesis without committing to it | "I imagine your CAC is still high at this stage?" |
| **Hard probe** | Directly challenging a claim | "That retention number seems high. Walk me through it." |
| **Buying signal** | Moving toward investment logic | "How are you thinking about board composition?" |
| **Pass signal** | Moving away from investment | "We'd want to see more traction before..." |
| **Social question** | Not evaluative; building rapport | "How long have you two known each other?" |
| **Delay signal** | Hedging without committing | "This is interesting — we'd need to do more work." |

---

## Meeting Arc Reconstruction

After extracting all questions, reconstruct the arc:

```
## Meeting Arc

Phase 1 — Opening (first 20% of meeting):
[Tone: warm / neutral / skeptical]
Key questions: [list]
Assessment: [what the investor was establishing]

Phase 2 — Core evaluation (middle 60%):
[Primary focus areas: which dimensions got the most attention]
Turning point (if any): [moment where energy shifted — up or down]
Key questions: [list]

Phase 3 — Closing (final 20%):
[Tone: warmer / same / cooler than opening]
Closing questions: [list]
Final signal: [what they said at the end and what it likely means]

Overall arc:
[Started: warm/neutral/skeptical] → [Peak: most engaged moment] → [Ended: warm/neutral/cold]
```

---

## Founder Response Assessment

For each major question, assess the founder's response quality:

```
**Question: "[verbatim]"**
Founder's response: [paraphrase of what was said]
Response quality: [Strong / Adequate / Weak / Miss]
What landed: [what worked in the response]
What didn't: [what was unclear, missing, or damaging]
Better answer: [how it should have been framed]
```

---

## Pattern Identification

After processing all questions, identify patterns:
- **Dimension focused on most:** which of the 6 scoring dimensions received the most questions?
- **Dimension pushed back on hardest:** where was the investor most skeptical?
- **Dimension with best responses:** where did the founder perform strongest?
- **Unanswered questions:** what concerns were raised that weren't fully resolved?

---

## Output Format

```
## Meeting Analysis — [Investor] / [Date]

### Signal summary
Overall read: [Interested / Cautiously interested / Skeptical / Likely pass]
Confidence in read: [High / Medium / Low] — [reason]

### Arc
[Arc reconstruction per above]

### Question log
[Processed question list with signal classification]

### Performance by dimension
[Score 1–10 per dimension with evidence]

### Top 3 things to fix
1. [...]
2. [...]
3. [...]

### What to do next
[Specific next step: follow-up, what to send, when, or if to move on]
```

---

## Reliability Calibration

Memory is not perfectly reliable. Apply these calibration adjustments:

- **Questions the founder felt good about:** likely remembered more accurately — these responses were probably stronger than remembered
- **Questions the founder fumbled:** likely remembered as worse than they were — the actual damage may be less than feared
- **Investor tone:** often remembered as more or less warm than it actually was — investor tone is hard to read accurately in real time, especially for founders under stress
- **What the investor said at the end:** this is usually remembered most accurately — it's the freshest memory and often the most consequential statement

When in doubt: assess the signal from the investor's behavior (follow-up pace, next step specificity) rather than from the remembered tone.
