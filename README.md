# 🃏 17-buddy

> An experimental, non-commercial MTG Arena Quick and Premier Draft overlay that displays
> 17Lands card win-rate grades directly on the draft screen.

**All-decks ratings**

![17-buddy showing all-decks grades over an MTG Arena draft pack](docs/assets/overlay-all-decks.png)

**UG deck ratings**

![17-buddy showing UG deck grades and the deck selector over an MTG Arena draft pack](docs/assets/overlay-ug-decks.png)

## Overview

17-buddy watches the local MTG Arena log, detects Quick and Premier Draft packs, joins
the card IDs with embedded 17Lands ratings, and renders a transparent Electron
overlay over Arena. The overlay follows the Arena window, scales with it, and
hides its badges while a card is enlarged on hover. A deck selector switches
the badges from overall ratings to ratings for a specific color combination.

The project is in active development and runs on macOS and Windows. This
repository currently provides the source code as a developer and portfolio
project; signed installers are planned for a future release.

17-buddy is a passive, local companion. It reads only newly appended draft
events from Arena's local `Player.log` and observes the foreground Arena window
to position the overlay. It does not modify or inject code into the Arena
client, automate input, connect to Wizards services, or transmit logs,
gameplay data, or telemetry.

## Features

- Detects Quick and Premier Draft packs from newly appended Arena log entries.
- Displays a color-coded grade on each card.
- Provides an in-game selector for switching between all-decks and deck-color
  ratings when the dataset supports them.
- Matches Arena's visual card ordering by rarity and color.
- Tracks fullscreen, resized, moved, and secondary-display Arena windows.
- Hides the overlay when Arena loses focus.
- Keeps the enlarged Arena card preview readable by hiding badges on hover.
- Loads ratings locally from embedded JSON; no network connection is required
  at runtime.

## Setup

### Prerequisites

- Node.js 22.13 or newer
- npm
- MTG Arena with **Detailed Logs** enabled

