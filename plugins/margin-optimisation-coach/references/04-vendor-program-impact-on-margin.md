---
title: Vendor Program Impact on Realised Margin
type: principle
category: vendor-programs
confidence: High
source: Tenexity field experience; rebate-reconciliation coach cross-reference
date_added: 2026-05-18
related: [01-working-capital-framing, 02-gross-vs-blended-vs-line-margin, 14-lost-margin-recovery-patterns]
tags: [rebates, spa, coop, mdf, realised-margin, vendor-programs]
---

# Vendor Program Impact on Realised Margin

**TL;DR:** The realised margin on a SKU is almost never the invoice margin. It is invoice margin plus volume rebate, growth rebate, SPA back-end, and co-op/MDF contribution — minus any unfunded freight or terms cost. If you only look at the invoice line, you are systematically understating profitability on the lines that earn the most and overstating it on the lines that don't.

## The walk from invoice to realised margin

A worked example. Take one line: 50 units of a Bradford White water heater at $620 sell, $510 invoice cost. Invoice GM = 17.7%.

Now layer the programs:

| Step | Effect | Cumulative GM% |
|------|--------|----------------|
| Invoice line | $620 sell, $510 cost | 17.7% |
| Volume rebate (Q2 tier, 3.0% on category) | −$15.30/unit cost | 20.2% |
| Growth rebate (1.5% on incremental units over PY) | −$7.65/unit cost (on the incremental portion) | 21.4% on incremental only |
| SPA back-end claim (project-specific, $40/unit) | −$40/unit cost | 27.8% on the SPA-eligible units |
| Co-op contribution toward sales rep co-travel | Doesn't touch this line; sits as an expense offset | No effect on line margin |
| Unfunded outbound freight ($8/unit) | +$8/unit cost (or comes out of GM if recovered freight is under) | back to 26.5% if freight not recovered |

The headline number is 17.7%. The realised number on the SPA-eligible portion is closer to 27%. If your blended-margin reports run on invoice and never reconcile back, the SPA business looks worse than the spot business — which is the opposite of reality.

## Where each program lives in the P&L

| Program | Accounting treatment (typical) | Margin visibility |
|---------|-------------------------------|-------------------|
| Volume rebate | COGS reduction at period close (accrual) | Realised at category/vendor level, not line |
| Growth rebate | COGS reduction at period close (accrual, contingent on hitting tier) | Only realised once tier is locked |
| SPA back-end | COGS reduction per claim filed | Line-attributable if SPA claim is logged against the order |
| Co-op / MDF | Expense offset (typically marketing or sales expense) | Doesn't change product margin |
| Backhaul or freight allowance | Freight expense offset | Hits freight line, not product margin |

The two patterns to internalise: rebates compress invoice cost; co-op offsets expense lines. Mixing the two when talking about "vendor program margin" is the most common error in vendor QBRs.

## The unclaimed-program problem

The single biggest realised-margin leak Tenexity sees in the field is unclaimed SPA back-ends and growth-tier shortfalls. Common causes:

- **SPA filed late or never** — terms typically require claim within 30–90 days. Past-due claims are forfeited.
- **Growth tier missed by 2–4 weeks of run rate** — and nobody pulled the YTD pacing report mid-quarter.
- **Co-op funds left on the table** — vendor publishes quarterly allowance; distributor doesn't submit qualifying spend.
- **Tier mis-classified at registration** — distributor signed up at base tier and never moved.

Order-of-magnitude: 0.5–2.0 points of realised gross margin sit in these patterns for most $20–$50M distributors. That's $100K–$1M of annual margin recovery if discipline tightens.

## The reconciliation cadence

The Rebate Reconciliation Coach (separate plugin) handles this in detail. The summary cadence:

- **Weekly:** SPA claim filing review. Anything older than 14 days un-filed is an exception.
- **Monthly:** Volume-rebate accrual review against tier pacing.
- **Quarterly:** Growth-rebate tier check 2 weeks before quarter close. Last chance to push run rate.
- **Annually:** Co-op spend reconciliation against published allowance.

## What to ask the user when they paste an export

- "Is this gross-of-rebate, accrued, or net-realised cost? Most P21/Eclipse default exports are gross-of-rebate."
- "Do you have a vendor-program accrual report I can layer on top? Even a monthly summary by vendor is enough."
- "Are SPA back-ends in the cost extension or in a separate claim ledger?"

## Boundary

Accounting treatment of accruals is a controller decision. The coach can show the cash and margin impact of the program structure but doesn't book it. If the user wants ongoing rebate reconciliation against ERP and vendor portals, that's the Rebate Reconciliation Coach or a Tenexity paid pilot.

## Related entries

- `01-working-capital-framing` — realised margin changes the cash-conversion math
- `02-gross-vs-blended-vs-line-margin` — vendor programs are invisible at the line level by default
- `14-lost-margin-recovery-patterns` — unclaimed programs are pattern #3 in the recovery list
