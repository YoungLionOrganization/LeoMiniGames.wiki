# Host API Index — v0.7.0

The host-facing public game surface is based on scoped context services. External packages should not discover or depend on private shell QObjects.

| Service | Responsibility |
|---|---|
| `GameTheme` | semantic theme tokens/surfaces |
| `GameI18n` | localized text and fallback |
| `GameSave` | durable game-state slots |
| `GameSettings` | per-game preferences |
| `GameAudio` | package/named audio |
| `Haptics` | failure-safe tactile feedback |
| `GameInput` | action-based keyboard/touch input |
| `Lifecycle` | pause/resume/background/save/close |
| `GameStats` | local counters/high scores |
| `Achievements` | achievement state/progress |
| `GameResources` | package resource lookup |
| `GameLogger` | scoped diagnostics |
| `GameRandom` | deterministic PRNG |
| `GameClock` | lifecycle-friendly monotonic clock |
| `GameEvents` | local in-game event bus |

See the repository [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md) and v0.7 compatibility documentation for exact call shapes.
