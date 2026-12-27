# Trio Build 438264b

Built 2026-12-27T00:37:34.000Z from `b4f95cf..438264b`.

## Highlights

- **Prevent lost watch log entries**
  - Watch log files are stored in arrival order so no entries are skipped.
  - You will no longer see gaps in the watch log when multiple files arrive together.
  - [View source](https://github.com/nightscout/Trio/pull/1942)

## Internal and Build-System Changes

- **Run built tests and shut down simulator**
  - CI now runs tests from the build's test manifest and shuts down the simulator.
  - This should make automated test runs more reliable and reduce delays.
  - [View source](https://github.com/nightscout/Trio/pull/1913)
- **Fix intermittent device log crash in tests**
  - This fixes intermittent unit-test crashes caused by device log file conflicts.
  - [View source](https://github.com/nightscout/Trio/pull/1939)
- **Stop flaky tests caused by a shared mock pump**
  - Tests that sometimes failed because of a shared mock pump now run consistently.
  - You will not see any change in the app or in already paired pumps.
  - [View source](https://github.com/nightscout/Trio/pull/1940)

## Build Metadata

- Source workflow: [52029851833](https://github.com/gordolio/Trio/actions/runs/52029851833)
- Previous built commit: [`b4f95cf4887ffb41cb7c2914dc8504d2533779dd`](https://github.com/gordolio/Trio/commit/b4f95cf4887ffb41cb7c2914dc8504d2533779dd)
- Current built commit: [`438264b6426d9a6fe7d09a7cb6dfb51bd703f4b2`](https://github.com/gordolio/Trio/commit/438264b6426d9a6fe7d09a7cb6dfb51bd703f4b2)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
