---
title: Architecture
nav_order: 3
---

# Architecture

One country run ("country proof") is a linear pipeline over an isolated per-run SQLite database. Nothing in it sends email, uploads to CRM/dialers, or places calls.

## The pipeline

```
country profile YAML (market, cities, intent tiers, caps, compliance)
        │
        ▼
generate query packs ──► budget preflight (planned units vs cap; blocks before any spend)
        │
        ▼
SOURCE  ── Overture places (free, offline dataset)
        ── Google Places text search (paid; suppression-checked per result)
        ── Firecrawl / Apollo (available, currently zeroed by config — measured zero net yield)
        │
        ▼
ENRICH  ── website crawl (real first-party evidence; failures logged per-site, never fatal)
        ── chain classification (multi-location detection → is_chain / chain_locations)
        │
        ▼
SCORE   ── heuristic scorer + hard guards (see below), bands driven by the ICP config
        ── optional LLM top-N judgment pass (offline rescore tool only)
        │
        ▼
PHONE-ENRICH (capped, spend-gated, phoneless-qualified only) ──► re-score
        │
        ▼
COMPLIANCE SCREEN (market policy, DNC-style flags, ME manual-review scope)
        │
        ▼
EXPORT  ── call-list / hubspot / aircall CSVs (local files only)
        ── quality gate (row-level exclusion; market fails only on systemic thresholds)
        ── saturation report (+ call-outcome signal when results are imported)
        │
        ▼
PORTFOLIO MERGE (multi-market, multi-run) ──► segments + per-SDR worklists
```

## Scoring: heuristic recall, guarded honesty, LLM precision

The scorer is a transparent additive heuristic over ICP keyword classes (priority/include/buying/pain/tech) plus structured bonuses (phone, website, chain footprint, HBOT-relevance overlay). Its components were **rescaled so the realistic ceiling sits near 100** — before that, a third of every call list tied at exactly 100 and "sort by score" meant nothing.

**Hard guards** run regardless of scorer and cannot be overridden by any AI pass:

| Guard | Effect | Why it exists |
|---|---|---|
| No first-party evidence | score capped below top band, flagged | accounts with no real crawl were reaching score 100 on templated mock text |
| Non-wellness "recovery" collision | score ≤ 20, bottom tier | towing / breakdown / data-recovery businesses ranked top-tier via the word "recovery" |
| Massage-only | penalty + top-band cap | low-ticket single-modality shops aren't chamber buyers |
| Mobile-only, no premises | top-band cap | nowhere to install a chamber |
| Chain bonus (positive) | bounded +5/+8/+12 | multi-location operators are the highest-LTV targets |

Quality **bands** (A/B/C/D) derive from the ICP's own `high_score`/`min_score` — one source of truth, no hardcoded duplicates.

The **LLM pass** (offline rescore tool, `--llm-provider codex|openai|claude --llm-top-n N`) re-judges only the top N rows. It catches semantic false positives keywords can't (addiction-recovery clinics, equipment retailers, foreign-language names), and its opinion is normalized back through the guards. The bulk pass is *forced offline* — a misconfigured environment cannot cause a 14k-account API bill.

## Spend safety model

- **Two-flag rule**: every paid path requires `--approved-paid-provider-run` *and* an explicit `--provider-unit-cap`. Missing either → a blocker, not a prompt.
- **Preflight**: planned units are computed from the query packs *before* any call; over-cap plans never start. Wave definitions in the country profiles are tuned so planned ≤ cap by construction.
- **Runtime bound**: paid loops check the cap before *each* call (a provider-fallback double lookup can never exceed it).
- **Telemetry**: every provider call logs units + estimated dollars (`PROVIDER_UNIT_COSTS_USD_JSON` env, e.g. `{"google_places": 0.032}`). Counts are ground truth; provider dashboards remain billing authority.
- **Crash honesty**: an aborted run still writes a failure report with the spend table — retries are informed, never blind.
- **Zero-means-zero**: a channel configured to 0 searches generates 0 queries (an early floor bug fired one unbudgeted query; it's regression-tested now).

## The cross-run suppression store

Every run's sourced identities accumulate in one SQLite store (`SDR_SUPPRESSION_STORE` env points to it):

- **Identities**: normalized domain, phone, place-id, and name+city — with status (`sourced`, `contacted`, `dnc`, `not_interested`) and run provenance.
- **At account creation** (sourcing time): any hit skips the result — spend goes to new businesses only. Wave 2 skipped ~42,700 known results this way.
- **At portfolio merge**: `dnc`/`contacted`/`not_interested` rows are excluded; `sourced` rows are kept but annotated `prior_run:<run>` so SDRs see history.
- **Shared-host guard**: booking/site-builder platforms (many unrelated businesses share one domain) are never stored as domain identities — matching falls through to business-specific keys. This was proven necessary against our own data: one booking domain hosted three distinct businesses.
- **Unset env = perfect no-op.** Every hook checks for the store before opening anything.

## Compliance posture

- Rows carry uncleared screening flags (DNC-style per market) that a **human owner** must resolve before dialing — the pipeline does not clear them.
- Middle East: `compliance.approved` is an explicit, recorded operator sign-off (in the config, with date and scope: manual live-agent calling only). Rows additionally carry a manual-review scope flag.
- Hospital/medical/institutional leakage must be **zero** at the portfolio gate — it is a hard gate rule, currently passing at 0.

## Multi-run portfolio

The portfolio merger takes any number of run roots (e.g., the wave-1 LLM-refined dirs *plus* the wave-2 dirs), dedupes across them (domain/phone keys + suppression), sorts adjacent-first, and emits: per-market and combined segment CSVs (`plausible_adjacent` / `weak_review` / `direct_hbot`), per-SDR worklists sized by call capacity, a readiness gate, and a handoff summary. Existing-HBOT operators are deliberately a separate, lower-priority displacement/upgrade queue.

## Repo layout worth knowing

| Path | What |
|---|---|
| `config/countries/hbot.<market>.yaml` | market profile: cities, intent tiers, tier mix, caps per wave, compliance |
| `config/sdr_icp.hbot.<market>.yaml` | ICP: keyword classes, thresholds, exclusions, personas |
| `src/outbound_agent/pipelines/sdr_country_scale.py` | the country-run orchestrator |
| `src/outbound_agent/pipelines/scoring_guards.py` | the pure guard functions (unit-tested in isolation) |
| `src/outbound_agent/pipelines/sdr_rescore.py` | offline rescore/re-export tool |
| `src/outbound_agent/pipelines/sdr_suppression_store.py` | cross-run suppression store |
| `src/outbound_agent/pipelines/sdr_contact_enrichment.py` | named decision-maker enrichment |
| `scripts/vps_run_nationwide_scale.sh` | the supervised multi-market wave orchestrator |
| `work/` | run artifacts (gitignored; every run dir is self-documenting) |
| `AGENTS.md` | the repo's own operating manual — read it first when working in the repo |
