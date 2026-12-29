---
name: flutter-standards
description: "Flutter Project Standards Engine: bootstraps, reverse-engineers, audits, and evolves 4 foundational Flutter specification files (Architecture.md, Security.md, Design.md, Requirement.md) for cross-platform Flutter (Dart, iOS & Android) repositories. In existing Flutter codebases, reverse-engineers Dart 3, Riverpod/BLoC, go_router, Dio, Drift, Impeller performance, and native ios/ + android/ shells into golden standards and executes evidence-locked P0-P3 code audits (OWASP MASVS v2, Apple App Store & Google Play compliance, WCAG 2.2 / EAA). In new/empty Flutter projects, scaffolds starter blueprints via interactive Q&A so AI generates production-ready Flutter apps directly from markdown specifications."
---

# Flutter Standards Engine (`flutter-standards`)

The **Flutter Standards Engine** establishes a four-pillar documentation foundation (`Architecture.md`, `Security.md`, `Design.md`, `Requirement.md`) dedicated to **Cross-Platform Flutter & Dart Engineering** (latest stable Flutter & Dart SDK with Impeller, Riverpod / BLoC, `go_router`, `dio`, `drift`, type-safe native interop via Pigeon/FFI, Swift Package Manager, OWASP MASVS v2, Dual-Store Apple App Store + Google Play compliance, and WCAG 2.2 / EAA accessibility).

It serves as the executable specification for AI agents and Flutter engineers—replacing brittle starter template repositories in greenfield projects while powering evidence-locked, file-and-line inspections across `lib/`, `pubspec.yaml`, `android/`, and `ios/` in existing Flutter codebases.

> [!NOTE]
> This skill is specifically tailored for **Cross-Platform Flutter (Dart + iOS & Android native shells)**. Use `android-standards` for pure Native Kotlin/Compose Android repositories and `ios-code-audit` for pure Native Swift/SwiftUI repositories.

---

## The Four Flutter Foundations

| Document | Purpose | Core Contents |
| :--- | :--- | :--- |
| **`Architecture.md`** | Flutter, Dart 3 & Impeller Architecture | Live-verified Flutter & Dart SDK pinned via **FVM (`.fvmrc`)**, single-package Feature-First Clean Architecture or multi-package **Dart Native Workspaces** (`workspace:` in root `pubspec.yaml` + optional Melos), **Riverpod 3** (`Notifier`/`AsyncNotifier`, `Ref.mounted`) or **BLoC/Cubit** with Dart 3 `sealed class` / `freezed` exhaustive states, typed routing (`go_router` / `auto_route`), `dio` + typed `Result`/`Failure`, `drift` / SQLite offline storage, **Pigeon** / `ffigen` / `jnigen` type-safe native bridges, iOS **Swift Package Manager (SPM)**, **Impeller** 120Hz & `Isolate.run()` offloading rules, `dev`/`staging`/`prod` flavors, global crash boundaries, pluggable `AnalyticsTracker`, Remote Config / Force-Update gate, and CI/CD pipelines. |
| **`Security.md`** | OWASP MASVS v2 & Dual-Store Compliance | Full 8-domain **OWASP MASVS v2** (`STORAGE`, `CRYPTO`, `AUTH`, `NETWORK`, `PLATFORM`, `CODE`, `RESILIENCE`, `PRIVACY`), **strict ban on bundling `.env` in `pubspec.yaml` `assets:`** (compile-time `--dart-define-from-file` + native flavor configs), `flutter_secure_storage` (iOS Keychain + Android KeyStore AES-256-GCM), `dio` TLS 1.2/1.3 SPKI public-key pinning **with mandatory backup pin**, release `--obfuscate --split-debug-info`, `local_auth` biometrics, RASP / Play Integrity / Apple App Attest, **Android shell** (API 35/36+, 16 KB `.so` page alignment, `network_security_config.xml`, R8, `android:exported="false"`), and **iOS shell** (`PrivacyInfo.xcprivacy` Required Reason APIs, `NSAppTransportSecurity`, `Info.plist` usage descriptions, ATT, Sign in with Apple parity, and verified in-app + web account deletion). |
| **`Design.md`** | Material 3 + Cupertino Adaptive & WCAG 2.2 / EAA | `ThemeData` + typed `ThemeExtension` tokens (colors, typography, corner radii, spacing, motion), adaptive iOS/Android fidelity (`Cupertino` sheets/switches/dialogs where platform-native feel is specified), responsive breakpoints (`LayoutBuilder` / foldable & tablet postures), `l10n.yaml` + ARB `AppLocalizations` (zero hardcoded strings), RTL (`EdgeInsetsDirectional`, `AlignmentDirectional`), and **WCAG 2.2 AA / European Accessibility Act (EAA)**: 48×48dp (Android) / 44×44pt (iOS) touch targets (`2.5.8`), single-tap alternatives to drag/swipe (`2.5.7`), `AutofillGroup` accessible auth with paste enabled (`3.3.8`), ≥ 4.5:1 / 3.0:1 contrast, **200% `TextScaler`** without clipping, `MediaQuery.disableAnimationsOf` Reduce Motion support, and **VoiceOver + TalkBack** `Semantics` / `MergeSemantics` / `liveRegion`. |
| **`Requirement.md`** | Domain, Offline Sync & Operational Resilience | App mission, target user personas, core cross-platform user journeys, offline-first cache (`drift`/SQLite) & optimistic UI mutations, background sync & deterministic conflict resolution (UTC Last-Write-Wins or server version vectors), FCM + APNs push notifications & verified Universal Links / App Links, permission disclosure flows, minimum-version Force-Update & Maintenance gate, pluggable telemetry catalog, and Gherkin acceptance criteria. |

