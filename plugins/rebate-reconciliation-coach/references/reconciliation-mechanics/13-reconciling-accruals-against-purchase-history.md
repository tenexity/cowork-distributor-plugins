---
title: Reconciling Accruals Against Purchase History
type: technique
category: reconciliation-mechanics
confidence: High
source: Tenexity field experience
date_added: 2026-04-26
related: [02-accrual-vs-cash-treatment, 05-volume-rebate-structure, 11-multi-tier-rebate-calculation, 12-reading-a-rebate-program-summary, 20-rebate-reconciliation-summary-template]
tags: [reconciliation, accrual-gap, purchase-history, vendor-statement, drill-down]
---

# Reconciling Accruals Against Purchase History

> The core reconciliation workflow. Compute earned-rebate from the distributor's purchase history using the program math. Compare to the vendor's accrual statement. Where they differ, drill down to identify whether the gap is in the qualifying-purchase base, the program-math variant, or a calculation error. Most gaps fall into three patterns.

## What the user pastes

To run a reconciliation, the specialist needs three inputs:

1. **The program summary** (see entry 12 — eight data points extracted)
2. **The vendor's accrual statement** for the period — usually a column showing accrued YTD, paid YTD, balance
3. **The distributor's purchase history** for the same period — qualifying purchases by month, with detail on returns, drop-ship, SPA shipments, and any other exclusion category

If any of the three is missing or incomplete, the specialist asks for it explicitly rather than running a partial reconciliation.

## The four-step reconciliation

### Step 1: Reconcile the qualifying-purchase base

Compute the distributor's qualifying purchases per the program definition. Compare to the vendor's qualifying-purchase base (visible on most accrual statements as the column the rate is multiplied against).

If they don't match, **stop and reconcile the base before the rebate.** The gap is in the denominator, not the rate. Common causes:

- Returns / credit memos: vendor includes some, distributor includes others
- Drop-ship: vendor categorises differently
- Product family inclusions: a SKU was reclassified mid-year
- Timing: vendor uses ship date, distributor uses invoice date — at month boundaries this can shift purchases between periods

### Step 2: Apply the program math three ways

Using the qualifying-purchase base now agreed, compute the earned rebate per Method 1 (tier-by-tier), Method 2 (cumulative-retroactive single rate), and Method 3 (rate stacking) — see entry 11.

Whichever of the three matches the vendor's earned amount within rounding (±0.5%) is the variant the vendor's system is using. If none matches, the variant is in dispute and the specialist surfaces this.

### Step 3: Reconcile the cash receipts

Separate from the earned-rebate reconciliation. Look at the cash actually received YTD. Compare to the payment-timing schedule from the program.

- If cash YTD = $0 and the program pays annually in February, that's expected — not a gap.
- If cash YTD < expected per the schedule, escalate as a payments issue, not a calculation issue.

### Step 4: Surface the leakage

For each gap identified:

- Size in dollars
- Identify the type (base / variant / calculation / payment)
- Determine recoverability (within claim window? supported by documentation?)
- Recommend the action (file claim, escalate, ignore, restate)

## The three most common gap patterns

After running this on enough distributor reconciliations, the same patterns recur:

### Pattern A: timing-driven base mismatch

Distributor uses invoice-date qualifying purchases; vendor uses ship-date. Discrepancy is small per period (typically <1%) but creates a YTD gap that surfaces at quarter-ends and especially at year-end. Easy to resolve once the timing convention is matched.

### Pattern B: variant ambiguity

Tier-by-tier vs. cumulative-retroactive disagreement, often visible as a 2×+ gap on multi-tier programs. The fix is reading the program document carefully and getting written confirmation from the vendor on which variant is in effect. Often surfaces a contract-amendment opportunity.

### Pattern C: SKU-classification drift

A product family was reclassified at the vendor's catalogue level but the distributor's purchase categorisation didn't update. Visible as one specific category being miscounted in the qualifying-purchase base. The fix is updating the SKU classification table on both sides.

## When a reconciliation is "complete enough to file"

A reconciliation is ready to take to the vendor when:

- All three input documents are present
- The qualifying-purchase base is reconciled or the disagreement is documented and dollar-sized
- The program-math variant is identified or the disagreement is documented
- The earned-rebate computation is shown step-by-step
- The dollar gap is sized and categorised

A reconciliation that is "complete enough to file" is not "complete enough to publicly contest." The specialist's output is the input to the controller's review — not a final judgment.

## When to apply

This is the technique the specialist runs on every multi-program reconciliation. The output feeds directly into the reconciliation summary template (entry 20) and, where leakage is found, into the claim email template (entry 21).

## Common mistakes

- **Reconciling the rebate without first reconciling the base.** Garbage in, garbage out. Always verify the qualifying-purchase number first.
- **Computing only one variant.** Always run all three methods until the matching one is identified. The rate is one input among several.
- **Treating timing differences as errors.** Some gaps are conventional differences, not errors. Identify the convention before contesting.
