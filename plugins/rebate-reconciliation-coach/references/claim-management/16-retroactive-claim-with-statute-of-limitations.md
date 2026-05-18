---
title: Retroactive Claims with Statute-of-Limitations Math
type: technique
category: claim-management
confidence: High
source: Tenexity field experience
date_added: 2026-04-26
related: [08-spa-special-pricing-agreement-structure, 19-statute-of-limitations-norms, 21-claim-email-template]
tags: [retroactive-claim, statute-of-limitations, lookback, claim-window, expired]
---

# Retroactive Claims with Statute-of-Limitations Math

> When leakage is identified beyond the current period, the question becomes: how far back can the distributor go? Almost every vendor agreement has a contractual claim window — typically 6–24 months for rebates, 30–90 days for SPAs. Past the window, the money is gone unless the vendor grants a one-time exception. The specialist sizes the recoverable portion and the lost portion separately.

## The two clocks

Retroactive claim recovery operates against two different deadlines:

1. **The contractual claim window** — written into the program document or master distribution agreement. Common ranges:
   - SPA / ship-and-claim: 30, 60, 90 days from invoice
   - Volume / growth rebates: 6–18 months from program-year-end
   - Co-op / MDF: typically tied to the program year; balances expire (no separate claim window — see entry 09)

2. **The state-law statute of limitations on contract claims** — applies if the dispute escalates to a legal claim. Typically 4 years for written contracts under UCC Article 2 (in most US states). Practically, vendor disputes almost never go to court — but the SOL can be a backstop in extreme cases.

For practical reconciliation work, the contractual claim window is the binding constraint. The legal statute is rarely the right answer to "how far back can we go?"

## How to size a retroactive claim

Three buckets, each with a different recovery path:

### Bucket 1: within the contractual claim window

Recoverable as a normal claim. File using the standard process, attach evidence, expect credit memo within 30–60 days. Most retroactive claims fall here. Size in dollars; this is the action-item line of the reconciliation.

### Bucket 2: outside the contractual window but within the past 12 months

Recoverable only as a vendor exception. Path:

- Document the leakage clearly with all standard evidence
- Explicitly acknowledge the claim is outside the window
- Frame it as a one-time request for a true-up, not as a contractual entitlement
- Explain the discovery (e.g., "we updated our reconciliation methodology and identified..."); avoid implying the vendor was at fault
- Accept that vendor may decline; have a Plan B (no claim filed, lesson recorded)

Approval rate on these requests is highly relationship-dependent. Distributors with strong vendor relationships can sometimes recover 30–60% of out-of-window claims as a goodwill gesture; combative accounts get 0%.

### Bucket 3: older than 12 months and outside the window

Treat as unrecoverable. Document for the post-mortem; do not file. Filing zombie claims signals weak claim discipline and damages the distributor's credibility on legitimate in-window claims.

## A worked example

A SPA reconciliation discovers $48K of unfiled claims across 14 months:

| Period | Unfiled claims | Days from invoice |
|---|---|---|
| Last 90 days | $12K | 0–90 |
| 91–180 days | $9K | within window if 180-day clause; outside if 60- or 90-day |
| 181–365 days | $14K | outside window for almost all SPAs |
| 366+ days | $13K | outside any standard window |

If the SPA window is 90 days:

- **Bucket 1 (recoverable):** $12K — file this week
- **Bucket 2 (exception territory):** $23K (91–365 days) — frame as a one-time true-up; expect 30–60% recovery if the relationship is strong, possibly $7–14K
- **Bucket 3 (unrecoverable):** $13K — record, don't file

Realistic recovery: $19K–$26K of the $48K identified. The remaining $22K–$29K is the cost of the missed claims; it goes into the post-mortem to fix the SPA filing process going forward.

## What the post-mortem captures

For Bucket 3 (unrecoverable) leakage, the post-mortem records:

- Dollar amount lost
- Process gap that allowed it (no SPA filing in branch X; manual claim process broken; rep turnover at the vendor; etc.)
- Process change that prevents recurrence
- Owner and deadline for the change

The post-mortem becomes a reference for the next reconciliation cycle. Bucket 3 dollars don't return — but the process change prevents the next $13K from ending up there.

## When to apply

Apply this technique whenever the user asks "can we go back and claim..." or whenever the reconciliation surfaces leakage from periods past the most recent close. Always size the three buckets explicitly; do not blur them into a single "recoverable" number.

## Common mistakes

- **Filing claims outside the window without acknowledgement.** Looks like sloppy claim discipline; reduces credibility on legitimate claims.
- **Treating the statute of limitations as the binding constraint.** It almost never is. The contractual window is what governs in practice.
- **Skipping the post-mortem on Bucket 3.** The dollars are gone; the lesson should not be.
