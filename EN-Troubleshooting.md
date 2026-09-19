<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Troubleshooting -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Troubleshooting

## Package does not load

Check, in order:

1. `manifest.json` parses;
2. package ID matches the expected mount namespace;
3. `Main.qml` or declared entry exists;
4. RCC prefix is `/` for new content, or a contained legacy `/mods/<id>` prefix;
5. QML imports are public/available;
6. no missing QRC alias/resource;
7. Developer Lab diagnostics show no parse/runtime error.

## “Works on PC, not Android”

Audit resource URLs, filename case, audio backend assumptions, touch input, safe-area layout and lifecycle/background behavior. Desktop filesystem paths must not be used as a substitute for packaged resources.

## Save is missing progress

List every persistent field and verify the full chain:

```text
state → GameSave.set → save → disk → reload → load → restored state
```

Then test app background/close immediately after an important action.

## Translation falls back unexpectedly

Verify locale key parity, normalized locale code, package default locale and initialization timing. Do not leave an empty translation value as a “translated” key.

## Theme looks wrong

Check semantic alias usage, fallback behavior and whether the game hardcoded colors/metrics that should come from `GameTheme`.

## First click/tap is ignored

Look for transition/input gates, focus changes, overlapping MouseAreas/handlers and state conditions that consume the first event.

## CI passes but runtime fails

Static validation is not physical-device QA. Reproduce in the actual runtime/toolchain and capture QML diagnostics.
