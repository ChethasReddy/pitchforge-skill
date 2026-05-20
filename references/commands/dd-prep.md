# Command: dd-prep

**Purpose:** Prepare the founder for investor due diligence — the deep-dive that follows a term sheet or serious interest signal. Covers what investors check, what founders get caught on, and how to get the data room ready.

---

## When to use this command

Use `dd-prep` when:
- A founder has received a term sheet and diligence is starting
- An investor has indicated serious interest and wants to "go deeper" before committing
- A founder wants to get ahead of diligence before a likely ask
- An investor has sent a diligence checklist and the founder doesn't know where to start

The depth of this process scales with the stage. Pre-seed diligence is mostly team and thesis. Series A diligence is comprehensive. Adjust accordingly.

---

## Step 1: Stage assessment

Ask the founder:

> "Where are you in the process? Have you received a term sheet, or is this a 'we want to do diligence before committing' conversation? And what stage is this round — pre-seed, seed, or Series A?"

This affects depth:
- **Pre-seed / Angel** — diligence is light. Mostly: who are the founders, is the idea coherent, are there any legal red flags. Focus on legal cleanliness and reference prep.
- **Seed (post-term-sheet)** — moderate diligence. Metrics, early customers, cap table, IP assignments, financial model. Data room needs to be real but doesn't need to be exhaustive.
- **Series A** — full diligence. Everything in the map below. Cohort analysis, reference calls, technical review if it's a software company, customer calls. Takes 3–6 weeks. Be ready for everything.

---

## Step 2: Due diligence map

Lay out what serious investors will check, organized by category. Use this to structure the data room build and red flag inventory.

```
## Due Diligence Map

### Business diligence

Revenue and growth:
- Monthly revenue (MRR or ARR), full history, not just recent
- Month-over-month and year-over-year growth rates
- Revenue by customer (especially if top 3 customers are a high % of total)
- Any one-time or non-recurring revenue flagged separately
- Churn: gross and net revenue retention

Unit economics:
- CAC: by channel, by cohort, trending over time
- LTV: by segment if possible; assumptions should be explicit
- LTV:CAC ratio and payback period
- Gross margin: overall and by revenue type (software vs. services)
- Contribution margin if relevant

Cohort analysis:
- Revenue retention by cohort (month or quarter of acquisition)
- At least 3 cohorts preferred; 6+ is strong
- Presented visually — a cohort table is table stakes at Series A

Pipeline and sales:
- Current pipeline with stage and expected close date
- Win/loss rates
- Average sales cycle length
- Average contract value (and how it's trended)
- Logo vs. revenue churn separately if meaningful

### Legal diligence

Cap table:
- Fully diluted, including all option grants, warrants, convertible instruments
- Carta or similar preferred — spreadsheet cap tables create doubt
- No surprises: every instrument documented, every investor acknowledged

Prior financing documents:
- All SAFEs, convertible notes, and prior equity rounds
- Side letters (all of them — undisclosed side letters are a serious red flag)
- Any amendments to prior documents

IP assignment:
- Assignment agreements signed by all founders — including any who left
- Assignment agreements for all early employees and contractors who contributed to the product
- This is one of the most common diligence landmines — get ahead of it

Customer contracts:
- Signed agreements for all major customers
- Note any unusual terms: payment schedules, custom SLAs, IP ownership clauses, exclusivity
- Revenue recognition: are there any contract structures that affect how revenue is recognized?

Employment and equity:
- Offer letters for all current employees
- Equity grant documentation (option agreements, board resolutions)
- Any severance agreements or separation agreements from departed employees

### Technical diligence (software companies)

Architecture:
- System architecture overview — not a full tech spec, but a clear diagram
- Infrastructure choices and why (cloud provider, databases, key services)
- Build vs. buy decisions and rationale

Security posture:
- How customer data is handled and stored
- Any SOC 2 or compliance certifications (if applicable to the customer base)
- Known vulnerabilities or past incidents

Scalability:
- Evidence that the system can scale — not just a claim
- Bottlenecks identified and plans to address

Technical debt:
- Honest assessment of where it is and what it would take to address
- Investors know all early-stage companies have technical debt; hiding it is worse than disclosing it

### Reference checks

Customers (they will call them):
- The founder will provide 3–5 reference customers
- Investors may independently find additional customers through their network
- They are looking for: unprompted enthusiasm, specific use case evidence, renewal signals, willingness to expand

Founder references:
- Former managers, colleagues, investors, professors who know the founders
- May contact people the founder did NOT list — prepare for this
- Common questions: how do they handle pressure, do they take feedback, do they execute on what they commit to

Former employees or co-founders:
- If anyone has left the company, investors may find and contact them
- If there are difficult departures, get ahead of this — have a clear, non-defensive narrative ready
```

