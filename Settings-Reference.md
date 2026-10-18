# Settings reference

Every tournament preference, where to change it, what it means and its default. Preferences are stored on the tournament record (`Tournament.preferences`, type `TournamentPreferences` in `src/types/index.ts`).

**Where settings live.** Most are under **Configuration** (account menu → *Tournament Settings*, or the sidebar), at `/{slug}/config/{category}`, with six categories: Draw rules, Round settings, Format & teams, Scoring & ballots, Standings rules and Public visibility. A few are changed on other pages; those are marked below.

**Defaults.** "Default" is the value used when the preference is absent. The configuration page fills missing keys with these values, so they become stored values after the first save. New tournaments get the wizard's values (see [Tournament setup and formats](Tournament-Setup-and-Formats)).

> **Saving.** Configuration has one **Save Tournament Settings** button for the format and all preferences. The only validation on save is of the custom feedback questions. In particular, it does *not* check that minimum scores are below maximum scores; double-check them. Changes are saved to the local working copy; upload to make them reach the cloud copy.

## Format & teams (`/config/format`)

| Setting | Key | Default | Meaning |
| --- | --- | --- | --- |
| Parliamentary format | `format` (on the tournament) | from wizard | `bp`, `uadc`, `australs` or `wsdc`. Choosing BP sets 4 teams per debate, 2 speakers and no reply; any other sets 2 teams, 3 speakers and reply scoring. `custom_2team` can be created by the wizard or a DebateXML import but is not offered in this dropdown. |
| — | `teamsInDebate` | 4 (BP) / 2 | Set only through the format. |
| Substantive speakers per team | `substantiveSpeakers` | 2 (BP) / 3 | 1–5 here (the wizard allows 1–6). |
| Enable reply speech scoring | `replyScoresEnabled` | false (BP) / true | Adds a reply score per team. |

Changing the format after draws exist can make existing debates inconsistent with the new team count. Decide the format before generating the first draw.

## Scoring & ballots (`/config/scoring`)

### Speaker scores

| Setting | Key | Default | Meaning |
| --- | --- | --- | --- |
| Minimum speaker score | `minSpeakerScore` | 68 | Lowest substantive score accepted on a ballot. |
| Maximum speaker score | `maxSpeakerScore` | 84 | Highest substantive score. |
| Score step increment | `stepSpeakerScore` | 1 | 1.0 or 0.5. |
| Minimum reply score | `minReplyScore` | 34 | Shown when reply scoring is on. |
| Maximum reply score | `maxReplyScore` | 42 | |

### Ballot rules

| Setting | Key | Default | Meaning |
| --- | --- | --- | --- |
| Ballot introduction/explanation | `ballotIntroExplanation` | empty | Text shown above the ballot form, e.g. the speaker scale. |
| Margin includes dissenters | `marginIncludesDissenters` | shown ticked; off until saved | Voting ballots: whether dissenting adjudicators' sheets count towards the averaged margin. The form shows it ticked when unset, but the ballot code treats an unset value as off, so it only takes effect once the settings have been saved. |
| Team score includes ghosts | `teamScoreIncludesGhosts` | false | Whether duplicate (iron-person) speeches count towards the team's total. They never count in the speaker tab. |
| Require double-entry ballot verification | `ballotDoubleEntry` | false | A ballot needs a second person before it is confirmed. |
| How ballots are checked | `ballotCheckMode` | `review` | With double entry: `review` (second person reviews and confirms) or `blind` (second person re-enters without seeing the first entry). |
| Ballots per debate | `ballotMode` | `consensus` | Two-team formats only: `consensus` (one ballot) or `voting` (one scoresheet per voting adjudicator, majority decides). BP is always consensus. |
| Allow low-point wins | `allowLowPointWins` | false | Consensus ballots: allow the team with the lower total to win. |
| Record motion vetoes | `enableMotionVetoes` | false | Record which motion each team vetoed. |
| Allow forfeits | `enableForfeits` | false | Two-team formats: record a debate as a forfeit. |

See [Ballots and results](Ballots-and-Results).

### Adjudicator feedback

| Setting | Key | Default | Meaning |
| --- | --- | --- | --- |
| Enable adjudicator feedback submission | `feedbackEnabled` | true | Turns the feedback feature (and its sidebar entry) on. |
| Minimum / maximum feedback score | `feedbackMinScore` / `feedbackMaxScore` | 1 / 10 | Scale of the overall feedback score. Mapped onto 1–10 for adjudicator scores. |
| Custom questions (team questionnaire) | `teamFeedbackQuestions` | none | Questions teams answer about adjudicators. |
| Custom questions (adjudicator questionnaire) | `adjudicatorFeedbackQuestions` | none | Questions adjudicators answer about each other. |
| Feedback path | `feedbackPath` | `two_way` | Which adjudicators are expected to rate each other: `chairs_to_panel`, `two_way` or `everyone`. |
| Collect feedback in elimination rounds | `feedbackInEliminationRounds` | true | Default for new elimination rounds' per-round feedback switch. |
| — | `feedbackQuestions` | — | Legacy single question list; used only as a fallback for the two lists above. No UI. |

