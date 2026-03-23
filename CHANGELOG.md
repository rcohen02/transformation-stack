# KStack Changelog

## Post-Iteration 1 — 2026-03-23

### workshop-prep

- **Removed** — `/workshop-prep` skill and companion `activity-library.md` deleted from the project. Focus narrowed to strategic intelligence, customer understanding, synthesis, and activation (business case + prioritization).
- `setup`, `CLAUDE.md`, and `README.md` updated to reflect 9-skill portfolio.

---

## Iteration 1 — 2026-03-23

### Process
Ran the full skill-creator evaluation cycle: 20 test cases (2 per skill) across all 10 skills, 6 parallel evaluation agents, grading notes per skill, improvements applied, reinstalled.

---

### All Skills

- **Removed `allowed-tools` from frontmatter** — this attribute is not supported in skill files and was generating warnings across all 10 skills
- **Descriptions made "pushier"** — all descriptions now include explicit trigger contexts (specific phrases, user situations, and proactive trigger conditions) to reduce undertriggering

---

### trend-scan

- Added competitor context to Step 0 intake questions
- Added CX Disruption Potential scoring anchors (1 / 3 / 5 definitions) to prevent arbitrary scores across runs
- Added Tech Waves dimension structure (2-4 signals with same format as PESTLE)
- Added async/batch fallback to Step 2.5 mandatory check-in
- Added guidance for handling user's pre-stated focus area ("I'm mainly thinking about AI")
- Strengthened specificity mandate with a "genericity test" (would this apply to a competitor in a different sector?)
- Added trigger quality guidance to Signals on Watch (concrete triggers only — no "when this becomes mainstream")
- Clarified Section 4 tone: write for a senior leader briefing a steering committee, not for the analyst
- Added no-documents path: proceed with context, mark signals as [INFERRED FROM CONTEXT]

---

### biz-context

- Added no-documents verbal intake path with domain-by-domain question sequence
- Added competitive landscape to Step 0 intake questions
- Added 5th health rating: **Unassessed** (insufficient data — treat as potential risk, not neutral)
- Added mandatory five-row summary table at the top of Section 1 before domain detail
- Added Step 2.5: Cross-Domain Pattern Check — surfaces systemic patterns across domains before tensions
- Added specificity test to Key Tensions: "would this tension apply to any company in any industry?"
- Tightened Step 1.5 data gap check with threshold trigger and stronger check-in template
- Changed "success looks like" prompt to require specific, measurable outcomes with timeframes
- Added explicit pause instruction at Step 0 (was only at Step 1.5 before)

---

### scan-blockers

- Added Severity Rationale column to the blocker table
- Added program history question to Step 0: if running >12 months with minimal progress, ask what was tried
- Added sparse-input hypothesis framing: demonstrate analytical credibility before requesting materials
- Added file-not-found fallback for blocker-taxonomy.md (8 categories listed inline)
- Redefined leverage in Where to Start: upstream blockers that unblock multiple others, not just high severity
- Added blocker compound-system callout after Step 3 grouping
- Added program-window note: distinguish blockers solvable within the program timeline vs. outside it

---

### persona-build

