---
title: GMROI Calculation and Interpretation
type: technique
category: foundational-mindset
confidence: High
source: Industry standard; Tenexity benchmarks for HVAC and plumbing wholesale
date_added: 2026-05-18
related: [01-working-capital-framing, 02-gross-vs-blended-vs-line-margin, 08-category-margin-floors-hardi]
tags: [gmroi, gross-margin-return-on-investment, metrics, category-analysis]
---

# GMROI Calculation and Interpretation

**TL;DR:** GMROI = Gross Margin % × Turns. It is the single best one-number summary of category-level margin health because it captures profitability and inventory efficiency in the same metric. If you only run one ratio in a category review, run this one.

## The formula

Two forms — both useful.

```
GMROI ratio  = GM% × Turns
GMROI dollars = Annual GM$ ÷ Average Inventory Investment ($)
```

The ratio form is easier to compare across categories. The dollar form is what shows up in NAW and HARDI benchmarks. A GMROI ratio of 2.0 means every $1 of average inventory generates $2 of gross margin a year.

## Healthy ranges by category (HVAC and plumbing wholesale)

These are field-typical ranges, not targets. Tight floors at the low end indicate categories where any deviation matters; wide spreads indicate categories where execution drives the difference.

| Category | Typical GMROI | Why |
|----------|---------------|-----|
| Plumbing rough (copper, PEX, common fittings) | 3.0–5.0 | High turns, lower margin |
| HVAC parts and controls | 3.0–5.0 | Mid turns, mid-high margin |
| Refrigeration commodity | 4.0–6.0 | High turns, decent margin |
| Plumbing fixtures (branded) | 2.0–3.0 | Mid turns, mid margin |
| HVAC equipment (condensing units, AHU, furnaces) | 1.5–2.5 | Low turns, high margin |
| Specialty controls and BMS | 2.5–4.0 | Sticky margin, slower turns |
| Water heaters | 2.0–3.5 | Bulky, mid turns |
| Anything under 1.5 | — | Slow-mover or dead-stock candidate |

Sources: HARDI Profit Report, ASA Operating Performance Report. Mix differs by distributor — treat these as orienting ranges, not floors.

## The trap

GMROI can be gamed in either direction.

- **Margin trap.** Push GM% on a slow-mover category by holding price and watching turns collapse. GMROI may rise on paper while the SKU bleeds working capital. Always pair GMROI with turns on the same row.
- **Turns trap.** Drop price on a high-margin category to force turns. GMROI rises because turns moved 4×, but absolute GM$ may have dropped. Always pair GMROI with annual GM$ on the same row.

The right read: GMROI tells you the rate; GM$ tells you the size; turns tells you the cash velocity. Look at all three together or none of them.

## The conversation pattern for a margin review

When you walk into a margin review, GMROI is the framing question: *"Which categories are below 2.0 GMROI and what is dragging — margin or turns?"* That single question forces the room to look at both factors and stops the meeting from drifting into a discussion of headline GM% trend.

After GMROI flags the categories, drop one level to **GMROI by vendor inside the category** to find the line that's actually moving. Manufacturer-level GMROI hides the SKU-level reality, but it's enough to know whether to walk into the vendor QBR with a number.

## What to ask the user when they paste an export

- "Do you have inventory value by category as well as annual GM$? GMROI needs both."
- "Is inventory at average or period-end? Average is more accurate; period-end is the common ERP default."
- "Are slow-mover and dead-stock buckets included or excluded? Their GMROI will collapse the category number — sometimes that's the signal you want; sometimes you want to look at moving stock separately."

## Failure mode

GMROI gets calculated once, looked at, and never used to drive decisions. The metric only matters if a low-GMROI flag actually leads to action: SKU rationalisation, transfer to a higher-turns branch, vendor program review, or margin floor enforcement. Treat the number as the conversation opener, not the conclusion.

## Related entries

- `01-working-capital-framing` — GMROI is the working-capital-aware view of category margin
- `08-category-margin-floors-hardi` — the GM% half of the equation
- `02-gross-vs-blended-vs-line-margin` — diagnostic level above and below GMROI
