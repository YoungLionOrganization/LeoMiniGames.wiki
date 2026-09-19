# Languages and translation status

> **Wiki target:** LeoMiniGames v0.7.0  
> **Canonical documentation:** English (`EN-*`)  
> **Naming rule:** `<WIKI_LOCALE>-<PAGE_ID>.md`

The application and wiki are related but independent translation surfaces. A language file existing in `resources/i18n/` does **not** imply that every wiki page has been translated.

## Current language registry

| App locale | Wiki prefix | Native name | Direction | Wiki coverage |
|---|---|---|---|---|
| `ar` | `AR` | العربية | RTL | Landing + EN fallback |
| `az` | `AZ` | Azərbaycanca | LTR | Core pages |
| `de` | `DE` | Deutsch | LTR | Landing + EN fallback |
| `el` | `EL` | Ελληνικά | LTR | Landing + EN fallback |
| `en` | `EN` | English | LTR | Complete |
| `es` | `ES` | Español | LTR | Landing + EN fallback |
| `fa` | `FA` | فارسی | RTL | Landing + EN fallback |
| `fr` | `FR` | Français | LTR | Landing + EN fallback |
| `hi` | `HI` | हिन्दी | LTR | Landing + EN fallback |
| `id` | `ID` | Bahasa Indonesia | LTR | Landing + EN fallback |
| `it` | `IT` | Italiano | LTR | Landing + EN fallback |
| `ja` | `JA` | 日本語 | LTR | Landing + EN fallback |
| `ko` | `KO` | 한국어 | LTR | Landing + EN fallback |
| `nl` | `NL` | Nederlands | LTR | Landing + EN fallback |
| `pl` | `PL` | Polski | LTR | Landing + EN fallback |
| `pt` | `PT` | Português | LTR | Landing + EN fallback |
| `ru` | `RU` | Русский | LTR | Landing + EN fallback |
| `sv` | `SV` | Svenska | LTR | Landing + EN fallback |
| `tr` | `TR` | Türkçe | LTR | Complete |
| `uk` | `UK` | Українська | LTR | Landing + EN fallback |
| `vi` | `VI` | Tiếng Việt | LTR | Landing + EN fallback |
| `zh_cn` | `ZH-CN` | 简体中文 | LTR | Landing + EN fallback |
| `zh_tw` | `ZH-TW` | 繁體中文 | LTR | Landing + EN fallback |

## Translation contract

Every translated page keeps the same stable **page ID** as English. For example:

```text
EN-Architecture.md
TR-Architecture.md
AZ-Architecture.md
DE-Architecture.md
```

The visible `#` heading may be localized. The filename is not translated. This makes language switching deterministic and prevents links from breaking when terminology changes.

### Fallback rule

1. Open the requested localized page if it exists.
2. If it does not exist, link to the matching `EN-*` canonical page.
3. Never add an empty page merely to claim language coverage.
4. Never silently machine-translate security, licensing, publisher-trust or API contracts and mark them as reviewed.

## Adding a new language later

Add one object to `config/languages.json`, run:

```text
python tools/add_language.py <app-locale> <WIKI-PREFIX> "<Native Name>" [ltr|rtl]
```

Then translate `XX-Home.md` first. Translate other pages incrementally while retaining the same page IDs. Finally run `python tools/validate_wiki.py`.

See [EN-Localization](EN-Localization) / [TR-Localization](TR-Localization).
