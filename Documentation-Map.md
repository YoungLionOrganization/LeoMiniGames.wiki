# Documentation Map — LeoMiniGames v0.7.0

This wiki has three layers:

1. **Localized core** — 20 full pages per language for all configured documentation languages.
2. **Canonical English reference** — exact API/manifest/security/version details and repository-backed identifiers.
3. **Global governance** — language policy, glossary, wiki maintenance and versioning rules.

## Localized page IDs

| Page ID | Purpose |
| --- | --- |
| `Home` | Navigation hub for the v0.7.0 documentation set, language status and the split between end-user, developer and canonical reference material. |
| `Getting-Started` | Installation, first run, library navigation, offline built-ins, market content, settings and the minimum developer entry path. |
| `User-Guide` | Daily use of Library, games, mods, themes, settings, updates, local persistence and diagnostics without exposing internal developer-only concepts unnecessarily. |
| `Architecture` | Separation of shell, Game Host, external QML engine, scoped game services, package management and trust boundaries. |
| `Content-System` | How built-ins, RCC games/mods, themes, Developer RCCs and reviewed Native/L3 components differ in packaging, execution and trust. |
| `Developer-Guide` | Authoring maintainable games/mods for v0.7.0 with Qt Quick, host services, compatibility discipline and cross-platform behavior. |
| `Package-SDK` | RCC v1 package layout, manifest metadata, optional modern fields, resource namespace and SDK-facing authoring rules. |
| `Host-Services` | The game-facing service surface: theme, i18n, save, settings, audio, haptics, input, lifecycle, stats, achievements, resources, logging, events, random and clock. |
| `Plugin-Levels` | Practical capability scope for Level 1 legacy/basic RCC, Level 2 modern RCC and reviewed Level 3 native extensions. |
| `Theme-Localization` | Combined authoring rules for semantic theme tokens, runtime theme changes, translation files, locale fallback and layout resilience. |
| `Localization` | Locale files, key parity, placeholders, fallback behavior, runtime switching and the policy for adding a new application language. |
| `Save-Lifecycle` | Durable state across autosave, important actions, background/foreground, close/unload and offline progression without mixing settings and save data. |
| `Save-System` | The .lmgsave binary contract, CBOR payload, SHA-256 integrity, QSaveFile atomic commit, backup behavior and schema migration chain. |
| `Trust-Security` | Publisher badges, catalog authority, external-content trust, Developer Mode restrictions and Native/L3 authorization boundaries. |
| `Security-Model` | Detailed threat boundaries for RCC namespaces, external QML, network, native plugins, save/state, audio and diagnostics. |
| `Build-Troubleshooting` | CMake/Qt requirements, desktop/mobile packaging, common runtime failures, Android signing and the distinction between CI build success and real-device QA. |
| `Testing-QA` | Developer, adversarial Bug Hunter and multi-platform Gamer/QA verification across static checks, runtime, persistence, packaging and player experience. |
| `Licensing-Publishing` | Separation of host/core license, SDK/package license, publisher platform terms and Native/L3 authorization. |
| `FAQ` | Short answers to recurring questions about packages, levels, save/settings, themes, languages, publisher trust, platform support and releases. |
| `Version-0.7.0` | Version-specific compatibility, security, SDK, build and documentation scope for LeoMiniGames v0.7.0. |

## Scale

- Languages: **41**
- Runtime-supported v0.7.0 locales: **23**
- Documentation-complete planned locales: **18**
- Required localized pages per language: **20**
- Required localized pages total: **820**

See [Languages](Languages) for the complete registry.
