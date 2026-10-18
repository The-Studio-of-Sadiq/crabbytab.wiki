# Security model

This page describes who can read and write what, and where that is enforced. Report vulnerabilities privately as described in [SECURITY.md](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/SECURITY.md).

## Identities

- **Firebase accounts** (email/password), created only by the site administrator. No self-registration.
- **Global administrators**: the `globalAdmin` custom claim, kept in sync with `FIREBASE_ADMIN_UIDS` by the server on sign-in.
- **Tournament roles**: owner, administrators (`admins` map or staff role `admin`), data-entry staff (staff role `dataEntry`). See [Staff and roles](Staff-and-Roles).
- **Participants**: private URL key + passcode (no account).
- **Integrations**: hashed bearer API tokens.

## Firestore rules (summary)

| Path | Read | Write |
| --- | --- | --- |
| `tournaments/{id}` | Tournament admins and assigned data-entry staff | Create: global admins only. Update: admins, who cannot change the owner; only the owner may change `admins`. Delete: admins. |
| Tournament subcollections (rounds, teams, debates, ballots, …) | Tournament admins | Tournament admins |
| `staff` | Tournament admins | Tournament admins |
| `syncConflicts` | Admins | Admins may create; never update or delete |
| `auditEvents` | Admins | Admins may create events attributed to themselves (or system); never update or delete |
| `auditReleases`, `publicViews` | No client access (server only) | No client access |
| `tournamentSlugs/{slug}` | Any signed-in user | Global admins, or admins of the tournament the slug points to |
| `users/{uid}` | That user | That user |
| Everything | Global admins | Global admins |

Data-entry staff have **no direct access** to subcollections; they go through server routes that redact and restrict. Because Firestore combines rules with OR, global administrators can bypass the append-only rules.

Deploy the repository's [`firestore.rules`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/firestore.rules); never loosen them to work around a bug.

## Server routes

Server routes run with the Firebase Admin SDK, so each one checks authorization itself:

- Administrator routes verify the Firebase ID token and resolve the caller's tournament role.
- Data-entry routes re-check the role inside each transaction and accept only whitelisted fields (ballots unconfirmed, no break status, no scores except on creation).
- Private-URL routes compare passcodes in constant time and rate-limit per link (300/hour) and per IP for failures (100/hour). Teams cannot submit ballots; adjudicators only for their own debates; feedback only between people who sat in that debate.
- The v1 API accepts only hashed, revocable tokens and two read-only scopes.
- Payload limits apply (e.g. 4 MB and 5,000 records per collection for data-entry sync; 100 queued items for private sync; 10 MB DebateXML; 50 MB backups).

## What is public

Only the **public projection**: data that has been explicitly released, rebuilt by an allowlist sanitiser. Never public: emails, private URL keys, passcodes, conflicts, base/test scores, feedback, break overrides, unreleased draws/panels/motions/results. See [Public pages and releases](Public-Pages-and-Releases).

## In the browser

- The working copy in local storage contains everything the administrator can see, including passcodes and feedback. Use trusted devices, sign out on shared machines, and clear site data on borrowed computers.
- Signed-out viewers are never treated as administrators.
- Secrets (`FIREBASE_SERVICE_ACCOUNT_JSON`, `SMTP_PASS`) are server-only environment variables.
- Security headers include a Content-Security-Policy restricted to the site and Firebase endpoints (`script-src` still allows inline scripts that Next.js needs), `frame-ancestors 'self'` and `object-src 'none'`.

## Untrusted input

CSV and DebateXML files are parsed as data only. DebateXML with DOCTYPE or entity declarations is refused; record counts are capped. CSV exports escape formula-like cells.

## Known gaps

- Passcodes are stored in plain text on participant records (visible to administrators).
- The v1 API has no rate limit of its own.
- There are no Firestore rules emulator tests yet.
