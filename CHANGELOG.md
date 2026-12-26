# Changelog

## v0.5.0 - 2026-12-25

Requires Laravel Swarm v0.26 or later.

### Removed

- Drop support for Laravel Swarm 0.22 to 0.25. Every `laravel/ai` release those versions accept is blocked by a security advisory, so Composer no longer resolves a new install of them by default. Laravel Swarm 0.26 to 0.30 is still supported. Applications on an older version can stay on v0.4 of this package until they upgrade core.

### Changed

- By default, Composer no longer resolves to `laravel/ai` 0.11.2 and earlier, or 1.0.0 through 1.2.3, because of security advisories. The compatibility lanes now use the lowest releases it still resolves to: `laravel/ai` 0.11.3 with core 0.26, and 1.3.0 with core 0.27 to 0.29.
- The `published-0.25` lane is removed, and the `lowest` lane now resolves core 0.26.

No runtime, schema or configuration change in this package.

## v0.4.0 - 2026-12-25

Compatibility with Laravel Swarm v0.30.0.

### Added

- Allow Laravel Swarm `^0.30`, keeping the existing `^0.22`–`^0.29` ranges. Core 0.30 requires `laravel/ai` `^1.3.0` and Laravel 13.46.0 or later.
- Test against the published core v0.30.0 on PHP 8.4 and 8.5, with the lowest and the current dependencies it accepts (`published-0.30-minimum` and `published-0.30-current`). The dependency guard rejects core v0.29, `laravel/ai` below 1.3.0 and Laravel below 13.46.0 on these lanes.

No runtime, schema or configuration change in this package.

## v0.3.0 - 2026-12-11

Compatibility with Laravel Swarm v0.29.0.

### Added

- Add Laravel Swarm `^0.29` compatibility with official Laravel AI 1.x, retaining the existing `^0.22`–`^0.28` ranges.

### Changed

- Verify the actual recorders, aggregates, cards and installer on PHP 8.4/8.5 against the v0.29 core candidate (`4bb1dc3`) with native AI minimum/current dependencies, adding two `native1-029` lanes (four jobs). Preserve earlier compatibility lanes and reject stale or mismatched candidate provenance, including a discriminating control that rejects a v0.28 core on the v0.29 lane. Core v0.29 requires Laravel 13.46.0 or later; the evidence guard requires exactly 13.46.0 on the 0.29 minimum lane and at least 13.46.0 on the current lane. No runtime, schema or configuration change.

## v0.2.0 - 2026-10-06

Compatibility with Laravel Swarm v0.28.0 (native Laravel AI feature access).

### Added

- Add Laravel Swarm `^0.28` compatibility with official Laravel AI 1.x, retaining the existing `^0.22`–`^0.27` ranges.

### Changed

- Verify the actual recorders, aggregates, cards and installer on PHP 8.4/8.5 against the frozen v0.28 core candidate (`269f749`) with native AI minimum/current dependencies, adding two `native1-028` lanes (four jobs). Preserve earlier compatibility lanes and reject stale or mismatched candidate provenance, including a discriminating control that rejects a v0.27 core on the v0.28 lane. No runtime, schema or configuration change.

## v0.1.8 - 2026-09-24

Compatibility with Laravel Swarm v0.27.0 and Laravel AI 1.0.

### Added

- Add Laravel Swarm `^0.27` compatibility with official Laravel AI 1.x, retaining the existing `^0.22`–`^0.26` ranges.

### Changed

- Verify the actual recorders, aggregates, cards and installer on PHP 8.4/8.5 with pinned core 0.27 and native AI minimum/current dependencies. Preserve earlier compatibility lanes and reject stale or mismatched candidate provenance. No runtime, schema or configuration change.

All notable changes to `builtbyberry/laravel-swarm-pulse` are documented here.

## v0.1.7 - 2026-09-21

- Register the Pulse service provider in the development Testbench configuration so Larastan can discover the package views during analysis.