- Added no-research refusal path with three explicit options (desk research / rapid interviews / provisional with all-ASSUMED tags)
- Added social jobs tension-probing instruction (don't accept the most obvious social reading)
- Added channel-behaviour vs. channel-preference distinction to Step 4
- Strengthened Step 6.5 mandatory evidence review with structured summary format (evidenced / inferred / assumed)
- Added evidence quality threshold: if >40% of claims are [ASSUMED], flag as a data quality risk
- Added motivational goal requirement to the Goals section in the persona card output format
- Strengthened Designer's Note with 3-part structure: assumption most likely to be smuggled in, emotional truth data doesn't capture, non-obvious channel implication

---

### journey-map

- Added no-persona handling path: get minimum customer description before mapping; explain why it matters
- Added file-not-found fallback for touchpoint-taxonomy.md (standard channel vocabulary listed inline)
- Added instruction to map absence of touchpoints (silence during waiting stages)
- Added emotion score examples for 1, 2, 4, 5 with calibration note (complaint/claims journeys average 1.5–2.5)
- Strengthened Step 2.5 stage check-in as a hard gate with async/batch protocol
- Added decline/unhappy path requirement: map at least the key touchpoints on the failure outcome
- Strengthened Design Provocations guidance: must challenge assumptions the team will arrive with
- Added Section 5.5: Post-Resolution Implications (relief vs. delight; advocacy vs. churn risk)
- Added backstage constraint note option: flag when customer-facing failures are caused by internal constraints

---

### service-map

- Added journey map dependency note to Step 0: ask for journey map or flag its absence
- Added known failure points handling: if none provided, mark all failure points as Inferred or Hypothesised
- Added Confidence column to Failure Point Register: Confirmed / Inferred / Hypothesised
- Added Frequency column to Handoff Risk Register
- Added provisional blueprint option to Step 0.5: offer assumed-system patterns when user can't provide systems list
- Added backstage specificity example (what a good vs. bad Layer 3 description looks like)
- Added prominence note to Systemic Design Opportunities ordering: customer impact, not ease of implementation

---

### synthesize

- Added theme overlap check before finalizing clusters: merge if two themes share >2 evidence points
- Added non-obvious requirement to theme naming: if everyone already knew it, it's not synthesis
- Added provisional theme marking for document/batch output with explicit confirmation invitation
- Added "genericity test" to tension mapping
- Added strategic leverage definitions for High / Medium / Low HMW ranking
- Added HMW falsifiability test: if any idea could answer the HMW, it's too broad
- Added minimum viable input guidance: at least two distinct evidence source types
- Added purpose-tailored output guidance (workshop brief / board paper / design team brief)
- Added time-dimension quality check for Burning Platform: assert timeframes only with basis
- Strengthened Step 1.5 mandatory theme check-in as a hard gate with document-mode protocol

---

### workshop-prep

- Made Step 0.5 objective confirmation a visible formatted statement in output (auditable in all modes)
- Added time-calibration guidance: 2hr / half-day / full-day / multi-day arc structures
- Added pre-read tone calibration: exec vs. practitioner vs. mixed audiences
- Added Section 8: Post-Session Documentation Plan (who captures what, in what format, by when)
- Added "what if one executive dials in" as a standard watch-out for in-person sessions
- Added energy management note as a required Facilitator Watch-Out item

---

### biz-case

- Strengthened "why now" requirement: must connect to competitive, growth, or regulatory urgency — not just operational trend
- Added alternative comparison requirement to Solution Hypothesis: name the most likely CFO-proposed alternative and why this approach outperforms it
- Added phased commitment option to Implementation Roadmap for high root-cause-uncertainty programs
- Improved Step 4.5 mandatory numbers check template with structured table format
- Clarified output sequence: write all seven sections first, then write executive summary and place it at top
- Added CFO standalone test to executive summary: can a CFO read only the summary and know the full ROI?
- Added regulatory risk prompt for regulated-industry contexts
- Strengthened risk register specificity guidance with generic vs. specific example

---

### prioritize

- Added weight calibration guidance: adjust defaults for growth / cost-reduction / short-horizon contexts
- Added enabling vs. delivering initiative handling: score enabling initiatives on indirect impact they unlock
- Added explicit 6-month test output: name which initiatives produce demonstrable results within the stated time constraint
- Added dependency contingency requirement for large-system programs (CRM, platform migrations)
- Added Section 6: Team Composition Check
- Added deprioritization example to Section 5 to anchor output quality
- Added mandatory scoring review check-in as explicit gate (not just a table)

---

### Infrastructure

- Created `evals/evals.json` — 20 test cases (2 per skill) for future evaluation runs
- Created `kstack-workspace/iteration-1/` — full eval outputs and grading notes from iteration 1
