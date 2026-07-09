---
title: How to Iterate
nav_order: 5
---

# How to iterate

The machine is now safe to change: budgets are capped and preflighted, junk classes are guarded and regression-tested, prior spend is remembered, and every run documents itself. This page is the map of which levers move outcomes, plus the rules that keep quality from regressing.

## The levers, ranked by measured impact

1. **Localization beats budget.** Arabic queries took ME from 125 → 430 adjacent rows on the *same* cap (3.4×). If a market underperforms, fix language/phrasing before adding spend. The `weak_review` segment is your phrasing mine — it's full of near-misses written in the market's own words.
2. **Channel mix by measured yield-per-unit.** Firecrawl consumed 75% of budget for zero net accounts (it ran last and deduped against everything already found). Check `provider_usage` vs accounts-created per provider in every run before touching the mix again.
3. **Term freshness vs saturation.** UK produced *fewer* rows in wave 2 with 12k known businesses suppressed — the current terms are mined out. New intent terms (from weak_review phrasing) are the fix; the saturation report per market tells you which state you're in.
4. **Precision at the top of the queue.** The LLM top-N pass exists because the last few percent of junk (addiction-recovery clinics, retailers, foreign-language collisions) is invisible to keywords and maximally visible to SDRs. Run it after any big rescore; keep N proportional to what SDRs will actually dial this week.
5. **Named contacts move connect rates** but hit rates are market-structural (ME 44%, US deep-tail 6%). Spend where the hit rate is, and only on bands SDRs will dial.

## Current backlog (as of early July)

| Item | Why | Size |
|---|---|---|
| UK intent-term expansion from weak_review phrasing | UK is term-saturated (339 rows in wave 2); gap 219 to target | config + one capped UK wave |
| ME wave with the new `strategic` tier (hotels/resorts/franchises) | tier added to the profile post-wave-2; the Arabic vein is still fresh; gap 461 | one capped ME wave |
| DNC/TPS-style screening ownership | every row carries an uncleared flag; nothing dials until a human owns this step | process decision |
| Call-outcome feedback loop in anger | `sdr-call-import` + the saturation "Outcome signal" section are wired; needs real dial outcomes to calibrate scores and segment ordering against meetings booked | starts when dialing starts |
| Suppression store: exclude-own-wave semantics | rebuilding a portfolio from an already-ingested run self-annotates every row; today's workaround is a filtered store view | small code change |
| Phone recovery for micro-SMBs | person-search providers can't see them; Places-heavy sourcing shrinks the phoneless pool structurally — revisit only if it stops shrinking | watch, don't build |
| LLM keys on the ops host | LLM rescore currently runs on a workstation via a CLI agent session; provisioning a key on the ops host would let waves self-refine | ops decision |

## Rules that keep iteration safe

These are encoded in the repo (tests, gates, config), not just prose:

1. **Never widen spend without the two-flag gate and a preflight that passes at ≤ cap.** Wave definitions must be tuned so planned units ≤ `provider_unit_cap` *by construction* — the preflight will block you anyway, but do the math in the YAML.
2. **Zero means zero.** Setting a channel's searches to 0 must produce 0 queries. Regression-tested; don't "temporarily" bypass it.
3. **Guards are non-negotiable.** New scoring ideas go *alongside* the guards, never in place of them, and an LLM opinion must be normalized back through them. If you add a guard, add the real-world-shaped fixture that motivated it to the tests.
4. **Every finished run gets ingested into the suppression store.** Future waves depend on it — this is what keeps acquisition spend pointed at *new* businesses.
5. **Docs describe the live workstream.** The repo's `AGENTS.md` is the operating manual; if you change command surfaces or wave shapes, update it in the same change. (This site is the narrative layer; `AGENTS.md` is the ground truth.)
6. **Evidence before "done".** Suite green is necessary, not sufficient: dry-run the real command shapes, read the run's own reports, and for anything touching spend or scoring, compare before/after on real data. The offline rescore tool makes that comparison free — use it.
7. **Config typos fail loudly by design.** If a wave refuses to start over an env var, that's the system working — fix the value, don't loosen the parser.

## Adding a market (the 90-minute version)

1. Copy the closest `config/countries/hbot.<market>.yaml`; set `market_slug`, `iso2`, region code, cities (neighborhood-level for dense metros), languages.
2. Write intent tiers **in the market's languages** — this is the single highest-leverage hour. Weight the tier mix; keep a `hot` tier for direct HBOT terms.
3. Copy and localize the ICP (`config/sdr_icp.hbot.<market>.yaml`): keywords, buying/pain signals in local idiom, exclude terms (include the vehicle-recovery class), thresholds.
4. Set compliance: `approved: false` until an operator records sign-off with scope notes (follow the ME example in the config).
5. Dry-run: `sdr-run-country-proof --country-profile ... --wave validation --dry-run` → packs + preflight, zero spend. Read the generated query CSV — would a local search these phrases?
6. Run the `validation` wave (small caps) before `scale`. Read `country-saturation-report.md` before deciding the market deserves a scale wave.

## Where results live

Every run directory is self-documenting: `country-proof-run.md` (funnel + stage metrics), `quality-gate-postcrawl.md` (readiness + excluded rows), `country-saturation-report.md` (scale-more vs saturated + outcome signal), `rescore-run.md` (before/after when rescored), and the portfolio's `nationwide-scale-gate.md` + `sdr-handoff-summary.md`. When something looks wrong, the answer is almost always already written in one of these files — read them before re-running anything.
