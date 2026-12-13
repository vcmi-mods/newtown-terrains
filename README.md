# New Terrains 1.8.5 — Player’s Guide

**For VCMI 1.8. Local release candidate; public release pending client and artwork-permission checks.**

## Getting started

New Terrains expands the adventure map with 13 optional landscapes. You can enable individual terrain submods in the Launcher. Start a new game after changing the enabled mod list. The random map generator must also use a template that permits the chosen terrains. Installing New Terrains does not replace the original Heroes III terrains. Standard templates with unrestricted terrain zones, such as 3SM3d and 8XM8, can generate new terrains without faction connectors.

Every landscape has templates for all seven standard resource mines. This means the economy is supported; it does not guarantee every mine on every random map, because the template and generator determine the actual placements. The update adds 35 terrain-specific fallback templates: 28 thematic attractions, three signs and four abandoned mines. The new fallback graphics use resources from the original installed game, not redistributed game archives.

## Terrain reference

Movement costs are base terrain costs relative to the standard 100% cost, before roads, native-terrain effects and other movement modifiers. Shallows is a land terrain, not navigable water.

| Terrain | Base movement cost | Random-map layers |
|---|---:|---|
| Dead Land | 100% | Surface |
| Fields of Glory | 100% | Surface |
| Fiery Land | 100% | Surface |
| Forest | 100% | Surface |
| Heather Thicket | 100% | Surface |
| Ice Sheet | 150% | Surface and underground |
| Jungle | 175% | Surface |
| Pasturage | 100% | Surface |
| Plateau | 125% | Surface |
| Shallows | 175% | Surface |
| Spoiled Land | 90% | Surface |
| Stardust | 100% | Surface and underground |
| Terrace | 100% | Surface |

## Optional faction connectors

Enable the connector only with its matching faction or edition. Legacy collections should have only one faction edition active. The connectors change the native terrain or add compatible object templates; the terrains do not require the faction mods themselves.

| Faction or edition | Connector terrain |
|---|---|
| `core:necropolis` (manual opt-in; replaces Dirt) | Dead Land |
| `death-valley-town (Modern)` | Dead Land |
| `death-valley-town (Legacy)` | Dead Land |
| `sylvan-town` | Forest |
| `grove` | Heather Thicket |
| `hota.mapObjects` | Ice Sheet (HotA objects) |
| `tartarus-town` | Ice Sheet |
| `old-court-town` | Jungle |
| `mythology-town` | Pasturage |
| `ruins-town.01ancestral` | Pasturage |
| `ruins-town.04modern` | Pasturage |
| `ruins-town.02guardians` | Pasturage |
| `ruins-town.03wildlands` | Pasturage |
| `refugee-town.04modern` | Plateau |
| `refugee-town.01origins` | Plateau |
| `refugee-town.03reborn` | Plateau |
| `refugee-town.02renaissance` | Plateau |
| `abyss-town` | Shallows |
| `farriery-town` | Spoiled Land |
| `retreat-town` | Terrace |

## Upgrading an existing installation

**Keep your old mod profile and save files. Do not overwrite or hand-edit old saves.** Save compatibility is not guaranteed. The original 11 terrains keep their IDs and tile codes, but an old save may be rejected if Jungle and Forest are newly enabled. To try an existing New Terrains campaign, first retain the exact original enabled-submod list. The audit verified metadata only, not the deserialization of old saves.

Jungle and Forest have moved from older Court and Sylvan terrain submods into New Terrains. Do not activate both old and new copies of either biome. Old maps may need updated mod requirements; Forest maps may additionally contain old scoped willow object IDs. For maps you own, work on a copy and reopen it in the editor after migration. Keep the original mod requirements for faction content. Consult the maintainer’s QA notes for identifiers.

## Compatibility with other terrain packs

Asphalt, Pavilion Dunes, Swarm Creep, Kremlin Meadow, Nevermore Dark Dimension and other external landscapes remain separate mods. Selected combinations with these terrains, HotA and WoG were tested in headless mode, not every possible combination. External mod defects are tracked separately and are not silently patched by New Terrains.

## What changed in 1.8.5

- Two standalone landscapes: Jungle and Forest, with optional faction connectors.
- Updated Ruins and Refugee connectors for their Legacy Collection editions.
- Improved river deltas, obstacle and object identifiers, biome groups and thematic objects.
- Added original-geometry fallback attractions and infrastructure.
- Fixed object references in the bundled scenario The frosted land.
- Preserved existing translation keys and non-English translation files; added English entries. Other languages may show English fallbacks or older descriptions until translated.
- Converted 46 distributed BMP images to PNG while preserving source pixels and palette entries.

## Credits and release status

Original mod authors: Ben Yan, zeryss, Kurek, and the contributors credited in the terrain manifests. Jungle and Forest manifests retain their source attribution to Noname and Fred79 (objects). Attribution is not a substitute for permission; the maintainer must verify redistribution rights before publishing the migrated artwork.

This candidate passed headless configuration and random-map tests with the pinned VCMI 1.8 engine. Actual rendering, hero interactions, full gameplay, real legacy saves and public GitHub CI are not certified by these tests.
