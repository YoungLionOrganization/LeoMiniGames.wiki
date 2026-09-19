# Tema dan lokalisasi — LeoMiniGames v0.7.0

> **Bahasa Indonesia · v0.7.0 core documentation**

Host mengelola satu tema aktif dan satu alur lokalisasi. Konten modern memakai semantic aliases dan GameI18n agar perubahan bahasa/tema saat runtime tetap aman.

## Jangkar kontrak v0.7.0

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## Referensi teknis kanonis

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## Halaman inti terkait

- [Panduan pengembang](ID-Developer-Guide)
- [Panduan pengguna](ID-User-Guide)
- [Penyimpanan dan lifecycle](ID-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
