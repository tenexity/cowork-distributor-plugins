---
title: Customer Margin Profiling
type: framework
category: customer-analysis
confidence: High
source: Tenexity field experience; HARDI customer-profitability methodology
date_added: 2026-05-18
related: [02-gross-vs-blended-vs-line-margin, 09-quote-desk-margin-guardrails, 13-freight-as-margin-line, 14-lost-margin-recovery-patterns]
tags: [customer-profitability, abc-customer, blended-margin, customer-tiers]
---

# Customer Margin Profiling

**TL;DR:** Customer-level margin contribution is almost never proportional to revenue. The top 20% by revenue typically delivers 50–60% of margin. The bottom half can be margin-negative once freight, terms, returns, and override patterns are loaded in. Profile by blended-margin-after-cost-to-serve, not just revenue.

## The Pareto mechanics for distributors

A typical mid-size HVAC/plumbing distributor's customer book breaks roughly like this when revenue is plotted against margin contribution:

- **Top 10% by revenue:** 35–45% of revenue, 45–55% of GM$. Pricing power and stickiness usually align.
- **Next 10–20%:** 25–30% of revenue, 25–30% of GM$. Mid-tier matrix-priced.
- **Next 30%:** 20–25% of revenue, 15–20% of GM$.
- **Bottom 40%:** 10–15% of revenue, 5–10% of GM$ — and after freight and terms cost, often net-negative.

That bottom 40% is where the unexamined assumption hurts most: "every customer is worth keeping." It isn't. Some are.

## The four-quadrant view

Plot every customer on revenue × blended GM%. The four quadrants:

| | **High GM%** | **Low GM%** |
|---|---|---|
| **High revenue** | **Defend.** Top-tier accounts. Top-25 review every quarter, QBR cadence, terms discipline. | **Investigate.** Big customer pulling overrides. Either restructure pricing or accept and document. |
| **Low revenue** | **Grow.** Sticky and profitable; underserved. Sales team should be expanding wallet share. | **Triage.** Bottom 40%. Some are starter accounts; most are unprofitable noise. Decide per customer. |

The action set per quadrant matters more than the labels.

## Action set by quadrant

**Defend (high revenue, high margin):**
- Annual QBR with rebate and vendor program review
- Locked-in terms; no creep
- Top-25 account tracker; account owner; quarterly check-in
- Freight policy reviewed yearly

**Investigate (high revenue, low margin):**
- Pull the line-margin distribution. Is the low blended driven by a few low lines or systemic discount?
- Override-reason-code review on this customer specifically
- Restructure to matrix pricing or contract — both have to be defensible
- If unfixable, calculate the absorbed margin cost and have an honest conversation about the relationship

**Grow (low revenue, high margin):**
- Sales team activity: outside rep visit, counter relationship, category expansion attempts
- Send catalog and new-product information actively
- These are the easiest accounts to grow profitably

**Triage (low revenue, low margin):**
- Pull cost-to-serve per order. Calculate fully-loaded margin (sell − cost − freight − terms − returns − rep time)
- If net-negative: minimum order size, will-call only, or letter-of-discontinuation
- If marginally positive but no growth potential: leave alone, don't invest sales time

## Loading cost-to-serve into the picture

Headline blended margin is misleading without these adjustments:

| Cost-to-serve element | Typical impact on customer GM% |
|----------------------|------------------------------|
| Outbound freight (delivered customers) | −1 to −4 points |
| Terms cost (net-60 vs net-30) | −0.5 to −1.5 points |
| Returns processed at full credit | −0.5 to −2 points |
| Small-order processing cost | −1 to −3 points on order-frequent low-AOV accounts |
| Quote-desk override pattern | Already in GM, but should be tracked separately |

A customer at 22% blended GM with 4-point freight under-recovery, 1.5-point terms cost, 1-point returns, and 2-point small-order cost is actually around 13.5%. That's the number to use in tier classification.

## The top-25 mechanic

Most distributors find that the top 25 customers across all branches account for 35–50% of GM$. A simple discipline:

1. Build the top-25 tracker (revenue, GM$, GM%, last QBR date, terms, biggest open opportunity).
2. Run a 15-minute review on it weekly.
3. Any top-25 customer drifting more than 200 bps on GM% in a quarter triggers a flag.
4. Any top-25 customer that hasn't been visited in 60 days triggers a flag.

The discipline is the value. The tracker is the artifact.

## What to ask the user when this comes up

- "Do you have customer-level GM% in your ERP, and is freight loaded into the customer cost?"
- "Have you ever calculated cost-to-serve at the customer level — terms, freight, returns, small orders?"
- "What's your top-25 tracker look like, and when did you last review it?"
- "Are there customers in the bottom 40% that should be on minimum-order or will-call only?"

## Boundary

Customer-level decisions about discontinuation, minimum-order policy, or terms changes are the user's call. The coach can surface the math and recommend the action; the relationship and the operational implementation sit with you.

## Related entries

- `02-gross-vs-blended-vs-line-margin` — customer profiling is blended-level diagnosis
- `09-quote-desk-margin-guardrails` — override patterns concentrate by customer
- `13-freight-as-margin-line` — freight under-recovery is the single biggest hidden cost-to-serve leak
- `14-lost-margin-recovery-patterns` — customer profile work surfaces several recovery patterns
