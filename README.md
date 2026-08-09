# SteamOS Playability Dataset

**15,965 Steam games, scored for Valve's SteamOS hardware — Steam Machine, Steam Deck and Steam
Frame — joined with community Proton reports and Steam-declared hardware requirements.**

Open data under [CC BY 4.0](LICENSE) — see [NOTICE.md](NOTICE.md) for scope and upstream credit.
No key, no signup, no rate limit.

```
steamfps-games.csv       4.6 MB   15,965 rows × 33 columns
steamfps-games.jsonl    13.3 MB   same rows, one JSON object per line
steamfps-summary.json    3 KB     pre-computed counts (the numbers cited below)
dataset-meta.json                 vintage, row/column counts, SHA-256 per file
DATA_DICTIONARY.md                every column, and where its value comes from
```

## Why this exists

Each of the four underlying sources is public on its own. **The join is not.** Nobody else holds
Valve's compatibility categories, ProtonDB's community tiers, Steam's declared hardware requirements
and a per-game playability call over the *same* catalogue — which means questions that need two
sources at once have had no answer:

- How many games clear *every* living-room bar at once — runs well, full gamepad support, and
  flawless under Proton?
- How often does the community's Proton verdict disagree with what the hardware can actually push?
- What share of games recommend more RAM or VRAM than the Steam Machine physically has?

## What's in it

| Signal | Coverage | Source |
|---|---|---|
| Steam Machine verdict (Low/Med/High) | 15,965 | **Derived** by us |
| Steam Deck compatibility category | 15,965 | Valve, declared |
| ProtonDB tier + report count | 9,532 | ProtonDB community |
| Controller support level | 7,673 | Valve, declared |
| Recommended RAM | 8,188 | Steam store page |
| Recommended VRAM | 803 | Steam store page |
| Measured Deck frame-rate | 217 | Community measurement |
| Multiplayer / co-op / local co-op | 15,965 | Valve, declared |

A few things it says (all reproducible from the CSV — that's the point):

- **201 of 9,532** ProtonDB-rated games are community-reported **Borked** — they do not run at all
  on the layer every SteamOS device depends on.
- **119 games recommend more than 16 GB of RAM**, and **12 more than 8 GB of VRAM** — above what the
  Steam Machine holds.
- Only **803 of 8,188** games with published requirements state a VRAM figure at all. "Will it fit
  in 8 GB?" usually **cannot be answered from the store page**, which is a finding in itself.
- **1,434 games declare local or split-screen co-op** — the living-room slice, and far smaller
  than the 2,876 that declare co-op of any kind.
- The three per-tier verdict columns agree on all but **3 rows**: the derived
  model reads one compatibility signal per game and cannot split settings tiers. Treat them as one
  verdict unless they differ.

## Load it

```python
import pandas as pd
df = pd.read_csv("steamfps-games.csv")

# Games that clear every living-room bar at once
couch = df[(df.machine_medium == "green") &
           (df.controller_support == "full") &
           (df.protondb_tier == "platinum")]

# Where the community and the hardware disagree
df[(df.machine_medium == "red") & (df.protondb_tier.isin(["platinum", "gold"]))]
```

```sql
-- DuckDB, straight off the file
SELECT protondb_tier, count(*), round(avg(recommended_ram_gb), 1) AS avg_rec_ram
FROM 'steamfps-games.csv'
WHERE protondb_tier <> '' GROUP BY 1 ORDER BY 2 DESC;
```

## Read this before you quote a number

This dataset is useful **because** it is explicit about what it doesn't know. Three rules:

1. **Our verdicts are derived, not measured.** They come from Valve's compatibility data plus a
   [published spec model](https://steamfps.com/methodology) — not from running the game.
   **Not one row carries a *measured* Steam Machine frame-rate**; 6 carry an
   *estimated* one, and `machine_provenance` tells you which is which on every row. Calling a derived
   verdict a benchmark is the single most common way to misuse this data.
2. **Empty is not zero.** An empty `controller_support` means Steam declares no category, not that
   the game lacks a gamepad. An empty `recommended_vram_gb` means the store page is silent. Report
   your denominator.
3. **A ProtonDB tier is not a frame-rate.** Gold means "runs well after tweaks", Platinum "runs out
   of the box". Neither says anything about how fast. We never convert tiers into FPS, and the
   translation doesn't exist.

Coverage is 15,965 games mined from SteamSpy by lifetime owners plus curated recent releases — a
large cross-section of Steam, not all of it. Percentages describe this catalogue.

## Provenance and upstream credit

The **derived** columns are our work. The **declared** columns are facts from Valve's store pages.
The **community** columns are contributed by players through
[ProtonDB](https://www.protondb.com/) and [deck-verified.games](https://deck-verified.games/), and
are reproduced verbatim with their report counts intact so you can judge the sample yourself. If
this dataset is useful to you, those two communities did a large share of the work — credit them
alongside us. `DATA_DICTIONARY.md` names the source of every single column.

## Updates

Regenerated from the live catalogue by
[`scripts/export-dataset.mjs`](https://steamfps.com/state-of-steamos). The vintage of the current
files is in `dataset-meta.json`; the narrative version, always current, is
[The State of SteamOS Compatibility](https://steamfps.com/state-of-steamos).

For live per-game lookups there is a free JSON API — same data, same licence, no key:
[steamfps.com/api](https://steamfps.com/api).

## Cite it

```
SteamFPS. "SteamOS Playability Dataset."
https://steamfps.com/state-of-steamos
```

Corrections are welcome and wanted — open an issue. A wrong verdict we don't hear about stays wrong.

## Licence

[CC BY 4.0](LICENSE) — free to use, including commercially, with attribution.
Scope and upstream sources: [NOTICE.md](NOTICE.md).
