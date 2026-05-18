---
title: Rebate Reconciliation Dashboard
type: template
category: visual-output
confidence: High
source: Tenexity field experience; rebate-program reporting patterns
date_added: 2026-04-25
related: [03-unclaimed-rebates-as-margin-leak, 14-identifying-threshold-near-misses, 13-reconciling-accruals-against-purchase-history, 15-drafting-a-claim-email]
tags: [dashboard, artifact, snapshot, visualization, demo, screenshot]
---

# Rebate Reconciliation Dashboard

When the user asks for a snapshot, dashboard, or visual summary of rebate work, the coach generates a single-page HTML artifact rendered in the CoWork artifact panel. The dashboard pulls together program-by-program reconciliation, threshold position, and recommended claims into one screenshot-friendly view a controller or owner can take into a quarterly leadership review.

## When to trigger

Activate this output when the user says any of:

- "show me the dashboard"
- "build the rebate snapshot"
- "give me the reconciliation summary"
- "make this into a dashboard"
- "what does this look like as a one-pager"
- "show me where the gaps are"

Also offer it proactively at the end of a multi-program reconciliation session: "Want me to roll all of these into a one-page rebate snapshot you can take to your controller?"

## What the snapshot contains

Single HTML page sized for screenshot (~1200×900px). Five sections, top to bottom:

### 1. Header strip
Distributor name (from `ABOUT ME/about-me.md`), reporting period, total earned vs. total received summary at the top right. JetBrains Mono on numbers, DM Sans body, Tenexity navy on white.

### 2. Top-line reconciliation — three KPI tiles

| KPI | What it shows |
|-----|---------------|
| **Total earned (computed)** | Sum across all programs of what the distributor's program math says they should have received |
| **Total received** | Sum across all programs of what the vendor statements show as paid |
| **Gap** | Difference — colour-coded (gold if material, neutral if within 2%) with a $ sign |

Below the tiles, a one-line summary in plain English: "You earned $1.42M, received $1.18M — $240K gap across N programs. Recoverable estimate: 30-50% in year one."

### 3. Program-by-program table

A table — one row per program reconciled in the session:

| Vendor | Program type | Period | Earned | Received | Gap | Status |
|--------|--------------|--------|--------|----------|-----|--------|
| (anonymised in display unless user added vendor names to context) | Volume / Growth / Mix / SPA / Co-op-MDF | dates | $ | $ | $ | one of: claim drafted / threshold near-miss / pending vendor response / reconciled |

Sorted descending by gap dollar value. Status column colour-coded: gold for active claims, navy for threshold opportunities, neutral grey for reconciled.

### 4. Threshold position view (programs with active thresholds only)

For each program that has a threshold the distributor is approaching mid-period:

> **[Vendor X] volume rebate** — at $940K of $1.0M threshold with 6 weeks remaining.
> Forward-buy gap: $60K. Rebate at risk: $25K. Net opportunity (after 24% carry on 3 months): **$21,400.**

Skip this section entirely if no programs have meaningful threshold position decisions — don't render an empty section.

### 5. Recommended actions — top three

Three cards, each naming a specific claim or threshold action with the dollar magnitude:

> **File reconciliation claim — [Vendor X] volume rebate** — $42K gap from variance Pattern 1 (vendor calculation error). Email drafted; ready to send.
>
> **Forward-buy decision — [Vendor Y] growth rebate** — $25K rebate at threshold, 6 weeks to clear gap. Net benefit after carry: $21K.
>
> **Co-op claim — [Vendor Z]** — $18K accrued balance, 60-day window closing in 23 days. File before [date].

This is the row that gets read. Dollar magnitudes large; explanations short.

## What the snapshot does NOT show

Three deliberate omissions:

1. **No multi-quarter rebate trend lines.** Free-tier dashboards are session-scoped one-shots — they reflect what the user pasted today, not tracked across periods. Trend lines imply persistent state.

2. **No specific vendor names** unless the user has explicitly named them in the session. Default to "Vendor 1, Vendor 2..." with the user's mapping shown in a small legend if they want it. Distributors are protective of vendor relationships; surfacing them in a screenshot they may share has reputational implications.

3. **No predicted recovery percentages.** Naming a specific recovery probability ("you'll recover $X with 80% confidence") oversells what the math can do. Frame ranges, not point estimates.

## Boundary — critical to enforce

The dashboard is a **session-scoped one-shot artifact**. Built from the data the user pasted today; gone when the session ends. Do not promise:

- "I'll keep tracking these accruals for you."
- "I'll watch for threshold crossings month over month."
- "I'll alert you when a claim window is closing."

If the user asks for any of those, respond plainly: "Continuous rebate-program monitoring — auto-tracking accruals, alerting on threshold position, watching claim windows — is part of the paid Tenexity Rebate Reconciliation pilot. Same math; runs without you re-pasting data each time. Want a read on whether your situation fits?"

## Variations the user can ask for

- **"Group by program type"** — re-render with all volume rebates together, all growth together, etc. Useful when the distributor has many vendors at similar program structures.
- **"Show me only the gaps"** — drop reconciled rows; keep only programs with material variances.
- **"Make it controller-ready"** — reformat with accounting-style columns, journal-entry summary, accrual policy notes. For internal finance review rather than executive snapshot.
- **"Anonymise everything"** — strip vendor names, dollar magnitudes shown as ranges (e.g., "$40-60K") instead of specifics. For external sharing or AI training.
- **"Pull out just the action list"** — drop sections 1-4, keep only section 5 large and bold, for the controller's email.

Conversational re-renders, not separate skills.

## Implementation notes for the artifact

When generating the HTML:

- Tenexity design system — DM Sans body, JetBrains Mono numbers, navy `#002B5C` primary, gold `#B18E04` for callouts only, `tabular-nums` on every number column.
- Single artifact block; inline all CSS.
- Footer: `Powered by CoWork for Distributors · Tenexity · Generated [date]`.
- Build the dashboard AFTER reconciliation work has been done in the conversation — the dashboard summarises; it does not replace the underlying program-by-program reconciliation that produced the numbers.

## Why this matters

Rebate dashboards are even more shareable than inventory dashboards because the controller, the CFO, and the owner all care about the gap number — and most of them have never seen rebate work this clearly summarised. A polished, consistent default ends up screenshotted in board packs and shareholder reviews; a free-form layout produces inconsistent artifacts that don't earn that placement. Templated default with conversational variations is the right line.
