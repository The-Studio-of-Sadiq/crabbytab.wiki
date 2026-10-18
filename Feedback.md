# Feedback

Adjudicator feedback is collected from teams and adjudicators, reviewed by the tab room, and blended into adjudicator scores for [allocation](Adjudicator-Allocation). Turn it on with *Enable adjudicator feedback submission* (on by default); the **Feedback** entry then appears in the sidebar.

## Questions

Each submission has an overall score on the feedback scale (default 1–10), optional comments (up to 5,000 characters) and answers to custom questions. Teams and adjudicators have **separate questionnaires** (Configuration → Scoring & ballots). Question types: short text, long text, number scale, yes/no, select one, select many; any can be required.

## Who rates whom

Set by *Feedback path*:

| Path | Adjudicators |
| --- | --- |
| `chairs_to_panel` | The chair rates the other panel members. |
| `two_way` (default) | Chair and panel rate each other. |
| `everyone` | Every adjudicator rates every other adjudicator, and teams. |

Teams may rate any adjudicator on their panel (and other teams only under `everyone`). Nobody rates themselves. Postponed debates take no feedback. Elimination rounds follow *Collect feedback in elimination rounds*, and each round can be switched individually in **Configuration → Round settings**.

## How feedback is submitted

- **Private URLs** (the main route): teams and adjudicators submit from their [portal](Private-URLs-and-Portals). The server checks that both sat in that debate, the path, the score range and the answers. Teams can rate adjudicators only once panels are revealed. These submissions are stored as **confirmed**.
- **Tab room:** manual entry on the Feedback page (confirmed).
- **Data-entry staff:** entered submissions are unconfirmed until reviewed.
- **Paper:** print feedback forms (one per team × panel member) from the print page and enter them by hand.

There is no public, unauthenticated feedback form.

## Reviewing

- **Feedback → Submissions** filters by round, adjudicator, source type, source and status (counted / unconfirmed / ignored). Administrators can **confirm** or **ignore** each submission; ignored feedback stays on record but does not count. Each change is audited.
- **Per-adjudicator page** (`/feedback/adjudicator/{id}`): the role in each round, all feedback received, and the running blended score after each round.
- **Progress panel**: for a selected round, who is expected to give feedback (each team rates the chair; adjudicators per the path) and who has not. Any submission from that source about that target counts as received, even ignored ones.
- **Judge ratings summary**: weighted average, blended score and agreement rate per adjudicator.

## Weighting and scores

*Feedback weighting by source* (Feedback page) sets a multiplier for each pair of source role (team, chair, panellist, trainee) and the rated adjudicator's role; 1 is normal, 0 ignores that source. Only confirmed, non-ignored feedback about adjudicators counts. The weighted average is scaled onto 1–10 and blended with the base/test score using the round's feedback weight; see [Adjudicator allocation](Adjudicator-Allocation#adjudicator-scores).

## Exports

Two administrator-only CSVs: **Feedback CSV** (every submission with source, comments and answers) and **Scores CSV** (base, test, feedback and blended scores using the current round's weight). They contain confidential information; handle them accordingly.

## Privacy

Feedback, scores and comments are never published, never included in the public projection, the API or DebateXML exports (DebateXML carries scores but never comments). Data-entry staff can see who submitted feedback about whom, but not the scores, comments or answers.
