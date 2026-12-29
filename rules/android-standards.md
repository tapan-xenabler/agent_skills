# Android Project Standards & Coding Guidelines

This project strictly adheres to the four foundational native Android engineering specifications maintained in the `docs/` directory:

1. **Architecture, Performance & Clean Code** ([`docs/Architecture.md`](./docs/Architecture.md)):
   - Follow MVVM/MVI with Unidirectional Data Flow (UDF) in Jetpack Compose; separate Stateful Routes from Stateless, previewable Screen composables.
   - Expose immutable screen state (`StateFlow<UiState>`) and one-off side effects (`Channel<UiEffect>`); keep Compose models `@Immutable` / `@Stable` to prevent unnecessary recompositions.
   - Never use `runBlocking` or perform synchronous disk, database, or network I/O on `Dispatchers.Main` or inside OkHttp interceptors.
   - Use deterministic, type-safe Navigation routes/keys and support **Predictive Back**.
   - Enforce **Android 15/16+ Edge-to-Edge** (`enableEdgeToEdge()`, `statusBarsPadding()`, `navigationBarsPadding()`, `imePadding()`; never use deprecated imperative system-bar color setters) and support adaptive layouts (`WindowSizeClass` / `NavigationSuiteScaffold`) across phone, foldable, and tablet postures.
   - Bind repository interfaces via DI (`@Binds` in Hilt or Koin modules); route reliable background sync through `WorkManager` with exponential backoff and explicit `foregroundServiceType` when required.
   - Maintain `dev` / `staging` / `prod` flavor isolation, Baseline Profiles for startup/scroll paths, and a minimum-version Force-Update / Maintenance gate.
   - Dispatch all analytics and non-fatal diagnostics strictly through `AnalyticsTracker` / `CrashReporter` abstractions (zero vendor SDK imports in UI/ViewModels).
   - Verify ViewModel flows with CashApp Turbine + Coroutines Test, UI visuals with Compose Screenshot tests (light, dark, 200% font scale), and critical journeys with Maestro E2E flows.

2. **Security, Privacy & Google Play Compliance — OWASP MASVS v2** ([`docs/Security.md`](./docs/Security.md)):
   - Zero tolerance for hardcoded or committed secrets (API keys, keystores, tokens, or credentials) in source, Gradle, XML, assets, or native C++.
   - Disable cleartext traffic (`cleartextTrafficPermitted="false"`); enforce TLS 1.2/1.3 and OkHttp SPKI public-key pinning on configured production hosts (`<prod-api-host>` defined in `docs/Security.md`) **with at least one independent backup pin**.
   - Protect sensitive local tokens and user data using hardware-backed Android KeyStore AES-256-GCM (Tink + DataStore / KeyStore-wrapped storage; avoid deprecated `EncryptedSharedPreferences`); bind `BiometricPrompt` to a `CryptoObject` and prefer **Credential Manager** for Passkeys/federated sign-in.
   - Never log `Authorization` headers, session cookies, secrets, PII, or regulated domain data (PHI/PCI) to Logcat, crash breadcrumbs, or analytics events.
   - Use **Play Integrity API** for device/app attestation (never deprecated SafetyNet Attestation); enable R8 full mode (`isMinifyEnabled = true`, `isShrinkResources = true`) on release builds.
   - Ensure every local NDK build (`-Wl,-z,max-page-size=16384`) and every transitive third-party `.so` satisfies **16 KB memory page size** ELF alignment for Android 15/16+ Google Play compliance.
   - Default all Android manifest components to `android:exported="false"` unless explicitly required; gate sensitive runtime permissions (camera, microphone, location, contacts, health) behind prominent in-context disclosures; provide verified in-app and web account/data deletion when accounts exist.

3. **Design System & Accessibility — WCAG 2.2 AA & EAA** ([`docs/Design.md`](./docs/Design.md)):
   - Reference colors, typography, corner radii, elevations, and spacing exclusively through `MaterialTheme` and the design tokens defined in `docs/Design.md` (zero raw hex colors or ad-hoc font/shape overrides in screen composables).
   - Externalize all user-facing strings in `strings.xml` via `stringResource` / `pluralStringResource` (zero hardcoded UI strings) and use RTL-safe `Start` / `End` layout APIs (no `Left` / `Right`).
   - **Touch Targets & Gestures (`WCAG 2.5.8` & `2.5.7`)**: Enforce ≥ `48.dp` × `48.dp` interactive targets (`Modifier.minimumInteractiveComponentSize()`) with ≥ `8.dp` spacing, and provide single-tap alternatives for every drag, slider, or swipe-only gesture.
   - **Accessible Auth (`WCAG 3.3.8`)**: Configure autofill `ContentType` on auth/OTP inputs and never block paste.
   - **Contrast, Dynamic Type & Motion**: Maintain ≥ 4.5:1 contrast for text and ≥ 3.0:1 for large text/UI graphics in Light and Dark themes; support **200% font scaling** without clipping (`heightIn(min = ...)` over fixed `height(...)`); respect OS Reduce Motion / animator duration scale.
   - **TalkBack Semantics**: Provide localized `contentDescription` on every functional icon/image, merge composite cards with `semantics(mergeDescendants = true)`, set `liveRegion = LiveRegionMode.Polite` on streaming/async status updates, and announce validation errors cleanly.

4. **Product Requirements, Offline Sync & Resilience** ([`docs/Requirement.md`](./docs/Requirement.md)):
   - Trace every feature implementation to target user personas, user stories, and Gherkin acceptance criteria in `docs/Requirement.md`.
   - Render explicit loading, empty, offline, permission-denied, and recoverable-error UI states, backed by Room/DataStore offline caching and deterministic conflict resolution (UTC timestamps / server versioning).
