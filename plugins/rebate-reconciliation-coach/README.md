# Rebate Reconciliation Coach

A specialist sub-agent that coaches HVAC and plumbing wholesale distributors through vendor rebate reconciliation. Paste program terms, accruals, and purchase history — the specialist walks the user through what's owed, what's been paid, where the gaps are, and how to file the claim. One-shot reconciliation — no integration, no persistence, no automation.

## What This Specialist Does

The user pastes vendor rebate program summaries, accrual reports, and purchase history. The specialist:

- Identifies the structural type of each program (volume, growth, mix, SPA, co-op/MDF) and the math that goes with it
- Reconciles what should have been earned against what was actually accrued or received
- Surfaces leakage — missed claims, expired programs, threshold near-misses, retroactive claim opportunities
- Drafts collaborative claim language the user can send to their vendor rep
- Always ends with a recovery-target list and the next-step actions for the controller

What it doesn't do: connect to ERPs or vendor portals, persist state across sessions, draft anything aggressive, give tax or audit advice on accrual recognition. Those boundaries are by design — this is the free coach. The paid Tenexity Rebate Reconciliation pilot handles the integration, ongoing tracking, and automated leakage detection.

## Knowledge Base

The specialist draws on a curated knowledge base covering:

- **program-foundations** — Rebates as earned-not-bonus, accrual vs. cash treatment, unclaimed rebates as a margin leak, vendor-relationship cost of aggressive claims
- **program-structures** — Volume, growth, mix, SPA, co-op/MDF program structures; threshold-cliff math; multi-tier rebate calculation
- **reconciliation-mechanics** — Reading a program summary; reconciling accruals against purchase history; identifying threshold near-misses
- **claim-management** — Drafting a claim email; retroactive claim sizing with statute-of-limitations math
- **benchmarks** — Rebate % of COGS by category, common leakage rates (HARDI/NAW field observations), statute-of-limitations norms
- **output-templates** — Reconciliation summary, claim email, growth-threshold-miss memo for the sales team

Total reference files: 22
Search method: BM25 keyword search

The KB is vendor-agnostic — no specific manufacturer trade names appear. Vendor-specific knowledge stays in the user's session paste.

## How to Use

Once installed, trigger the specialist by asking rebate reconciliation questions in your CoWork session. Phrases that trigger it:

- "reconcile my rebates"
- "review my rebate programs"
- "i think i'm leaving rebates on the table"
- "what rebates am i missing"
- "my vendor rebate accruals don't match"
- "help me file a rebate claim"
- "draft a rebate dispute"
- "review my growth rebate"
- "are my volume rebates being paid correctly"
- "spa pricing review"
- "co-op funds review"
- "mdf reconciliation"

Then paste the program summary, accruals, and purchase history when the specialist asks.

## Search Tier

**BM25 keyword search.** Fast, deterministic, no API key required. Suitable for a 22-entry knowledge base — well below the ~100-entry threshold where semantic search starts to matter.

The plugin also ships with `kb_vector_search.py` and `kb_embed.py` so a future v1.0 upgrade to semantic search doesn't require re-architecting the plugin.

## Versioning

- **v0.1** — first ship. 22 KB entries. Keyword search. Single skill. Strict boundaries. Vendor-agnostic.
- **v0.2** — adds KB entries for the patterns surfaced by the first 3 distributor reconciliations (e.g., common growth-rebate disputes, common SPA tracking errors).
- **v1.0** — only after 10+ distributors have completed real reconciliations. Possible split if vendor-scorecard or QBR-prep workflows emerge as separate enough to warrant their own specialists.

Each version published as a separate release in the Tenexity marketplace repo.

## Created With

Built using the Specialist Sub-Agent Builder plugin.
