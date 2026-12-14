# Stronger UPS (x2) for DataCenter Tycoon

The 30 kW UPS delivers 60 kW.

*Unofficial community mod. Not made, endorsed or supported by the developer of DataCenter Tycoon.*

**Download:** [Nexus Mods](https://www.nexusmods.com/datacentertycoon/mods/12) or the zip under [Releases](../../releases).

## Why

A power combiner has no limit of its own: it passes on the sum of its input devices. Two 160 kW transformers show
320 kW, but five UPS units only 5 x 30 kW = 150 kW. With this mod five UPS units give 300 kW, so racks can stay
behind UPS units instead of hanging directly on the transformers.

## What it changes

| Target | Setting | Default | With mod |
|---|---|---|---|
| `all:BP_DCT_UpsLarge_C` (UPS 30 kW) | `CapacityKW` | 30 kW | 60 kW |

Want a different factor? Edit `StrongerUPS/tweaks/ups.json` and press **Ctrl+F7** in game.

Not checked yet: whether battery runtime or running cost of the UPS change with it.

## Requirements

- [DCT ModKit](https://github.com/MajinBarx/DCTModKit) v0.1.0 or newer (with UE4SS 4.0.0+)

## Installation

1. Install the DCT ModKit.
2. Copy the folder `StrongerUPS` into `DataCenter Tycoon\DCTMods\`, so that `DCTMods\StrongerUPS\mod.json` exists.
3. Start the game. `AITycoon\Binaries\Win64\ue4ss\UE4SS.log` shows `loaded StrongerUPS`.

To turn it off, delete the folder or add `-StrongerUPS` to `DCTMods\load_order.txt`.
The values live in memory only; without the mod they return to default. Back up your saves before using mods:
`%LOCALAPPDATA%\AITycoon\Saved\SaveGames`.

## Tested

- Single player: five UPS units on a power combiner show 300 kW (12/2026).
- Co-op: host only (`"multiplayer": "host_only"`), not tested as a client.

## AI disclosure

The value was found and the files written with Claude Code (Anthropic). Cuslen decided what the mod changes and
tested it in the game.

## License

MIT, see [LICENSE](LICENSE).
