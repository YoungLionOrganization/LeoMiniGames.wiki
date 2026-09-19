# Language Expansion Policy — LeoMiniGames v0.7.0

The application source is the authority for what languages are actually supported by v0.7.0. Wiki planning must never turn a future translation target into a false runtime-support claim.

## Current support

The v0.7.0 resource tree contains **23 application locales**. Every one of those locales has complete core wiki parity in this package.

## Planned candidates

The planned set expands coverage without changing v0.7.0 runtime claims. Selection is based on a mix of user reach, regional relevance to the YoungLion ecosystem, script/layout diversity and practical QA value. It includes:

- Central/Eastern Europe: Bulgarian, Czech, Hungarian, Romanian, Slovak, Serbian.
- Northern Europe: Danish, Finnish, Norwegian Bokmål.
- Caucasus/Central Asia: Georgian, Kazakh, Uzbek.
- Middle East/RTL: Hebrew and Urdu.
- South/Southeast Asia: Bengali, Malay, Thai and Filipino.

Before any planned locale becomes a supported app locale it needs actual application resources, key/placeholder parity, font coverage, layout testing, runtime language switching and native-speaker review where possible. RTL languages additionally require directionality and mixed LTR/RTL testing.

## Do not grow without policy

Adding every language as a stub makes the wiki noisy and creates maintenance debt. New planned locales should be added when there is a realistic path to application support or a meaningful documentation audience.
