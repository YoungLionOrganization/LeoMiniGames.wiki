# Documentation Versioning Policy

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->

This Wiki is explicitly scoped to **LeoMiniGames v0.7.0** and audited against repository snapshot `f340c22db5bab6b6a3a99d58b891294adec5d15a`. Documentation versioning is separate from package versions and from a package's negotiated host API version.

## Source pin

Exact API names, manifest/schema fields, build constants, trust/security semantics and legal references are pinned to a known repository commit. A future Wiki regeneration should record a new snapshot rather than quietly implying that the old audit examined newer code.

## Historical behavior

When v0.8+ changes a contract that matters to v0.7 packages, preserve the v0.7 behavior in a version page or migration section. “Latest documentation” must not erase the reason a legacy package behaves differently.

## Canonical vs localized prose

English is canonical for exact identifiers and source-backed semantics. Localized pages may explain the same contract in the reader's language, but API/context names, manifest keys, paths and license identifiers stay literal. Non-English prose is a complete documentation draft and should remain open to native-speaker editorial correction without altering the technical contract.

## Deprecation

A page or API should not disappear without a migration route when existing links/packages rely on it. Use compatibility aliases, explicit “moved to” pages, or publisher-managed pruning of obsolete **LeoMiniGames-managed** duplicates. Unrelated user-created Wiki pages are not removed by the publisher.

## Evidence labels

Keep these states distinct: static/source validated, compiled, CTest executed, packaged artifact smoke-tested, simulator-tested, and physical-device tested. A new CI matrix row is not automatically a real-device verification claim.

## Release documentation gate

Before public release, verify version agreement across CMake/application metadata, Android versionName/versionCode, changelog/release notes, installer/artifact naming and Wiki version pages. Record known signing/notarization/device-test limitations instead of hiding them.

See [Source Audit](Source-Audit), [Wiki Maintenance](Wiki-Maintenance) and [Version 0.7.0](EN-Version-0.7.0).
