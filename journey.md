---
title: The Journey
nav_order: 2
---

# How we got here

A chronological account of the build. Dates are 2026. Every phase ends with the lesson that generalizes — those lessons are the real deliverable of this page.

## Phase 0 — The inherited system (late June)

The codebase began life as an email cold-outreach agent and was repurposed into a phone-first SDR pipeline: source local businesses → crawl/enrich → score against an ICP → compliance screen → export ranked call lists. Email paths were demoted to dormant legacy. An optimization loop got it to "launch-inventory ready" on paper, but the canonical docs lagged reality badly (the active workstream was labeled "legacy"), the repo had **zero version control history**, and the ops host ran a copy nobody could diff.

> **Lesson:** docs that mislabel the live workstream are worse than no docs. The first fix of any takeover is making the repo self-describing and putting it under version control.

## Phase 1 — Audit under fire (July 2)

While a live paid run was mid-flight, a full audit found and fixed, same-day, adversarially-verified:

- **Crash fragility**: the Google Places client had zero transport-error handling — one network blip would kill a country run mid-spend, and the spend record with it. Fixed with bounded retries + a per-query error budget + crash reports that always record spend.
- **Gate inconsistency**: two Firecrawl commands could make paid calls with no approval flag. Gated.
- **Config parsing that silently disabled safety gates on typos.** Boolean env parsing now fails fast, loudly, naming the variable.
- A **quality gate that failed an entire market over one bad row.** Softened to per-row exclusion with a systemic threshold.

The run itself finished green: three markets, spend pinned exactly at cap. That gave us trustworthy baseline data for what came next.

> **Lesson:** audit the machine while it runs — the live run is the best test fixture you will ever get. And silent retries/silent fallbacks are how systems lie to you; make every degradation loud.

## Phase 2 — The results told on themselves (July 3)

The completed wave delivered **1,153 adjacent rows against a 3,000-row target (38%)**. Forensics on the run's own data explained every miss:

| Finding | Number |
|---|---|
| Budget consumed by a channel creating zero accounts | 75% (5,400 of 7,200 units) |
| Call-list rows also present in the previous run | 38–42% per market |
| Rows with a named human contact | **0%** |
| Rows tied at the maximum score (no rank order) | 31–41% per market |
| Vehicle-towing companies scored top-tier via the word "recovery" | 16 |
| Top-tier rows whose "evidence" was templated mock text | up to 48% (ME) |
| Arabic search queries in a bilingual market | 0 |

> **Lesson:** measure yield per unit *per channel*, and read your own artifacts adversarially. Every one of these facts was sitting in the run's database — nobody had queried it.

## Phase 3 — One implementation wave to fix the machine (July 3)

Seven parallel workstreams, each on disjoint files, then reconciliation, two adversarial verifiers, and a full-diff adjudication. Shipped in one day:

1. **Scoring guards** — evidence-grounding (no real crawl → hard score cap below the top band), vehicle/goods/data-"recovery" collision disqualifier, massage-only and mobile-only caps, a chain/franchise bonus, and a rescale that killed the score-100 pileup. Guards also re-apply *on top of* any LLM opinion — an AI rescore cannot resurrect a towing company.
2. **Offline rescore tool** — replay score→compliance→export→gate against a *copy* of any past run's database. Zero provider calls. This is what made "regenerate the portfolio for free" possible.
3. **Cross-run suppression store** — every sourced identity (domain/phone/place-id/name+city) accumulates in a store consulted at account creation and portfolio merge. Includes a shared-platform-domain denylist (booking sites host many unrelated businesses — one spa on a booking platform must not suppress every other spa there).
4. **Localization** — Arabic intent terms across all ME tiers with script-matched language codes; a UK idiom pass replacing US phrasing; vehicle-recovery exclude terms.
5. **Budget rebalance** — the zero-yield channel to 0; the productive channel roughly tripled; a capped phone-enrichment allowance; per-market caps unchanged.
6. **Named-contact enrichment** — person-search by domain with title-priority pick, spend-gated like every other paid path.
7. **Ops polish** — retry logging, real dollar cost telemetry via a per-unit cost map, quality-gate row exclusion.

Verification mattered: the adversarial pass found (and we fixed pre-ship) a cross-agent signature skew that would have silently failed every LLM rescore, the shared-domain suppression hazard *proven against our own data* (one booking domain hosted three distinct businesses), and a floor bug that would have fired one unbudgeted query on disabled channels.

> **Lesson:** parallel implementation is fast but creates integration skew — pay for two independent adversarial verifiers with different lenses plus one human-grade full-diff read. They pay for themselves the first afternoon.

## Phase 4 — Free regeneration + LLM judgment (July 3)

Re-scored the 14,252 already-purchased accounts with the fixed scorer: score-100 ties 475 → 156, all but one of the 16 towing companies gone, mock-evidence rows capped out of the top band. Then an **LLM pass over the top 400 rows** (via a local CLI agent session — no API key infrastructure) took ties to **zero** and caught what keywords cannot:

- Addiction-recovery clinics riding the "recovery" keyword (a 99-scored addiction-treatment facility had been ranked as a wellness prospect).
- An equipment *retailer* at score 100 (seller, not operator).
- The one surviving towing company — identified by reading its **Arabic** name (the words meant "winch recovery").

Result: 1,092 adjacent rows, honestly ranked, with 517 rows annotated as overlapping the prior run.

> **Lesson:** heuristics for recall, LLM judgment for precision at the top of the queue — in that order, with hard guards that neither can override.

## Phase 5 — Wave 2 with the fixed machine (July 3–4)

Same per-market caps, rebalanced internals, suppression active, supervised end-to-end:

- **~42,700 already-known results skipped at creation** — spend went to *new* businesses only. Cross-wave duplicates in the merged portfolio: **one**.
- **Middle East 3.4×** (125 → 430 adjacent rows; 34.6% qualification rate) — the Arabic queries did in one wave what budget alone never would.
- **US 715 rows** → combined with wave 1, **1,225: first market past its 1,000 target**.
- **UK went *down*** (339) with 12k known businesses suppressed — that is a **saturation signal**: the current intent terms are mined out; the fix is new phrasing, not more budget.
- Real dollars on every row of spend telemetry: **$168 total**.

Named-contact enrichment then attached 75 decision-maker names across the top bands (hit rates: ME 44%, UK 16%, US deep-tail 6% — market structure, not provider luck).

> **Lesson:** a saturation signal is as valuable as a yield win — it redirects the next dollar. And enrichment hit rates are a property of *market structure*; measure before you scale spend.

## Phase 6 — Continuing iteration (July 5+)

The configs keep evolving (a `strategic` tier for hotels/resorts/franchise operators has since been added to the ME profile, ICP refinements continue). That is the point: the machine is now safe to iterate on — budgets are capped and preflighted, junk classes are guarded, prior spend is remembered, and every wave's artifacts are self-documenting.

See **[How to iterate](iterate.html)** for the current backlog and the rules that keep changes safe.
