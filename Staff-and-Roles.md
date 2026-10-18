# Staff and roles

CrabbyTab uses Firebase Authentication (email and password). There is **no public sign-up**: every account is created by the site administrator in the Firebase console. Users sign in at `/login`; `/forgot-password` sends a Firebase reset email.

## Roles

| Role | How someone gets it | Can do |
| --- | --- | --- |
| **Global administrator** | UID listed in `FIREBASE_ADMIN_UIDS` | Everything, on every tournament. Only role that can **create tournaments** and **import DebateXML**. |
| **Tournament owner** | Created the tournament (or first uploaded it) | Everything on that tournament, including changing its administrator list. |
| **Tournament administrator** | Listed in the tournament's admins, or assigned *Tournament administrator* on the staff page | Everything on that tournament in the app: setup, draws, allocation, results, releases, private URLs, email, API tokens, backups, audit. Cannot change the owner. |
| **Data-entry staff** | Assigned *Data-entry staff* on the staff page | Enter participants, check-ins, ballots and feedback, then upload them for the tab room to confirm. |
| **Participant** (no account) | Private URL + passcode | See own draw, submit ballots (adjudicators), feedback and self check-in. See [Private URLs](Private-URLs-and-Portals). |
| **Public** (no account) | — | Released public pages only. |

Signed-out visitors are never administrators, even for a tournament saved on their device.

## Global administrators

On every sign-in the server compares the account's UID with `FIREBASE_ADMIN_UIDS` and adds or removes the `globalAdmin` custom claim accordingly; `firestore.rules` trust that claim. After changing the variable, redeploy and have the person sign in again.

## Assigning staff

**Imports → Assistants** (also `/{slug}/staff`), administrators only:

1. Enter one or more email addresses of **existing** accounts (separated by spaces, commas, semicolons or new lines; up to 100).
2. Choose **Data-entry staff** (default) or **Tournament administrator**.
3. Save. Staff can then sign in and see the tournament on the Tournaments hub under *Your assigned tournaments*.

Assignments are per tournament. No account directory is exposed: an unknown email is simply reported as not found. Removing a staff member deletes only their staff assignment; owners and the tournament's admins list are not changed here.

Uploads never change the owner or administrators of an existing cloud tournament.

## What data-entry staff can and cannot do

They work through two server routes rather than direct database access.

**They see** a redacted copy of the tournament: no owner/admin details, no private URL keys or passcodes, no speaker emails, no adjudicator scores or conflicts, no unreleased motions, panels only once revealed, and feedback without scores, comments or answers. No audit log.

**They can change** teams, adjudicators and institutions (names, institutions, speakers, check-ins and availability; categories and scores only when creating a record), ballots and feedback.

**They cannot:** confirm ballots (theirs are always unconfirmed; they can only overwrite their own unconfirmed ballots), set break status, generate draws or allocations, release anything, see or manage private URLs, send email, change configuration or see the audit log. Their sidebar shows Imports (Institutions, Teams, Adjudicators, Diversity), Info (Standings, Break, Analytics) and per-round Availability, Display and Results.

Their **Upload** button sends only those changes. A change to a record that someone else has changed in the meantime is archived as a conflict, not applied.

## Security

Authorization is enforced by `firestore.rules` and server routes, not just by hiding buttons. See [Security model](Security-Model).
