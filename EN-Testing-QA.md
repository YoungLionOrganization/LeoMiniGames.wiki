# Testing and QA — v0.7.0

A validator PASS, successful compilation, CI artifact, simulator run and real-device QA are different evidence levels. LeoMiniGames documentation must not collapse them into one claim.

## Required layers

1. Static validation: JSON/QRC/i18n/version/security/source checks.
2. Qt build + CTest where the toolchain is available.
3. Runtime smoke test: launch shell, load built-ins, install/mount representative RCC content.
4. Persistence regression: state → save → disk → reload → restore → same state.
5. Lifecycle regression: background/foreground/close during state changes.
6. Input/UX: mouse, keyboard, tap, long-press, swipe/drag, safe areas and high DPI.
7. Platform QA: Windows, Linux, Android, iOS/iPadOS and macOS where hardware is available.

The repository's `BUG_HUNTER_AUDIT.md`, `GAMER_AUDIT.md`, `BUILD_MATRIX.md` and validators are evidence sources, not substitutes for physical-device tests.
