# Data model overview

All types are in [`src/types/index.ts`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/src/types/index.ts). This page summarises the records and how they relate.

## Firestore layout

```
tournaments/{tournamentId}                 Tournament (incl. preferences)
  rounds/{id}                              Round
  teams/{id}                               Team (speakers embedded)
  adjudicators/{id}                        Adjudicator (conflicts embedded)
  institutions/{id}                        Institution
  venues/{id}                              Venue
  motions/{id}                             Motion
  breakCategories/{id}                     BreakCategory (overrides, generated break)
  debates/{id}                             Debate (team slots, panel)
  ballots/{id}                             BallotSubmission (versions)
  feedback/{id}                            FeedbackSubmission
  auditEvents/{id}                         AuditEvent (append-only)
  staff/{uid}                              Staff assignment
  syncConflicts/{id}                       Archived versions (append-only)
  apiTokens/{id}                           Hashed API tokens
  emailCampaigns/{id}                      Email history
  notificationLog/{id}                     Automatic-notification claims
tournamentSlugs/{slug}                     Slug → tournament (uniqueness)
publicViews/{slug}                         Published public projection (+ chunks)
auditReleases/…                            Released, hash-chained audit logs
users/{uid}                                Per-user data
```

The same collections are mirrored in the browser's local storage as the working copy ([sync](Backups-Restore-and-Cloud-Sync)). Synced records carry `syncVersion`, and deleted ones `deletedAt`.

## Main records

| Record | Key fields |
| --- | --- |
| **Tournament** | `name`, `shortName`, `slug`, `format`, `ownerId`, `admins`, `preferences` ([settings](Settings-Reference)) |
| **Round** | `seq`, `name`, `abbreviation`, `stage` (preliminary/elimination), `drawType`, `drawStatus` (none/draft/confirmed/released), `adjudicatorsRevealed`, `resultsReleased`, `teamSpeaksReleased`, `silent`, `completed`, `cancelled`, `feedbackWeight`, `feedbackEnabled`, `divisionId`, `breakCategoryIds`, `eliminationAdvanced`, `preformedPanels`, `preallocatedSides`, `drawSeed` |
| **Team** | `name`, `codeName`, `institutionId`, `speakers[]` (`name`, `email`, `gender`, `region`, `categories`), `breakCategories`, `breakStatus`, `seed`, `divisionId`, `roundAvailability`, `venueRequirements`, `privateUrlKey`, `privatePasscode` |
| **Adjudicator** | `name`, `email`, `institutionId`, `baseScore`, `testScore`, `trainee`, `independent`, `conflicts[]` (institution / team / adjudicator), `gender`, `region`, `adjCore`, `breaking`, `preformedPanelId`, `roundAvailability`, `venueRequirements`, private URL fields |
| **Institution** | `name`, `code`, `region`, `venueRequirements` |
| **Venue** | `name`, `priority`, `category`, `capacity`, `accessible`, `online`, `nearTabRoom`, `available`, `checkedIn` |
| **Motion** | `text`, `reference`, `infoSlide`, `rounds[]`, `seq`, `released` |
| **Debate** | `roundId`, `teams` (by side: OG/OO/CG/CO or AFF/NEG, with `points`, `pulledUp`, `bracketPosition`), `adjudicators` (chair, panellists, trainees), `venueId`, venue requirements, `bracket`, `roomRank`, `importance`, `resultStatus`, `motionId`, `postponed`, `byeTeamId`, `flags` |
| **BallotSubmission** | `debateId`, `version`, `confirmed`, `discarded`, `submitterType` (tabroom/judge/public), `speakerScores` and `teamScores` by side, `sheets` (voting), `vetoes`, `forfeitSide`, `checksVersion`, `motionId` |
| **FeedbackSubmission** | `debateId`, source (team/adjudicator), target, `score`, `comments`, `answers`, `confirmed`, `ignored` |
| **BreakCategory** | `name`, `slug`, `breakSize`, `reserveSize`, `isGeneral`, `priority`, `maxPerInstitution`, `qualificationRule`, `teamOverrides`, `generatedBreak` |
| **AuditEvent** | `sequence`, `timestamp`, `actorType`, `action`, `category`, `summary`, `details`, `previousHash`, `hash` |

## Relationships

- A **debate** belongs to a round and references teams, adjudicators, a venue and a motion by id (names are denormalised for display).
- A **ballot** belongs to a debate; one confirmed, non-discarded version is the result. A ballot whose teams no longer match the debate never counts.
- **Standings** are not stored: they are computed from rounds, debates and confirmed ballots.
- **Break status** is stored on teams when a break is generated, together with a snapshot on the category.

## Formats on disk

- **JSON backup:** `crabbytab-tournament-backup-v1`, every collection. See [Backups](Backups-Restore-and-Cloud-Sync#backups).
- **DebateXML:** Tabbycat's DTA schema. See [Participants and imports](Participants-and-Imports#debatexml-import).
- **Sync recovery:** `crabbytab-sync-recovery-v1`, archived conflict versions.
