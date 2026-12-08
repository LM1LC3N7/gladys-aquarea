# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

### Changed

- Trademark notice of Aquarea in the README, the docs and THIRD_PARTY_NOTICES

## [Unreleased]

## [0.1.6] - 2026-12-08

## [0.1.5] - 2026-12-08

## [0.1.4] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.3] - 2026-11-04

### Changed

- Integration SDK 0.16 (no change for the devices).

## [0.1.2] - 2026-10-28

### Added

- Hot water ceiling option (°C): 65 °C by default, from 40 to 65 °C.

### Changed

- README: the store install note replaces the work-in-progress notice, and the
  Releasing section no longer says the store topic is still to be added.
- The hot water setpoint slider goes up to the ceiling (65 °C at most), or to
  the limit of the heat pump when it is lower.

### Fixed

- The hot water setpoint is never written above 65 °C: HeishaMon accepted up
  to 75 °C and the cloud followed the limit the heat pump reports, with no
  ceiling of the integration. Both paths now keep the value under the ceiling,
  a value above it is brought back, and a lower limit of the heat pump wins.

## [0.1.1] - 2026-10-16

### Added

- Panasonic Aquarea heat pumps through Aquarea Smart Cloud: Panasonic ID login
  as the Comfort Cloud app does it (two-factor accounts send their code with a
  button), the session kept between restarts (never the password), every
  heat pump of the account in Discovery, a status read every 2 minutes (the
  copy kept by the cloud when the adapter does not answer live).
- Panasonic Aquarea heat pumps through HeishaMon: its topics on your MQTT
  broker (one or several base topics, retained values, last will, the extra
  power block of the newer heat pumps), or its web page without a broker.
- One device per heat pump: on/off, heating mode (off, heating, cooling, auto;
  off keeps the hot water), activity, zone 1 and 2 temperatures and setpoints
  (a shift on a heating curve, or a water temperature), hot water tank
  temperature, setpoint and heating, outdoor temperature, quiet mode, powerful
  mode, defrost, error code; through HeishaMon also the water inlet and outlet
  temperatures, compressor frequency, power consumed and heat produced.
- Energy dashboards: the consumption per day of the cloud (finished days), or
  an energy index in kWh computed from the power HeishaMon reports.
- "Heat pump error" scene trigger: a new error code (H62, F12…).
- Transport badges: cloud or local, degraded when the adapter does not answer
  live, when HeishaMon is offline or silent for 15 minutes.
- "Test the connection" button, feature names in French or English.

[Unreleased]: https://github.com/LM1LC3N7/gladys-aquarea/compare/v0.1.6...HEAD
[0.1.6]: https://github.com/LM1LC3N7/gladys-aquarea/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/LM1LC3N7/gladys-aquarea/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/LM1LC3N7/gladys-aquarea/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-aquarea/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-aquarea/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-aquarea/releases/tag/v0.1.1
