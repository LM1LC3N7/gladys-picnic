# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.4] - 2026-12-08

### Changed

- Trademark notice added: Picnic and its logo (no logo on the cover: Picnic reserves its logos)

## [0.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Changed

- Declared for the Netherlands, Germany, Belgium and France only (`countries: ["NL", "DE", "BE", "FR"]`): the Gladys catalog of an
  instance located elsewhere no longer lists it in its browse views (the
  search still finds it). Requires Gladys 5.3.0 or later.

## [0.1.2] - 2026-10-23

## [0.1.1] - 2026-10-17

### Added

- Sign-in to Picnic (Netherlands, Germany, Belgium, France) with the e-mail,
  the password (sent as its MD5 digest, like python-picnic-api2) and the
  country; the session token kept in `/data` and renewed from the answers,
  no sign-in per cycle.
- Two-step verification when Picnic asks for it: the integration stops and
  says so; "Send the verification code" (SMS or e-mail) and "Verify the
  code" finish the sign-in from the configuration screen. No code is ever
  requested by itself.
- One read-only Picnic device: start and end of the next delivery slot, its
  estimated arrival when Picnic gives one, the order cut-off, the status of
  the last order, the number of articles and the total of the cart.
- Scene trigger "Picnic delivery approaching", once per delivery, when the
  estimated arrival is within the configured lead (15 minutes by default).
- Reads every 15 minutes (5 to 60), every 5 minutes on the delivery day and
  every 2 minutes around the delivery, with the live position.
- Resilience: a refused token signs in again once, then the integration
  pauses with a message and tries once more after 1 h, 6 h, then every
  24 h; a refused password stops until the configuration
  changes or the test button is clicked; 429 pauses every path (1 minute to
  6 hours); 5xx and network errors retried after 2 to 30 minutes.
- "Test the connection" button; documentation in English and French;
  `LICENSE` and `THIRD_PARTY_NOTICES.md` shipped in the image.

[Unreleased]: https://github.com/LM1LC3N7/gladys-picnic/compare/v0.1.4...HEAD
[0.1.4]: https://github.com/LM1LC3N7/gladys-picnic/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/LM1LC3N7/gladys-picnic/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-picnic/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-picnic/releases/tag/v0.1.1
