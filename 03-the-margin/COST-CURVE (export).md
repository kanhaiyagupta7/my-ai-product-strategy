# COST-CURVE.md — ClaimPilot model tiers and blended COGS

Status: working estimate (Dec 2026). Structure over false precision. Every number marked (A) is an assumption to replace with logged data.

## 1. Planning inputs

| Item | Value | Note |
| --- | --- | --- |
| Request | One claim analysis | Recommendation + cited findings + draft message |
| Requests per user per month | 1,000 (A) | About 45 claims per examiner per working day, plus re-analysis when documents arrive |
| Revenue per user per month | $250 (A) | Mid-point of the $200–500 per-seat range seen in the market |
| Small tier (Haiku-class) | $1 in / $5 out per MTok (A) | Planning rate |
| Mid tier (Sonnet-class) | $3 in / $15 out per MTok (A) | Conservative planning rate |
| Frontier tier (Opus-class) | $5 in / $25 out per MTok (A) | Planning rate |

Verify rates on the Anthropic pricing page before any customer-facing number. Newer model listings differ from these planning rates.

## 2. Feature → complexity → tier

| Feature | Complexity | Tier | Why |
| --- | --- | --- | --- |
| Document intake and missing-document check | Simple | Small | Extraction and checklist match against the documentation requirements table |
| Duplicate detection (incl. cross-examiner check) | Simple | Small | Mostly structured matching; model only judges ambiguous matches |
| Draft message to member | Simple | Small | Templated, tone-controlled, generated on demand |
| Recommendation + confidence + cited findings (standard claims) | Medium | Mid | Core reasoning across plan terms, documents and history |
| Team insights narrative | Medium | Mid (batch, weekly) | Aggregated summary; negligible cost per user |
| Complex claims: high value, conflicting documents, policy exceptions, suspected duplicates | Complex | Frontier | Multi-document reasoning where a wrong call is costly |
| Benefit math, payment breakdown, out-of-network adjustment, benefit meter | n/a | No model | Deterministic code. Never send to an LLM. |
| Confidence recalibration from overrides (learning loop) | n/a | No model | Statistical update from the override log |

## 3. Token profile and cost per request

Each row is fully loaded: Mid and Frontier rows include the Small triage pass that came first.

| Path | Tokens (in / out) | Model cost | Plus triage | Cost per request |
| --- | --- | --- | --- | --- |
| Small (triage only) | 3,000 / 500 | $0.0055 | n/a | **$0.0055** |
| Mid (triage + recommendation) | 4,500 / 900 | $0.0270 | $0.0055 | **$0.0325** |
| Frontier (triage + deep review) | 8,000 / 1,500 | $0.0775 | $0.0055 | **$0.0830** |

## 4. Blended cost

| Feature path | Complexity | Model tier | Cost/req | Volume % | Weighted |
| --- | --- | --- | --- | --- | --- |
| Clean claims: intake, duplicate check, docs check, standard message | Simple | Small | $0.0055 | 60% | $0.0033 |
| Standard flags: missing docs, out-of-network, rising benefit use | Medium | Mid | $0.0325 | 32% | $0.0104 |
| Complex: high value, duplicates, exceptions | Complex | Frontier | $0.0830 | 8% | $0.0066 |
| **Blended** |  |  |  | **100%** | **$0.0203** |

- Model COGS per user per month: 1,000 × $0.0203 = **$20.34**
- Add about $0.005 per request for retrieval, OCR and infrastructure (A): **about $25 per user per month** all-in

| Scenario | COGS/user/month | Gross margin at $250 | GM % |
| --- | --- | --- | --- |
| Cascade (this plan) | $25 | $225 | 90% |
| Cascade, 3x cost stress | $76 | $174 | 70% |
| Everything on Mid | about $27 model-only | n/a | n/a |
| Everything on Frontier | about $78 model-only | n/a | n/a |

Cascade saves about 25% against all-Mid and about 74% against all-Frontier on model cost, and it spends the Frontier budget only where the claim is hard.

## 5. Cascading strategy

