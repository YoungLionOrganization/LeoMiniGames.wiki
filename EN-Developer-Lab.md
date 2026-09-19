<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Developer-Lab -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Developer Mode and Developer Lab

Developer Lab is the preferred local iteration path for RCC packages.

## What it should inspect

- package ID and version;
- API version and required capabilities;
- manifest validity;
- RCC mount layout;
- entry point;
- requested/native capabilities;
- localization/save declarations;
- resource namespace;
- diagnostics from QML load/runtime.

## Session-only mount model

A local RCC is copied to a session cache and mounted for testing. It is not silently inserted into the normal installed-content database and should not persistently shadow an installed package with the same ID.

Restarting the app should not automatically remount a developer package unless an explicit future feature says otherwise.

## Privilege rule

Developer convenience is not a trust bypass. A local manifest cannot grant Official/Verified/Native/L3 status.

## Diagnostics

Fix the first concrete parse/load/runtime error, rerun validation, then check for secondary errors. Export diagnostics with file, line, severity and package identity when reporting issues.
