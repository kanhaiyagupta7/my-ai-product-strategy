# Compounding System Design

## Feedback Loops

| Loop | Input | Output | Compounds? | Status |
|------|-------|--------|-----------|--------|
| Recursive Learning | examiner accept and override actions, each with a reason (wrong amount, document actually received, not a duplicate, policy exception approved, other). | a lower confidence on that recommendation for every examiner, and, once a senior examiner confirms the override was a real AI error, a new golden test case. That grows the set from 13 toward 150 and tunes the routing rules. | Y | broken |
| Cross-Domain Transfer | the claims workflow patterns learned in medical claims: duplicate detection, missing-document checks, tiered escalation by dollar threshold, and the golden test set and judges. | a pre-built starting version for an adjacent domain such as pharmacy/PBM claims, dental or vision. That means days instead of months to reach a working copilot, with a smaller golden set to start. | N | missing |
| Network Intelligence | anonymized signals across examiners, teams and customers: duplicate matches, provider billing patterns, document anomalies, and override reasons. | shared early warnings, for example a provider whose claims are repeatedly split to dodge the escalation threshold (the claim-splitting gap from the red-team findings), plus benchmark thresholds and duplicate detection that improves as the network grows. | Y | active |

**Broken loop identified by partner:** Loop 1, examiner feedback. It doesn't compound yet:  Every override lowers confidence for all examiners without checking the override was right, so bad overrides could poison the system. Confidence is fixed per outcome (94, 88, 82, 71), not measured. Confirmed corrections never become golden test cases.

**Fix plan:** FIX PLAN: Monday morning
Review before learning: an override affects shared confidence only after a senior examiner confirms it as a real AI error, in a weekly 30-minute review.
Count only AI errors: policy exceptions and data problems are logged but don't change confidence.
Outlier alert: flag any examiner whose overrides run at 3x the team average.
Grow the golden set: each confirmed error becomes a test case, about 10 a week, from 13 toward 150.
Measure confidence: set the tiers weekly from real override rates.

## Context Connectivity
<!-- How does knowledge flow across teams and domains? Where does it silo? -->

**How knowledge flows:** 

Policy to claim: one knowledge base (plan terms, duplicate policy, document rules, authority limits) feeds every recommendation, with citations.

Examiner to examiner: the duplicate check and override confidence are shared across the team.

Examiner to lead: Team insights show pend rates and override trends.

**Where it silos:** 

Session-only memory: the duplicate check and override log vanish after the session.

Unvalidated overrides: they never reach the golden set, and policy exceptions are mixed in with AI errors.

Senior decisions stay with seniors: Escalate outcomes never reach first-line examiners or the AI.

Manual policy updates: a plan or fee-schedule change isn't pushed to the knowledge base, so drift goes unnoticed.

One customer, one domain: no pattern sharing across customers or into pharmacy or dental.



## Governance Policy

**Scope:** 

AI recommendations (Approve, Pend, Hold, Escalate) with confidence and cited findings; duplicate and missing-document checks; draft member messages; override and feedback logging. Users are claims examiners, senior reviewers and team leads. Excludes: coverage or medical-necessity decisions, denials, payment release, fraud investigations, appeals, pricing and underwriting, pharmacy and other claim types, member-facing chat, and use outside the US.

**Autonomy boundaries:** 

Act on any recommendation, even at 94% confidence, human approval required. Deny a claim or reduce a benefit, never auto. Check for missing documents and duplicates, show flags and citations, auto.

**Escalation triggers:** 

Billed amount above the examiner's escalation threshold (for example $15,000) goes to senior review. Duplicate flag, including a cross-examiner match, puts the claim on Hold. A required document is missing, so the claim is set to Pend. Confidence is below 80%, or below 50% (then no recommendation is shown).

**Audit cadence:**

