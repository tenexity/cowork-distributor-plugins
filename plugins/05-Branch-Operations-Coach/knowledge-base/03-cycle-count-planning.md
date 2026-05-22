---
title: Cycle counts on the A-B-C rotation
type: framework
category: inventory-discipline
confidence: High
source: Industry standard; Tenexity field experience; cross-reference _shared-kbs/inventory-optimisation/entries/03-abc-classification.md
date_added: 2026-05-18
related: [02-fill-rate-by-branch, 06-receiving-efficiency, 08-inter-branch-transfer-initiation]
tags: [cycle-count, abc-rotation, inventory-accuracy, count-discipline]
---

# Cycle counts on the A-B-C rotation

The full annual physical count is dying for a reason. Three days of branch shutdown, overtime through the weekend, a count error rate around 8% from sheer fatigue, and a result the controllers don't trust anyway. Cycle counts replace the annual with a continuous rotation — A-tier SKUs counted monthly, B-tier quarterly, C-tier annually — that catches errors fresh, without ever closing the branch.

## The standard rotation

The rotation is anchored to the ABC classification of the branch's on-hand. A short version (see `_shared-kbs/inventory-optimisation/entries/03-abc-classification.md` for the full framework):

- **A-tier:** Top 5–10% of SKUs by velocity or revenue. Count monthly. These are the SKUs the counter touches every day; the inventory-record-to-physical gap shows up fast and matters most.
- **B-tier:** Next 15–25% of SKUs. Count quarterly. These move steadily but not daily; quarterly catches drift before it gets material.
- **C-tier:** Bottom 65–80% of SKUs. Count annually, often paired with a quarterly walk of the bin to flush obvious dead stock. Counting C-tier monthly is overkill; counting it never is how branches end up with 8 of a SKU on the floor and 12 on the books.
- **D-tier (dead):** Counted opportunistically — usually flushed during the quarterly slow-mover review (see the Inventory Coach's dead-stock entry).

A typical mid-size branch with 8,000 SKUs runs roughly: 600 A-tier monthly (≈30/day across 20 working days), 1,800 B-tier quarterly (≈30/day), 5,600 C-tier annually (≈25/day). One counter or warehouse person doing 30 counts a day, three to four hours of work, hits the full rotation without disrupting anything.

## Planning the quarter

The quarterly plan is straightforward. Pull the ABC report at the start of the quarter and split the work into 12 weekly buckets. Each Monday, the branch manager and the lead receiver pick the count list for the week — typically a defined section of the warehouse (one bin row, one product category) plus the carry-over A-tier list. Counting by section makes the work crew-able; counting by random SKU pull turns into a scavenger hunt.

## The counter-disruption rule

Cycle counts happen between 6 AM and the counter opening at 7, or between 4 PM and close. They don't happen during the rush. Counting a bin while a counter rep is pulling from it produces a count error and a slowed transaction. The rule: when the counter is open, the counter wins; counts wait.

## What to do with the variance

Every count produces a variance row — SKU, on-hand book, on-hand physical, delta, dollar value. The variances aren't all errors; some are damaged units pulled from the floor without paperwork, some are returns processed against the wrong SKU, some are receiver shorts that never got coded. The branch manager looks at every variance over a threshold (often $200 of dollar value or 10% of book quantity, whichever hits first) and runs the why-did-this-happen question.

Variance patterns surface over a quarter. Same SKU consistently short by 2 to 4 units is usually a damaged-pull pattern that needs a process fix at the counter. Same vendor's product consistently short on receiving is a receiving-discipline question. Same bin row consistently noisy is a physical-storage question. The cycle count is the data; the pattern recognition is the manager's job.

## What the variances feed

Two downstream uses for the cycle-count data:

1. **Inventory accuracy KPI.** Aggregate the variance dollars per quarter, divide by total inventory value, subtract from 100%. A healthy branch runs 96–98% inventory accuracy. Below 94% is a discipline issue worth a focused intervention; above 98% is usually a sign the count is too soft on close calls.
2. **Annual write-down.** The data feeds the controller's annual obsolescence reserve and the inventory-value reconciliation. A branch with clean cycle-count data doesn't need an annual physical to defend the inventory line on the balance sheet.

## When to call in a full count anyway

Three situations still warrant a full physical: ERP migration (new system needs a clean baseline), a major inventory-fraud signal, or a regulatory audit that demands a specific date-of-record. Otherwise, the rotation does the job and the branch stays open.
