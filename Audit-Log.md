# Audit log

CrabbyTab records significant actions — draws (with their random seed), allocations (with any remaining clashes), ballot saves/confirmations/discards, feedback review, break generation, releases, email sends, venue changes, backup restores — as **audit events** with time, actor, category and summary.

## Viewing

**Info → Audit log** (`/{slug}/audit`, tournament administrators) lists the events. Events are stored with the tournament and uploaded with it; in the cloud they are **append-only** (the rules forbid editing or deleting them, and an event must name its real author).

## Publishing a verifiable log

The **Release** action on the audit page publishes the cloud copy of the log (so **upload first**; the page reminds you):

- Only the sequence, timestamp, category, action, summary and hashes are published — never the details.
- Events are **hash-chained**: each hash is SHA-256 of `crabbytab-audit-v1`, the previous hash and the event, starting from 64 zeros.
- Up to 5,000 events per release.

The public page `/{slug}/audit/public` downloads the released log and **verifies the chain in the visitor's browser**, so anyone can check that the published history has not been altered after release.

## Limitations

- The chain proves the released log is internally consistent; it cannot prove that events were never left out before release.
- Global administrators can technically bypass the append-only rule at the database level.
- The local audit log is not paged, so very large tournaments keep the whole log in the browser.
