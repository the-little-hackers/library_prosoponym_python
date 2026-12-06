# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Changed
- The exceptions derive from `ErrorCodeException`, which replaces
  `TheLittleHackersBaseError` in `thelittlehackers-core`.  This requires
  a version of `thelittlehackers-core` newer than 1.5.0.

## [1.0.1] - 2026-10-12
### Changed
- Replace the library `unidecode` (GPLv2+) with the library `anyascii`
  (ISC) to normalize name components when comparing them in non-strict
  mode.

## [1.0.0] - 2025-04-07
### Added
- Initial import
