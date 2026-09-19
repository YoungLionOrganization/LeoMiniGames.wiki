# Wiki Maintenance

This package is designed to be published to `YoungLionOrganization/LeoMiniGames.wiki.git` without deleting unrelated human-authored pages.

## Update order

1. Update the LeoMiniGames source/schema/policy first.
2. Update English canonical technical pages.
3. Update the localized core summaries whose behavior changed.
4. Run `python tools/validate_wiki.py`.
5. Review the generated manifest and publish with `publish_wiki.bat`.

## Compatibility discipline

Do not silently rewrite v0.7.0 history when a future release changes a contract. Add a version note or a separate version page and document migration/fallback behavior.

## Safety

The publisher updates managed files but preserves unrelated wiki files. Use `-DryRun` before a large migration. Credentials and tokens must never be placed into wiki Markdown or the package.
