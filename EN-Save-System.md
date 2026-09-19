# Save System — LeoMiniGames v0.7.0

Gameplay persistence is intentionally separate from QSettings. Each game is sandboxed under `saves/<gameId>/`, and save-slot names are restricted tokens.

## `.lmgsave` format

1. `LMGSAVE\0` magic.
2. 32-bit big-endian CBOR-header length.
3. CBOR header containing format version, game ID, game version, save schema version, UTC timestamp and SHA-256 checksum.
4. CBOR map payload.

`QSaveFile` provides atomic primary writes. Before a valid primary save is replaced, a `.bak` copy is created. Loading validates the magic, game namespace, format metadata, CBOR structure and SHA-256 before state is exposed to the game.

## Migration

Games register ordered migrations with `GameSave.registerMigration(fromVersion, toVersion, callback)`. Missing migration steps fail closed; an old payload is not silently relabeled as a newer schema.

## Durability boundaries

Background, close and quit paths are treated as durability boundaries. v0.7.0 includes force-save paths so a just-completed action is not lost only because a normal dirty-state optimization believed the state had already been persisted.

## Source reference

See [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md) and the lifecycle/compatibility documentation.
