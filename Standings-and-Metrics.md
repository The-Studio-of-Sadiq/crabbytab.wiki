# Standings and metrics

The **Standings** page (sidebar → Info → Standings) shows team, speaker and (for formats with replies) reply standings. Code: `src/lib/standings/`.

## What counts

- Only **preliminary**, non-cancelled rounds. Elimination rounds never count.
- Only **confirmed**, non-discarded ballots whose teams match the debate's current teams.
- Postponed debates are skipped.
- Byes count only if *Bye team results* = win (points and a win, no speaker scores).

Standings are **live**: they do not wait for a round to be completed or released. (Public tabs are different; see [Public pages and releases](Public-Pages-and-Releases).) Missing results are not zeros: a team without a result in a round simply has no result for it.

## Team metrics

| Metric | Id | Meaning |
| --- | --- | --- |
| Wins | `wins` | Debates won (BP: 1st or 2nd). |
| Points | `points` | Team points (BP 3/2/1/0; two-team 1/0). |
| Total speaker score | `speaks_sum` | Sum of team totals (forfeits excluded). |
| Average total speaker score | `speaks_avg` | Per round actually spoken. |
| Average individual speaker score | `speaks_ind_avg` | Per speech. |
| Speaker score standard deviation | `speaks_stddev` | Population SD of team totals; **lower ranks higher**. |
| Total / average margin | `margin_sum` / `margin_avg` | Two-team only; byes excluded from the average. |
| Draw strength by wins | `draw_strength_wins` | Sum of opponents' wins. |
| Draw strength by speaks | `draw_strength_speaks` | Sum of opponents' speaker scores. |
| Firsts / seconds / thirds | `firsts` / `seconds` / `thirds` | BP placings. |
| Pull-ups | `pullups` | Times pulled up; **fewer ranks higher**. |

## Speaker metrics

| Metric | Id | Meaning |
| --- | --- | --- |
| Total | `speaks_sum` | Sum of substantive speeches (ghost speeches excluded). |
| Average | `speaks_avg` | |
| Standard deviation | `speaks_stddev` | Lower ranks higher. |
| Trimmed mean | `speaks_trimmed_mean` | Drops the `speakerTrim` lowest scores (only if the speaker has more scores than that). |
| Number of speeches | `speeches_count` | |
| Reply total / average | `reply_sum` / `reply_avg` | |

## Precedence (tie-breaking order)

Set in **Configuration → Standings rules**; at most 8 metrics, most important first. Defaults:

| Standings | Default precedence |
| --- | --- |
| BP teams | Points → Total speaker score → Firsts → Seconds → Thirds |
| Two-team teams | Points → Total speaker score → Total margin |
| Speakers | Total → Average |

Metrics that do not apply to the format (margins in BP, placings in two-team) are greyed out. Team precedence is also the ranking used to form power-paired brackets and break order.

**Ties:** teams or speakers equal on every precedence metric share a rank (1, 1, 3). Within a shared rank they are listed alphabetically. Draw generation orders tied teams randomly with its seed; the break takes them in listed order.

## The page

- Team table: rank, team, institution, points, total and average speaks, then BP placings or two-team wins and margin, and per-round results (pulled-up rounds and byes are marked).
- Speaker table: rank, name, categories, team, institution, speeches, total, average, per-round scores. Every roster speaker appears, even without speeches.
- Replies table (two-team formats with replies).
- **Export CSV** of the open table, and print.
- The **Public release** panel (administrators) for public tabs, breaks and lists.

## Limitations

- *Extra team/speaker metrics* can be configured but are not displayed yet; the columns above are fixed.
- The category filter compares speaker categories with break-category ids, so filtering speakers by category only works if those values coincide. There are no per-division standings.
- Who-beat-whom and votes-carried metrics are not implemented.

## Analytics

The **Analytics** page (sidebar → Info → Analytics) shows ballot completion per round, a speaker score histogram, side balance (average points and win rate per side/position), and a motion balance table (debates, wins per side, vetoes when recorded, and a χ² p-value with a *low expected count* warning). The histogram currently uses fixed 68–84 bins and includes every confirmed ballot.
