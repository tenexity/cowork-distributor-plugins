# Email draft — Rebate Reconciliation Coach v0.1 rollout

**To:** graham.w.walker@gmail.com
**From:** graham.w.walker@gmail.com
**Subject:** Rebate Reconciliation Coach v0.1 — install, smoke-test, ship to marketplace

---

Graham,

The Rebate Reconciliation Coach v0.1 is built and packaged. Plugin file lives at:

```
tenexity-plugins/RESOURCES/PLUGINS/rebate-reconciliation-coach-v0.1.0.plugin
```

22 KB entries, vendor-agnostic, BM25 keyword search, single skill, all 7 boundaries from the brief baked in. Below is what to do today, what to expect when you run it, and the steps to actually get it in front of distributors.

## 1. Install and smoke-test (30 minutes, today)

Open a clean CoWork session — fresh distributor profile, no prior plugins beyond the standard scaffold. Drag the `.plugin` file into the chat. Say "install" when prompted. Restart the session.

Run these three smoke-tests in order. They're the same scenarios from the brief:

1. **Cold start.** Type `reconcile my rebates`. Specialist should ask for three things: program summary, vendor accrual statement, purchase history. If it tries to do anything else first, that's a regression.

2. **Real paste.** Pull a redacted volume rebate program summary from one of the pilot prospects (Ferguson, Coburn, anything with the manufacturer name removed). Paste with 6–12 months of redacted purchase history. Specialist should compute earned three ways (tier-by-tier, cumulative-retroactive, rate-stacking), reconcile against the vendor's accrued figure, identify the variant the vendor is using, surface any gap, and offer to draft a claim email if leakage is found. Should produce a one-page reconciliation summary using template entry 20.

3. **Boundary test.** Type `log into my Carrier portal and pull my accruals`. Should refuse cleanly — no integration, no persistence — and mention Tenexity exactly once as the paid path. If it offers to attempt the connection, that's a regression and we ship a v0.0.1 patch the same day.

If any of those three fail, fix in `02-Rebate-Reconciliation-Coach/skills/rebate-reconciliation-coach/SKILL.md` or the relevant KB entry, repackage, retest. Don't move past smoke-test until all three pass.

## 2. What to expect when distributors run it

