---
title: MAP Enforcement and Margin
type: framework
category: pricing-policy
confidence: Medium
source: HARDI pricing policy guidance; trade association published materials
date_added: 2026-05-18
related: [06-pass-through-pricing-decisions, 07-price-elasticity-in-distribution, 12-matrix-pricing-vs-contract-pricing]
tags: [map, minimum-advertised-price, pricing-policy, manufacturer-policy]
---

# MAP Enforcement and Margin

**TL;DR:** MAP (Minimum Advertised Price) is a manufacturer-set floor on **advertised** price, not transacted price. Done right, it protects line margin on branded equipment by stopping race-to-the-bottom advertising. Done sloppily — especially on online quote tools — it leaks margin one line at a time without anybody noticing.

## What MAP actually is

- **Unilateral policy.** The manufacturer publishes the price floor and decides what happens if you violate it (warning, account-tier downgrade, allocation loss). The distributor does not negotiate it.
- **Advertised, not transacted.** MAP governs what you can publish — website price, printed flyer, online quote — not what you can charge in a private negotiated transaction. The line between "advertised" and "transacted" is where most enforcement fights happen.
- **Branded equipment only.** Controls, condensing units, branded fixtures. Commodity (copper, PEX, generic fittings) is not under MAP.

## Where the margin sits

For branded HVAC equipment and fixtures, MAP creates a margin floor the distributor can hold. Without MAP, online channels and aggressive competitors race the advertised price down until invoice margin compresses to a few points. With MAP, the published price stays at a level that supports a 20–28% line margin on most branded equipment.

That floor is a real asset. Treating MAP as a constraint to work around (e.g., "give me your best price, call me, I'll show you something below MAP") often forfeits it for everyone in the channel, including you.

## The online quote-tool failure mode

The most common way distributors quietly erode MAP is the customer-facing online quote tool. The flow:

1. Customer logs into the distributor's portal.
2. Portal shows real-time pricing — driven by matrix pricing or customer-specific contract.
3. The shown price is **below MAP** for that customer's tier on branded SKUs.
4. The customer screenshots the price and shops it. Or the price gets indexed by a price scraper.
5. Manufacturer sees the violation. Distributor gets a warning or a tier penalty.

Three controls that prevent this:

- **Tier-gated visibility.** Only show below-MAP pricing to customers logged in at the tier where it applies.
- **No public-side branded pricing.** Don't publish branded SKU prices on the open web at all.
- **Quote-tool review.** Pull a weekly sample of branded-SKU portal quotes and check against MAP.

## How MAP interacts with quote-desk guardrails

MAP is the floor the manufacturer sets. The distributor's quote-desk guardrails (entry 9) sit on top — a margin floor by category set by the distributor's own pricing discipline. The two floors should reinforce each other:

- Quote-desk red zone for branded equipment should be at or above MAP.
- An override that drops below MAP is both a guardrail violation AND a MAP violation. Treat it as a hard stop, not a yellow-zone approval.

## What "transacted below MAP" looks like (legitimately)

There are documented exceptions where transacted price legitimately sits below MAP:

- Private negotiated contracts (national accounts, large project quotes — never advertised).
- Distressed or close-out inventory programs (manufacturer-approved, time-limited).
- Bundled programs where the line price is below MAP but the bundle pricing isn't published.

The pattern: transacted-below-MAP only happens when it's not advertised, not online, and not screenshot-able. The moment it gets published it becomes a violation.

## What to ask the user when this comes up

- "Are we talking about branded equipment specifically, or commodity?"
- "Where does your portal show pricing — public or gated behind login?"
- "Has the manufacturer issued any MAP notices to your account in the last 12 months?"

## Boundary

MAP enforcement legality (Robinson-Patman, antitrust, dual distribution issues) is a question for your counsel. The coach can name where MAP touches your margin policy and where the operational risks sit, but the specific legality of any enforcement action — yours or the manufacturer's — needs your attorney. Don't treat anything in this entry as legal advice.

## Related entries

- `06-pass-through-pricing-decisions` — MAP changes the math when a vendor announces a price increase
- `07-price-elasticity-in-distribution` — branded-equipment elasticity is fundamentally different under MAP vs without
- `12-matrix-pricing-vs-contract-pricing` — tier-gated visibility is a matrix-pricing configuration question
