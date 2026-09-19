# Manifest Reference — v0.7.0

This page is the canonical wiki index for `manifest.json`. The machine-readable authority is [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json).

## Compatibility rule

`rcc-v1` remains the normal package format. Legacy minimum fields such as `id`, `name`, `version` and `entry` remain accepted. v0.7 metadata is additive unless a package explicitly opts into a modern API contract.

## Important fields

| Field | Meaning |
|---|---|
| `id` | stable package identifier |
| `name` | display name |
| `version` | package version |
| `entry` | safe relative QML entry, normally `Main.qml` |
| `api_version` | modern API contract selector |
| `required_capabilities` | hard requirements negotiated by v0.7 runtime |
| `locales` / `default_locale` | localization declaration |
| `save_version` | game save schema version |
| `settings_schema` | optional settings metadata |
| `plugin_level` | request/description only; never trust authority |

A manifest cannot mint YoungLion Official/Verified/Native-L3 status.