To enable detailed logs, open Arena and select **Options → View Account →
Detailed Logs**, then restart Arena. See the
[official Arena logging instructions](https://mtgarena-support.wizards.com/hc/en-us/articles/360000726823-Creating-Log-Files-on-PC-Mac-Steam).

### Run from source

```bash
git clone https://github.com/ratek-20/17-buddy.git
cd 17-buddy
npm install
npm start
```

17-buddy starts in the background and prints its status in the terminal. Start
it before opening the draft so it can process new log entries. No separate app
window opens; grade badges appear when Arena is showing a supported Quick or
Premier Draft pack.

For Premier Draft, start 17-buddy before joining or reopening the draft. Arena
may not log the opening pack before the first pick, so live grades may begin
at pack 1, pick 2. My Picks tracks picks observed while 17-buddy is running;
earlier picks are not recovered when starting midway through a Premier Draft.

The deck selector defaults to **All**. Select a color combination such as
**WU**, **UG**, or **WUG** to use ratings calculated from decks with those main
colors. A `—` badge means that the selected deck has fewer than 500
game-in-hand observations for that card, so 17-buddy does not display a grade.
The available choices depend on the ratings embedded for the current set.

## Architecture

Electron owns operating-system integration, Arena log processing, card-rating
lookup, and the transparent overlay window. A constrained preload bridge sends
rated packs and available deck choices to the Svelte renderer and lets its deck
selector request mouse interaction. Svelte applies the selected ratings and
handles presentation and card geometry.

### Component overview

![17-buddy component overview](docs/assets/17-buddy-components.png)

### Pack processing

```mermaid
sequenceDiagram
    participant Arena as MTG Arena
    participant Log as Player.log
    participant Main as Electron main
    participant Ratings as Ratings repository
    participant Preload as Preload bridge
    participant UI as Svelte renderer

    Arena->>Log: Append Quick or Premier Draft pack
    Log-->>Main: Watch and parse new entries
    Main->>Ratings: Look up card ratings
    Ratings-->>Main: Return rated pack
    Main->>Preload: Send rated pack through IPC
    Preload->>UI: Notify renderer
    UI->>UI: Apply selected deck ratings
    UI->>UI: Position and render grade badges
```

See [Architecture](docs/architecture.md) for the detailed component, overlay
tracking, and card-data generation diagrams.

## Card data

Runtime datasets live in `card-data/<SET>.json`. Raw inputs are intentionally
excluded from Git. Embedded ratings currently cover BLB, DFT, Dominaria United
(DMU), ECL, FRA, Phyrexia: All Will Be One (ONE), and Tarkir: Dragonstorm (TDM).

- `scripts/build_card_win_rates.py` processes official 17Lands public game-data
  CSV files into all-decks and deck-color ratings.
- `scripts/build_card_win_rates_from_ui.py` processes a CSV manually exported
  from the 17Lands Card Data table when a public game dataset is not yet
  available.
- Both builders use the
  [official 17Lands public card list](https://17lands-public.s3.amazonaws.com/analysis_data/cards/cards.csv)
  to map cards to Arena IDs.
- After generating ratings, `scripts/add_card_mana_costs.py` enriches the JSONs
  with mana costs and Arena sorting colors from a manually downloaded Scryfall
  bulk file in JSONL format:
  `python3 scripts/add_card_mana_costs.py <bulk.jsonl> card-data/<SET>.json`.
  These costs appear beside card names in My Picks, which follows mana-value
  order with lands last. Missing costs fall back to the known mana value.
  Nonland cards whose displayed color differs from their color identity receive
  an `arenaColor` override, so cards with off-color Omen spells or abilities
  sort by their displayed face. Lands retain their existing mana-color ordering.

The embedded ratings and shared card-list metadata are adapted from
[17Lands Public Data](https://www.17lands.com/public_datasets), licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). For these sets,
17-buddy aggregates game records into GIH win rates for all decks and each
primary-color combination, calculates grades, selects runtime fields, and maps
cards to Arena IDs.

The [DMU Premier Draft game dataset](https://data.17landscapes.com/analysis_data/game_data/game_data_public.DMU.PremierDraft.csv.gz)
contains 947,395 games from drafts started August 30 through October 25, 2022.

The FRA ratings use the
[public Premier Draft game dataset](https://data.17landscapes.com/analysis_data/game_data/game_data_public.FRA.PremierDraft.csv.gz),
covering September 29 through November 1, 2026.

The [ONE Premier Draft game dataset](https://data.17landscapes.com/analysis_data/game_data/game_data_public.ONE.PremierDraft.csv.gz)
contains 583,077 games from drafts started February 2–27, 2023. To rebuild
these ratings, use `--card-expansions ONE KHM NEO SNC DMU` so the four
returning Praetors are matched to their original Arena IDs.

17Lands does not endorse this project.

Grades use the 17Lands model: a normal distribution centered on `C`, with each
gradation representing 0.33 standard deviations.

## Development

```bash
npm test
npm run typecheck
npm run lint
python3 -m unittest discover -s tests -p 'test_*.py'
```

## License

The original application source code is available under the
[MIT License](LICENSE). The license does not grant rights to MTG Arena imagery,
Magic card content, trademarks, 17Lands data, or other third-party materials.
Those materials remain subject to their respective owners' terms and policies.

## Acknowledgments

- [17Lands](https://www.17lands.com/) for draft statistics and public datasets.
- [Wizards of the Coast](https://company.wizards.com/) for Magic: The Gathering
  and MTG Arena.

17-buddy is an independent project and is not affiliated with or endorsed by
17Lands.

17-buddy is unofficial Fan Content permitted under Wizards'
[Fan Content Policy](https://company.wizards.com/en/legal/fancontentpolicy) and
is not approved or endorsed by Wizards. Portions of the materials used are
property of Wizards of the Coast LLC. © Wizards of the Coast LLC. Use of MTG
Arena remains subject to Wizards' applicable terms and policies.
