---
title: Seasonal stocking by climate zone
type: framework
category: seasonal-planning
confidence: High
source: Tenexity field experience; cross-reference _shared-kbs/inventory-optimisation/entries/12-hvac-plumbing-seasonal-patterns.md
date_added: 2026-05-18
related: [02-fill-rate-by-branch, 04-back-order-triage, 07-vendor-allocation-impact-on-branch]
tags: [seasonal-stocking, climate-zone, cooling-season, freeze-season, stock-build]
---

# Seasonal stocking by climate zone

The branch that stocks for season 8 to 12 weeks ahead has the SKUs when the contractors need them. The branch that waits for the first heat wave or the first freeze is back-ordered for six weeks, watching customers walk to Ferguson. Seasonal stocking is a branch-manager job because the timing is local — Phoenix's cooling season pulls four months earlier than Boston's, and a freeze-prone branch in Memphis sees plumbing demand patterns that don't exist in Tampa.

The deeper inventory framework for seasonal patterns lives in `_shared-kbs/inventory-optimisation/entries/12-hvac-plumbing-seasonal-patterns.md`; this entry is the branch-operating version — what the manager does in the 8 to 12 weeks before the season hits.

## When the cooling season pulls — by climate zone

For HVAC equipment and refrigerant, the cooling-demand pull starts earlier the further south the branch sits. Approximate first-replacement-call timing:

| Climate zone | First major pull | Peak | Wind-down |
|--------------|------------------|------|-----------|
| Phoenix, Las Vegas, Tucson | Early April | June–August | October |
| Houston, Dallas, Atlanta, Orlando | Late April | June–August | September |
| Memphis, Charlotte, Nashville | Early May | June–August | September |
| Indianapolis, Kansas City, St. Louis | Mid-May | July–August | September |
| Chicago, Cleveland, Pittsburgh | Late May | July–August | early September |
| Boston, Buffalo, Minneapolis | Early June | July | mid-August |

The branch manager works backward from "first major pull" — equipment typically needs to be in the bin 6 to 8 weeks before the first call, which means February ordering for Phoenix and April ordering for Boston. Manufacturer lead times on equipment ran 4 to 8 weeks through 2025 (longer on some Carrier and Trane lines during allocation), so the order goes in 10 to 14 weeks before the first expected pull.

## When the freeze season pulls — by climate zone

For plumbing, the freeze-driven demand pattern is the inverse — northern branches see early-season freeze prep (PEX expansion repair kits, frost-free hose bibs, freeze-protection tape) starting in late September, then a sharp spike on the first hard freeze in November or December.

| Climate zone | Freeze prep start | Peak callouts | Pipe-freeze repair window |
|--------------|-------------------|---------------|---------------------------|
| Minneapolis, Buffalo, Boston | Late September | First freeze, mid-November | December–February |
| Indianapolis, Pittsburgh, Cleveland | Mid-October | Late November | December–February |
| Memphis, Nashville, Charlotte | November | First hard freeze (often January) | January–February |
| Atlanta, Birmingham, Raleigh | November–December | January arctic blast events | event-driven |
| Houston, Dallas, Orlando | December | Arctic blast events (rare but severe) | event-driven |

The southern branches don't stock for freeze the way northern branches do — they stock for the rare but extreme event. When a once-in-five-years arctic blast hits Houston, plumbing supply houses run dry in four days. The branch manager in those zones keeps a "freeze event" emergency stock list — PEX repair, copper press fittings, frost-free bibs — at 3x normal carry through December and January, then de-loads in March.

## The 8-to-12-week planning rhythm

The branch manager's seasonal-stock work runs on a quarterly rhythm:

**Q1 work (cooling-season prep):**
- January: pull last year's cooling-season sales by SKU, identify the 50 to 100 SKUs that drove most of the demand
- February: review with the buyer, finalize the seasonal-build orders, get them in to the vendor
- March: monitor inbound, flag any vendor lead-time slips
- April: confirm stock positions before the first calls hit

**Q3 work (freeze-season prep, northern branches):**
- July: review last winter's pull patterns
- August: place the freeze-prep orders
- September: receive and stage
- October: confirm before the first freeze

For southern branches, the freeze prep is a December–January exercise focused on the arctic-blast event list.

## What the manager does week by week during the season

Once the season is active, the operating rhythm tightens. Fill rate becomes the daily-watched number, back-order triage runs heavier (especially on Tier-1 customer commitments), and the manager spends more time on transfer coordination with sister branches as demand shifts between geographies.

Vendor allocation often hits in-season — manufacturer can't keep up with cooling-season pull, places allocation on residential condensing units in July. The branch's response is the allocation protocol (see entry 7), but the preparation is the seasonal build that put extra units in the bin before allocation hit.

## What gets logged

Every seasonal build cycle gets a one-page after-action: what was ordered, what was received on time, what slipped, what ran out before season-end, what was left over at season-end. A year of those entries makes the next year's build smarter. Without the log, every season is planned from memory — which is how the same SKU runs short two years in a row without anyone noticing.

## The boundary

Seasonal stocking ranges and demand patterns are heuristic, not precise. A weird summer (cool and wet) or a no-show winter (warm and dry) breaks every model. The branch manager uses the climate-zone framework to set the build, then adjusts week-by-week as the actual season tells them what it is. Forecasting is preparation; the operating rhythm is the real adjustment.
