# AGENTS.md: Fuel Ledger (Android)

## Working rules

1. Keep source, comments and documentation in English, UTF-8 without BOM. Interface text is a string resource: English in `values/` (the default) and Italian in `values-it/`. Never put a user-visible literal in Kotlin; `StringResourcesTest` fails when the two files differ in keys or placeholders. Use `UiText` where there is no composable context (view models, widget, notifications).
2. Increment `versionName` (SemVer) and `versionCode` for a release. Synchronize `VERSION` in `build_apk.bat` and update `CHANGELOG.md`.
3. Run `.\gradlew.bat testDebugUnitTest` before delivery. After visual changes, review `app/build/screenshots/` and refresh the committed screenshots and demo if needed.
4. Do not commit, tag or push without explicit conversation authorization, except the standing release procedure in "Development rules and release counters", rule 5.
5. Use `DashTheme.colors` and the typography tokens in `ui/theme`. Keep one amber accent, tabular numbers and no gradients. Take animation timing, easing and springs from `ui/Motion.kt` (no literal durations at call sites); loops must check `rememberMotionEnabled()` so they stop when the user turns system animations off.
6. Keep data offline by default. There are two network paths, both started by a tap in Settings and never in the background: the update (`update/`: reads the latest release through `update/GitHubReleases.kt` and, when the user taps Update app, downloads that release's APK from GitHub and hands it to the system installer; it sends nothing about the user) and the optional sync with the user's own Supabase project (`sync/`, inert unless `supabase.properties` is present at build time and the user signs in). A third network path is voice entry in Android Auto (`car/VoiceRefuelScreen.kt`): started only by the user tapping Voice in the car, it streams the car microphone audio to the phone's `SpeechRecognizer`, which may send it to Google (`EXTRA_PREFER_OFFLINE` is set, so on-device recognition is used when available). Do not add other network access, analytics, third-party cloud services or automatic cloud backup. Never put the Supabase `service_role` key or `supabase.properties` in the repository. CSV files must be chosen by the user.
7. Never commit signing keys, passwords, `local.properties`, database files or APKs. Release APKs live in `dist/` and only the latest versioned one is kept: `build_apk.bat` deletes older builds from `dist/` after a successful build. Never leave APKs in the repository root.
8. Never overwrite unrelated user changes. Follow the parent workspace instructions when available.
9. One branch only: `main`. Do not keep feature branches, locally or on GitHub. Work lands on `main`; for a change that needs review, open a pull request from a short-lived branch and delete it as soon as it is merged. Release tags point to commits that are on `main`.
10. Every version that is pushed gets a GitHub release with its APK attached (`vX.Y.Z` tag, one `FuelLedger-vX.Y.Z.apk`, notes from `docs/releases/vX.Y.Z.md`), created at the same time as the push. The in-app update (`update/GitHubReleases.kt`) reads only the latest GitHub release: without it the app says there are no updates. Follow "Publishing a release" in `docs/install.md`; the tag must match `versionName`.

## Development rules and release counters

1. Every release follows this order, and each step is checked before the next one: bump `versionName` and `versionCode` in `app/build.gradle.kts` (`versionCode` grows by exactly 1) and `VERSION` in `build_apk.bat`; append `<versionName> <versionCode>` to `docs/releases/version-counters.txt`; write the `CHANGELOG.md` section and `docs/releases/vX.Y.Z.md`; run `powershell -NoProfile -File tools\check-release.ps1` and `.\gradlew.bat testDebugUnitTest`; merge to `main`; build the APK with `build_apk.bat`; tag `vX.Y.Z` on the `main` commit and create the GitHub release with the APK attached.
2. A version number is never reused. `tools/check-release.ps1` fails when the tag already exists locally or on `origin`.
3. A release is complete only when `gh release view vX.Y.Z` shows the release with exactly one `FuelLedger-vX.Y.Z.apk` asset. A tag without that release does not count as published.
4. The counters in `docs/releases/version-counters.txt` are the release history: one line per published version, oldest first. Do not edit an existing line.
5. Standing release authorization (owner decision, this repository only). When the owner asks for a release or a merge, run the whole procedure without asking again: merge the change to `main`, run `tools/check-release.ps1` and `.\gradlew.bat testDebugUnitTest`, build the signed APK with `build_apk.bat` (it reads the signing password from the ignored `keystore.properties`; never print or copy it), tag `vX.Y.Z` on the `main` commit, push the tag and create the GitHub release with `gh release create`. Stop and report, without tagging or publishing, when a check, the test run or the build fails, when `dist/` does not hold exactly one APK for the new version, or when the tag already exists. This authorization covers releases of this repository only; any other push still needs an explicit request.

## Toolchain

Use JDK 17 or 21 and Android SDK 34. The wrapper uses Gradle 8.7.

In the original local workspace, the portable JDK is at `03_Sviluppo_Software/Tool_e_Config/tools/jdk-21/jdk-21` and the SDK is at `Tool_e_Config/tools/android-sdk`. Prefer `JAVA_HOME`, `ANDROID_HOME` or an ignored `local.properties` over machine-specific paths in committed files.

Source files under `app/`, `tools/` and the Gradle build scripts are encrypted on GitHub with transcrypt (see README, "Encrypted source"). Before committing in a new clone, check `git config --get transcrypt.cipher` returns `aes-256-cbc`; the `crypt` filter is required, so commits fail instead of leaking plain text when it is missing. Never print or commit the password.

See [codemap.md](codemap.md) for entry points and responsibilities.
