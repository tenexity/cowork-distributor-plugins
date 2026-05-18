---
title: SPA (Special Pricing Agreement) Structure
type: framework
category: program-structures
confidence: High
source: Tenexity field experience
date_added: 2026-04-26
related: [13-reconciling-accruals-against-purchase-history, 16-retroactive-claim-with-statute-of-limitations, 19-statute-of-limitations-norms]
tags: [spa, special-pricing-agreement, project-pricing, ship-and-claim, retroactive-claim, job]
---

# SPA (Special Pricing Agreement) Structure

> A vendor-issued price reduction tied to a specific project or customer, applied retroactively after the distributor ships at standard price. The distributor pays standard cost on the invoice, then files a claim against the SPA to recover the difference. Reconciliation is mostly about whether every eligible shipment was actually claimed.

## How SPA differs from volume / growth rebates

Volume, growth, and mix rebates are **program-level** — they pay on aggregate purchases over a period.

SPA is **transaction-level** — it pays on specific shipments tied to a specific job or customer at a vendor-approved price.

Mechanically:

1. The distributor identifies a project or customer requiring a special price.
2. The distributor (or sales rep, or vendor) submits a SPA request to the vendor describing the project, the customer, the products, and the requested net cost.
3. The vendor approves a SPA number and a net cost (or a discount % off list).
4. The distributor invoices the customer at the agreed price.
5. The distributor's purchases against the vendor are at standard cost.
6. The distributor submits SPA claims periodically (weekly, monthly) — each claim shows the SPA number, the products shipped, the standard cost paid, and the SPA cost approved. The vendor credits the distributor for the difference.

The credit is the rebate. It's calculated transaction-by-transaction.

## The leakage profile

SPA leakage is the largest single rebate category for many distributors. Three failure modes:

1. **Unfiled claims.** The shipment happens, but the SPA claim is never filed. Industry observation: 70–85% of eligible shipments get claimed at most distributors. The remaining 15–30% is pure leakage.
2. **SPA-eligible shipments through alternate paths.** Drop-ship, branch-transfer-then-ship, or quick-ship orders sometimes don't get tagged with the SPA number. These shipments are eligible but invisible to the claims process.
3. **Expired SPA filing windows.** Most SPAs have a contractual claim deadline (often 30, 60, or 90 days after shipment). Late claims are denied. A backlog of unfiled claims past the deadline is gone.

## Reconciliation steps

1. **Pull the SPA register.** List of all approved SPAs in the period — SPA number, customer / project, products, approved cost, expiration date.
2. **Pull the shipments.** Every shipment of an SPA-eligible product to the customer / project tagged on the SPA.
3. **Cross-reference.** Match shipments to filed claims by SPA number. Three buckets emerge:
   - Shipments with filed claims that have been credited (clean — no action)
   - Shipments with filed claims still pending credit (track aging — escalate >60 days)
   - Shipments with no filed claim (leakage — file immediately if within window, document the loss if past window)
4. **Validate the claim amounts.** For credited claims, check that the credit equals (standard cost − SPA cost) × quantity shipped. Underpayments here are a separate dispute.

## Statute-of-limitations math

Most distributor-vendor agreements set a SPA claim deadline. Typical windows:

- 30 days from invoice (aggressive)
- 60 days from invoice (most common in HVAC/plumbing)
- 90 days from invoice (more generous)
- 12 months from invoice (rare, usually large national accounts)

Anything past the contractual deadline is unrecoverable from the vendor — even with strong evidence. The distributor's only path is to negotiate a one-time exception, which is a relationship-cost decision.

## What "SPA review" produces

A SPA reconciliation produces:

- The list of approved SPAs and their consumption status
- Unfiled-claim leakage in dollars (recoverable if within window, lost if past)
- Pending claims aging report (claims filed but not credited >60 days)
- The action list: claims to file this week, claims to escalate, SPAs to deactivate (consumed or expired)

## When to apply

Apply this framework when the user mentions "SPA," "special pricing," "project pricing," "ship-and-debit," "ship-and-claim," "job price approval," or "vendor approval for a job." SPA reviews are highest-yield in larger commercial / industrial-leaning distributors with significant project work; less material in small residential-counter distributors.

## Common mistakes

- **Treating SPA as a one-time win rather than an ongoing reconciliation.** SPA leakage compounds weekly. The reconciliation is a recurring process, not a one-time exercise.
- **Allowing branch managers to approve SPA-eligible shipments without claim-process discipline.** The shipment gets out the door; the claim never gets filed. This is the single biggest source of SPA leakage.
- **Missing drop-ship SPA eligibility.** Drop-ship shipments often don't pass through the standard claim workflow. Build a separate check.
