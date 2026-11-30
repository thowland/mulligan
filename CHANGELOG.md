# Changelog

This file records every notable change to the project, one section per release. The ruleset has its own version, recorded in every package; changes to it are noted with the release that shipped them.

## 0.3.0 — Tablet screenshots and package names (2026-11-30)

This release gives tablet screenshots their own drop zone and lets the package carry the app's name. It ships ruleset 3.0.0, a major bump because the iPad 13" and both Android tablet presets moved out of the screenshots group into a new one; a session saved before the split is restored with the tablet group switched off, and its files and ticked presets are kept.

### Added

- An optional drop zone for tablet screenshots, with a switch to include it. Phone captures used to be enlarged to the tablet presets (1.71× for the iPad 13", 1.33× for the Android 10" tablet), which came out soft, because one screenshots group fed all six screenshot presets. The tablet group stays out of the previews, the findings and the package until a file is added to it or it is switched on (ruleset 3.0.0).
- An App name box on the Package tab. The name starts the ZIP's file name, as in `carePlusAR-2026-11-19-1430.zip`, and so names the folder it unzips to; without one the file is still `mulligan-<date>-<time>.zip`. Capitals are kept, anything other than a letter or a digit becomes a hyphen, and the name is cut at 40 characters. It is saved with the session and removed by Clear session, and the layout inside the ZIP is unchanged.

### Changed

- Development dependencies are current, including jsdom 31, `@testing-library/jest-dom` 8 and Vitest 5.1.1, and zustand is at 5.1.0. The lockfile no longer resolves minimatch 10.2.6, which had a denial-of-service advisory (GHSA-g3hv-75wg-m249) and reached the project only through a lint plugin.

### Fixed

- The linear-time budget tests take their timeouts from the budgets they check, so a slow CI runner fails a test only when one call exceeds its own budget.

## 0.2.0 — iPhone screenshot sizes (2026-10-29)

This release follows App Store Connect, which now takes iPhone screenshots for the 6.1" and 6.3" display slot at 1206 × 2622 or 1179 × 2556, so the 6.9" and 6.5" presets are replaced. It ships ruleset 2.0.0, a major bump because presets were removed; a saved session that had a removed preset selected loses that selection when it is restored.

### Added

- A WAF rate-based rule in front of CloudFront, blocking any client IP that makes more than 500 requests in five minutes, and a monthly AWS Budgets alarm for the stack's tagged resources.

### Changed

- The iPhone screenshot presets are now 6.3" (1206 × 2622, selected by default) and 6.1" (1179 × 2556), the sizes App Store Connect accepts for iPhone. The 6.9" and 6.5" presets are gone (ruleset 2.0.0).
- The requirements document opens with a note on how the published app differs from the internal tool it first described.

## 0.1.0 — First public release (2026-10-26)

The first release deployed to https://mulligan.beta-site.us, built over sprints 0 to 5 of the [implementation plan](docs/Mulligan%20Implementation%20Plan.md) and the fixes that followed. It ships ruleset 1.1.0.

### Images

- Separate drop zones for screenshots, the Google Play feature graphic and the app icon, with each file receiving only the presets of its group. Screenshots can be reordered, and the order sets the numbering in every folder.
- Presets for the iPhone 6.9" and 6.5", iPad 13", Android phone and 7" and 10" tablets, the Play feature graphic, and the App Store and Play icons. The first file dropped into a group with nothing ticked ticks that group's usual presets, so a dropped feature graphic is never left out of the package.
- Top-anchored crops for screenshots and centered crops for artwork, then an exact resize, with warnings for enlargement, heavy cropping and flattened transparency, and checks on every rendered file's dimensions, format, transparency and size. Rendering runs in background workers.

### Listing copy

- An editor per field for both stores, generated from the rules file, that reads rich pastes from Word, Google Docs and web pages and cleans characters and spacing without changing the wording, with a wording-integrity check after every clean.
- A side-by-side review of every change, with per-change revert for the rules that can get it wrong.
- Limit, required-field, promotional-language, emoji, unusual-character and keyword checks.
- Copy from iOS on the Google Play fields that have an App Store counterpart (ruleset 1.1.0).
- Import of CSV and JSON templates, with blank templates to send to agencies.

### Package

- One ZIP file with a folder per preset, the cleaned listing as text and JSON, and a manifest recording the rules version, the build, a fingerprint of every source and output, each crop and every finding. A package with failures can still be downloaded after a confirmation.

### Sessions

- Work is saved in the browser's own storage and restored after a reload or restart, kept for 30 days, and capped at 500 MB of images. Private windows and browsers that refuse storage fall back to working in memory with a notice.
- Clear session removes everything and never reports success unless the browser confirmed the deletion.

### Help, About and documentation

- Help and About pages; Help's tables are generated from the rules file, with a plain-language note for every rule.
- A README with screenshots and a guide to updating the rules when the stores change, released under GPL-3.0-or-later.

### Security and hosting

- A strict Content-Security-Policy with no network access, Trusted Types, cross-origin isolation and the other production headers, defined once and applied identically by the preview server and the CloudFront response headers policy, including on 304 responses.
- Hosting on a private S3 bucket behind CloudFront, provisioned by `infra/mulligan.yaml`, with a deploy script that runs the full gate, records the commit as the build id and checks the live headers after publishing.

### Fixed before release

- The preview server rendered a blank page in Safari, which applied `upgrade-insecure-requests` to localhost, and its 304 responses lacked the headers WebKit needs to start the render worker.
- Clear session could report success when the stored data had not been removed.
