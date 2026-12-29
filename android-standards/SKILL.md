---
name: android-standards
description: "Android Project Standards Engine: bootstraps, reverse-engineers, audits, and evolves 4 foundational Android specification files (Architecture.md, Security.md, Design.md, Requirement.md) for native Android repositories. In existing Android codebases, reverse-engineers Kotlin, Jetpack Compose, MVVM/MVI, Hilt, Room, and Gradle into golden standards and executes evidence-locked P0-P3 code audits (OWASP MASVS v2, Google Play API 35/36, WCAG 2.2 / EAA). In new/empty Android projects, scaffolds starter blueprints via interactive Q&A to replace boilerplate template repos so AI generates production-ready native Android code directly from markdown specifications."
---

# Android Standards Engine (`android-standards`)

The **Android Standards Engine** establishes a four-pillar documentation foundation (`Architecture.md`, `Security.md`, `Design.md`, `Requirement.md`) dedicated to **Native Android development** (Kotlin 2.x K2, Jetpack Compose, Material 3 Adaptive, Coroutines/Flow, Room, Hilt, Baseline Profiles, OWASP MASVS v2, and WCAG 2.2 / EAA accessibility).

It acts as the executable specification for AI agents and Android engineers—allowing greenfield projects to be generated cleanly without cloning heavy starter repositories, while driving evidence-locked, file-and-line code inspections and Google Play release-readiness gates on existing Android codebases.

> [!NOTE]
> This skill is specifically tailored for **Native Android**. Use `flutter-standards` for cross-platform Flutter repositories.

---

## The Four Android Foundations

| Document | Purpose | Core Contents |
| :--- | :--- | :--- |
| **`Architecture.md`** | Native Android Architecture & Performance | Live-verified stable toolchain (`compileSdk`/`targetSdk` 35/36+, AGP, Gradle wrapper, Kotlin K2, Compose BOM, Navigation 3 / Type-Safe Navigation Compose, Hilt/Koin DI, Retrofit/OkHttp, Room, DataStore), UDF (`StateFlow<UiState>` + `Channel<UiEffect>`, zero `runBlocking`), `dev`/`staging`/`prod` flavors, `build-logic` convention plugins, Baseline Profiles, Detekt/Ktlint, pluggable `AnalyticsTracker` + PII-scrubbed crash reporting, Remote Config / Force-Update gate, and CI/CD pipelines. |
| **`Security.md`** | OWASP MASVS v2 & Google Play Compliance | Full 8-domain **OWASP MASVS v2** (`STORAGE`, `CRYPTO`, `AUTH`, `NETWORK`, `PLATFORM`, `CODE`, `RESILIENCE`, `PRIVACY`), `network_security_config.xml` (no cleartext), OkHttp SPKI public-key pinning **with mandatory backup pin**, Android KeyStore AES-256-GCM, **Credential Manager** (Passkeys + Federated Sign-In), `BiometricPrompt` CryptoObject binding, **Play Integrity API** (no deprecated SafetyNet), R8 full-mode obfuscation, transitive `.so` **16 KB page-size alignment**, supply-chain/dependency verification, prominent runtime disclosures, and verified in-app + web account deletion. |
| **`Design.md`** | Material 3 Adaptive & WCAG 2.2 / EAA | Project design tokens (`MaterialTheme.colorScheme`, typography scale, documented shape/radius tokens, spacing tokens), adaptive form factors (`WindowSizeClass` + `NavigationSuiteScaffold` for phones, foldables, and tablets), Edge-to-Edge window insets, RTL (`Start`/`End`), `strings.xml` externalization, and **WCAG 2.2 AA / European Accessibility Act (EAA)**: 48×48dp touch targets (`2.5.8`), single-tap alternatives to drag/swipe (`2.5.7`), accessible authentication with autofill/paste enabled (`3.3.8`), ≥ 4.5:1 / 3.0:1 contrast, 200% font scaling without clipping, OS Reduce Motion support, and TalkBack semantics/live regions. |
| **`Requirement.md`** | Domain, Sync & Operational Resilience | App mission, target user personas, core user journeys, offline-first Room caching & optimistic UI updates, `WorkManager` exponential-backoff sync with UTC Last-Write-Wins (LWW) or server conflict resolution, FCM push & deep-link contracts, minimum-version force-update & maintenance mode behavior, pluggable telemetry catalog, and Gherkin acceptance criteria. |

