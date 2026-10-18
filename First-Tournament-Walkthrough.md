# First tournament walkthrough

A complete run through a small tournament, from setup to the final. It assumes CrabbyTab is [deployed](Deploying-to-Vercel-and-Firebase) and you are a global administrator. Screens and button positions may change as the interface is redesigned; the steps stay the same.

> **Golden rule:** your work is saved in this browser. Press **Upload** in the top bar after every important step (draw, allocation, release, batch of results) so the cloud copy, public pages, portals and other staff see it.

## Before the tournament

1. **Create the tournament.** `/tournaments` → *Create a new tournament*. Choose the format, scoring, number of rounds, break categories and public settings ([details](Tournament-Setup-and-Formats)). Choose the URL slug carefully; it cannot change.
2. **Review settings.** Configuration → Draw rules, Scoring & ballots, Standings rules, Public visibility. The defaults follow Tabbycat's ([Settings reference](Settings-Reference)).
3. **Break categories.** On the Break page, check the categories and add any (ESL, Novice…) before importing teams.
4. **Import participants** ([how](Participants-and-Imports)): institutions → teams → adjudicators → venues → motions. Try the files in `testdata/` first if you are rehearsing.
5. **Check adjudicators.** Set base scores, conflicts, trainees, and the *adjudication core* / *breaking* flags.
6. **Upload** for the first time. This creates the cloud copy and reserves the slug.
7. **Staff.** Imports → Assistants: add tournament administrators and data-entry staff by email (accounts must exist).
8. **Private URLs.** *Ensure All Credentials Assigned*, then print QR slips or email the links ([how](Private-URLs-and-Portals)). Upload.
9. **Export a backup** (account menu) and keep it somewhere safe.

## Each preliminary round

1. **Availability.** Mark absent teams and adjudicators (everyone is available by default), or let participants self check-in.
2. **Draw.** Generate the draw on the Draw page. Review flags, swap teams if needed, mark postponed debates. The seed is recorded for reproducibility.
3. **Allocate adjudicators** (and venues) on the Allocation page. Check the reported clashes; adjust by hand.
4. **Release.** *Release Draw to Public*, then *Reveal Adjudicators*. **Upload.** Use the Display page on the projector.
5. **Motions.** Release the round's motion(s) when announced; use the Display page's motion reveal. **Upload.**
6. **Results.** Adjudicators submit ballots from their portals, or the tab room enters paper ballots on the Results page. Confirm each ballot (a second person checks them if double entry is on). **Download** / reload to pick up portal ballots.
7. **Publish** results and team speaks if appropriate (not for silent rounds), then **Complete Round**. **Upload.**
8. **Feedback.** Review submissions and check the progress panel; adjust the next round's feedback weight if needed.
9. **Back up.**

## The break

1. After the last preliminary round, review standings.
2. On the Break page, set overrides (withdrawn, ineligible, coin tosses) and **Generate Break** for each category, highest priority first.
3. Release the break and, when appropriate, the team/speaker tabs from the **Public release** panel on the Standings page. **Upload.**

## Elimination rounds

1. Generate the elimination draw (seeded brackets; partial eliminations give top seeds a bye).
2. Allocate panels, release, enter and confirm ballots as before.
3. **Proceed to Next Round** advances the winners and activates the next round.

## Afterwards

- Release the full tabs, participants and adjudicator lists.
- Release the audit log for transparency.
- Export a final JSON backup and a DebateXML archive.