- **Triage model:** Small (Haiku-class). Sees every claim. Extracts fields, checks documents, checks duplicates, returns a confidence score and a route.
- **Frontier model:** Frontier (Opus-class). Sees only the claims routed to it. Reasons over full claim history and policy documents.
- **Routing rule (draft, grounded in the prototype's rules):**
  - Stay on Small: all required documents present, in-network, no duplicate flag, billed amount below the examiner's escalation threshold, annual benefit use below 60%, triage confidence at or above 90%.
  - Route to Mid: missing documents, out-of-network provider, annual benefit use 60–85%, or triage confidence below 90%.
  - Route to Frontier: possible duplicate, billed amount above the examiner's escalation threshold, annual benefit use above 85%, conflicting documents or a policy exception, or Mid confidence below 80%.
- **Expected cascade ratio:** 60% / 40% (stays on Small vs. escalates). Of the 40%: 32% Mid, 8% Frontier. (A)

## 6. Cost-curve levers

| Lever | Effect | Math |
| --- | --- | --- |
| Move 10 points of volume from Mid to Small | Saves about $2.70 per user per month | ($0.0325 − $0.0055) × 10% × 1,000 |
| Cut Frontier share from 8% to 4% (the 4 points move to Mid) | Saves about $2.00 per user per month | ($0.0830 − $0.0325) × 4% × 1,000 |
| Prompt caching on plan documents and policy tables | Cuts input cost on repeated context | Cache hits cost a fraction of base input price |
| Batch API for team insights | About half price on non-urgent work | Weekly job, not per claim |
| Generate the draft message on demand | Removes output tokens on rejected drafts | Only when the examiner asks |

## 7. What to log to replace the assumptions

1. Route taken per claim (Small / Mid / Frontier) and the reason code.
2. Tokens in and out per call, by tier.
3. Examiner overrides by route. If overrides on the Small path exceed target, tighten the rule before cutting cost further.
4. Requests per examiner per month, to replace the 1,000 estimate.
5. Re-escalations from Mid to Frontier (not priced in; expected to add well under $1 per user per month).

## 8. Pricing model

Numbers marked (A) are assumptions to replace with pilot data.

### 8.1 Strategy

Mine: **Maximize (Microsoft style).** Land with one bundled per-seat price, then expand through add-ons and usage. The learning loop raises switching cost over time, which is what makes expansion possible.

- Not Penetrate: per-seat peers already sit at $200–500, so a low-price war caps the upside.
- Not Skim: there is no proven premium yet and no brand to charge it on.

### 8.2 Unit of work

Unit: **one claim decisioned** (a claim that receives an AI recommendation). Re-analysis of the same claim is not billed again.

- Matches how per-claim peers price ($2–5 per claim).
- Maps to the customer's own metric, not to tokens.
- One claim is about 1.25 requests, so 800 claims is about 1,000 requests (A).

### 8.3 Structure

| Part | Price | What it covers |
| --- | --- | --- |
| Base | **$200 per user per month** | Includes 500 claims decisioned and the bundled leader features: recommendation, duplicate detection, missing-document check, draft message, cited findings |
| Usage | **$0.15 per claim** beyond 500 | Protects margin on heavy users |
| Add-on: Learning and Governance (A) | +$40 per user per month | Learning loop, team insights, escalation controls |
| Add-on: Knowledge Connector (A) | Priced per client after pilot | Client's own plan documents and fee schedules |

At 800 claims per user per month: $200 + (300 × $0.15) = **$245 per user per month**, or about $0.31 per claim.

### 8.4 Labor test

| Input | Value |
| --- | --- |
| Examiner fully loaded cost | $45 per hour (A) |
| Claims per examiner per month | 800 (A) |
| Manual cost per claim | $45 × 168 hours ÷ 800 = $9.45 |
| Time saved with AI | 35% (A) |
| Labor value per claim | $3.31 |
| Labor value per examiner per month | **$2,646** |

The $245 price captures about 9% of the labor value it creates. That is a deliberate discount, not a giveaway. The giveaway risk is unlimited usage: a heavy user can cost far more than average (see 8.6).

### 8.5 Proof to collect

The template's benchmark: GitHub Copilot at $19 per user is 4.75x a base SaaS seat, justified by 55% faster work. Our equivalent proof is measured in the pilot:

1. Minutes per claim, before and after.
2. Override rate on the Small and Mid paths.
3. Duplicate payments caught, in dollars.

If measured time saved beats the 35% assumption, move the base toward $250–300 (raise price on proven value).

### 8.6 Current vs proposed

**Current pricing:** none. ClaimPilot is a prototype.

**Competitor reference**

| Reference | Model | Price |
| --- | --- | --- |
| Per-seat claims platforms | Seat | $200–500 per user per month |
| Per-claim AI vendors | Per claim | $2–5 per claim |
| Claimable | Seat, unlimited claims | $79, $129, $239 per user per month |
| Benekiva | Platform | From $2,500 per month |
| Salesforce Claims Management | Credits | $50,000 per 50K credits |
| Claim Shift | Usage | Per request, one request per claim |

**Proposed AI pricing:** $200 base per user per month with 500 claims included, $0.15 per claim beyond that, add-ons on top. Effective price is about $0.31 per claim at 800 claims, well under the $2–5 per-claim peers.

### 8.7 Model choice: seat / usage / outcome / hybrid

All-in COGS is $25.34 per user per month at 1,000 requests (800 claims). Stress case: 3x usage (2,400 claims, 3,000 requests) and 3x cost per request, so COGS is about $228.

| Model | Revenue at 800 claims | GM % | Revenue at 2,400 claims | GM % under stress | Fit |
| --- | --- | --- | --- | --- | --- |
| Seat only, flat $250 | $250 | 90% | $250 | 9% | Predictable, but unprotected from heavy users |
| Usage only, $0.31 per claim | $248 | 90% | $744 | 69% | Aligns cost, but buyer bills swing and there is no committed revenue |
| **Hybrid, $200 + $0.15 beyond 500** | **$245** | **90%** | **$485** | **53%** | **Chosen: predictable base, protected margin** |
| Outcome (per duplicate caught or share of savings) | n/a | n/a | n/a | n/a | Best value alignment; needs measurement, so phase 2 |

**Model: hybrid** (seat base with included claims, usage overage, outcome-based add-on later).

### 8.8 Next steps

1. Replace the (A) inputs with pilot data: loaded examiner cost, claims per month, minutes saved.
2. Test the included-claims threshold (500) against real claim distributions.
3. Re-run the stress table when the cascade ratio in section 5 is measured.

## 9. Board one-pager: before vs after

A 50-seat customer, per month. Assumptions (A): 50 seats; $100 per seat for the non-AI product; $8 per seat of platform COGS (top of the $5–8 range in the Module 3 material). AI COGS comes from sections 3–4 and the hybrid price from section 8. Platform COGS is added to the AI side so the comparison is like for like, which is why the after margin here is 86.4% instead of the roughly 90% in section 8 (that figure counted AI COGS only).

|  | Before: traditional SaaS | After: AI-powered |
| --- | --- | --- |
| Revenue | $100 per seat × 50 seats = **$5,000** | $200 base + $0.15 × claims beyond 500, per seat. At 800 claims that is $245 per seat × 50 = **$12,250** |
| COGS | **$400** (fixed, $8 per seat) | **$1,667** (variable, $33.34 per seat: $25.34 AI + $8 platform) |
| Gross profit | $4,600 | $10,583 |
| Gross margin | **92.0%** | **86.4%** |

**Net margin shift**

- Δ margin %: **−5.6 points** (92.0% to 86.4%)
- Δ gross $: **+$5,983 per month** (+130%, about +$71.8K per year)

**Narrative**

- **Why margin % moves:** the AI adds about $25 per seat of variable cost on top of a near-fixed $8, so margin percentage falls. Revenue per seat rises from $100 to $245 because the product now does the work: examiner time saved is worth about $2,646 per month (section 8.4) and the price captures about 9% of it.
- **Gross $ and NRR wins:** gross profit more than doubles. Revenue grows with claim volume through usage pricing, and the Learning and Governance add-on (+$40 per seat, +$2,000 per month at 50 seats) adds expansion. The learning loop also raises switching cost, which supports retention.
- **Hedge:** 500 included claims plus the $0.15 overage stop heavy users from eroding margin, and the 60/32/8 cascade keeps average cost low.

**Stress check (After, 50 seats)**

| Scenario | Gross profit | Gross margin |
| --- | --- | --- |
| 3x cost per request | $8,049 | 65.7% |
| 3x usage and 3x cost, hybrid pricing | $12,447 | 51.3% |
| 3x usage and 3x cost, flat $250 seat | $697 | 5.6% |

Trigger from the Module 3 material: if gross margin falls below 40%, fix architecture and pricing, not growth alone. The hybrid plan keeps clear headroom above that line in every case tested.