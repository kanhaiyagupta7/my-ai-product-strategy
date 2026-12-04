# Kill Switch Audit

## Vendor Dependency Assessment

| Dimension | Current State | Risk Level | 48-Hour Action |
|-----------|--------------|------------|---------------|
| **Provider** | No model vendor today. Rules run in the browser, and the page is hosted as a Claude artifact.| L today, H once an LLM reads plan documents| Name one primary and one backup provider. Keep an exported copy of the page in your own repo.|
| **Abstraction** | Rules and thresholds are hardcoded in the page script. There is no model-call layer. | M|Move rules into a config object. Define one analyzeClaim(claim) that returns decision, confidence and findings, so any engine can plug in. |
| **Routing** |One path, no fallback.	 |  M | Clean claims go to rules, document-reading goes to the model. If the model is down, fall back to rules plus "needs human review."|
| **Eval** | Three sample claims checked by eye. No scored test set.| H  |Build a golden set of 50 claims with expected decisions from your override log, plus a scorer. A swap only ships if it matches current accuracy. |

## Portability Score
Partial. Nothing is locked in, but without an abstraction layer or an eval set, a swap would take weeks, not 48 hours, once a model is added.

## If [primary vendor] doubles pricing tomorrow:
Today there is no impact, because there is no per-claim model cost. Once a model is in, routing sends only ambiguous claims to the expensive model.
If that is 20-30% of claims , a 2x price rise adds roughly 20-30% to the model cost line instead of 100%. The golden set lets you move to the backup within 48 hours if it scores at parity.

## If [primary vendor] ships a competing product:
The model isn't my moat, so keep my assets outside the vendor's hands. That means plan-document grounding, the override log, per-plan learned rules and the audit trail, all stored in my own format. 
Contractually, require no training on your data. Then differentiate on governance and fit with each plan's workflow, and be ready to move to a second provider.
