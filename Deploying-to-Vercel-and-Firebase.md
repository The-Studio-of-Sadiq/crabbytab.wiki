# Deploying to Vercel and Firebase

CrabbyTab is designed to run for free: a Next.js app on **Vercel** and a **Firebase** project on the **Spark** (no-cost) plan. Nothing in the app needs a paid API.

You need:

- a GitHub fork or clone of the repository,
- a Vercel account,
- a Firebase project with **Authentication** (email/password) and **Cloud Firestore**,
- optionally an SMTP account for email.

## 1. Create the Firebase project

1. Create a project in the [Firebase console](https://console.firebase.google.com/).
2. **Authentication → Sign-in method:** enable *Email/Password*. Add an authorised domain for your Vercel URL (and any custom domain).
3. **Firestore Database:** create a database in production mode. Choose a region close to your users; it cannot be changed later.
4. **Project settings → Your apps:** add a *Web app* and copy its config values into the `NEXT_PUBLIC_FIREBASE_*` variables.
5. **Project settings → Service accounts:** generate a new private key. The downloaded JSON becomes `FIREBASE_SERVICE_ACCOUNT_JSON`. Treat it as a secret.

## 2. Deploy the Firestore rules

The repository's [`firestore.rules`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/firestore.rules) are part of CrabbyTab's security model: without them, tournament administrators, global admins and the public pages will not work correctly, and data may be exposed. The repository has no `firebase.json`, so deploy them either by:

- pasting the file into **Firestore → Rules** in the console and publishing, or
- using the Firebase CLI from a folder with a minimal `firebase.json` that points `firestore.rules` at the file.

Review the rules before publishing them, and redeploy them whenever you update CrabbyTab and the file has changed. See [Security model](Security-Model) for what they allow.

No composite indexes need to be created by hand for the core flows. If Firestore ever reports a missing index in the server logs, the error contains a link that creates it.

## 3. Create the Vercel project

1. Import the repository in Vercel. The framework preset is **Next.js**; the default build command (`npm run build`) and install command work as-is. Use **Node.js 22**.
2. Add the environment variables from [Installation](Installation-and-Local-Development#environment-variables):
   - all `NEXT_PUBLIC_FIREBASE_*` values,
   - `FIREBASE_SERVICE_ACCOUNT_JSON` (paste the whole JSON; it may stay on one line),
   - `FIREBASE_ADMIN_UIDS`,
   - `SMTP_*` if you want email,
   - optionally `NEXT_PUBLIC_APP_URL` with your production URL.
3. Deploy.

Server routes run on the Node.js runtime. The email send and retry routes allow up to 60 seconds per request; automatic notifications are sent in chunks of at most 100 recipients per request to stay within that limit.

## 4. Create accounts and global administrators

CrabbyTab has **no public registration**. Every account is created by hand in **Firebase → Authentication → Users**.

- Put the UIDs of the people who run the site into `FIREBASE_ADMIN_UIDS` (commas or whitespace). On every sign-in the server checks this list and adds or removes the `globalAdmin` custom claim on the account, which `firestore.rules` trust. After changing the variable, redeploy and have the person sign out and in again.
- Only global admins can create tournaments or import DebateXML archives.
- Everyone else (tournament administrators, data-entry staff) needs an existing account and is then assigned per tournament on the tournament's staff page. See [Staff and roles](Staff-and-Roles).

## 5. Email (optional)

Set `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` and `SMTP_SECURE`. Any SMTP provider works; check its daily sending limits against the size of your tournament. Without SMTP, everything except the email tools and automatic notifications works. See [Email and notifications](Email-and-Notifications).

## Staying inside the Spark read budget

The Spark plan allows **50,000 Firestore document reads per day**. CrabbyTab is built around that limit:

- **Tournament work happens in the browser.** Draws, allocations, standings and breaks are computed locally from the working copy in the organiser's browser. Firestore is only read and written when someone presses **Download from cloud** or **Upload to cloud** (see [Backups, restore and cloud sync](Backups-Restore-and-Cloud-Sync)).
- **Public pages never read the tournament collections directly.** When an administrator uploads, the browser builds a sanitised *public projection* and publishes it to `publicViews/{slug}`. Publishing is skipped when nothing public changed. You can force it from the account menu with **Republish Public Pages**.
- **Public reads are cached.** `GET /api/public/tournaments/{slug}` (and `/checkins`, `/version`) read the published snapshot through the Next.js Data Cache, which Vercel shares across instances. A publish invalidates the cache at once; otherwise the root document is refreshed hourly and section documents daily. Responses also carry `Cache-Control: public, max-age=0, s-maxage=15, stale-while-revalidate=30` (version: 10/20 seconds), so bursts of refreshes are served by the CDN.
- **Clients poll a tiny version endpoint.** The public page and the projector display check the version every 45 seconds and refetch only when it changed. The public check-in screen refreshes every 30 seconds through the same cache.
- A tournament that has never been published is built once from its collections on first view and cached for 5 minutes, until the first publish replaces it.

Rough guide: the audience size of the public pages hardly matters; what costs reads is uploads/downloads by organisers and private-URL use by participants. Private URL pages and self check-ins read live data for that participant.

## Updating a deployment

1. Pull the new version and read the release notes / commit log.
2. Compare `firestore.rules` and `.env.example` with your deployment and update both if they changed.
3. Redeploy on Vercel.
4. Organisers should **Upload to cloud** before the update and **Download from cloud** afterwards if they work on several devices.

## Checklist

- [ ] Email/password sign-in enabled, authorised domain added
- [ ] Firestore created and `firestore.rules` published
- [ ] Vercel env vars set (Firebase web config, service account, admin UIDs)
- [ ] At least one global admin can sign in and sees **Create a new tournament**
- [ ] (Optional) SMTP configured and a test email sent from the Email page
