# TODO — Days Counter

Phased build checklist. Check items off as they land; keep this file honest — it's the fastest way
for a fresh Claude session (or the human) to see what's real vs planned. If it disagrees with
`CONTINUE_PROJECT.md`'s prose, trust this file and the actual code. Each phase ships as its own
version (tag + GitHub release, pushed to `develop`).

# v2 — native apps: `android/` (Kotlin + Compose) and `ios/` (Swift + SwiftUI)

Asked for on 2026-10-27: convert the app to native "like Mawakit" (prayer-times-lb's v2), starting
at v2, one commit + tag per feature, tested carefully. When Mawakit moved to `android/` + `ios/`
mid-conversion, the user chose **Android + iOS, every phase on both**. Each phase ships as
`2.0.0-alpha.N` (tag + GitHub pre-release, pushed to `develop`); **2.0.0** = the full test pass
(done 2026-10-27). New features from here: a minor version each, on both apps.
Android is tested here (JUnit + the Pixel_8a emulator); iOS on the macOS CI runner (`swift test`,
app build, UI smoke test + screenshots).

## v2 Phase 1 — Native Android skeleton (2.0.0-alpha.1) ✅
- [x] Gradle 9.3.1 / AGP 8.12 / Kotlin 2.2.10 / Compose BOM 2025.08 (Mawakit's set), minSdk 24,
      target 36 (then in `native/`)
- [x] Same application id, signing key (RN template `debug.keystore`) and launcher activity as
      v1, so v2 installs over it as an update — checked on the emulator (1.0.1 → alpha.1)
- [x] Launcher icons from v1, Android 12 SplashScreen with v1's bootsplash emblem on the night tile
- [x] Version source `version.properties` (build numbers from 100); `yarn bump` gains
      `pre`/`release`; `yarn release` reads it and marks `-alpha` as pre-release

## v2 Phase 2 — Two-app layout, iOS skeleton, CI (2.0.0-alpha.2) ✅
- [x] `native/` → `android/` with its tooling (`android/package.json`, `android/scripts/`); v1
      (React Native: `src/`, RN `android/` + `ios/`, `App.tsx`, configs, patches, assets) removed —
      in git history at `v1.0.2`
- [x] `ios/`: XcodeGen `project.yml`, `DaysCounterCore` Swift package (i18n resources, locale
      test), SwiftUI app skeleton, launch screen (night tile + emblem), v1's app icon, UI smoke test
      with screenshots
- [x] `yarn bump` also writes `ios/project.yml` (x.y.z + shared build number); icon generator
      writes both apps
- [x] CI (`.github/workflows/ci.yml`): Android unit tests (Linux), i18n copies identical, iOS
      `swift test` + app build + UI test on the simulator (macOS), APK on demand; since 2026-12-14
      iOS only every 10th version (`x.y1.0` tags) or by hand — no more `ci/**` scratch branches
- [x] Locale key-parity test in both apps

## v2 Phase 3 — Countdown engine, both apps (2.0.0-alpha.3) ✅
- [x] `core/` in Kotlin and Swift: `remaining` (calendar days, DST-safe), progress, calendar span,
      phrases (EN + Arabic forms), date/time formats, titles, relative phrases
- [x] Own day-number + UTC-offset arithmetic (`wallToInstant`) in both, so a DST-skipped time
      moves forward and a repeated one takes its first occurrence — identical on both platforms
- [x] `Strings` over the shared i18next JSON, `{{placeholders}}`, English fallback
- [x] Every v1 Jest test ported to JUnit (28 with the locale test) and XCTest (same cases), in
      Asia/Beirut, plus skipped/repeated-hour and day-number round-trip tests

## v2 Phase 4 — Data, theme, shell, Settings, both apps (2.0.0-alpha.4) ✅
- [x] Stores (countdowns + settings) as v1-shaped JSON — SharedPreferences / App Group
      UserDefaults — sanitized on load; seed 5 Sep 2027 once (9 store tests on each platform)
- [x] Android: first-launch import of v1's AsyncStorage (`RKStorage` SQLite) — countdowns, pin,
      settings; checked on the emulator with an Arabic/dark/2-countdown v1 database
      (iOS v1 never shipped: nothing to import)
- [x] Dusk theme (light/dark/system), instant RTL, icons (Lucide generated for Android, SF Symbols
      on iOS), the emblem drawn in code, animated loading screen, one shared clock
- [x] Tabs (Home / Settings; Android pager mirrored in Arabic); Settings: language, appearance,
      countdown options, delete all (confirm + toast), about with the full version
- [x] Home: a first version listing the countdowns (the real Home is phase 5)

## v2 Phase 5 — Home + editor, both apps (2.0.0-alpha.5) ✅
(v1 shipped Home and its editor together; every Home control opens the editor, so they're one
phase here too.)
- [x] Hero for the pinned countdown: live D/H/M/S (rolling digits), progress of the wait,
      "The day is here!" / count-up / "This date has passed"; "The wait in numbers" card
- [x] Other countdowns: icon, name, short date, progress line, headline number (hours/minutes on
      the last day), pin button (→ hero + widget, toast); upcoming first, then passed; empty state
- [x] Editor sheet: live preview, name (40), date wheels (1900–2100, day clamped) and time wheels
      (12/24 h), 9 colors, 12 icons, show-on-widget, past-date note, delete with confirm, toasts;
      new countdown = one month ahead at 00:00 in the first unused color (`CountdownDraft`, tested)
- [x] Android: in-window sheet over the tabs (scrim, slide, Back closes it, above the keyboard),
      snapping LazyColumn wheels; iOS: native sheet + wheel pickers

## v2 Phase 6 — Widgets, both apps (2.0.0-alpha.6) ✅
- [x] Android: v1's provider (same class name + prefs, so placed widgets survive the update) on the
      shared engine; payload built in Kotlin and re-pushed on every change and foreground; exact
      alarms via USE_EXACT_ALARM; Settings widget section + countdown picker sheet — checked on the
      emulator: in-app "Add the widget", live Chronometer, re-pin/re-color, Arabic, resize
      large → wide → small, alarm at 23:00 for a midnight change
- [x] iOS: WidgetKit extension (App Group), small/medium + lock-screen circular/rectangular/inline,
      live timer text, timeline at each day change; Settings widget section + picker; faces checked
      through the in-app gallery on CI
- [x] Arabic version line in About kept left-to-right (`ltr()` isolate; it read "٥.alpha-٢.٠.٠"),
      iOS labels made verbatim (interpolated literals carried bidi isolates) — both found testing
- [x] The large/medium widget no longer says "The day is here!" twice with count-up off (a v1 bug)
- [ ] On a real iPhone: placing the widget, the App Group sharing (needs a signing team)

## v2 — Full test + 2.0.0 ✅
- [x] Update over v1 for real (emulator): v1 1.0.1 installed fresh, data made in v1's own UI (a
      named countdown pinned, Arabic, 24-hour), v1's widget placed → v2 release APK installed over
      it: no signature error, the placed widget kept rendering before v2 was opened, and v2 opened
      with everything imported (hero = the pinned one, Arabic, 24-hour on, both countdowns)
- [x] Unit tests: Android 43/43 (JUnit), iOS `swift test` + the 5 UI tests on CI
- [x] Android release APK (R8, 1.6 MB) on a wiped emulator: fresh install (seed, defaults), add +
      pin a countdown, in-app "Add the widget", Arabic + dark (app, About version, widget), data
      kept across a force-stop and a reinstall
- [x] iOS screenshots of every screen EN/AR, light/dark, and the widget faces (CI artifact)
- [x] Fix from that run: the Arabic hero showed "٦٠" as "٦" (negative letter spacing measured too
      narrow in RTL → wrapped under `maxLines = 1`); no tightening in Arabic now
- [ ] Not verifiable here: a physical Android phone (lock-screen widget where allowed), a real
      iPhone (widget placement, App Group with a signing team), Google Play's USE_EXACT_ALARM
      policy before any Play release

# v1 — React Native app (removed in 2.0.0-alpha.2; git history, tag v1.0.2)

## Phase 1 — Scaffold (v0.1.0) ✅
- [x] Bare RN CLI 0.87.1 TS project, package `com.devlance.dayscounter`, display name
      "Days Counter" / launcher label "عدّاد الأيام" on Arabic phones (`values-ar/strings.xml`)
- [x] Fixed CLI scaffold bugs (malformed Kotlin dir, package.json name)
- [x] Deps pinned to the Hijri converter's proven native versions; worklets Babel plugin;
      gesture-handler first in `index.js`; the same two patch-package patches
- [x] CMake 3.31.6 pin (Windows long paths), release APK named `DaysCounter-<version>.apk`
- [x] `scripts/bump-version.js` (`yarn bump`), `scripts/github-release.js` (`yarn release`)
- [x] Docs: CLAUDE.md, CONTINUE_PROJECT.md, TODO.md, help.md, README.md, `.claude/skills/verify`

## Phase 2 — Countdown engine + stores (v0.2.0) ✅ (19/19 tests)
- [x] `src/core/countdown.ts`: calendar-aware remaining time (days flip at the target's wall-clock
      time, also across DST), H/M/S remainder, progress, upcoming/arrived/past (count up)
- [x] Breakdown phrases (months + days, weeks, total hours) with Arabic plurals; date/time formats
- [x] Countdown store (zustand + AsyncStorage): list, pinned id, add/edit/delete, seeded with
      5 Sep 2027; settings store (language, theme, show seconds, count up, 24-hour clock)
- [x] i18n EN/AR strings for the whole app
- [x] Jest tests in `Asia/Beirut` (DST crossings, every midnight flip, leap day, past dates)

## Phase 3 — App shell, brand, loader (v0.3.0) ✅ (typecheck clean)
- [x] Theme "Dusk" light/dark/system (ui-ux-pro-max), per-countdown palettes, spacing/typography
      tokens, `useDirection`, one shared clock (`useClock`)
- [x] Root stack + live-drag tab pager (Home / Settings, mirrors in Arabic)
- [x] Original app icon (Android legacy + adaptive + monochrome, iOS 1024) via `scripts/generate-icons.js`
- [x] Native splash (bootsplash, Android + iOS) → animated JS loading screen (seamless hand-off,
      min 1.2 s, reduced-motion aware)
- [x] Settings: language, appearance, about (the rest lands in Phase 5); Home placeholder

## Phase 4 — Home (v0.4.0) ✅ (typecheck clean)
- [x] Hero card for the pinned countdown: live days / hours / minutes / seconds tiles, target
      date, progress bar, "The day is here!" / count-up states
- [x] "The wait in numbers" card (calendar span, weeks, total hours)
- [x] List of the other countdowns (headline number, mini progress), tap to edit, pin from the list
- [x] Add / edit sheet: live preview, name, date wheels, time wheels, color, icon, pin toggle;
      delete with confirm; toasts
- [x] Empty state

## Phase 5 — Android widget (v0.5.0) ✅ (release build passes)
- [x] Turbo Native Module `DaysWidget` (codegen spec in `src/native/`); `useWidgetSync` pushes
      the pinned countdown + language + count-up on change and on every foreground
- [x] `DaysWidgetProvider`: `Countdown.kt` port of the engine, day count + live `Chronometer`
      H:MM:SS, alarms at each day change and one hour before it ("0:MM:SS" format), progress
- [x] Four layouts (small / square / wide / large) as an Android 12+ size map, so it resizes
      live; size thresholds for older Android; per-color gradient backgrounds; RTL; Arabic plurals
- [x] Declared for `home_screen|keyguard` (lock screen where the device allows it), picker preview
- [x] Pin-widget request from the app (`requestPinAppWidget`)

## Phase 6 — Settings (v0.6.0) ✅ (typecheck clean)
- [x] Language, appearance (follow system + light/dark tiles), about (since v0.3.0)
- [x] Countdown options (show seconds, count up after the date, 24-hour time)
- [x] Widget section (which countdown is pinned + picker, "Add the widget", lock-screen note)
- [x] Delete all countdowns with confirm

## Phase 7 — Full test + 1.0.0 ✅
- [x] `yarn test` (27/27), `yarn typecheck` (clean), `yarn lint` (0 errors, style warnings only)
- [x] Release build (arm64-v8a + x86_64), emulator run on a Pixel 8a (API 36): loader, Home, add /
      edit / delete, pin, Settings EN/AR light/dark, widget placed via the in-app button and
      resized large → wide → square live
- [x] Fixes from that run: sheets moved off RN `Modal` (bottom of Save/Cancel wasn't touchable),
      hero label under the number (Arabic wrap), Arabic-Indic digits on the widget
- [x] 1.0.0 release; universal APK (all ABIs, ~78 MB) built locally
- [x] 1.0.1: release-script upload fix; app unchanged
- [x] 1.0.2: no APKs on GitHub (user's call) — the 1.0.0 one removed, upload option dropped
- [ ] Physical phone run (lock screen widget on a device that supports it, exact alarms on 13+)
- [ ] iOS build (needs macOS; no WidgetKit widget — Android only)

## Ideas / not built (ask the user before building)
- Lock-screen live notification (offered, user chose widget only)
- Per-widget countdown choice (offered, user chose one pinned countdown)
- Reminders (e.g. "30 days left"), repeating yearly countdowns (birthdays), share as image
- iOS widget (WidgetKit) — needs macOS
