---
title: Mix Rebate Structure
type: framework
category: program-structures
confidence: High
source: Tenexity field experience
date_added: 2026-04-26
related: [05-volume-rebate-structure, 13-reconciling-accruals-against-purchase-history]
tags: [mix-rebate, product-mix, category-mix, premium-tier, conversion]
---

# Mix Rebate Structure

> Pays a bonus when a target percentage of qualifying purchases falls inside a specific product subset — usually the vendor's premium tier, a new-product launch, or a strategic conversion target. Stacks on top of volume or growth rebates rather than replacing them.

## What "mix" means in a rebate context

The vendor wants the distributor's mix shifted toward specific products. Common shapes:

- **Premium-tier mix.** "If 35%+ of total qualifying purchases are in our premium-tier line, you earn an additional 1.5% on those premium-tier purchases."
- **New-product mix.** "If 10%+ of qualifying purchases are in [new product family launched this year], earn an additional 2% on the new-product purchases."
- **Conversion mix.** "If purchases in [target category] grow by 25% or more YoY, earn an additional 1% on the target category."

The rebate base is almost always the **subset of purchases that qualifies for the mix** — not the total purchase line. So a mix rebate stacks on top of the volume rebate that already covers all qualifying purchases.

## The math

**Setup:** Total qualifying purchases $4M. Premium-tier purchases $1.5M (37.5% mix). Mix threshold 35%, mix rate 1.5%.

- 37.5% mix achieved → mix rebate active
- 1.5% × $1.5M premium-tier purchases = **$22,500**

**Stacking:**

- Volume rebate at 2% on $4M total = $80,000
- Mix rebate at 1.5% on $1.5M premium = $22,500
- **Total earned: $102,500**

Mix rebates are almost always stackable — but read the program. A few programs are exclusive ("earn either the volume tier rate OR the mix rate, whichever is greater"). Read carefully.

## The leakage profile

Mix rebates leak in two specific ways:

1. **Mix calculation disputes.** What counts as "premium tier" or "target category" can drift between the program document and the vendor's accrual file. Common: a product line was reclassified mid-year, the vendor's accrual doesn't reflect the reclass, the distributor's purchases are credited to the wrong bucket.
2. **Threshold cliff.** Mix programs are often binary — hit 35% or no rebate. A distributor at 34.2% mix earns $0 of mix rebate. A distributor at 35.1% mix earns the full amount. Threshold-cliff math (entry 10) applies sharply here.

## Reconciliation steps

1. **Verify the mix definition.** Pull the product list the program says counts. Confirm against the distributor's purchase history at the SKU or product-family level.
2. **Compute the mix percentage two ways.** By dollar value (the standard) and by qualifying-purchase definition. They should match unless qualifying excludes something the mix calculation doesn't.
3. **Compute the rebate.** Once the mix threshold is confirmed achieved, apply the rate to the qualifying-mix dollar base.
4. **Reconcile against the vendor's accrual.** The most common gap: SKUs the distributor categorised as in-mix but the vendor categorised as out-of-mix. Pull the SKU list and compare.

## When to apply

Apply this framework when the user describes a rebate as paid for "hitting a mix target," "premium product participation," "new-product attach," or "category conversion." Mix rebates often appear as named programs alongside the main volume program — they're easy to miss in the initial program inventory.

## Common mistakes

- **Treating mix rebate as a separate program when it's actually a tier of the volume program.** Some vendors structure mix as an additional tier inside the main volume program rather than as a discrete rebate. Read whether the rebate sums or replaces.
- **Computing mix on revenue rather than on qualifying purchases.** Always compute on the qualifying-purchase base. Sales revenue is irrelevant to the rebate math.
- **Missing reclassifications.** If the vendor reclassified a product family mid-year, the mix calculation may need to be done with both old and new classifications and reconciled.