---

## Workflows & Capabilities

```mermaid
graph TD
    Trigger["Invoke: 'init flutter standards' or 'audit flutter standards'"] --> CheckCorpus{"Is Workspace Empty or Existing Flutter Code?"}

    CheckCorpus -->|Existing Flutter App| ReverseEng["Reverse-Engineer Mode"]
    CheckCorpus -->|Empty / Greenfield| ScaffoldMode["Greenfield Blueprint Mode"]

    ReverseEng --> FastIndex["Index via Graphify + Trail-Code (Skeleton & Topology First)"]
    FastIndex --> ScanCode["Scan pubspec.yaml / analysis_options.yaml / lib/ / android/ / ios/"]
    ScanCode --> GenDocs["Generate docs/Architecture.md, Security.md, Design.md, Requirement.md"]
    GenDocs --> ActiveRule["Scaffold .agents/rules/flutter-standards.md"]

    ScaffoldMode --> QnInterview["Interactive Flutter Questionnaire (ask_question)"]
    QnInterview --> WebSearch["Query Official Flutter Releases JSON + pub.dev Live API"]
    WebSearch --> TemplateGen["Generate Starter Flutter Blueprint docs/*.md + .fvmrc + CI/CD"]
    TemplateGen --> CodeGen["Scaffold via Latest FVM Flutter SDK, Flavors, Theme & App"]

    ActiveRule --> DayToDay["Day-to-Day Flutter Coding & AI Pair Programming"]
    DayToDay --> AuditCheck["Audit Mode: Evidence-Locked P0-P3 Inspection & Dual-Store Gate"]
    DayToDay --> Evolve["Evolve Mode: Upgrade Standards when Flutter/Dart/Packages Advance"]
```

---

## 1. Greenfield Mode (New / Empty Flutter Project)

When starting a fresh Flutter project without an existing codebase:
> **Core Principle**: Replace static boilerplate starter repos. The AI agent uses the 4 generated markdown specifications as the single source of truth to scaffold native runners, strict lints, flavors, design tokens, and feature slices cleanly.

