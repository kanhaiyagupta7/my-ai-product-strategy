# Three-Axis Vulnerability Diagnostic

## Product
<!-- Name the product you're diagnosing. Real product at your company — not a hypothetical. -->

**Product:** AI-powered PBM Claims Assistant
**Your Role:** Product Manager

---

## Scores

### Contextual Moat — __4/5
*Workflow depth × switching cost. Would users leave in a weekend if a competitor showed up?*

**Score rationale:** Our product has a strong contextual advantage because it understands PBM-specific business processes, claims rules, rejection codes, formulary requirements, and historical resolution patterns. As the solution becomes integrated into daily pharmacy operations, switching to another platform would require workflow changes, system integration, user training, and validation of business rules. However, competitors with established PBM platforms could potentially replicate these capabilities.

**Named attacker (from partner challenge):** Optum / CVS Caremark — They already have established PBM platforms, healthcare domain expertise, claims data, and customer relationships. They could introduce similar AI-powered claims capabilities within their existing platforms, making it difficult for standalone solutions to compete.

---

### Data Advantage — _4_/5
*Proprietary signal that compounds with usage. What do you see that OpenAI doesn't?*
Our product has a strong potential data advantage because it uses PBM-specific information, including historical pharmacy claims, rejection codes, formulary requirements, eligibility information, and previously resolved claim scenarios. Unlike general-purpose AI models, our solution can use authorized, validated domain-specific data to provide more accurate and relevant recommendations. Over time, approved user feedback and resolution outcomes can help improve the quality of recommendations. However, this advantage depends on data quality, access rights, privacy, and continuous validation.

**Score rationale:**.

**Named attacker (from partner challenge):** Optum / CVS Caremark — They already have extensive PBM claims data, pharmacy networks, and healthcare domain expertise. They could leverage these existing data assets to build similar AI-powered claims analysis and resolution capabilities.

---

### Platform Exposure — _4/5
*Encroachment risk × pivot speed. If Apple/Google/OpenAI ships your hero feature native — then what?*

**Score rationale:** 
 Our platform exposure is relatively high because we depend on external AI models and cloud infrastructure. If companies like OpenAI, Google, or Microsoft introduce similar AI-powered claims analysis capabilities as part of their existing platforms, some of our core features could become commoditized. Our ability to respond will depend on how quickly we can adapt our architecture, integrate alternative models, and differentiate through PBM-specific business rules, workflows, and domain expertise.
**Named attacker (from partner challenge):** Microsoft / OpenAI 

---

## Top Vulnerability : 3.5
<!-- One line: what's the single biggest strategic risk? -->

## Confidence Level  : M
<!-- H / M / L — how confident are you in this bet after the diagnostic? -->
