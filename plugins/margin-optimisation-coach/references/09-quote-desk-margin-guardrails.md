---
title: Quote-Desk Margin Guardrails
type: framework
category: pricing-policy
confidence: High
source: Tenexity field experience; common P21 / Eclipse quote-desk configurations
date_added: 2026-05-18
related: [02-gross-vs-blended-vs-line-margin, 07-price-elasticity-in-distribution, 08-category-margin-floors-hardi, 12-matrix-pricing-vs-contract-pricing]
tags: [quote-desk, guardrails, override-discipline, approval-thresholds]
---

# Quote-Desk Margin Guardrails

**TL;DR:** Quote-desk guardrails are the rules that stop a counter rep, inside salesperson, or outside rep from quoting below a target margin without a sign-off. The three-tier green/yellow/red structure is the field standard. The guardrail's value comes from enforcement, not from paper — and paper guardrails with no enforcement are the most common pattern in mid-size distributors.

## The three-tier pattern

| Zone | Margin level | What happens |
|------|--------------|--------------|
| **Green** | At or above target margin for the category | Quote releases without sign-off |
| **Yellow** | 1–5 points below target | Quote releases but is flagged; manager review at end of day |
| **Red** | More than 5 points below target | Quote held; requires manager (or higher) sign-off before release |

The specific basis-point thresholds vary by category. The structure does not — three zones, with the middle zone catching the bulk of override activity for review.

## Suggested thresholds by category

Starting points for a mid-size HVAC/plumbing distributor. Tune to your book.

| Category | Green floor | Yellow floor | Red floor |
|----------|------------|--------------|-----------|
| Copper tube and fittings | 18% | 14% | 10% |
| PEX systems | 22% | 17% | 13% |
| Branded condensing units | 20% | 16% | 12% (MAP check) |
| Specialty controls | 32% | 26% | 20% |
| Water heaters | 20% | 16% | 12% |
| Refrigerant | 20% | 16% | 12% |
| HVAC accessories | 32% | 26% | 20% |
| Plumbing specialties | 30% | 24% | 18% |

Anchor each zone to the bottom of the trade-association benchmark range (see entry 8), not the middle. Yellow at the floor, green above, red 5 points below the floor.

## Approval routing

The escalation matters as much as the threshold.

- **Yellow zone:** Logged with reason code (customer-defending, competitive-meet, project-bid, large-order). Reviewed end-of-day by branch manager.
- **Red zone:** Held in queue. Branch manager or sales manager signs off before release. Above 10 points below target — or below MAP on branded equipment — needs ownership or pricing manager sign-off.

The reason code is the operational discipline. "Competitive-meet" with the competitor name and quoted price is a valid override. "Customer asked for it" is not.

## Exception report cadence

- **Daily** — yellow-zone override summary. Volume and reason-code distribution. Five minutes at end-of-day.
- **Weekly** — red-zone overrides reviewed line by line. Who released, who approved, what reason.
- **Monthly** — override patterns by rep, by customer, by category. Look for: same rep overriding the same customer repeatedly without escalation; same customer pulling overrides across multiple reps; categories where the yellow zone has become the de facto target.

## The four failure modes

1. **Guardrails on paper, bypassed in practice.** ERP has the rules; reps know how to "approve themselves" or get a manager to rubber-stamp. Most common pattern in 30–50% of mid-size distributors Tenexity has reviewed.
2. **Yellow zone becomes the new target.** Reps quote into the yellow zone because they know it releases without hold. The "target margin" silently drops 3 points. Detection: look at the distribution of quote margins. If most quotes cluster in the yellow zone, the guardrail has shifted.
3. **Same-customer override pattern.** One customer pulls overrides across many quotes. Sometimes legitimate (large volume, sticky relationship); often unmanaged margin erosion. Flag at 10+ overrides per quarter on one customer.
4. **Rep-specific override skew.** One rep has 3× the override rate of peers. Either selling to a different customer book (legitimate) or has loose discipline (coaching opportunity).

## What to ask the user when this comes up

- "Does your ERP enforce the guardrail at quote release, or just flag it for review?"
- "Who is authorised to approve the yellow zone? The red zone?"
- "Do you pull an override-reason-code report? How often?"
- "What's the override rate as a percentage of total quotes? (Healthy: <15%. Concerning: >25%.)"

## Tools that help

- **P21 and Eclipse:** Both support tier-based margin enforcement at quote and order entry. Configuration is non-trivial; vendor implementation specialists usually do this.
- **Override-reason dropdown:** Force a reason code at the moment of override. Don't let reps free-text.
- **Daily exception email:** Auto-generated, sent to branch manager. Read every morning, even if nothing requires action.

## Boundary

Guardrail policy is yours to set. The coach can show the structure and suggest thresholds, but the specific levels depend on your customer mix and your competitive set. Don't impose national-average thresholds on a local market that doesn't support them.

## Related entries

- `02-gross-vs-blended-vs-line-margin` — guardrails operate at the line level
- `07-price-elasticity-in-distribution` — different customers warrant different guardrail thresholds
- `08-category-margin-floors-hardi` — the benchmark range anchors the green/yellow boundary
- `12-matrix-pricing-vs-contract-pricing` — contract pricing bypasses the guardrail; that's where contract drift hides