### Execution Steps
1. **Detect Workspace**: Check file count. Proceed in Greenfield Mode if the workspace (or designated mobile subfolder) lacks `pubspec.yaml` and `lib/`.
2. **Conduct Interactive Flutter Interview** (Ask one branch at a time using `ask_question`):
   - **Branch 1: Workspace Scale, Architecture & State Management**: Single-package Feature-First Clean Architecture vs Multi-package **Dart Workspace** (`packages/core`, `packages/design_system`, `features/*`, optional Melos); **Riverpod 3** (`riverpod_annotation` / `Notifier` / `AsyncNotifier`) vs **BLoC / Cubit** (`flutter_bloc`); `go_router` vs `auto_route`.
   - **Branch 2: Networking, Persistence & Native Interop**: `dio` (with typed interceptors) vs `http`; `drift` (SQLite) vs `sqflite` vs remote-only + `shared_preferences`; `flutter_secure_storage`; native bridges via **Pigeon** / `ffigen` / `jnigen`; target platforms (iOS + Android mobile, plus Web/Desktop if required).
   - **Branch 3: Flavors & Secret Injection**: Build flavors/schemes (`dev`, `staging`, `prod`), bundle ID / applicationId suffixes, and compile-time configuration via `--dart-define-from-file` (gitignored JSON/env files) + native flavor wiring.
   - **Branch 4: Security & Dual-Store Compliance**: Target OWASP MASVS profile (`L1`, `L2`, `L2 + Resilience`); Auth methods (Passkeys, OAuth/OIDC, Sign in with Apple + Google parity, `local_auth` biometrics); TLS SPKI Certificate Pinning domains (primary + backup pin); RASP (`freeRASP` / Play Integrity / App Attest); release `--obfuscate --split-debug-info`.
   - **Branch 5: Design System, Platform Fidelity & Accessibility**: Material 3 unified brand UI vs Material 3 + Cupertino adaptive components; brand color palette, font family, corner-radius & spacing tokens, light/dark/system mode policy, RTL locales, and WCAG 2.2 / EAA targets.
   - **Branch 6: Domain, Offline Sync & Operational Resilience**: Target user personas, core journeys, offline-first cache & sync conflict policy, FCM/APNs push notifications, Universal Links / App Links, camera/audio/location flows, and minimum-version Force-Update / Maintenance gate.
   - **Branch 7: CI/CD & Verification Gates**: GitHub Actions, Bitbucket Pipelines, GitLab CI, Codemagic, or Fastlane; strict static analysis (`very_good_analysis` / `flutter_lints`), Golden widget tests, and **Maestro** / **Patrol** E2E native-aware UI tests.
   - **Branch 8: Pluggable Observability**: Analytics & crash provider behind `AnalyticsTracker` / `CrashReporter` interfaces (Firebase Analytics + Crashlytics, Sentry, PostHog, Mixpanel, or local debug logger).
