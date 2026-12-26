# Laravel Swarm Pulse

[Laravel Pulse](https://laravel.com/docs/pulse) integration for
[Laravel Swarm](https://github.com/builtbyberry/laravel-swarm) — recorders and
dashboard cards for swarm runs, step durations, memory growth, and audit
outbox observability.

This package was extracted from `builtbyberry/laravel-swarm` core in v0.17.1
to keep the core package's dependency footprint small. If you were using
Pulse recorders or cards from `laravel-swarm` before v0.17.1, install this
package and update your imports — see
[UPGRADING.md](https://github.com/builtbyberry/laravel-swarm/blob/main/UPGRADING.md)
in core for the migration steps.

## Requirements

- PHP 8.4+
- `builtbyberry/laravel-swarm` ^0.26 through ^0.30 (core 0.30 requires `laravel/ai` ^1.3.0 and Laravel 13.46.0 or later)
- Livewire ^3.0 or ^4.1

## Installation

```bash
composer require builtbyberry/laravel-swarm-pulse
```

This pulls in `laravel/pulse` as a dependency. Then publish and migrate
Pulse, and run the swarm installer:

```bash
php artisan vendor:publish --provider="Laravel\Pulse\PulseServiceProvider"

php artisan migrate

php artisan swarm:install:pulse
```

`swarm:install:pulse` registers the `SwarmRuns`, `SwarmStepDurations`, and
`SwarmMemoryMetrics` recorders in `config/pulse.php` and injects the swarm
cards into `resources/views/vendor/pulse/dashboard.blade.php`. Both edits are
sentinel-fenced and safe to re-run; the original files are backed up to
`<file>.bak` before the first mutation.

Pick which cards to enable with `--cards` (default: all four):

```bash
php artisan swarm:install:pulse --no-interaction --cards=runs,steps
```

If Pulse is not installed, the command refuses with a copy-paste hint and
exits non-zero.

## Cards

| Card | Livewire tag | What it shows |
| --- | --- | --- |
| Swarm Runs | `<livewire:swarm.runs />` | Per-swarm totals, failures, failure rate, average run duration, topology mix |
| Swarm Steps | `<livewire:swarm.steps />` | Slowest average step durations by swarm + agent |
| Swarm Audit Outbox | `<livewire:swarm.audit-outbox />` | Live operational state of the audit outbox (pending, dead-letter, stale) |
| Swarm Memory | `<livewire:swarm.memory />` | Memory growth + snapshot size per scope |

See core's `docs/pulse.md` for the full aggregate-type reference, tuning
knobs, and troubleshooting guide — this package's behavior is unchanged from
the pre-extraction integration, only the namespace and package boundary moved.

## License

MIT.

## Compatibility checks

CI runs eleven dependency lanes on PHP 8.4 and 8.5, including Livewire 3 and 4. The `lowest` lane installs the unmodified package with the oldest dependencies Composer accepts, which is currently core v0.26.

By default, Composer no longer resolves to `laravel/ai` 0.11.2 and earlier, or 1.0.0 through
1.2.3, because of security advisories. The minimum lanes therefore
use AI 0.11.3 with core 0.26, and AI 1.3.0 with core 0.27 to 0.29. Core 0.25 and
earlier is not supported, because every AI release those versions accept is blocked. Applications
on those versions can stay on v0.4 of this package until they upgrade core.

The v0.26 adoption lanes exercise the recorders, dashboard cards, audit outbox, memory metrics, and installer against the pinned core candidate `e25842cab4291837dcce2ff6f4815e58feab9079`, with official Laravel AI v0.11.3 and current stable 0.11.x dependencies.

These adoption lanes use temporary Composer package metadata for the candidate; they are not proof that v0.26 is published or installable from released packages. The committed package manifest retains ordinary version constraints. Published ecosystem installability and the core post-main moving-dev gate remain separate follow-up checks.

The v0.1.8 compatibility work was validated against the frozen v0.27 core candidate
`48ad4ef690363ca40ba7d3bd50e63e7fbe76ba4b`, with official AI 1.0.0 minimum
and current stable 1.x dependencies on PHP 8.4 and 8.5. They run the same
recorders, aggregate, rendered-card and installer tests. The eight earlier
compatibility jobs remain, for twelve jobs at v0.1.8. Core v0.27 owns the
application upgrade and native conversation migration contract; follow its
upgrade guide when moving an application from an earlier core line.

The v0.2.0 compatibility work extends this to the frozen v0.28 core candidate
`269f749102f8d4c525c12e5486c3f57893d78d6b` (release/v0.28.0), again with official
AI 1.x minimum and current stable dependencies on PHP 8.4 and 8.5, running the same
recorders, aggregate, rendered-card and installer tests. The two native 0.28 lanes
add four jobs, for sixteen at v0.2.0, and the earlier twelve are unchanged. Core v0.28
adds native Laravel AI feature access through Swarm workflows; Pulse's aggregate
observability is unaffected and requires no integration-code change.

The v0.3.0 compatibility work extends this to the v0.29 core candidate
`4bb1dc38ea39ce1f78a56220e4693359613fe281` (release/v0.29.0), again with official
AI 1.x minimum and current stable dependencies on PHP 8.4 and 8.5, running the same
recorders, aggregate, rendered-card and installer tests. The two native 0.29 lanes
add four jobs, for twenty overall, and the earlier sixteen are unchanged. Core v0.29
raises its own Laravel minimum to 13.46.0; the 0.29 minimum lane must resolve exactly
that release and the current lane at least that release. Pulse reads the audit outbox status columns and core configuration
keys that v0.29 leaves unchanged, so it requires no integration-code change.

Pulse's integration remains aggregate observability of runs, steps, memory
and audit outbox. This additive dependency update introduces no token billing,
new schema or configuration setting. The frozen candidate jobs are historical
prepublication evidence; the production manifest keeps ordinary constraints,
and fresh Packagist-only installation remains a separate shipping gate.

The v0.4.0 compatibility work adds two lanes that install the published core v0.30.0 from
Packagist, with the lowest dependencies it accepts (`laravel/ai` 1.3.0, Laravel 13.46.0,
Livewire 3) and with the current ones.
