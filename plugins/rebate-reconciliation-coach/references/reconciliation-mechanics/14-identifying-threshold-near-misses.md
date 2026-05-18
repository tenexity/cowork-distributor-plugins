---
title: Identifying Threshold Near-Misses
type: technique
category: reconciliation-mechanics
confidence: High
source: Tenexity field experience
date_added: 2026-04-26
related: [06-growth-rebate-structure, 10-threshold-cliff-math, 22-growth-threshold-miss-memo-template]
tags: [near-miss, threshold, push-purchases, run-rate, sales-team, q4]
---

# Identifying Threshold Near-Misses

> The highest-ROI moment in rebate management is identifying a threshold near-miss with enough time to do something about it. The mechanics are simple — annualised run-rate vs. threshold — but most distributors miss the window because nobody is running the calculation in real time.

## The mechanics

For each program with a cumulative-retroactive variant, every month:

1. **YTD qualifying purchases.** Pull the actual purchases through the most recent month-end.
2. **Annualised projection.** Linear projection: YTD × (12 / months elapsed) — gets you a baseline projection. For seasonal businesses (HVAC, plumbing have strong Q2 / Q3 peaks), use a seasonally-adjusted projection.
3. **Distance to next threshold.** Threshold − annualised projection = shortfall.
4. **Push value.** (Rebate at higher tier − rebate at current tier) / shortfall = push value (multiplier of pushed dollars to rebate dollars).

If the push value is greater than 200% (i.e., $2 of rebate per $1 of pushed purchases) and the program year has 60+ days remaining, this is a near-miss the sales team needs to know about.

## A worked example

**Setup:** Cumulative-retroactive volume rebate program, paying 2% at $3M and 3% at $4M. Calendar program year. End of August (8 months elapsed, 4 months remaining).

YTD qualifying purchases: $2.6M.

Annualised linear projection: $2.6M × 12/8 = **$3.9M** (lands in tier 2 at 2%).

Distance to tier 3 ($4M threshold): $4.0M − $3.9M = $100K shortfall.

Push value:

- Rebate at $3.9M (tier 2 cumulative-retroactive): $3.9M × 2% = $78,000
- Rebate at $4.0M (tier 3 cumulative-retroactive): $4.0M × 3% = $120,000
- Gain from clearing the threshold: $120,000 − $78,000 = $42,000
- Push value: $42,000 / $100,000 = **42%**

42% push value is mediocre. Pushing $100K of purchases for $42K of rebate is only worth it if the pushed purchases are products the distributor would have bought in the next 60–90 days anyway and don't create dead stock.

Now consider a near-miss closer to the threshold. Same program, end of November, YTD purchases $3.85M:

Distance to tier 3: $4.0M − $3.85M = $150K shortfall (annualised would be tighter, but on a December-close, the run-rate gives a tighter picture).

Wait — the annualised projection at end-November (11 months in) of $3.85M × 12/11 = $4.20M means the distributor will already cross the threshold without any push. No near-miss action needed.

## When a near-miss matters most

Near-miss windows that justify push action have three properties:

1. **Push value > 200%.** Below that, the rebate gain doesn't cover even moderate dead-stock risk.
2. **60+ days remaining in the program year.** Shorter than that, supply chain can't reliably move incremental volume.
3. **The purchases pushed are operationally absorbable.** Products already in the buy plan; not creating dead stock; not a seasonality mismatch.

When all three are met, the specialist drafts a memo for the sales team (template — entry 22) showing:

- The program, threshold, current standing, and shortfall
- The push value
- A list of fast-moving SKUs from the same vendor that could absorb the push
- The deadline

## When push value looks suspicious

A push value over 600% on a generic volume rebate suggests one of:

- The structural variant is being misread (running a cumulative-retroactive calc on a tier-by-tier program)
- A growth rebate is being mistaken for a volume rebate (very tight tiers)
- A near-baseline situation where the rate stack is unusually steep

Always sanity-check by computing the rebate at the threshold itself — does it look right vs. the program design? If a 2% rebate program is producing a 700% push value, something is off in the read of the program.

## Coordination with the sales team

The near-miss conversation is a sales conversation, not a controller conversation. The memo (entry 22) goes to:

- The branch manager whose territory dominates the vendor's purchases
- The vendor-line product manager if that role exists
- The VP Sales if the dollar value is material (>$25K push value)

The controller is informed but not the audience. Sales owns whether the push happens.

## When to apply

Run the near-miss screen monthly on every active cumulative-retroactive program with 60+ days remaining in the program year. Run it weekly in the final two months. Most near-misses surface in October–December for calendar-year programs; in February–March for fiscal-April-start programs.

## Common mistakes

- **Linear-annualising a seasonal business.** HVAC purchases are concentrated in spring and fall; linear annualisation in February or November will be wrong by 15–25%.
- **Computing push value gross of carry cost.** A push that creates 90 days of extra inventory at 24% carry cost is a 6% drag — small but worth subtracting from the push value on borderline calls.
- **Letting the controller block the push for accrual reasons.** If the controller is concerned about accrual recognition timing, that's a real issue but the answer is to involve them, not to skip the push.
