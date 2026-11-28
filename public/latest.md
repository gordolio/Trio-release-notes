# Trio Build ad21ba9

Built 2026-11-28T19:51:20.000Z from `2609c72..ad21ba9`.

## Highlights

- **Snooze label uses app duration formatting**
  - Snooze pill now uses the app's shared duration formatter.
  - Units, spacing, and spoken wording for snoozed alarms now match other duration labels.
  - [View source](https://github.com/nightscout/Trio/pull/1791)
- **Apple Watch: Dexcom G7 & Configurable Complications**
  - Trio can read Dexcom G7 directly on Apple Watch and adds configurable Apple Watch complications.
  - Complications can show glucose, a gauge, IOB, a chart or loop status and show stale readings as --.
  - [View source](https://github.com/nightscout/Trio/pull/1809)
- **Watch ignores Low/High alarms turned off on phone**
  - The watch no longer sounds Low or High alarms that are turned off on the phone.
  - [View source](https://github.com/nightscout/Trio/pull/1812)
- **Reject remote boluses and carbs unknown to sender**
  - Remote bolus and meal commands are refused if the sender couldn't have seen recent treatments.
  - Commands must be recent, won't run twice, and a refused meal no longer leaves carbs saved.
  - [View source](https://github.com/nightscout/Trio/pull/1789)
- **Unify insulin decimal formatting**
  - Insulin amounts now show up to three decimals and respect your locale.
  - Pumps using 0.025 U steps will display the third decimal when set that precisely.
  - [View source](https://github.com/nightscout/Trio/pull/1730)

## Internal and Build-System Changes

- **Remove unused code and packages**
  - Removed unused Swift packages, helper, imports, and dead files. No user-facing changes.
  - [View source](https://github.com/nightscout/Trio/pull/1795)

## Build Metadata

- Source workflow: [46181001154](https://github.com/gordolio/Trio/actions/runs/46181001154)
- Previous built commit: [`2609c72f585f300fd7d8c085b26c10f27601cb54`](https://github.com/gordolio/Trio/commit/2609c72f585f300fd7d8c085b26c10f27601cb54)
- Current built commit: [`ad21ba9a8e491da8698a7b5507e267e5c87a7f52`](https://github.com/gordolio/Trio/commit/ad21ba9a8e491da8698a7b5507e267e5c87a7f52)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