---

## Workflows & Capabilities

```mermaid
graph TD
    Trigger["Invoke: 'init android standards' or 'audit android standards'"] --> CheckCorpus{"Is Workspace Empty or Existing Android Code?"}

    CheckCorpus -->|Existing Android App| ReverseEng["Reverse-Engineer Mode"]
    CheckCorpus -->|Empty / Greenfield| ScaffoldMode["Greenfield Blueprint Mode"]

    ReverseEng --> FastIndex["Index via Graphify + Trail-Code (Skeleton & Topology First)"]
    FastIndex --> ScanCode["Scan Gradle / Manifest / Flavors / Compose Theme / Data & Network"]
    ScanCode --> GenDocs["Generate docs/Architecture.md, Security.md, Design.md, Requirement.md"]
    GenDocs --> ActiveRule["Scaffold .agents/rules/android-standards.md"]

    ScaffoldMode --> QnInterview["Interactive Android Questionnaire (ask_question)"]
    QnInterview --> WebSearch["Live Web Search + Maven HTTP-200 Verification"]
    WebSearch --> TemplateGen["Generate Starter Android Blueprint docs/*.md + CI/CD Workflows"]
    TemplateGen --> CodeGen["Generate Gradle Wrapper, Version Catalog & Native Android App"]

    ActiveRule --> DayToDay["Day-to-Day Android Coding & AI Pair Programming"]
    DayToDay --> AuditCheck["Audit Mode: Evidence-Locked P0-P3 Inspection & Release Gate"]
    DayToDay --> Evolve["Evolve Mode: Upgrade Standards when AGP/Kotlin/SDKs Advance"]
```

---

## 1. Greenfield Mode (New / Empty Android Project)

When starting a fresh Android project without an existing template repository:
> **Core Principle**: Replace static boilerplate template repos. The AI agent uses the 4 generated markdown files as the single source of truth to generate 100% of a modern, compilable native Android codebase.

### Execution Steps
1. **Detect Workspace**: Check file count. Proceed in Greenfield Mode if the workspace is empty or contains only planning/design artifacts, `README.md`, or `.git`.
2. **Conduct Interactive Android Interview** (Ask one branch at a time using `ask_question`):
   - **Branch 1: Architecture, Form Factors & Modularity**: Jetpack Compose + Navigation 3 vs Type-Safe Navigation Compose; MVVM vs MVI; Single-module vs Multi-module (`build-logic` convention plugins); Phone-only vs Adaptive Foldable/Tablet (`NavigationSuiteScaffold`).
   - **Branch 2: Dependency Injection, Networking & Persistence**: Dagger Hilt vs Koin; Retrofit/OkHttp vs Ktor; Room (with KSP) vs SQLDelight; Jetpack DataStore (Proto vs Preferences).
   - **Branch 3: Environments & Secret Management**: Build flavors (`dev`, `staging`, `prod`), package ID suffixes, and secret injection mechanism (`local.properties` / Gradle `BuildConfig` via CI env vars / Secrets Gradle Plugin).
   - **Branch 4: Security, Auth & Google Play Compliance**: Target OWASP MASVS profile (`L1`, `L2`, `L2 + Resilience`); Authentication (Credential Manager / Passkeys, OAuth/OIDC, `BiometricPrompt`); TLS SPKI Certificate Pinning domains (primary + backup pin); Play Integrity API requirements; R8 full-mode hardening.
   - **Branch 5: Compose Design System & Accessibility**: Brand color tokens, font family, shape/corner-radius tokens, light/dark/dynamic-color policy, RTL localization targets, and WCAG 2.2 / EAA level.
   - **Branch 6: Domain, Offline Sync & Operational Resilience**: Target user personas, core journeys, offline Room cache & `WorkManager` sync strategy, push notifications / deep links, and minimum-version Force-Update / kill-switch behavior.
   - **Branch 7: CI/CD & Quality Gates**: GitHub Actions, Bitbucket Pipelines, GitLab CI, or Fastlane; static analysis (`Detekt` + `Ktlint`/`Spotless`), Compose Screenshot Testing, and Maestro E2E flows.
   - **Branch 8: Pluggable Observability**: Analytics & crash provider behind `AnalyticsTracker` / `CrashReporter` interfaces (Firebase Analytics + Crashlytics, Sentry, PostHog, Mixpanel, or local debug logger).
