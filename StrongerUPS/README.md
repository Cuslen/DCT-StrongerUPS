# Stronger UPS (x2)

The 30 kW UPS delivers 60 kW.

A power combiner has no limit of its own: it passes on the sum of its input devices. Two 160 kW transformers
show 320 kW, five UPS units only 5 x 30 kW. With this mod five UPS units give 300 kW.

| Setting (`all:BP_DCT_UpsLarge_C`) | Default | With mod |
|---|---|---|
| `CapacityKW` | 30 kW | 60 kW |

**Status:** Value read in game (12/2026). Not yet checked whether battery runtime or power cost of the UPS
change with it.

**Multiplayer:** Single player and co-op host only.

## Install

Requires [DCT ModKit](https://github.com/MajinBarx/DCTModKit) v0.1.0 or newer.
Put the folder into `DataCenter Tycoon\DCTMods\` so that `DCTMods\StrongerUPS\mod.json` exists, then restart
the game. Change the factor in `tweaks\ups.json` and press Ctrl+F7 to try other values.

Remove the folder, or add `-StrongerUPS` to `DCTMods\load_order.txt`, to turn the mod off.
