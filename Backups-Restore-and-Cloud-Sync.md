# Backups, restore and cloud sync

CrabbyTab keeps the tournament you are working on in your **browser's local storage** and copies it to and from **Firestore** when you ask it to. This page explains that model, how conflicts are handled, and how to back up and recover.

> **Planned change.** The project has decided to move to Firestore as the live source of truth (with an offline cache and live updates) instead of manual upload/download ([roadmap](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/docs/tabbycat-parity-plan.md), Phase 4.1). Until that lands, the push/pull model below applies.

## The working copy

- Each tournament is stored in local storage under keys starting `crabbytab_t_{slug}_` (`meta`, `rounds`, `teams`, `adjudicators`, `venues`, `motions`, `breaks`, `debates`, `ballots`, `feedback`, `institutions`, `auditEvents`, plus `syncTombstones` and `privateSyncQueue`).
- Draws, allocations, standings and breaks are computed in the browser from this copy. Ordinary edits are **not** written to Firestore automatically.
- If the browser cannot save (for example, storage is full), the app shows *Could not save … locally*.
- Local storage belongs to one browser profile on one device. Clearing site data deletes it.

**When the tournament has a cloud copy**, opening it while signed in loads the cloud copy into this browser. Treat the cloud copy as the shared state: **Upload your changes before you reload, close the tab, sign out or switch device.** If in doubt, export a backup first.

## Upload and Download

Administrators see **Upload** and **Download** buttons in the top bar (disabled while offline or syncing), next to a status pill (*Local copy* / *Offline*). Signed-out users see *Sign in to upload*. [Data-entry staff](Staff-and-Roles) get a single **Upload** that sends only what they are allowed to change.

### Upload

Upload merges this device's records into Firestore, record by record, each in its own transaction:

| Situation | What happens |
| --- | --- |
| Record is new in the cloud | Written with `syncVersion: 1`. |
| Same content (ignoring timestamps) | Nothing written. |
| Cloud has the same `syncVersion` but different content | The old cloud copy is archived (`superseded`), yours is written, version + 1. |
| Cloud has a **different** `syncVersion` (someone else changed it since you last had it) | **The cloud copy is kept.** Yours is archived as an *unresolved* conflict. |
| You deleted the record (a *tombstone* is queued) | Soft-deleted in the cloud (`deletedAt`), with the previous cloud copy archived as *recoverable-delete*. |
| The cloud record was already deleted | Yours is archived (`deleted`); the record is not resurrected. |
| Audit events | Append-only: only events the cloud does not have yet are added. |

Other rules:

- Uploading never changes the owner or administrators of an existing cloud tournament. If the cloud tournament belongs to someone else and you are not one of its administrators, upload is refused.
- The first upload of a new tournament reserves its slug in `tournamentSlugs/{slug}`; a slug taken by another tournament is refused.
- After a successful upload, queued deletions are cleared, the public pages are republished if anything public changed, and due [automatic notifications](Email-and-Notifications) are sent. A failure to publish does not undo the upload.
- The message tells you how many unresolved conflicts were preserved.

> The upload confirmation dialog still says local deletions are not applied to the cloud. That text is out of date: deletions are applied as recoverable soft-deletes, as described above.

### Download

Download merges the cloud copy into this device:

- records only in the cloud are added; records only on this device are kept;
- records deleted in the cloud, or deleted on this device and not yet uploaded, are dropped;
- **for a record that exists in both places, this device's version is kept.**

The last rule means Download does not bring in changes other people (or the server) made to records you already have — for example a self check-in written to a team record. Those changes stay in the cloud copy; they reach this device when it next loads the cloud copy.

### What changes the cloud copy without an Upload

- Ballots and feedback from [private URLs](Private-URLs-and-Portals), and self check-ins.
- Uploads by data-entry staff.
- Each of these bumps the record's `syncVersion`, so a stale upload from another device cannot silently overwrite it; it becomes a conflict instead.

## Conflicts and the recovery export

Conflicting and replaced cloud versions are archived in `tournaments/{id}/syncConflicts` (append-only). There is no in-app screen to resolve them yet. To inspect them, use account menu → **Export Sync Recovery** (administrators, online), which downloads `{slug}-sync-recovery.json` (`crabbytab-sync-recovery-v1`) containing every archived version. Restore anything you need by re-entering it or by editing a backup.

## Regenerated draws and the "Upload to cloud" recovery path

Regenerating a draw gives the new debates fresh ids and queues the old debates (and any ballots discarded with them) as deletions. If the new draw is also being written straight to the cloud and that write stops part-way — cloud writes go in atomic chunks of 400, retried once — you see:

> *The new draw is saved on this device, but updating the cloud copy did not finish. Use "Upload to cloud" to complete it: the removed debates and discarded ballots are queued.*

Press **Upload**. Every write is idempotent and the local records plus queued deletions describe the complete target state, so the upload finishes the job without leaving the old draw's debates next to the new ones.

## Republish public pages

Public pages show a published snapshot, not live data. Upload republishes automatically when something public changed. Account menu → **Republish Public Pages** rebuilds the snapshot from the **cloud copy** on demand (useful after changing release settings and uploading, or if a publish failed). See [Public pages and releases](Public-Pages-and-Releases).

## Backups

Account menu (administrators):

- **Export Tournament Backup** → `{slug}-backup.json` (`crabbytab-tournament-backup-v1`): every collection, full fidelity. This is the recovery format.
- **Export DebateXML Archive** → `{slug}-archive.xml`: the interoperable exchange format (Tabbycat-compatible). It may omit fields the schema cannot represent and never contains emails, private URLs, passcodes or feedback comments.

Export a backup before each round, before restoring, and before risky operations (regenerating a draw with results, deleting rounds, changing format).

### Restore Tournament Backup…

The file (max 50 MB, valid JSON) is validated before anything changes:

- format version, the tournament record, required fields, duplicate ids, records belonging to another tournament;
- references: missing rounds, teams, debates, adjudicators or break categories are **errors**; missing venues, motions and institutions are **warnings**.

You then see, per collection, how many records are only in the backup, only on this device, different or identical, and choose:

- **Merge** — add the backup's missing records; records on this device win.
- **Replace** — make the tournament match the backup (requires ticking a confirmation). A `{slug}-pre-restore-backup.json` of the current state downloads first. The tournament's id, URL, owner and administrators are kept; the audit log is merged, not replaced; records not in the backup are queued as cloud deletions; a `backup.replaced` audit event is recorded.

Restoring changes this device only. **Upload** afterwards to update the cloud copy.

## Recommended routine during a tournament

1. One administrator device is the "tab master" for draws and allocations.
2. Upload after every draw, allocation, release and batch of results.
3. Other devices reload the tournament before making changes, and upload straight after.
4. Export a backup at the end of each round.
5. If an upload reports conflicts, export the sync recovery file before doing anything else.
