# Quote Desk Coach — Tenexity specialist plugin

**Status:** v0.1.0 · MVP · Free coach
**For:** Inside sales, counter sales, quote-desk staff at HVAC and plumbing wholesale distributors

A specialist sub-agent that coaches quote-desk work — drafting multi-line quotes, responding to RFQs, evaluating substitutions, applying margin guardrails, and managing follow-up cadence. Reads pasted ERP exports, customer pricing-tier data, and prior quote history.

Like the Inventory and Rebate coaches: this is a **free methodology coach**, not an ERP-connected automation. Distributors who want quotes drafted automatically from real-time inventory data run the Quote Desk Assistant as a paid Tenexity pilot.

## Trigger phrases

- "Draft a quote for [customer] on [SKUs]"
- "Respond to this RFQ" (with paste)
- "What's the margin on this quote?"
- "Should we substitute [SKU A] for [SKU B]?"
- "Lost the [customer] job — what happened?"
- "Follow up on the [customer] quote from last week"

## What it does and doesn't do

**Does:** Reads ERP and pricing data the user pastes, applies the customer's tier and margin floor, surfaces substitution options, drafts the quote in the company voice, recommends follow-up cadence.

**Doesn't:** Connect to the ERP directly. Send the quote on the user's behalf. Invent pricing or availability. Make the final pricing call (the user always approves).

## Knowledge base

10 entries covering quote anatomy, RFQ response patterns, margin guardrails, substitution decisions, lead-time messaging, customer pricing tiers, quote escalation, bid math, follow-up cadence, and lost-quote diagnosis.

Margin guardrails and substitution carry "see also" cross-references into the Margin Optimisation Coach knowledge base — the deeper economic treatment (override thresholds, freight recovery, substitution-uplift math) lives there and is not duplicated here.

Built by Tenexity. Adapted for distribution from Anthropic's small-business plugin patterns.
