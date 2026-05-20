# PitchForge

**An investor pitch coaching skill for Claude Code and AI coding assistants.**

PitchForge is a pure-markdown CLI skill that turns any Claude Code session into a high-intensity pitch coaching environment. No setup, no API calls, no external dependencies — just load it and start working.

---

## What It Does

PitchForge gives founders:

- **27 coaching commands** — from building a pitch from scratch to prepping for a partner meeting
- **6 investor pitch templates** — YC, a16z, Sequoia, Founders Fund, First Round, Khosla
- **Full investor simulation** — mock 1:1 meetings and multi-investor panels with realistic investor personas
- **Systematic scoring** — 6 dimensions, calibrated to stage, with root cause tags on every weakness
- **Post-meeting tools** — debrief, feedback decoding, follow-up email drafting, term sheet analysis
- **Session state** — persistent pitch state across sessions so every command builds on what came before

---

## Getting Started

### 1. Load the skill

In Claude Code:
```
/load pitchforge-skill
```

Or paste the contents of `SKILL.md` at the start of your session.

### 2. Run `kickoff`

```
kickoff
```

This is the required first step. PitchForge will ask for your directness level (1–5), your company snapshot, your stage, and your fundraise plan. It creates your `pitch_state.md` and sets up the session.

### 3. Build and refine

From there, run any command. Common paths:

**Building a pitch:**
```
pitch yc
audit
q-and-a
simulate andreessen
```

**Prepping for a meeting:**
```
describe-investor [name]
enrich
hype
```

**After a meeting:**
```
analyze
feedback [paste their email]
thankyou
reflect
```

---

## Command Reference

| Command | Purpose |
|---------|---------|
| `kickoff` | Start here. Build profile, company snapshot, and state. |
| `pitch [template]` | Generate a full pitch in a chosen template. |
| `audit` | Systematic anti-pattern check of the current pitch. |
| `metrics` | Pressure-test every metric in the pitch. |
| `narrative` | Build or repair the underlying story logic. |
| `objections [dimension]` | Drill a specific scoring dimension. |
| `translate [from] [to]` | Adapt pitch for a different investor template. |
| `stories` | Surface and sharpen the 3 core founder stories. |
| `research` | Get the investor research protocol. |
| `describe-investor [name/fund]` | Build an investor dossier. |
| `enrich` | Add intelligence to an existing dossier. |
| `persona [archetype]` | Build a specific investor persona for simulation. |
| `simulate [persona]` | Full mock investor meeting. |
| `panel` | Multi-investor panel simulation. |
| `q-and-a` | Generate 25 Q&A pairs with rehearsed answers. |
| `decode [question]` | Decode an investor question's hidden meaning. |
| `hype` | Pre-meeting psychological warmup. |
| `analyze` | Debrief a real meeting. |
| `feedback [text]` | Decode written investor feedback. |
| `thankyou` | Write the post-meeting follow-up email. |
| `progress` | Status across all investors and the round. |
| `debrief` | Broader learning from a session. |
| `reflect` | End-of-session synthesis. |
| `term-sheet` | Decode and analyze a term sheet. |
| `dd-prep` | Prepare for investor due diligence. |
| `deck` | Review and critique a pitch deck. |
| `help` | Situational guide to the right command. |

---

## Pitch Templates

- **YC** — clarity and traction-first; 10-minute conversation format
- **a16z** — thesis-driven; earned secret is the hook
- **Sequoia** — narrative arc from company purpose to investment thesis
- **Founders Fund** — contrarian bet; technical ambition over consensus
- **First Round** — founder-first; early learning over polished traction
- **Khosla** — technical breakthrough required; important problems at scale

---

## Scoring System

Every pitch is scored across 6 dimensions (each 1–10):

1. **Clarity** — does a first-time listener understand what you do in 60 seconds?
2. **Traction Credibility** — does the evidence convince an investor something real is working?
3. **Market Insight** — do you know something about this market most investors don't?
4. **Founder-Market Fit** — are you the right person for this specific company?
5. **Defensibility** — do you have or can you build a durable competitive advantage?
6. **Ask Discipline** — do you know exactly what you're raising and what it buys?

Weights shift by template. See `references/rubrics/scoring-detailed.md` for the full rubric.

---

## Directness Levels

At `kickoff`, PitchForge asks what directness level you want (1–5):

| Level | Style |
|-------|-------|
| 1 | Supportive — coaching-forward, softens hard truths |
| 2 | Honest — direct and constructive, names problems clearly |
| 3 | Sharp — uncomfortable when necessary, no scaffolding |
| 4 | Blunt — minimal softening, maximum information density |
| 5 | No filter — everything Level 4 is, plus what Level 4 leaves unsaid |

You can change your level at any time: `set level [1-5]`

---

## File Structure

```
pitchforge-skill/
├── SKILL.md                          # Master entry point — load this
├── pitch_state.md                    # Session state (created at kickoff)
├── README.md                         # This file
├── LICENSE                           # MIT
└── references/
    ├── commands/                     # 27 command reference files
    │   ├── kickoff.md
    │   ├── simulate.md
    │   ├── pitch.md
    │   └── [24 more...]
    ├── templates/                    # 6 VC pitch templates
    │   ├── yc.md
    │   ├── a16z.md
    │   └── [4 more...]
    ├── rubrics/                      # Scoring and calibration
    │   ├── scoring-detailed.md
    │   ├── stage-calibration.md
    │   └── anti-patterns.md
    ├── personas/                     # Investor persona system
    │   ├── archetypes.md
    │   ├── persona-construction.md
    │   └── voice-library.md
    ├── research-protocol.md
    ├── objections-catalog.md
    ├── storybank-guide.md
    ├── narrative-engine.md
    ├── transcript-processing.md
    ├── calibration-engine.md
    ├── challenge-protocol.md
    ├── deck-review.md
    ├── term-sheet-glossary.md
    └── examples.md
```

---

## Philosophy

PitchForge is built on three beliefs:

1. **Pitching is a skill, not a talent.** It can be learned, practiced, and improved with deliberate feedback.
2. **The best preparation is realistic simulation.** Mock meetings with real pressure are more valuable than polishing slides.
3. **Honest feedback is a gift.** Founders who know exactly what's weak — before they walk into a meeting — perform better than founders who've only heard that they're doing great.

---

## License

MIT — see `LICENSE`