---

## Step 3: Red flag inventory

This is the most important step. Ask the founder directly:

> "What's in your diligence that you're nervous about? I'm going to ask about each one until we have a plan. There is no correct answer here — the goal is to surface everything before the investor finds it. If I find something surprising, an investor will too."

For each red flag the founder surfaces (or that becomes apparent from the diligence map):

```
### [Issue — name it plainly]
What it looks like to an investor: [How a skeptical investor will interpret this if they find it cold, without context]
Honest framing: [How to present this proactively — accurately, without spinning, but with the context that changes the meaning]
When to disclose: [Before they ask / During diligence / Only if asked directly]
Documentation to prepare: [What to have ready to show — resolution agreement, board minutes, explanation memo, etc.]
Severity: [Minor — unlikely to affect the deal / Moderate — requires explanation / Serious — may require resolution before close]
```

**Common red flags and how to handle them:**

| Red flag | How investors see it | How to handle it |
|---|---|---|
| Missing IP assignment from a founder or early contractor | Legal liability; potential claim on the company's core IP | Get the assignment signed before diligence starts, even if it's retroactive. A startup attorney can draft a retroactive IP assignment. |
| Departed co-founder with unvested equity or no clear separation | Cap table messiness; potential lawsuit; "why did they leave?" | Have a clear, brief narrative. If the equity situation was resolved cleanly, document it. If it wasn't, resolve it now. |
| Cap table errors or informal agreements ("I promised my friend 1%") | Unprofessionalism; potential disputes at close | Fix the cap table before diligence. Nothing informal should exist undocumented. |
| High customer concentration (top customer is >30% of revenue) | Fragility; one lost customer = material revenue hit | Disclose proactively. Have the retention story and pipeline context ready. |
| Revenue that doesn't match the pitch story | Trust issue; math that doesn't add up | Reconcile every number before diligence starts. Know your metrics cold. |
| Technical debt or architecture that won't scale | Rebuilding cost; execution risk | Quantify it and have a plan. Investors know early-stage companies have debt. A plan is reassuring; denial is not. |
| A prior lawsuit or dispute | Liability; distraction | Get legal counsel involved. Know the status of any open matters and be able to speak to them clearly. |
| Side letters or informal investor agreements | Hidden obligations; cap table surprises | All side letters must be disclosed. There is no circumstance where hiding a side letter goes well. |

---

## Step 4: Data room checklist

Build the data room before diligence starts — not reactively during it. A well-organized data room signals professionalism and speeds up the process.

