---
title: Rebate Reconciliation Summary Template
type: template
category: output-templates
confidence: High
source: Tenexity field experience
date_added: 2026-04-26
related: [13-reconciling-accruals-against-purchase-history, 14-identifying-threshold-near-misses, 16-retroactive-claim-with-statute-of-limitations]
tags: [template, reconciliation-summary, controller, deliverable, action-list]
---

# Rebate Reconciliation Summary Template

> The deliverable the user takes from a reconciliation session to their controller. One page per program, plus a cover summary. Designed to be readable in 10 minutes by someone who didn't sit in the reconciliation.

## Cover summary

```
REBATE RECONCILIATION SUMMARY
Period: [program year start] – [period end]
Distributor: [name]
Reconciliation prepared: [date]

PROGRAMS RECONCILED: [N]

TOTAL EARNED (per program math): $[X]
TOTAL ACCRUED (per vendor statements): $[Y]
TOTAL RECEIVED YTD: $[Z]

GAP TO INVESTIGATE: $[X − Y]
RECOVERABLE LEAKAGE IDENTIFIED: $[K]
NEAR-MISS RECOVERY (if pushed): $[M]
UNRECOVERABLE LEAKAGE (post-mortem): $[N]

STATUS BY PROGRAM:
  [Vendor 1] [program type] - [GREEN / YELLOW / RED]
  [Vendor 2] [program type] - [GREEN / YELLOW / RED]
  ...
```

Status definitions:
- **GREEN** — earned, accrued, and (where due) received all match within rounding
- **YELLOW** — gap identified, recovery action defined, no escalation needed
- **RED** — material gap, escalation needed, controller and possibly CFO involvement

## Per-program detail (one page each)

```
PROGRAM: [Vendor name — program type — program year]

Program structure:
  Type:                [volume / growth / mix / SPA / co-op-MDF / hybrid]
  Variant:             [tier-by-tier / cumulative-retroactive / rate-stacking]
  Qualifying base:     [definition — what's in, what's excluded]
  Threshold(s):        [list with rates]
  Program year:        [start – end]
  Payment timing:      [quarterly / semi-annual / annual]
  Claim window:        [days/months]

Reconciliation:
  Qualifying purchases (per us):    $[A]
  Qualifying purchases (per vendor): $[B]
  Base reconciled:                   [YES / NO — if NO, see note]

  Earned per program math:           $[C]
  Vendor's accrued amount:           $[D]
  Cash received YTD:                 $[E]

  Earned vs. accrued gap:            $[C − D]
  Accrued vs. received gap:          $[D − E]

Gap analysis:
  Nature of earned-vs-accrued gap:   [base / variant / calculation / unknown]
  Specific source identified:        [yes/no — describe]
  Recovery path:                     [file claim / escalate / accept]
  Estimated recoverable:             $[F]
  Estimated unrecoverable:           $[C − D − F]

Near-miss assessment (if applicable):
  Days remaining in program year:    [N]
  Distance to next threshold:        $[shortfall]
  Push value:                        [N]%
  Memo to sales team drafted:        [yes/no — see Appendix]

Action items:
  ☐ [Specific action 1 — owner, deadline]
  ☐ [Specific action 2 — owner, deadline]
  ☐ [Specific action 3 — owner, deadline]

Notes for controller:
  [Anything affecting accrual recognition, audit, or accounting treatment.
   Not advice — questions to surface with the auditor.]
```

## Master action list (final page)

```
ACTIONS THIS WEEK:
  ☐ [Highest-priority filings — within-window claims]
  ☐ [Specific data requests to vendors needed to close base reconciliations]

ACTIONS THIS MONTH:
  ☐ [Filings due before program-year claim window closes]
  ☐ [Memos to sales team on near-miss windows]

ACTIONS THIS QUARTER:
  ☐ [Process changes from the post-mortem on unrecoverable leakage]
  ☐ [Annual program renewal reviews]

DECISIONS NEEDED FROM LEADERSHIP:
  ☐ [Items with material accrual / accounting impact — controller / CFO call]
  ☐ [Items requiring escalation above vendor-rep level — VP-level call]
```

## How the specialist uses this template

The specialist generates the cover summary first (one page), then a per-program page for each program reconciled, then the master action list. The user takes the document to their controller; the controller converts the action list into assignments.

## When to apply

Apply this template at the close of every reconciliation session. The reconciliation isn't complete until the document is generated — the act of writing it forces the specialist (and the user) to confirm the gap analysis and the recovery path are specific enough to act on.

## Common mistakes

- **Vague gap descriptions.** "Difference in calculation" is not actionable. "Vendor's accrual base excludes returns; ours includes returns" is actionable.
- **Generic action items.** "Follow up with vendor" is not an action item. "File claim against XYZ Co. for [period] underpayment of $14,200 by [date]" is.
- **Skipping the master action list.** The per-program detail is for the controller; the master action list is for the user. Both are needed.
