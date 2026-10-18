# Check-ins and availability

Availability decides which teams are drawn and which adjudicators are allocated in a round. It is managed on the round's **Availability** page (sidebar → round → Availability, `/{slug}/checkins`).

## Rules

- Teams and adjudicators are checked in **per round** (`roundAvailability[roundId]`, with a timestamp). A per-round value overrides the older global check-in flag.
- **Anyone with no availability record counts as available.** CSV-imported teams and adjudicators start checked in. Mark people *absent* explicitly to leave them out.
- *Check-in expiry (hours)* (Configuration → Public visibility): a check-in older than this no longer counts; 0 (default) never expires.
- The draw uses team availability. Allocation uses adjudicator availability unless *Skip adjudicator check-ins* is on.
- Venues have a separate check-in tick, but allocation only looks at whether a venue is marked **available**; see [Venues and constraints](Venues-and-Constraints).

## The Availability page

Tabs for **Teams**, **Adjs** and **Venues**, with per-row toggles and **Mark All Present**. Teams and adjudicators need a selected round.

## Barcodes and scanners

- **Print Barcode Labels** prints a Code 39 barcode of each record's id.
- Scan with a USB/keyboard-wedge scanner into the scan box (it types the code and presses Enter). The code is matched to a team, then an adjudicator, then a venue, and that record is checked in for the current round. Unknown codes show *No team, adjudicator, or venue matches that barcode.*
- Camera scanning works in browsers that support the `BarcodeDetector` API; otherwise use a USB scanner.

## Self check-in

With **Self check-in from private URLs** on, the team and adjudicator [portals](Private-URLs-and-Portals) show a check-in panel for the **current round** — the earliest round that is neither cancelled nor completed. Requests are passcode-checked and rate-limited and are refused for any other round.

Self check-ins are written to the **cloud copy**. Because Download keeps this device's version of records it already has, see [cloud sync](Backups-Restore-and-Cloud-Sync#download) for when they become visible in the tab room; an upload of an older local copy records a conflict rather than silently overwriting a check-in.

## Public check-in status

With **Public check-in counts** on, `/{slug}/checkins/public` shows, per round, how many teams and adjudicators are present out of the total. It refreshes every 30 seconds from the published public snapshot, so it changes after the next publish (Upload). No names are shown there.

## Data-entry staff

[Data-entry staff](Staff-and-Roles) can check participants in and upload their changes.
