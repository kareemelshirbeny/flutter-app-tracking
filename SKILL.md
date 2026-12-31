---
name: flutter-app-tracking
description: "Add tracking to a Flutter app: Firebase monitoring, TikTok or other ads tracking, or both. Asks what to install first. Use for Crashlytics, Analytics, TikTok Events, تتبع, مراقبة or إعلانات."
---

# Flutter app tracking

Two separate packages, installed alone or together:

- **Monitoring** (Firebase): for the team. Crashes, silent errors, slowness, screens, every tap.
- **Ads** (TikTok, Google Ads through Google Analytics, others later): for campaigns. Which ad brought people who signed up and used the app.

They never share code. Monitoring sees everything and stays with the team; ads reach advertising companies, so only a short list of events goes through.

Reply in the language the person writes in. Say plainly what was tested and what was not.

## 1. Ask what to install, before any code

Skip a question the request already answers. Otherwise ask once, with a choice card if there is one:

**What do you want to install?**
1. Firebase only: monitoring, no ads tracking
2. Firebase and TikTok: monitoring and ads tracking
3. Ads tracking only
4. Something else: name the platform (Meta, Snapchat, Google Ads...)

If ads are included, ask these in the same message:
- Which countries will the ads target? Europe needs a consent screen (section 4).
- Is the app aimed at children under 13? If yes, do not install an ads SDK. Explain why and stop at monitoring.
- Do the TikTok identifiers exist yet? The work does not wait for them.

Then do section 2, section 3 if monitoring was chosen, section 4 if ads were chosen, and sections 5 and 6. Do not install what was not chosen; offer it in one line at most.

## 2. Audit the app

Work on a branch from the latest default branch. Answer from the code before writing anything:

- Firebase: which of core, analytics, crashlytics, performance are in `pubspec.yaml`, and is each one actually called? An installed SDK that nobody calls is common.
- Do the app ids in `google-services.json`, `GoogleService-Info.plist` and `firebase_options.dart` match the store id?
- Any tracking already there? Extend it, do not add a second one.
- Navigation: `Navigator`, `go_router`, other? List every navigator, one per tab included, and routes pushed without a name.
- State: Bloc/Cubit, Riverpod, Provider, GetX? How are loading and error states named?
- Network: every client (dio, http, GraphQL, WebSocket, SSE), including ones made by hand.
- Errors: is there one place where exceptions become user messages? List every `catch (_)` and `onError: (_)`: each is a place a bug hides.
- The one or two features the app exists for. They need their own checks and their own ad event.
- Flavors, and whether development builds hit the production server.
- How build-time secrets arrive: a config file, dart-defines, a release script.
- `--obfuscate`? CocoaPods or Swift Package Manager? Flutter, AGP, google-services versions, iOS minimum version?

Build the pieces below in the app's own structure, for example monitoring in `lib/core/monitoring` and ads in `lib/core/ads`. If the person has another project that already uses this skill, ask whether to start from its code.

## 3. Monitoring

Principle: observe from the outside. One observer per kind of signal, installed once, so every present and future screen is covered. Do not sprinkle `logEvent` calls through widgets.

| Piece | Reports |
| --- | --- |
| `AppMonitor` interface, Firebase and silent implementations | The only monitoring file that imports Firebase. Every call is fire-and-forget and swallows its own failure. |
| `Monitoring.start` | `FlutterError.onError` and `PlatformDispatcher.onError`, set right after `Firebase.initializeApp` and before dependency injection. |
| Central error handler hook | Errors the app caught. Files the unexpected ones (parsing, plugin, type errors) as non-fatal, counts the rest. |
| `ScreenObserver` + `ScreenTracker` | `screen_view`. One observer instance per navigator. With tabs in an `IndexedStack` all tabs are built at once, so report only the selected one. |
| `TapMonitor` + `TapTarget` | `tap` and `rage_tap` through a global pointer route, which cannot swallow a tap. |
| Bloc observer (or `ProviderObserver`) | Load time, `load_failed`, `load_slow`, `load_abandoned`, uncaught errors in a cubit. |
| Network interceptor | `HttpMetric` per request, `api_failed`, `api_slow`, 5xx as non-fatal. Must be the first interceptor. |
| `FrameMonitor` | Slow (over 16.7 ms) and frozen (over 700 ms) frames per screen. |
| `MonitoredState.problem` | A feature that degraded without an error state. |
| Context | User id (server id only), device id, language, theme, flavor. |

Add by hand only what nothing above can see: a WebSocket that is refused, a stream that ends early, a fallback path.

**Errors**
- Network and server errors are never fatal. Otherwise a bad connection ruins the crash-free rate.
- `emit` after `close` throws in bloc. If cubits await without an `isClosed` check, fix that; the reports only show it.
- `FormatException` prints part of the response, `DioException` the full URL, API exceptions the server message. Rewrite them before sending.
- One throw can reach both the bloc observer and the global handler. Send it once.

**Analytics limits**
- Event names: 40 characters, letters, digits, underscore, no `firebase_`, `google_` or `ga_` prefix. 25 parameters per event, 100 characters per value, no booleans.
- Parameters are invisible in reports until registered as custom definitions, and registering is not retroactive. Always tell the person.
- Use `logScreenView`, not a second custom screen event. Turn off automatic screen reporting: Android meta-data `google_analytics_automatic_screen_reporting_enabled`, iOS `FirebaseAutomaticScreenReportingEnabled`.

**Performance**
- Firebase cannot see Dart network calls or per-screen Flutter rendering. Both must be measured by hand.
- Replace ids in endpoint names (`/orders/{id}`) and drop the query.