3. **Pre-Flight Live Official Registry Lookup for Latest Stable Flutter, Dart & `pub.dev` Versions (MANDATORY)**:
   - **CRITICAL RULE — Zero Stale or Anchored Versions:**
     1. **NEVER** rely on training-cutoff memory or older blog posts returned by generic web searches.
     2. **NEVER** trust the machine's local `flutter --version` on `$PATH` as the latest release (local global installs are frequently outdated).
     3. **NEVER** pick an older `3.x` minor release when a newer stable release exists in Google's official Flutter release manifest.
   - **Step 3a — Query Google's Official Flutter Release Manifest JSON (`current_release.stable`)**:
     Execute this command via `run_command` to retrieve the exact, up-to-the-minute latest stable Flutter SDK and bundled Dart SDK directly from Google's release infrastructure (use `releases_linux.json` on Linux or `releases_windows.json` on Windows):
     ```bash
     curl -fsSL https://storage.googleapis.com/flutter_infra_release/releases/releases_macos.json \
       | python3 -c "import sys,json; d=json.load(sys.stdin); h=d['current_release']['stable']; r=next(x for x in d['releases'] if x['hash']==h); print(f\"FLUTTER_STABLE={r['version']} DART_STABLE={r['dart_sdk_version']} RELEASED={r['release_date']}\")"
     ```
     *(Only fall back to `search_web` against `docs.flutter.dev/release/archive` if `storage.googleapis.com` is blocked by network policy).*
   - **Step 3b — Query `pub.dev` Official JSON API for Exact Latest Stable Package Versions**:
     Fetch `.latest.version` directly from `https://pub.dev/api/packages/<package>` (which automatically returns the latest non-prerelease, non-retracted stable version) for every selected package in a single batched command:
     ```bash
     for pkg in flutter_riverpod riverpod_annotation riverpod_generator flutter_bloc bloc_test freezed freezed_annotation json_annotation json_serializable build_runner go_router auto_route dio drift drift_flutter sqflite flutter_secure_storage shared_preferences local_auth freerasp cached_network_image flutter_svg intl flutter_gen_runner very_good_analysis flutter_lints custom_lint riverpod_lint mocktail alchemist patrol; do
       ver=$(curl -fsSL "https://pub.dev/api/packages/$pkg" | python3 -c "import sys,json; print(json.load(sys.stdin)['latest']['version'])" 2>/dev/null) && echo "$pkg: ^$ver"
     done
     ```
     *(Filter the loop to only the packages chosen during the interview).*
   - **Step 3c — Native Shell Toolchains & Local SDK Alignment**:
     - Use `search_web` to confirm the latest Google Play required `compileSdk`/`targetSdk`, AGP, Kotlin, and Gradle wrapper versions, plus current Apple App Store Xcode & minimum iOS deployment target requirements, and enable Swift Package Manager (`flutter config --enable-swift-package-manager`).
     - Compare local `flutter --version` against `FLUTTER_STABLE`. Always pin `FLUTTER_STABLE` in `.fvmrc` (`{ "flutter": "<FLUTTER_STABLE>" }`), `docs/Architecture.md`, CI/CD workflows, and `pubspec.yaml` (`environment: sdk: '^<DART_STABLE>'`, `flutter: '>=<FLUTTER_STABLE>'`).
     - If local `flutter` is older than `FLUTTER_STABLE`, run **`fvm install <FLUTTER_STABLE> && fvm use <FLUTTER_STABLE> --force`** (and prefix all commands with `fvm flutter` / `fvm dart`), or run `flutter channel stable && flutter upgrade` (with user confirmation if modifying global SDK) **before** running `flutter create` so native runners and lockfiles are generated by the true latest SDK.
4. **Scaffold Foundation Documents & CI/CD Workflows**:
   - Write `docs/Architecture.md`, `docs/Security.md`, `docs/Design.md`, and `docs/Requirement.md` stamped with the live-resolved `FLUTTER_STABLE`, `DART_STABLE`, and `pub.dev` versions.
   - Generate `.fvmrc` (pinned to `FLUTTER_STABLE`) and the chosen CI/CD pipeline (`bitbucket-pipelines.yml`, `.github/workflows/flutter.yml`, `.gitlab-ci.yml`, `codemagic.yaml`, or `fastlane/Fastfile`) configured with that exact Flutter version pin, `dart format --output=none --set-exit-if-changed .`, `flutter analyze --fatal-infos`, `flutter test`, and `--obfuscate --split-debug-info` release builds.
5. **Scaffold Active Workspace Rule**:
   - Create `.agents/rules/flutter-standards.md` so every future AI turn automatically enforces the 4 specifications.
6. **Prompt to Generate Codebase**:
   - Offer to run `fvm flutter create --org <reverse.domain> --platforms=android,ios .` (using the verified `FLUTTER_STABLE` release so complete native Android Gradle wrapper & iOS Xcode project shells match the latest SDK out of the box), configure `pubspec.yaml`, strict `analysis_options.yaml` (including `formatter: page_width:`), `l10n.yaml` + ARB files, `PrivacyInfo.xcprivacy`, `network_security_config.xml`, `ThemeExtension` tokens, `go_router`, `AnalyticsTracker`, global crash boundaries in `main.dart`, and the initial feature slice—followed by `flutter pub get && flutter analyze && flutter test`.

---

## 2. Reverse-Engineer Mode (Existing Flutter Codebase)

When invoked on an existing Flutter repository:

### Execution Steps
1. **Token-Efficient Structural Indexing (Pre-Flight)**:
   - Prefer **`Graphify`** (package/feature dependency topology, god-nodes, cyclic imports across `lib/` and workspace packages) and **`Trail-Code`** (`trail skeleton`, `trail callers`) before reading full Dart/Kotlin/Swift files.
