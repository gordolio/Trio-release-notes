# Trio Build 8d22e8c

Built 2026-12-13T16:57:32.000Z from `601f6d1..8d22e8c`.

## Highlights

- **Relicense to AGPL and update privacy text**
  - Trio's license is changed to AGPL-3.0-or-later and legal notices updated.
  - In-app privacy and Report a Problem text now clearly explain what data you can share.
  - [View source](https://github.com/nightscout/Trio/pull/1840)
- **Watch retries Nightscout credentials after unlock**
  - The watch retries reading Nightscout credentials after a restart until it can use them.
  - Uploads resume after the watch is unlocked instead of waiting for the phone to resend credentials.
  - [View source](https://github.com/nightscout/Trio/pull/1864)
- **Nightscout credentials only when Watch reads sensor**
  - The phone stops sending Nightscout credentials to watches that don't read the sensor.
  - Turning off Read on Apple Watch removes saved Nightscout credentials from the watch.
  - [View source](https://github.com/nightscout/Trio/pull/1863)
- **Updated app translations (many languages)**
  - Many user-visible strings were translated or improved across multiple languages.
  - Privacy and permission texts (e.g., camera, Bluetooth, notifications) now show localized wording.
  - [View source](https://github.com/nightscout/Trio/pull/1871)
- **Fix false CGM sensor start after migration**
  - Trio no longer reports a spurious sensorStart after updating from CGMBLEKit.
  - Migrating users won't get an unnecessary calibration or sensor reset on the first reading.
  - [View source](https://github.com/nightscout/Trio/pull/1874)

## Alerting and Safety Changes

- **Watch logs failed Nightscout credential saves**
  - If the watch can't save Nightscout credentials, it now writes a warning to the watch log.
  - Uploads continue from memory, but after a restart the watch may wait for the phone; the log will explain why.
  - [View source](https://github.com/nightscout/Trio/pull/1865)

## Build Metadata

- Source workflow: [49134010468](https://github.com/gordolio/Trio/actions/runs/49134010468)
- Previous built commit: [`601f6d12d3d5cf75061f88697c47c2c482be05dd`](https://github.com/gordolio/Trio/commit/601f6d12d3d5cf75061f88697c47c2c482be05dd)
- Current built commit: [`8d22e8c482b23f66534357e3851bad00d89500e2`](https://github.com/gordolio/Trio/commit/8d22e8c482b23f66534357e3851bad00d89500e2)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
