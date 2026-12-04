# Data Flywheel Map

> Score each loop 1-5. Your weakest loop is where competitors attack first.
> The four loops below are the M2 starting point - adapt if your product has 2 or 6 loops instead of 4.

## Flywheel Loops

| Loop | What It Measures | Score 1 | Score 5 | Score |
|------|------------------|---------|---------|-------|
| **Correction** | Do users fix AI outputs? Is that signal captured and reused? | No capture | Automated retraining | __/5 |
| **Preference** | Does the product learn individual / team preferences over time? | Stateless | Deep personalization | __/5 |
| **Domain Context** | Does usage in one area improve quality in adjacent areas? | Siloed | Cross-domain transfer | __/5 |
| **Network** | Does each new user / team make the product better for everyone? | Isolated | Strong network effects | __/5 |

### Correction Loop - 4/5
**What you capture today:**
**How it compounds:**

### Preference Loop - 4/5
**What you capture today:**
**How it compounds:**

### Domain Context Loop - 3/5
**What you capture today:**
**How it compounds:**

### Network Loop - 4/5
**What you capture today:**
**How it compounds:**

**Total Flywheel Score: 15/20**
**Weakest Loop:**
**Fix for weakest loop:**

---

## Encroachment Threat Assessment

### 1. Platform Encroachment
**Attacker:**
**Vector:**
**Time-to-threat:**
**% of value at risk:**

### 2. Vertical Competitor
**Attacker:**
HealthEdge: attacks through the core claims platform with bundled AI and shared financial risk. Slower (needs a platform deal) but hardest to dislodge.
**Vector:**
weakest loop): Domain context. ClaimPilot runs on sample rules, so an entrant that loads the plan's own documents and cites the plan's real clauses wins on accuracy and trust.
**Time-to-threat:** 90 Days 
**% of value at risk:** about 35% (range 25-45%)

### 3. Adjacent Expansion
**Attacker:**
Machinify: attacks from payment integrity and pricing toward the examiner desk. Strongest on real claims data; weaker on examiner workflow today.
**Vector:** Domain context. ClaimPilot runs on sample rules, so an entrant that loads the plan's own documents and cites the plan's real clauses wins on accuracy and trust.
**Time-to-threat:** 90 Days 
**% of value at risk:** about 35% (range 25-45%)

---

## 90-Day Encroachment Plan

*Your partner played the Big Tech attacker. What was their plan to kill you?*

**Attacker:**
**Attack vector (target the weakest loop):**
**Weeks 1-4 - what they ship:**
A claims-examiner agent template inside Teams: document check, duplicate flag, escalation threshold, member and provider letter drafts (the same moves ClaimPilot demos).
Plan-document grounding: ingest the plan's SOPs and benefit documents from SharePoint, with clause-level citations on every finding.
A one-click "bring your ClaimPilot rules" import, so switching costs nothing.
**Weeks 5-8 - how they poach users:**

Free pilot inside the plan's existing Microsoft license, sponsored by the plan's IT team ("it is already approved").
No new login: examiners get the copilot in the Teams window they already have open.
Side-by-side run on the same 200 pended claims, publishing minutes saved per claim.
Target the examiners who override ClaimPilot most; they are the least loyal users.
**Weeks 9-12 - why users don't come back:**
Answers cite the plan's own clauses, so examiners override less and trust it more.
Governance story from day one: audit trail and access control on the plan's own identity system. Most plans do not yet have fully defined AI governance, so this closes deals.
Bundled price makes ClaimPilot's per-seat fee look like an extra.
ClaimPilot's learning resets and has no history, so leaving costs the user nothing.
Success target for the encroacher: 25% of pilot examiners active weekly on the entrant by day 90, and one account stalling its ClaimPilot renewal.
**Your defense:**

Wks 1 to 4: ship plan-document upload with clause-level citations; persist the feedback log and overrides so the corrections loop has real history; interview both pilot sponsors before the entrant does.
Wks 5 to 8: turn overrides into per-plan learned rules (each month of use fits that plan better; a fresh copy starts at zero); add an examiner preference profile and a team override dashboard; ship ClaimPilot as a Teams plugin so it sits inside the workflow instead of competing with it.
Wks 9 to 12: run your own bake-off on the plan's real pended claims, scored on override rate and accuracy; package audit export and explainability as a governance pack; offer outcome-based pricing (per hour saved) against the bundle.
Tripwire: if weekly active examiners at a pilot account fall 20% in any month, trigger a sponsor call within one week.