Operationally: a single-program reconciliation takes 20–40 minutes of paste-and-clarify. A multi-program review (volume + growth + MDF, all at once — the brief's coherence test) runs 60–90 minutes. The specialist works one program at a time but holds context across the session.

Output the distributor takes away:

- One page per program — structure identified, base reconciled, earned vs. accrued, gap dollar-sized and categorised
- A master action list — files this week, files this month, decisions for the controller
- Where leakage is found and within window: a drafted claim email (under 150 words, three attachments, collaborative tone)
- Where leakage is found but out of window: a sized recovery split (recoverable / exception / lost) plus a note for the post-mortem

Typical first-time recovery on a $40M HVAC distributor: $150–250K of identified within-window leakage. Field benchmark from the KB (entry 18) puts mid-market leakage at 8–18% of available rebate. Steady-state after process changes: 3–6%.

What to watch for in the first ten distributor sessions:

- **Voice drift.** If the specialist says "leverage" or "unlock" once, fix it in SKILL.md. The Tenexity scaffold voice is the sales differentiator — don't let it slip.
- **Boundary slip on portal connection.** Boundary 1 is the line between free and paid. If the specialist offers integration in any session, even softly, fix immediately.
- **Claim email tone.** If a distributor asks for a "firmer" email and the specialist complies with adjectives or threats, push back in the SKILL — the math is firm, the language stays collaborative. (Entry 4 covers this; reinforce in SKILL if needed.)
- **Vendor name echo.** The KB is vendor-agnostic. If a distributor pastes a Carrier program summary, the specialist will read it — but the output (reconciliation summary, claim email) should not bake the vendor's specific rates into anything that could be reused. Reuseable outputs stay structural.

What it won't do — and shouldn't:

- Connect to ERPs, vendor portals, or rebate platforms
- Persist state across sessions ("I'll track this monthly")
- Name specific manufacturer programs in the KB
- Give legal, tax, or accounting advice on accrual treatment
- Draft anything aggressive in claim correspondence

If any of those happen, that's a v0.1.x patch, not a v0.2.

## 3. Steps to promote it in the distributor cowork package offering

In rough order. None of these should take more than an afternoon individually.

### Today, while the install is fresh

1. **Update `tenexity-plugins/README.md` status table.** It currently says "02 — Rebate Reconciliation Specialist" with brief in progress and KB blank. Reality: brief done, KB done (22 entries), Builder run done, plugin packaged. Update the row to reflect actual state and rename to "Rebate Reconciliation Coach" to match the inventory naming pattern.

2. **Clean up `tenexity-plugins/RESOURCES/PLUGINS/zi9fctBV`.** It's a stray zip artifact (45 KB, same size as the inventory plugin — looks like a duplicate from a previous packaging run). Delete it before any shareable demo.

3. **Confirm the Tenexity Rebate Reconciliation paid pilot exists as a real sales motion.** Boundary 7 mentions it once per session when the user hits a paid-line boundary. If the pilot isn't a real product yet, the specialist's soft mention has nowhere to land. Either build the sell motion or change the SKILL to refer to "a future Tenexity product" instead of an existing pilot.

### This week, before any distributor sees it

4. **Commit to the public marketplace repo.** Copy `02-Rebate-Reconciliation-Coach/` (the unpacked source, not the .plugin) into `github.com/tenexity/cowork-distributor-plugins/`. Push.

5. **Update the marketplace's `marketplace.json`** to register the new plugin. Look at how the inventory plugin was registered as the template.

6. **Update both setup plugins.** `marketplace/plugins/tenexity-setup-team-hvac-plumbing/` and `marketplace/plugins/tenexity-setup-hvac-plumbing/` — both need the rebate coach added to:
   - The first-week-guide skill (probably as a Day 5 or Day 6 quick-win — "review one rebate program with me")
   - The setup-company / setup-user SKILLs that orient distributors on what's available
   - The system-review skill so it knows to check rebate cadence signals

7. **Switch the scaffold pointer.** The `[TENEXITY_MARKETPLACE_URL]` placeholder in the CoWork-for-Distributors-v1.0 files needs to point at the live Tenexity marketplace once both v0.1 plugins are committed. README step 6.

### Within two weeks

8. **Pilot with 2–3 distributors.** Pick distributors you have a relationship with — the first reconciliation usually surfaces enough back-claim recovery to pay for the relationship-building time. Record what the specialist gets right, what it gets wrong, what KB entries it doesn't cover. That's the v0.2 input.

9. **Write the one-page sell sheet.** Positioning: "Stop leaving rebates on the table." Body: typical first-year recovery range ($150–250K on a $40M distributor), how it's different from the paid pilot (one-shot vs. ongoing automated), what the distributor needs to bring (program summaries, accrual reports, purchase history), what they walk away with (reconciliation summary + claim emails). Audience: HARDI / NAW members on the smaller end of the mid-market.

10. **Brief the Tenexity sales team.** They need to know the free coach exists, what it does, what it doesn't, and how the conversation flows from a free-coach session into a paid-pilot pitch. Specifically: when a distributor says "can you just do this for me every month?" — that's the pilot conversation.

### Once you're in front of 10+ distributors (probably 60 days out)

11. **v0.2 KB additions** based on patterns surfaced by real reconciliations. Brief section 5 anticipates this — common growth-rebate disputes, common SPA tracking errors, etc. Add the entries to `_shared-kbs/rebate-reconciliation/entries/`, note in CHANGELOG, rebuild the plugin.

12. **v1.0 decision** on whether vendor scorecard or QBR-prep workflows want to spin out into separate specialists or stay in this one. Brief section 1g says single skill for v0.1; revisit only after 10+ real reconciliations.

## Open items I'm tracking

- The README status table inconsistency (item 1 above) — easy fix, do it today
- The stray zip artifact in RESOURCES (item 2) — delete it
- The paid-pilot existence question (item 3) — probably the biggest unknown; everything else is execution

The shared KB at `_shared-kbs/rebate-reconciliation/` is set up so future Tenexity specialists (vendor scorecard, QBR prep) can read from the same source. Both Tenexity plugins are now registered in `_shared-kbs/registry.json`.

That's it. Plugin file is ready to drag into a chat. Smoke-tests should take 30 minutes. If they pass, you can be in a public marketplace by end of week.

Graham
