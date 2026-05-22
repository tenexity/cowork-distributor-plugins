---
title: The LIB (Loss in Bidding) review pattern
type: framework
category: recovery
confidence: High
source: Tenexity field experience; common patterns across distributor quote-desk reviews
date_added: 2026-05-18
related: [03-margin-guardrails-for-quote-desk, 05-availability-and-lead-time-messaging, 09-quote-follow-up-cadence]
tags: [lost-quote, lib-review, loss-pattern, journal-entry, conversion]
---

# The LIB (Loss in Bidding) review pattern

Every quote desk loses quotes. The number that matters is not the loss rate — it's whether the pattern behind the losses is visible. Distributors who run a Loss in Bidding (LIB) review surface the pattern; distributors who don't lose the same way for two years and never figure out why. The mechanics are simple: every lost quote gets a short structured entry, and the entries get reviewed monthly. Three to six months of entries makes the pattern unmistakable.

## What to ask when a quote loses

Four questions, asked of the contractor on the day the loss is known, ideally on a call. The contractor will answer two of the four clearly; the rep estimates the other two from the conversation.

**1. Who won?** Name the competing distributor. Ferguson, Hajoca, Wolseley, a local regional, a direct manufacturer relationship. Knowing who won is the single most useful data point — patterns by competitor surface within a quarter.

**2. What was their price?** The contractor may or may not share the number. Many will, especially on the second or third call. The rep takes what's offered: an exact number, a range ("about $2K under you"), or even a directional ("they were lower on the equipment, similar on the rest"). Note what the rep got, not a guess if the contractor didn't share.

**3. What payment terms did they offer?** Often this is where the loss happened, not on price. A competitor offering NET 60 to a customer the distributor would only offer NET 30 to is a terms loss, not a price loss. The fix is at the credit desk, not the quote desk.

**4. What was the deciding factor?** This is the open question — "what tipped it for you?" Most contractors answer honestly when asked directly. Common answers: price on one line, lead time on the equipment, the rep's responsiveness, terms, an existing relationship at the competitor.

## The four common loss patterns

Roughly 80% of lost quotes fit one of four patterns. Naming the pattern in the LIB entry makes the monthly review tractable.

**Price undercut.** Competitor came in lower on the same SKU mix. Often a sign of: a competitor with a stronger rebate program on a specific manufacturer, an over-aggressive matrix application by the competitor, or a strategic pricing push by the competitor on a category they're trying to win share in. Repeated losses in the same category to the same competitor is a signal the competitor's matrix has shifted — worth a sales-leadership conversation.

**Lead time mismatch.** Distributor quoted 2-week vendor lead time, competitor had it in stock. Usually a fill-rate issue, sometimes a sister-branch coordination miss the rep didn't catch. Repeated losses on the same SKU is an inventory-planning signal — the SKU may need a higher reorder point at the originating branch.

**Relationship play.** Contractor went with the distributor where the outside rep stops by every Tuesday, or where they have 20 years of history, or where the owner went to the contractor's daughter's wedding. The distributor's quote may have been the better number; the relationship won anyway. Hard to fix in the moment; addressed only by the outside rep building their own version over time.

**Scope creep.** Contractor's spec changed between the RFQ and the buy — added or dropped equipment, changed brands, switched the freight scope. The distributor was quoting one job; the contractor bought a different one. Less a loss than a misalignment; the fix is a tighter clarifying conversation on the next RFQ.

## What the journal entry contains

A LIB entry is short — under 200 words, kept in the quote record or in `WORK AREAS/Sales-Ops/lost-quote-log/`. Customer, quote number, dollar value, date sent, date confirmed lost, who won, what price (if known), what terms (if known), what category the loss landed on, which of the four patterns fits, and one sentence of the rep's read on why.

The pattern surfaces in the aggregate, not in any single entry. Three losses to Ferguson on Carrier equipment in eight weeks is a pattern the monthly review will catch — and a conversation worth having with the outside rep covering Carrier accounts.

## What never to write in a LIB entry

"They were just cheaper." "Customer made the wrong call." "Nothing we could do." Each of these is a refusal to look at the loss. Even a clean price-undercut loss has a question behind it: was our matrix right? Was the rebate stack right? Did we know about the competitor's manufacturer relationship? The entry is the place to ask the question, not to wave the loss off.