Question types: short text, long text, number scale (min/max, default 1–5), yes/no, select one, select many. A question needs a label; select types need at least one option; a scale needs min < max.

**On the Feedback page:** *Feedback weighting by source* → `feedbackSourceWeights`, a multiplier for each pair of source role (team, chair, panellist, trainee) and the rated adjudicator's role (chair, panellist, trainee). Missing pairs weigh 1. See [Feedback](Feedback).

## Draw rules (`/config/draw`)

### Adjudicator allocation and panels

| Setting | Key | Default | Meaning |
| --- | --- | --- | --- |
| Adjudicator allocation strategy | `adjudicatorPanelStrategy` | `crabbytab_v1` | `crabbytab_v1`: each seat is matched to the score its rank should hold. `panel_average`: the panel's average is matched to the debate's priority. |
| Allocate preformed panels as a unit | `usePreformedPanels` | false | Place the round's preformed panels whole before allocating the rest. |
| Minimum adjudicator score to vote | `minAdjScoreToVote` | 1.5 | Adjudicators below this are not given voting seats. |
| Adjudicator conflict penalty | `adjConflictPenalty` | 1,000,000 | Cost per adjudicator–team or adjudicator–adjudicator conflict. 0 turns conflict checking off. |
| Adjudicator history penalty | `adjHistoryPenalty` | 10,000 | Cost per team the adjudicator has already judged (soft). |
| Importance mismatch penalty | `importanceMismatchPenalty` | 10,000,000 | Weight of the strength-vs-priority mismatch. |
| Skip adjudicator check-ins | `skipAdjCheckins` | false | Treat adjudicators as available without checking in. |
| No panellist adjudicators | `noPanellistAdjs` | false | Allocate chairs only. |
| No trainee adjudicators | `noTraineeAdjs` | false | Do not allocate trainees. |

**On the Allocation page:** panel sizing → `panelSizingMode`: `fixed` (same size everywhere, default) or `by_priority` (odd panels grow in priority order). See [Adjudicator allocation](Adjudicator-Allocation).

### Team conflicts and clashes (two-team draws)

| Setting | Key | Default | Meaning |
| --- | --- | --- | --- |
| Avoid same institution | `avoidSameInstitution` | true | Count same-institution pairings as clashes. BP power-paired draws ignore clashes. |
| Avoid team history | `avoidTeamHistory` | true | Count rematches as clashes. |
| Team institution penalty | `teamInstitutionPenalty` | 1 | Cost of a same-institution pairing. |
| Team history penalty | `teamHistoryPenalty` | 1000 | Cost per previous meeting. |
| Previously saw pullup penalty | `previouslySawPullupPenalty` | 0 | Minimum-cost conflict avoidance: cost per previous pull-up debate when a room mixes brackets. |
| — | `repeatMatchupPenalty`, `institutionClashPenalty` | 1000 / 200 | Legacy, no UI. Used only when the two penalties above are absent. |

### Side allocation

| Setting | Key | Default | Meaning |
| --- | --- | --- | --- |
| Side allocations method | `sideAllocationRule` | `balanced` | `balanced`, `random`, or `preallocated` (two-team; sides set per round on the Draw page). |
| Maximum number of times per side | `maxTimesPerSide` | 5 | Hard limit. A draw that cannot respect it fails and names the room. |
| Maximum allowed side imbalance | `maxAllowedSideImbalance` | 0 | Hard limit on |aff − neg|; 0 = no limit. |
| Side balance penalty | `sideBalancePenalty` | 0 | Minimum-cost conflict avoidance: cost when both teams lean to the same side. |
| Pairing deviation penalty | `pairingDeviationPenalty` | 0 | Minimum-cost conflict avoidance: cost of deviating from the pairing method's ideal. |

### Two-team bracket pairing

| Setting | Key | Default | Options |
| --- | --- | --- | --- |
| Pairing method | `pairingMethod` | `fold` | `fold`, `slide`, `adjacent`, `fold_top_adjacent_rest`, `random` |
| Conflict avoidance method | `conflictAvoidance` | `one_up_one_down` | `one_up_one_down`, `min_cost`, `off` |
| Odd bracket resolution | `oddBracketMethod` | `intermediate_bubble` | `intermediate_bubble`, `intermediate`, `pullup_top`, `pullup_bottom`, `pullup_middle`, `pullup_random`; with preallocated sides also `intermediate1`, `intermediate2` |
| Pullup restriction | `pullupRestriction` | `none` | `none`, `least_pulled`, `lowest_draw_strength_speaks`, `lowest_draw_strength_wins` (pull-up methods only) |
| Pullup penalty | `pullupPenalty` | 0 | **BP only**: cost per previous pull-up when a team would be pulled up. |

See [Rounds and draws](Rounds-and-Draws) for what each option does.

### British Parliamentary

