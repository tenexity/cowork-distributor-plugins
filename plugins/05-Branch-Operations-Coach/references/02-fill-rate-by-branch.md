---
title: Fill rate at the branch level
type: technique
category: service
confidence: High
source: Tenexity field experience; HARDI service-level benchmarks
date_added: 2026-05-18
related: [01-daily-counter-pulse, 04-back-order-triage, 07-vendor-allocation-impact-on-branch]
tags: [fill-rate, line-fill, order-fill, service-level, hardi]
---

# Fill rate at the branch level

Fill rate is the single best one-number read on a branch's service. Two definitions matter and they tell different stories. Line fill is the percentage of order lines shipped complete on first request; order fill is the percentage of whole orders shipped complete. Line fill is the operating number — what the warehouse is actually doing on every pick. Order fill is the customer-facing number — what the contractor experiences when a 30-line order arrives short by two lines.

## The math

Both numbers compute off a defined period — a day, a week, a month — and a defined denominator.

```
Line fill = lines shipped complete on first request / total lines requested
Order fill = orders shipped complete on first request / total orders requested
```

A branch with 480 order lines yesterday and 446 shipped complete ran 93% line fill. The same branch with 92 orders and 71 of them shipping complete ran 77% order fill. The gap between the two is structural — 7% of lines missed, distributed across 23% of orders, because partial misses concentrate on multi-line orders.

## What good looks like

For HVAC and plumbing wholesale, the working targets at a healthy branch:

- **Line fill: 94%+** as a daily working target. 96%+ on A-tier SKUs. Below 92% on any given day is a triage signal.
- **Order fill: 80–85%** as a daily working target, given typical multi-line order patterns. Below 75% is concerning.

These are field-typical from HARDI Profit Report and Tenexity branch reviews — every branch's actual target is set by its customer mix and category exposure. A branch heavy on commodity copper to service techs sees different fill-rate behavior than a branch heavy on equipment to GCs.

## How to read a daily fill-rate report

A useful daily report shows line fill and order fill, broken out by category, by customer tier, and ideally by reason code on the misses. The branch manager reads it in this order:

1. **Top-line.** What's overall line fill today, and how does it compare to the trailing 7-day average? A 2-point dip is a trend signal; a 5-point dip is an event.
2. **Category breakdown.** Which categories are dragging? Equipment misses are usually vendor allocation or supply chain; service-parts misses are usually local stocking discipline; commodity misses are usually a hot day on copper or PEX.
3. **Customer tier breakdown.** Are the misses landing on Tier-1 customers? A 92% line fill with no Tier-1 hits is different from a 92% line fill where every Tier-1 was hit twice.
4. **Reason codes on misses.** "Out of stock at this branch" vs "vendor back-order" vs "transfer in progress" vs "credit hold" each trigger a different action. A reason-code-blank report is half useful; the manager pushes the warehouse and the buyers to code every miss.

## The common causes and what to do about each

Four causes drive most fill-rate misses at a branch.

**Vendor allocation or back-order.** Manufacturer can't supply. Branch manager flags to outside reps, considers substitutes if equivalent SKUs exist, plans the customer communication. Not a branch-discipline issue; a supply-chain issue.

**Stocking miss at this branch.** SKU was below reorder point and nobody caught it. The fix is the reorder-point review with the buyer for the affected category. Repeated misses on the same SKU is a reorder-point that's set too low.

**Sister-branch availability not pulled.** SKU was at zero on hand at this branch but eight on hand at the sister branch and nobody initiated the transfer. The fix is the counter rep's transfer-check discipline and the branch's transfer-cost guardrails (see entry 8).

**Credit hold.** Customer's order didn't ship because they're past due. Operating fill rate is technically intact; customer experience is a miss. The fix isn't at the branch — it's the AR coordination — but the branch sees the customer reaction.

## Why the manager runs this daily

Fill rate compounds. A 95% receiving accuracy compounds to a 92% counter accuracy compounds to an 89% customer-facing fill rate over the chain. Small losses at each step multiply. The branch that runs a daily fill-rate read catches the slip in the week it starts; the branch that runs a monthly read catches it after a month of customer attrition.
