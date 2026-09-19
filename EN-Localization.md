<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Localization -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Localization and wiki language model

## Runtime localization

`GameI18n` normalizes locale values and uses deterministic fallback:

```text
requested locale
→ base language
→ package default locale
→ English
→ explicit fallback/key
```

Runtime language changes should propagate when games use the host service correctly.

## Application locale files

The current v0.7.0 repository contains 23 locale files:

`ar, az, de, el, en, es, fa, fr, hi, id, it, ja, ko, nl, pl, pt, ru, sv, tr, uk, vi, zh_cn, zh_tw`.

Coverage is not identical across every string. Validators should report missing keys rather than filling them with fake translated text.

## Package rules

- keep user-visible strings in localization resources;
- keep placeholders such as `%1` consistent;
- test long strings and wrapping;
- test CJK, Cyrillic and RTL where relevant;
- do not assume `GameI18n` is initialized before every QML binding unless the host contract guarantees it;
- provide a real fallback string for critical UI.

## Wiki localization

The wiki deliberately does **not** mirror the application locale files one-for-one at full coverage. English is canonical. Page filenames use stable IDs:

```text
EN-Architecture.md
TR-Architecture.md
AZ-Architecture.md
```

The heading may be translated; the page ID is not. Missing translations link to English. This allows new languages to be added without rebuilding the entire navigation system.

Use `tools/add_language.py` to scaffold a new language and `tools/validate_wiki.py` to verify links and language registry consistency.
