<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Contributing -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Contributing to the wiki and project

## Wiki changes

Update English canonical content first for technical contract changes. If you also update a translation, keep the same page ID. Run:

```text
python tools/validate_wiki.py
```

Do not translate code identifiers, manifest field names or API method names.

## Translation review

Security, licensing, publisher-trust and API contract translations should be human-reviewed before being marked complete. If review is missing, keep the English fallback instead of publishing confident but unverified legal/security wording.

## Project contributions

Follow the repository contribution and license/CLA requirements. Keep backward compatibility in mind when changing public package behavior.

## Documentation quality

A page should state:
- which LeoMiniGames version it describes;
- whether a behavior is canonical, optional or legacy;
- platform limitations when known;
- whether a statement comes from runtime code, build configuration or physical-device testing.

Avoid claiming that a platform is “verified” solely because CI compiled it.
