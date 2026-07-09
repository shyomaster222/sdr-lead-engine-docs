---
title: Runbooks
nav_order: 4
---

# Runbooks

Copy-paste procedures for the five things you'll actually do. All commands run from the repo root. `$OPS_HOST` is the ops box (ask an operator for the alias); everything also runs locally against local data.

Conventions: **every paid command needs both** `--approved-paid-provider-run` and `--provider-unit-cap N`. Dry-run first when in doubt — `--dry-run` generates packs + budget preflight and spends nothing.

## 1. Run a paid sourcing wave (all markets, supervised)

```bash
# on the ops host, from the repo root
run_id=$(date -u +%Y%m%d-%H%M%S)
systemd-run --unit=sdr-nationwide-scale-scale-$run_id \
  --setenv=DRY_RUN=false --setenv=EXECUTE_PAID_PROVIDER_RUN=true \
  --setenv=WAVE=scale --setenv=RUN_ID=$run_id \
  --setenv=SDR_SUPPRESSION_STORE=$PWD/work/suppression-store.db \
  --setenv=PROVIDER_UNIT_COSTS_USD_JSON='{"google_places":0.032}' \
  --working-directory=$PWD \
  /bin/bash scripts/vps_run_nationwide_scale.sh
```

- Markets run sequentially (us → uk → middle-east), then the portfolio auto-merges. Expect hours; it's supervised by systemd (`systemctl status sdr-nationwide-scale-scale-$run_id`).
- Monitor: `tail -5 work/vps-nationwide-scale/scale-$run_id/logs/*.log` and the 10-minute heartbeat in `monitor.log`.
- Outputs land in `work/nationwide-scale-vps-scale-$run_id/<market>/` — read `country-proof-run.md`, `quality-gate-postcrawl.md`, `country-saturation-report.md` per market and `portfolio/nationwide-scale-gate.md` for the merged verdict.
- **Always set `SDR_SUPPRESSION_STORE`** — without it the wave re-buys everything prior waves already found.
- Single market instead: `sdr-agent sdr-run-country-proof --country-profile config/countries/hbot.<m>.yaml --wave scale --approved-paid-provider-run --provider-unit-cap 2400 --out-dir work/<name>/<m>`.

## 2. Rescore an existing run for free (no provider calls)

After any scorer/ICP change, regenerate a past run's exports instead of buying a new wave:

```bash
sdr-agent sdr-rescore-run-dir work/<old-run>/<market> work/<rescore-out>/<market> \
  --country-profile config/countries/hbot.<market>.yaml --wave scale
```

- The source run dir is never written to (checksummed in tests); a copy is rescored.
- `rescore-run.md` shows before/after score buckets, band mix, guard-flag counts. Large swings on old runs usually mean *the scorer changed*, not the data — the report says so.
- Optional LLM judgment on the top of the queue (uses a local CLI agent session — no API keys):

```bash
sdr-agent sdr-rescore-run-dir <src> <out> --country-profile ... --wave scale \
  --llm-provider codex --llm-top-n 150
```

Sequential, roughly 10–30s per account. Per-account failures degrade to heuristic and are listed as blockers. The bulk pass is forced offline regardless of environment.

## 3. Maintain the suppression store

```bash
# after every finished run — makes future waves skip what this run found
sdr-agent sdr-suppression-ingest work/<run>/<market> --store work/suppression-store.db --market <market>

# check any candidate
sdr-agent sdr-suppression-check --domain example.com --store work/suppression-store.db
sdr-agent sdr-suppression-check --company "Some Spa" --city "Dubai" --store work/suppression-store.db
```

- Statuses: `sourced` (annotate-only at merge) vs `contacted`/`dnc`/`not_interested` (hard-excluded at merge). Call-outcome ingestion should upgrade statuses over time.
- **Gotcha (learned the hard way):** when rebuilding a portfolio *from a run whose identities are already in the store*, use a store view that excludes that run's own identities — otherwise every row self-annotates as `prior_run:` and the column becomes noise.

## 4. Enrich named decision-makers + annotate call lists

```bash
# paid; ~1 person-search unit per account; start with the A-band (min-score 82)
sdr-agent sdr-enrich-named-contacts --db work/<run>/<market>/country-proof.db \
  --min-score 82 --limit 150 --approved-paid-provider-run --provider-unit-cap 180 --providers apollo

# free; writes contact_first_name / contact_title columns
sdr-agent sdr-annotate-call-list work/<run>/<market>/call-list-postcrawl.csv \
  work/<run>/<market>/call-list-postcrawl-named.csv --db work/<run>/<market>/country-proof.db
```

Observed hit rates (July waves): ME ≈ 44%, UK ≈ 16%, US top ≈ 20% falling to ≈ 6% deep in the band. Names are never overwritten once a human enters one; masked fields are never fabricated.

## 5. Build / rebuild the SDR handoff portfolio

```bash
SDR_SUPPRESSION_STORE=$PWD/work/suppression-store.db \
sdr-agent sdr-nationwide-scale-portfolio work/<run-root-1> [work/<run-root-2> ...] \
  --out-dir work/<portfolio-name> \
  --target-adjacent-rows-per-market 1000 --sdrs-per-market 2 \
  --daily-call-capacity 80 --target-days 5 --buffer-ratio 1.25 --min-score 55
```

- Accepts multiple run roots — this is how waves combine (dedup across runs is automatic; suppression statuses apply).
- Hand SDRs: `segments/<market>-plausible_adjacent.csv` first, worklists from `sdr-worklists/`, and the per-market `call-list-postcrawl-named.csv` for names. `direct_hbot` is a separate upgrade/displacement queue; `weak_review` only after manager review.

## Environment matrix

| Variable | Purpose | Unset behavior |
|---|---|---|
| `SDR_SUPPRESSION_STORE` | path to the cross-run store | all suppression hooks are no-ops |
| `PROVIDER_UNIT_COSTS_USD_JSON` | `{provider: $/unit}` for cost telemetry | costs recorded as $0 (unknown ≠ free) |
| `AI_PROVIDER` | scorer AI mode (`heuristic` default) | heuristic; LLM passes are explicit per-command |
| provider API keys | named in `.env.example` | affected provider fails loudly with a blocker |

Boolean env vars fail fast on typos (`ture` raises at startup, naming the variable) — by design.

## Before anyone dials

1. Clear the screening flags (`dnc_screen_required` / market equivalents) — human-owned, per market.
2. Middle East: manual live-agent calling only, under the recorded operator sign-off.
3. Import call outcomes back (`sdr-call-import`) — it feeds the saturation report's outcome signal and upgrades suppression statuses so future waves respect "not interested" and DNC.
