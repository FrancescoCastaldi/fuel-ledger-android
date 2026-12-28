# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) and this project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.18.0] - 2026-12-28

### Changed

- When the cloud database is paused or cannot be reached, the sync message says so and shows the date of the last successful sync.

### Fixed

- The Supabase keep-alive workflow now fails when the key is missing or the answer is not a success, instead of reporting a ping that registered no activity.

## [0.17.0] - 2026-12-13

### Added

- The fuel checkpoint dialog can read odometer, remaining range and fuel percentage from a screenshot, on the phone, with no network. The values stay editable before they are saved.

### Changed

- Fuel predictions read the whole history: refuels and checkpoints form one timeline, recent driving weighs more (half-life of 120 days), and the range decay is calibrated from every stretch measured within one tank.

### Fixed

- After a fill-up with no newer checkpoint, the predicted range is the range shown before the fill-up plus the fuel added at the average consumption, instead of the range before the fill-up.
- The range decay is no longer measured across a fill-up, and a mistyped odometer reading no longer shortens the history.

## [0.16.1] - 2026-12-13

### Changed

- Cloud sync uses the Supabase publishable key instead of the legacy anon key. Access is still limited by row level security to your own data. Versions 0.16.0 and older stop syncing with the cloud: install this version to keep syncing. Your data on the phone is not affected.

## [0.16.0] - 2026-12-13

### Added

- Statistics can be exported as a PDF report from the Statistics screen. The report covers the period on screen: the figures, spending per salary cycle, fill-ups, expenses, vehicle data and reminders, laid out on A4 with the app's colors and logo. It is saved where you choose, and nothing is sent anywhere.

## [0.15.0] - 2026-12-13

### Changed

- Visual refresh across the app. Day mode reads as a paper logbook and night mode as an instrument cluster. The amber accent is reserved for fills, the gauge and primary actions, while text accents use a deeper amber in day mode so they stay readable on paper.
- Screen titles and section titles use Barlow Condensed, and numbers use tabular figures so columns line up. Labels in the redesigned screens use sentence case instead of all caps.
- Fill-ups, expenses and deadlines are shown as ledger rows: the main value on the left, the figures on the right, and hairline separators instead of cards.
- The fill-up form is grouped into Receipt, Reading and Amount sections, and the full tank switch sits last.
- Status labels are outlined pills. Due soon uses the warning color and overdue keeps the danger color.
- Charts draw other spending in steel grey so fuel stays the accent, and each chart has a legend.
- The navigation bar and home screen widget use the readable amber text accent for their selected and label colors.
- Statistics: period totals are consistent, the average price per liter is weighted, and fuel cost per km is shown.

## [0.14.0] - 2026-11-19

### Added

- Press feedback: list rows scale slightly while pressed.
- Shared transitions: a refuel, expense or deadline row morphs into its edit form.

### Changed

- Refreshed palette: the amber accent is warmer and richer, backgrounds and surfaces are deeper in night mode and cleaner in day mode, and warning now reads differently from the accent. All text and status colors meet WCAG contrast targets, checked by a unit test.
- Motion uses one set of timing tokens and springs in `ui/Motion.kt`: tab switches fade through, forms slide along one axis, the gauge needle settles with a small overshoot, and chart bars and the splash follow the same easing.
- Compose BOM 2024.09.00 and navigation-compose 2.8.0, needed for shared element transitions.

## [0.13.0] - 2026-11-18

### Added

- Km per day: on the Dashboard for the last 30 days, and in Statistics for the chosen period, from fill-ups and checkpoints.
- Salary cycles: spending runs from the 10th to the 9th of the next month, shown on the Dashboard and in Statistics.
- Statistics period filter: current cycle, 3, 6 or 12 cycles, all time, or a custom range.
- Statistics charts for spending per salary cycle, km per day and price per liter, all following the period filter.

### Fixed

- Cloud sync stopped at fuel checkpoints because the cloud table lacked the deleted flag. Run the new line in `docs/supabase/schema.sql` once.
- A cloud write that the server refuses now shows the reason from the server in the sync message.

## [0.12.0] - 2026-11-15

### Changed

- Decoupled `CarRepository` into pure Kotlin domain repository interfaces (`domain/repository/`) and dedicated Room implementations (`data/`), preserving backward compatibility through a composite facade.
- Introduced a pure Kotlin UseCases layer (`domain/usecase/`) orchestrating domain calculations, validations, and repository operations with zero Android framework dependencies.
- Refactored all 10 ViewModels to Unidirectional Data Flow (UDF/MVI) with immutable `UiState`, `UiAction` sealed interfaces, and buffered `UiEvent` channels.
- Decoupled `AppViewModelProvider` and Android Auto (`car/`) to interact through `FuelLedgerUseCases` without direct database coupling.

