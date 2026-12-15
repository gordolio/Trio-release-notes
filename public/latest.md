# Trio Build 5ca0937

Built 2026-12-15T06:04:43.000Z from `8d22e8c..5ca0937`.

## Highlights

- **Show reason when a run produces no forecast**
  - Logs now include the reason when a determination produces no forecast.
  - Runs that include a forecast are logged the same as before.
  - [View source](https://github.com/nightscout/Trio/pull/1851)
- **Use the actual primary app icon**
  - The app now correctly detects and uses the primary app icon chosen at build time.
  - The icon picker shows the correct selected icon and tapping icons now works as expected.
  - [View source](https://github.com/nightscout/Trio/pull/1877)
- **Translation updates for Polish and French**
  - Updated Polish and French translations and removed stale strings.
  - Polish and French users will see updated text in the app.
  - [View source](https://github.com/nightscout/Trio/pull/1878)
- **Separate fork translations from upstream**
  - App screens and labels remain unchanged and translations are preserved.
  - [View source](https://github.com/gordolio/Trio/pull/33)

## Build Metadata

- Source workflow: [49472271680](https://github.com/gordolio/Trio/actions/runs/49472271680)
- Previous built commit: [`8d22e8c482b23f66534357e3851bad00d89500e2`](https://github.com/gordolio/Trio/commit/8d22e8c482b23f66534357e3851bad00d89500e2)
- Current built commit: [`5ca09375aacba913201fee9cd60be6b66a661865`](https://github.com/gordolio/Trio/commit/5ca09375aacba913201fee9cd60be6b66a661865)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
