# Participants and imports

Participants are managed under **Imports** in the sidebar: Institutions, Teams, Adjudicators, Diversity, Venues, Motions and Assistants. Each list page has **Add …** (one record at a time, with an edit dialog) and **Import CSV** (paste CSV text or choose a `.csv` file).

## Recommended order

1. **Break categories** (Break page) — team imports can only reference categories that already exist.
2. **Institutions** — teams and adjudicators are linked to institutions by matching name or code. An unmatched institution is kept as text only and is not linked (so no automatic conflict).
3. **Teams**
4. **Adjudicators** — matched, non-independent adjudicators get an automatic institution conflict.
5. **Venues** and **Motions**.

CSV imports **add** records; they do not update or replace existing ones. Importing the same file twice creates duplicates, so delete mistakes or restore a backup rather than re-importing.

Exact column names and aliases: [CSV formats](CSV-Formats).

## Teams

A team has a name, optional code name, institution, speakers (name, email, gender, region, speaker categories), break-category eligibility, division, seed (for seeded draws), emoji and venue requirements. If a CSV row has no speakers, two placeholder speakers are created; rename them before the first round.

- **Break categories:** list category names, slugs or ids in `break_categories`. An unknown category rejects the whole import and names the row.
- **Speaker categories** (e.g. `esl; novice`) are free labels.
- **Divisions:** `division_id` and `division` columns; a round can then be restricted to one division on the Draw page.

## Adjudicators

Name, email, institution, base score (default 5.0), optional test score, trainee, independent, gender, region, conflicts, preformed panel, *adjudication core* and *breaking* flags, and venue requirements. Conflicts are edited in the adjudicator's dialog (see [Adjudicator allocation](Adjudicator-Allocation#conflicts)).

## Diversity

**Imports → Diversity** is an inline editor for speaker and adjudicator gender and region (saved when you leave a field; administrators only). There is no diversity CSV import; include `gender` and `region` columns in the adjudicator import instead. Diversity is shown as badges; it is not used by the allocator.

## Venues and motions

See [Venues and constraints](Venues-and-Constraints). Motions have text, a reference, an info slide and the rounds they belong to; imported motions are unreleased. Release each motion from the Motions page when it should be public.

## Assistants

**Imports → Assistants** is the staff page; see [Staff and roles](Staff-and-Roles).

## Deleting

Deleting a team, adjudicator, institution, venue, motion or break category asks for confirmation and is queued as a cloud deletion for the next Upload (recoverable from the sync archive). Deleting an institution unlinks its teams and adjudicators.

## DebateXML import

**Tournaments hub → Or import a DebateXML archive** (global administrators) creates a **new** tournament from a DebateXML file, such as a Tabbycat export or a CrabbyTab archive. It never merges into an existing tournament.

1. Choose the file (max 10 MB). It is validated before anything is saved.
2. Review the counts, **errors** (which block the import) and **warnings**, each pointing at the element, e.g. `round "Round 1" › debate "D3" › side 2`.
3. Set the name, short name and slug, and import. The tournament is saved on this device; Upload when ready.

What is imported: institutions, teams and speakers (categories, gender), adjudicators (score, trainee, independent, gender, team/institution/adjudicator conflicts), venues, motions with info slides, break categories, speaker categories, divisions, feedback questions, rounds, debates with sides and panels, results (consensus or voting ballots), byes and confirmed feedback.

Notes:

- The format comes from the archive's `style` if it is a CrabbyTab format, otherwise from the debates (4 sides = BP). Speakers per team and reply scoring are inferred from the speeches; score ranges are widened to fit the imported scores (the preview says so).
- Two-team ballots without ranks are decided by the higher total (a tie is an error). BP results need a rank or 0–3 points for every team.
- Imported draws are drafts and motions/results are unreleased, so nothing becomes public until you release it.
- Private URLs, emails and check-ins are not part of DebateXML.
- Panels only distinguish the chair; other members become trainees if flagged `trainee`, otherwise panellists.
- The file is treated as untrusted: DOCTYPE and entity declarations are refused and record counts are capped.

Details: [`docs/data-import-export.md`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/docs/data-import-export.md).