### Added

- Fuel prediction and range telemetry engine (`FuelPredictionEngine`): computes daily burn rate (km/day and liters/day), estimated empty date, days of fuel remaining, reserve alerts, and range decay curve analysis.
- Mid-tank telemetry checkpoints: `FuelCheckpoint` Room entity, `FuelCheckpointDao`, and deterministic Room migration version 6 (`6.json`).
- Quick checkpoint logging dialog (`AddCheckpointDialog`) and prediction card (`FuelPredictionCard`) on Dashboard with decay sparkline and 1-tap logging.
- Fuel runout days estimation displayed on Android Auto overview and Glance wide widget.
- Full CSV codec (type 'C' records) and Supabase cloud sync support (`fuel_checkpoints` table with RLS) for telemetry checkpoints.
- Unit test suites for decoupled repositories (`RoomRepositoriesTest`), domain UseCases (`FuelLedgerUseCasesTest`), ViewModel UDF flows (`ViewModelsUdfTest`), `FuelPredictionEngineTest`, and Room migration 5 to 6.

## [0.11.1] - 2026-11-05

### Changed

- The intro video is no longer shown at startup. It is opened from **Settings > About > Intro video**.
- **Settings > Updates** checks the version first: a release that is not newer than the installed app is never downloaded.

## [0.11.0] - 2026-11-05

### Added

- Android Auto: a templated app (Car App Library, IOT category) with an overview of average consumption, this month's cost, cost per kilometre, the latest fill-up and the next deadline.
- Android Auto: costs screen (this month, last month, this year, cost per kilometre, recent fill-ups) and vehicle picker.
- Android Auto: fill-up entry one field at a time (odometer, liters, total), checked with the same rules as the phone form.
- Android Auto: dictated fill-up. The car's microphone feeds the phone's speech recognizer, and the sentence fills the same fields. Needs Android 13 or newer on the phone.
- Cold-start brand video (`res/raw/splash_yaris.mp4`) in place of the animated mark; tap to skip. Reduced-motion users keep the static splash.

### Changed

- AGENTS rule 6 names voice entry in Android Auto as a user-started network path: the phone's speech recognizer may send the audio to Google.

## [0.10.1] - 2026-11-05

### Changed

- Enabled APK Signature Scheme v1, v2, and v3 (`enableV3Signing = true`) for Android 9 to 14 key lineage verification and Play Protect compatibility.
- Configured `PackageInstaller.SessionParams` in `SelfInstaller` with `PACKAGE_SOURCE_STORE` (API 33+) and `setRequestUpdateOwnership(true)` (API 34+) so in-app updates bypass browser download warnings and claim update ownership.

## [0.10.0] - 2026-11-05

### Added

- Automated GitHub Actions keep-alive workflow (`.github/workflows/supabase-keepalive.yml`) pinging Supabase REST API every 3 days to eliminate the 7-day inactivity project pause on the free tier.
- Receipt and invoice photo attachments support for refuels and expenses: local caching and compression (`AttachmentManager`) and Supabase Storage client (`SupabaseStorageApi`).
- Room database schema version 5 migration adding `receiptPath` to `refuels` and `expenses` tables, with full test coverage and schema export (`5.json`).
- Seasonal tire mileage tracker (`TireTracker`): calculates km driven on summer vs winter tires and computes upcoming seasonal swap deadlines.
- Fiscal report and business mileage exporter (`ReportExporter`): calculates mileage, total costs, fuel cost per km, and exports summary CSV for expense reimbursements.
- End-to-end application startup and upgrade verification suite (`AppStartupTest`).

### Changed

- Supabase cloud sync codec (`CloudCodec`) and CSV backup (`CsvCodec`) updated to support the new optional `receipt_path` field while maintaining 100% backward compatibility with existing backups and cloud records.
- Cloud schema (`docs/supabase/schema.sql`) updated with `receipt_path` columns, `receipts` storage bucket and row-level security policies.

## [0.9.0] - 2026-10-30

### Added

- Guided scan of a fill-up, in the camera: the widget's fuel shortcut and the dashboard's **+** open it straight away. It reads the odometer and the range from the cluster first, then the amount, liters and price per liter from the pump display. Each step shows a pop-up with what it read, and nothing reaches the form until you tap **Confirm**. **Reread** and **Skip** are always there, and **Use the receipt** falls back to the photo flow.
- A pump display is accepted only when its three figures agree (liters x price = amount). A digit misread by the camera breaks that check, so it is not offered.
- Tests for the pump reader, the value lock shared by the cluster and the pump, and the state of a guided scan.

