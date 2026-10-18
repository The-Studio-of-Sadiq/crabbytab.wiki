# Tournament setup and formats

## Who can create tournaments

Only **global administrators** (see [Staff and roles](Staff-and-Roles)) see **Create a new tournament** and **Or import a DebateXML archive** on the Tournaments hub (`/tournaments`). Other users see the tournaments they are assigned to.

A new tournament is saved **on this device only** ("Upload it to Firestore only when you choose to"). It reaches the cloud, the public pages and other staff after the first **Upload**.

## Supported formats

| Format | Id | Teams per debate | Speakers | Reply speeches | Default team precedence |
| --- | --- | --- | --- | --- | --- |
| British Parliamentary | `bp` | 4 | 2 | No | Points, total speaks, firsts, seconds, thirds |
| Asian Parliamentary (UADC) | `uadc` | 2 | 3 | Yes | Points, total speaks, total margin |
| Australs | `australs` | 2 | 3 | Yes | as UADC |
| World Schools (WSDC) | `wsdc` | 2 | 3 | Yes | as UADC |
| Custom two-team | `custom_2team` | 2 | 3 (adjustable) | Yes (adjustable) | as UADC |

All formats start with speaker scores 68–84 (step 1), reply scores 34–42, power-paired draws, balanced sides, no double entry, public draw/results/standings/motions on, and feedback on (1–10).

The format decides which features apply: BP is always one consensus ballot per debate and uses its own position-balancing draw; voting ballots, forfeits, seeded draws, preallocated sides and AIDA 2016 break rules are two-team only.

## The setup wizard

`/tournaments/new` walks through seven steps:

1. **Basics** — name (3+ characters), short name (optional, up to 15), and URL slug. The slug is generated from the name; it must be 3–40 lowercase letters, numbers and single hyphens, cannot be a reserved word (`login`, `register`, `forgot-password`, `tournaments`, `new`, `api`, `admin`), and **cannot be changed later**. It becomes the tournament's address, e.g. `/my-open-2026/public`.
2. **Format** — one of the five presets. Switching format resets speakers and reply settings.
3. **Scoring** — speakers per team (1–6), speaker score range and step, reply scoring and range.
4. **Rounds** — number of preliminary rounds (1–20), draw method (power-paired, random, round robin), side allocation (balanced or random), double entry.
5. **Breaks** — break categories with name, number of breaking teams, reserves and whether the category is general (open). Default: *Open*, 8 teams, 2 reserves. No categories = preliminary rounds only.
6. **Public & feedback** — which of draw, motions, results and standings are public; whether to collect adjudicator feedback and its scale.
7. **Review** — summary and the rounds that will be created.

The wizard creates the preliminary rounds and the elimination rounds needed for the largest break: two-team rounds = ⌈log₂(break size)⌉; BP rounds = ⌈log₂(break size / 4)⌉ + 1. With power pairing, Round 1 is a random draw.

Everything can be changed later in **Configuration** (see the [Settings reference](Settings-Reference)) except the slug. Preallocated sides are only available in Configuration.

## Changing the format later

Configuration → Format & teams offers BP, UADC, Australs and WSDC (not *custom two-team*). Changing it resets team count, speakers and reply scoring for the new format. Do this **before** generating draws; existing debates are not converted.

## Importing from Tabbycat or another CrabbyTab

Choose **Or import a DebateXML archive** on the hub. See [Comparison with Tabbycat](Comparison-with-Tabbycat#migrating-from-tabbycat) and [Participants and imports](Participants-and-Imports#debatexml-import).

## Next

- [Participants and imports](Participants-and-Imports)
- [First tournament walkthrough](First-Tournament-Walkthrough)