3. **Pre-Flight Live Web Search & Coordinate Verification (MANDATORY)**:
   - **Never rely on training-cutoff static versions.** Android toolchains evolve rapidly and hallucinated versions break Gradle sync.
   - Execute real-time web searches (`search_web`) against Google Android Developers release pages (`developer.android.com/jetpack/androidx/releases`), Maven Central, and Gradle distributions (`services.gradle.org/distributions`):
     - **Target SDK, AGP & Gradle:** Query `site:developer.android.com/build/releases/gradle-plugin` for the latest released production AGP and matching Gradle wrapper, plus current Google Play `targetSdk` requirement (API 35/36+). **Verify that resolved artifact coordinates return HTTP 200 on Google Maven (`dl.google.com/dl/android/maven2`)** rather than unreleased or preview numbers that 404. Note: in AGP 9.x+, Kotlin support is built-in (do not apply `org.jetbrains.kotlin.android` redundantly in Android modules).
     - **Kotlin, Compose Compiler & KSP:** Query latest stable production Kotlin 2.x release, matching `org.jetbrains.kotlin.plugin.compose`, and exact matching KSP version tag.
     - **Compose, Adaptive & Navigation:** Query latest published `androidx.compose:compose-bom`, `androidx.compose.material3.adaptive:adaptive-navigation-suite`, `androidx.activity:activity-compose`, and Navigation 3 / `navigation-compose`.
     - **Core, Lifecycle, Auth & Integrity:** Query latest published `androidx.core:core-ktx`, `androidx.lifecycle:lifecycle-runtime-compose`, `androidx.credentials:credentials`, and `com.google.android.play:integrity`.
     - **DI, Persistence, Background & Network:** Query latest `com.google.dagger:hilt-android`, `androidx.room:room-runtime`, `androidx.datastore:datastore`, `androidx.work:work-runtime-ktx`, `com.squareup.okhttp3:okhttp`, `com.squareup.retrofit2:retrofit`, and `org.jetbrains.kotlinx:kotlinx-coroutines-android`.
     - **Testing & Quality:** Query latest `app.cash.turbine:turbine`, `io.mockk:mockk`, `androidx.benchmark:benchmark-macro-junit4`, `androidx.profileinstaller:profileinstaller`, and `io.gitlab.arturbosch.detekt`.
   - **Gradle Wrapper Artifacts:** Always generate complete wrapper files (`gradlew`, `gradlew.bat`, and `gradle/wrapper/gradle-wrapper.jar`) via `gradle wrapper` so the project opens and syncs immediately in Android Studio without manual CLI bootstrap.
   - Use modern Kotlin compiler DSL (`compilerOptions { jvmTarget.set(JvmTarget.JVM_17) }`) instead of deprecated `kotlinOptions`.
4. **Scaffold Foundation Documents & CI/CD Workflows**:
   - Write `docs/Architecture.md`, `docs/Security.md`, `docs/Design.md`, and `docs/Requirement.md` with zero placeholder ambiguity.
   - Generate the selected CI/CD pipeline (`bitbucket-pipelines.yml`, `.github/workflows/android.yml`, `.gitlab-ci.yml`, or `fastlane/Fastfile`) running lint/Detekt, unit tests, screenshot validation, and signed/minified release verification.
5. **Scaffold Active Workspace Rule**:
   - Create `.agents/rules/android-standards.md` referencing the 4 `docs/*.md` specifications.
6. **Prompt to Generate Codebase**:
   - Offer to generate `gradle/libs.versions.toml`, `build.gradle.kts`, flavor configs, `network_security_config.xml`, R8 rules, `AndroidManifest.xml`, `Theme.kt`, `AnalyticsTracker`, `MainActivity.kt` (with `enableEdgeToEdge()`), and the initial feature screens directly from the 4 specs, followed by `./gradlew assembleDebug testDebugUnitTest` verification.

---

## 2. Reverse-Engineer Mode (Existing Android Codebase)

When invoked on an existing native Android repository:

### Execution Steps
1. **Token-Efficient Structural Indexing (Pre-Flight)**:
   - Prefer **`Graphify`** (module dependency graph, god-nodes, cyclic module dependencies) and **`Trail-Code`** (`trail skeleton`, `trail callers`) before reading full source files so large multi-module repositories are mapped accurately without context overflow.
