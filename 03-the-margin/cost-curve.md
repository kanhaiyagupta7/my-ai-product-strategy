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

**Triage model:**
**Frontier model:**
**Routing rule:**
**Expected cascade ratio:**

## Pricing Model

**Current pricing:**
**Proposed AI pricing:**
**Model:** seat-based / usage-based / outcome-based / hybrid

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
