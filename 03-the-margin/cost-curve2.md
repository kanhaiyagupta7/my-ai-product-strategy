# Cost Curve & Pricing Strategy

## Packaging decision block

|  Category | Features |
|--------------|----------------|
| Leader  |AI recommendation (Approve / Pend / Hold / Escalate) with confidence | 
| Filler  | Payment breakdown bar (billed, allowed, plan pays, member pays)| 
| Killer |Feedback loop: overrides lower confidence for every examiner | 



## Cost Model

| Cost Category | Per-User/Month | Notes |
|--------------|----------------|-------|
| Inference (primary model) | 1.0x| |
| Inference (cascading/triage) | 0%| |
| Infrastructure |8 | |
| Data/storage | 3| |
| Human-in-the-loop | 2| |
| **Total AI COGS** | $80.00| |

# Margin Calculator, Module 3

## Inputs
- Avg requests/user/month: 2000
- Blended cost/request: $0.04
- Revenue/user/month: $120
- Non-AI COGS/user/month: $8

## Current Margin
- AI COGS/user: $80.00
- Total COGS/user: $88.00
- Gross margin: 26.7% ($32.00/user)

## Stress Test
| Scenario | AI COGS | Margin |
|----------|---------|--------|
| 3x Cost  | $240.00 | -106.7% ($-128.00) |
| 2x Usage | $160.00 | -40.0% ($-48.00) |


## Cascading Strategy
<!-- Cheap model → frontier model routing logic -->
| CASCADING STRATEGY,| CAPTURE IN |
|----------|---------|
|**Triage model|Small (Haiku-class). Sees every claim. Extracts fields, checks documents, checks duplicates, returns a confidence score and a route.|
|**Frontier model:|Frontier (Opus-class). Sees only the claims routed to it. Reasons over full claim history and policy documents.|
|**Routing rule:| Stay on Small: all required documents present, in-network, no duplicate flag, billed amount below the examiner's escalation threshold, annual benefit use below 60%, triage confidence at or above 90%.|
|Route to Mid: |missing documents, out-of-network provider, annual benefit use 60–85%, or triage confidence below 90%.|
|Route to Frontier:| possible duplicate, billed amount above the examiner's escalation threshold, annual benefit use above 85%, conflicting documents or a policy exception, or Mid confidence below 80%.|
|**Expected cascade ratio:|60% / 40% (stays on Small vs. escalates). Of the 40%: 32% Mid, 8% Frontier.|

|Feature path|	Complexity	|Model tier	|Cost/req	|Volume %	|Weighted|
|----------------|-------------|------------|---------|----------|----------------|
|Clean claims: intake, duplicate check, docs check, standard message|	Simple	|Small|	$0.0055	|60%	$0.0033|
|Standard flags: missing docs, out-of-network, rising benefit use	|Medium	|Mid	|$0.0325|	32%	|$0.0104|
|Complex: high value, duplicates, exceptions|	Complex	|Frontier	|$0.0830	|8%	|$0.0066|
Blended|		|||	100%	|$0.0203|

## Pricing Model
|Number|Value|
|----------------|-------------|
|1. Pick your strategy|Land with one bundled seat price, then expand through add-ons and usage. Not Penetrate: per-seat peers already sit at $200-500. Not Skim: no proven premium yet.
|2. Name the unit of work|A claim that receives an AI recommendation. Re-analysis of the same claim is not billed again. Matches how per-claim peers price.|
|3. Set the structure||
Base ($/user/month)|	$200	Includes the bundled leader features: recommendation, duplicate detection, missing-document check, draft message, cited findings.|
|Claims included in base	|500	|
|Usage ($/claim beyond included)|	$0.15	|
|Revenue per user per month at planned volume ($)|	$245	At the claims per user set on Assumptions.|
|Effective price per claim ($)	|$0.31	Compare with $2-5 per claim for per-claim peers (Competitors sheet).|
|Add-on: Learning and Governance ($/user/month)|	$40	Killer features under the 70% rule: learning loop, team insights, escalation controls.|
|Labor test: share of labor value captured	|9.3%	Deliberate discount to the labor value created.|

| CPRICING MODEL|CAPTURE IN |
|----------|---------|
|**Current pricing:**|$200 base 500 claims included then |
|**Proposed AI pricing:**|$0.15 per claim |
|**Model:** | hybrid|

## Stress Tests

| Scenario | Impact on Margin | Response |
|----------|-----------------|----------|
| Inference costs 3x | | |
| Heaviest segment doubles | | |
| Model provider raises prices 50% | | |

## Board One-Pager
<!-- Before/After: Old SaaS revenue vs. AI usage revenue for your product -->

**Before (traditional SaaS):**
**After (AI-enabled):**
**Net margin shift:**