2. **Analyze Codebase Across All Layers**:
   - **Build & Flavors:** Parse `gradle/libs.versions.toml`, root/app `build.gradle(.kts)`, `gradle.properties` (R8 full mode, configuration cache, JVM args), `compileSdk`/`targetSdk`/`minSdk`, product flavors, and `build-logic` convention plugins.
   - **Presentation & Adaptive UI:** Jetpack Compose BOM, Compose stability markers, Stateful Route vs Stateless Screen split, `StateFlow<UiState>` / `Channel<UiEffect>`, `enableEdgeToEdge()` & `WindowInsets`, `WindowSizeClass` / foldable responsiveness, and Navigation setup.
   - **DI, Data & Background Work:** Hilt/Koin graph, Retrofit/OkHttp interceptors & timeouts, Room entities/DAOs/migrations, DataStore, `WorkManager` constraints, and coroutine dispatchers.
   - **Security & Play Compliance:** `AndroidManifest.xml` (`android:exported`, permissions, foreground service types, deep-link `autoVerify`), `network_security_config.xml`, certificate pinning, KeyStore / `EncryptedSharedPreferences` migration status, `BiometricPrompt`, Credential Manager, Play Integrity vs deprecated SafetyNet, ProGuard/R8 rules, and native `.so` / `CMakeLists.txt` 16 KB alignment.
   - **Design System & Accessibility:** `ui/theme/` tokens (colors, typography, shapes, spacing), `res/values*/strings.xml` localization & RTL readiness, TalkBack semantics, touch targets, and dynamic font scaling.
   - **Quality, Observability & CI/CD:** Unit/Turbine tests, Compose Screenshot tests, Macrobenchmark / Baseline Profiles, Maestro E2E flows, Detekt/Ktlint config, analytics/crash abstractions, and CI/CD pipelines.
3. **Synthesize Dual-Specification Docs**:
   - Write `docs/Architecture.md`, `docs/Security.md`, `docs/Design.md`, and `docs/Requirement.md` documenting both the **Current Implementation Baseline** (with exact file references) and the **Target Golden Standards** (gap roadmap).
4. **Install Workspace Agent Rule**:
   - Scaffold `.agents/rules/android-standards.md` aligned to the project's documented tokens and architecture.

---

## 3. Audit & Enforcement Workflow (Evidence-Locked Inspection)

Run `android-standards audit` when inspecting an existing codebase, reviewing PRs, or gating a Google Play release.

### A. Automated 4-Pillar Inspection Checklist

1. **Architecture, Concurrency & Performance (`Architecture.md`)**:
   - [ ] ViewModels expose immutable `StateFlow<UiState>` and one-off `Channel<UiEffect>` / `SharedFlow` (zero mutable state leakage or uncollected `LiveData` leaks).
   - [ ] Zero thread-blocking (`runBlocking`, synchronous disk/DB/network I/O on `Dispatchers.Main` or inside OkHttp interceptors).
   - [ ] Compose screens separate Stateful Route entrypoints from Stateless, previewable Screen composables; unstable collections (`List`/`Map` without `@Immutable` or `kotlinx.collections.immutable`) do not cause runaway recompositions.
   - [ ] Navigation keys/routes are type-safe and deterministic (no random UUIDs in route constructors) and support **Predictive Back**.
   - [ ] **Android 15/16 Edge-to-Edge**: `enableEdgeToEdge()` active; zero deprecated `window.statusBarColor` / `navigationBarColor` assignments; `statusBarsPadding()`, `navigationBarsPadding()`, and `imePadding()` properly applied.
   - [ ] **Adaptive Layouts**: Tablet, foldable, and split-screen postures handled via `WindowSizeClass` / `NavigationSuiteScaffold` without hardcoded portrait locks (unless explicitly justified in `Requirement.md`).
   - [ ] Background reliable work uses `WorkManager` with network/battery constraints and exponential backoff; Foreground Services declare explicit Android 14/15+ `foregroundServiceType`.
   - [ ] **Baseline Profiles** (`profileinstaller`) configured for startup and critical scrolling paths.
   - [ ] **Observability & Resilience**: All telemetry goes through `AnalyticsTracker` with typed events (no raw vendor SDK imports in UI/ViewModels); non-fatal & crash reporting active; minimum-version **Force-Update / Maintenance Gate** implemented.
   - [ ] **Verification Pyramid**: ViewModel flows tested with `Turbine` + `kotlinx-coroutines-test`; critical screens covered by Compose Screenshot / Golden tests (light, dark, 200% font) and Maestro E2E flows.

