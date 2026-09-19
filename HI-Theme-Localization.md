# थीम और स्थानीयकरण — LeoMiniGames v0.7.0

> **हिन्दी · v0.7.0 core documentation**

Host एक active theme और एक localization flow नियंत्रित करता है। Modern content semantic aliases और GameI18n से runtime language/theme changes सुरक्षित रखता है।

## v0.7.0 अनुबंध आधार

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## कैनोनिकल तकनीकी संदर्भ

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## संबंधित मुख्य पेज

- [डेवलपर गाइड](HI-Developer-Guide)
- [उपयोगकर्ता गाइड](HI-User-Guide)
- [सेव और लाइफसाइकल](HI-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