### Changed

- The cluster and the receipt share one form path: the pump's figures fill liters, price and total the same way a receipt does.
- The OCR number corrections are one shared module.

## [0.8.0] - 2026-10-30

### Added

- In-app updates: **Settings > Updates > Update app** downloads the new APK from GitHub inside the app, with a progress bar and cancel. The download is checked against the published SHA-256 and the signing certificate, then handed to Android's installer. The first time, Android asks once to allow installs from Fuel Ledger; the app continues by itself when you come back. If the in-app path fails, the browser download stays one tap away.
- Tests for the download (progress, digest, cancel, cleanup), the decision on the downloaded APK, and the update flow with fakes for the network, the package manager and the installer.

### Changed

- The update row is driven by a service that lives in the app, so a download keeps going when you leave Settings.

### Upgrading

- 0.8.0 is installed by hand, once, from the release page. From 0.8.1 on, updates run from the app.

## [0.7.0] - 2026-10-30

### Added

- Dashboard scan in the new fill-up form: a live camera view reads the odometer and the remaining range from the instrument cluster, on the phone. A value is taken once it holds steady across frames, and **Use values** fills the form. Frames are never saved. A gallery photo works too, and its values are marked for checking.
- Cluster positions per vehicle: a 3x3 map in the vehicle form tells the scan where the odometer and the range are printed. The default is the bottom corners.
- Tests for the dashboard parser, the value stabilizer, the odometer limits from the history, the frame mapping and the version 4 migration.

### Changed

- The database moves to schema version 4: two columns on vehicles. Existing data is kept, and existing cars get the bottom corners.
- CSV backups and cloud rows carry the two positions. Files and rows written before 0.7 import with the bottom corners.
- The receipt scan message points to the cluster scan for the odometer.

### Upgrading with cloud sync

- Run the two `alter table` lines at the top of `docs/supabase/schema.sql` in your Supabase project before installing 0.7 on any phone that syncs. Sync fails on unknown columns until they exist.

## [0.6.0] - 2026-10-21

### Added

- Optional cloud sync with your own Supabase project. Sign in with Google in the browser (code flow with a proof key, no Google Play Services) and tap **Migrate and sync**: vehicles, fill-ups, expenses and reminders are merged both ways, the newest change wins and deletions propagate. Nothing syncs in the background. The tables and their row level security are in `docs/supabase/schema.sql`, the setup in `docs/cloud-sync.md`. The section stays switched off until `supabase.properties` (ignored by Git) holds the project URL and anon key at build time.
- Tests: the sync engine with two phones and a cloud that drops stale writes, the cloud codec, the sign-in proof key and session parsing, and the version 3 migration.

### Changed

- The database moves to schema version 3: every record gets a UUID and a last-change time, and a table of pending deletions is added. Existing data is kept.
- Deleting a record now leaves a tombstone until the next sync, and the CSV import tombstones the records it replaces.

## [0.5.0] - 2026-10-21

### Added

- Italian translation of the whole app: screens, form errors, notifications and the home screen widget. The app follows the phone's language (Italian or English); on Android 13 and later it also appears in the system's per-app language settings. Numbers and dates follow the language (1.234,5 and 21/10/2026 in Italian).
- Richer motion. Dashboard: cards enter in sequence, the gauge needle springs with a little overshoot while its digits count up on their own curve, and amounts climb to their values. Charts: bars grow in sequence, the consumption line draws left to right with points popping in, and selecting a point fades the tooltip. Lists: rows cascade in, reorder smoothly and collapse when swiped away before the deletion is reported. Navigation: tabs cross-fade with a slight zoom, other screens slide along the horizontal axis, and the fill-up button pops in and shrinks to an icon while a list is scrolled. Fields fade to amber when the app calculates a value, an overdue badge breathes, and the splash draws the ledger lines before the name appears.
- **Check for updates** in Settings, which becomes **Update app** when GitHub has a newer release and opens the APK download. It is the app's only network request and runs only when tapped. The row is available in English and Italian.
- Tests: English and Italian string files must have the same keys and placeholders, Italian text is resolved under Robolectric, and swipe-to-delete and the stagger timing are covered.

### Changed

