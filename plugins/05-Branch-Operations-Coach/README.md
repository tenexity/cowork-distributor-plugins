# Branch Operations Coach — Tenexity specialist plugin

**Status:** v0.1.0 · MVP · Free coach
**For:** Branch managers at HVAC and plumbing wholesale distributors

A specialist sub-agent that coaches branch managers through the daily operating rhythm of running a wholesale distribution branch — counter pulse, fill-rate triage, cycle counts, back-order resolution, branch P&L review, receiving efficiency, inter-branch transfers, morning huddle prep, seasonal stocking, vendor-allocation response. Reads pasted ERP exports, fill-rate reports, branch P&Ls, and back-order lists.

Like the Inventory, Rebate, Margin, and Quote Desk coaches: this is a **free methodology coach**, not an ERP-connected automation. Distributors who want branch metrics streamed live, alerts on fill-rate misses, and auto-generated transfer requests run the Branch Operations Assistant as a paid Tenexity pilot.

## Trigger phrases

- "Morning huddle prep for [branch]"
- "Check fill rate this week"
- "Plan a cycle count for [section]"
- "Walk me through the back-order list"
- "Review the [branch] P&L"
- "Branch metrics this week"
- "Transfer request from [branch]"
- "Seasonal stock plan for cooling season"
- "Carrier just flagged allocation — what do we do?"

## What it does and doesn't do

**Does:** Reads ERP exports, fill-rate reports, back-order lists, branch P&Ls, and receiving logs the user pastes. Surfaces the day's priorities, drafts huddle agendas, runs the math on transfer-vs-expedite decisions, frames the monthly P&L conversation, and helps the branch manager think through seasonal stock build.

**Doesn't:** Connect to the ERP directly. Commit to a transfer or an expedite on the manager's behalf. Make warehouse-safety recommendations (that's the warehouse manager's domain, not branch ops). Invent fill-rate, receiving-accuracy, or P&L numbers.

## Knowledge base

10 entries covering the daily counter pulse, fill-rate computation and triage, cycle-count rotation, back-order triage math, branch P&L reading, receiving efficiency, vendor-allocation response, inter-branch transfer initiation, daily huddle agenda, and seasonal stocking by climate zone.

Built by Tenexity. Adapted for distribution from Anthropic's small-business plugin patterns.
