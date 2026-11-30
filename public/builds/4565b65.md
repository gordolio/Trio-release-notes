# Trio Build 4565b65

Built 2026-11-30T02:46:37.000Z from `9769bae..4565b65`.

## Highlights

- **Flag and warn about non-activatable therapy profiles**
  - Trio now flags therapy profiles that cannot be activated and shows the reason.
  - Editors and onboarding limit choices to valid values and warn when a pump makes profiles unusable.
  - [View source](https://github.com/nightscout/Trio/pull/1808)
- **Count 54 mg/dL as low instead of very low**
  - Charts and low-glucose detail now count 54 mg/dL as low instead of very low.
  - Percentages and chart segments will update to reflect the new low/very-low split.
  - [View source](https://github.com/nightscout/Trio/pull/1813)

## Build Metadata

- Source workflow: [46340042175](https://github.com/gordolio/Trio/actions/runs/46340042175)
- Previous built commit: [`9769bae6cd6f26c815306d15ad7918afd5177220`](https://github.com/gordolio/Trio/commit/9769bae6cd6f26c815306d15ad7918afd5177220)
- Current built commit: [`4565b65fbdd34075f73ff234723612a8047c9cb1`](https://github.com/gordolio/Trio/commit/4565b65fbdd34075f73ff234723612a8047c9cb1)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
