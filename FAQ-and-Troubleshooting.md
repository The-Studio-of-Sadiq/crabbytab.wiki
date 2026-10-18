# FAQ and troubleshooting

## Accounts and access

**I signed in but cannot create a tournament.**
Only global administrators can. Check that your UID is in `FIREBASE_ADMIN_UIDS` on the server, that the server has Firebase Admin credentials, and that the current `firestore.rules` are deployed. Sign out and in again after changing the variable.

**How do people sign up?**
They don't. Create accounts in Firebase Authentication, then assign them on the tournament's staff page (Imports → Assistants).

**Adding a staff member says the account was not found.**
The email must belong to an existing Firebase account. Create it first.

**A staff member cannot see the tournament.**
The tournament must have been uploaded at least once, and the person must be assigned to it. Ask them to reload `/tournaments`.

## Saving and syncing

**My changes are not on the public page.**
Releases reach the public only after an **Upload**, and open public pages check for updates every 45 seconds. If it still looks stale, use **Republish Public Pages** in the account menu. Also check the relevant *Public …* setting and release switch ([Public pages](Public-Pages-and-Releases)).

**Changes made on another device are missing.**
Each browser has its own working copy. The other device must **Upload**; then reload or **Download** here. Download keeps this device's version of records it already has; see [cloud sync](Backups-Restore-and-Cloud-Sync#download).

**Upload says it preserved unresolved conflicts.**
Someone else changed those records since this device last had them. The cloud copy was kept and your version archived. Use **Export Sync Recovery** to see both versions and re-apply what you need.

**"The new draw is saved on this device, but updating the cloud copy did not finish."**
Press **Upload**; the removed debates and discarded ballots are queued and the upload completes the change ([details](Backups-Restore-and-Cloud-Sync#regenerated-draws-and-the-upload-to-cloud-recovery-path)).

**"Could not save … locally".**
The browser's storage is full or blocked (private browsing can do this). Export a backup and upload, then free space or use a normal window.

**I cleared my browser data.**
If you had uploaded, open the tournament again while signed in to load the cloud copy. Otherwise restore from your last JSON backup.

## Draws

**"Number of teams must be divisible by …".**
Mark the right teams available, or set *Bye team selection method* to `lowest_ranked` or `random`.

**The draw failed naming a room and a side limit.**
*Maximum times per side* or *Maximum allowed side imbalance* are hard limits. Relax them or adjust the draw by hand.

**Can I regenerate a draw?**
Yes. If ballots exist you are warned that they will be discarded (kept in history). Only do this if the round has not been debated as drawn.

**Seeded draw complains about missing seeds.**
Every team needs a seed; set them on the Draw page.

## Results

**I can't confirm a ballot I entered.**
With double entry on, a different person must check it.

**"Low-point wins are not allowed."**
The winner has the lower total. Fix the scores, or turn on *Allow low-point wins* if your rules permit it.

**"… speaks more than once".**
Mark the extra speech as an iron-person (ghost) speech.

**Published results disappeared from the public page.**
Confirming a changed result or discarding the confirmed ballot unpublishes the round's results. Publish them again.

**An adjudicator's portal ballot does not show up.**
Portal ballots go to the cloud copy. Download or reload. If the tab room had already confirmed a result, the portal ballot is stored as an unconfirmed version for review.

## Participants and portals

**A participant's private link says too many requests.**
Links are rate-limited; wait for the time shown. Repeated wrong passcodes from one network can also trigger the limit.

**Teams don't see motions on their portal.**
Known limitation: portals check a round-level motion flag that the interface does not set yet. Use the public page or projector for motions.

**Emails with private URLs are refused.**
Generate private URLs first, and make sure no single email address belongs to two different teams/adjudicators.

## Hosting

**Are we within the free Firestore quota?**
Public audience size barely matters (cached snapshot). Reads come mainly from uploads/downloads and private-URL use. Upload deliberately rather than constantly, and see [the read budget](Deploying-to-Vercel-and-Firebase#staying-inside-the-spark-read-budget).

**Can I run it without Firebase?**
The app can store a tournament in the browser, but signing in, creating tournaments, public pages, portals, staff and email all need Firebase. In practice a Firebase project is required.

Still stuck? Open an issue on [GitHub](https://github.com/The-Studio-of-Sadiq/crabbytab/issues) (never include participant data or credentials).