| Setting | Key | Default | Meaning |
| --- | --- | --- | --- |
| BP pullup distribution | `bpPullupDistribution` | `anywhere` | Where teams pulled up into a bracket may go: `anywhere` (WUDC), or only the `top` / `bottom` rooms of the bracket. |
| BP position cost | `bpPositionCost` | `renyi_entropy` | `renyi_entropy` or `sum_squared_deviations`. |
| Rényi order | `renyiOrder` | 1.0 | α for Rényi entropy (1 = Shannon, 0 = Hartley). |
| BP position cost exponent | `bpPositionCostExponent` | 4.0 | Cost is raised to this power. |
| BP assignment method | `bpAssignmentMethod` | `hungarian` | `hungarian` (minimise position cost) or `random` (random positions within brackets). |

### Scheduling and byes

| Setting | Key | Default | Meaning |
| --- | --- | --- | --- |
| Preliminary panels per schedule slot | `preliminaryPanelsPerScheduleSlot` | 1 | Stored but not used by the allocator. |
| Bye team results | `byeTeamResults` | `absent` | `absent`, or `win`: the bye team gets a win/points but no speaker scores. |
| Bye team selection method | `byeTeamSelectionMethod` | `none` | `none`, `lowest_ranked` or `random`: which team sits out when the field does not divide evenly. |

### Draw rule (wizard only)

| Setting | Key | Default | Meaning |
| --- | --- | --- | --- |
| Draw method | `drawRule` | `power_paired` | Default draw type for new rounds: `power_paired`, `random` or `round_robin`. The legacy value `bracket` is treated as `random`. Round 1 of a power-paired tournament is created as random. |

## Round settings (`/config/rounds`)

These act immediately and are not part of the preferences object.

- **Number of preliminary rounds** (0–20, *Update Round Count*). Lowering it cancels the extra rounds; their ballots are kept and they come back if you raise the count again. Elimination rounds are not affected.
- **Feedback by round:** a per-round switch (`Round.feedbackEnabled`).
- **Delete an individual round:** after confirmation, permanently deletes the round with its debates and ballots.

## Standings rules (`/config/standings`)

| Setting | Key | Default | Meaning |
| --- | --- | --- | --- |
| Team ranking precedence | `teamStandingsPrecedence` | format default | Up to 8 metrics, most important first. |
| Extra team metrics | `teamStandingsExtra` | none | Intended as extra columns that are not ranked on. **Currently stored but not displayed**: the standings page shows a fixed set of columns. |
| Speaker ranking precedence | `speakerStandingsPrecedence` | total, then average | Up to 8 metrics. |
| Extra speaker metrics | `speakerStandingsExtra` | none | As above: stored, not yet displayed. |
| Speaker score trim | `speakerTrim` | 0 | Number of lowest scores dropped for the trimmed mean. |

Format defaults and metric definitions: [Standings and metrics](Standings-and-Metrics).

## Public visibility (`/config/visibility`)

| Setting | Key | Default | Meaning |
| --- | --- | --- | --- |
| Public draw display | `publicDraw` | true | Released draws appear on the public page. |
| Public results & scores | `publicResults` | true | Released results appear on the public page. |
| Public standings tab | `publicStandings` | true | Per-round standings on the public page. |
| Public motions page | `publicMotions` | true | Released motions appear on the public page. |
| Public check-in counts | `publicCheckInStatus` | false | Public check-in screen at `/{slug}/checkins/public`. |
| Self check-in from private URLs | `allowSelfCheckIn` | false | Teams and adjudicators can mark themselves available from their portal. |
| Check-in expiry (hours) | `checkInExpiresAfterHours` | 0 | Global check-ins older than this no longer count; 0 = never expire. |

**On the Standings page (Public release panel):** all default to hidden.

| Setting | Key | Meaning |
| --- | --- | --- |
| Team tab | `releaseTeamTab` | Full team tab over completed preliminary rounds. |
| Speaker tab | `releaseSpeakerTab` | Full speaker tab. |
| Replies tab | `releaseRepliesTab` | Reply speaker tab. |
| Break categories | `releasedBreakCategoryIds` | Which generated breaks are public. |
| Participants | `publicParticipants` | Teams with speakers, adjudicators with institutions. |
| Institutions | `publicInstitutionsList` | Institution list. |
| Adjudication core | `publicAdjudicatorCore` | Adjudicators flagged as core. |
| Breaking adjudicators | `publicBreakingAdjudicators` | Adjudicators flagged as breaking. |

See [Public pages and releases](Public-Pages-and-Releases).

## Automatic notifications (Email page)

All off by default. They take effect from the next cloud upload.

| Setting | Key | Sends |
| --- | --- | --- |
| Draw released | `notifyDrawReleased` | Draw to each team (and to adjudicators once panels are revealed). |
| Team points | `notifyTeamPoints` | Running team points after results are released. |
| Ballot receipt | `notifyBallotReceipt` | A receipt to an adjudicator who submits a ballot from their private URL. |

See [Email and notifications](Email-and-Notifications).

## Per-round fields

Some behaviour is set on the round rather than the tournament: draw type, `feedbackWeight` (Allocation page), silent round, division, preformed panels, preallocated sides and seed. See [Rounds and draws](Rounds-and-Draws) and the [Data model](Data-Model).
