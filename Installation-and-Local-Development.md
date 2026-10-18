# Installation and local development

This page gets CrabbyTab running on your own machine. To put it online for a real tournament, continue with [Deploying to Vercel and Firebase](Deploying-to-Vercel-and-Firebase).

## Requirements

- **Node.js 22** (`package.json` pins `"node": "22.x"`).
- **npm**. `package-lock.json` is the authoritative lockfile. The repository also contains a `bun.lock`; leave it alone unless you are deliberately changing package-manager conventions.
- A **Firebase project** (Authentication with email/password, and Firestore). Signing in needs Firebase Authentication, and creating a tournament needs a signed-in global administrator, so in practice you need a Firebase project even for local work.
- Optional: an **SMTP server** if you want to test the email tools.

## Install and run

```sh
git clone https://github.com/The-Studio-of-Sadiq/crabbytab.git
cd crabbytab
npm ci
cp .env.example .env.local
npm run dev
```

Open <http://localhost:3000>. The dev server always uses port 3000.

## Environment variables

Copy `.env.example` to `.env.local` and fill it in. Never commit `.env.local`.

| Variable | Where it is used | Purpose |
| --- | --- | --- |
| `NEXT_PUBLIC_APP_URL` | Server (page metadata) | Canonical base URL of the site, used as the metadata base for page links and previews. If empty it falls back to `https://$VERCEL_URL` on Vercel, otherwise `http://localhost:3000`. Private URLs in emails use the address the organiser is browsing from, not this variable. |
| `NEXT_PUBLIC_FIREBASE_API_KEY`, `_APP_ID`, `_AUTH_DOMAIN`, `_MEASUREMENT_ID`, `_MESSAGING_SENDER_ID`, `_PROJECT_ID`, `_STORAGE_BUCKET` | Browser | The Firebase web-app config from *Project settings → Your apps*. These are public identifiers, not secrets. |
| `FIREBASE_SERVICE_ACCOUNT_JSON` | Server only | The full JSON of a Firebase service-account key, on one line. Escaped `\n` in the private key are converted back to newlines. If it is empty, the server falls back to Application Default Credentials. |
| `FIREBASE_ADMIN_UIDS` | Server only | Firebase Authentication UIDs of **global administrators**, separated by commas or whitespace. See [Staff and roles](Staff-and-Roles). |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`, `SMTP_SECURE` | Server only | Outgoing mail for the email tools and automatic notifications. `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS` and `SMTP_FROM` are required; `SMTP_PORT` defaults to 587. `SMTP_SECURE` must be `true` or `false` (TLS from the start of the connection); if empty, it is on only for port 465. |

> **Never** put the service account or SMTP password in a `NEXT_PUBLIC_` variable — those are compiled into the browser bundle.

## Make yourself a global administrator

CrabbyTab has no public sign-up. To get started locally:

1. In the Firebase console, enable **Authentication → Sign-in method → Email/Password** and add a user.
2. Copy that user's UID into `FIREBASE_ADMIN_UIDS` in `.env.local`.
3. Provide server credentials (`FIREBASE_SERVICE_ACCOUNT_JSON`), so the server can set the `globalAdmin` custom claim.
4. Deploy the repository's `firestore.rules` to your project (see [Deploying](Deploying-to-Vercel-and-Firebase#2-deploy-the-firestore-rules)).
5. Restart `npm run dev`, sign in at `/login`, and open `/tournaments`. You should now see **Create a new tournament**.

## Useful scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server on port 3000 |
| `npm run build` | Production build (also type-checks application code) |
| `npm run start` | Serve the production build on port 3000 |
| `npm run test` | Run the Vitest suite once |
| `npm run lint` | `next lint` |
| `npx tsc --noEmit` | Full type check including tests (CI runs this) |

## Sample data

The `testdata/` folder contains small CSV files (institutions, teams, adjudicators, venues, motions) that you can feed to the import pages to try the app out. See [CSV formats](CSV-Formats).

## Next steps

- [Deploying to Vercel and Firebase](Deploying-to-Vercel-and-Firebase)
- [First tournament walkthrough](First-Tournament-Walkthrough)
- [Architecture](Architecture) if you want to change the code