2. **Security & Google Play Compliance — OWASP MASVS v2 (`Security.md`)**:
   - [ ] **`MASVS-STORAGE` / `CRYPTO`**: Zero hardcoded API keys, tokens, signing passwords, or secrets in Kotlin, Gradle, XML, assets, or C++; sensitive local data encrypted with hardware-backed **Android KeyStore AES-256-GCM** (note: Jetpack `security-crypto` `EncryptedSharedPreferences` is deprecated—verify Tink + DataStore or KeyStore-wrapped storage).
   - [ ] **`MASVS-NETWORK`**: `cleartextTrafficPermitted="false"` enforced in `network_security_config.xml`; TLS 1.2/1.3 enforced; OkHttp SPKI public-key pinning configured on sensitive production hosts **with at least one independent backup pin** to prevent cert-rotation outages; `Authorization`, cookies, and tokens scrubbed from logging interceptors in non-debug and release builds.
   - [ ] **`MASVS-AUTH`**: Modern auth via **Credential Manager API** (Passkeys / federated login) where applicable; `BiometricPrompt` bound to a KeyStore `CryptoObject` rather than a bypassable boolean callback; complete token & cache wipe on logout.
   - [ ] **`MASVS-PLATFORM`**: Every `Activity`, `Service`, `Receiver`, and `ContentProvider` explicitly sets `android:exported="false"` unless required; App Links use verified `android:autoVerify="true"` with strict URI parameter validation; `WebView` disables `javaScriptEnabled` / file access unless strictly scoped and never exposes unvalidated `@JavascriptInterface`.
   - [ ] **`MASVS-CODE` & Supply Chain**: Release builds enable `isMinifyEnabled = true`, `isShrinkResources = true`, and R8 full mode; debug logs stripped via R8 rules; Gradle dependencies pinned and audited for known CVEs.
   - [ ] **`MASVS-RESILIENCE`**: **Play Integrity API** used for device/binary attestation (flag deprecated **SafetyNet Attestation** as `P1 High`); root/tamper/hooking defenses match target MASVS profile.
   - [ ] **`MASVS-PRIVACY` & Google Play Mandates**:
     - Target SDK meets current Google Play requirement (API 35/36+).
     - **16 KB Memory Page Size**: Every bundled native `.so` (local NDK `-Wl,-z,max-page-size=16384` **and** all third-party AAR native libraries) passes 16 KB ELF segment alignment (`2**14`).
     - Sensitive runtime permissions (camera, microphone, background/fine location, contacts, health) are preceded by a prominent in-context disclosure.
     - Analytics, logs, and crash breadcrumbs strip all PII (email, phone, name, exact GPS) and regulated data (PHI/PCI).
     - Verified **in-app AND web account/data deletion** flow exists if the app supports account creation.

3. **Design System & Accessibility — WCAG 2.2 AA & EAA (`Design.md`)**:
   - [ ] Zero raw hex colors (`Color(0xFF...)`), magic pixel spacings, or ad-hoc font definitions inside feature composables—all reference `MaterialTheme` / documented design tokens in `docs/Design.md`.
   - [ ] Component shapes, elevations, and corner radii match `docs/Design.md` tokens.
   - [ ] Zero hardcoded user-visible strings in Kotlin/Compose (`stringResource(R.string.*)` with pluralization via `pluralStringResource`).
   - [ ] Strictly RTL-safe modifiers and paddings (`Start`/`End`, `Arrangement.spacedBy`, `autoMirrored` icons—zero `Left`/`Right`).
   - [ ] **Touch Targets (`WCAG 2.5.8`)**: All interactive controls meet ≥ `48.dp` × `48.dp` (`Modifier.minimumInteractiveComponentSize()`) with ≥ `8.dp` separation.
   - [ ] **Gesture Alternatives (`WCAG 2.5.7`)**: Every swipe-to-dismiss, drag-to-reorder, or slider interaction offers a single-tap accessible alternative.
   - [ ] **Accessible Auth (`WCAG 3.3.8`)**: Login/OTP fields set proper `KeyboardOptions` + autofill `ContentType` and never block clipboard paste.
   - [ ] **Contrast & Dynamic Type**: Text ≥ 4.5:1 contrast, large text/icons/borders ≥ 3.0:1 in both Light and Dark themes; layouts scale cleanly to **200% font size** without text clipping (`heightIn(min = ...)` instead of fixed `height(...)` on text containers).
   - [ ] **Motion & Screen Reader (`TalkBack`)**: Animations respect OS Animator Duration Scale / Reduce Motion; functional icons/images provide localized `contentDescription`; composite rows/cards use `semantics(mergeDescendants = true)`; streaming/async status updates set `liveRegion = LiveRegionMode.Polite` and validation errors announce cleanly.

