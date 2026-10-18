# Ballots and results

Results are entered as **ballots**. Each debate can have several ballot *versions*; exactly one confirmed, non-discarded version counts. Results are entered on the round's **Results** page (sidebar → round → Results), which lists every debate and opens a ballot entry page per debate.

Relevant settings: [Scoring & ballots](Settings-Reference#scoring--ballots-configscoring).

## Consensus and voting ballots

| | Consensus (`ballotMode: consensus`, default) | Voting (`ballotMode: voting`) |
| --- | --- | --- |
| Formats | All. **BP is always consensus.** | Two-team formats only |
| Sheets | One ballot for the whole panel | One scoresheet per voting adjudicator (chair and panellists; trainees never vote) |
| Winner | Entered: BP ranks 1st–4th, two-team a winner | Each sheet votes for its higher total; the majority wins |
| Speaker scores | As entered | Average of the majority adjudicators' scores (2 decimals) |
| Margin | Own total − opponent total (two-team); BP has none | Averaged over majority sheets, or all sheets with *Margin includes dissenters* |

**Points:** BP 1st = 3, 2nd = 2, 3rd = 1, 4th = 0. Two-team: win = 1, loss = 0. In BP, a team "wins" for the `wins` metric with 2 or more points.

**Voting details.** A voting ballot needs an allocated chair. The speaker order is set on the chair's sheet and copied to the others. Every sheet must have a winner (no tied totals). A tied panel (e.g. 1–1 with an even number of voting adjudicators) is broken by the chair's sheet. The votes each team received are stored on the result. *Fill from private-URL ballots* fills each sheet from the newest ballot that adjudicator submitted from their private URL.

## Validation

A ballot is checked before it is saved:

- **Speeches:** exactly the configured number of substantive speeches per team, in order, by speakers on that team's roster.
- **Scores:** within the minimum and maximum and a multiple of the step. Reply scores use the reply range and half the substantive step.
- **Ranks:** BP needs each rank 1st–4th exactly once; two-team needs one winner.
- **Low-point wins:** unless *Allow low-point wins* is on, a team ranked above another must not have a lower total. For two-team debates a tie on totals is also rejected. (Voting sheets always pick their higher total.)
- **Replies** (two-team, reply scoring on): one reply per side, given by one of the first N−1 speakers.

## Iron-person (ghost) speeches

If a speaker gives two speeches, the ballot is rejected until the extra speech is marked as an **iron-person (ghost) speech**. One speech by that speaker stays counted.

- Ghost speeches never count in the speaker tab.
- They count towards the team total only if *Team score includes ghosts* is on.

## Motion vetoes

With *Record motion vetoes* on, and when the round has more than one motion, each side can record the motion it vetoed. A veto must be one of the round's motions and cannot be the motion that was debated. Vetoes appear in the motion statistics on the Analytics page; they are not public.

## Forfeits

With *Allow forfeits* on (two-team formats only), a debate can be recorded as a forfeit by one side. The other team wins with 1 point; there are no speaker scores and the margin is 0. Forfeits are left out of speaker-score totals and averages and out of motion statistics.

## Byes

A bye debate needs no ballot. With *Bye team results* = `win`, the bye team gets the points and win (BP: 3 points and a first) but **no speaker scores** and no margin; speaker averages ignore the bye. With `absent` (default) a bye adds nothing.

> The bye ballot page currently says a win is awarded "with prior average speaker scores". That text is out of date: the standings code awards no speaker scores.

## Postponed debates

On the Draw page a debate can be marked **postponed** with an optional reason. Postponed debates are left out of standings, feedback and draw history, and they block round completion until resolved.

## Versions, confirming and discarding

Every save creates a new **version** (highest existing version + 1). The ballot history on the entry page lists each version with its status (*Confirmed*, *Discarded*, *Awaiting check*), who submitted it and when, and offers *Edit as new version*, *Confirm* and *Discard*.

- **Confirming** a version discards every other version of that debate, writes the points and totals onto the debate, and marks the debate's result confirmed. A ballot whose teams no longer match the current draw cannot be confirmed (this protects regenerated draws from stale ballots).
- **Saving an unconfirmed version** while a confirmed one exists keeps the confirmed result in force until the new one is confirmed.
- **Discarding the confirmed version** clears the debate's result; it goes back to *draft* if other versions exist, else *none*. You are warned first.
- Confirming a new result or discarding the confirmed one **withdraws the round's published results** (*results* and *team speaks* are unpublished) so nothing stale stays public. Publish again when ready.

Discarded versions stay in the history for audit purposes.

## Double entry

With *Require double-entry ballot verification* on, a ballot needs a second person:

- **Review mode** (default): the first person saves *for checking*. A different person sees the pending version and can *Confirm* or *Discard* it. If they change anything, they can only save a corrected version, which needs yet another check.
- **Blind mode:** the second person re-enters the ballot without seeing the first entry (scores are hidden in the history as well). If both entries match, the result is confirmed. If not, a comparison dialog shows the differences and lets the checker keep the first entry or their own.

The comparison covers the motion, forfeit, vetoes, ranks/winners and every speech (speaker, ghost flag, score), or every sheet for voting ballots.

**Limitations.**
- "A different person" is enforced by the interface using the signed-in account; the underlying command does not re-check it. On a signed-out single device users cannot be told apart, so the check is not applied.
- Ballots submitted by chairs from private URLs are confirmed immediately and **do not go through double entry** (see below).

## Ballots from private URLs

Adjudicators can submit ballots from their [private URL](Private-URLs-and-Portals), if they are the chair or a voting panellist of a debate in the current draw. Teams cannot submit ballots.

- The server checks every side, unique ranks, full rosters in order (plus a reply when enabled), and the score range and step.
- A **chair's** ballot is saved as **confirmed**; a panellist's is saved unconfirmed. Normally the chair's ballot replaces (discards) earlier ballots for that debate.
- If the **tab room has already confirmed** a ballot for the debate, it is locked: the chair's new ballot is stored as an unconfirmed version for the tab room to review, and nothing is discarded.
- Private-URL ballots do not support iron-person speeches, voting sheets, forfeits, vetoes or low-point-win checks; correct those in the tab room.
- Ballot receipts can be emailed automatically (*notifyBallotReceipt*).
- The ballot introduction text is shown on the tab-room entry page and printed ballots, but not on private portals.

Private-URL ballots reach the cloud copy; organisers see them after **Download from cloud**.

## Data-entry staff

[Data-entry staff](Staff-and-Roles) can enter ballots but never confirm them: their uploads are always unconfirmed, they may only overwrite their own unconfirmed ballots, and they can only move a debate from *none* to *draft*. Voting sheets, vetoes and forfeits are not synced from assistants.

## Publishing results

On the Results page:

- **Publish Round Results** and **Publish Team Speaks** are separate switches. Both are disabled until every debate has a confirmed ballot or is a bye. Unpublishing is always allowed.
- Outcomes are public only when the tournament's *Public results & scores* setting is on, the round's results are published, and the round is not silent. Speaker scores also need *team speaks* published (or the round to be covered by a released tab).
- **Silent round:** hides this round's results from the public tab and unpublishes both switches. A released full tab still covers completed silent rounds.

The same rules apply to what teams see on their private portal.

## Completing a round

**Complete Round** (preliminary rounds only) is allowed when the round has a draw, no debate is postponed, and every non-bye debate has a confirmed ballot. It can be reopened at any time.

Completion matters for:

- break-liveness in [adjudicator allocation](Adjudicator-Allocation),
- which rounds the released public tabs cover.

**Standings do not depend on completion:** they are calculated live from confirmed ballots. Elimination rounds are completed by advancing teams (see [Breaks and eliminations](Breaks-and-Eliminations)).
