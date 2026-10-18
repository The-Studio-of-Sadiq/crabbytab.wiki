# Comparison with Tabbycat

[Tabbycat](https://github.com/TabbycatDebate/tabbycat) is the established open-source tab system. CrabbyTab is an independent project, not affiliated with Tabbycat, that follows its algorithms and conventions closely but runs on free serverless hosting with browser-side computation. This page is an honest snapshot of where CrabbyTab stands; the roadmap is in [`docs/tabbycat-parity-plan.md`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/docs/tabbycat-parity-plan.md).

✅ implemented · 🟡 partial / different · ❌ not implemented

## Architecture

| | Tabbycat | CrabbyTab |
| --- | --- | --- |
| Hosting | Django + PostgreSQL server (Heroku, Docker, etc.) | Next.js on Vercel + Firebase Spark (free tiers) |
| Where computation runs | Server | Browser (draws, allocation, standings, breaks) |
| Multi-operator tab room | Live, shared database | 🟡 Manual Upload/Download with conflict archiving; live sync planned |
| Offline use | ❌ | ✅ Working copy in the browser; private-URL submissions queue offline |
| Languages | Many | ❌ English only (i18n planned) |

## Formats and draws

| Feature | Status | Notes |
| --- | --- | --- |
| BP, Asian (UADC), Australs, WSDC, custom two-team | ✅ | |
| BP power pairing (Hungarian, Rényi/SSD position cost, pull-up distribution) | ✅ | Tested with cases derived from Tabbycat's algorithm and brute-force optimality checks (not recorded Tabbycat outputs) |
| Two-team power pairing: slide/fold/adjacent/random, pull-up methods, intermediate brackets, bubble swaps | ✅ | |
| One-up-one-down and minimum-cost conflict avoidance | ✅ | Rematches are a weighted penalty, not forbidden |
| Random, round robin, manual, seeded draws | ✅ | Seeded is two-team only |
| Preallocated sides | ✅ | Two-team only |
| Byes for odd fields | ✅ | |
| "Minimum cost matching including pull-ups" whole-draw generator | ❌ | |
| Reproducible draws (recorded seed) | ✅ | Seed stored on the round and in the audit log |
| Draw editor (drag and drop) | ✅ | Keyboard/touch editing limited |

## Adjudicators

| Feature | Status | Notes |
| --- | --- | --- |
| Hungarian allocation with strength, conflict and history costs | ✅ | Heuristic local search for adj–adj costs |
| Adjudicator–team, –institution and –adjudicator conflicts | ✅ | |
| Preformed panels | ✅ | |
| Feedback weighting per round, source weights, test scores | ✅ | |
| Diversity data (gender, region) | 🟡 | Recorded and shown; no diversity-aware allocation |
| Adjudicator break | 🟡 | Flag + public list only |
| Allocation in a Web Worker | ❌ | Runs on the main thread |

## Results

| Feature | Status | Notes |
| --- | --- | --- |
| Consensus and voting ballots | ✅ | Voting is two-team only (BP is consensus, as in Tabbycat) |
| Double entry with review or blind check, ballot versions | ✅ | |
| Iron-person (ghost) speeches | ✅ | |
| Motion vetoes, forfeits | ✅ | Forfeits two-team only |
| Low-point win control | ✅ | |
| Adjudicator ballot submission via private URLs | ✅ | Chair ballots auto-confirm |
| Public (non-private) ballot and feedback submission | ❌ | |
| Postponed debates | ✅ | |

## Standings and breaks

| Feature | Status | Notes |
| --- | --- | --- |
| Configurable team and speaker precedence | ✅ | 14 team / 7 speaker metrics |
| Who-beat-whom, votes carried, iron-person counts as metrics | ❌ | |
| Extra (display-only) metric columns | 🟡 | Configurable but not yet shown |
| Break categories with priority, institution caps, reserves | ✅ | |
| AIDA 1996 / 2016 (Australs, Easters) | ✅ | 2016 variants two-team only |
| Break overrides / remarks | ✅ | |
| Partial eliminations, bracket positions kept | ✅ | |
| Speaker categories tabs | 🟡 | Categories recorded; filtering is limited |

## Public site and communication

| Feature | Status | Notes |
| --- | --- | --- |
| Public draw, results, standings, motions, tabs, break, participants, institutions, adjudication core | ✅ | Released explicitly; served from a cached snapshot |
| Projector draw and motion reveal | ✅ | |
| Motion statistics | ✅ | Admin analytics include vetoes; public stats exclude vetoes |
| Private URLs, QR slips | ✅ | |
| Emails (campaigns, templates, automatic draw/points/receipt notifications) | ✅ | Plain text; templates for automatic emails fixed in code |
| Check-ins with barcodes, self check-in | ✅ | |
| Public verifiable audit log | ✅ | CrabbyTab-specific |
| Read-only API | 🟡 | Draws only (Tabbycat has a full REST API) |

## Data

| Feature | Status | Notes |
| --- | --- | --- |
| CSV imports (institutions, teams, adjudicators, venues, motions) | ✅ | Append only |
| DebateXML import (new tournament) and export | ✅ | Round-trips |
| Full JSON backup and validated restore (merge/replace) | ✅ | |
| CSV exports (standings, draw, feedback, adjudicator scores) | ✅ | |

## Migrating from Tabbycat

1. Export the tournament from Tabbycat as a **DebateXML archive** (Tabbycat's tournament archive export).
2. In CrabbyTab, as a global administrator: **Tournaments → Or import a DebateXML archive**, choose the file, review the preview (errors block the import; warnings explain what was inferred), choose a slug and import.
3. Check the format, speaker counts and score ranges in Configuration (they are inferred from the archive), then **Upload**.
4. Generate private URLs (they are not part of DebateXML) and re-enter emails if you need them (Tabbycat archives do not carry them).

Imported draws are drafts and results are unreleased, so nothing becomes public until you release it. See [Participants and imports](Participants-and-Imports#debatexml-import) for exactly what is read.

To go the other way, use account menu → **Export DebateXML Archive**. It is written in Tabbycat's DebateXML schema, so tools that read Tabbycat archives can use it (emails, private URLs, passcodes and feedback comments are left out).
