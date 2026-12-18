# Trio Build 71e835f

Built 2026-12-18T00:55:19.000Z from `bbaa1f7..71e835f`.

## Highlights

- **Adaptive CGM smoothing replaces exponential smoother**
  - CGM smoothing now uses Adaptive Smoothing when Smooth Glucose Value is on.
  - You may see a smoother CGM chart with fewer spikes and better trend responsiveness.
  - [View source](https://github.com/nightscout/Trio/pull/1302)
- **Czech translation updates**
  - Updated Czech translations and other localized app text.
  - You may notice wording tweaks and some Czech unit labels changed from "U" to "j".
  - [View source](https://github.com/nightscout/Trio/pull/1889)
- **Meal reminder cancel icon updated**
  - Meal-time reminder banner uses the same ⊠ cancel icon and title size as other Home cancel buttons.
  - Tapping the icon still cancels the reminder as before.
  - [View source](https://github.com/nightscout/Trio/pull/1890)

## Internal and Build-System Changes

- **Handle Trio App Group missing from Apple profiles**
  - Build tools will recreate provisioning profiles that lack the Trio App Group.
  - Regular app users should see no difference.
  - [View source](https://github.com/nightscout/Trio/pull/1876)

## Build Metadata

- Source workflow: [50192588028](https://github.com/gordolio/Trio/actions/runs/50192588028)
- Previous built commit: [`bbaa1f75ae0c09f0697d467c07f3652815317c60`](https://github.com/gordolio/Trio/commit/bbaa1f75ae0c09f0697d467c07f3652815317c60)
- Current built commit: [`71e835f68841d4e06843d61797976423475ad626`](https://github.com/gordolio/Trio/commit/71e835f68841d4e06843d61797976423475ad626)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
