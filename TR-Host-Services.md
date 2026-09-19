<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Host-Services -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Host servisleri

## `GameSettings`
Oyun başına ayar namespace’i. Difficulty, hints, control layout gibi tercihler için.

## `GameSave`
Kalıcı gameplay state, slotlar, autosave, backup restore ve schema migration.

## `Lifecycle`
`load`, `start`, `pause`, `resume`, `background`, `foreground`, `save`, `close`, `unload`.

## `GameInput`
Action tabanlı input. Hareket/jump/fire/pause gibi aksiyonları fiziksel tuştan ayırır.

## `Viewport`
Safe width/height, inset, density ve orientation bilgisi.

## `GameAudio`
SFX/music/preload/pause-resume/group volume. Backend yoksa fail-safe.

## `Haptics`
`light`, `medium`, `heavy`, `pulse`; desteklenmeyen platformda no-op.

## `GameI18n`
İstenen locale → base language → plugin default → English → fallback/key.

## `GameStats` / `Achievements`
Oyun başına skor, sayaç, süre, unlock/progress.

## `GameLogger`
Dosya/satır/severity ile tanı bilgisi.

## `GameTheme`
Semantik `value`, `number`, `color`, `surface` sorguları.

## `GameRandom`, `GameClock`, `GameEvents`
Deterministik random, lifecycle uyumlu saat ve oyun içi local event bus.
