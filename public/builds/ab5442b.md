# Trio Build ab5442b

Built 2026-12-31T21:46:22.000Z from `4f60a5d..ab5442b`.

## Highlights

- **Watch upload logging and late batch retention**
  - Upload logs now show whether each watch upload used cellular or Wi-Fi.
  - Phone now preserves and accepts watch log batches that arrive late so log lines aren't lost.
  - [View source](https://github.com/nightscout/Trio/pull/1943)
- **Bolus calculator follows smoothed glucose**
  - Bolus calculator now uses smoothed glucose values when smoothing is enabled.
  - Low-glucose warnings and a raw-BG safety check still use the lower of raw and smoothed.
  - [View source](https://github.com/nightscout/Trio/pull/1951)
- **Safe legacy pump status migration**
  - App will no longer crash on first launch after updating from older versions.
  - Legacy pump status will be imported at startup so prior pump state is kept.
  - [View source](https://github.com/nightscout/Trio/pull/1938)

## Internal and Build-System Changes

- **Stabilize pump status history tests**
  - No user-visible change; only test code updated to prevent intermittent pump status history test failures.
  - [View source](https://github.com/nightscout/Trio/pull/1941)
- **LiveActivity uses the app's version and build**
  - The LiveActivity extension now uses the main app's version and build number.
  - You should see no change in app behavior.
  - [View source](https://github.com/nightscout/Trio/pull/1955)

## Build Metadata

- Source workflow: [53042434078](https://github.com/gordolio/Trio/actions/runs/53042434078)
- Previous built commit: [`4f60a5d429f3e53aa10d29aa2f20164f7744572b`](https://github.com/gordolio/Trio/commit/4f60a5d429f3e53aa10d29aa2f20164f7744572b)
- Current built commit: [`ab5442b532304e3940e0f474c9e918e23e96350b`](https://github.com/gordolio/Trio/commit/ab5442b532304e3940e0f474c9e918e23e96350b)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
