---
title: Price Elasticity in Wholesale Distribution
type: principle
category: pricing-policy
confidence: Medium
source: Tenexity field observation; limited academic literature on B2B wholesale elasticity
date_added: 2026-05-18
related: [05-map-enforcement-and-margin, 06-pass-through-pricing-decisions, 09-quote-desk-margin-guardrails]
tags: [price-elasticity, demand-response, commodity-vs-specialty, customer-stickiness]
---

# Price Elasticity in Wholesale Distribution

**TL;DR:** Price elasticity in wholesale distribution is not retail elasticity. The right frame is two-dimensional: product type (commodity vs specialty) and customer stickiness. Customer stickiness usually matters more than product elasticity. Treat the numbers in this entry as orienting heuristics, not measured coefficients — distributor-specific elasticity is hard to nail down.

## The four quadrants

| | Sticky customer | Elastic customer |
|---|---|---|
| **Commodity SKU** (copper, PEX, common fittings, generic supplies) | Some pricing power on convenience and fill rate. 2–4 points above market often holds. | Race-to-the-bottom. Anything above local-market price loses the line. |
| **Specialty SKU** (controls, branded equipment, controls accessories) | Strong pricing power. 5–10+ points above market common; MAP supports the floor. | Less common — but exists where the customer has authorisation to substitute. Loss-of-line risk if priced aggressively. |

The mistake distributors make is collapsing this to one dimension. "Copper is a commodity, hold the line at market" misses that a sticky service contractor will pay 3 points above market for a same-day pull they trust. "Specialty has pricing power" misses that a price-shopping mechanical contractor will fax three distributors on a Carrier-versus-Trane spec swap.

## Empirical signals — what tells you which quadrant

**Customer stickiness signals (the more, the stickier):**
- Five-plus years with you as primary distributor
- Counter relationships (the customer knows your warehouse manager by name)
- High-mix small-order pattern (not just shopping the big-ticket items)
- Will-call dominant (vs delivery — they're showing up because of you)
- Buys across categories (vs single-line)
- Pays on time
- Doesn't request quotes — just orders

**Customer elasticity signals (the more, the less sticky):**
- Sends formal RFQs on most jobs
- Multi-distributor history (rotates among 2–3)
- Single-category buying pattern (just copper, just controls)
- Project-driven volume, not service-recurring
- Asks for line-item pricing on every quote

**Commodity signal:** Multiple manufacturers, interchangeable spec, online price reference points (Trade Service, manufacturer portals), no MAP.

**Specialty signal:** Limited distribution, sole authorisation, BMS or controls integration, specific brand engineering spec, MAP-protected.

## How this informs pricing decisions

- **Commodity-sticky:** Hold market price. Don't compete on price with yourself by giving the sticky customer the elastic price.
- **Commodity-elastic:** Match market. Don't try to "win on price" — match and win on fill rate, terms, or delivery.
- **Specialty-sticky:** Hold full margin. Pass through cost increases promptly. MAP supports you here.
- **Specialty-elastic:** Defend with relationship, not price. Once you start discounting specialty, the elasticity ratchet engages and is hard to reverse.

## The override pattern this explains

Counter-rep overrides cluster in the commodity-elastic quadrant for a reason: the rep is responding to real-time signal. The problem is overrides on commodity-sticky lines, where the rep is giving away margin to a customer who would have paid market. Quote-desk guardrails (entry 9) should be tighter on sticky customers than on elastic ones.

## The Medium-confidence caveat

Distributor-specific elasticity coefficients are hard to measure. Most academic literature on B2B elasticity is industry-aggregate or specific to manufacturer-distributor dynamics, not contractor-distributor. The four-quadrant frame is field-validated; the specific basis-point movements inside each quadrant vary distributor-by-distributor based on local competition, vendor mix, and customer composition. Use the frame to structure thinking; use your own ERP data to confirm the magnitude.

## What to ask the user when this comes up

- "Which customers are we pricing for — top 10, mid-tier, or spot?"
- "Is this a commodity line or a specialty/branded line?"
- "What's the local competitive set on this SKU — one alternative source or six?"
- "Has the customer asked for a quote this year, or have they just been ordering?"

## Related entries

- `05-map-enforcement-and-margin` — MAP changes the specialty-quadrant math
- `06-pass-through-pricing-decisions` — elasticity is the input to which pass-through lever fits
- `09-quote-desk-margin-guardrails` — guardrail thresholds should differ by quadrant
