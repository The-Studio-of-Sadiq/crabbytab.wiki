# Architecture

CrabbyTab is a Next.js 15 (App Router) + React 19 + TypeScript application with Tailwind CSS, Firebase Authentication and Cloud Firestore. Read [`AGENTS.md`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/AGENTS.md) for the project's engineering principles.

## Principles

- **Local-first computation.** Draws, allocation, standings, breaks and validation are pure TypeScript functions run in the browser. No paid service is required.
- **Deterministic and testable.** Randomness goes through one seeded source (`src/lib/draw/rng.ts`); algorithms are unit-tested without Firebase.
- **Least privilege.** The browser talks to Firestore only as a tournament administrator under `firestore.rules`; everything for participants, data-entry staff, the public and integrations goes through server routes using the Firebase Admin SDK.
- **Cheap reads.** Public traffic is served from a cached, published snapshot (Spark tier: 50k reads/day).

## Source layout

```
src/
  app/                      Next.js routes
    [tournamentSlug]/       Tournament pages (draw, allocation, results, standings, break, feedback,
                            imports, config, email, private-urls, staff, api, audit, analytics,
                            checkins, display, print, public, private portals)
    api/                    Server routes (see below)
    tournaments/            Hub, setup wizard, DebateXML import
    login/, forgot-password/
  contexts/
    AuthContext.tsx         Firebase auth state, global-admin claim refresh
    TournamentContext.tsx   Tournament state provider: loads/persists the working copy,
                            exposes commands, upload/download, public-view polling
  features/tournament/
    application/            Use-case commands (draws, allocation, ballots, breaks, rounds,
                            feedback, cloudSync, backups, DebateXML, notifications, ...)
    infrastructure/         Firestore repositories (tournament, rounds, draws, entities,
                            breaks, audit) and chunked batch writes
    components/             Feature components (ballot entry, release panel, restore dialog, ...)
  lib/                      Pure domain libraries
    draw/                   Draw generators, Hungarian, blossom matching, allocator, venues
    standings/ breakqual/   Standings metrics and precedence; break qualification
    ballots/ scoring/       Ballot aggregation/validation; score validation
    feedback/               Questions, progress, scores
    publicView/             Public projection, snapshot, hashing, cached store
    email/ csv/ qr/ checkins/ setup/ adjudicators/
    *.ts                    Private URLs, passcodes, rate limits, API tokens, audit chain,
                            tournament access, data-entry sync, release rules, ...
  components/               Layout (navbar, sidebar), setup wizard, shared UI
  types/index.ts            Domain types
```

### Layers

- **`lib/`** — pure functions with no React or Firebase dependency (except the Firebase client/admin initialisers and the public-view store). This is where tournament rules live.
- **`features/tournament/application/`** — commands that orchestrate a use case: validate, call pure libs, produce the records to save, audit events, and optionally call a repository.
- **`features/tournament/infrastructure/`** — Firestore persistence. Batches are chunked (400 writes); sync uses per-record transactions with `syncVersion`.
- **`TournamentContext`** — the React provider that holds the working copy, persists it to local storage, and exposes the commands to pages.
- **Pages** under `app/` render and handle interaction.

## Data flow

1. The organiser's browser holds the **working copy** in local storage and computes everything locally.
2. **Upload / Download** reconcile it with Firestore record by record ([sync](Backups-Restore-and-Cloud-Sync)). Automatic per-action cloud writes exist in the code but are switched off (`AUTOMATIC_CLOUD_WRITES = false`).
3. After an upload the browser calls `POST /api/tournaments/{id}/public-view`; the server rebuilds the **public projection** (`lib/publicView/projection.ts` — an allowlist sanitiser applying release rules) from the cloud copy and stores it in content-addressed chunks under `publicViews/{slug}`, then invalidates the cache tag.
4. Public routes read the projection through `unstable_cache` (shared Vercel Data Cache) with short CDN caching; clients poll a version endpoint.
5. Participants use **private URL** routes, which verify the key and passcode, rate-limit, and write ballots/feedback/check-ins straight to Firestore with version bumps.

## Server routes

| Route | Purpose | Auth |
| --- | --- | --- |
| `GET /api/auth/access` | Sync the `globalAdmin` claim | Firebase ID token |
| `GET /api/tournaments`, `/lookup` | Tournaments for the user | ID token |
| `GET /api/tournaments/{id}/access` | Caller's role | ID token |
| `/api/tournaments/{id}/staff` | Staff assignment | Tournament admin |
| `/api/tournaments/{id}/assistant-data`, `/data-entry-sync` | Redacted read / restricted write for data-entry staff | Data-entry role |
| `POST /api/tournaments/{id}/public-view` | Publish the public projection | Tournament admin |
| `/api/tournaments/{id}/notifications` | Send due automatic notifications | Tournament admin |
| `/api/tournaments/{id}/api-tokens` | Manage API tokens | Tournament admin |
| `POST /api/tournaments/{id}/audit/release` | Release hash-chained audit log | Tournament admin |
| `/api/email/send`, `/retry`, `/history`, `/test` | Email | Tournament admin |
| `/api/private/team`, `/api/private/sync` | Private portals | Key + passcode, rate-limited |
| `GET /api/public/tournaments/{slug}` (+ `/version`, `/checkins`, `/audit`) | Public data | None (cached) |
| `GET /api/v1/tournaments/{slug}/draws` | Integration API | Bearer API token |
| `GET /api/openapi.json` | API description | None |

## Notable algorithms

- Hungarian assignment (`lib/draw/hungarian.ts`) for BP positions, adjudicators and venues.
- Edmonds' blossom minimum-weight perfect matching (`lib/draw/weightedMatching.ts`) for two-team minimum-cost pairing.
- Partial elimination brackets (`lib/draw/elimination.ts`).
- Audit hash chain (`lib/auditLog.ts`), QR encoder (`lib/qr/qrcode.ts`), Code 39 barcodes.

Details: [`docs/draw-generation.md`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/docs/draw-generation.md), [`docs/adjudicator-allocation.md`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/docs/adjudicator-allocation.md), [`docs/public-pages-and-notifications.md`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/docs/public-pages-and-notifications.md), [`docs/data-import-export.md`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/docs/data-import-export.md).

## Planned architectural work

From the [parity plan](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/docs/tabbycat-parity-plan.md): Firestore as source of truth with an IndexedDB cache and live listeners (replacing manual sync), splitting `TournamentContext` into per-domain stores, Web Workers for heavy computation, Firestore rules emulator tests and end-to-end tests, and internationalisation.
