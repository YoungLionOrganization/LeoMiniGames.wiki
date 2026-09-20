# Manifest Reference — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->

Audited against `schemas/plugin-manifest.schema.json` at `main@f340c22db5ba`. `rcc-v1` remains the package format; fields added after the legacy minimum are additive and optional unless the package opts into a requirement.

## Legacy minimum

`id`, `name`, `version`, `entry`

`package_format` is `rcc-v1`; older metadata paths may omit it. `id` must match `^[a-z0-9][a-z0-9_.-]{1,63}$`. Entry/icon/license paths must be safe relative paths and must not traverse outside the package.

## Current schema fields

| Field | Type / role | v0.7 notes |
|---|---|---|
| `id` | string | stable package identifier |
| `name` | string | display name |
| `version` | string | package version |
| `entry` | string | normally `Main.qml` |
| `icon`, `icon_path` | string | optional icon metadata |
| `author`, `publisher` | string | descriptive metadata, not trust |
| `description`, `category` | string | catalog/display metadata |
| `package_format` | enum | only `rcc-v1` |
| `min_app_version` | string | minimum app version declaration |
| `license`, `license_file` | string | package licensing metadata |
| `source_url`, `source_available` | url-ish/string + bool | source metadata |
| `locales`, `default_locale` | array/string | package i18n declaration |
| `tags` | array | discovery metadata |
| `capabilities` | array | compatibility/informational field; also carries `network.https` opt-in |
| `save_version` | integer ≥1 | save schema version |
| `settings_schema` | object | shared/editor settings metadata |
| `plugin_level` | 1..3 | request/description only; never authoritative trust |
| `orientation` | enum | `any`, `portrait`, `landscape` |
| `theme_support` | enum | `none`, `partial`, `full`; visual compatibility only |
| `theme_surfaces` | array | standardized surfaces used by the game |
| `api_version` | `0.x[.y]` | missing means legacy v0.5/v0.6 compatibility mode |
| `min_api_version` | `0.x[.y]` | minimum host API |
| `required_capabilities` | array | v0.7+ hard requirements |

## Network rule

Installed v0.7 packages needing HTTPS should declare `network.https` in `capabilities`; if network access is a hard requirement, include it in `required_capabilities` too. Installed legacy v0.5/v0.6 packages retain the historical HTTPS compatibility path. Developer-local RCC network access remains disabled.

## Trust rule

Fields such as `official`, `verified`, `reviewed`, `native` or `plugin_level` cannot mint YoungLion trust. Official/Verified/Native-L3 authority is backend/catalog policy state.

## Canonical sources

- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/f340c22db5bab6b6a3a99d58b891294adec5d15a/schemas/plugin-manifest.schema.json)
- [`docs/sdk/MANIFEST.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/f340c22db5bab6b6a3a99d58b891294adec5d15a/docs/sdk/MANIFEST.md)
