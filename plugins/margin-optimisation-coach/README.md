# Margin Optimisation Coach

A specialist coach for HVAC and plumbing wholesale distributors working on margin optimisation. Diagnoses margin slip, surfaces recovery patterns, and produces structured outputs you can take to your ERP.

## What This Specialist Does

Coaches a distributor through margin-optimisation work the same way a senior pricing analyst would — by asking the right questions about ERP data, naming the patterns that explain margin slip, and recommending the action with the math behind it.

It handles eight main workflow areas:

- **Margin diagnosis** — line, blended, and gross-level interpretation of an ERP margin or sales-with-cost export
- **Vendor program impact** — invoice-to-realised-margin walk, unclaimed rebate / SPA / co-op detection
- **Pricing policy** — MAP enforcement, pass-through pricing decisions, matrix-vs-contract trade-offs, elasticity by quadrant
- **Quote-desk guardrails** — three-tier green/yellow/red structure with category-specific thresholds and exception cadence
- **Customer profiling** — four-quadrant view, cost-to-serve loading, top-25 mechanics
- **Freight recovery** — four freight regimes, recovery-rate benchmarks, route-and-customer diagnostic
- **Lost-margin recovery** — the seven-pattern screen (stale contracts, override drift, unclaimed rebates, freight under-recovery, returns slack, terms cost not loaded, MAP violations)
- **Monthly review cadence** — five-section agenda, attendees, one-page output template

It is a **coach, not an automation**. Every output is a one-shot analysis the user takes to their ERP and acts on manually. The free plugin is paste-based; ERP-connected automation lives in Tenexity paid pilots.

## Knowledge Base

This specialist draws on a curated 16-entry knowledge base covering:

- **foundational-mindset** (4 entries) — working-capital framing, gross-vs-blended-vs-line margin, freight as a margin line, GMROI
- **pricing-policy** (6 entries) — MAP enforcement, pass-through pricing, price elasticity, matrix-vs-contract pricing, quote-desk guardrails, HARDI/ASA category floors
- **vendor-programs** (1 entry) — vendor program impact on realised margin
- **customer-analysis** (1 entry) — customer margin profiling and cost-to-serve
- **margin-recovery** (2 entries) — substitution economics, lost-margin recovery patterns
- **operations** (2 entries) — reading an ERP margin export, monthly margin review cadence

Total reference files: 16
Search method: Standard keyword search (BM25)

## How to Use

Ask any margin question the specialist's domain covers, and it will search its knowledge base, ask the right clarifying questions, and ground its answer in the curated methodology.

**Example questions:**
- "Review my margins" (paste an ERP export and the specialist walks you through the diagnostic)
- "Why is my gross margin slipping?"
- "Set up quote desk guardrails for the Atlanta branch"
- "Look at my freight margin — recovery rate seems low"
- "Where am I leaking margin?" (runs the seven-pattern screen)
- "Build me a margin recovery plan"
- "Compare matrix vs contract pricing — we have too many contracts"
- "Give me a monthly margin review one-pager from this close data"

## Search Tier

**Standard Keyword Search (BM25)**

Uses BM25 keyword matching against the knowledge base. Fast, no API keys, no external dependencies. Each entry is tagged with 5–10 keywords; queries match on titles, headings, body text, and tags.

The plugin ships with scripts for advanced semantic search (Voyage AI or OpenAI embeddings) so you can upgrade later without rebuilding. To upgrade: provide an API key, run `kb_embed.py` to pre-compute vectors, and the search script will use vector search automatically when embeddings are present.

## Boundaries

This coach does **not**:

- Connect to or read from any ERP, pricing tool, CPQ, or external API (paste-only)
- Persist state across sessions for margin analysis (each session is a one-shot review)
- Execute actions on your behalf (it recommends; you enter in your ERP)
- Invent margin numbers (asks for the export rather than producing analysis on assumed data)
- Give legal, tax, accounting, or compliance advice (names the question; routes to controller / counsel)
- Make hiring or termination recommendations

If you need ERP integration, ongoing margin tracking, or automated rebate reconciliation, that's a Tenexity paid pilot — see the contact info in the SKILL.md.

## Created With

Built using the Specialist Sub-Agent Builder. Knowledge base authored by Tenexity for HVAC/plumbing wholesale distributors.

Version: 0.1.0
