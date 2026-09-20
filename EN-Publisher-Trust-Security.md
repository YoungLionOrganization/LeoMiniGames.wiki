# Publisher Trust and Security — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->

Publisher identity, package copyright license and execution trust are separate concepts. A package can be legally distributable yet still lack YoungLion Verified or Native/L3 authority.

## Authoritative trust

YoungLion Official/Verified/Native-L3 status is accepted only from an authoritative YoungLion trust boundary. A local `manifest.json` or a third-party/custom catalog cannot mint those badges by copying fields such as `official`, `verified`, `reviewed`, `native` or `plugin_level`.

Historical canonical catalog rows that predate modern publisher metadata may be compatibility-mapped only inside the canonical YoungLion boundary. That compatibility mapping must not be generalized to custom catalogs.

## External RCC boundary

External QML/JS is treated as untrusted application content. It is inspected before mount and executes in a separate `QQmlEngine` with game-scoped facades. This reduces privilege but is **not a process sandbox**; CPU/memory abuse remains possible within the process.

RCC ID/entry/path/size/hash and namespace are validated. Legacy `/mods/<id>` layouts are accepted only when fully contained, preventing compatibility from becoming host namespace injection.

## Network

Catalog/ticket traffic uses HTTPS, bounded responses, timeout/redirect policy and integrity checks. Modern installed v0.7 packages require a declared HTTPS capability; legacy installed packages retain their compatibility behavior. Developer-local RCC networking remains disabled.

## Native/L3

Native/L3 is a separate high-trust reviewed path. Current loading requires authoritative reviewed trust information plus matching Qt/API/provenance/hash expectations. Dynamic native loading is disabled on Android and iOS in the current design. Manifest/license text alone cannot grant it.

## Publisher terms

Publishing through YoungLion is governed separately from the host license and the package's end-user license. Current Publisher Terms use versioned acceptance and can bind package/publisher review, privacy, security, IP and Native/L3 requirements. Backend state—not a manifest checkbox—is authoritative for acceptance/trust.

## Incident/reporting hygiene

Security reports should include version/platform/package diagnostics but remove credentials, bearer tokens, private save data and personal account information. Do not publish an immediately exploitable vulnerability before a fix when responsible reporting can reduce harm.

Canonical sources: [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/f340c22db5bab6b6a3a99d58b891294adec5d15a/SECURITY.md), [`docs/YOUNGLION_DEVELOPER_PUBLISHER_TERMS_1.0.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/f340c22db5bab6b6a3a99d58b891294adec5d15a/docs/YOUNGLION_DEVELOPER_PUBLISHER_TERMS_1.0.md) and [`docs/NATIVE_L3_PUBLISHER_ADDENDUM_1.0.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/f340c22db5bab6b6a3a99d58b891294adec5d15a/docs/NATIVE_L3_PUBLISHER_ADDENDUM_1.0.md).
