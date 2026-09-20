# Support and Reporting

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->

A useful report makes it possible to reproduce the problem without exposing secrets.

## Include

LeoMiniGames version, platform/CPU/ABI, installation/artifact type, game/mod/theme ID and version, whether content is built-in/installed/developer RCC, exact reproduction steps, expected vs actual behavior, relevant diagnostics and whether the problem survives a clean restart/reinstall.

For persistence issues include the action that should have saved, whether background/close occurred, slot/schema information and whether backup restore changes the result. For package issues include manifest/API/capability and RCC layout information. For UI issues include resolution/orientation/input method/language/theme.

## Remove

Bearer tokens, API keys, developer credentials, authorization headers, private account identifiers, personal save content not required for reproduction and signing secrets/keystores.

## Security reports

Use responsible/private reporting for immediately exploitable vulnerabilities when available. State version, affected boundary and minimal reproduction evidence without publishing live credentials or unnecessary victim data.

## Evidence labels

Say whether the result came from static source review, CI, simulator/emulator or a real physical device. This distinction is especially important for audio, haptics, lifecycle, safe areas, signing and installer behavior.
