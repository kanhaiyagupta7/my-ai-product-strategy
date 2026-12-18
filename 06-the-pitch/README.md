# AI-powered PBM Claims Assistant

> We believe examiners should spend their time on judgment, not paperwork, so we're building a copilot that does the checking and drafting and leaves the decision to them, because rising claim volumes make the old way unsustainable.

---

## Strategy at a Glance

| Component | Module | Status | Key Artifact |
|-----------|--------|--------|-------------|
| **The Bet** | M1 | [x] | `01-the-bet/` |
| **The Moat** | M2 | [x] | `02-the-moat/` |
| **The Margin** | M3 | [x] | `03-the-margin/` |
| **The Contract** | M4 | [x] | `04-the-contract/` |
| **The Guardrails** | M5 | [x] | `05-the-guardrails/` |
| **The Pitch** | M6 | [x] | `06-the-pitch/` |

---

## The Bet (M1)

**What we're building, for whom, why now.**

- **Product:** AI-powered PBM Claims Assistant
- **AI Value Archetype:** ClaimPilot recommends and the examiner decides. The prototype shows this with the confidence score, the findings with reasons, and the Accept and Override buttons. It's not an Automator, because a person always signs off. It's not an Oracle either, because it shows its reasoning instead of handing over an answer to trust blindly.
- **Vulnerability Scores:** _(add: Moat _/5 · Data _/5 · Platform _/5)_
- **Top Risk:**
- **Confidence:** _(add: H / M / L)_
- **Prototype:** I have attached the prototype in folder
- **Kill Criteria:** Speed improves but audit errors rise. That means we're trading accuracy for speed. Examiners override heavily and say they redo the checks anyway, so the copilot adds a step. The gains come only from clean, simple claims, and complex claims (the costly ones) see no benefit.

→ Details: [`01-the-bet/`](01-the-bet/)

---

## The Moat (M2)

**Why this won't get copied in 6 months.**

- **Data Flywheel Score:**
- **Weakest Loop:** Claims reviewed by every examiner, team override counts and service-level patterns, such as which documents are most often missing.
- **Top Encroachment Threat:** **Vector:**
- **Encroachment Defense:** One examiner's override lowers confidence for the whole team, and a claim reviewed by one examiner is caught as a possible duplicate when another reviews it.…
- **Vendor Portability:** Partial. Nothing is locked in, but without an abstraction layer or an eval set, a swap would take weeks, not 48 hours, once a model is added.

→ Details: [`02-the-moat/`](02-the-moat/)

---

## The Margin (M3)

**Will this make money or bleed it?**

- **Gross Margin (current):**
- **Gross Margin (AI-adjusted):**
- **Pricing Model:**
- **Pricing Today → Tomorrow:** none. ClaimPilot is a prototype. → $200 base per user per month with 500 claims included, $0.15 per claim beyond that, add-ons on top. Effective price is about $0.31 per claim at 800 claims, well under the $2–5 per-claim peers.
- **Total AI COGS / unit:**
- **Cascading Strategy:**
- **Net Margin Shift:**
- **Break-even at:**

→ Details: [`03-the-margin/`](03-the-margin/)

---

## The Contract (M4)

**Why users will trust a probabilistic system.**

- **Reliability Target:** 93%, meaning the AI's recommendation matches a senior examiner's decision. That sits in the defensible 90–95% band.
- **Golden Dataset:** 10 rows, 3 adversarial
- **Confidence UX:** show uncertainty / tiered confidence / human-in-loop trigger
- **HITL Architecture:** Trigger: Every recommendation needs an examiner to accept or override it. Nothing is paid automatically. A claim over the examiner's escalation threshold goes to senior review.…
- **Failure Mode Coverage:** *What failure mode did your partner find that you missed?*

→ Details: [`04-the-contract/`](04-the-contract/)

---

## The Guardrails (M5)

**What breaks when this scales, and what compounds.**

