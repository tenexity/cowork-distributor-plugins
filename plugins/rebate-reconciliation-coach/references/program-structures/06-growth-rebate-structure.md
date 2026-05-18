---
title: Growth Rebate Structure
type: framework
category: program-structures
confidence: High
source: Tenexity field experience
date_added: 2026-04-26
related: [05-volume-rebate-structure, 10-threshold-cliff-math, 14-identifying-threshold-near-misses, 22-growth-threshold-miss-memo-template]
tags: [growth-rebate, baseline, prior-year, yoy, growth-tier, payout-structure]
---

# Growth Rebate Structure

> Pays a percentage on the increment of current-year purchases above a baseline (usually prior-year purchases or a contractually fixed baseline). The structure rewards growth, not absolute volume — which is why a $10M distributor growing 12% earns more growth rebate than a $30M distributor growing 4%.

## The four moving parts

Every growth rebate is defined by four numbers — get them all from the program document before computing anything:

1. **The baseline.** Usually prior-year qualifying purchases. Sometimes a contractually fixed number (e.g., "$3.8M baseline" written into a multi-year deal). Sometimes a rolling 12-month figure as of a reference date.
2. **The threshold(s).** Typically expressed as a growth percentage (e.g., "5% growth," "10% growth," "15% growth").
3. **The rate(s).** Percentage paid on dollars above the baseline once the growth threshold is crossed.
4. **The base for the percentage.** This is the trap. The rate may apply to:
   - **Incremental dollars only** (dollars above the baseline)
   - **Total purchases** (cumulative-retroactive — once the growth threshold is crossed, the rate applies to all dollars including the baseline)
   - **The growth amount in dollars** (less common but exists)

The structural variant is always written somewhere in the program; the wording is rarely intuitive.

## Worked examples

**Setup:** Prior-year purchases $4.0M. Current-year purchases $4.6M. Growth = $600K (15%). Program pays 2% at 5% growth, 3% at 10% growth, 4% at 15% growth.

### Variant A: rate applies to incremental dollars only

- 15% growth threshold reached → 4% rate applies
- 4% × $600K incremental = **$24,000**

### Variant B: rate applies to total current-year purchases

- 15% growth threshold reached → 4% rate applies
- 4% × $4.6M = **$184,000**

### Variant C: rate applies to growth in dollars

- 15% growth threshold reached → 4% rate applies (same)
- Growth amount = $600K
- 4% × $600K = **$24,000** (mathematically equivalent to A in this case, but worded differently — be careful when growth is partly negative or when there are multiple tiers)

The same growth and same rate produce a 7.7× spread depending on which variant the program uses. This is where the largest unforced reconciliation errors happen in the trade.

## Why growth rebates are leakage-heavy

Three structural reasons growth rebates leak more than volume rebates:

1. **Threshold visibility lags.** The distributor often doesn't know they're 1.5% short of the next growth tier until the program year is closing — too late for sales to push.
2. **Baseline disputes.** If the prior year included a one-time large project or an SPA-priced shipment, the baseline is artificially high and harder to grow over. Distributors who don't know they can dispute the baseline accept a worse comparison.
3. **Mix shift inside the line.** A distributor whose revenue mix shifts inside the same vendor's line (e.g., from residential furnaces to commercial rooftops) might grow in dollars but be flat in qualifying purchases — depending on how the program defines qualifying.

## Reconciliation steps

1. **Confirm the baseline.** Is it last year's qualifying purchases per the vendor's records, or per the distributor's records? Ask for the vendor's number; reconcile if it differs.
2. **Confirm the threshold currently reached.** YTD growth percentage = (YTD current − YTD baseline equivalent period) / YTD baseline. Don't compare full-year baseline to YTD current.
3. **Identify the structural variant.** Compute the rebate three ways (A, B, C above) and see which matches the vendor's accrual.
4. **Project full-year.** Using the current run rate, project full-year growth and which threshold the distributor will land in. Surface near-miss windows (entry 14).

## When to apply

Apply this framework on every program where the user describes the rebate as paid on "growth," "incremental purchases over prior year," "year-over-year improvement," or "above-baseline volume."

## Common mistakes

- **Conflating volume rebate language with growth rebate language.** A program that says "paid on purchases above $4M" is a volume rebate with a fixed threshold. A program that says "paid on purchases above prior year" is a growth rebate. Read carefully.
- **Forgetting the baseline can change.** Some programs reset the baseline annually; others use a rolling 36-month average; others fix it for a multi-year deal. The baseline is part of the program contract — read it.
- **Letting sales miss the near-miss window.** If the distributor will hit 9.4% growth on current trajectory and the next tier is at 10%, the sales team needs to know in time to push. This is the highest-ROI conversation in growth-rebate management.
