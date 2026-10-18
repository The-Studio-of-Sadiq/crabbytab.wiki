# CSV formats

Imports use a header row (PapaParse; empty lines skipped). For each field the importer tries the listed headers exactly, then case-insensitively. No column is strictly required; missing values get defaults. Errors name the CSV row (the header is row 1). Sample files are in [`testdata/`](https://github.com/The-Studio-of-Sadiq/crabbytab/tree/beta/testdata).

**Booleans** accept `yes`/`true`/`1` and `no`/`false`/`0`; any other value is an error ("Invalid … value on CSV row N"), except where noted.
**Lists** (categories) are separated by `,` or `;` — quote the cell if it contains commas.

## Institutions

| Field | Headers | Default |
| --- | --- | --- |
| Name | `name`, `institution`, `institution name` | |
| Code | `code`, `abbr`, `institution code` | First 4 characters of the name, upper-cased |
| Region | `region` | |

```csv
name,code,region
University of Dhaka,DU,Dhaka
```

The institution parser also reads venue-requirement columns, but the import page currently keeps only name, code and region.

## Teams

| Field | Headers | Notes |
| --- | --- | --- |
| Team name | `name`, `team` | Default `Team N` |
| Institution | `institution`, `inst` | Matched to an existing institution by name or code |
| Code name | `code` | |
| Speaker 1–3 | `speaker1`, `speaker_1`, `Speaker 1` (likewise 2, 3) | No speakers → two placeholders |
| Speaker email | `speaker1_email`, `Speaker 1 Email` (likewise 2, 3) | |
| Speaker categories | `speaker1_categories`, `Speaker 1 Categories`, `speaker1_category` | List, e.g. `esl; novice` |
| Team speaker category | `category` | |
| Break categories | `break_categories`, `Break Categories`, `break_category` | Names, slugs or ids of **existing** categories; an unknown one rejects the import |
| Division id / name | `division_id`, `divisionId` / `division` | |
| Venue requirements | see below | |

```csv
name,institution,speaker1,speaker1_email,speaker2,speaker2_email,break_categories
DU 1,University of Dhaka,Arif Rahman,arif@example.com,Nabila Islam,nabila@example.com,Open; ESL
```

## Adjudicators

| Field | Headers | Notes |
| --- | --- | --- |
| Name | `name`, `adjudicator`, `judge` | |
| Score | `score`, `rating`, `baseScore` | Default 5.0; non-numeric becomes 5.0 |
| Email | `email` | |
| Institution | `institution`, `inst` | Matched and not independent → automatic institution conflict |
| Trainee | `trainee` | Unrecognised values become false |
| Independent | `independent`, `indep` | Unrecognised values become false |
| Preformed panel | `preformed_panel_id`, `preformedPanelId` | |
| Gender, region | `gender`, `region` | |
| Venue requirements | see below | |

```csv
name,email,institution,score,trainee
Arif Rahman,arif@example.com,University of Dhaka,9,false
```

## Venue requirements (teams, adjudicators)

| Requirement | Headers |
| --- | --- |
| Venue category | `required_venue_category`, `venue_category` |
| Minimum capacity | `min_venue_capacity`, `minimum_venue_capacity` (≥ 0) |
| Accessible | `requires_accessible_venue`, `venue_accessible` |
| Online | `requires_online_venue`, `venue_online` |
| Near the tab room | `requires_near_tab_room`, `venue_near_tab_room` |

## Venues

Imported on **Imports → Venues** (preview before import; `.csv`, `.txt` or `.tsv`).

| Field | Headers | Default |
| --- | --- | --- |
| Name | `name`, `room`, `venue` | |
| Priority | `priority` | 10 (higher = better room) |
| Category | `category` | |
| Capacity | `capacity`, `seats` | |
| Accessible | `accessible` | |
| Online | `online` | |
| Near tab room | `near_tab_room`, `nearTabRoom` | |

## Motions

Imported on **Imports → Motions**.

| Field | Headers | Notes |
| --- | --- | --- |
| Text | `text`, `motion`, `motion_text`, `Motion Text` | Rows without text are skipped |
| Reference | `reference`, `ref`, `topic`, `tag` | |
| Info slide | `infoslide`, `info_slide`, `info`, `Info Slide`, `context` | |
| Round | `round`, `round_abbr`, `round_seq`, `round_name` | Matches a round's id, name, abbreviation, `rN`, `N` or `round N`; unmatched values are ignored |

Imported motions are unreleased.

## CSV exports

All exports are UTF-8 with a byte-order mark (for Excel) and escape cells beginning with `=`, `+`, `-` or `@` to prevent formula injection.

| Where | File | Contents |
| --- | --- | --- |
| Standings → Export CSV | `{name}_Standings.csv`, `_Speaker_Standings.csv`, `_Reply_Standings.csv` | The open table; per-round columns for speakers |
| Draw → Export CSV | `{name}_{round}_Draw.csv` | Room rank, venue, sides, chair, panellists, trainees, motion, notes |
| Feedback → Feedback CSV | `…_Feedback_ADMIN_ONLY.csv` | Every submission with comments and answers |
| Feedback → Scores CSV | `…_Adjudicator_Scores_ADMIN_ONLY.csv` | Base, test, feedback and blended scores |

For whole-tournament exchange use the JSON backup or DebateXML ([Backups](Backups-Restore-and-Cloud-Sync#backups)).
