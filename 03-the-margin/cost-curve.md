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