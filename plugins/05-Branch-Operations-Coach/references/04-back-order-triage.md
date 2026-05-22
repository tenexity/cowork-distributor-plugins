---
title: Morning back-order triage
type: framework
category: service
confidence: High
source: Tenexity field experience; common branch-manager triage patterns
date_added: 2026-05-18
related: [01-daily-counter-pulse, 02-fill-rate-by-branch, 08-inter-branch-transfer-initiation]
tags: [back-order, triage, expedite, transfer, substitute]
---

# Morning back-order triage

The back-order list is the branch manager's hardest morning read. Every line on it is a customer commitment that the branch didn't meet on first request, and every line has four possible responses: expedite from the vendor, transfer from a sister branch, substitute an equivalent SKU, or call the customer to delay. The right answer is rarely the same for two lines in a row, and the wrong answer is expensive in either dollars or relationship.

## The four options and what each costs

**Expedite from vendor.** Air freight, drop-ship, or a manufacturer rush. Typical cost: $80–$400 in freight uplift per line, depending on SKU size and vendor program. Fastest if the vendor has it — usually 1 to 3 days vs the standard 1 to 3 weeks. Right for: a Tier-1 customer commitment, a project-jobsite deadline, an A-tier SKU with no equivalent. Wrong for: a C-tier commodity line where the freight uplift exceeds the line margin.

**Transfer from sister branch.** Inter-branch freight, typically $20–$80 on a regular inter-branch route, $120–$300 if a third-party LTL or hot-shot is needed. Adds 0.5 to 2 days depending on route. Right for: SKUs that exist at a sister branch with surplus, customer commitments inside the typical inter-branch turnaround window. Wrong for: when the sister branch is also short, or when freight cost exceeds the margin on the line.

**Substitute equivalent SKU.** Often free or even margin-positive if the substitute carries a stronger vendor rebate. Right for: commodity categories with interchangeable spec (copper, PEX fittings, refrigerant grade matches, common valves), customers who are flexible on brand. Wrong for: spec'd jobs, branded-warranty installs, customers who specified for a reason. See the Quote Desk Coach's substitution entry for the full framework.

**Call the customer to delay.** Zero direct cost; real relationship cost depending on the customer and the part. Right for: customers where the rep can have a credible "vendor pushed us a week, here's what we know" conversation, parts that are not on a jobsite critical path. Wrong for: any customer the rep can't reach (sets up the worst case — customer learns at the counter), or any part on a jobsite where the install crew is on the clock.

## The triage workflow

The branch manager runs the list in a defined order. The order matters — running it the wrong way produces good-feeling decisions and bad-dollar outcomes.

**Step 1: Sort by customer tier and dollar value.** Top-25 customers first, then Tier-1, then by dollar value descending. Triage the impact-heavy rows when the manager's attention is freshest.

**Step 2: For each line, check sister-branch availability first.** Transfer is almost always cheaper than expedite and faster than substitute. If a sister branch has it and the inter-branch route lines up, that's the default.

**Step 3: If no transfer, check substitute eligibility.** Is there an equivalent SKU in stock? Is the customer open to it? Is it a commodity category? If yes to all three, the substitute is the next default.

**Step 4: If no transfer and no substitute, run the expedite math.** What's the freight uplift? What's the line margin? Is the customer commitment worth the uplift? On a $4,000 equipment line at 18% margin ($720 GP), spending $300 of freight to save the customer commitment usually pencils. On a $180 commodity line at 24% margin ($43 GP), spending $80 of freight to save the line doesn't.

**Step 5: If expedite doesn't pencil, call the customer.** Frame the reality — vendor lead time, the rep's plan, an offer of substitute or partial shipment. Customers who get the call early and a plan are not happy, but they aren't lost. Customers who get the call late or not at all often are.

## The dollar-cost summary the manager runs

For the day's back-order list, a short summary closes the triage. A typical morning at a mid-size branch:

> 38 back-order lines, $42K total exposure. Recommended actions: 14 transfers ($380 freight, 1.5 days), 6 substitutes (margin-neutral), 9 expedites ($1,840 freight, 2 days), 9 customer-delay calls (free, scheduled before 9 AM). Estimated lost-sale recovery: $36K of $42K.

The number that matters at the end of the morning is the recovery rate. A branch that consistently recovers 80%+ of its daily back-order exposure runs a tighter operation than one that recovers 50%; the gap is mostly triage discipline, not luck.

## What gets logged

The back-order list, the actions taken, and the customer-impact outcomes get appended to the branch metrics log. A month of those entries makes the recurring back-order patterns visible — same SKUs, same vendors, same customers — and feeds the buyer's reorder-point review.
