# API and tokens

CrabbyTab has a small **read-only** integration API for draws, for example to drive a custom display or a bot.

## Tokens

Account menu → **API Access** (`/{slug}/api`, tournament administrators):

- Create a token with a name (1–80 characters) and a scope:
  - **`read:public`** — released draws only (and only if *Public draw* is on); panels only once revealed.
  - **`read:draws`** — every non-cancelled round's draw, including unreleased drafts and panels.
- The secret (`ct_live_` + 64 hex characters) is shown **once**. Copy it then; only its SHA-256 hash is stored.
- Revoke a token from the list at any time. Revocation is immediate.

There are no write scopes. Neither scope returns emails, private URL credentials, ballot scores or feedback. Store tokens like passwords; `read:draws` exposes unreleased draws.

## Endpoint

```
GET /api/v1/tournaments/{slug}/draws?roundSeq={n}
Authorization: Bearer ct_live_…
```

`roundSeq` is optional (a positive integer); without it, all rounds visible to the scope are returned.

Response:

```json
{
  "tournament": { "id": "…", "name": "…", "shortName": "…", "slug": "…", "format": "bp" },
  "rounds": [ { "id": "…", "seq": 1, "name": "Round 1", "stage": "preliminary", "drawStatus": "confirmed" } ],
  "debates": [
    {
      "id": "…", "roundId": "…", "roundSeq": 1, "roomRank": 1, "bracket": 0, "venue": "Room A",
      "teams": { "OG": { "id": "…", "name": "…", "side": "OG" } },
      "adjudicators": { "chair": { "id": "…", "name": "…" }, "panellists": [ { "id": "…", "name": "…" } ], "trainees": [] }
    }
  ]
}
```

`adjudicators` is `null` when panels are not visible to the scope. Postponed debates and deleted records are left out. Responses are `Cache-Control: no-store`.

Errors: `401` (missing, invalid or revoked token), `400` (bad `roundSeq`), `404` (unknown tournament or round), `503` (server error).

Example:

```sh
curl -H "Authorization: Bearer $CRABBYTAB_TOKEN" \
  "https://your-site.example/api/v1/tournaments/my-open/draws?roundSeq=3"
```

The API reads the **cloud copy**, so it reflects the tab room after an Upload.

## OpenAPI

The machine-readable description is at **`/api/openapi.json`** (OpenAPI 3.1).

## Limitations

- Only draws are available; there are no results, standings or participant endpoints.
- The v1 endpoint has no rate limiting of its own; rely on your hosting limits and keep tokens private.
- The token list has a *last used* column that is not filled in yet.
- The OpenAPI document lists a `403` response that the endpoint does not currently return.