- Allow Laravel Swarm `^0.26` alongside the existing `^0.22`–`^0.25` ranges without changing PHP, Laravel, Pulse, or Livewire requirements.
- Preserve lowest-dependency and published v0.25.0 CI coverage; add pinned v0.26 candidate checks with official Laravel AI v0.11.2 and current stable 0.11.x dependencies. Candidate checks do not establish published-package installability.

## v0.1.6 - 2026-09-03

### Changed

- Widens the Livewire compatibility range from `^3.0` to `^3.0 || ^4.1`.
  Laravel 13 applications can therefore install this package alongside
  Filament 5.7, which requires Livewire 4.1. The Pulse cards use APIs shared by
  both supported Livewire majors; CI runs the complete suite on PHP 8.4 and
  8.5 against Livewire 4 in the stable-latest lanes and Livewire 3 in the
  lowest-dependency lanes.
- Removes the temporary pre-tag Composer VCS bootstrap now that Laravel Swarm
  v0.25.0 is published. Stable-latest CI resolves the Packagist release and
  verifies its exact source commit.

## v0.1.5 - 2026-09-03

### Changed

- Supports PHP `^8.4` and extends the verified Laravel Swarm range through
  `^0.25`, retaining the v0.1.4 floor of `^0.22`.
- CI covers PHP 8.4 and 8.5 against latest and lowest dependency sets. The
  recorders, cards, and installer behavior are unchanged.

## v0.1.4 - 2026-07-21

### Fixed

- Widened the `builtbyberry/laravel-swarm` constraint to `^0.22 || ^0.23` so the
  package installs alongside core v0.23.0 ("Compatibility and Correctness"). The
  previous `^0.17 || … || ^0.22` capped at 0.22 and blocked any application on
  current core. The supported floor is now 0.22: an application still on core
  0.17–0.21 keeps resolving to v0.1.3 (Composer picks the highest release
  satisfying both constraints), so nothing regresses — it simply does not
  receive this release.
- No behavioural change. v0.23 adds no public API, and its one breaking change
  (custom `MemoryPropagationPolicy` re-typing its `present()` agent parameter)
  is not a surface this package touches. The full suite (23 tests, 123
  assertions) passes against core v0.23.0.

## v0.1.3 - 2026-07-19

### Fixed

- Widened the `builtbyberry/laravel-swarm` constraint to `^0.17 || ^0.18 ||
  ^0.19 || ^0.20 || ^0.21 || ^0.22`. The package was pinned to `^0.17`, so it
  could not be installed alongside core releases 0.18 through 0.22 —
  `composer require builtbyberry/laravel-swarm-pulse` failed outright for
  anyone on a current core, including the install command published in the
  documentation.
- No behavioural change. Every core symbol this package uses is unchanged, and
  the full suite (23 tests, 123 assertions) passes against core v0.22.0.

## v0.1.2 - 2026-07-06

### Fixed

- Corrected the documented extraction version from v0.17.0 to v0.17.1 in the
  README and this changelog. v0.17.0 was a mistagged no-op release; the Pulse
  extraction actually shipped in `builtbyberry/laravel-swarm` v0.17.1.
- Removed the redundant `composer require laravel/pulse` step from the README
  install instructions — `laravel/pulse` is a hard dependency in
  `composer.json`, so it is installed transitively with this package.

## v0.1.1 - 2026-07-06

### Fixed

- Added `phpunit.xml` and `phpstan.neon` so CI can run the test suite and
  static analysis.

## v0.1.0 - 2026-07-05

### Added

- Initial release. Extracted from `builtbyberry/laravel-swarm` core v0.17.1:
  the `SwarmRuns`, `SwarmStepDurations`, and `SwarmMemoryMetrics` Pulse
  recorders, the `swarm.runs` / `swarm.steps` / `swarm.audit-outbox` /
  `swarm.memory` dashboard cards, and the `swarm:install:pulse` Artisan
  command. Namespace changed from `BuiltByBerry\LaravelSwarm\Pulse\*` to
  `BuiltByBerry\LaravelSwarmPulse\*`.
