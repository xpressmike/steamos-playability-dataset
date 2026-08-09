# Notice — attribution, scope and upstream sources

This dataset is licensed under **Creative Commons Attribution 4.0 International
(CC BY 4.0)**. The full legal code is in [LICENSE](LICENSE) and governs; the summary below
is for orientation only.

Copyright (c) SteamFPS (steamfps.com)

Summary of the grant (not a substitute for the legal code):

  You are free to:
    - Share  — copy and redistribute the material in any medium or format
    - Adapt  — remix, transform, and build upon the material
  for any purpose, including commercially.

  Under the following term:
    - Attribution — You must give appropriate credit, provide a link to the licence,
      and indicate if changes were made. You may do so in any reasonable manner, but
      not in any way that suggests the licensor endorses you or your use.

  No additional restrictions — you may not apply legal terms or technological measures
  that legally restrict others from doing anything the licence permits.

Suggested attribution:

  SteamFPS. "SteamOS Playability Dataset." https://steamfps.com/state-of-steamos
  Licensed under CC BY 4.0.

--------------------------------------------------------------------------------
Scope and upstream sources

This licence covers the dataset as compiled and published here, and in particular the
columns derived by SteamFPS (the Steam Machine / Steam Deck / Steam Frame playability
verdicts and the spec-fit signals).

Other columns reproduce factual information originating elsewhere, and are included with
attribution rather than claimed as original work:

  - Game titles, release years, genres, compatibility categories, controller-support
    levels and recommended system requirements originate from Valve's Steam store
    listings. SteamFPS is not affiliated with, endorsed by, or sponsored by Valve
    Corporation. "Steam", "Steam Deck", "Steam Machine", "Steam Frame" and "SteamOS"
    are trademarks of Valve Corporation.
  - Proton compatibility tiers, report counts and confidence levels are community
    contributions published by ProtonDB (protondb.com).
  - Measured Steam Deck frame-rates are community measurements published by
    deck-verified.games.

Where those upstream sources impose their own terms, those terms continue to apply to the
underlying information. Nothing here is intended to assert rights over facts that are not
ours to license.

DATA_DICTIONARY.md identifies the source of every column.

--------------------------------------------------------------------------------
No warranty

The data is provided "as is", without warranty of any kind. Playability verdicts are
DERIVED — inferred from compatibility data and a published spec model — and are not
measured benchmarks unless a row explicitly carries a measured frame-rate column. Do not
rely on this dataset for purchasing, engineering or safety decisions without independent
verification.
