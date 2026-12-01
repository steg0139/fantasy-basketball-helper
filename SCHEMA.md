# league.json schema

This file is produced by `puller/pull_league.py` (pulled from Yahoo) and consumed by
`index.html` (the keeper calculator). The draft results and end-of-season rosters come
from Yahoo and should never be hand-edited. Traded pick inventory for next season is the
only data entered by hand, and that lives in the browser (localStorage), not in this file.

```json
{
  "meta": {
    "leagueKey": "428.l.123456",
    "leagueName": "My Hoops League",
    "season": 2026,
    "nextSeason": 2027,
    "rounds": 15,
    "faCostStartRound": 11,
    "generatedAt": "2026-12-01T00:00:00Z",
    "rostersAsOf": "2026-12-01"
  },

  "teams": [
    {
      "teamKey": "428.l.123456.t.1",
      "teamId": "1",
      "name": "Team Awesome",

      "roster": [
        { "playerId": "5583", "name": "Nikola Jokic" }
      ],

      "pickInventory": {
        "1": 1, "2": 0, "3": 2, "4": 1, "5": 1, "6": 1, "7": 1, "8": 1,
        "9": 1, "10": 1, "11": 1, "12": 1, "13": 1, "14": 1, "15": 1
      }
    }
  ],

  "draft": {
    "5583": { "name": "Nikola Jokic", "round": 1, "pick": 3 }
  }
}
```

## Field notes

- `meta.rounds` — total draft rounds (15 for this league). Sets the bottom bound for
  FA cost bumping and the default pick inventory (1 pick per round, rounds 1..rounds).
- `meta.faCostStartRound` — the first (cheapest) FA keeper tier. 1 FA = this round,
  2 FAs = this round and one above, etc. (11, then 10, then 9...).
- `teams[].roster` — the team's end-of-season roster. These are the keeper-eligible
  players. Each entry references a `playerId` that may or may not appear in `draft`.
- `draft` — map of `playerId -> { name, round, pick }` for every player taken in the
  draft. Ownership is irrelevant for keeper cost; what matters is the round a player was
  drafted. A rostered player **not** present in `draft` was an undrafted free-agent add
  and uses the FA cost tiers.

## Derived (not stored here)

- **Base keeper cost** for a drafted player = `draftRound - 1`.
  A player drafted in round 1 has base cost "round 0", which is not keepable.
- **Base keeper cost** for an FA = assigned from `faCostStartRound` downward as more
  FAs are kept (handled by the calculator, since it depends on the chosen keeper set).
- **`teams[].pickInventory`** (optional) — the team's actual draft picks for next
  season after trades, as a `round -> count` map. A team may own 0, 1, or several picks
  in a round. If present, the page pre-fills each team's inventory from this; otherwise
  it falls back to one pick per round. Each person can still override their own team's
  inventory in the UI (saved to their localStorage, keyed by `teamKey`); overrides are
  highlighted and reset to this recorded inventory.
- `meta.pickInventorySeason` (optional) — the season the `pickInventory` picks are for
  (normally `nextSeason`).
- `meta.rostersAsOf` (optional) — date (`YYYY-MM-DD`) the rosters were captured. When
  present, the page shows a "Rosters as of <date>" note so managers know rosters are
  provisional and may change.
