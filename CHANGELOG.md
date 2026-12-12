# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [6.0.0](https://github.com/orxfun/orx-concurrent-iter/compare/v5.0.0...v6.0.0) - 2026-11-30

### Fixed

- chunk puller doc revision ([#107](https://github.com/orxfun/orx-concurrent-iter/pull/107))

### Other

- Fix  prevent zero sized chunks ([#104](https://github.com/orxfun/orx-concurrent-iter/pull/104)) ([#106](https://github.com/orxfun/orx-concurrent-iter/pull/106))

## [5.0.0](https://github.com/orxfun/orx-concurrent-iter/compare/v4.3.1...v5.0.0) - 2026-09-10

### Added

- unsafe raw slice creators ([#100](https://github.com/orxfun/orx-concurrent-iter/pull/100))

## [4.3.1](https://github.com/orxfun/orx-concurrent-iter/compare/v4.3.0...v4.3.1) - 2026-09-09

### Fixed

- replace debug_assert with overflow-safe assert in AsRawSlice::ra… ([#98](https://github.com/orxfun/orx-concurrent-iter/pull/98))

## [4.3.0](https://github.com/orxfun/orx-concurrent-iter/compare/v4.2.0...v4.3.0) - 2026-08-30

### Added

- *(con-iter)* introduce is_source_serialized property ([#95](https://github.com/orxfun/orx-concurrent-iter/pull/95))

## [4.2.0](https://github.com/orxfun/orx-concurrent-iter/compare/v4.1.0...v4.2.0) - 2026-08-30

### Added

- *(con-iter-of-iter)* improve performance by avoiding pulls after c… ([#93](https://github.com/orxfun/orx-concurrent-iter/pull/93))

### Other

- Add release-plz configuration file ([#92](https://github.com/orxfun/orx-concurrent-iter/pull/92))
