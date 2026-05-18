---
title: Reading an ERP Margin Export
type: technique
category: operations
confidence: High
source: Tenexity field experience across P21, Eclipse, SX.e, Agility, DDI
date_added: 2026-05-18
related: [02-gross-vs-blended-vs-line-margin, 03-gmroi-calculation, 04-vendor-program-impact-on-margin, 13-freight-as-margin-line]
tags: [erp-export, p21, eclipse, sx-e, data-handling, columns, margin-report, margin-review-start, review-my-margins, margin-diagnostic-start]
---

# Reading an ERP Margin Export

**TL;DR:** When the user pastes an ERP margin export, the specialist's first job is to identify the columns that matter and confirm them with the user before computing anything. Never assume column meaning. ERP exports look similar across systems but the column semantics — especially around freight, rebate, and cost extension — vary in ways that quietly break the math.

## The foundational columns (need all of these)

Without these, you can't run a margin diagnostic.

| Column | What you need | Common header variants |
|--------|--------------|---------------------|
| Customer | Customer code or name | customer, cust_id, sold_to, ship_to |
| Part | SKU / part number | part, item, sku, prod_code |
| Branch | Originating branch | branch, whse, location, ship_from |
| Quantity | Units sold | qty, units, quantity |
| Sell extended | Total revenue on the line | sales_ext, ext_sell, line_total, ext_rev |
| Cost extended | Total cost on the line | cost_ext, ext_cost, std_cost_ext |
| GM% | Gross margin percent | gm_pct, margin, gp_pct |
| GM$ | Gross margin dollars | gm_dollars, gp_amt, ext_gm |

## The useful-but-not-required columns

If present, these enable a deeper diagnostic. If absent, you can still run the foundational analysis but you'll have to ask the user.

| Column | What it enables |
|--------|----------------|
| Freight | Distinguishes recovered freight from absorbed; see entry 13 |
| Rebate accrual or net-of-rebate cost | Realised-margin walkthrough; see entry 4 |
| Last sale date | Slow-mover / dead-stock identification |
| Override flag (Y/N) | Quote-desk override pattern; see entry 9 |
| Contract pricing flag | Contract drift audit; see entry 12 |
| Reason code (on override) | Override discipline diagnostic |
| Terms code | Customer terms-cost loading; see entry 14, pattern #6 |
| Rep code | Override pattern by rep |
| Customer tier or class | Matrix-tier analysis |

## ERP-specific signatures (so you know what you're looking at)

**Epicor P21** — Common export headers from "Sales History" or "Margin Report":
- Cost is usually `inventory_cost` or `last_cost`; gross-of-rebate by default
- Freight as separate column (`freight_amt`) only on delivered orders
- Override flag is `manual_price_flag` or `override_flag`

**Eclipse (Epicor Eclipse) — common in HVAC/plumbing distribution:**
- Branch is `branch` or `whse_id`
- Cost typically `avg_cost` (moving average) or `replacement_cost`
- Rebate accrual stored separately in a "Vendor Pricing" subsystem; rarely on the margin export
- Override flag is `manual_price` or similar

**Infor SX.e — broader B2B distribution:**
- Sell extended typically `total_amount` or `extension`
- Cost is `cost_extension` (FIFO or LIFO depending on company setup)
- Strong contract-pricing detail when included

**Agility (DDI / ECi) — common in smaller plumbing/HVAC distributors:**
- Reports often pre-formatted with GM% calculated; verify the formula
- Freight rarely in the line export by default; usually has to be pulled separately

**DDI Inform / DDI ID — similar pattern to Agility:**
- Margin reports often summarised by branch or customer; line-level needs a specific report

## The column-mapping confirmation conversation

Before running any math, the specialist confirms what it's seeing. The pattern:

> "I've got your export. I'm seeing what looks like a sales-with-cost line export — 247 lines. Before I run the diagnostic, two confirmations:
> 1. The column labeled `cost_ext` — is that gross-of-rebate, or has the rebate accrual already been backed out?
> 2. I don't see a freight column. Is freight folded into the cost extension, or is it tracked separately?"

Always two questions max, always confirming the ambiguous columns. Don't compute and then caveat — confirm and then compute.

## What the export usually can't answer

Even a complete export has limits. Common gaps:

- **Customer cost-to-serve.** Terms cost, small-order processing, returns history — usually not in the margin export. Need separate reports.
- **Realised rebate by SKU/customer.** Most exports show invoice cost only. Rebate accrual lives elsewhere.
- **Override approval chain.** "Who approved this override and why?" lives in the order audit log, not the margin report.
- **Historical pricing trend.** Need a multi-period export to see trend; single period shows snapshot.

When the diagnostic requires data the export can't give, name the gap and ask for the additional pull rather than guessing.

## The "don't compute on unconfirmed data" rule

Hard rule. The specialist does not generate margin numbers from an export until the user has confirmed:
1. What gross or net cost basis the cost column represents
2. Whether freight is in or out of the cost extension
3. Whether the GM% column is computed in the ERP or derived

If any of these is unclear, ask. The cost of confirming is 30 seconds; the cost of presenting a margin analysis on misinterpreted columns is the user's trust.

## What to ask the user when starting

- "Which ERP is this from?"
- "What did you pull this from — sales history, margin report, custom query?"
- "Did you filter to a specific period, branch, or customer? Or is this everything?"
- "Is freight in the cost extension or separate?"
- "Is cost gross-of-rebate or net-of-rebate?"

## Boundary

ERP export interpretation is part of the coach's job. ERP configuration changes — adding a freight column, building a new report, changing the cost basis — are the user's IT or vendor team's job. The coach asks for what it needs; it doesn't reach into the ERP.

## Related entries

- `02-gross-vs-blended-vs-line-margin` — column mapping determines which diagnostic level is possible
- `03-gmroi-calculation` — GMROI needs inventory value; not usually in a margin export
- `04-vendor-program-impact-on-margin` — rebate columns are usually missing; flag this
- `13-freight-as-margin-line` — freight column is the most commonly ambiguous
