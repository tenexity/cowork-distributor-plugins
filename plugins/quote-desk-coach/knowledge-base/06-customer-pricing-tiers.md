---
title: Customer pricing tiers and matrix application
type: framework
category: pricing-systems
confidence: High
source: Tenexity field experience across P21, Eclipse, SX.e matrix-pricing modules
date_added: 2026-05-18
related: [03-margin-guardrails-for-quote-desk, 07-quote-escalation-decisions, 09-quote-follow-up-cadence]
tags: [matrix-pricing, contract-pricing, customer-tier, walk-in, override]
---

# Customer pricing tiers and matrix application

Every distributor's pricing system is some combination of contract pricing (negotiated rates for named customers on named SKUs), matrix tiers (rule-based pricing by customer class × product class), and walk-in default (counter retail). The quote-desk rep's job is to read the customer's tier correctly, apply the matching matrix, and override only with discipline. The reps who memorize tier rules quote in 30 seconds; the reps who don't quote in five minutes and apply the wrong matrix half the time.

## The four common tiers

**Contract pricing.** Specific customers, specific SKUs (often a category, sometimes a parts list), negotiated rate locked for a term — typically 12 months with a 60-day price-change notice. Lives in the ERP under the customer's pricing record. The rep does not override contract pricing without sales-leader sign-off; the contract is a written commitment and breaking it on a single quote can void the term. Contract customers typically run 60–75% of an outside rep's named book and 30–40% of branch revenue.

**Tier 1.** Top 20–25 customers by revenue or strategic value. Best matrix the distributor offers — typically 10–15 points off list on commodity, 5–8 points off on specialty, freight discretion (often included on $1,000+ orders), and NET 30 terms. The Tier-1 list is reviewed quarterly by sales leadership and the names rarely change between reviews.

**Tier 2.** Mid-tier matrix customers — established contractors with a credit line, a regular order pattern, and decent margin contribution. Standard matrix — typically 5–10 points off list, freight by branch policy, NET 30 standard. These customers make up the bulk of the quote-desk work. Most multi-line RFQs are Tier-2.

**Walk-in / counter retail.** Anyone without an account, an account with a credit hold, a new customer not yet matrix-classified, or a one-time job. Full list price, cash or credit card, FOB origin. Walk-in is the price floor — if a customer is at walk-in pricing on a $5,000 order, the rep flags it for the sales leader to evaluate whether the customer earns a Tier-2 application.

## How to read a tier when it's unclear

Three signals usually settle it within 60 seconds:

1. **ERP customer record.** The customer's pricing class is usually a 2- or 3-character code (CT1, CT2, CTR, CON for contract). If the rep is unsure, the ERP record is the first stop.
2. **Outside rep ownership.** If the customer has a named outside rep in the ERP, they're at least Tier 2 and often Tier 1 or contract. Walk-in customers don't have named reps.
3. **Order history pattern.** A customer with 40 orders in the trailing 12 months and a steady mix is established; a customer with one order eight months ago is functionally walk-in until proven otherwise.

If after 60 seconds the tier is still unclear, the rep applies Tier 2 as a safe default and flags it for the outside rep to confirm. Never default to Tier 1 — over-discounting a walk-in is a contribution leak the customer learns to expect.

## When to override the matrix

Three situations warrant an override; everything else stays inside the matrix.

1. **Competitive-meet.** Contractor produces a competing quote at a specific price. Rep matches or comes within 1–2% and documents the competitor name and quoted price in the quote notes. Without documentation, the override is invisible to the monthly margin review.
2. **Volume bump on a project bid.** A Tier-2 customer brings a $50K project — the matrix says 22%, but the project is at-risk against Ferguson and the rep wants to come in at 17%. Override allowed with sales-leader approval; documented with the reason ("project bid, multi-vendor competition, $50K dollar value, strategic to keep").
3. **Loss-leader on a relationship account.** A Tier-1 customer asks for cost-plus-2% on one commodity line where the rep is making margin on the other 12 lines. Override allowed; the loss-leader is documented and the blended margin on the order is what matters.

What is not a legitimate override: "customer asked nicely," "they always push back," "I want to win this one." Those overrides hide in the data and surface as a margin slip nobody can explain.

## The override-reason field

If the ERP has an override-reason dropdown (P21 and Eclipse both support it), use it. Free-text "see notes" is invisible to the monthly review; "competitive-meet, Ferguson $4,180" is searchable and accountable. Discipline at the quote-desk shows up in the override-reason data three months later.