2. **Analyze Codebase Across Dart & Both Native Shells**:
   - **Workspace & Toolchain:** Inspect `.fvmrc`, root `pubspec.yaml` (SDK constraints, dependencies, `workspace:` packages, `flutter: assets:` — check immediately for leaked `.env` files!), `melos.yaml`, `analysis_options.yaml`, `build.yaml`, and `l10n.yaml`.
   - **Architecture, State & Routing:** Feature-first vs layer-first structure, Riverpod (`Notifier` vs legacy `StateNotifierProvider`/`StateProvider`) / BLoC / Provider / GetX usage, `freezed` / `Equatable` immutability, `go_router` / `Navigator` 1.0/2.0 setup, and deep-link handling.
   - **Networking, Persistence & Interop:** `dio` / `http` clients, auth/refresh/logging interceptors, `drift` / `sqflite` / `hive` / `isar` / `shared_preferences` / `flutter_secure_storage`, `Isolate.run` / `compute` offloading, and `MethodChannel` vs `Pigeon` / `dart:ffi`.
   - **Android Native Shell (`android/`):** `settings.gradle(.kts)`, `app/build.gradle(.kts)` (`compileSdk`, `targetSdk`, `minSdk`, flavors, R8 `isMinifyEnabled`/`isShrinkResources`, signing configs), `AndroidManifest.xml` (`android:exported`, permissions, App Links `autoVerify`), `network_security_config.xml`, ProGuard rules, and native plugin 16 KB page alignment readiness.
   - **iOS Native Shell (`ios/`):** `Runner.xcodeproj` schemes/configurations, Swift Package Manager (`FlutterGeneratedPluginSwiftPackage`) vs `Podfile`, `Info.plist` (`NSAppTransportSecurity`, `NS*UsageDescription` keys, URL schemes, `Associated Domains`), `PrivacyInfo.xcprivacy`, and `Runner.entitlements`.
   - **Design System, Localization & Accessibility:** `ThemeData`, `ThemeExtension` tokens, custom widgets, ARB localization coverage, RTL readiness, `Semantics` annotations, and `TextScaler` behavior.
   - **Testing, Observability & CI/CD:** `test/`, `integration_test/`, `.maestro/`, golden tests, Crashlytics/Sentry/analytics wrappers, and CI/CD workflows.
3. **Synthesize Dual-Specification Docs**:
   - Write `docs/Architecture.md`, `docs/Security.md`, `docs/Design.md`, and `docs/Requirement.md` capturing both the **Current Implementation Baseline** (with file links) and the **Target Golden Standards** (prioritized modernization roadmap).
4. **Install Workspace Agent Rule**:
   - Scaffold `.agents/rules/flutter-standards.md` tailored to the repository.

---

## 3. Audit & Enforcement Workflow (Evidence-Locked Inspection)

Run `flutter-standards audit` when inspecting an existing Flutter codebase, reviewing PRs, or gating an App Store / Google Play release.

### A. Automated 4-Pillar Inspection Checklist