Daily, Payment math, citation existence, message-amount match, latency alerts (Engineering on-call). Daily, Acceptance and override rates (Claims team lead). Weekly, 100-claim audit; confirm which overrides were real AI errors and add them to the golden set; rerun golden set (Senior examiner).

**Regulatory exposure (EU AI Act / other):**

HIPAA, because the data is protected health information.                        
State unfair claims settlement practices acts.. Risk tier: high. Controls: Human approval on every recommendation, and no automatic denial or payment.

Risk tier: high.

Controls in place

Human approval on every recommendation, and no automatic denial or payment.

Payment math in code, not in the model.

Cited findings, checked against the knowledge base.

A full log of inputs, outputs and overrides..

## Agent Topology

Triage (Small model): Can extract fields, check documents and duplicates, score confidence and route the claim. Can't recommend payment or send messages. Approval owner: Claims team lead.

Recommendation (Mid model): Can recommend Approve, Pend or Hold with cited findings. Can't deny, pay or contact members. Approval owner: Examiner.

Deep review (Frontier model): Can analyze high-value, conflicting or exception claims and recommend Escalate. Can't approve above authority limits or release payment. Approval owner: Senior reviewer.

Message drafter (Small model): Can draft member messages. Can't send them. Approval owner: Examiner.

## Shadow AI Audit
Shadow AI Audit (user-side), Module 5

## Discover,

Shadow AI Audit (user-side), Module 5

## Discover
|WORKAROUND	|SIGNAL SOURCE|	SIGNAL TYPE	|FREQ	|$/MO	|DECISION|
|------|-------|--------|-----------|--------|--------|
|Paste long medical reports into a general AI chat to summarize them | source: Support ticket | signal: Workflow gap | freq: H | spend: $500/mo | decision: Build
|Look up CPT/ICD codes and billing terms in Google or an AI chat | source: Support ticket | signal: Capability gap | freq: L | spend: $0/mo | decision: Build
|Search plan documents and fee schedules in shared drives | source: Support ticket | signal: Workflow gap | freq: M | spend: $$150	/mo | decision: Partner
|Transcribe and summarize member or provider calls with meeting-notes AI | source: Sales call | signal: Capability gap | freq: M | spend: $$200	/mo | decision: Ignore
| Part-time and overflow examiners use a general AI chat instead of a $200 ClaimPilot seat | source: Sales call | signal: Pricing gap | freq: M | spend: $$250/mo | decision: Build|


## Pattern Assessment
- Workarounds found: 5
- Build candidates: 3
- Partner candidates: 1
- Ignore decisions: 1
- Adjacent spend: $1100/mo
- Dominant signal: Workflow gap

## Action Plan
### Build
document summarization inside ClaimPilot (Mid model); code and term lookup; provider letter drafting (extends the message drafter); member message translation (Small model).

### Partner
Integrate with the existing fraud and special-investigations analytics tool for provider history and claim splitting; connect SharePoint or Drive for plan documents and fee schedules (this is the Knowledge Connector add-on).

### Ignore + Monitor
call transcription. Revisit if more than 25% of examiners use it.

## Roadmap Brief
Based on  audit: 
5 user-side workarounds discovered.
Decisions: 
3 build · 1 partner · 1 ignore · 0 TBD.
Estimated adjacent spend:
$1100/mo across surveyed users.
Dominant signal: 
Workflow gap.

Recommended next step: 

Workflow gaps dominate, your users are stitching your product into multi-step pipelines. Strongest near-term move is partner integrations with the AI tools they already chain in.

Sequence the Build column by frequency × strategic relevance. Confirm Partner candidates with the external tools' partnership teams. Re-run this audit each quarter, workarounds shift fast.


| Tool | Owner | Risk Level | Decision |
|------|-------|-----------|----------|
| | | H / M / L | keep / govern / kill |
| | | H / M / L | keep / govern / kill |
| | | H / M / L | keep / govern / kill |

**Total tools found:**
**Tools after triage:**
**Estimated hidden spend:**