- **Compounding System:** | Loop | Input | Output | Compounds? | Status | |------|-------|--------|-----------|--------| | Recursive Learning | examiner accept and override actions, each with a reason (wrong amount, document actually received, no…
- **Governance Posture:** AI recommendations (Approve, Pend, Hold, Escalate) with confidence and cited findings; duplicate and missing-document checks; draft member messages; override and feedback logging.…
- **Autonomy Boundaries:** Act on any recommendation, even at 94% confidence, human approval required. Deny a claim or reduce a benefit, never auto. Check for missing documents and duplicates, show flags and citations, auto.
- **Escalation Triggers:** Billed amount above the examiner's escalation threshold (for example $15,000) goes to senior review. Duplicate flag, including a cross-examiner match, puts the claim on Hold.…
- **Audit Cadence:** Daily, Payment math, citation existence, message-amount match, latency alerts (Engineering on-call). Daily, Acceptance and override rates (Claims team lead).…
- **Shadow AI Audit (user-side):** __ workarounds found · **Estimated hidden spend:** build candidates
- **Agent Boundaries:** Triage (Small model): Can extract fields, check documents and duplicates, score confidence and route the claim. Can't recommend payment or send messages. Approval owner: Claims team lead.
- **Regulatory Exposure:** HIPAA, because the data is protected health information.

→ Details: [`05-the-guardrails/`](05-the-guardrails/)

---

## The Pitch (M6)

**How you get this funded, shipped, and adopted.**

Horizon 1, Ship (0-4 weeks)
Initiative	Strategy Component	Why it ships now	Confidence
B1 Core hypothesis	Bet	Needs only a stakeholder decision; everything else is measured against it	H
B2 Kill criteria as thresholds	Bet	Your criteria are written; they only need numbers and owners	H
B3 Examiner and team lead interviews	Bet	Cheap and fast; tests the "redo the checks anyway" risk first	H
B4 Complete blank fields	Bet	Fields are blank today, so this is only a decision	H
T2 Reliability promise and 93% definition	Contract	The target is set but its calculation isn't defined	H
P1 AI cost per claim	Margin	Unblocks every margin item; the prototype can be instrumented now	M
C4 Accept/Override with reason code	Bet	Already in the prototype; reason codes feed the flywheel	H
G2 Enforce autonomy boundaries	Guardrails	Boundaries are already designed (no auto-deny, no auto-pay)	H
G5 Shadow AI audit	Guardrails	Small, and it needs only conversations with examiners	M
M5 Score the data flywheel	Moat	A scoring exercise, and the score field is blank	H
Horizon 2, Validate (1-3 months)
Initiative	Strategy Component	Hypothesis	Kill Criteria	Confidence
B5 Shadow pilot on historical claims	Bet	Claims are faster with no rise in audit errors	If we don't see a speed gain with flat audit errors by week 6, we stop	M
C1 Intake and field extraction	Bet	Extraction is accurate enough that examiners don't re-key fields	If we don't see 95% field accuracy on the golden set by week 6, we stop	M
C2 Recommendation engine	Bet	Recommendations match senior examiners at 93%	If we don't see 85% agreement by week 6, we stop	M
C3 Missing-document and duplicate checks	Bet	Flags catch real issues with correct citations	If we don't see 90% of flags confirmed by examiners by week 6, we stop	M
C5 Escalation rules	Bet	Thresholds route the right claims to senior review	If we don't see senior-review volume stay manageable by week 8, we stop	M
C6 Draft member messages	Bet	Drafts save time with no amount errors	If we don't see any amount mismatch in testing by week 6, we stop	M
T1 Expand golden dataset	Contract	200+ rows give a measurable accuracy figure	If we don't see 200 labeled rows by week 6, we stop	H
T3 Tiered confidence UX	Contract	Examiners understand and act on the tiers	If we don't see examiners treat low tiers differently by week 8, we stop	M
T4 Failure-mode register	Contract	Known failure modes can each be tested	If we don't see every mode with a test case by week 6, we stop	H
T5 Daily automated checks	Contract	Checks catch errors before audits do	If we don't see a payment-math error caught by week 6, we stop	M
T6 Regression eval suite	Contract	Prompt or model changes can be gated safely	If we don't see a bad change blocked in a trial by week 6, we stop	M
M1 Structured override data	Moat	Override reasons are clean enough to learn from	If we don't see 80% of overrides with usable reasons by week 6, we stop	M
M2 Safeguard team-wide confidence adjustment	Moat	Shared learning helps without one examiner skewing it	If we don't see stable confidence after one examiner's outlier overrides by week 6, we stop	M
M3 Cross-examiner duplicate detection	Moat	Cross-examiner matches catch duplicates single-claim review misses	If we don't see duplicates caught that review missed by week 8, we stop	M
P2 Gross margin and break-even	Margin	The product is profitable at planned volume	If we don't see positive AI-adjusted margin at 800 claims by week 6, we stop	M
P3 Pricing stress test	Margin	$200 plus $0.15 overage survives 10x volume and 2-3x inference cost	If we don't see margin stay positive in both cases by week 6, we stop	M
P4 Willingness to pay	Margin	Buyers will pay above $0.31 per claim	If we don't see 3 of 5 buyers accept a higher price by week 8, we stop	L
G1 HIPAA review	Guardrails	PHI handling and vendor BAAs pass review	If we don't see security sign-off by week 8, we stop	M
G3 Role-based access and approval owners	Guardrails	Every agent action has an accountable owner	If we don't see an approved access matrix by week 8, we stop	H
G4 Change governance	Guardrails	Model and prompt changes follow a controlled process	If we don't see one change go through the workflow by week 8, we stop	H
Horizon 3, Explore (3-6 months)
Initiative	Strategy Component	What must be true first	Confidence
C7 Complex-claim handling path	Bet	B5 shows the copilot helps on simple claims; complex claims are the stated kill criterion	L
M4 Service-level insights	Moat	M1 data is clean and has enough volume	L
M6 Model abstraction layer	Moat	T6 eval suite exists, since swapping without evals is unsafe	M
P5 Cascading model strategy	Margin	P1 cost data shows where a small model is accurate enough	L
G6 Other regulatory exposure	Guardrails	G1 is done and the pilot payers are known	M
G7 10x scale review	Guardrails	The pilot shows real volume and cost data	L
Unmapped (cut or rethink)

Every initiative connects to a component, so none are unmapped. The gap is on the strategy side:

Initiative	Why it's unmapped	Recommendation
None in backlog	Top Encroachment Threat and competitive position (Moat) have no initiative	Rethink as an item that names the threat (e.g. a PBM platform shipping this natively) and tests your defense
G7 (weakest link)	Maps to Guardrails, but a scale review before any pilot data is guesswork	Rethink as a checkpoint after the pilot, not a task
Mapping Disagreements
Initiative	I mapped to	You'd map to	Why
C4 Accept/Override with reason	Bet	Moat	The reason codes are the raw input to your recursive-learning loop
C5 Escalation rules	Bet	Contract	It is your human-in-the-loop trigger design
C6 Draft member messages	Bet	Contract	Its done-when is an accuracy guarantee (amount match)
T5 Daily automated checks	Contract	Guardrails	Your audit cadence is listed under Guardrails
M2 Team-wide confidence safeguard	Moat	Contract	It protects the reliability of what users see, more than it builds defensibility

(a) H2 is overloaded with 20 of 36 items, while H1 has no pricing or customer-demand evidence and H3 has nothing on platform encroachment.
(b) I'd protect C7, the complex-claim path, because your kill criteria say complex claims are where the cost is and where the copilot must prove its value.
(c) Kill G7 today, since a 10x scale review before a pilot has no data to work from.
- **Board Narrative:** **The case:**
- **Ask:** ## M1 Baseline vs. Now
- **Key Strategic Change:**

→ Details: [`06-the-pitch/`](06-the-pitch/)

