# Breaks and eliminations

The **Break** page (sidebar → Info → Break) manages break categories, generates the break for each category, and the elimination rounds then run from the Draw and Results pages. Code: `src/lib/breakqual/`, `src/lib/draw/elimination.ts`, `src/features/tournament/application/breaks.ts`.

## Break categories

Each category has:

| Field | Meaning |
| --- | --- |
| Name | e.g. Open, ESL, Novice |
| Break size | Teams that break. Two-team: at least 2. BP: even and at least 4. Need not be a power of two (see partial eliminations). |
| Reserve size | Reserves listed after the breaking teams (R1, R2, …). |
| General | "Every team is eligible (like an Open break)". Otherwise only teams whose break categories include this one. |
| Priority | Higher takes precedence: categories are processed from the highest priority down, and a team that breaks in one category is skipped by the others ("Different break"). |
| Max per institution | Institution cap (0 = no limit). Standard rule only. |
| Qualification rule | See below. |

Team eligibility is set on each team (or with the `break_categories` CSV column). Categories can be edited or deleted until their break is generated; deletion is blocked while teams are breaking in the category or an elimination round using it has a draw.

## Qualification rules

| Rule | Formats | Behaviour |
| --- | --- | --- |
| **Standard** (default) | All | Teams in standings order; *Max per institution* applies to breaking teams and reserves ("Capped (institution limit)"). |
| **AIDA 1996** | All | At most 3 teams per institution. |
| **AIDA 2016 (Australs)** | Two-team | Only teams with at least the wins of the team at the cutoff are considered. A team is capped if it is its institution's 2nd or later team below the natural cutoff, or its institution's 4th or later team. If the break is short, capped teams are reinserted in tied groups. |
| **AIDA 2016 (Easters)** | Two-team | As Australs, but capped teams that are among their institution's top three are reinserted first. |

Institutions are matched by id, falling back to the institution name.

**Ties at the cutoff** are not specially handled: strict standings order decides, and teams sharing a rank are ordered alphabetically. Resolve a genuine tie with an override (e.g. *lost coin toss*).

## Overrides

Per category, each team can get an override:

- **Manually included** — takes a break place first, bypassing eligibility and caps. A team still never breaks in two categories.
- **Ineligible**, **Withdrawn**, **Different break**, **Disqualified**, **Lost coin toss** — remove the team from this category's break.

The exclusion list shows every manual exclusion, and rule-based exclusions of teams ranked above the last breaking team.

## Generating the break

**Generate Break** for a category:

- requires a valid break size and enough pre-created, non-cancelled elimination rounds;
- assigns the category to elimination rounds by schedule (smaller breaks join later rounds);
- marks teams *breaking* (or *eliminated* if they break in no category) **for this category only**;
- stores a snapshot of the break.

If standings or overrides change afterwards, the page warns that the break is stale and offers **Regenerate Break**.

The break is not public until you release that category in the **Public release** panel on the Standings page. Overrides (remarks) are never published.

## Elimination draws

Generate the elimination round's draw on the Draw page as usual.

- **Seeds** are the teams' preliminary ranks within the break, and a team keeps its seed throughout.
- **Bracket positions** carry forward: later rounds inherit the position of the room a team came from, rather than re-seeding.
- **Full fields** (two-team 2ᵏ, BP 4 × 2ᵏ) use standard seeded brackets — e.g. two-team 16: 1v16, 8v9, 4v13, 5v12, 2v15, 7v10, 3v14, 6v11; BP 16: [1,8,9,16], [4,5,12,13], [2,7,10,15], [3,6,11,14].
- **Sides:** two-team, the higher seed is Affirmative; BP, sides follow seed order within the room (OG, OO, CG, CO), with no randomisation.

### Partial eliminations

A break that does not halve cleanly (e.g. 12 two-team teams or 24 BP teams) starts with a **partial elimination round**. With T the largest full field below N, the top 2T − N seeds get an *elimination bye* (advance without a ballot) and the remaining seeds are folded: two-team best remaining v weakest; BP room j holds seeds B+j, T+1−j, T+j, N+1−j.

## Advancing

When every non-bye debate has a confirmed ballot, **Proceed to Next Round** on the elimination round:

- checks the round has a draw, every eligible checked-in team is in a debate, no unqualified team is in the round, and every ballot matches the current teams;
- advances the winner (two-team) or the top two of each room (BP; only the winner in the final);
- marks the rest eliminated, marks the round completed, and activates the next elimination round for that category.

Elimination rounds are not counted in standings and have no Complete/Reopen button.

## Not yet supported

- Adjudicator breaks are limited to flagging adjudicators as *breaking* for the public list; there is no adjudicator break calculation.
- No automatic tie resolution at the cutoff.
- AIDA 2016 rules are two-team only.
