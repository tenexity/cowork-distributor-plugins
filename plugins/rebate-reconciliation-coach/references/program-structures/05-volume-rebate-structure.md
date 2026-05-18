---
title: Volume Rebate Structure
type: framework
category: program-structures
confidence: High
source: Tenexity field experience; HARDI program-design surveys
date_added: 2026-04-26
related: [10-threshold-cliff-math, 11-multi-tier-rebate-calculation, 13-reconciling-accruals-against-purchase-history]
tags: [volume-rebate, tier, threshold, cumulative, retroactive, percentage-of-cogs]
---

# Volume Rebate Structure

> The most common rebate program in HVAC and plumbing. The distributor earns a percentage of purchase value once cumulative purchases cross one or more thresholds during the program year. The math has two important variants — tier-by-tier and cumulative-retroactive — and missing which one applies is the most expensive reconciliation error in the trade.

## What it pays on

A volume rebate pays a percentage of qualifying COGS during the program year. "Qualifying" almost always excludes:

- Returns and credits
- SPA-priced shipments (those carry their own pricing structure)
- Drop-ship freight
- Parts purchased through specific exclusion categories listed in the program (often: tools, accessories, consumer-direct items)

The denominator the rebate is computed on is **net qualifying purchases**. The first reconciliation question is always: does the vendor's accrual base match the distributor's qualifying-purchase calculation?

## The two variants

### Tier-by-tier (incremental)

Each tier pays its own rate on the dollars within that tier only.

Example program:

| Tier | Threshold (annual qualifying purchases) | Rate |
|---|---|---|
| 1 | $0 – $2,000,000 | 0% |
| 2 | $2,000,001 – $3,500,000 | 1.5% |
| 3 | $3,500,001 – $5,000,000 | 2.5% |
| 4 | $5,000,001+ | 3.5% |

A distributor who finishes the year at $4.2M earns:

- Tier 2: ($3.5M − $2.0M) × 1.5% = $22,500
- Tier 3: ($4.2M − $3.5M) × 2.5% = $17,500
- **Total: $40,000**

### Cumulative-retroactive

Once a threshold is crossed, the higher rate applies to **every dollar from $0**, not just dollars above the threshold.

Same program structure, same $4.2M annual purchases, cumulative-retroactive treatment:

- $4.2M × 2.5% (the rate for the tier reached) = **$105,000**

Same purchases, **2.6× the rebate**. The structural variant matters more than any other input.

## How to tell which variant applies

The program summary will use one of these phrasings:

- **Tier-by-tier:** "earns X% on incremental purchases above $Y," "rate applies to the band," "tiered incremental rates"
- **Cumulative-retroactive:** "earns X% on total qualifying purchases when the threshold is reached," "rate applies retroactively from dollar one," "single rate per achieved tier"

If the language is ambiguous, ask the vendor rep in writing for confirmation before computing. A misread on this is a 50–60% error in either direction.

## Common reconciliation errors

1. **Rate mismatch.** Vendor accrues at the program rate but the program changed mid-year (new tier added, rate adjusted). Always confirm the active program document.
2. **Base mismatch.** Vendor includes returns or excludes a product family the distributor thinks is included. Reconcile the qualifying-purchases base before reconciling the rebate calculation.
3. **Variant mismatch.** Vendor accrues tier-by-tier, distributor expects cumulative-retroactive (or vice versa). The cleanest test: compute both and see which one matches the vendor's accrual figure within rounding.
4. **Annualisation timing.** Vendor accrues monthly proportionally rather than waiting for the threshold to be crossed. This changes when the rebate hits the books but not the year-end total.

## When to apply

Apply this framework on every program where the user describes the rebate as paid on "annual purchase volume," "purchase tiers," or "growth over a threshold." If the program description says "growth over prior year," that's a growth rebate (entry 06) — different structure.

## Output the specialist produces

Per program: the structural variant identified, the qualifying-purchase base reconciled, the earned amount computed two ways (program math and vendor's accrual math), the gap if any, and the specific data point the gap points to.
