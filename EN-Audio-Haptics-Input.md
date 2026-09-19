<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Audio-Haptics-Input -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Audio, haptics and input

## Audio

Qt Multimedia is optional. `GameAudio` is the package-facing abstraction and supports effects, music, preload, pause/resume and grouped volume.

A game must not crash because a backend, codec or platform audio path is unavailable. Avoid assuming an RCC/external-file URL that works on desktop will behave identically on Android/iOS.

## Haptics

Use the host `Haptics` service. Unsupported platforms or missing vibrator capability should be a no-op, not a fatal error. Haptics should reinforce meaningful feedback rather than fire continuously.

## Input

Use action-oriented `GameInput` where possible. Standard actions include movement, jump, fire and pause.

Desktop expectations:
- mouse;
- keyboard;
- arrows and logical actions;
- keyboard-layout-safe handling for common movement controls.

Mobile expectations:
- tap/swipe/drag;
- adequate touch targets;
- safe-area aware controls;
- input disabled or gated during transitions when double actions could corrupt state.

## Responsive behavior

Do not tune controls for one reference resolution. Test small phones, wide desktop windows, high DPI and long localized labels.
