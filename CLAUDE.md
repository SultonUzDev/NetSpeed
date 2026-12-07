# NetSpeed — working rules

Project overview, stack, screen structure and permissions: see `README.md`.

## General
- Commit only when asked. No AI attribution / `Co-Authored-By` lines. Never push.
- Test on the emulator (`ANDROID_SERIAL=emulator-5554`, AVD `Pixel_10a`). Install on the real phone
  only when the user explicitly asks. The debug build is `com.sultonuzdev.netspeed.debug`, so it
  sits beside the Play install.
- Verify with `./gradlew assembleDebug testDebugUnitTest`, `adb logcat -b crash`, and
  `adb shell uiautomator dump` (texts + bounds). No screenshots to check UI.
- Product goals: no crashes ever; errors shown in plain words with a way to fix them; only useful,
  understandable info (no jargon, no unused values); each fact on exactly one screen; permissions
  asked only when a feature is tapped, never on screen entry.

## Release notes ("What's new")
Every version bump needs new notes in all five Play languages, never the previous release's text.
- `distribution/whatsnew/whatsnew-<locale>` for `en-US`, `hi-IN`, `id`, `ru-RU`, `zh-CN`: one
  plain-text file each, uploaded to Play by `release.yml` (`whatsNewDirectory`). Max 500 characters
  per file. File names use Play's locale codes exactly (`id`, not `in-ID`).
- `samples/whatsnew_<version>.txt`: the same notes in Play Console's paste format
  (`<en-US>…</en-US><hi-IN>…</hi-IN>…`), for pasting by hand when promoting a release.
- Write for users, not developers ("Fixed a crash when…"), and reuse the app's own translated terms
  from `res/values-<lang>/strings.xml` (e.g. `settings_monitor_speed`, `nav_settings`) so the notes
  match what users see in the app.
- Write the paste file first, then generate the per-locale files from it so the two never differ.

## Audits (screen by screen)
An audit is **read-only**: report, change no code until the user says "fix" (then fix everything
listed, enhancements included unless told otherwise).

Order: one screen per round, in tab order (Speed, Usage, History), then Settings. Present the
report, wait for "fix", fix and verify; the user then says "start X screen audit".

Per screen:
1. Trace the whole path: Screen → ViewModel/contract → use cases → repository → data source
   (Android APIs), plus services, workers, widgets, tile, receivers reading the same data.
2. Crash hunt at every layer: flows without `.catch` or with a silent fallback; `as` casts on system
   services (use `as?`); `startActivity` without a try (safe launcher → "Not available on this
   device"); unguarded `viewModelScope.launch` writes; DataStore without IOException/corruption
   handling; swallowed `CancellationException`; `startForegroundService` without a matching
   `startForeground`; Preview/layoutlib missing services.
3. Error UX: failures reach the user as a friendly message (error state with Retry, or snackbar) and
   a log. One failing part must not blank the screen: show "Couldn't read" for that part, never
   fake zeros.
4. Content: every row useful and plainly worded; flag raw values, jargon, misleading defaults,
   facts duplicated on another screen; text overflow / large font scale.
5. Permissions: denied and permanently-denied states each show a message plus a fix action; returning
   from system Settings refreshes state (ON_RESUME).
6. Edge cases on the emulator, then confirm `logcat -b crash` is empty. Useful:
   `dumpsys battery set/reset`, `settings put system font_scale 1.3|2.0`, `svc wifi|data
   enable/disable`, `pm grant/revoke` (+ `pm clear-permission-flags`), `appops set <pkg>
   GET_USAGE_STATS allow|ignore`, `cmd uimode night yes`, `cmd overlay enable-exclusive --category
   com.android.internal.systemui.navbar.threebutton|gestural`, `dumpsys window windows`.
7. Research what similar Play Store apps offer for the feature; propose enhancements with real value.

Report format: per screen, a table `# | Severity (High/Medium/Low) | file:line | problem in user
terms | proposed fix`, then a short "Enhancements" list. Mark emulator-confirmed items
"(confirmed)". Keep it concise.

On "fix": fix at the root, in the shared place every caller uses (one guard in the data source, not
one per screen); reuse shared UI components; add a small unit test for non-trivial logic; build +
test, install on the emulator, re-run the exact scenario via uiautomator, check the crash buffer.
Report what changed, what was verified, and what could not be verified on the emulator.
