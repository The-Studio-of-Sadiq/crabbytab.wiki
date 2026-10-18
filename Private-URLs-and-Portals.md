# Private URLs and portals

Each team and adjudicator can get a **private URL** with a separate **passcode**. The portal behind it lets participants see their own draw, submit ballots (adjudicators), submit feedback and check themselves in — without an account.

## Generating credentials

On **Private URLs** (sidebar → Setup, administrators):

- **Ensure All Credentials Assigned** fills in missing keys (and passcodes for those records).
- **Regenerate All Keys** issues new keys and passcodes for everyone; old links stop working.
- Copy individual links, or **Copy Current List** for the filtered list.
- **Print QR Slips** prints one slip per participant in the current list with a QR code, the link and optionally the passcode. QR codes are generated locally in the browser.

Keys are 12 random characters (`team_…` / `adj_…`) from an unambiguous alphabet; passcodes are 12 random characters. Portal addresses: `/{slug}/private/team/{key}` and `/{slug}/private/adjudicator/{key}`.

Distribute links and passcodes by slip or by [email](Email-and-Notifications) (`{{private_url}}` and `{{passcode}}`; one address can never receive two different links). Upload after generating, since portals read the cloud copy.

## Signing in to a portal

The participant opens the link and enters the passcode. *Remember me on this device* keeps the passcode in that browser.

Protection: passcodes are compared in constant time; successful requests are limited to 300 per hour per link, and failed attempts (unknown key or wrong passcode) to 100 per hour per IP address. Exceeding a limit returns *429 Too Many Requests* with a retry time.

## Team portal

- The team's debates in rounds whose draw is **released**, with sides, opponents and venue; the panel once adjudicators are revealed.
- Results and ballots once the round's results are published (and the round is not silent); speaker scores only after team speaks are published.
- Feedback on their adjudicators (once panels are revealed) and, if the feedback path allows, on opponent teams.
- Self check-in, if enabled.
- **Teams cannot submit ballots.**

## Adjudicator portal

- *Debates Assigned*: the adjudicator portal reads the published public snapshot, so a debate appears once its draw is released, adjudicators are revealed, and the change has been uploaded.
- **Ballot entry** for chairs and voting panellists. A chair's ballot is confirmed immediately; a panellist's is stored for the tab room. If the tab room has already confirmed a result, the chair's ballot is kept as an unconfirmed version for review. See [Ballots from private URLs](Ballots-and-Results#ballots-from-private-urls). Trainees see *Trainees may observe but cannot submit ballots.*
- Feedback on other adjudicators and teams, as the feedback path allows.
- Self check-in, if enabled.

## Working offline

Submissions made without a connection are queued in the browser (*Saved on this device; it will sync when you are online.*) and sent when the device is back online.

## Where submissions go

Portal submissions are written straight to the **cloud copy** by the server. Each write bumps the record's version, so an older upload from a tab-room device cannot silently overwrite them. See [Backups, restore and cloud sync](Backups-Restore-and-Cloud-Sync) for how they reach the tab room.

## Security notes

- Anyone with the link *and* passcode can act as that participant. Regenerate keys if slips are lost.
- Passcodes are stored on the participant record (visible to administrators, hidden from data-entry staff), never published, and never in DebateXML exports.
