# Changelog

## Version 0.7.1

- Mark SummonNPC as incompatible with BetterStaves, which now includes its Dead Raiser customization.

## Version 0.7.0

- Added cosmetic melee weapon choices, including the `Tankard_dvergr`.
- Added the `Bow Prefab` option to change the summoned bow's appearance without changing its damage or spawn chance.
- Added separate cosmetic replacements for the two vanilla summon shields.
- Preserved vanilla equipment, damage, attacks, and random loadout chances.

## Version 0.6.0

- Added the `Skeleton` body type, retaining the skeleton's appearance and configured equipment.
- Adjusted helmet placement and added torso armor visuals for selected skeleton chest pieces.
- Added optional local debug logging and removed temporary visual diagnostics.

## Version 0.5.2

- Removed the one-handed weapon replacement option; summons now retain Valheim's random loadout to preserve AI attack behavior.

## Version 0.5.1

- Changed the default one-handed weapon option to `Default`, preserving Valheim's random loadout.
- Fixed summon-limit counting when custom NPC names are configured; summons keep their vanilla character identity for limit enforcement.

## Version 0.5.0

- Added server-authoritative configuration synchronization through bundled ServerSync. Install the mod on the server and every client.
- Synchronized each summon’s selected name so all clients see the same name.
- Added a server-synced one-handed weapon selector under `Equipment`, with a `Default` option to preserve Valheim’s random loadout.

## Version 0.4.0

- Added a configurable Male or Female player body model for the summon.
- Moved helmet, chest, legs, and cape settings into the `Equipment` config section.
