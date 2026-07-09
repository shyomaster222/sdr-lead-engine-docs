---
title: Overview
nav_order: 1
---

# The SDR Lead Engine

This site documents — end to end — how we turned a repurposed email-outreach codebase into a **phone-first, multi-market lead-sourcing engine** for our hyperbaric (HBOT) chamber business, what it produces today, and exactly how to iterate on it.

The engine sources local wellness/recovery businesses at country scale, enriches and scores them against an ICP, screens compliance, and hands SDRs ranked, named, deduplicated call lists. **It never sends email, never uploads to CRM/dialers, and never triggers calls** — humans dial from the CSVs it exports.

## Where things stand

After two paid sourcing waves, one free regeneration, and an LLM judgment pass:

| Metric | Value |
|---|---|
| Combined sellable adjacent rows | **2,545** (US 1,225 · UK 781 · ME 539) |
| US market target (1,000 rows) | **HIT — gate `Ready: True`** |
| Score ties at the top (rank resolution) | 475 → 156 → **0** |
| Known junk (towing/keyword collisions) on lists | 16 → **0** |
| Named decision-makers attached | 75 |
| Duplicate rows across waves | **1** (creation-time suppression) |
| Wave-2 provider spend | 5,327 units ≈ **$168** for 14,403 all-new accounts |

## The one-paragraph story

A production run in early July exposed the gaps: 75% of the provider budget went to a channel producing zero accounts, scoring was a keyword heuristic that put towing companies at the top of call lists (the word "recovery" collides hard), a third of the list tied at the maximum score, ~40% of "new" leads already existed in a prior run, and no lead had a named contact. We fixed the machine in one adversarially-verified implementation wave (scoring guards, offline rescore tooling, a cross-run suppression store, market localization, contact enrichment), regenerated the portfolio **from data we already owned at zero new cost**, ran an LLM judgment pass over the top of the queue, then ran a second paid wave with the rebalanced budget. The second wave produced 3.4× more qualified rows in the Middle East (Arabic queries), pushed the US past its target, and cost $168 with full dollar telemetry.

## Read next

1. **[The journey](journey.html)** — what happened, in order, with the lessons that generalize.
2. **[Architecture](architecture.html)** — pipeline stages, scoring guards, budgets, and the suppression store.
3. **[Runbooks](runbooks.html)** — exactly how to run a wave, rescore offline, enrich contacts, and build the portfolio.
4. **[How to iterate](iterate.html)** — the levers that matter, the current backlog, and the rules that keep quality from regressing.

## Ground rules baked into the system

- **Nothing outbound is automated.** Exports are local CSVs. Gmail/CRM/dialer paths are gated off.
- **Paid provider calls require two explicit flags** (`--approved-paid-provider-run` + `--provider-unit-cap`) and pass a budget preflight before a single unit is spent.
- **Compliance screening is structural**: DNC-style screening flags ride every row and must be cleared by a human owner before dialing; Middle East rows additionally require recorded operator sign-off (in place since 2026-07-03) and manual live-agent calling only.
- **Every claim about "done" carries evidence**: tests, live dry-runs, and adversarial verification are part of the process, not an afterthought.
