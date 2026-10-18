# Venues and constraints

## Venues

A venue has a name, **priority** (higher = better room; default 10 on import), optional **category**, **capacity**, and the capabilities **accessible**, **online** and **near tab room**. A venue marked unavailable is never allocated. Import or add venues on **Imports → Venues** ([CSV format](CSV-Formats#venues)).

## Venue requirements

Requirements can be set on **teams**, **adjudicators** and individual **debates** (on the Draw page):

- a required venue **category**,
- a **minimum capacity**,
- **accessible**, **online** or **near tab room**.

When a draw is generated, the requirements of the debate's teams (and their institutions, where set) are combined: the largest capacity wins and the flags add up. Adjudicator requirements are added when adjudicators are allocated. Two different required categories in one debate is an error ("…require incompatible venue categories").

> Institution requirements can be stored, but the institution CSV import does not currently keep them.

## Allocation

Venues are allocated with a Hungarian assignment over available venues: higher brackets and more important debates get higher-priority rooms, subject to the requirements. Byes and postponed debates get no venue.

Errors are explicit, never silent:

- *Not enough available venues: X required, but only Y available.*
- *No available venue meets the requirements for {room}.*
- *Available venues cannot satisfy all debate requirements at the same time…*

On the Draw page you can assign venues by hand; venues that are unavailable, already used or unsuitable are refused, and an existing mismatch is shown in red (*Assigned venue does not meet requirements: …*).

## Limitations

- The venue *checked in* flag is informational; allocation uses *available*.
- There are no venue constraints by time slot or schedule.
