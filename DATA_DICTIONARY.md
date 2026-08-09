# Data dictionary

One row per game, 33 columns, 15,965 rows. Every column below names **where the value comes from**,
because that is the difference between a number you can cite and a number you cannot.

## The provenance rule (read this first)

This dataset mixes three kinds of value, and conflating them is the fastest way to publish something
wrong:

| Kind | Meaning | Columns |
|---|---|---|
| **Declared** | Valve states it on the Steam store page. A fact about the listing. | `deck_category`, `controller_support`, `recommended_ram_gb`, `recommended_vram_gb`, `coop`, `local_coop`, `pvp`, `genres` |
| **Community** | Players reported it. Real-world, uneven sample size — always read the accompanying report count. | `protondb_*`, `deck_fps`/`deck_reports`, `machine_fps`/`machine_reports` (when the matching `*_provenance` says so) |
| **Derived** | **Our** inference from declared data plus a published spec model. **Not a benchmark.** | `machine_low/medium/high`, `deck_verdict`, `frame_*` |

**A frame-rate column tells you nothing on its own — read it together with the matching
`*_provenance` column.** `machine_fps` is populated for 6 games and every one of
them is *estimated*; **not a single row carries a measured Steam Machine frame-rate**. On the Deck
side all 217 populated rows are genuine community measurements. Our verdicts describe expected
playability, not measured performance. Treat a derived verdict as an opinion with a documented
method — [steamfps.com/methodology](https://steamfps.com/methodology) — not as a test result.

## Columns

### Identity

| Column | Type | Source | Notes |
|---|---|---|---|
| `appid` | int | Steam | **Negative values are ours**: highly-anticipated titles with no Steam listing yet get a synthetic negative id so they can carry a row. Filter `appid > 0` for real Steam apps. |
| `slug` | string | SteamFPS | Stable URL key. One game with the slug `constructor` exists — if you build a dict keyed by slug in JS, use `Object.hasOwn`. |
| `title` | string | Steam | As listed on Steam, including punctuation and capitalisation. |
| `release_year` | int \| empty | Steam | Year only. Empty when Steam gives no date. |
| `unreleased` | bool | Steam | `true` when Steam marks it coming-soon. These rows carry `unknown` verdicts by design — we never guess for a game nobody can run. |
| `popularity_rank` | int | SteamSpy | Rank by lifetime owners at ingest. Lower is more popular. Not a quality signal. |
| `genres` | string | Steam | Pipe-separated (`Action\|RPG`). Empty for region-locked titles Steam won't describe. |

### Steam Machine (derived)

| Column | Type | Source | Notes |
|---|---|---|---|
| `machine_low`, `machine_medium`, `machine_high` | enum | **Derived** | `green` / `yellow` / `red` / `unknown`, per settings tier. `unknown` means we had no signal strong enough to call it — it is not a soft "no". **They agree on all but 3 rows** (see below). |
| `machine_resolution` | string | Derived | The tier's target resolution, e.g. `1080p`. |
| `machine_provenance` | enum | SteamFPS | `derived` on generated rows, `estimated` on hand-authored ones, `community` where player submissions landed. **This is the column that tells you how much weight a verdict or frame-rate can bear.** |
| `machine_fps` | int \| empty | Varies — see `machine_provenance` | A representative frame-rate where we hold one (6 rows, all currently **estimated** on hand-authored entries). Empty everywhere else, which is the honest state of Steam Machine measurement today. |
| `machine_reports` | int \| empty | Community | How many submissions back that number, when it came from submissions. **1 report is an anecdote.** |

### Steam Deck

| Column | Type | Source | Notes |
|---|---|---|---|
| `deck_category` | enum | **Steam (declared)** | Valve's own badge: `verified` / `playable` / `unsupported` / `unknown`. The most authoritative column in the file. |
| `deck_verdict` | enum | Derived | Our green/yellow/red call at the Deck's native 800p. |
| `deck_provenance` | enum | SteamFPS | `community` where a real measurement landed, `derived` otherwise. |
| `deck_fps` | int \| empty | **Community** | Real measured frame-rate from deck-verified.games. Populated for 217 games — the rest genuinely have no community measurement. |
| `deck_reports` | int \| empty | Community | Sample size behind it. Read it before quoting the FPS. |

### Steam Frame (VR)

| Column | Type | Source | Notes |
|---|---|---|---|
| `frame_native_status` | enum | Derived | Whether the title runs natively in VR. Mostly `unknown` — VR support is poorly declared on Steam. |
| `frame_game_type` | enum | Derived | `flatscreen` or a VR type. Most of the catalogue is flatscreen. |
| `frame_streamed_from` | enum | Derived | Which device would stream it to the headset. |

### ProtonDB (community)

| Column | Type | Source | Notes |
|---|---|---|---|
| `protondb_tier` | enum | **ProtonDB** | `platinum` / `gold` / `silver` / `bronze` / `borked`. Shown verbatim; we never convert a tier into an FPS number, and neither should you — a tier says whether it *runs*, not how fast. |
| `protondb_reports` | int | ProtonDB | Number of community reports. Populated for 9,532 games. |
| `protondb_confidence` | enum | ProtonDB | ProtonDB's own confidence in the tier. |

### Steam-declared hardware & features

| Column | Type | Source | Notes |
|---|---|---|---|
| `controller_support` | enum \| empty | **Steam (declared)** | `full` / `partial`. **Empty means Steam declares no controller category at all — it does not mean "no controller support."** |
| `recommended_ram_gb` | int \| empty | **Steam (declared)** | Parsed from the store page's recommended requirements. The Steam Machine has 16 GB. |
| `recommended_vram_gb` | int \| empty | **Steam (declared)** | Only when the store page states VRAM explicitly — under 800 games do. We never infer VRAM from a GPU model name, because ranking GPU names is guesswork. The Steam Machine has 8 GB. |
| `coop`, `local_coop`, `pvp` | bool | **Steam (declared)** | From Valve's multiplayer category ids (co-op 9/38/39, local co-op 39/24, PvP 36/49). |

### Links

| Column | Type | Notes |
|---|---|---|
| `steam_url` | string | Empty when `appid` is negative (no Steam listing). |
| `steamfps_url` | string | The per-game page, always populated. |

## Known limitations

- **The three Machine tiers almost never carry independent information.** Only
  **3 of 15,965 rows** differ across Low/Medium/High — all of them
  hand-authored entries. Every derived row is all-green, all-red or all-unknown.
  The derived model reads Steam's SteamOS compatibility category, which is a single per-game signal,
  so it cannot currently distinguish settings tiers; the columns exist because measured and
  community-submitted data *is* per-tier and will populate them unevenly as it arrives. **Do not
  present the three columns as if they were three separate measurements.** If you want one verdict
  per game, take any one of them.

- **Coverage is not all of Steam.** 15,965 rows mined from SteamSpy by lifetime owners, plus curated
  hot titles. Percentages here describe *this catalogue*, not the Steam store.
- **Sparsity is real and load-bearing.** Fewer than one game in ten states VRAM; only 217 carry a
  measured Deck frame-rate. Any analysis that silently drops empty cells will overstate its own
  precision — report the denominator.
- **Duplicate games exist upstream.** Steam sometimes lists the same game under several appids. The
  site folds those onto one canonical page; this export keeps every row, so deduplicate on `title`
  if a count matters to you.
- **A verdict is a snapshot.** Verdicts are computed at ingest, not per request. See
  `dataset-meta.json` for the vintage.
