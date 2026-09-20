# Translation Quality and Coverage

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->

The package contains the same 20 core subjects for all **41 documentation languages**. Of those, **23** correspond to application languages exposed by v0.7.0; **18** are documentation-ready/planned application languages.

## What “complete draft” means

A language has every core page, substantive localized explanation, navigation/status metadata and the same technical subject coverage. It does **not** mean a native speaker has certified every sentence. Exact API names, manifest keys, paths and license identifiers remain canonical.

Each non-English core page keeps an optional collapsed canonical-English technical appendix for precise identifiers/source-backed invariants. The appendix is supplemental; validators check that common raw-English boilerplate does not leak into the main visible localized section.

## Why this distinction exists

Calling an AI/machine-assisted draft “native-quality verified” would be inaccurate. Conversely, leaving only a translated Home page is not acceptable coverage. The Wiki therefore tracks structural/content completeness separately from native editorial review.

## High-priority human review

Prioritize Arabic/Persian/Hebrew/Urdu RTL rendering, CJK terminology/font/line-breaking, legal/publisher summaries and highly technical security/save/API wording. Native edits must preserve literal code/API tokens.

## Application translation is separate

The application itself may have missing strings in a supported locale and fall back to English source text. Wiki completeness must not be used to claim 100% application-string translation coverage.
