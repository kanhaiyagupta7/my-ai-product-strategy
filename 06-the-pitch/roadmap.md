# Three-Horizon Roadmap & Board Pitch

## Roadmap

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

## Board Pitch

This pitch only uses what's in your strategy. Where the strategy is blank, the pitch says so instead of filling it in. This audience will spot invented numbers immediately.

markdown
**Thesis (1 sentence):**
ClaimPilot gives PBM claims examiners a recommended decision with cited reasons, so they clear claims faster, and we will know within weeks whether it does that without raising audit errors.

**The case:**
1. Why now: [GAP: the strategy has no market-timing evidence. The only market signal on file is that peers charge $2-5 per claim, and we plan to charge about $0.31. Before pitching, name what changed in the last 6-12 months (model cost, accuracy, or a buyer pain point). Without that, "why now" is the weakest part of this pitch.]
2. What's defensible: We don't claim a moat today. The defensible asset we are building is examiner override data: each override carries a reason code, and the team's confidence scores and cross-examiner duplicate catches improve with every claim reviewed. This only compounds after a pilot, so it is a hypothesis, not a fact. Data flywheel score and top encroachment threat are blank in the strategy. Model vendor portability is partial: a swap would take weeks, not 48 hours, until we build an eval set and an abstraction layer.
3. The economics: $0.31 per claim effective price at 800 claims ($200 per user per month, 500 claims included, $0.15 per claim after that), against $2-5 for peers. That gap is either an advantage or a sign we are underpricing, and we haven't tested which. [GAP: AI cost per claim, gross margin and break-even are all blank, so we cannot say yet whether this makes money.] First task: measure cost per claim on the prototype, then stress-test at 10x volume and 2-3x inference cost.

**The risks:**
1. Trust / failure modes: Our reliability target is 93% agreement with a senior examiner, but the golden dataset is 10 rows (3 adversarial), which cannot support that number. Expanding it to 200+ rows is the first reliability task. The front-page failure is a wrong dollar amount reaching a member, or a duplicate claim paid. The controls are daily payment-math and message-amount checks, citation checks, and a rule that nothing is paid or denied without an examiner's approval. [GAP: the failure-mode register is empty; we have not yet recorded the failure our partner found.]
2. Scale / governance: Three things break at 10x. First, one examiner's overrides lower confidence for the whole team, so a single outlier can skew everyone; we need a minimum sample or lead approval before shared adjustments apply. Second, the data is PHI, so HIPAA review and vendor agreements must pass before any real claims data is used. Third, nobody has run the shadow-AI audit of examiners' workarounds yet. Autonomy boundaries are designed (no auto-deny, no auto-pay) but not yet verified by test.
3. Competitive: [GAP: no competitive threat is named, so no competitive kill criterion exists.] The kill criteria we do have are on the product: we stop if audit errors rise while speed improves, if examiners override heavily and say they redo the checks anyway, or if only simple claims benefit and complex claims (the costly ones) do not.

**The ask:**
[GAP: dollars, headcount and time horizon were not specified, and I won't invent them. Fill in three lines: (1) the amount for a 6-week test, (2) who works on it, (3) what pauses if you are funded. Suggested scope: a shadow pilot on historical claims, simple and complex, plus a 200+ row golden dataset and a cost-per-claim measurement. This carries no production or PHI risk, so it is the cheapest test of the bet. Weeks 1-4 of the roadmap already cover it. Stop at week 6 if the kill criteria trigger.]

Coaching notes

Opening line (say this first): "We want to spend six weeks and a small amount of money to find out whether an AI copilot makes claims examiners faster without making them wrong, and we've written down the results that would make us stop."
If you only get 60 seconds:
ClaimPilot recommends a claim decision with cited reasons, the examiner signs off, and we test it on historical claims before touching live ones.
Biggest risk: our accuracy target of 93% is backed by only 10 test cases, so we'll build a 200+ row set first, and we stop if audit errors rise or complex claims see no benefit.
Ask: [amount, people, 6 weeks], to learn whether the bet survives.
The one question they'll ask first: "Why now, and what stops an incumbent claims platform from shipping this?" Answer: "We don't claim a moat yet; the pilot tests whether examiner override data becomes one, and we've set the stop line in advance." Have a real market-timing answer ready before you present, because the strategy doesn't supply one.

Two gaps beyond the template. First, this audience cares about "why this team", but the format has no slot for it. Add one line on your PBM domain and delivery experience. Second, the ask is the section this audience cares about most after timing, so fill it in before you pitch.
