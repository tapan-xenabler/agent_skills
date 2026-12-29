# Flutter Project Standards & Coding Guidelines

This project strictly adheres to the four foundational cross-platform Flutter (Dart, iOS & Android) specifications maintained in the `docs/` directory:

1. **Architecture, State Lifecycle & Impeller Performance** ([`docs/Architecture.md`](./docs/Architecture.md)):
   - Pin the exact Flutter/Dart SDK in `.fvmrc` and enforce clean Feature-First (or Dart `workspace:` multi-package) boundaries: zero HTTP, SQL, or business logic in `Widget` classes, and zero Flutter UI imports in domain/data layers.
   - Model state immutably with Dart 3 `sealed class` / `@freezed` and exhaustive pattern matching using **Riverpod 3** (`Notifier` / `AsyncNotifier`; never `/legacy` `StateProvider`/`StateNotifierProvider`) or **BLoC/Cubit**; always verify `ref.mounted` / `context.mounted` / `!isClosed` after `await` gaps.
   - Deterministically dispose every `TextEditingController`, `ScrollController`, `FocusNode`, `AnimationController`, `Timer`, and `StreamSubscription` in `dispose()` or `ref.onDispose()`.
   - Keep the **Impeller 120Hz** UI isolate jank-free: offload JSON parsing (>50 KB), crypto, and file processing to `Isolate.run()`; never trigger side effects or allocate futures/controllers inside `build()`; apply `const` constructors, `RepaintBoundary` around animations, `ListView.builder` / `SliverList.builder`, and `memCacheWidth` on network images.
   - Use **Pigeon**, `ffigen`, or `jnigen` for type-safe native platform bridges (avoid untyped `MethodChannel` maps) and prefer **Swift Package Manager (SPM)** on iOS over legacy CocoaPods where supported.
   - Wire global crash boundaries (`FlutterError.onError`, `PlatformDispatcher.instance.onError`, release `ErrorWidget.builder`), `dev`/`staging`/`prod` flavors, a minimum-version Force-Update / Maintenance gate, and dispatch all telemetry solely through `AnalyticsTracker` / `CrashReporter` abstractions.
   - Maintain the 3-tier verification pyramid: unit/notifier/BLoC tests, multi-theme + 200%-font Golden widget tests, and Maestro / Patrol E2E flows.

2. **Security, Privacy & Dual-Store Compliance — OWASP MASVS v2** ([`docs/Security.md`](./docs/Security.md)):
   - **Never bundle `.env` or secret files under `flutter: assets:` in `pubspec.yaml`** and never commit secrets in Dart, Gradle, or Xcode files; inject compile-time config via gitignored `--dart-define-from-file` and native flavors.
   - Store tokens, credentials, and sensitive user data exclusively in `flutter_secure_storage` (iOS Keychain `first_unlock_this_device` + Android KeyStore AES-256-GCM)—never in `SharedPreferences` or unencrypted SQLite/Hive.
   - Never enable `badCertificateCallback => true`; block cleartext HTTP in both Android `network_security_config.xml` and iOS `NSAppTransportSecurity`; enforce TLS 1.2/1.3 SPKI public-key pinning on configured production hosts (`<prod-api-host>` in `docs/Security.md`) **with at least one independent backup pin**.
   - Scrub `Authorization` headers, cookies, tokens, PII, and regulated data (PHI/PCI) from Dio logs, `debugPrint`, crash breadcrumbs, and analytics events; compile release binaries with `--obfuscate --split-debug-info` plus Android R8 minification.
   - **Dual-Store Mandates**: Maintain an accurate `ios/Runner/PrivacyInfo.xcprivacy` (Required Reason APIs + collected data), complete `Info.plist` `NS*UsageDescription` strings, ATT before cross-app tracking, **Sign in with Apple** parity whenever third-party social login exists, Android API 35/36+ target with **16 KB `.so` page alignment** across all plugins, `android:exported="false"` defaults, prominent permission disclosures, and verified **in-app + web account deletion**.

3. **Design System & Accessibility — WCAG 2.2 AA & EAA** ([`docs/Design.md`](./docs/Design.md)):
   - Consume colors, typography, corner radii, elevations, and spacing solely through `Theme.of(context)` and typed `ThemeExtension` tokens defined in `docs/Design.md` (zero hardcoded `Color(0xFF...)` or ad-hoc `TextStyle`s in feature widgets).
   - Externalize all user-visible strings in ARB files via `AppLocalizations` (`flutter gen-l10n`, zero hardcoded UI strings) and use RTL-safe `EdgeInsetsDirectional` / `AlignmentDirectional` primitives.
   - **Touch Targets & Gestures (`WCAG 2.5.8` & `2.5.7`)**: Enforce ≥ `48×48` logical px (Android) / ≥ `44×44` pt (iOS) interactive targets with ≥ `8` px spacing, and provide single-tap alternatives for every swipe (`Dismissible`), drag, or slider action.
   - **Accessible Auth (`WCAG 3.3.8`)**: Wrap auth/OTP inputs in `AutofillGroup` with `autofillHints` and never disable clipboard paste.
   - **Contrast, 200% Text Scaling & Motion**: Meet ≥ 4.5:1 text and ≥ 3.0:1 UI graphic contrast in Light and Dark themes; never clamp body text to `TextScaler.noScaling` and ensure layouts reflow up to **200% `TextScaler`** without overflow or fixed-height clipping; respect `MediaQuery.disableAnimationsOf(context)` for Reduce Motion.
   - **VoiceOver & TalkBack Semantics**: Provide localized labels/tooltips on icon actions, merge composite tiles/cards with `MergeSemantics`, exclude decorative visuals with `ExcludeSemantics`, mark streaming updates with `Semantics(liveRegion: true)`, and announce validation errors to screen readers.

4. **Product Requirements, Offline Sync & Resilience** ([`docs/Requirement.md`](./docs/Requirement.md)):
   - Trace every feature implementation to target user personas, user stories, and Gherkin acceptance criteria in `docs/Requirement.md`.
   - Render explicit loading, empty, offline, permission-denied, and retryable-error UI states, backed by `drift`/SQLite offline caching and deterministic conflict resolution (UTC timestamps / server versioning).
