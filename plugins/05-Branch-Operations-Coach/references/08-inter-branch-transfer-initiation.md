---
title: Inter-branch transfer — initiating, accepting, pushing back
type: framework
category: coordination
confidence: High
source: Tenexity field experience; cross-reference _shared-kbs/inventory-optimisation/entries/07-branch-transfer-rebalancing.md
date_added: 2026-05-18
related: [02-fill-rate-by-branch, 04-back-order-triage, 07-vendor-allocation-impact-on-branch]
tags: [transfer, inter-branch, freight-cost, expedite, pushback]
---

# Inter-branch transfer — initiating, accepting, pushing back

Inter-branch transfers are the daily mechanism distributors use to keep fill rate up without over-buying at every branch. Done well, they let one branch's surplus rescue another branch's customer commitment for the cost of intra-network freight. Done badly, they bleed contribution at the source branch and train the destination branch to under-stock. The math is straightforward; the discipline is what separates the network that works from the one that doesn't.

The strategic framework for transfer rebalancing lives in `_shared-kbs/inventory-optimisation/entries/07-branch-transfer-rebalancing.md`; this entry is the tactical version — what the branch manager does when a transfer request hits.

## When to initiate a transfer (as destination)

The destination branch initiates when:

- A customer commitment can't be filled from local stock today and a sister branch has surplus
- The freight cost of the transfer is less than the freight cost of vendor expedite
- The transfer arrives inside the customer's need-by window
- The line carries enough margin to absorb the freight without going below floor

Quick math: a customer order of 12 Bradford White water heaters needs delivery Thursday. Branch is at 4 on hand; sister branch Charlotte has 14 surplus. Inter-branch route Tuesday and Friday — Tuesday hits, Charlotte ships 8, arrives Wednesday, ready for Thursday. Freight on the inter-branch route: $60. Alternative: vendor expedite $280, arrives Friday. Transfer wins on both cost and time.

When the math doesn't work: the line is at 12% margin and the freight is $90, dropping it to 5%. Either substitute, call the customer to delay, or let it go to a competitor — not every line is worth saving.

## When to accept a transfer (as source)

The source branch accepts when:

- The destination's need is real and customer-committed
- The source has genuine surplus, not just on-hand that's needed for local demand the next week
- The freight cost is reasonable for the dollar value of the transfer
- The local fill rate doesn't take a hit because of the transfer

A source branch that gives up its A-tier SKUs to a destination and then runs short the next week is doing the network a disservice. The source branch manager's job is to be a good network citizen and protect local fill rate — and the discipline runs both ways.

## When to push back on a transfer request

Three legitimate pushbacks:

**1. Surplus isn't real.** Destination is asking for 8 of an A-tier SKU; source has 12 but the source's trailing demand is 6/week, so 12 is two weeks of stock, not surplus. Pushback: "I can spare 3, not 8. The other 5 I'd need to replace from vendor before my next pull."

**2. Freight is structurally wrong.** Destination is across the country; the inter-branch route doesn't exist and a third-party LTL is $400 on a $600 line. The transfer doesn't pencil. Pushback: "Freight kills the math. Recommend vendor expedite at $180 instead."

**3. The same destination keeps asking for the same SKU.** Pattern — destination is under-stocked on a SKU that should be at their normal stocking level. Pushback isn't refusal; it's: "Sending 6 this time; let's get your reorder point looked at because this is the third request in a month." Then loop in the destination's buyer.

What is not a legitimate pushback: "I might need it next week." If "might" is the standard, no transfer ever happens. The standard is real demand on the source side, real commitment on the destination side, real freight math.

## How to initiate cleanly

A clean transfer request has five elements and fits in a short message:

- SKU, quantity, source branch, destination branch
- Customer name and need-by date driving the request
- Source-branch on-hand and surplus position (so the source can verify)
- Freight option preferred (regular inter-branch route vs hot-shot)
- Whether the destination has already committed to the customer or is asking conditional

Sample: "Need 8 Bradford White BTH-50-NG from Charlotte to Atlanta by Wednesday. Atlanta order: Mahoney Plumbing, due Thursday install. Charlotte on-hand 14, trailing weekly demand 4 — surplus position. Tuesday inter-branch route works for us. Atlanta is committed to the customer pending your confirmation."

The source branch can say yes, no, or counter in two minutes. Without those five elements, it's a 20-minute back-and-forth.

## The freight cost guardrail

A reasonable working rule: transfer freight should not exceed 5% of the line value at the inter-branch route rate, or 10% at the third-party rate. Outside those bands, the transfer is uneconomic and the branch should consider substitute, vendor expedite, or customer-delay instead. The guardrail isn't absolute — strategic customers and project commitments override it — but it catches the casual transfer that costs the source branch money to look like a good network citizen.

## What gets logged

Every transfer — initiated, accepted, pushed back — gets a one-line entry in the inter-branch log. Date, SKUs, quantity, source, destination, freight cost, driving customer. Aggregating these monthly surfaces the patterns: which branches over-buy and end up sourcing transfers, which under-buy and end up requesting them, which SKUs drive most of the network's transfer activity. Patterns feed the next reorder-point review with the buyer.
