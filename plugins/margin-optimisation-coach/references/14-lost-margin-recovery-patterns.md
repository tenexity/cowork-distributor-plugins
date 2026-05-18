---
title: Lost-Margin Recovery Patterns
type: framework
category: margin-recovery
confidence: High
source: Tenexity field experience; common diagnostic patterns across pilots
date_added: 2026-05-18
related: [04-vendor-program-impact-on-margin, 09-quote-desk-margin-guardrails, 11-substitution-economics, 12-matrix-pricing-vs-contract-pricing, 13-freight-as-margin-line]
tags: [margin-recovery, leak-patterns, diagnostics, remediation, margin-review-start, review-my-margins, margin-leak-screen]
---

# Lost-Margin Recovery Patterns

**TL;DR:** Across every margin review Tenexity has run, the same seven patterns explain most of the slip. They are: stale contracts, override drift, unclaimed rebates, freight under-recovery, returns slack, terms cost not loaded, and MAP violations on quote tools. Screen for all seven on every review. Order of magnitude: 150–500 bps of blended margin sits in these patterns at most mid-size distributors.

## The seven patterns

### 1. Stale contract pricing

**Signal:** Customers with contract pricing entries older than 12 months, particularly on categories where vendor cost has moved.
**Recovery action:** Quarterly contract audit (see entry 12). Migrate to matrix tier; set expiration; review at QBR.
**Typical magnitude:** 50–150 bps of blended margin on contract-priced revenue, recurring annually.

### 2. Override drift below guardrails

**Signal:** Yellow-zone overrides as a percentage of total quotes climbing quarter over quarter; specific reps or specific customers with override rates 3× peer average.
**Recovery action:** Override-reason-code report, weekly review. Tighten green/yellow boundary if yellow has become de facto target (see entry 9).
**Typical magnitude:** 30–80 bps of blended margin once override discipline tightens.

### 3. Unclaimed rebate / SPA accruals

**Signal:** Vendor program tier shortfalls in the last 2 weeks of a quarter; SPA claims older than 30 days not filed; co-op spend below allowance.
**Recovery action:** Weekly SPA filing review; quarterly tier-pacing report 2 weeks before close; annual co-op reconciliation (see entry 4). This is the Rebate Reconciliation Coach's core territory.
**Typical magnitude:** 50–200 bps of realised margin, often more on distributors who don't reconcile.

### 4. Freight under-recovery

**Signal:** Freight recovery rate below 60%; free-delivery threshold unchanged for 3+ years; long-route customers absorbed by branch.
**Recovery action:** One-week sample diagnostic; tune free-delivery threshold; surface long-route customers; renegotiate freight terms with the largest absorbers (see entry 13).
**Typical magnitude:** 30–80 bps of blended margin.

### 5. Returns processed at full credit on damaged or used goods

**Signal:** Returns dollar volume disproportionate to sales (>3% of sales is high for wholesale); return reason codes dominated by "customer's call" rather than spec mismatch; same customers triggering returns repeatedly.
**Recovery action:** Returns audit — sample 20 recent returns and check restocking fee application, damage assessment, and return-window adherence. Restocking-fee policy enforcement.
**Typical magnitude:** 20–60 bps of blended margin.

### 6. Credit / terms cost not loaded into customer margin

**Signal:** Customer profitability reports running on invoice GM with no terms adjustment; net-60 and net-90 customers shown at the same margin as net-30.
**Recovery action:** Add a terms-cost line to customer-level margin reports (see entry 10). Tighten or surcharge slow-pay customers. Stop offering net-60 to customers who don't earn it.
**Typical magnitude:** 20–50 bps of blended margin on the bottom-half customer book where terms cost concentrates.

### 7. MAP-floor violations on online quote tools

**Signal:** Branded equipment SKUs showing below-MAP pricing on customer portals; manufacturer MAP notice or warning in last 12 months; price scraper indexes catching distributor prices.
**Recovery action:** Tier-gate portal pricing; remove branded SKUs from public-side display; sample weekly to confirm (see entry 5).
**Typical magnitude:** 10–40 bps direct margin impact, plus the much-harder-to-size risk of manufacturer tier penalty or allocation loss.

## How to run the screen

The recovery framework is most useful as a one-page screen the coach runs at the start of any margin review.

1. **Score each of the seven patterns Green / Yellow / Red** based on the signals above.
2. **Estimate the dollar magnitude** of any Yellow or Red flag using the typical ranges and the distributor's revenue base.
3. **Order by recoverable dollars, not by ease.** The biggest leak is usually the right place to start, even if it's harder.
4. **Time-box the recovery action.** Each pattern has a 30/60/90-day plan; don't try to fix all seven simultaneously.

## A worked example (illustrative)

A $25M distributor with a screen showing:
- Stale contracts: Red (audit overdue, $8M of contract revenue)
- Override drift: Yellow (override rate 22%, peer benchmark 15%)
- Unclaimed rebates: Yellow ($85K of SPA not filed YTD)
- Freight: Yellow (recovery rate 58%)
- Returns: Green
- Terms cost: Yellow (no terms loading in reports)
- MAP: Green

Estimated recoverable margin: 200–350 bps annually = $500K–$875K. Prioritise contracts first, rebates second, freight third — those are the three biggest movers. Override drift and terms-cost loading run in parallel as discipline work.

## What to ask the user when running this screen

- "Which of these seven have you reviewed in the last 12 months?"
- "Are any of these tracked in a dashboard or report you look at monthly?"
- "Of the seven, which one do you suspect is biggest in your business?"

The third question matters. Most distributors have a gut sense of where their leak is. Use it to anchor the screen, then run the math.

## Boundary

The screen surfaces the patterns. Implementing recovery requires the user, their team, and often an ERP-side configuration change. The coach can build the diagnostic and the action plan; the execution sits in your business.

## Related entries

- `04-vendor-program-impact-on-margin` — pattern #3 in depth
- `09-quote-desk-margin-guardrails` — pattern #2 in depth
- `11-substitution-economics` — adjacent recovery lever, not in the seven but worth a separate look
- `12-matrix-pricing-vs-contract-pricing` — pattern #1 in depth
- `13-freight-as-margin-line` — pattern #4 in depth