1. **Architecture, State Lifecycle & Impeller Performance (`Architecture.md`)**:
   - [ ] Strict layer separation: zero HTTP calls, SQL queries, or repository mutations inside `Widget` classes; zero `BuildContext` or Flutter UI imports inside domain/repository classes.
   - [ ] State models are immutable (`sealed class` / `@freezed` / `final` fields); async states handle `loading`, `data`, and `error` exhaustively via Dart 3 pattern matching.
   - [ ] **Riverpod 3 / BLoC Hygiene**: No legacy Riverpod `/legacy` providers (`StateProvider`, `StateNotifierProvider`, `ChangeNotifierProvider`) in new code; async mutations check `ref.mounted` / `context.mounted` / `isClosed` after `await` gaps.
   - [ ] **Resource Disposal**: Every `TextEditingController`, `ScrollController`, `PageController`, `TabController`, `FocusNode`, `AnimationController`, `Timer`, and `StreamSubscription` is deterministically disposed in `State.dispose()` or `ref.onDispose()`.
   - [ ] **Impeller 120Hz & UI Isolate Budget**:
     - Zero synchronous file I/O or heavy JSON parsing (> 50 KB payloads), encryption, or image transcoding on the main UI isolate—offloaded via `Isolate.run()` / `compute()`.
     - Zero side effects, object allocations of controllers/futures, or analytics calls inside `build()`.
     - `const` constructors applied consistently; rapidly ticking animations isolated with `RepaintBoundary` or `ValueListenableBuilder`.
     - Scrollable feeds use lazy builders (`ListView.builder`, `SliverList.builder`, `GridView.builder`); `CachedNetworkImage` / `Image.network` specifies `memCacheWidth` / `cacheWidth` to prevent decoded bitmap OOMs.
   - [ ] **Type-Safe Native Bridges**: Custom native integrations use **Pigeon**, `ffigen`, or `jnigen` rather than untyped stringly-keyed `MethodChannel` maps; platform handlers never block the native main thread.
   - [ ] **Global Error Boundaries & Resilience**: `FlutterError.onError`, `PlatformDispatcher.instance.onError`, and a user-friendly release `ErrorWidget.builder` are wired; telemetry routes exclusively through `AnalyticsTracker` (no direct vendor SDK imports in widgets/notifiers); minimum-version **Force-Update / Maintenance Gate** is enforced.
   - [ ] **Verification Pyramid**: State notifiers/BLoCs have unit tests (`mocktail` / `bloc_test`), design-system & critical screens have Golden/widget tests (Light, Dark, 200% `TextScaler`), and core user journeys have **Maestro** or **Patrol** E2E flows.

2. **Security & Dual-Store Compliance — OWASP MASVS v2 (`Security.md`)**:
   - [ ] **`MASVS-STORAGE` & Secret Hygiene**:
     - **P0 Check — Bundled `.env` Ban**: `pubspec.yaml` `flutter: assets:` NEVER includes `.env`, `.env.*`, service-account JSONs, `.pem`/`.p12` keys, or secret config files. Compile-time secrets use `--dart-define-from-file` (gitignored) or server-mediated exchange.
     - Zero hardcoded API keys, bearer tokens, or encryption keys/IVs in Dart, Kotlin, Swift, Gradle, or Xcode `.xcconfig`/plist files.
     - Auth tokens, refresh tokens, PII, and encryption keys live exclusively in `flutter_secure_storage` (configured with iOS `KeychainAccessibility.first_unlock_this_device` and Android hardware-backed KeyStore AES-GCM)—never in `SharedPreferences`, unencrypted `Drift`/SQLite, Hive, or local files.
   - [ ] **`MASVS-NETWORK`**:
     - Zero `badCertificateCallback = (...) => true` overrides outside strictly guarded local-only mock tests (automatic **P0 Release Blocker** if reachable in any build).
     - Cleartext HTTP disabled in **both** Android `network_security_config.xml` (`cleartextTrafficPermitted="false"`) and iOS `Info.plist` (`NSAppTransportSecurity` without blanket `NSAllowsArbitraryLoads`).
     - TLS 1.2/1.3 SPKI public-key pinning enforced on sensitive production hosts **with at least one independent backup pin** to avoid cert-rotation bricking.
     - `Dio` logging interceptors disabled in release builds (`kReleaseMode`) and redact `Authorization`, cookies, and tokens in all modes.
   - [ ] **`MASVS-AUTH`**: Biometrics (`local_auth`) gated by cryptographic/server-validated tokens rather than a local boolean flag; session tokens invalidated server-side and secure storage + local DB caches wiped completely on logout.
   - [ ] **`MASVS-PLATFORM`**: Deep links (iOS Universal Links `apple-app-site-association` + Android App Links `assetlinks.json` with `autoVerify="true"`) validate hosts/paths/query params before routing; `webview_flutter` / `flutter_inappwebview` restricts JS bridges to allowlisted HTTPS origins; Android components set `android:exported="false"` unless required.
   - [ ] **`MASVS-CODE` & Supply Chain**: Release CI builds pass `--obfuscate --split-debug-info=<dir>` on `flutter build appbundle` and `flutter build ipa`; `debugPrint`/`print` stripped or routed through a release-silent logger; Android release enables R8 `isMinifyEnabled = true` + `isShrinkResources = true`; `pubspec.lock` is committed for apps and audited (`flutter pub outdated` / OSV scanner).
   - [ ] **`MASVS-RESILIENCE`**: Root/jailbreak/hooking/tamper detection (`freeRASP` / Play Integrity API / Apple App Attest) matches the project's target MASVS profile.
   - [ ] **`MASVS-PRIVACY` & Dual-Store Mandates (Google Play + Apple App Store)**:
     - **Apple `PrivacyInfo.xcprivacy`**: Present in `ios/Runner/` and accurately declares `NSPrivacyTracking`, `NSPrivacyCollectedDataTypes`, and `NSPrivacyAccessedAPITypes` Required Reason codes (covering `UserDefaults`, file timestamp, disk space, and system boot time APIs touched by app or Flutter plugins).
     - **iOS `Info.plist` Permissions & ATT**: Every native permission plugin used has a clear, human-readable `NS*UsageDescription` in `Info.plist`; `NSUserTrackingUsageDescription` + ATT prompt precedes cross-app tracking.
     - **Sign in with Apple Parity (App Store 4.8)**: Present whenever any third-party social login (Google, Facebook, etc.) is offered.
     - **Google Play API 35/36+ & 16 KB Page Size**: Android `targetSdk` meets current Play requirement and **all** bundled `.so` files (Flutter engine + native plugins) pass **16 KB ELF page alignment**.
     - **Prominent Disclosures & Account Deletion**: Sensitive permissions (camera, mic, background location, contacts, health) show in-context disclosure when required; verified **in-app AND web account/data deletion** exists (Apple Guideline 5.1.1(v) + Google Play Data Safety); zero PII/PHI in analytics or crash logs.

