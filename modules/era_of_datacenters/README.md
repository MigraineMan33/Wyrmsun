# Era of Datacenters

A Wyrmsun mod in which you run a regional power grid that is always about to fall short: demand arrives quickly, supply arrives slowly, and everyone votes.

The engine loads every folder in `Wyrmsun/modules/` as a module, enabled by default. Files in `data/` follow the same layout as the base game's `data/` folder (`data/resources/`, `data/unit_types/` and so on) and override or extend it. Set `enabled = false` in `module.txt` to turn the mod off.

## Test map: zoning

`maps/test/zoning_test.wmp` ("EoD Test: Zoning") is a flat 40x40 map for testing zoning and salvage.
Test types are in `data/unit_types/zoning_test.txt`; their art is borrowed from the base game.

Workers get a "Zoning and Permits" button (Z) with the two zone types, and a "Commercial" button (C) with the test office (O) and data center (D).
Zones, offices and data centers get a Salvage button (Delete). Zones refund nothing when salvaged; the test buildings refund half.

- Test A, the empty medium zone east of the town hall: build an office on it, salvage the office, and check the zone is left behind.
- Test B, the four medium zones in a square: salvage all four, build a large zone in the cleared space, then a data center on it.

## Tuning tables

Numbers that need frequent tuning live in CSV tables in `tuning/`, one row per unit type. The tables are the master copy; `tools/gen_tuning.py` turns them into game data:

    python3 modules/era_of_datacenters/tools/gen_tuning.py

Then restart the game. The generated files start with a `GENERATED` line; never edit them by hand. The script stops and writes nothing on an unknown or missing column, an empty cell or a bad number, and lists the columns the game doesn't use yet. The tables open in LibreOffice Calc; save them as CSV.

### Residences

`tuning/residences.csv` generates `data/unit_types/residences.txt` and `data/buttons/residences.txt`. Workers get a "Residences" button (E) with the four types; residences get a Salvage button (Delete). Art is borrowed from the base game.

| Column | Meaning |
| --- | --- |
| `footprint`, `frame` | Size in tiles (2x2, 3x3 or 4x4) and the art's frame size in pixels |
| `time`, `copper`, `lumber` | Build cost |
| `housing` | Population supported (a Farm supports 4) |
| `menu_pos`, `hotkey` | Slot (1-15) and key in the Residences menu |
| `worker_interval_s` | Average seconds between new Workers ("births"). A finished residence produces Workers on its own; births stop while housing is full. |
| `satisfaction` | 0-100. Not used yet: needs the influence system. Will also scale the Worker rate. |
| `influence_range` | Tiles. Not used yet: needs the influence system. |

Residences need no zone: they can go on any open ground.

## Map conventions

Every Era of Datacenters map ends its `.sms` script with `RevealMap()`. The terrain starts fully explored, so there's nothing to scout; units are still seen live only within some unit's sight range, and elsewhere you see the last known state.
