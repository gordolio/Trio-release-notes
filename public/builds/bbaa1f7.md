# Trio Build bbaa1f7

Built 2026-12-16T19:03:15.000Z from `5ca0937..bbaa1f7`.

## Highlights

- **Prevent app freeze when critical alert plays**
  - Critical alert sounds no longer freeze the app's interface when the audio is slow.
  - Vibration still starts immediately and alerts can be acknowledged or stopped as before.
  - [View source](https://github.com/nightscout/Trio/pull/1849)
- **Ignore future-dated glucose readings**
  - Trio now ignores glucose readings timestamped more than a few minutes in the future.
  - If a future-dated reading had stopped your loop, updating should let it resume without deleting data.
  - [View source](https://github.com/nightscout/Trio/pull/1883)
- **Alert title fix**
  - Alert messages now display the corrected titles.
  - [View source](https://github.com/nightscout/Trio/pull/1887)
- **Libre 2 Gen 2 sensor support**
  - Trio now supports FreeStyle Libre 2 Gen 2 sensors.
  - [View source](https://github.com/nightscout/Trio/pull/1888)

## Build Metadata

- Source workflow: [49867067466](https://github.com/gordolio/Trio/actions/runs/49867067466)
- Previous built commit: [`5ca09375aacba913201fee9cd60be6b66a661865`](https://github.com/gordolio/Trio/commit/5ca09375aacba913201fee9cd60be6b66a661865)
- Current built commit: [`bbaa1f75ae0c09f0697d467c07f3652815317c60`](https://github.com/gordolio/Trio/commit/bbaa1f75ae0c09f0697d467c07f3652815317c60)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
