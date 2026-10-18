# Testing

## Running the checks

```sh
npm run test        # Vitest, once
npx vitest          # watch mode
npx vitest run src/lib/draw   # one folder
npm run lint        # next lint
npx tsc --noEmit    # full type check, including tests
npm run build       # production build
```

CI ([`.github/workflows/ci.yml`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/.github/workflows/ci.yml)) runs on every push and pull request, on Node 22: `npm ci` → `npm run lint` → `npx tsc --noEmit` → `npm run test` → `npm run build`. All must pass.

## Setup

`vitest.config.ts` uses the Node environment, global test APIs, and the `@` → `src` alias. Tests live next to the code as `*.test.ts`. Ordinary unit tests need **no Firebase credentials**; repositories are mocked or replaced with in-memory fakes.

## What is covered

Tests concentrate on business logic, as [`AGENTS.md`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/AGENTS.md) asks:

- **Draws** (`src/lib/draw/`): BP Hungarian draw, two-team pairing, odd brackets, conflict avoidance, minimum-cost matching, blossom matching, side allocation, round robin, partial eliminations, venue and adjudicator allocation, reproducibility from a seed.
- **Application commands** (`src/features/tournament/application/`): draws and regeneration, ballots and versions, ballot entry, breaks, rounds and completion, feedback, preformed panels, cloud sync, backups, DebateXML import/export round trip, notifications, private access.
- **Domain libraries**: standings and precedence, break qualification (AIDA), ballot aggregation and validation, feedback scores and progress, CSV import/export, public projection and release rules, private ballots and sync, rate limiting, passcodes, API tokens, audit chain, QR encoder, security headers, tournament access, data-entry sync.

There are currently no React component tests, no Firestore rules emulator tests and no end-to-end browser tests; these are on the roadmap.

## Writing tests

- Prefer testing pure functions and commands with explicit inputs.
- For anything random, pass a fixed seed and assert identical output for identical input.
- Test invalid and infeasible cases, not just the happy path (e.g. no feasible draw, side limits, duplicate records, malformed CSV).
- Keep tests independent of execution order and of the clock (inject timestamps).
