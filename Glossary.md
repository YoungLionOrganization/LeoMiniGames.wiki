# Glossary

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->

**RCC / `rcc-v1`** — Qt binary resource package used by normal downloadable game/mod content. New packages use internal prefix `/` and are mounted under `/mods/<id>`.

**Built-in plugin** — C++/Qt plugin shipped with the host application.

**External RCC** — downloaded/installed QML/JS package executed through the external runtime.

**Developer RCC** — local session-only RCC loaded through Developer Lab; cannot self-escalate trust/native rights.

**Capability negotiation** — v0.7 mechanism where modern packages declare API/hard runtime requirements rather than assuming host features.

**`required_capabilities`** — modern manifest list of hard requirements. Distinct from legacy/informational `capabilities` semantics.

**Facade** — scoped compatibility/public object that preserves supported game-facing calls without exposing raw host internals.

**`Lifecycle`** — public external lifecycle context. `GameLifecycle` is an internal C++ type, not the external context name.

**`GameSave`** — durable game-state service with slots, checksummed/atomic storage, backup and migration.

**`GameSettings`** — per-game preferences; not a substitute for gameplay progress.

**Source fallback** — English UI path can return source strings directly; missing translations fall back instead of becoming fatal.

**Official / Verified / Native-L3** — trust states controlled by authoritative YoungLion metadata/policy, not by manifest self-assertion.

**Native/L3** — separately reviewed native extension path with stricter trust/provenance/platform constraints.

**Theme alias** — stable semantic presentation key; preferred over depending on raw primitive token names.

**Process sandbox** — OS/process isolation. A separate `QQmlEngine` is privilege reduction but is not a process sandbox.

**Physical-device QA** — testing on real target hardware; distinct from static validation, CI or simulator evidence.

**Source snapshot** — exact repository commit against which the Wiki's technical claims were audited; this package uses `f340c22db5bab6b6a3a99d58b891294adec5d15a`.