**Taps**
- Name a control by the app's own widget classes plus its place among siblings (`MainTabBar > TabItem[2]`). Never by its text: text changes with language and can be private.
- Keep a list of framework and package widget type names to skip when naming a control. Build it for each app: pump the main screens in a test, collect widget type names, subtract the classes declared in `lib/`.
- List full-screen gesture detectors (keyboard dismissers) as backgrounds, or every dead tap looks alive.
- Names depend on `runtimeType`. With `--obfuscate`, either stop obfuscating or give controls explicit names.

**Native**
- Android: the Crashlytics Gradle plugin is required, or the release build stops at startup with a missing build id. Version 3 needs AGP 8.1+ and google-services 4.4.1+.
- iOS: add a last build phase that runs Crashlytics' `run` script with the dSYM input files, release debug format `dwarf-with-dsym`. The path differs between CocoaPods and Swift Package Manager. Then `pod install`.
- Keep all FlutterFire packages on versions that share one `firebase_core`. Do not take a major upgrade as a side effect.

## 4. Ads tracking

What it does, if the person asks: it shows no ads in the app. It tells the ad account that someone installed, signed up or finished something, so the team knows which ad worked and the platform finds similar people.

| Piece | Role |
| --- | --- |
| `AdEvent` | The whole list of events, each with its name on every platform |
| `AdDestination` | One class per platform: `track`, `identify`, `forget`. A new platform is a new class, no screen changes |
| `Ads` | What the app calls. Never throws. Holds what happens before the platforms start, then sends it in order |
| `AdsStartup` | Decides which platforms this build and this phone report to, after the first frame |
| `TikTokConfig` | Reads the identifiers and says which are missing, per platform |

**Events**
- Few, and each a success: onboarding done, sign-up, sign-in, sign-out, the app's main action, a purchase if there is one, share. Track where it succeeds (repository, use case, cubit), after the server confirms, never in a widget.
- Use the platform's standard name when one truly matches. TikTok: `Registration`, `Login`, `CompleteTutorial`, `UnlockAchievement`, `Subscribe`, `Purchase`. Google Analytics: `sign_up`, `login`, `tutorial_complete`, `share`. Otherwise a custom name with letters, digits and underscore only: TikTok's plugin rejects anything else.
- Do not send installs, launches or next-day returns by hand. Both SDKs count them.
- Google sign-in can create an account too: tell a sign-up from a sign-in.

**TikTok SDK** (`tiktok_events_sdk`; check pub.dev for the version that fits the Flutter version)
- Identifiers come per store app: app id and app secret on Android, app id and access token on iOS. Check each platform on its own, or a missing iOS token turns Android off as well.
- Set `disableAutoEnhancedDataPostbackEvent: true` on both platforms, or the SDK also collects what is on screen.
- Android: JitPack in the root `build.gradle(.kts)` under `allprojects`, limited to group `com.github.tiktok`; `AD_ID` permission in the manifest. Plugin 1.5.0+ ships the install referrer library. With an older version add `com.android.installreferrer:installreferrer:2.2`, or installs arrive with no campaign and nothing says so.
- iOS: the SDK shows Apple's tracking permission as it starts. Start it about 3 seconds after the first frame, and not on top of another permission dialog.
- iOS closes an app that asks without `NSUserTrackingUsageDescription`, and App Store Connect refuses a build that has the key while App Privacy does not declare tracking. So the key, the identifiers and the declaration go in the same release. Add a test that fails when the identifiers are there and the key is not.
- If tracking was refused on iOS, do not call `identify`.
- It reports nothing from the iOS simulator. Debug builds report to the Test Events tab.

**Privacy**
- EEA, UK, Switzerland: consent must come before an ads SDK starts. With no consent screen, keep the SDK off for those regions, and tell the person. If the ads target Europe, build the consent screen first.
- Children: no advertising id in an app aimed at children, and TikTok does not accept data about children.
- Identifiers go in a gitignored file, never in the code, a commit or the chat.

## 5. Both

- Never send names, emails, phone numbers, typed text, recordings, chat or search text, or location.
- Off in debug and in mock or test flavors, with a dart-define to switch each one on for a check (`MONITORING=true`, `ADS_TRACKING=true`).
- If both are installed, only monitoring sends `screen_view`.

Verify:
1. `flutter analyze` and the full test suite, compared with the untouched branch.
2. Monitoring tests with a recording fake: tab switch, page over tabs, unknown route, two equal buttons told apart, disabled button hammered, scroll is not a tap, 5xx, private text absent from every report.
3. Ads tests with a recording fake: early events arrive in order, one broken platform does not affect the app or the others, sign-up and sign-in told apart, a refused sign-in reports nothing, event names valid.
4. A release Android build. If it cannot run where you are, say so.
5. On a real device: Analytics DebugView, a test crash in Crashlytics, a trace in Performance, TikTok Test Events. Only someone with access to those consoles can confirm this. Never claim reports arrive without seeing them.

## 6. Hand over

- A guide per package in `docs/`: which event, where to read it, how a new feature gets covered.
- One pull request per package, so ads can wait for its identifiers without holding monitoring back. Never merge or upload to a store without the person's approval.
- Left for the person, only what applies:
  - Monitoring: link Google Analytics, open Crashlytics and Performance once per app, register the custom definitions.
  - Ads: register both apps in TikTok Events Manager and fill in the identifiers; Play Console advertising id declaration and target audience; App Privacy tracking declaration.
  - Both: Data safety, App Privacy and the privacy policy, before release.
- List the hidden bugs the audit turned up, separately from the tracking work.
