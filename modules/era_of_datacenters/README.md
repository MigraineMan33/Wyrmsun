# Era of Datacenters

A Wyrmsun mod in which you run a regional power grid that is always about to fall short: demand arrives quickly, supply arrives slowly, and everyone votes.

The engine loads every folder in `Wyrmsun/modules/` as a module, enabled by default. Files in `data/` follow the same layout as the base game's `data/` folder (`data/resources/`, `data/unit_types/` and so on) and override or extend it. Set `enabled = false` in `module.txt` to turn the mod off.

## Test map: zoning

`maps/test/zoning_test.wmp` ("EoD Test: Zoning") is a flat 40x40 map for testing zoning and salvage.
Test types are in `data/unit_types/zoning_test.txt`; their art is borrowed from the base game.

Workers get a "Zoning and Permits" button (Z) with the two zone types. The test office and data center are on the second page of the Build menu.
Zones, offices and data centers get a Salvage button (Delete). Zones refund nothing when salvaged; the test buildings refund half.

- Test A, the empty medium zone east of the town hall: build an office on it, salvage the office, and check the zone is left behind.
- Test B, the four medium zones in a square: salvage all four, build a large zone in the cleared space, then a data center on it.