3. **Design System & Accessibility — WCAG 2.2 AA & EAA (`Design.md`)**:
   - [ ] Zero hardcoded `Color(0xFF...)`, ad-hoc `TextStyle`, or magic border radii inside feature widgets—all consume `Theme.of(context)` and typed `ThemeExtension` tokens documented in `docs/Design.md`.
   - [ ] Zero hardcoded user-facing strings in Dart widgets—all localized via `AppLocalizations.of(context)` / ARB files with proper ICU plurals/placeholders.
   - [ ] Strictly RTL-safe layout primitives (`EdgeInsetsDirectional`, `AlignmentDirectional`, `BorderRadiusDirectional`, directional icons).
   - [ ] **Touch Targets (`WCAG 2.5.8`)**: All tappable controls meet ≥ `48×48` logical px on Android (`MaterialTapTargetSize.padded` / `ConstrainedBox`) and ≥ `44×44` pt on iOS, with ≥ `8` logical px spacing.
   - [ ] **Gesture Alternatives (`WCAG 2.5.7`)**: Every `Dismissible`, `ReorderableListView`, carousel, or drag/swipe gesture provides an explicit single-tap button/menu alternative.
   - [ ] **Accessible Auth (`WCAG 3.3.8`)**: Login, signup, and OTP forms wrap inputs in `AutofillGroup` with accurate `autofillHints` and never block paste.
   - [ ] **Contrast & 200% Text Scaling**: Contrast ≥ 4.5:1 (normal text) and ≥ 3.0:1 (large text & UI graphics) across Light and Dark themes; never clamp `MediaQuery` to `TextScaler.noScaling` on body/UI copy; layouts render cleanly at **200% `TextScaler`** without `RenderFlex` overflow or fixed-height container clipping.
   - [ ] **Reduce Motion & Screen Readers (`VoiceOver` + `TalkBack`)**: Animations inspect `MediaQuery.disableAnimationsOf(context)`; icon-only buttons/images provide localized `tooltip` / `Semantics(label:, button: true)`; composite cards wrap related labels in `MergeSemantics`; decorative visuals use `ExcludeSemantics`; streaming/async regions use `Semantics(liveRegion: true)` and form errors announce to screen readers.

4. **Requirement, Offline Sync & Resilience Alignment (`Requirement.md`)**:
   - [ ] Every feature flow maps to target user personas and Gherkin acceptance scenarios in `docs/Requirement.md`.
   - [ ] Loading skeletons, empty states, offline banners, permission-denied recovery screens, and retryable error states are all explicitly implemented.
   - [ ] Offline cache reads (`drift`/SQLite), queued mutations, and conflict resolution (UTC timestamps / server versions) match `docs/Requirement.md`.

