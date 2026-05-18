---
title: Threshold Cliff Math
type: framework
category: program-structures
confidence: High
source: Tenexity field experience
date_added: 2026-04-26
related: [05-volume-rebate-structure, 06-growth-rebate-structure, 11-multi-tier-rebate-calculation, 14-identifying-threshold-near-misses]
tags: [threshold, cliff, near-miss, retroactive, breakeven, push-purchases]
---

# Threshold Cliff Math

> When a rebate program is cumulative-retroactive, the dollar value of crossing a threshold is enormous compared to the dollar value of the incremental purchases needed to cross it. The distributor that's $80K short of a tier with two months left in the program year may be a $50K push away from a $200K-larger rebate. This is the highest-leverage moment in rebate reconciliation, and it's almost always missed.

## The cliff explained

In a tier-by-tier program, missing a threshold by $1 costs the distributor only the rate-times-incremental on what they would have purchased above the threshold — usually a small amount.

In a **cumulative-retroactive** program, missing a threshold by $1 costs the distributor the rate-times-everything-from-zero. The cost is dramatic.

Example: a program pays 2% at $3M and 3% at $4M, retroactive from dollar one.

| Outcome | Earned rebate |
|---|---|
| $2.99M (just under $3M) | $0 |
| $3.00M (just at $3M) | $60,000 |
| $3.99M (just under $4M) | $79,800 |
| $4.00M (just at $4M) | $120,000 |

The first cliff: a $10K shortfall costs $60,000 of rebate. The second cliff: a $10K shortfall costs $40,200 of rebate.

The implied push value is the rebate gain divided by the dollars-needed-to-push:

- **At the first cliff:** $60K / $10K = **600% push value** (each $1 of pushed purchases unlocks $6 of rebate)
- **At the second cliff:** $40.2K / $10K = **402% push value**

No other distributor decision has return profiles in this range. The threshold cliff is the single highest-leverage moment in rebate reconciliation.

## Identifying near-miss windows

A program is in a near-miss window when:

1. The structural variant is cumulative-retroactive (otherwise the cliff is small).
2. YTD purchases plus run-rate projection lands within 5% of a threshold above current standing.
3. The remaining program-year window is long enough to push purchases (60+ days is the practical floor; below that, the supply chain can't move fast enough).

For each near-miss window, the specialist computes:

- The shortfall to the next threshold
- The push value (rebate gain / shortfall)
- The realistic ways to close the shortfall (pull-forward orders, redirect a project to this vendor, branch transfer compression that shifts purchases, end-of-year stocking on items the distributor was going to buy from the vendor anyway)

## When pushing is and isn't worth it

Pushing purchases to clear a threshold is worth it when:

- The push value is high (>200% — i.e., $2 of rebate per $1 of incremental purchases)
- The pulled-forward purchases are products the distributor would have bought anyway in the next 60 days
- The purchases don't create a working-capital problem (no dead-stock-creation risk)
- The vendor isn't constrained on supply (won't allocate against the push)

Pushing is **not** worth it when:

- The push creates dead stock or slow movers
- The push is on products that don't fit the seasonal pattern (e.g., loading furnaces in May)
- The required push is large enough to materially affect the ABC tier or carrying-cost picture
- The vendor is in allocation and will reduce the next quarter's allotment to compensate

The specialist always frames the push as "dollars in vs. rebate out, accounting for carry-cost on what stays on the shelf longer than usual."

## Threshold cliff with a near-baseline growth rebate

The cliff math is even sharper on growth rebates because the baseline is fixed and the rate stack often has multiple tiers. A distributor at 9.5% growth versus a 10% threshold (with retroactive treatment) faces a steeper cliff than a similar volume situation, because growth rebates often have 3–4 tiers stacked tightly.

## When to apply

Apply this framework whenever the user has a cumulative-retroactive program with 30+ days left in the program year and YTD purchases trending within 7% of a threshold. The specialist surfaces the near-miss window proactively, even if the user didn't ask.

## Common mistakes

- **Computing the cliff on a tier-by-tier program.** Tier-by-tier has a small cliff. Don't trigger an emergency push on a structure that doesn't have a meaningful cliff.
- **Pushing purchases that become slow movers.** A $50K push that turns into $30K of dead stock destroys more value than the rebate adds.
- **Letting the vendor change the threshold mid-year.** Some programs allow the vendor unilateral threshold adjustments. Read the program; flag this risk if present.
