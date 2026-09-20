# Source Audit — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->

Audit target: `YoungLionOrganization/LeoMiniGames` `main@f340c22db5bab6b6a3a99d58b891294adec5d15a`.

## Corrections applied to this Wiki

1. **Build floor:** root `CMakeLists.txt` says CMake 3.21+, C++20, Qt 6.5+. `docs/BUILDING.md` says CMake 3.24+; the Wiki follows the build file and records the discrepancy.
2. **Qt Multimedia:** root CMake probes Multimedia with `QUIET`; audio can fall back silently. It is not a universal configure-time hard dependency.
3. **Lifecycle API name:** external RCC service map exposes `Lifecycle` via a facade. `GameLifecycle` is an internal C++ type and is not advertised as an external context property.
4. **Apple CI:** current build matrix distinguishes arm64 device from x86_64 simulator. It explicitly does not claim a usable arm64-simulator Qt slice for the current online lane.
5. **Language resources:** `LanguageManager` exposes 23 runtime languages. English returns source strings directly; QRC bundles 22 non-English translation JSON resources. The repository's `en.json` is not the English QRC runtime mechanism.
6. **Old doc headings:** `docs/PLUGIN_API.md` still says 0.6 and `docs/THEMING.md` says 0.6.2. The Wiki cross-checks them against v0.7 source/sdk/schema rather than treating the heading as a current-version declaration.
7. **Manifest:** v0.7 schema includes `theme_support`, `theme_surfaces`, `api_version`, `min_api_version` and `required_capabilities` in addition to legacy fields.
8. **Trust:** package manifest fields cannot create Official/Verified/Native-L3 authority; canonical YoungLion trust metadata/policy is authoritative.
9. **License transition:** current host is source-available under `LicenseRef-LMG-SAPEL-1.0`; older lawfully received GPL-labelled copies retain rights granted for those copies. Current licensing is not retroactively rewritten.
10. **F-Droid:** current source-available edition must not be described as eligible for official F-Droid main; `docs/F_DROID_TRANSITION.md` is authoritative over legacy tombstone/readiness paths.
11. **Developer licensing doc:** `docs/DEVELOPER_LICENSING.md` is now a tombstone pointing to current licensing material, so the Wiki no longer treats it as an authoritative current policy page.
12. **Duplicate Wiki pages:** older short TR/AZ duplicate pages were removed from the package and added to an explicit managed prune list; their topics are covered by the 20-page language matrix.

## Remaining repository documentation debt

This Wiki does not edit the main repository. The CMake/docs build-floor mismatch and historical 0.6/0.6.2 headings therefore still exist upstream until separately corrected. They are documented here so Wiki readers are not misled.

## Source precedence

For exact identifiers and behavior, the audited source/schema/build files take precedence over stale prose. For legal rights, the controlling license/terms text takes precedence over Wiki summaries.