```
## Data Room Checklist

### Core (must have before diligence begins)

☐ Cap table — fully diluted, on Carta or equivalent, current as of today
☐ Financial model — actuals + projections, with clearly labeled assumptions tab
☐ Metrics dashboard — MRR/ARR, month-over-month growth, retention, CAC, LTV, presented clearly
☐ Pitch deck — current version, the one used with this investor
☐ Certificate of incorporation and bylaws
☐ Prior financing documents — all SAFEs, convertible notes, equity round documents, side letters
☐ IP assignment agreements — all founders, all early employees and contractors
☐ Option plan and grant documentation — board resolutions, individual grant agreements

### Strong to have

☐ Customer contracts — top 5–10 customers, redacted if commercially sensitive
☐ Cohort analysis — visual, exportable (not just a pitch slide — underlying data)
☐ Reference customer list — 3–5 names with brief context (relationship length, use case, expansion trajectory)
☐ Technical architecture overview — one page, diagram preferred
☐ Team bios and LinkedIn profiles
☐ Key hires pipeline — if you're planning to hire with proceeds, who and why

### Stage-specific additions

For Series A:
☐ Audited or reviewed financials (if available; increasingly expected)
☐ Sales pipeline report with stage and expected close dates
☐ Customer win/loss analysis
☐ Competitive landscape analysis (your version, not just the pitch slide)

For technical companies:
☐ Security overview or SOC 2 report (if applicable)
☐ Key technical decisions log (why you made the architectural choices you did)

For regulated industries (fintech, healthcare, edtech):
☐ Licensing and compliance documentation
☐ Legal opinion on regulatory status if there's any ambiguity
```

**Data room hygiene:**
- Use a tool with document-level tracking (Notion, Docsend, Capshare, Dropbox with link tracking) — you want to know what they looked at and for how long
- Name files clearly — "Cap Table v3 Final FINAL" tells investors you don't have clean internal processes; use dates and version control
- Organize into folders that match the diligence map, not by document type
- Don't include documents you don't want the investor to see — data rooms are not a negotiation; what goes in should be what you'd share

---

## Step 5: Reference prep

Customer and peer references are high-stakes. Investors know that founders only send their best references — but they also know how to ask questions that reveal the real picture. The goal is to help the founder select and prepare the right references without scripting what they say.

Ask the founder:

> "Who are your best 3 reference customers? For each one, tell me: how long have they been a customer, what do they use the product for, have they expanded or renewed, and what question might trip them up if an investor called cold?"

For each reference customer:

```
### [Customer name / type — redacted if needed]
Relationship: [How long a customer, what they use the product for]
Strongest unprompted things they'll say: [What this customer genuinely loves — specific, not "great product"]
Potential weak spot: [A question that might reveal a gap — e.g., "They'd probably mention the onboarding was slow" or "They use a competitor for X feature"]
How to brief them: [Let them know they may be contacted; share what the investor is likely to ask; do NOT tell them what to say]
```

**Briefing references without scripting them:**

The right way to brief a reference customer:
- Tell them they may get a call from an investor
- Tell them what the investor is trying to understand (team, product quality, retention)
- Ask if there's anything they want you to clarify in advance
- Do NOT coach them on what to say — coached references come across as coached, and investors can tell

The wrong way:
- "Just tell them we're the best product you've ever used"
- "Don't mention that we had the outage in March"
- Preparing a script

**What investors ask reference customers:**

- "How long have you been using [product]? What made you choose it?"
- "What do you use it for day-to-day?"
- "What would you lose if it went away tomorrow?"
- "What's the weakest part of the product?"
- "Have you expanded your use? Why or why not?"
- "Would you recommend it to a peer?"
- "How would you describe the founding team? What's their superpower?"

**On references they find independently:**

At Series A, investors often go off-list — they search LinkedIn for your customers, ask their portfolio companies if they've heard of you, or reach out to people in their network who know your space. The founder cannot control this. The best mitigation is a broadly strong customer base and no major hidden problems.

---

## Notes for the model

- The red flag inventory in Step 3 is the most important step and the one founders most want to skip. Don't let them. A surprise in diligence kills deals; a disclosed and explained issue rarely does.
- Be concrete about what "data room ready" means. Vague advice ("get your documents together") is not useful. Work through the checklist item by item.
- Calibrate depth to the stage. A pre-seed founder building a data room for an angel should have a much lighter version of this process than a Series A company.
- Do not help the founder hide or spin red flags. The goal is honest, proactive framing — not concealment.
- If the founder reveals a legal issue (undisclosed side letter, IP dispute, cap table disagreement), direct them to a startup attorney before continuing.