- All interface text now lives in string resources (`values/` English, `values-it/` Italian). View models hold `UiText` instead of literals, enum labels moved to `ui/Labels.kt`, reminder phrases come from `Fmt.daysPhrase` as `UiText`, and CSV import errors are typed (`CsvFormatException`) so they can be shown in the user's language.
- Display formatting follows the app language: Italian conventions in Italian, British ones otherwise.
- Unit tests run with a fixed English locale, so results do not depend on the language of the machine.
- Only English and Italian library resources are packaged.
- The app now declares the `INTERNET` permission, for the update check only. `ACCESS_NETWORK_STATE` stays removed.

## [0.4.0] - 2026-10-21

### Added

- Optional "Range before fill-up" field. With it, consumption is estimated for partial fill-ups too, from the change in displayed range between two readings.
- Statistics card "Estimated from range", with a calibration against full-to-full segments that shows how far the board computer is off.
- GitHub Pages download page (`docs/index.html`) whose button always links to the APK of the latest release.
- The CSV backup carries the range in a new last column. Files from earlier versions still import, and older apps ignore the column.

### Changed

- `build_apk.bat` writes the APK to `dist/` and deletes older builds there, so only the latest one is kept.
- The database moves to schema version 2 (new nullable `rangeBeforeKm` column). Existing data is kept. Room schemas are now exported to `app/schemas/` and a test covers the 1 to 2 migration.

### Security

- Encrypted the source code on GitHub with transcrypt (AES-256-CBC), rewriting the existing history and tags. Documentation and release assets stay readable.

## [0.3.0] - 2026-10-20

### Added

- Receipt scan in the new fill-up form: camera or gallery photo, on-device ML Kit text recognition and a parser for Italian pump receipts (liters, price per liter, total, date). Inconsistent liters are recalculated from price and total.
- Home screen widget built with Glance: average consumption, odometer, most urgent reminder and a fill-up shortcut. It refreshes after every change and once a day.
- Tests for receipt parsing and the widget summary, plus rendered widget screenshots.

### Changed

- The fill-up shortcut opens the form directly and skips the cold-start animation.
- Release APKs include ARM native code only, which keeps the ML Kit model at about 33 MB instead of 56 MB.
- Releases are signed with a personal key and distributed on GitHub Releases, with an Obtainium guide in `docs/install.md`. Debug-signed builds must be uninstalled first; export a CSV backup before doing so.
- `build_apk.bat` asks for the signing password with hidden input when `keystore.properties` exists; the password is read from `FUEL_LEDGER_KEY_PASSWORD` and never stored on disk.

### Security

- Removed the `INTERNET` and `ACCESS_NETWORK_STATE` permissions that ML Kit adds, so the app stays offline.

## [0.2.0] - 2026-10-20

### Added

- Fuel Ledger vector identity, adaptive launcher icon and notification mark.
- Animated cold-start needle with a system-animation-disabled fallback.
- Static and animated SVG wordmarks, English review screenshots and a dashboard startup GIF rendered from Compose.
- Tests for English formatting and splash completion.

### Changed

- Renamed the project and application ID to `com.fcastaldi.fuelledger`.
- Translated the interface, enum names, messages and repository documentation into English.
- Switched display formatting to English while retaining euros, liters and kilometers.
- Renamed local storage and CSV identifiers. The earlier prototype remains a separate app; its CSV format is not directly compatible.

### Security

- Disabled Android automatic cloud backup to keep app-managed data local.

## [0.1.0] - 2026-10-20

### Added

- Local Italian-language prototype with multiple vehicles, fill-ups, full-to-full consumption, expenses and reminders.
- Daily reminder notifications, monthly spending charts and CSV import/export.
- Automatic day/night themes, animated gauge and rolling odometer.
- Unit, Room repository and screenshot-rendering tests.

Version 0.1.0 was a local prototype and was not published.

[Unreleased]: https://github.com/FrancescoCastaldi/fuel-ledger-android/compare/v0.15.0...HEAD
[0.15.0]: https://github.com/FrancescoCastaldi/fuel-ledger-android/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/FrancescoCastaldi/fuel-ledger-android/compare/v0.13.0...v0.14.0
[0.6.0]: https://github.com/FrancescoCastaldi/fuel-ledger-android/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/FrancescoCastaldi/fuel-ledger-android/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/FrancescoCastaldi/fuel-ledger-android/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/FrancescoCastaldi/fuel-ledger-android/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/FrancescoCastaldi/fuel-ledger-android/releases/tag/v0.2.0
[0.1.0]: https://github.com/FrancescoCastaldi/fuel-ledger-android
