# CrabbyTab

Welcome to the CrabbyTab wiki. This is the place to learn how to install CrabbyTab, run a debate tournament with it, and work on its code.

**CrabbyTab** is a free, open-source debate tabulation system for **British Parliamentary** and **two-team** formats (Asian/UADC, Australs, World Schools and custom). It handles the whole tournament: setup, participant imports, check-ins, draws, adjudicator and venue allocation, ballots, feedback, standings, breaks and elimination rounds, public pages, private URLs and email. Its algorithms follow [Tabbycat](https://github.com/TabbycatDebate/tabbycat)'s. CrabbyTab is an independent project and is not affiliated with Tabbycat.

**Who it is for:** tab directors, adjudication cores and organisers who want a capable tab system without paying for or maintaining a server. It runs on Vercel's and Firebase's free tiers.

## How it works, in one paragraph

CrabbyTab is **offline-first**. The tournament you are editing lives in your browser, and draws, allocations, standings and breaks are computed there, so the tab room keeps working on a flaky connection. When you press **Upload**, your changes are merged into Firebase Firestore. Conflicting edits are archived rather than overwritten. A sanitised, cached snapshot of whatever you have released is then published for the public pages. Participants use private URLs, which write straight to the cloud copy. See [Backups, restore and cloud sync](Backups-Restore-and-Cloud-Sync) for the details.

## Quick links

| I want to… | Go to |
| --- | --- |
| Try it locally | [Installation and local development](Installation-and-Local-Development) |
| Host it for a tournament | [Deploying to Vercel and Firebase](Deploying-to-Vercel-and-Firebase) |
| Run my first tournament | [First tournament walkthrough](First-Tournament-Walkthrough) |
| Look up a setting | [Settings reference](Settings-Reference) |
| Import teams and adjudicators | [Participants and imports](Participants-and-Imports) · [CSV formats](CSV-Formats) |
| Understand the draw | [Rounds and draws](Rounds-and-Draws) |
| Move from Tabbycat | [Comparison with Tabbycat](Comparison-with-Tabbycat#migrating-from-tabbycat) |
| Fix a problem | [FAQ and troubleshooting](FAQ-and-Troubleshooting) |
| Contribute code | [Architecture](Architecture) · [Testing](Testing) · [Contributing](Contributing) |

## Organiser guide

- [Tournament setup and formats](Tournament-Setup-and-Formats)
- [Participants and imports](Participants-and-Imports)
- [Check-ins and availability](Check-ins-and-Availability)
- [Rounds and draws](Rounds-and-Draws)
- [Adjudicator allocation and preformed panels](Adjudicator-Allocation)
- [Venues and constraints](Venues-and-Constraints)
- [Ballots and results](Ballots-and-Results)
- [Feedback](Feedback)
- [Standings and metrics](Standings-and-Metrics)
- [Breaks and eliminations](Breaks-and-Eliminations)
- [Public pages and releases](Public-Pages-and-Releases)
- [Private URLs and portals](Private-URLs-and-Portals)
- [Email and notifications](Email-and-Notifications)
- [Staff and roles](Staff-and-Roles)
- [Backups, restore and cloud sync](Backups-Restore-and-Cloud-Sync)
- [API and tokens](API-and-Tokens)
- [Printing and display](Printing-and-Display)
- [Audit log](Audit-Log)

## Status

CrabbyTab is under active development. The interface is being redesigned, so screen descriptions in this wiki stay generic; the behaviour they describe is what the code on the `beta` branch does (where development is integrated before release to `main`). Features under development (for example self-registration, a ballot intake board, and live cloud sync in place of Upload/Download) are **not** documented as available until they ship. Known limitations are listed on each page and in the [roadmap](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/docs/tabbycat-parity-plan.md).

## License

CrabbyTab is licensed under the **GNU Affero General Public License v3.0 or later**. Source: <https://github.com/The-Studio-of-Sadiq/crabbytab>.
