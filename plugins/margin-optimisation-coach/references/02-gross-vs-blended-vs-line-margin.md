---
title: Gross vs Blended vs Line Margin
type: principle
category: foundational-mindset
confidence: High
source: Tenexity field experience; NAW margin reporting standards
date_added: 2026-05-18
related: [01-working-capital-framing, 09-quote-desk-margin-guardrails, 10-customer-margin-profiling, 15-reading-an-erp-margin-export]
tags: [gross-margin, blended-margin, line-margin, definitions, diagnostics, margin-review-start, review-my-margins, margin-diagnostic-start, where-to-begin]
---

# Gross vs Blended vs Line Margin

**TL;DR:** Most distributors talk in gross, manage in blended, and bleed at the line. Conflating the three is the single most common analytical mistake in a margin review. Diagnose in this order: line → blended → gross.

## The three definitions

| Level | Definition | Where it lives | What it tells you |
|-------|------------|----------------|-------------------|
| **Gross margin** | Total GM$ ÷ total revenue for a period at a P&L grain (company, branch, or category) | P&L | The headline number. Useful for trending. Useless for diagnosis. |
| **Blended margin** | GM$ ÷ revenue, weighted across a defined slice — a customer, a sales rep's book, a branch, a category, a vendor line | Margin reports, ERP analytics | The operating number. Tells you which slice is healthy and which is leaking. |
| **Line margin** | GM$ ÷ revenue on a single transaction line — one SKU, one quantity, one price, one customer | Quote, invoice, order detail | The decision number. Every margin leak originates here. |

## Why the distinction matters

A 24% gross margin is the sum of thousands of line decisions averaged across hundreds of customer slices. If gross drops 1 point, the question is **which slice moved and which lines inside that slice are dragging.** Gross alone can't answer that. Blended can narrow it to "the Charlotte branch's commercial book is off 2 points." Line tells you "the override flag is firing on 18% of Charlotte commercial quotes vs 6% in Atlanta — the margin slip is concentrated in 40 SKUs across 12 customers."

## The diagnostic order

Always work top-down only after you've worked bottom-up to know what to look for.

1. **Line first.** Sample 50–100 recent transaction lines from the period in question. Look for: low-GM lines, override flags, contract-pricing flags, freight under-recovery.
2. **Blended second.** Aggregate by customer, branch, rep, and vendor. Find the slice or slices where the line patterns concentrate.
3. **Gross last.** Confirm the blended findings explain the gross-margin movement. If they don't, the diagnosis is incomplete.

Doing this in reverse — starting at the gross and trying to deduce the line cause — is how distributors spend a year chasing the wrong fix. Branch managers will rationalise gross-margin drift ("commodity copper was soft this quarter") long after the actual cause has been a single rep overriding by 4 points on three large customers.

## The conflation failure modes

- **"Our margin is 24%."** Gross. Tells you almost nothing about where leak is.
- **"This customer's margin is 19%."** Blended. Better, but average can hide the line that's at 9%.
- **"This quote is at 22%."** Line. Now you can actually decide whether to release it.

When somebody says "margin" without qualifying it, the next question is always "gross, blended, or line?"

## Cross-references inside the KB

- For the level you need to understand a slice → blended (entry 10 — customer profiling)
- For the level you need to make a quote decision → line (entry 9 — quote-desk guardrails)
- For the level you report and trend → gross (entry 16 — monthly cadence)

## What to ask the user when they paste an export

- "Is this aggregated to customer / branch level (blended), or transaction-line level?"
- "Does the GM column include freight and rebate, or is it invoice-level only?"
- "Is there an override or contract-pricing flag?"

The answers determine which diagnostic order applies — and whether the report is even usable for line-level work.

## Related entries

- `01-working-capital-framing` — converts any of the three levels into cash terms
- `09-quote-desk-margin-guardrails` — line-margin discipline
- `10-customer-margin-profiling` — blended-margin diagnostic
- `15-reading-an-erp-margin-export` — column identification for each level
