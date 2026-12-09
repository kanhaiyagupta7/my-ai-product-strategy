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
| CPRICING MODEL|CAPTURE IN |
|----------|---------|
|**Current pricing:**||
|**Proposed AI pricing:**||
|**Model:** |seat-based / usage-based / outcome-based / hybrid|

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
