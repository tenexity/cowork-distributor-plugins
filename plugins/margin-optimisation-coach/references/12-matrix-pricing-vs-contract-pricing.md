---
title: Matrix Pricing vs Contract Pricing
type: framework
category: pricing-policy
confidence: High
source: Tenexity field experience across P21 / Eclipse / SX.e pricing structures
date_added: 2026-05-18
related: [05-map-enforcement-and-margin, 06-pass-through-pricing-decisions, 09-quote-desk-margin-guardrails, 10-customer-margin-profiling]
tags: [matrix-pricing, contract-pricing, pricing-systems, override-discipline]
---

# Matrix Pricing vs Contract Pricing

**TL;DR:** Matrix pricing is rule-based: customer tier × product class → discount or margin target. Contract pricing is one-off: a named customer, a named SKU, a fixed price. Most distributors run both. The failure mode is using contract pricing as a catch-all for everything matrix didn't cleanly handle — that's how blended margin quietly erodes over years. Contract pricing should be the exception, not the default.

## What each one does well

**Matrix pricing fits:**
- Most customers across most categories
- Pricing logic that follows a rule (tier discount, category margin target, volume break)
- Customer mix that changes over time without manual repricing
- Pass-through pricing — change the matrix once, all customers move

**Contract pricing fits:**
- National accounts with negotiated multi-SKU agreements
- Large project bids with locked pricing for a defined period
- Customers whose pricing logic genuinely doesn't fit the matrix (e.g., a service-only book on a single line)
- One-off competitive defends with a documented effective date and expiration

## The contract-drift failure mode

The pattern that kills blended margin:

1. A customer asks for a price on a SKU that the matrix can't quite hit. Rep enters a contract price to get the deal.
2. Contract price has no expiration. ERP doesn't prompt review.
3. Vendor passes through a 4% cost increase. Matrix-priced customers get the increase automatically. The contract customer doesn't — contract was set at the old cost and never updated.
4. Six months later, another rep needs to quote that customer on a different SKU. ERP shows existing contract pricing. Rep extends the same logic to the new SKU. Contract scope creeps.
5. Eighteen months later, this customer is on contract pricing across half their categories, at margin levels nobody remembers setting, and the next vendor cost increase doesn't pass through to them either.

Result: a customer that was at 22% blended margin is at 14%, the slip happened gradually, nobody triggered the alarm, and the data only shows up in the quarterly customer-margin review.

## The audit pattern

Every quarter, pull:

| Audit | What to look for |
|-------|------------------|
| Contracts with no expiration date | All of them should have one. None should be open-ended without review. |
| Contracts older than 12 months | Set at what cost? Has cost moved? If yes, contract margin is below target. |
| Customers with contract pricing on more than 30% of their SKUs | Should they be on a matrix tier instead? Contract scope creep is real. |
| Contracts at margin below the yellow-zone guardrail | Override should never persist as a contract. Reset. |
| Contracts with no project / RFQ / customer-letter source documentation | If you can't find why the contract was set, it shouldn't be active. |

A typical mid-size distributor pulls back 0.5–1.5 points of blended margin from a clean contract audit. Recurring 200–600 basis points on $10–20M of contract-priced revenue.

## The migration path back to matrix-clean

When contract scope has crept too far, the migration plan:

1. **Identify the customers on contract for >30% of SKUs.** Aim for ≤10% as a target.
2. **For each, model what their margin would look like on the appropriate matrix tier** (often a custom tier slot — Tier 1A, 2A, etc. — for legitimately-better-than-standard but rule-based pricing).
3. **Propose the tier as the customer's renewal pricing structure** at next QBR or contract anniversary.
4. **Sunset legacy contracts with a 60–90 day notice.** Don't just terminate; convert.
5. **Block new contract-pricing entries below a certain authorisation level** at the ERP. Only branch managers and above can create new contracts.

## When contract pricing genuinely fits

Don't migrate everything. Contract pricing is the right tool for:

- National accounts with signed agreements requiring locked pricing
- Multi-month project bids where the customer has built the cost into their bid
- Strategic accounts where matrix pricing genuinely can't reflect the negotiated terms

For these, the contract is a strategic asset. For the rest, it's drift.

## What to ask the user when this comes up

- "What percentage of your revenue runs through contract pricing vs matrix?"
- "Does your ERP enforce expiration dates on contracts?"
- "When was your last contract audit, and what did it surface?"
- "Who can create a contract-pricing entry — counter, inside, manager, or above?"

## ERP-specific notes

- **P21:** Strong matrix capability; contract pricing via "customer-specific pricing" or "contract" records. ERP can require expiration dates if configured.
- **Eclipse:** Pricing matrix is robust; contract pricing through "customer parts" or "customer pricing." Less out-of-box enforcement on contract aging.
- **SX.e / Infor:** Matrix and contract both supported; configuration discipline varies.
- **Agility / DDI:** Matrix-heavy by design; less common to have sprawling contract pricing.

## Boundary

Contract migration is a customer conversation, not a pure ERP change. The math case is one thing; the relationship case is another. The coach can build the case and structure the migration plan; the customer-facing conversation lives with the sales lead and the account owner.

## Related entries

- `05-map-enforcement-and-margin` — contract pricing below MAP is a flag
- `06-pass-through-pricing-decisions` — contract customers are where pass-through gets hard
- `09-quote-desk-margin-guardrails` — contracts bypass the guardrail; this is the cleanup
- `10-customer-margin-profiling` — contract drift surfaces in the customer profile
