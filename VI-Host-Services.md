# Host Services — Tiếng Việt — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Trang này mô tả chi tiết Host Services cho LeoMiniGames v0.7.0. Nội dung kết hợp các bước thực tế dành cho người dùng, nhà phát triển, nhà xuất bản và người bảo trì với các quy tắc runtime và gói chính xác.

**Ngôn ngữ này được ứng dụng v0.7.0 hỗ trợ.**

Nguyên tắc chính của v0.7.0 là giữ tương thích với nội dung legacy được hỗ trợ, đồng thời hướng nội dung mới đến scoped host services, capability negotiation và xác thực rõ ràng.

Trước khi coi thay đổi là hoàn tất, cần xác minh hành vi runtime, tài nguyên, bản địa hóa, lưu trữ, lifecycle, input, audio và đường đóng gói desktop/mobile liên quan.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Tóm tắt hợp đồng bản địa hóa

Trong v0.7.0, các gói RCC v0.5/v0.6 được hỗ trợ vẫn hợp lệ khi thiếu `api_version`; gói hiện đại thương lượng `api_version` và `required_capabilities`. RCC mới dùng tiền tố nội bộ `/` và được mount dưới `qrc:/mods/<id>/`; bố cục lịch sử `/mods/<id>` chỉ được chấp nhận khi namespace nằm hoàn toàn trong gói. QML bên ngoài chạy trong một `QQmlEngine` riêng với facade giới hạn theo game; điều này giảm đặc quyền nhưng không phải process sandbox. Trạng thái bền vững dùng `GameSave`, tùy chọn dùng `GameSettings`, còn trust Official/Verified/Native-L3 đến từ metadata YoungLion có thẩm quyền chứ không từ `manifest.json`. Audio và haptics là capability tùy chọn và phải thất bại an toàn.

## Yêu cầu phát hành và QA

Trước khi phát hành, hãy kiểm tra QML và resource, `save → disk → reload → restore`, background/foreground và đóng ngay sau thao tác quan trọng, đổi ngôn ngữ/theme khi runtime, parity placeholder, mouse/keyboard desktop và touch/safe-area mobile, fallback audio/haptics, namespace RCC và trust metadata. CI, validator tĩnh, simulator và cross-build là bằng chứng nhưng không thay thế QA trên thiết bị thật.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Quy trình thực tế

1. Acquire services from the game context; do not discover host internals dynamically.
2. Probe capability or handle no-op behavior for optional features.
3. Keep persistent state in the correct service domain.
4. React to lifecycle events and force durable save at background/close boundaries.
5. Use semantic input/actions rather than per-layout key assumptions.

## Hợp đồng v0.7.0 chính xác

The game-facing service surface: theme, i18n, save, settings, audio, haptics, input, lifecycle, stats, achievements, resources, logging, events, random and clock.

- GameTheme exposes semantic presentation tokens.
- GameI18n resolves locale fallback and runtime language changes.
- GameSave provides game-state persistence; GameSettings is preference-only.
- GameAudio/Haptics fail safely when a backend/capability is unavailable.
- GameInput centralizes actions and physical keyboard handling.
- `Lifecycle` provides pause/resume/background/foreground/save/close boundaries.
- GameResources and GameLogger are package-scoped.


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


```text
GameTheme      semantic theme tokens/surfaces
GameI18n       text + locale fallback
GameSave       durable gameplay state
GameSettings   per-game preferences
GameAudio      SFX/music groups
Haptics        optional tactile feedback
GameInput      actions and analog values
Lifecycle      pause/resume/background/save/close
GameStats      bounded counters/scores
Achievements   unlock/progress state
GameResources  package-scoped resource lookup
GameLogger     scoped diagnostics
GameRandom     deterministic PRNG
GameClock      lifecycle-friendly monotonic clock
GameEvents     local in-game event bus
```


## Tương thích và trường hợp lỗi

- Legacy names are facades, not raw host objects.
- GameEvents is local to one game, not a cross-plugin message bus.
- GameRandom state must be saved when deterministic continuation matters.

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

- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)
- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

> Tên API, khóa manifest, định dạng tệp và ngữ nghĩa trust được xác định chuẩn trong mã nguồn repository. Nếu có xung đột, hợp đồng nguồn được ưu tiên.

## Trang liên quan

[Home](VI-Home) · [Getting Started](VI-Getting-Started) · [User Guide](VI-User-Guide) · [Architecture](VI-Architecture) · [Content System](VI-Content-System) · [Developer Guide](VI-Developer-Guide) · [Package & SDK](VI-Package-SDK) · [Host Services](VI-Host-Services) · [Plugin Levels](VI-Plugin-Levels) · [Theme & Localization](VI-Theme-Localization) · [Localization](VI-Localization) · [Save & Lifecycle](VI-Save-Lifecycle) · [Save System](VI-Save-System) · [Publisher Trust & Security](VI-Trust-Security) · [Security Model](VI-Security-Model) · [Build & Troubleshooting](VI-Build-Troubleshooting) · [Testing & QA](VI-Testing-QA) · [Licensing & Publishing](VI-Licensing-Publishing) · [FAQ](VI-FAQ) · [Version 0.7.0](VI-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Host-Services) · [🌐](Languages)
