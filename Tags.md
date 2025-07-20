Northstar adds a variety of tags that can be used to customize the mod's behavior.
This page only includes tags relevant to Northstar's functionality meant to be used by other mods/datapacks,
tags internal to Northstar's functionality aren't listed. For the full tag list see [NorthstarTags](https://github.com/Astronauts-of-Create/Northstar-Redux/blob/1.20.1/dev/src/main/java/com/lightning/northstar/content/NorthstarTags.java)

Tags under the common namespace (`c:`) use the `forge:` namespace on Forge and `c:` on NeoForge.

> [!WARNING]
> This list is partially incomplete as the wiki is still being written. We recommend you check the source file linked above for a full list.

## Blocks

- `northstar:air_passes_through`: Makes the block transparent to sealers, treating it as air. Useful for full blocks that should let air pass. eg: leaves, trapdoors, grates
- `northstar:blocks_air`: Temporary workaround for certain blocks that cannot easily be sealed. Makes them be part of the filled area but not let air pass. eg: glass panes
- `northstar:heavy_blocks`: Makes the block weight 5 units instead of 1
- `northstar:rocket_alwas_active_actors`: Actors that should stay active during the rocket flight
- `northstar:super_heavy_blocks`: Makes the block weight 20 units instead of 1
- `northstar:tier_1_heat_resistance`: Makes the block provide 3 point of heat shielding
- `northstar:tier_2_heat_resistance`: Makes the block provide 8 point of heat shielding
- `northstar:tier_3_heat_resistance`: Makes the block provide 20 point of heat shielding

## Items

- `northstar:heat_resistant`: Heat-resistant armor
- `northstar:ignition_source`: Ignition sources that can be used to relight extinguished blocks (torches, lanterns, etc...).
- `northstar:insulating`: Cold-resistant armor
- `northstar:oxygen_sealing`: Sealed armor
- `northstar:oxygen_sources`: Oxygen tank, must be used in combination with `northstar:oxygen_sealing`

## Fluids

- `northstar:breathable` - Makes the fluid breathable by most entities
- `northstar:is_oxy` - Deprecated, replace with `northstar:breathable`

## Entities

- `northstar:can_survive_cold`: Immune to cold temperatures
- `northstar:can_survive_heat`: Immune to high temperatures
- `northstar:doesnt_require_oxygen`: Able to breath without an atmosphere from `northstar:breathable` (to be changed for a per entity supported fluids)
- `northstar:ignore_world_bounds_teleport`: Ignore the world bounds when flying high enough to reach orbit or low enough to fall back on the surface
- `northstar:ignore_zero_gravity_ai`: Keep the default pathfinder and navigation in zero-gravity dimensions instead of being replaced with zero-gravity aware one
- `northstar:rocket_passenger_blacklist`: Ignore being force seated on rockets during launch. Projectiles and Contraptions are always ignored.

## Biomes

- `c:is_cave/mars`: All cave biomes from Mars
- `c:is_cave/mercury`: All cave biomes from Mercury
- `c:is_cave/moon`: All cave biomes from The Moon
- `c:is_cave/venus`: All cave biomes from Venus
- `northstar:mars_biomes`: All biomes found on Mars
- `northstar:mercury_biomes`: All biomes found on Mercury
- `northstar:moon_biomes`: All biomes found on The Moon
- `northstar:venus_biomes`: All biomes found on Venus

## Revisions

- **0.6.5**
    - Added `northstar:rocket_passenger_blacklist` entity tag
- **0.6.0**
    - Added `northstar:rocket_alwas_active_actors` block tag
    - Added `northstar:ignore_world_bounds_teleport` entity tag
    - Added `northstar:ignore_zero_gravity_ai` entity tag
    - Added `c:is_cave/mars`, `c:is_cave/mercury`, `c:is_cave/moon`, `c:is_cave/venus`, `northstar:mars_biomes`, `northstar:mercury_biomes`, `northstar:moon_biomes`, `northstar:venus_biomes` biome tags
    - Added Northstar biomes to `c:is_cave`, `c:is_peak`, `c:is_snowy` and `c:is_void` tags
    - Removed `northstar:is_dusty` biome tag
    - Removed `northstar:has_ambient_glowstone_particle` biome tag
- **0.5.4**
    - Added `northstar:can_survive_heat` entity tag
    - Deprecated `northstar:is_dusty` biome tag
    - Deprecated `northstar:has_ambient_glowstone_particle` biome tag
- **0.5.0**
    - Added `northstar:breathable` fluid tag
    - Deprecated `northstar:is_oxy` fluid tag
