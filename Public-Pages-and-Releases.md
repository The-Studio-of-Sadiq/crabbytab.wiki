# Public pages and releases

Every tournament has a public site at **`/{slug}/public`** (linked as *Public Tab* in the top bar) and a projector view at `/{slug}/display` ([Printing and display](Printing-and-Display)). Nobody needs an account to view them.

## How publishing works

Public pages never read live tournament data. When an administrator **uploads**, the browser asks the server to rebuild a sanitised **public projection** from the cloud copy and store it in `publicViews/{slug}`; this is skipped when nothing public changed. **Republish Public Pages** (account menu) forces a rebuild. The projection is served through a cache (see [Deploying](Deploying-to-Vercel-and-Firebase#staying-inside-the-spark-read-budget)); open public pages check for a new version every 45 seconds.

So a release is visible to the public only after: **(1)** you release it, **(2)** you Upload, **(3)** the page picks up the new version (up to about a minute).

## What can be released

| Public tab | Shown when | Contents |
| --- | --- | --- |
| **Draw** | *Public draw* on and the round's draw released (*Release Draw to Public*) | Pairings and venues; panels only after *Reveal Adjudicators* |
| **Results** | *Public results* on, the round's results published, round not silent | Outcomes; speaker scores also need *team speaks* published |
| **Standings** | *Public standings* on and at least one non-silent round with results and team speaks published | Team standings over those rounds |
| **Motions** | *Public motions* on and the motion released | Text, info slide, per-motion side results from released ballots |
| **Team / Speaker / Replies tab** | Released in the Public release panel | Full tab over **completed** preliminary rounds' confirmed ballots, silent rounds included |
| **Break** | That category released in the Public release panel | The generated break for the category |
| **Participants** | *Participants* released | Every team with speaker names; every adjudicator with institution |
| **Institutions** | *Institutions* released | Name, code, region (team/adjudicator counts only if participants are also public) |
| **Adjudication core** / **Breaking adjudicators** | Each list released | Adjudicators flagged core / breaking (set in the adjudicator's edit dialog) |

All list and tab releases default to **hidden**. The **Public release** panel is on the Standings page (administrators).

Unpublishing works the same way: switch it off and Upload.

## What is never public

Emails, private URL keys, passcodes, conflicts, base/test scores, feedback, break overrides (remarks), unreleased motions, vetoes, and the `adjCore`/`breaking` flags until their list is released. Teams outside the draw and released breaks are only included when the participants list is released. Unreleased break decisions are redacted from every team.

## Silent rounds

Marking a round **silent** (Results page) hides its outcomes from the public results and standings and unpublishes its result switches. A released full tab still includes completed silent rounds — release the tabs only after the break.

## Public audit log

`/{slug}/audit/public` shows a released, hash-chained audit log; see [Audit log](Audit-Log).

## Public check-in counts

See [Check-ins and availability](Check-ins-and-Availability#public-check-in-status).

## Limitations

- Releases depend on Upload; there is no live push to the public.
- Veto statistics are not public.
- There is no public ballot or feedback submission (Tabbycat's non-private mode); use [private URLs](Private-URLs-and-Portals).
