<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Save-Settings-Lifecycle -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Save, settings and lifecycle

## Keep three concerns separate

1. **Global app settings** → `SettingsManager` / QSettings.
2. **Per-game preferences** → `GameSettings`.
3. **Gameplay progress** → `GameSave`.

Difficulty, music/SFX preference, sensitivity, hints and control layout are settings. Level, coins, inventory, campaign/world state, quest state, save slots, high scores and achievements are not ordinary settings.

## `.lmgsave` format

A save contains:

1. `LMGSAVE\0` magic;
2. a big-endian CBOR-header length;
3. a CBOR header with format version, game ID/version, save-schema version, UTC timestamp and SHA-256 checksum;
4. a CBOR map payload.

Primary writes use `QSaveFile` for atomic replacement. A valid previous primary may be retained as `.bak`. Loading validates identity, structure and checksum before exposing state.

## Schema migration

Migrations are an ordered chain registered by the game. If a required migration is missing, loading should fail closed rather than silently relabelling old data as a new schema.

## Lifecycle durability

Background, close and unload paths are persistence boundaries. A game that just completed an important action must not lose it because a dirty-state optimization incorrectly concluded “it was saved recently.”

Recommended checkpoints:

- autosave at safe intervals;
- explicit save after important transactions/progression;
- forced save on background/lifecycle save/close;
- save before unload/update when the runtime requests it.

## Offline progression

Store a durable timestamp. On restore, calculate elapsed real time in bulk, cap it according to game design, update simulation state in local variables, then publish a final state to QML.
