---
title: Multi-Tier Rebate Calculation
type: framework
category: program-structures
confidence: High
source: Tenexity field experience
date_added: 2026-04-26
related: [05-volume-rebate-structure, 06-growth-rebate-structure, 10-threshold-cliff-math, 13-reconciling-accruals-against-purchase-history]
tags: [multi-tier, tier-calculation, cumulative, incremental, blended-rate]
---

# Multi-Tier Rebate Calculation

> A program with three or more tiers compounds the structural-variant problem. The same purchase volume can produce three different earned amounts depending on whether the structure is tier-by-tier incremental, cumulative-retroactive at the achieved tier, or a blended-rate variant. The specialist computes all three and reconciles to whichever matches the vendor's accrual.

## The three calculation methods

### Method 1: tier-by-tier incremental

Each tier pays its rate on dollars within that tier only.

| Tier | Threshold | Rate | Dollars in tier (at $4.2M) | Earned |
|---|---|---|---|---|
| 1 | $0–$2M | 0% | $2.0M | $0 |
| 2 | $2M–$3.5M | 1.5% | $1.5M | $22,500 |
| 3 | $3.5M–$5M | 2.5% | $0.7M | $17,500 |
| **Total** | | | **$4.2M** | **$40,000** |

### Method 2: cumulative-retroactive (single rate at achieved tier)

Once the highest tier reached is identified, that single rate applies to **all qualifying purchases from $0**.

- Tier 3 reached → 2.5% applies to entire $4.2M
- $4.2M × 2.5% = **$105,000**

### Method 3: cumulative-retroactive with rate stacking (less common)

Some programs apply each tier's rate to all dollars from $0, then sum. This is a less common variant — the rates are typically lower to compensate.

| Tier | Threshold | Rate | Calculation | Earned |
|---|---|---|---|---|
| 1 | $0–$2M | 0.5% | $4.2M × 0.5% | $21,000 |
| 2 | crossed $2M | 0.75% | $4.2M × 0.75% | $31,500 |
| 3 | crossed $3.5M | 1.0% | $4.2M × 1.0% | $42,000 |
| **Total** | | | | **$94,500** |

## Same volume, three different answers

For the $4.2M illustration above:

- Tier-by-tier incremental: $40,000
- Cumulative-retroactive (single rate): $105,000
- Cumulative-retroactive with rate stacking: $94,500

The spread between the highest and lowest is **2.6×**. Identifying the right method is more important than any other single decision in the reconciliation.

## How to identify the method from the program document

| Phrasing | Method |
|---|---|
| "Earns X% on incremental purchases above $Y" | Method 1 (tier-by-tier) |
| "Earns X% on the band from $Y to $Z" | Method 1 (tier-by-tier) |
| "Earns X% on total qualifying purchases when tier is reached" | Method 2 (cumulative-retroactive, single rate) |
| "Rate applies retroactively from dollar one" | Method 2 (cumulative-retroactive, single rate) |
| "Earn X% at tier 1, Y% at tier 2, Z% at tier 3, on all purchases" | Method 3 (rate stacking) |
| "Each tier rate stacks on prior tiers" | Method 3 (rate stacking) |

If the wording doesn't clearly map to one of these, **compute all three** and reconcile against the vendor's accrual. Whichever method matches within rounding is the one in effect. If none match, the dispute starts with "help me understand which method you're using."

## The bait-and-switch risk

Some programs are written in tier-by-tier language but described verbally by the vendor rep as cumulative-retroactive. The distributor signs based on the conversation and computes accruals based on the conversation; the vendor's ops team accrues based on the document; year-end reconciliation reveals a 2× gap.

The fix: always reconcile against the program document, never against the rep's verbal description. If the document and the rep disagree, get it in writing or amend the program.

## When to apply

Apply this framework on every multi-tier program. Even if the variant is "obvious," compute all three methods on a single representative period — it takes five minutes and prevents 50% of mid-year reconciliation disputes.

## Common mistakes

- **Assuming the variant carries from one program to the next with the same vendor.** Each program document stands alone. The vendor's volume rebate may be tier-by-tier; their growth rebate may be cumulative-retroactive.
- **Using a verbal description in place of the document.** Rep says "you earn 2.5% on the whole thing," document says tier-by-tier. The document wins. Always.
- **Confusing the rate stacking variant with the tier-by-tier variant.** They sound similar in casual description but differ by 2×+ in earned dollars.
