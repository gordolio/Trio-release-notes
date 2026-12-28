# Trio Build 135d380

Built 2026-12-28T04:43:50.000Z from `438264b..135d380`.

## Highlights

- **Upload sensor changes only once**
  - Sensor changes are now saved and uploaded to Nightscout only once. Old sensor changes are kept for 90 days.
  - [View source](https://github.com/nightscout/Trio/pull/1931)
- **Keep Dynamic Island compact for meal reminders**
  - Meal-time reminder countdown no longer expands the Dynamic Island.
  - On iOS 27 when the island is narrow the countdown is shown as a small circular ring instead of long text.
  - [View source](https://github.com/nightscout/Trio/pull/1909)

## Build Metadata

- Source workflow: [52223231070](https://github.com/gordolio/Trio/actions/runs/52223231070)
- Previous built commit: [`438264b6426d9a6fe7d09a7cb6dfb51bd703f4b2`](https://github.com/gordolio/Trio/commit/438264b6426d9a6fe7d09a7cb6dfb51bd703f4b2)
- Current built commit: [`135d380bed8f59c2c2f3452d560f8722abc2047d`](https://github.com/gordolio/Trio/commit/135d380bed8f59c2c2f3452d560f8722abc2047d)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