4. **Requirement & Offline Sync Alignment (`Requirement.md`)**:
   - [ ] Every implemented screen/flow traces to a requirement and Gherkin acceptance scenario in `docs/Requirement.md`.
   - [ ] Empty, loading, offline, permission-denied, and recoverable-error states are explicitly rendered (no blank screens or raw exception messages).
   - [ ] Offline reads (Room/DataStore), queued writes, and deterministic conflict resolution (UTC timestamps / server version vectors) match `docs/Requirement.md`.

### B. Evidence-Locked Audit Output Contract (MANDATORY)

Never return vague summaries during an audit. Structure every audit response (and write `docs/audit/standards-audit-report.md` + optional `findings.json` when performing a full repo inspection) using this contract:

- **Severity Definitions**:
  - **`P0 — CRITICAL (Release Blocker)`**: Google Play rejection risk (API target, missing account deletion, unaligned 4 KB `.so` on API 35+), committed secret/API key, cleartext auth/PII, crash/ANR on main thread, broken encryption/auth bypass.
  - **`P1 — HIGH`**: OWASP MASVS v2 control failure, WCAG 2.2 AA / EAA accessibility blocker, deprecated SafetyNet/EncryptedSharedPreferences in security path, memory leak, unpinned high-risk endpoint or missing backup pin, direct vendor analytics coupling leaking PII.
  - **`P2 — MEDIUM`**: Architecture/UDF drift, unstable Compose state causing jank, hardcoded UI strings or raw hex colors, missing unit/screenshot test coverage, missing offline/error state UI.
  - **`P3 — LOW`**: Minor lint/Detekt violations, naming conventions, documentation drift.
- **Per-Finding Format**:
  1. `[ID] [Severity] [Pillar / MASVS or WCAG Tag]` — Short title
  2. **Location**: Clickable `[File.kt](file:///abs/path/File.kt#L10-L25)` with exact line range
  3. **Violated Standard**: Exact clause in `docs/Architecture.md`, `Security.md`, `Design.md`, or `Requirement.md`
  4. **Evidence**: Concise code excerpt or configuration proof
  5. **Remediation**: Drop-in replacement snippet or exact command
- **Release Gate Verdict**: Conclude with summary counts (`P0` / `P1` / `P2` / `P3`) and an explicit **`RELEASE VERDICT: PASS`** (`0` P0 and `0` P1) or **`RELEASE VERDICT: BLOCKED`**.

---

## 4. Evolution Workflow (Updating Android Standards)

When upgrading Android dependencies, target SDKs, or architectural patterns (e.g., adopting new Android API levels, migrating KMP shared modules, or upgrading AGP/Kotlin):
1. **Live Web Search & Maven Check:** Query Google Maven (`dl.google.com/dl/android/maven2`), Maven Central, and `developer.android.com` via `search_web` and confirm HTTP 200 availability for every target version coordinate.
2. **Update Foundation Docs:** Update `docs/Architecture.md`, `docs/Security.md`, `docs/Design.md`, or `docs/Requirement.md` and append a dated entry to the document's **Revision History**.
3. **Sync Workspace Rules & Catalog:** Propagate updated constraints into `.agents/rules/android-standards.md`, `gradle/libs.versions.toml`, and `gradle-wrapper.properties`.
4. **Verify Build & Compliance:** Run `./gradlew check testDebugUnitTest`, ELF 16 KB alignment verification, and static analysis (`detekt` / `lintRelease`) to confirm zero regressions.
