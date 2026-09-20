# Build & Troubleshooting — ไทย — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

หน้านี้อธิบาย Build & Troubleshooting สำหรับ LeoMiniGames v0.7.0 อย่างละเอียด โดยรวมขั้นตอนการใช้งานจริงเข้ากับกฎ runtime และ package ที่ชัดเจน

**เอกสารในภาษานี้สมบูรณ์แล้ว แต่การรองรับภาษาในแอปยังอยู่ในแผนและไม่ถือว่ารองรับใน v0.7.0**

หลักสำคัญคือรักษาเนื้อหา legacy ที่รองรับไว้ และให้เนื้อหาใหม่ใช้ scoped host services, capability negotiation และการ validation อย่างชัดเจน

ก่อนถือว่าการเปลี่ยนแปลงเสร็จสมบูรณ์ ให้ตรวจสอบพฤติกรรม runtime, resources, localization, persistence, lifecycle, input, audio และเส้นทาง packaging desktop/mobile ที่เกี่ยวข้อง

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## สรุปสัญญาฉบับแปล

ใน v0.7.0 แพ็กเกจ RCC v0.5/v0.6 ที่รองรับยังใช้งานได้แม้ไม่มี `api_version`; แพ็กเกจสมัยใหม่เจรจา `api_version` และ `required_capabilities` แพ็กเกจ RCC ใหม่ใช้ prefix ภายใน `/` และ host mount ไว้ใต้ `qrc:/mods/<id>/`; layout แบบเดิม `/mods/<id>` จะยอมรับเฉพาะเมื่อ namespace ถูกจำกัดอยู่ในแพ็กเกจทั้งหมด QML ภายนอกทำงานใน `QQmlEngine` แยกต่างหากผ่าน game-scoped facade ซึ่งช่วยลดสิทธิ์แต่ไม่ใช่ process sandbox สถานะเกมถาวรใช้ `GameSave`, การตั้งค่าใช้ `GameSettings`, และ trust แบบ Official/Verified/Native-L3 ต้องมาจาก metadata YoungLion ที่มีอำนาจ ไม่ใช่ `manifest.json` Audio และ haptics เป็น capability ทางเลือกและต้องล้มเหลวอย่างปลอดภัย

## ข้อกำหนดด้าน release และ QA

ก่อนเผยแพร่ให้ตรวจ QML/resources, `save → disk → reload → restore`, background/foreground และการปิดทันทีหลังการกระทำสำคัญ, การเปลี่ยนภาษา/ธีมระหว่าง runtime, placeholder parity, desktop mouse/keyboard และ mobile touch/safe-area, fallback ของ audio/haptics, RCC namespace และ trust metadata ผล CI, static validator, simulator และ cross-build เป็นหลักฐาน แต่ไม่แทน QA บนอุปกรณ์จริง

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## ขั้นตอนการทำงานจริง

1. Run source/static validators.
2. Configure with the target Qt kit/toolchain.
3. Build and run CTest where supported.
4. Stage/deploy platform runtime dependencies.
5. Verify artifact names, checksums and signatures.
6. Run physical QA for audio, haptics, lifecycle, touch/safe area and update compatibility.

## สัญญา v0.7.0 ที่แม่นยำ

CMake/Qt requirements, desktop/mobile packaging, common runtime failures, Android signing and the distinction between CI build success and real-device QA.

- Source floor is Qt 6.5+ with C++20 and CMake; local Qt 6.11.1 is supported.
- CI may use Qt 6.10.2 for online package reliability without redefining the source floor.
- Release targets include desktop archives/installers, Android APK/AAB and test-oriented Apple artifacts.
- Android signing secrets belong in GitHub Actions secrets, never the repository.
- Static validators do not replace a real Qt build or device test.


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


```bash
python3 tools/source_guard.py
python3 tools/validate_project.py
python3 tools/sanity_check.py
python3 tools/security_audit.py
python3 tools/validate_i18n.py
python3 tools/validate_distribution.py
python3 tools/audit_prebuilt_binaries.py
python3 tools/validate_v070.py
```


## ความเข้ากันได้และกรณีผิดพลาด

- Do not call unsigned macOS/iOS artifacts notarized/App-Store-ready.
- Do not assume Android external RCC audio works because desktop does.
- Do not ignore QML runtime warnings after a successful compile.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## รายการตรวจสอบก่อนเผยแพร่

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

- [`docs/BUILDING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/BUILDING.md)
- [`docs/GITHUB_RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/GITHUB_RELEASES.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

> ชื่อ API, manifest keys, file formats และ trust semantics อ้างอิงตาม repository source หากมีข้อขัดแย้งให้ยึด source contract

## หน้าที่เกี่ยวข้อง

[Home](TH-Home) · [Getting Started](TH-Getting-Started) · [User Guide](TH-User-Guide) · [Architecture](TH-Architecture) · [Content System](TH-Content-System) · [Developer Guide](TH-Developer-Guide) · [Package & SDK](TH-Package-SDK) · [Host Services](TH-Host-Services) · [Plugin Levels](TH-Plugin-Levels) · [Theme & Localization](TH-Theme-Localization) · [Localization](TH-Localization) · [Save & Lifecycle](TH-Save-Lifecycle) · [Save System](TH-Save-System) · [Publisher Trust & Security](TH-Trust-Security) · [Security Model](TH-Security-Model) · [Build & Troubleshooting](TH-Build-Troubleshooting) · [Testing & QA](TH-Testing-QA) · [Licensing & Publishing](TH-Licensing-Publishing) · [FAQ](TH-FAQ) · [Version 0.7.0](TH-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Build-Troubleshooting) · [🌐](Languages)
