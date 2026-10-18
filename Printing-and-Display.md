# Printing and display

## Printed ballots and feedback forms

Both use the browser's print dialog (save as PDF or print directly) and need a round to be selected.

- **Ballots** (`/{slug}/print/ballots`): one sheet per non-bye debate in the current round with the panel, sides, speaker-score and team rank/points columns, a decision/notes box, a chair signature line, and the *ballot introduction* text if configured.
- **Feedback forms** (`/{slug}/print/feedback`): one form per team × panel member (chair and panellists), with the team questionnaire and a confidentiality note.

Other printables:

- **QR slips** for private URLs — [Private URLs](Private-URLs-and-Portals#generating-credentials).
- **Barcode labels** for check-in — [Check-ins](Check-ins-and-Availability#barcodes-and-scanners).
- The Standings page has a print button.

## Projector display

`/{slug}/display` (sidebar → round → Display) is designed for a projector or a big screen:

- **Draw by room** — responsive: one column on phones, two on tablets, the four BP positions side by side on wide screens.
- **Draw by team** — alphabetical, with side, room and opponents, so teams find themselves quickly.
- **Motion reveal** — a cover slide, then each motion's info slide (if any) followed by the motion, in order.
  Keys: → / Space / Enter / Page Down advance; ← / Backspace / Page Up go back; Home / End jump; Esc returns to the draw.
- Optional auto-scroll for long draws.

The display shows what is **public**: it follows the *Public draw* setting and released motions and refreshes every 45 seconds from the published snapshot. A signed-in administrator can preview unreleased motions on their own device (from their local working copy; nothing unreleased is sent by the server).