### B. Evidence-Locked Audit Output Contract (MANDATORY)

Never produce vague prose summaries during an audit. Format every audit report (and write `docs/audit/standards-audit-report.md` + optional `findings.json` for full-repository inspections) strictly as follows:

- **Severity Definitions**:
  - **`P0 — CRITICAL (Release Blocker)`**: App Store or Google Play rejection risk (bundled `.env` in `pubspec.yaml` assets, `badCertificateCallback => true`, missing `PrivacyInfo.xcprivacy` / missing `NS*UsageDescription` crash, unaligned 4 KB `.so` on API 35+, missing in-app account deletion or Sign in with Apple parity), committed secret/key, cleartext auth/PII, unhandled isolate crash/freeze.
  - **`P1 — HIGH`**: OWASP MASVS v2 failure (tokens in `SharedPreferences`, missing `--obfuscate`, missing backup cert pin), WCAG 2.2 AA / EAA blocker (`TextScaler.noScaling` clamp, unlabeled icon actions, <44/48px touch targets), undisposed controller/stream memory leak, heavy main-isolate blocking jank, raw vendor analytics leaking PII.
  - **`P2 — MEDIUM`**: Layer boundary violation (I/O in widget, legacy Riverpod providers), missing `const` / `RepaintBoundary` / `memCacheWidth`, hardcoded UI strings or raw hex colors, missing unit/golden/E2E test coverage, missing offline/empty state handling.
  - **`P3 — LOW`**: Analyzer lints, formatting (`page_width`), naming conventions, minor doc drift.
- **Per-Finding Format**:
  1. `[ID] [Severity] [Pillar / MASVS, Store Guideline, or WCAG Tag]` — Concise title
  2. **Location**: Clickable `[file_name.dart](file:///abs/path/file_name.dart#L15-L32)` (covering `lib/`, `pubspec.yaml`, `android/`, and `ios/`)
  3. **Violated Standard**: Exact clause in `docs/Architecture.md`, `Security.md`, `Design.md`, or `Requirement.md`
  4. **Evidence**: Exact offending code or configuration snippet
  5. **Remediation**: Drop-in replacement Dart/Kotlin/Swift/YAML code
- **Release Gate Verdict**: Conclude with severity totals (`P0` / `P1` / `P2` / `P3`), platform store readiness (`Google Play: PASS/BLOCKED`, `Apple App Store: PASS/BLOCKED`), and overall **`RELEASE VERDICT: PASS`** (`0` P0 and `0` P1) or **`RELEASE VERDICT: BLOCKED`**.

---

## 4. Evolution Workflow (Updating Flutter Standards)

When upgrading the Flutter/Dart SDK, migrating state/navigation packages, or adapting to new iOS / Android OS releases:
1. **Authoritative Release Manifest & `pub.dev` API Lookup:** Run the official Flutter release feed query (`https://storage.googleapis.com/flutter_infra_release/releases/releases_macos.json` → `current_release.stable`) and `https://pub.dev/api/packages/<pkg>` → `.latest.version` from Section 1 Step 3 to obtain the exact latest stable SDK and package versions, then review breaking-change migration guides (plus matching Android AGP/Gradle and iOS Xcode/SPM requirements).
2. **Update Foundation Docs:** Update `docs/Architecture.md`, `docs/Security.md`, `docs/Design.md`, or `docs/Requirement.md` and record a dated entry in **Revision History**.
3. **Sync Toolchain & Rules:** Update `.fvmrc`, `pubspec.yaml`, `analysis_options.yaml`, `android/` Gradle versions, `ios/` deployment target / `PrivacyInfo.xcprivacy`, and `.agents/rules/flutter-standards.md`.
4. **Verify Full Cross-Platform Health:** Run `dart format --output=none --set-exit-if-changed .`, `flutter analyze --fatal-infos`, `flutter test`, and verify both `flutter build appbundle` (including 16 KB `.so` alignment) and `flutter build ios --no-codesign`.
