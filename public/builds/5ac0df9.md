# Trio Build 5ac0df9

Built 2026-12-20T15:39:00.000Z from `71e835f..5ac0df9`.

## Highlights

- **Prevent lost boluses after pump history outages**
  - Pending delivered boluses are no longer removed from IOB or Nightscout after pump history read outages.
  - IOB and Nightscout treatments will remain correct after intermittent pump communication failures.
  - [View source](https://github.com/nightscout/Trio/pull/1841)
- **Expanded statistics export**
  - PDF statistics exports now include a one-page summary and daily glucose profile pages.
  - Exports also include mean and median, a 2-week default range, page numbers, and a footer disclaimer.
  - [View source](https://github.com/nightscout/Trio/pull/1880)
- **Cap SMB low temp at max safe basal**
  - SMB 30-minute low temp is now limited to the user's max safe basal and floored to a supported rate.
  - You should no longer see SMB low-temp suggestions that exceed your configured Max Basal.
  - [View source](https://github.com/nightscout/Trio/pull/1886)
- **Tandem pump removal fix and label update**
  - You can now remove the Tandem pump manager from Trio.
  - Tandem Mobi no longer shows a "Beta" label in the pump list.
  - [View source](https://github.com/nightscout/Trio/pull/1901)
- **Clear saved pump on deletion**
  - Deleted pumps no longer reappear after restarting the app.
  - State updates from a removed pump are ignored so it cannot be saved again.
  - [View source](https://github.com/nightscout/Trio/pull/1902)

## New Features

- **Trio v1.1.0 release**
  - Adds Tandem Mobi pump support, direct Dexcom sensor and watch support, therapy profiles, new alarms and more.
  - You can export clinic-ready statistics and see the new Glycemia Risk Index.
  - [View source](https://github.com/nightscout/Trio/pull/1898)

## Interface Improvements

- **Updated translations from Crowdin**
  - Many app strings were updated with new or corrected translations.
  - German insulin unit text was adjusted from “IE” to “E”, so German wording may differ.
  - [View source](https://github.com/nightscout/Trio/pull/1896)
- **Clearer App Group build error message**
  - Build failures now show an instruction to assign the Trio App Group.
  - The build run summary and GitHub error annotation list the affected bundle identifiers to fix.
  - [View source](https://github.com/nightscout/Trio/pull/1903)
- **Show 'Remind Me to Eat' in Settings search**
  - The 'Remind Me to Eat' and Meal-Time Reminder option now appear in Settings search results.
  - Selecting a result opens Bolus Calculator and jumps to the Meal-Time Reminder section.
  - [View source](https://github.com/nightscout/Trio/pull/1907)

## Internal and Build-System Changes

- **Allow CI to recreate missing app profiles**
  - Automated CI builds can now create missing app profiles.
  - This is an internal build fix; app behavior for users is unchanged.
  - [View source](https://github.com/nightscout/Trio/pull/1893)
- **Code formatting update**
  - No user-visible changes; this update only reformats source files.
  - [View source](https://github.com/nightscout/Trio/pull/1897)
- **Manual builds and clearer runner explanations**
  - Trio no longer builds on a schedule; run the 4. Build Trio workflow manually for new TestFlight builds.
  - If GitHub had no macOS runner the workflow now explains why and gives retry guidance.
  - [View source](https://github.com/nightscout/Trio/pull/1900)
- **Xcode 27 build and tests fix**
  - No user-facing changes; app behavior and features remain the same.
  - [View source](https://github.com/nightscout/Trio/pull/1904)
- **Release coordination update**
  - The project received the v1.1.0 minor release update.
  - No specific user-facing changes are included in the description.
  - Human review recommended.
  - [View source](https://github.com/nightscout/Trio/pull/1899)

## Build Metadata

- Source workflow: [50642494339](https://github.com/gordolio/Trio/actions/runs/50642494339)
- Previous built commit: [`71e835f68841d4e06843d61797976423475ad626`](https://github.com/gordolio/Trio/commit/71e835f68841d4e06843d61797976423475ad626)
- Current built commit: [`5ac0df9d4269ef49b75eacbdce21237380204a7f`](https://github.com/gordolio/Trio/commit/5ac0df9d4269ef49b75eacbdce21237380204a7f)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
