# Bắt đầu — LeoMiniGames v0.7.0

> **Tiếng Việt · LeoMiniGames v0.7.0 · runtime supported**

Trang này mô tả chi tiết Getting Started cho LeoMiniGames v0.7.0. Nội dung kết hợp các bước thực tế dành cho người dùng, nhà phát triển, nhà xuất bản và người bảo trì với các quy tắc runtime và gói chính xác.

**Ngôn ngữ này được ứng dụng v0.7.0 hỗ trợ.**

Nguyên tắc chính của v0.7.0 là giữ tương thích với nội dung legacy được hỗ trợ, đồng thời hướng nội dung mới đến scoped host services, capability negotiation và xác thực rõ ràng.

Trước khi coi thay đổi là hoàn tất, cần xác minh hành vi runtime, tài nguyên, bản địa hóa, lưu trữ, lifecycle, input, audio và đường đóng gói desktop/mobile liên quan.

## Phạm vi và mục đích

> **Tiếng Việt · v0.7.0 core documentation**

Trang này đưa người dùng hoặc contributor mới từ repository đến môi trường v0.7.0 hoạt động được và tách riêng yêu cầu runtime, build và gói nội dung.

## Mốc hợp đồng v0.7.0

- **Application:** LeoMiniGames v0.7.0
- **Platforms:** Windows · Linux · Android · iOS/iPadOS · macOS
- **Minimum Qt API floor:** Qt 6.5+
- **Local development:** Qt 6.11.1 supported
- **Content:** built-ins · RCC games/mods · themes · reviewed Native/L3

## Tham chiếu kỹ thuật chuẩn

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)

## Trang cốt lõi liên quan

- [Hướng dẫn người dùng](VI-User-Guide)
- [Build và khắc phục sự cố](VI-Build-Troubleshooting)
- [v0.7.0](VI-Version-0.7.0)

<!-- LMG-WIKI-EXPANDED-V3 -->

## Quy trình thực tế

1. Install or run the correct platform artifact.
2. Open the Library and verify built-in games load.
3. Set language, sound and animation preferences.
4. For external content, use the reviewed catalog or Developer Lab rather than copying files into arbitrary host paths.
5. If developing a package, build an RCC with rcc -binary and validate manifest/resources before mounting.

## Hợp đồng v0.7.0 chính xác

Installation, first run, library navigation, offline built-ins, market content, settings and the minimum developer entry path.

- LeoMiniGames is a Qt 6 / Qt Quick modular launcher and game runtime.
- Built-in games are compiled plugins; downloaded games/mods are normally RCC/QML packages.
- Windows, Linux, Android, iOS and macOS are target platforms, but CI coverage is not the same as physical-device verification.
- New package developers should start from mod-sdk/ExampleModernMod; legacy compatibility examples remain available.


### Runtime invariants

| Area | v0.7.0 invariant |
| --- | --- |
| Package compatibility | Supported v0.5/v0.6 RCC packages are not rejected merely for missing v0.7 metadata. |
| Modern package API | `api_version` / `required_capabilities` participate in negotiation; unknown hard requirements produce a readable incompatibility result. |
| RCC mount | Canonical internal prefix `/` is mounted below `qrc:/mods/<id>/`; legacy `/mods/<id>` is compatibility-only and namespace-contained. |
| External QML | Runs in a separate `QQmlEngine` with game-scoped service facades. This is privilege reduction, not a process sandbox. |
| Persistence | `GameSave` handles game state; `GameSettings` handles preferences; lifecycle background/close paths are durability boundaries. |
| Theme / i18n | Games should consume host theme/i18n services. Missing translations use deterministic fallback; theme changes should propagate through bindings. |
| Trust | `official`, `verified`, `native` or `plugin_level` values inside `manifest.json` cannot create authoritative trust. |
| Native/L3 | Separate reviewed path; not automatically allowed by license, manifest or source availability. |
| Optional hardware/backend | Audio/haptics capability failure must be non-fatal. |
| QA | Static validation and CI build success do not equal real-device verification. |




## Tương thích và trường hợp lỗi

- A package that builds can still fail at QML runtime.
- Qt Multimedia may be unavailable; audio failure must remain non-fatal.
- Mobile requires touch/safe-area/lifecycle verification in addition to desktop testing.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Danh sách kiểm tra phát hành

- [ ] v0.7.0 version scope is stated.
- [ ] Package/runtime identity and entry point are valid.
- [ ] QRC/RCC resources exist at the paths referenced by QML/manifest.
- [ ] User-visible strings use the localization system and placeholders are preserved.
- [ ] Persistent fields have both write and restore paths.
- [ ] Lifecycle/background/close persistence was exercised.
- [ ] Theme aliases and runtime theme switching were checked.
- [ ] Audio/haptics capability failure is safe.
- [ ] Mouse/keyboard and touch/mobile controls were reviewed where applicable.
- [ ] Publisher/trust claims come from authoritative metadata, not local manifest text.
- [ ] Static validator results are not presented as physical-device verification.

## Canonical repository references

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)

> Tên API, khóa manifest, định dạng tệp và ngữ nghĩa trust được xác định chuẩn trong mã nguồn repository. Nếu có xung đột, hợp đồng nguồn được ưu tiên.

## Trang liên quan

[Home](VI-Home) · [Getting Started](VI-Getting-Started) · [User Guide](VI-User-Guide) · [Architecture](VI-Architecture) · [Content System](VI-Content-System) · [Developer Guide](VI-Developer-Guide) · [Package & SDK](VI-Package-SDK) · [Host Services](VI-Host-Services) · [Plugin Levels](VI-Plugin-Levels) · [Theme & Localization](VI-Theme-Localization) · [Localization](VI-Localization) · [Save & Lifecycle](VI-Save-Lifecycle) · [Save System](VI-Save-System) · [Publisher Trust & Security](VI-Trust-Security) · [Security Model](VI-Security-Model) · [Build & Troubleshooting](VI-Build-Troubleshooting) · [Testing & QA](VI-Testing-QA) · [Licensing & Publishing](VI-Licensing-Publishing) · [FAQ](VI-FAQ) · [Version 0.7.0](VI-Version-0.7.0)
