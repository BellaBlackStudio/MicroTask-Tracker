# MicroTask Tracker — Changelog

Developed by BellaBlackStudio · [Español](CHANGELOG_ES.md)

This public changelog documents pre-release development milestones. The app is not yet available on Google Play.

## 0.3.2 — Technical completion and final validation
- Improved scrolling clearance in Tasks and Platforms, responsive Statistics layouts and accessibility at large font sizes.
- Added localized, accessible names for all platform colors and refined English rate terminology across the interface and exports.
- Hardened decimal amount parsing and improved long Excel headers while preserving historical values, calculations and file formats.
- Refined Android backup rules: local Room and DataStore records are excluded from cloud backup, while compatible device-to-device transfer remains supported; manual JSON backup and restore are unchanged.
- Corrected the English income-distribution heading, the complete restore dialog and unintended partial translation of user-entered names, titles and categories.
- Regenerated and verified the final Spanish and English screenshots and demonstration exports using fictional data only.
- Phase 4C automated validation passed 27/27 unit tests and 20/20 instrumented tests; Android Lint reported 0 errors and 12 informational warnings.
- After Phase 4C, the APK was corrected to use the original debug signature and manually validated on a physical device without data loss. Offline operation, basic TalkBack use and Spanish/English exports were also verified. The automated suites were not rerun after the signature-only correction.
- Technical development is complete. Production signing, the release AAB, Google Play listing and commercial publication remain pending.

## 0.3.1 — Export improvements
- Native offline Excel (.xlsx) export with five worksheets: Summary, Tasks, Platforms, Payments and Statistics.
- Localized CSV export with readable dates, durations, monetary amounts and formula-injection protection.
- 20 unit tests and 14 instrumented tests passed; zero Android Lint errors, as reported by the development environment.
- Spanish CSV and XLSX demonstration files opened successfully in Excel for the web.
- Pending: spreadsheet header layout refinements and verification of the hourly profitability calculation criteria.

## 0.3.0 — Interface refinement and validation
- Improved dashboard, task filters, payment summaries and statistics.
- Clearer earnings calculation summary, localized formats and redesigned platform editor with 12 colors and 8 icons.
- Improved chart labeling and currency separation.
- 13 unit tests and 11 instrumented tests passed during the version validation; zero Android Lint errors.
- Final adaptive launcher icon subsequently integrated without changing the version number or business logic.

## 0.2.0 — Functional improvements
- Eight payment calculation methods, including processed audio and units.
- Historical rates and explicit manual earnings overrides.
- Second-level time precision and non-destructive database migration.
- Spanish and English interfaces, redesigned screens and expanded CSV/JSON exports.
- Manual validation of task editing, payment states, currency separation, persistence and backup restoration.

## 0.1.0 — Initial functional prototype
- Dashboard, platform and task management, payment tracking and statistics.
- Persistent timer with pause and resume.
- Offline local storage, light and dark themes, CSV export and JSON backup/restore.

## Before public release
- Create and securely retain the production signing key, then generate the release AAB.
- Complete the Google Play listing, Data safety form and commercial publication process.

Contact: bellablackstudio@gmail.com
