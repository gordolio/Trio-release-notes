# Trio Build 7317d31

Built 2026-12-28T21:34:21.000Z from `135d380..7317d31`.

## Highlights

- **Redesign App Icon picker with selectable styles**
  - The icon picker now shows each design on a swipeable page and you tap a style to set it.
  - The selected style is marked (ring and check) and VoiceOver reads readable design and style names.
  - [View source](https://github.com/nightscout/Trio/pull/1873)

## Internal and Build-System Changes

- **Support building Trio on Xcode Cloud**
  - Trio can now be built and uploaded from Xcode Cloud.
  - [View source](https://github.com/nightscout/Trio/pull/1914)
- **Manual build runner choice: Mac mini or GitHub-hosted**
  - You can choose to run manual builds on the project’s Mac mini or on GitHub-hosted runners.
  - Mac mini builds are restricted to the repository owner’s manual branch triggers.
  - [View source](https://github.com/gordolio/Trio/commit/6cd8e1fc6a356dfaafab257a546c732288f4fa19)
- **Update Mac mini Xcode setting for CI**
  - The project's GitHub build setup now targets the Mac mini's Xcode installation.
  - End users will not see any change to the app.
  - [View source](https://github.com/gordolio/Trio/commit/7317d3167a3a43f6e0712bb5957e31b98685bd93)

## Build Metadata

- Source workflow: [52388264506](https://github.com/gordolio/Trio/actions/runs/52388264506)
- Previous built commit: [`135d380bed8f59c2c2f3452d560f8722abc2047d`](https://github.com/gordolio/Trio/commit/135d380bed8f59c2c2f3452d560f8722abc2047d)
- Current built commit: [`7317d3167a3a43f6e0712bb5957e31b98685bd93`](https://github.com/gordolio/Trio/commit/7317d3167a3a43f6e0712bb5957e31b98685bd93)
- Provenance model: `openai/gpt-5-mini`
- Generator: `0.3.1`, prompt `7`
