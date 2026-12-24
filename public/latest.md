# Trio Build b4f95cf

Built 2026-12-24T07:29:16.000Z from `26c3bdb..b4f95cf`.

## Highlights

- **Fix crash when drawing treatments forecast cone**
  - Forecast cone drawing no longer crashes when typing a bolus quickly.
  - Cone-style forecasts now render reliably in Treatments; line-style forecasts were unaffected.
  - [View source](https://github.com/nightscout/Trio/pull/1934)
- **Bolus increment stays consistent when pumps change**
  - Adding or removing a pump no longer causes your bolus increment value to be lost or overwritten.
  - You should no longer see unexpected changes to the bolus increment after attaching or removing a pump.
  - [View source](https://github.com/nightscout/Trio/pull/1922)
- **Easier meal entry and tighter layout**
  - Tapping any Carbs, Fat, Protein, Note, or Bolus row focuses its field and the cursor starts at the end.
  - VoiceOver groups nutrient rows; layout spacing is tightened so the header blur won't show before scrolling.
  - [View source](https://github.com/nightscout/Trio/pull/1928)
- **Stats charts now use whole-day windows**
  - Stats charts now use whole calendar-day windows so headers, bars and labels match.
  - Date labels are consistent; swiping moves one window; multi-day bolus shows 'ø Total' average.
  - [View source](https://github.com/nightscout/Trio/pull/1867)
- **Treatments chart visual fixes**
  - Forecast cone and lines now stop at the top and no longer draw over the glucose pills.
  - Selection dots, older readings, spacing, and pill/axis text were corrected for clearer display.
  - [View source](https://github.com/nightscout/Trio/pull/1872)

## Alerting and Safety Changes

- **Update minimum OS and enable newer alarm features**
  - App requirements now state iOS 17.6, watchOS 10.6 and Xcode 26.
  - Meal-time reminders and critical alerts can use newer iOS alarm features on supported devices.
  - [View source](https://github.com/nightscout/Trio/pull/1933)

## Internal and Build-System Changes

- **Add automated code-convention checks**
  - Adds automated code-convention linting and a CI job to run those checks.
  - App users will not notice any change.
  - [View source](https://github.com/nightscout/Trio/pull/1647)
- **Use Xcode 27.2 for browser build**
  - Browser build now uses Xcode 27.2.
  - Browser builds should display properly on iPhone Duo screens instead of stopping short.
  - [View source](https://github.com/nightscout/Trio/pull/1924)

## Build Metadata

- Source workflow: [51532673379](https://github.com/gordolio/Trio/actions/runs/51532673379)
- Previous built commit: [`26c3bdb26e7725eb899152a0ffda4bf3c7bd970b`](https://github.com/gordolio/Trio/commit/26c3bdb26e7725eb899152a0ffda4bf3c7bd970b)
- Current built commit: [`b4f95cf4887ffb41cb7c2914dc8504d2533779dd`](https://github.com/gordolio/Trio/commit/b4f95cf4887ffb41cb7c2914dc8504d2533779dd)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
