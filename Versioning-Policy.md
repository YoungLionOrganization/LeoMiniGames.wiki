# Wiki Versioning and Source-Pinning Policy

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->

This policy governs Wiki maintenance across LeoMiniGames releases. Current audited scope: **v0.7.0**, source snapshot `f340c22db5bab6b6a3a99d58b891294adec5d15a`.

## Never mix these versions

Application version, external host API version, RCC package version, save schema version, theme/package version, license/terms version and Wiki revision are distinct values. A package version bump does not automatically change `api_version`; a Wiki update does not mutate historical runtime behavior.

## Pinned technical claims

Build constants, context service names, manifest fields, file-format details and security/trust statements should cite or identify the source snapshot used for the audit. When `main` changes after that snapshot, regenerate/re-audit rather than silently calling the old Wiki “latest”.

## Historical pages

Preserve materially different v0.7 behavior when future versions are documented. Migration notes should explain old → new behavior and compatibility/fallback. Links used by old packages/issues should receive aliases or redirects when practical.

## Translation/version relationship

Technical identifiers stay canonical. Prose can be updated editorially without changing the contract. If a localized page materially changes meaning, compare it against the canonical source-backed page before publication.

## Release gate

A release-facing Wiki update is complete only when source version, build metadata, release notes, compatibility, licensing, platform matrix and user/developer paths agree. Unknown physical-device status must remain explicitly unknown.
