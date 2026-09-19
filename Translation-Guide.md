# Translation Guide

LeoMiniGames v0.7.0 currently ships 23 application locales. The wiki completes the same **localized core page set** for all 23 and keeps exact deep specifications canonical in English. This is deliberate: duplicating every ABI/API/security sentence into every language would create hundreds of stale copies and make safety-sensitive details diverge.

## Stable naming

Use `<WIKI_LOCALE>-<PAGE_ID>.md`. Translate the visible heading, **not** the page ID. Example: `DE-Architecture.md`, `JA-Architecture.md`, `ZH-CN-Architecture.md`.

## Translation rules

- Never translate code identifiers such as `GameSave`, `required_capabilities`, `rcc-v1`, `QSaveFile` or `qrc:/mods/<id>/`.
- Keep version claims explicit. These pages document **v0.7.0**.
- Do not translate a trust claim into something stronger. `verified`, `official`, `reviewed` and `Native/L3` have precise security meaning.
- Do not claim hardware verification when evidence is only static validation or CI.
- Long strings, RTL layout, CJK punctuation and placeholder tokens should be reviewed in the application as well as the wiki.

## Statuses

- `complete-core`: every core page exists for a current app locale.
- `planned`: a wiki landing page exists, but the locale is **not** claimed as supported by v0.7.0 app resources.
- Native-speaker editorial review is independent from structural completion.
