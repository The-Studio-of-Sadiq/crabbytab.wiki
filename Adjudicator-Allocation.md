# Adjudicator allocation and preformed panels

The **Allocation** page (sidebar → round → Allocation, administrators) assigns adjudicators to the round's debates automatically and lets you adjust panels by hand. The code is in `src/lib/draw/allocator.ts`, `src/lib/feedback/scores.ts` and `src/features/tournament/application/allocation.ts`; [`docs/adjudicator-allocation.md`](https://github.com/The-Studio-of-Sadiq/crabbytab/blob/beta/docs/adjudicator-allocation.md) has the exact formulas.

Allocation is a **heuristic**: it finds a good allocation, not a proven optimum.

## Adjudicator scores

- **Pre-feedback score:** the test score if set, otherwise the base score (1–10).
- **Feedback average:** weighted average of counted feedback (confirmed and not ignored), mapped from the feedback scale onto 1–10. Weights come from *Feedback weighting by source* on the Feedback page.
- **Blended score:** `(1 − w) × pre-feedback + w × feedback average`, where `w` is the round's **feedback weight** (0–1, edited on the Allocation page). Without a usable weight the blend falls back to 0.6. Adjudicators without counted feedback keep their pre-feedback score.

> New rounds start with feedback weight **1**, so as soon as an adjudicator has counted feedback it *replaces* their base/test score. Lower the weight if base scores should keep influence.

## Who is allocated

- Adjudicators available for the round (unless *Skip adjudicator check-ins* is on).
- Only adjudicators scoring at least *Minimum adjudicator score to vote* (default 1.5) get voting seats.
- Trainees are added after voting panels unless *No trainee adjudicators* is on; *No panellist adjudicators* allocates chairs only.

## How the allocator works

1. **Debate priority** combines the bracket, break liveness (from completed rounds), manual importance (0–10, editable per debate) and, with less weight, venue priority.
2. **Preformed panels** are placed first, as whole units, if *Allocate preformed panels as a unit* is on and the round has panels (see below).
3. **Panel sizes** (*panel sizing* on the Allocation page):
   - *Same size everywhere* (`fixed`, default): every debate gets the chosen size; seats that cannot be filled are dropped from the lowest-priority debates first.
   - *Larger in priority rooms* (`by_priority`): every debate gets a chair, then panels grow to 3, 5, … (odd sizes, up to the maximum) in priority order while adjudicators remain.
4. A **Hungarian assignment** fills seats, with costs for strength mismatch (*Importance mismatch penalty*), team conflicts (*Adjudicator conflict penalty*) and teams already judged (*Adjudicator history penalty*, soft).
5. A **local search** then reduces adjudicator–adjudicator conflicts and repeated co-panelling (bounded at 50 passes / 4,000,000 evaluations so large tournaments stay responsive).
6. **Trainees** go, lowest-scored first, to the debate with the lowest conflict cost, then fewest trainees, then lowest priority.
7. The strongest panel member without a team clash becomes **chair**.

Every remaining clash is listed on the result and in the audit log. Penalties are used exactly as configured; a low conflict penalty can let a conflict through (and is reported), and 0 turns that check off. With the defaults, a single conflict always costs more than any strength mismatch.

**Strategies.** `crabbytab_v1` (default) matches each seat to the score its rank should hold; `panel_average` matches the panel's average to the debate priority.

## Conflicts

Conflicts are stored on each adjudicator:

- **institution** — their own institution is added automatically on import (unless independent); extra institutions can be declared;
- **personal** — with a specific team;
- **adjudicator** — with another adjudicator.

Edit them in the adjudicator's edit dialog in the participant directory (Imports → Adjudicators): *Team conflicts*, *Adjudicator conflicts* and *Other institution conflicts*. Conflicts are never shown publicly.

## Preformed panels

Preformed panels let the adjudication core build panels before the draw exists (the *Preformed panels* link on the Allocation page, `/{slug}/allocation/panels`).

- A panel has an optional chair, panellists, trainees and an importance (0–10).
- When allocating with *Allocate preformed panels as a unit*, panels are ranked by importance and then average voting score, and the i-th panel is steered to the i-th highest-priority debate. Members' team conflicts and history still add cost.
- Members unavailable this round are left out; a panel with no available voting member is not placed.
- The adjudicator CSV import accepts a `preformed_panel_id` column.

## Manual adjustment

After auto-allocation you can move adjudicators between debates and roles by hand. Changing an allocation hides revealed adjudicators again, so reveal once you are done. Use **Reveal Adjudicators** to publish panels to teams and the public page (after Upload).

## Venues

Venues can be allocated from the same workflow; see [Venues and constraints](Venues-and-Constraints).

## Limitations

- Allocation runs on the main thread (not in a Web Worker).
- Diversity (gender/region) is recorded and shown as badges, but is not an allocation constraint.
- `preliminaryPanelsPerScheduleSlot` is stored but unused.
