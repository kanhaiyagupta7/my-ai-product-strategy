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

- **Horizon 1 (Now):**
- **Horizon 2 (Next):**
- **Horizon 3 (Bet):**
- **Board Narrative:** **The case:**
- **Ask:** ## M1 Baseline vs. Now
- **Key Strategic Change:**

→ Details: [`06-the-pitch/`](06-the-pitch/)
