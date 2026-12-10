# Trio Build 601f6d1

Built 2026-12-10T05:10:30.000Z from `5803ce4..601f6d1`.

## Highlights

- **Support for Tandem Mobi pump**
  - Trio can now pair with and use Tandem Mobi pumps.
  - Tandem pump alarms and alerts show in Trio and follow your Device Alarms settings.
  - [View source](https://github.com/nightscout/Trio/pull/1786)
- **Rapid glucose change alerts**
  - Alarms now notify when glucose is changing rapidly rather than only when it’s high or low.
  - They default to off and add new sounds plus editor options for configuring them.
  - [View source](https://github.com/nightscout/Trio/pull/1725)
- **Replaces Dexcom G6 driver with G6SensorKit**
  - Your existing Dexcom G6 settings migrate and start in passive mode.
  - Apple Watch can now read the transmitter, and G5 users will no longer have a selected CGM.
  - [View source](https://github.com/nightscout/Trio/pull/1861)
- **Watch uploads readings to Nightscout**
  - Your Apple Watch can upload its glucose readings to Nightscout when the phone stops.
  - A new Watch setting lets you enable this so followers keep seeing continuous glucose data.
  - [View source](https://github.com/nightscout/Trio/pull/1825)
- **Glucose tablet simulator for CGM**
  - Adds a simulated 'glucose tablet' to the CGM simulator to test carb-ratio calibration.
  - New settings let you take or clear a tablet, set a 90 min target delta, and preview BG changes and trends.
  - [View source](https://github.com/gordolio/Trio/commit/1df091cb97e112ef7ebecc39d681ad92fc607360)

## New Features

- **Show Apple Watch battery in Nightscout status**
  - Trio can add your Apple Watch battery level and charging status to Nightscout.
  - A new Apple Watch setting (off by default) lets you enable this upload.
  - [View source](https://github.com/nightscout/Trio/pull/1834)

## Fixes

- **Fix profile name update on Home screen**
  - Home now updates the active therapy profile name safely.
  - The profile name shown over the chart will update reliably when profiles change.
  - [View source](https://github.com/nightscout/Trio/pull/1847)

## Algorithm and Dosing Changes

- **Prevent temp basal cancellations from tiny rounding errors**
  - Running temp basal rates will no longer be cancelled due to tiny numerical differences.
  - Messages and displayed rates will use the normalized value instead of confusing long decimals.
  - [View source](https://github.com/nightscout/Trio/pull/1854)

## Pump and CGM Changes

- **Tandem closed-beta pump integration update**
  - Updates Tandem pump integration used by the closed-beta branch.
  - Users in the Tandem closed beta may notice updated Tandem pump behavior.
  - [View source](https://github.com/nightscout/Trio/pull/1785)
- **Show Tandem reservoir on home screen**
  - Tandem pump reservoir level now appears on the home screen.
  - Nightscout device status will include Tandem reservoir levels.
  - [View source](https://github.com/nightscout/Trio/pull/1774)
- **Add Tandem Mobi (Beta) pump option**
  - Trio now offers Tandem Mobi as a pump option. It appears as Tandem Mobi (Beta) in the pump picker.
  - [View source](https://github.com/nightscout/Trio/pull/1859)

## Alerting and Safety Changes

- **Tandem pump alerts now match Trio's catalog**
  - Tandem pump alerts now match Trio's alert catalog, so device alarm settings and sounds work.
  - Tandem now appears correctly in the device catalog with an explicit identifier.
  - [View source](https://github.com/nightscout/Trio/pull/1722)
- **Fix data race in persisted properties**
  - Fixes a background data race in persisted properties used for suspension and temp-basal state.
  - Users should see no change in behavior but fewer rare timing-related errors.
  - [View source](https://github.com/nightscout/Trio/pull/1848)
- **Watch blocks actions disallowed by usage mode**
  - The watch now immediately refuses actions your Watch Usage Mode disallows.
  - It shows the same refusal message the phone would.
  - [View source](https://github.com/nightscout/Trio/pull/1855)

## Interface Improvements

- **New Liquid Glass app icon**
  - Trio uses a new Liquid Glass app icon (liqglass) as the default on iPhone and Apple Watch.
  - You can still pick any existing icon in Settings → Features → App Icons.
  - [View source](https://github.com/nightscout/Trio/pull/1811)
- **Double and triple trend arrows on watch bobble**
  - The watch will show one or two extra arrows to indicate double or triple glucose trends.
  - Arrow cutouts are now filled with the background so the bobble's glow doesn't show through.
  - [View source](https://github.com/nightscout/Trio/pull/1856)
- **Show xDrip4iOS sensor and transmitter status**
  - Trio shows xDrip4iOS sensor and transmitter status in Settings and Home.
  - You can view recent readings, lifecycle info (warmup/expiry/remaining), and battery details.
  - [View source](https://github.com/nightscout/Trio/pull/1857)
- **Remove (Beta) from Libre 3 device name**
  - Libre 3 / 3+ no longer show “(Beta)” in their device name.
  - Localized app text updated to reflect the removal.
  - [View source](https://github.com/nightscout/Trio/pull/1866)

## Build Metadata

- Source workflow: [48473342092](https://github.com/gordolio/Trio/actions/runs/48473342092)
- Previous built commit: [`5803ce42f5da56756348e05616e40ee860779972`](https://github.com/gordolio/Trio/commit/5803ce42f5da56756348e05616e40ee860779972)
- Current built commit: [`601f6d12d3d5cf75061f88697c47c2c482be05dd`](https://github.com/gordolio/Trio/commit/601f6d12d3d5cf75061f88697c47c2c482be05dd)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
