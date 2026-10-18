# Rounds and draws

Draws are generated in the browser by `src/lib/draw/` (entry point `generateRoundDraw`). The algorithms follow Tabbycat's draw generators. This page is the organiser's view; the full algorithmic description, including every difference from Tabbycat, is in [`docs/draw-generation.md`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/docs/draw-generation.md).

## Rounds

The setup wizard creates the preliminary rounds plus the elimination rounds needed for the largest break (Grand Final, Semifinals, Quarterfinals, Octofinals, Double/Triple Octofinals; further rounds are named *Elimination N*). You can also:

- add a round from the top bar (**Add New Round**: name, abbreviation, stage);
- change the number of preliminary rounds in **Configuration → Round settings** (lowering it *cancels* rounds and keeps their ballots; raising it restores them first);
- delete a round (permanently removes its debates, ballots and feedback, and unassigns its motions).

Cancelled rounds are ignored by standings, completion and the public pages.

### Round lifecycle

| Step | Where | Effect |
| --- | --- | --- |
| Generate draw | Draw page | Draw status becomes *draft*, adjudicators are hidden, the random seed is recorded. |
| Allocate adjudicators and venues | Allocation / Draw page | Changing an allocation hides revealed adjudicators again. |
| **Release Draw to Public** | Draw page | Toggles the draw between *draft* and *confirmed* (= published). Teams see the draw on their portal; the public page shows it if *Public draw* is on. |
| **Reveal Adjudicators** | Allocation page | Panels become visible to the public and to teams. |
| Release motions | Motions page | Motions are released one at a time (*Publish this motion?*). |
| Enter and confirm ballots | Results | See [Ballots and results](Ballots-and-Results). |
| Publish results / team speaks | Results | Separate switches. |
| Complete round | Results | Preliminary rounds only. |

All of these change the local working copy. They reach the public pages and participants after you **Upload**.

> Known limitation: the round also has a `motionsReleased` flag with no control in the interface. Private team portals and data-entry staff check that flag, so released motions do not currently appear there; they do appear on the public page and projector.

### Divisions

If teams were imported with divisions, the Draw page lets you restrict a round to one division ("This round will draw only teams in the selected division"). There are no per-division standings.

## Draw types

| Draw type | Formats | Notes |
| --- | --- | --- |
| **Random** | All | Two-team: shuffled, then (unless conflict avoidance is off) paired by minimum-cost matching over history and institution clashes. BP: institutions spread across rooms, positions balanced. |
| **Power-paired** | All | Brackets by wins (two-team) or points (BP). Round 1 of a power-paired tournament is created as random. Before any results, power pairing behaves as random. |
| **Seeded** | Two-team | One bracket ordered by each team's seed (set on the Draw page); every team needs a seed. |
| **Round robin** | All | |
| **Manual** | All | Build the draw yourself. |
| **Elimination** | All | Generated from the break; see [Breaks and eliminations](Breaks-and-Eliminations). |

The legacy draw rule `bracket` is treated as random.

## Reproducibility

Every random choice (shuffles, random pull-ups, tie-breaks, bye selection) uses one seeded random source. The seed is stored on the round and in the audit log, so the same inputs and seed reproduce the same draw. Teams with equal standings (and teams with no standing yet) are ordered randomly using that seed.

## Two-team power pairing

1. **Odd brackets** (*Odd bracket resolution*): pull a team up from the next bracket (`pullup_top`, `pullup_bottom`, `pullup_middle`, `pullup_random`), or form intermediate brackets (`intermediate`), optionally with bubble-up/bubble-down swaps to remove clashes (`intermediate_bubble`, default). *Pullup restriction* can limit pull-up candidates to the least-pulled-up teams or the lowest draw strength.
2. **Pairing** within a bracket (ten-team examples): fold 1 v 10 (default), slide 1 v 6, adjacent 1 v 2, random, or fold at the top and adjacent elsewhere.
3. **Conflict avoidance:** `one_up_one_down` (default; swaps second teams between adjacent rooms where that removes clashes), `min_cost` (exact minimum-weight matching per bracket using the team history, institution, side-balance, pull-up and pairing-deviation penalties), or `off`.
4. **Sides:** see below.

Pulled-up teams are marked on the debate and counted by the `pullups` standings metric (fewer is better).

## BP power pairing

Tabbycat's Hungarian BP draw: brackets by team points are completed to multiples of four from the bracket below; then a single Hungarian assignment of teams to (room, position) minimises position imbalance (Rényi entropy or sum of squared deviations, raised to an exponent) plus `pullupPenalty` × previous pull-ups. *BP pullup distribution* decides whether pulled-up teams may go to any room of the bracket (WUDC) or only its top/bottom rooms. With *BP assignment method* = random, positions are random within brackets.

BP power pairing does not consider institution or history clashes (as in Tabbycat and WUDC rules).

## Side allocation

- **Balanced** (default): the team that has been affirmative more often goes negative; ties are decided by the seeded random source.
- **Random.**
- **Preallocated** (two-team only): set each team's side for the round on the Draw page. The odd-bracket methods `intermediate1` / `intermediate2` and the pull-up methods resolve brackets with too many teams on one side. Missing or uneven allocations are reported, not guessed.

*Maximum times per side* and *Maximum allowed side imbalance* are **hard limits**: if neither side fits, the draw fails and names the room.

## Byes

When the field cannot be split into full rooms, *Bye team selection method* (`lowest_ranked` or `random`) chooses who sits out; with `none` the draw needs a full field. The bye result (`absent` or `win`) is set in *Bye team results*. A bye win never awards speaker scores.

## Availability

Only teams available for the round are drawn (see [Check-ins and availability](Check-ins-and-Availability)). A team with no check-in record at all counts as available.

## Regenerating a draw

You can regenerate a draft or published draw.

- **No results yet:** you confirm that the existing draw will be overwritten.
- **The round has ballots:** you are warned that regenerating will **discard** them ("they stay in each ballot's history but will no longer count"). Only do this if the round has not been debated as drawn. The discarded ballots are marked *discarded by draw regenerated*.
- Each generation creates debates with new ids, so old ballots can never attach to new pairings; standings and break advancement also ignore ballots whose teams do not match the debate.
- The replaced debates are queued for deletion from the cloud copy at the next **Upload**. See [the recovery path](Backups-Restore-and-Cloud-Sync#regenerated-draws-and-the-upload-to-cloud-recovery-path) if a cloud update is interrupted.

## Editing a draw

The Draw page supports drag-and-drop editing of teams and venues, marking debates as postponed, editing a debate's venue requirements, and exporting the draw as CSV. Manual venue assignment refuses unavailable, occupied or unsuitable venues.

## Limitations

- `one_up_one_down` and `intermediate_bubble` are local rules and may leave clashes a different pairing would avoid.
- In `min_cost`, rematches are a weighted penalty, not forbidden.
- Seeded draws and preallocated sides are two-team only.
- Large BP draws run the O(n³) Hungarian algorithm on the main thread (not yet in a Web Worker).
- Tabbycat's whole-draw "minimum cost matching including pull-ups" generator is not implemented.
