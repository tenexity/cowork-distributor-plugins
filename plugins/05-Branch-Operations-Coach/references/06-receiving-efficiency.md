---
title: Receiving efficiency — accuracy, claims, and dock-to-stock
type: framework
category: inventory-discipline
confidence: High
source: Tenexity field experience; warehouse-ops benchmarks
date_added: 2026-05-18
related: [02-fill-rate-by-branch, 03-cycle-count-planning, 05-branch-pnl-reading]
tags: [receiving, po-accuracy, freight-claims, dock-to-stock, accuracy-compounds]
---

# Receiving efficiency — accuracy, claims, and dock-to-stock

Receiving is the front gate of the branch. Every error that gets past it propagates — into the counter pick, the customer order, the cycle count, the fill-rate report, and eventually the controller's variance investigation. Three numbers describe how the front gate is performing: PO accuracy, freight-claim rate, and dock-to-stock time. A branch that tracks all three catches the slip in the week it starts.

## PO accuracy

PO accuracy is the percentage of receiving lines that match the PO exactly — right SKU, right quantity, right condition, no substitutions the vendor didn't tell us about. The math:

```
PO accuracy = lines received exactly as PO'd / total lines received
```

A healthy branch runs 96–98% PO accuracy. The 2–4% gap is usually a mix of vendor short shipments, manufacturer substitutions ("we're out of the 1/2-inch, sending 5/8-inch — let us know"), wrong SKU pulls at the manufacturer's DC, damaged units shipped through, and the occasional clerical error on either side.

Below 94% is a vendor-management conversation. Repeated misses on the same vendor's POs is a scorecard signal — the buyer logs it, the manager flags it on the vendor's next QBR, and the manufacturer rep gets the data the next time they walk in.

## Why accuracy compounds

The compounding math is the reason receiving discipline matters more than it feels like it should.

- A branch receiving 95% accurate compounds to a 92% counter accuracy (3 points of pick error stack on top of receiving error)
- A 92% counter accuracy compounds to an 89% customer-facing fill rate (3 more points of order-coordination error)
- An 89% customer-facing fill rate translates to a contractor experience of roughly 1 in 9 orders short

A 5-point slip at receiving turns into an 11-point slip at the customer. The branch manager who treats receiving as "just receiving" loses fill rate they cannot earn back at the counter. The branch manager who treats receiving as the foundation of fill rate sees the trade clearly.

## Freight claims

Freight claims are the receiving-detected damages and shorts that the branch files against the carrier (LTL, parcel) or the vendor (vendor freight). The number that matters: freight claim dollars as a percentage of inbound freight cost. A healthy branch runs under 1% — most carriers and most vendors don't damage or short above that rate.

Two failure modes around claims:

1. **Under-filing.** Receiver sees the damage, the driver leaves, nobody files. The claim window (typically 5 business days for LTL, 24 hours for some manufacturers) closes and the branch absorbs the loss. Filing rate matters more than win rate — every damage gets a claim, even the small ones.
2. **Over-absorbing.** Damaged unit gets pulled to the side, written off as "we'll figure it out," and three months later the controller asks why the freight-loss line is $12K. Every absorbed damage is a claim that should have been filed.

The receiving lead and the branch manager should review the claim log weekly. Five minutes, every Monday.

## Dock-to-stock time

Dock-to-stock is the time from when a shipment hits the dock to when the SKUs are on the bin and available for pick. A healthy branch runs 4–8 hours for normal inbound, same-day for hot-shot receipts on back-ordered SKUs.

Long dock-to-stock has two costs. The first is fill-rate exposure — a customer ordering at 10 AM may not be able to pull a SKU that was received at 7 AM if the receiver hasn't put it away yet. The second is cycle-count error — uncounted received stock sitting on the dock distorts the cycle-count variance.

The branch manager doesn't time every shipment; the manager spot-checks the receiver's work rhythm. If yesterday's afternoon inbound is still on the dock at 10 AM today, the receiver is behind. If a back-ordered hot-shot received at 8 AM isn't on the bin by 10, the back-order customer doesn't get the call back today.

## What gets logged

Every receiving error and freight claim gets a one-line entry in the branch's receiving log — date, PO, vendor, line, error type, dollar value, claim status. A month of those lines makes the vendor pattern visible. A quarter of them makes it actionable on the next vendor QBR.

## When this is not the branch manager's problem

The branch manager owns the discipline; the receiver and the receiving lead own the execution. If receiving accuracy is structurally low for months and no intervention sticks, the conversation is about training, staffing, or process — not about the receiver as a person. Surface the data, work the process. People decisions are between the manager and HR, not between the manager and the metric.
