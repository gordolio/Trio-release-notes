# Trio Build 9e3994a

Built 2027-01-02T13:28:26.000Z from `ab5442b..9e3994a`.

## Highlights

- **Delayed critical alarms ring on time**
  - Delayed critical alarms now sound on schedule even if Trio is suspended.
  - The two-hour "Trio Not Active" alarm will ring at its intended time.
  - [View source](https://github.com/nightscout/Trio/pull/1944)
- **Fix CGM calibration NaN with identical sensor values**
  - Calibrations with identical sensor values now produce a correct finite offset instead of 500 mg/dL.
  - Non-finite (invalid) calibration entries are ignored.
  - [View source](https://github.com/nightscout/Trio/pull/1959)
- **Medtrum dosing and bolus stall alert**
  - Medtrum-connected doses are rounded down to 0.05 U steps and boluses under 0.05 U are refused.
  - A new critical alert notifies you if a bolus stalls (possible occlusion).
  - [View source](https://github.com/nightscout/Trio/pull/1975)
- **Dropped calibrations are logged, not marked added**
  - Non-finite calibration values are dropped and logged as warnings.
  - The "Calibration added" message appears only when a calibration is actually stored.
  - [View source](https://github.com/nightscout/Trio/pull/1981)

## Build Metadata

- Source workflow: [53302968351](https://github.com/gordolio/Trio/actions/runs/53302968351)
- Previous built commit: [`ab5442b532304e3940e0f474c9e918e23e96350b`](https://github.com/gordolio/Trio/commit/ab5442b532304e3940e0f474c9e918e23e96350b)
- Current built commit: [`9e3994a4b557a614db3b538def9f88ef4c71871e`](https://github.com/gordolio/Trio/commit/9e3994a4b557a614db3b538def9f88ef4c71871e)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
