<div align="center">
  <img src="MicroTaskTracker_Icon_Master.png" width="128" alt="MicroTask Tracker app icon">
  <h1>MicroTask Tracker</h1>
  <p><strong>Every task counts.</strong></p>
  <p>Your time. Your tasks. Your earnings.</p>
  <p>Android · Kotlin · Jetpack Compose · Offline</p>
  <p><a href="README_ES.md">Leer en español</a></p>
</div>

## About the app

MicroTask Tracker is an Android productivity app designed by **BellaBlackStudio** for microtask workers, AI training contributors, paid study participants and freelancers. It brings work time, task records, earnings and payment status together in one place.

## Screenshots

Final v0.3.2 screenshots using fictional demonstration data. Rates are not official.

<table>
  <tr>
    <th>Dashboard</th>
    <th>Time tracking</th>
    <th>Earnings calculation</th>
  </tr>
  <tr>
    <td><img src="screenshots/en/01_Dashboard.png" width="220" alt="Dashboard"></td>
    <td><img src="screenshots/en/03_Timer.png" width="220" alt="Time tracking"></td>
    <td><img src="screenshots/en/05_Earnings_Calculation.png" width="220" alt="Earnings calculation"></td>
  </tr>
</table>

<table>
  <tr>
    <th>Payments</th>
    <th>Statistics</th>
    <th>Platforms</th>
  </tr>
  <tr>
    <td><img src="screenshots/en/06_Payments.png" width="220" alt="Payments"></td>
    <td><img src="screenshots/en/07_Statistics.png" width="220" alt="Statistics"></td>
    <td><img src="screenshots/en/08_Platforms.png" width="220" alt="Platforms"></td>
  </tr>
</table>

<table>
  <tr>
    <th>Dark mode</th>
    <th>Settings</th>
  </tr>
  <tr>
    <td><img src="screenshots/en/10_Dark_Mode.png" width="220" alt="Dark mode"></td>
    <td><img src="screenshots/en/11_Settings.png" width="220" alt="Settings"></td>
  </tr>
</table>

## Key features

- Custom platforms, categories and task history.
- Persistent timer with pause and resume, plus manual time entry.
- Eight payment methods, including per unit and per hour or minute of processed audio.
- Separate tracking of actual work time and processed audio duration.
- Automatic earnings calculations, historical rates and hourly profitability.
- Pending, approved, paid and rejected payment states.
- Dashboard and statistics with separate currency totals.
- Excel (.xlsx) export with five sheets: Summary, Tasks, Platforms, Payments and Statistics.
- Localized CSV export and JSON backup and restore.
- English and Spanish interfaces; light and dark themes.
- Fully offline operation without a mandatory account.

## Export samples

All sample files contain fictional demonstration data only.

- English: [Excel (.xlsx)](samples/MicroTaskTracker_Demo_EN.xlsx) · [CSV](samples/MicroTaskTracker_Demo_EN.csv)
- Spanish: [Excel (.xlsx)](samples/MicroTaskTracker_Demo_ES.xlsx) · [CSV](samples/MicroTaskTracker_Demo_ES.csv)

## Technology

| Area | Technology |
| --- | --- |
| Platform | Native Android (Android 8.0+) |
| Language | Kotlin |
| Interface | Jetpack Compose, Material 3 |
| Local data | Room, DataStore Preferences |
| Architecture | MVVM, repositories, Coroutines and Flow |
| Build and version control | Gradle, Git |

## Development process

An AI-assisted development project combining product planning, UX decisions, iterative implementation with Codex, manual testing, bug reporting and regression testing. BellaBlackStudio defines the requirements, reviews the interface and validates user workflows.

## Quality and status

**Version 0.3.2** · Technical development completed · Commercial publication pending.

| Check | Result |
| --- | --- |
| Unit tests | 27/27 passed |
| Instrumented tests | 20/20 passed |
| Android Lint | 0 errors; 12 informational warnings |
| Physical-device functional validation | Passed |
| Basic TalkBack validation | Completed |
| Offline operation | Verified |
| Update without data loss | Verified |
| Spanish and English exports | Verified |

The automated results above correspond to Phase 4C. The APK was subsequently corrected to use the original debug signature and then manually validated on a physical device; the automated suites were not rerun after this signature-only correction. The update preserved platforms, tasks and preferences, and the final manual validation confirmed the corrected localization, user-entered text, economic calculations and exports.

See the [public changelog](CHANGELOG.md) for the full version history.

## Privacy and availability

The app stores its records locally, works without an internet connection and does not require an account. This is an independent tracking tool, not a job marketplace or payment processor, and is not affiliated with microtask platforms.

Read the [Privacy Policy in English](Privacy_Policy_EN.md) or the [Política de privacidad en español](Privacy_Policy_ES.md).

This repository is a public product showcase. Application source code, APK files, signing keys and debug builds are not distributed here. The app has not yet been published on Google Play.

Contact: [bellablackstudio@gmail.com](mailto:bellablackstudio@gmail.com)

---

<div align="center"><strong>BellaBlackStudio</strong> · Every task counts.</div>
