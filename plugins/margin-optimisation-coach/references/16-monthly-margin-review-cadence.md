---
title: Monthly Margin Review Cadence
type: cadence
category: operations
confidence: High
source: Tenexity field experience; HARDI controller forums
date_added: 2026-05-18
related: [02-gross-vs-blended-vs-line-margin, 08-category-margin-floors-hardi, 09-quote-desk-margin-guardrails, 10-customer-margin-profiling, 14-lost-margin-recovery-patterns]
tags: [cadence, monthly-review, controller-cadence, margin-review-meeting, margin-review-start, review-my-margins]
---

# Monthly Margin Review Cadence

**TL;DR:** The monthly margin review is the meeting that converts margin from a P&L artifact into an operating discipline. The agenda matters less than the discipline of running it on the same cadence with the same attendees and producing the same one-pager every month. Most distributors don't run it; the ones who do recover margin faster than the ones who don't.

## The agenda — five sections, 45–60 minutes

| # | Topic | Time | Owner |
|---|-------|------|-------|
| 1 | Top-line blended GM trend | 5 min | Controller |
| 2 | Category margin floor compliance | 10 min | Sales leader |
| 3 | Quote-desk exception summary | 10 min | Sales leader |
| 4 | Customer-tier margin profile | 10 min | Sales leader |
| 5 | Lost-margin recovery action items | 15 min | Owner / GM |

A 60-minute slot accommodates a thicker discussion in section 5. Don't push the meeting past 60 minutes — at that point the room loses the operating focus and it becomes a finance read-out.

## Section detail

**1. Top-line blended GM trend.** One slide. Three-month rolling and 12-month rolling, by branch. The Controller's read. No discussion at this point — just the number. Anyone wanting to challenge the number does so before the meeting, not during.

**2. Category margin floor compliance.** One slide. For each category, current GM% vs benchmark range (entry 8). Categories below floor flagged red; categories within range green. Five-minute discussion on red flags only.

**3. Quote-desk exception summary.** One slide. Override rate by branch, by category, by rep. Patterns flagged (entry 9). Five minutes on the highest-volume override pattern; the rest goes to a coaching follow-up.

**4. Customer-tier margin profile.** One slide. Customers moving more than 200 bps in either direction quarter-over-quarter. Top-25 tracker compliance — any account that hasn't been reviewed in 90 days flagged. Five minutes on the largest mover.

**5. Lost-margin recovery action items.** The seven-pattern screen (entry 14) status by pattern. What was committed last month, what was delivered, what's the next 30-day commitment. This is where the meeting earns its keep.

## Attendees

Required:
- Owner / GM (chair)
- Controller or CFO
- Sales leader (or branch managers if distributed)
- Pricing manager or lead inside salesperson, if the role exists

Optional:
- Operations / warehouse manager (relevant for freight and substitution patterns)
- Vendor program lead (relevant for rebate / SPA discussion)

Not invited: anyone who's there to present rather than decide. The monthly margin review is a decision forum, not a status update.

## Timing

**First week after month-close.** Not the first day — the controller needs to close the books and get the data clean. Not the third week — by then the data is stale and the operating decisions roll into next month. Standard pattern: month-end close completes day 5–7, review meeting on day 8–10.

## The five failure modes

1. **Finance read-out, not an operating decision forum.** The controller presents, everyone nods, no decisions get made. The fix: section 5 has to deliver a committed action with an owner and a date every month. If it doesn't, the meeting is theater.

2. **Sales lead delegates to a junior.** Senior decision-makers send a senior reviewer. The fix: GM enforces sales-lead attendance. If the sales leader can't attend, the meeting reschedules.

3. **Same data, no action.** The same red flags appear month after month with no commitment to fix them. The fix: section 5 includes "30-day commitment" with explicit owner and date; the next meeting opens with delivery review.

4. **Drift to topics that aren't margin.** Inventory levels, hiring decisions, customer complaints — all important, none belong in the margin review. The fix: chair enforces scope. Move other topics to other meetings.

5. **Meeting cancellations.** When the meeting routinely doesn't happen, margin discipline routinely doesn't happen. The fix: schedule annually, treat as mandatory, only the owner can cancel.

## The one-page output template

The deliverable from every monthly margin review is a single-page summary the coach can generate from a margin export and the meeting decisions.

```
ABC Supply — Monthly Margin Review
Period: [month, year]   Date of review: [date]

1. Top-line GM%: [current]  vs prior month [prior]  vs prior year [py]
2. Categories below floor: [list with current GM% and benchmark floor]
3. Override pattern: [override rate, biggest pattern this month, rep/customer concentration]
4. Customer movers: [top 3 customers with >200 bps move, direction, action]
5. Recovery commitments (next 30 days):
   - [Pattern #X: action, owner, deadline]
   - [Pattern #Y: action, owner, deadline]
6. Carry-over from prior month: [status of last month's commitments]
```

Save the file to `WORK AREAS/Finance/monthly-margin-review-[YYYY-MM]/outputs/` per the workspace convention.

## How the coach supports the cadence

The coach can:
- Pull the export and generate sections 1–4 in draft form
- Surface the patterns in section 5 from the seven-pattern screen
- Generate the one-page summary template populated with the data
- Track commitments from prior months and surface delivery / non-delivery

The coach cannot:
- Run the meeting
- Decide which red flags warrant action this month
- Hold owners accountable to commitments

## What to ask the user when this comes up

- "Do you currently run a monthly margin review? On what cadence?"
- "Who attends — sales leader, controller, branch managers?"
- "Where does the output live, and does anyone reference it the following month?"
- "If we generated the one-page template from your last close, would that be useful?"

## Boundary

Cadence design is yours. The coach can draft the agenda and produce the deliverables; the meeting itself is the business's to run.

## Related entries

- `02-gross-vs-blended-vs-line-margin` — sections 1, 2, and 4 of the agenda operate at different levels
- `08-category-margin-floors-hardi` — section 2 floor compliance
- `09-quote-desk-margin-guardrails` — section 3 exception review
- `10-customer-margin-profiling` — section 4 movers
- `14-lost-margin-recovery-patterns` — section 5 recovery commitments
