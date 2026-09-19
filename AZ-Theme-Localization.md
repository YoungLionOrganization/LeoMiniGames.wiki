# Tema və lokallaşdırma — LeoMiniGames v0.7.0

> **Azərbaycanca · v0.7.0 core documentation**

Host bir aktiv tema və bir lokallaşdırma axınını idarə edir. Modern məzmun semantic theme alias-ları və GameI18n fallback zəncirindən istifadə edir ki, runtime dil/tema dəyişiklikləri təhlükəsiz qalsın.

## v0.7.0 müqavilə dayaqları

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Kanonik texniki istinadlar

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Əlaqəli əsas səhifələr

- [Tərtibatçı bələdçisi](AZ-Developer-Guide)
- [İstifadəçi bələdçisi](AZ-User-Guide)
- [Saxlama və həyat dövrü](AZ-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
