# Plugin Levels — LeoMiniGames v0.7.0

Plugin level is a **capability and trust boundary**, not a quality score.

## Level 1 — legacy/basic RCC

Level 1 is QML/JavaScript content using the basic RCC contract. It is appropriate for self-contained 2D games and older packages that do not need the full modern host-service surface. It does not get arbitrary native code or host internals.

## Level 2 — modern RCC

Level 2 remains sandboxed/scoped RCC QML/JavaScript, but can use services such as `GameSave`, `GameSettings`, `GameInput`, `Viewport`, `GameAudio`, `Haptics`, `GameI18n`, `GameStats`, `Achievements`, `Lifecycle`, `GameTheme`, `GameRandom`, `GameClock` and `GameEvents`.

This is the preferred target for most downloadable LeoMiniGames content: match-3, tower defense, deck builders, roguelites, turn-based RPGs, management/idle games, visual novels, rhythm games and moderate 2D simulation.

## Level 3 — reviewed Native

Native/L3 is a separately reviewed C++/Qt extension path. A package manifest can describe a requested level, but cannot grant itself Native/L3 authority. The loader requires trusted review metadata and integrity checks. Dynamic native plugin loading is disabled on Android and iOS in the current v0.7.0 boundary.

Level 3 still does not mean unrestricted OS/process/filesystem access. Higher-risk capabilities remain policy-controlled.

## Source reference

See [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md) and [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md).
