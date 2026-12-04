# Trio Build c65c764

Built 2026-12-04T15:11:18.000Z from `f12bbef..c65c764`.

## Highlights

- **Watch: tapping running preset no longer opens stuck screen**
  - Tapping a running preset now just closes the sheet. Other presets still show an acknowledgement.
  - [View source](https://github.com/nightscout/Trio/pull/1796)
- **Fix alert dismissal snooze behavior**
  - Dismissing an alert now snoozes only that alert's kind or just acknowledges it, not all alarms.
  - Pump-related Trio alerts now follow the Device Alarms settings and appear on that screen.
  - [View source](https://github.com/nightscout/Trio/pull/1823)
- **Distinct watch taps for glucose alarms**
  - Watch alarms now use different tap patterns for urgent low, high, and low.
  - Urgent-low alerts repeat three-tap bursts until Trio is opened.
  - [View source](https://github.com/nightscout/Trio/pull/1821)
- **Open Treatments shortcut**
  - Open Trio directly to the Treatments screen from Shortcuts, Siri, Spotlight, or the Action Button.
  - It only opens the screen and does not enter or deliver any treatments.
  - [View source](https://github.com/nightscout/Trio/pull/1828)
- **Watch bolus safety checks and confirmation**
  - Watch-initiated boluses are checked for safety and blocked if over pump limits.
  - If a nonblocking check fails, the Watch shows the reason and you can confirm by dialing the crown again.
  - [View source](https://github.com/nightscout/Trio/pull/1648)

## Interface Improvements

- **Clearer snooze time labels**
  - Snooze pill now shows durations like "1h 30m" instead of "720m".
  - VoiceOver now reads the remaining snooze time in hours and minutes.
  - [View source](https://github.com/nightscout/Trio/pull/1829)
- **Show COB and IOB on Treatments pills**
  - Treatment pills now show COB and IOB instead of repeating entered carbs and bolus.
  - Values match the Home screen and include VoiceOver labels for accessibility.
  - [View source](https://github.com/nightscout/Trio/pull/1831)
- **Live Activity IOB display improved**
  - IOB is now centered, uses insulin blue, and shows the unit with less spacing.
  - Numbers are bolder for easier reading.
  - [View source](https://github.com/nightscout/Trio/pull/1830)

## Internal and Build-System Changes

- **Remove unused Crowdin config and CODEOWNERS**
  - Removed the unused crowdin.yml file and its CODEOWNERS entry.
  - This does not change app behavior for end users.
  - [View source](https://github.com/nightscout/Trio/pull/1801)

## Build Metadata

- Source workflow: [47356356058](https://github.com/gordolio/Trio/actions/runs/47356356058)
- Previous built commit: [`f12bbef99493255899a9052cd9494b5a0e54eb2a`](https://github.com/gordolio/Trio/commit/f12bbef99493255899a9052cd9494b5a0e54eb2a)
- Current built commit: [`c65c76409eaaacfca6f7aaf8fd6dd2b7dfe58038`](https://github.com/gordolio/Trio/commit/c65c76409eaaacfca6f7aaf8fd6dd2b7dfe58038)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
