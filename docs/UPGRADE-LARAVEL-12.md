# Laravel 11 → 12 Upgrade Guide (LaraLlama)

## Context

LaraLlama currently runs on **Laravel 11 / PHP 8.2** using the modern Laravel 11
skeleton (`bootstrap/app.php`, no `Http/Kernel.php`, `/up` health route already
wired). The goal is to move to a supported, current framework version and adopt
current Laravel idioms.

The latest release is **Laravel 13** (March 2026), but you cannot jump 11 → 13
directly, and 13 drags in a **Filament 3 → 4 major upgrade** (plus Tailwind 3 → 4
on the admin panel) and raises the PHP floor to **8.3**. This guide therefore
targets **Laravel 12 first** as the low-risk, incremental step, and documents 13
as a separate follow-up.

Laravel 12 itself has **almost zero core breaking changes** — the real work is
bumping the ~50 third-party packages and moving Inertia to v2. This codebase was
audited and is in good shape (see "Codebase audit" below).

---

## Stage 1 — Laravel 12 (this branch)

### 1. composer.json constraint changes (already applied on this branch)

| Package | Was | Now | Why |
|---|---|---|---|
| `laravel/framework` | `^11.0` | `^12.0` | Core upgrade |
| `inertiajs/inertia-laravel` | `^1.0` | `^2.0` | v1 does not support L12; v2 does |
| `laravel/pulse` | `^1.0@beta` | `^1.0` | Stable now; supports L12 |
| `laravel/reverb` | `@beta` | `^1.0` | Stable now; supports L12 |
| `nwidart/laravel-modules` | `^11.0` | `^12.0` | Version-matched to Laravel |
| `larastan/larastan` | `^2.9` | `^3.10` | v3 required for L12 (verified on Packagist) |
| `nunomaduro/collision` | `^8.0` | `^8.6` | L12 skeleton baseline; keeps `php artisan test` |
| `phpunit/phpunit` | `^10.5` | `^11.5.3` | L12 ships PHPUnit 11 |
| `flowframe/laravel-trend` | `^0.2.0` | `^0.5.0` | `^0.2.0` (a `0.x` caret) can't reach the L12-capable `0.4.0`/`0.5.0` |
| `openai-php/laravel` | `^0.8.1` | `^0.20.0` | 0.8.x caps at `laravel ^11`; v0.11.0 first added L12, v0.20.0 adds L13 |

> These are a **starting point**. `vendor/` is not installed in the CI/web
> container and composer plugins are disabled there, so the resolution below must
> be run and verified **locally**.

**Packages intentionally left as-is** — their caret ranges already permit
L12-compatible releases, so `composer update` will resolve them: `filament/filament`
(`^3.2`, v3 supports L12), `laravel/jetstream ^5.0`, `laravel/sanctum ^4.0`,
`laravel/horizon ^5.23`, `laravel/pennant ^1.7`, `laravel/socialite ^5.15`,
`laravel/tinker ^2.9`, all `spatie/*`, `tightenco/ziggy ^2.0`, `laravel/pint`,
`laravel/sail`, `spatie/laravel-ignition`, etc. If any of these block resolution,
bump to the next major and re-run.

### 2. Run the update locally

```bash
composer update --with-all-dependencies
```

If resolution fails, `composer why-not laravel/framework 12.62.0` prints the exact
blockers. Ignore the `"...replace spatie/once and thus cannot coexist"` line — it is
Composer noise (framework + illuminate both `replace spatie/once`), never the real cause.

**Dependency resolution was analysed against Packagist (July 2026).** All community
packages resolve to an L12-capable version within their existing caret constraint —
verified: `spatie/laravel-sluggable` → 3.8.1, `owenvoke/blade-fontawesome` → 2.9.1,
`saade/filament-fullcalendar` → 3.2.4 (stays Filament 3), `malzariey/filament-daterangepicker-filter`
→ 3.4.3 (stays Filament 3), plus `maatwebsite/excel`, `opcodesio/log-viewer`,
`webklex/laravel-imap` (`>=6.0.0`, open-ended), `vedmant/laravel-feed-reader`
(`>=5.5.0`, open-ended). No edits needed for those.

#### Known hard blockers (must be handled)

1. **`flowframe/laravel-trend`** — `^0.2.0` cannot reach the L12-capable `0.4.0`/`0.5.0`
   (caret on a `0.x` version locks to that minor). **Fixed on this branch → `^0.5.0`.**
2. **`sundance-solutions/larachain-token-count` (dev-main)** — first-party package,
   its `composer.json` requires `illuminate/contracts: ^10.0|^11.0` (no `^12`), which
   hard-caps `laravel/framework` at v11. **Fix at the source**: in that repo change it to
   `"illuminate/contracts": "^10.0|^11.0|^12.0|^13.0"` and push to `main` (this app pins
   `dev-main`, so `composer update` picks it up on the next run — no tag required).
3. **`openai-php/laravel`** — `^0.8.1` caps at `laravel ^11`; v0.11.0 first added L12,
   v0.20.0 adds L13. **Fixed on this branch → `^0.20.0`.** This is the only bump that also
   moves the underlying `openai-php/client` API, but the app uses only the stable core
   (`OpenAI::chat()->create()`, `embeddings()->create()`, `images()->create()`, `factory()`,
   `OpenAI::fake()`), unchanged across this range. Confirm with the LLM driver's OpenAI tests:
   `sail artisan test --filter=OpenAiClientTest`.

### 3. Inertia v2 (coupled frontend change — REQUIRED)

`inertia-laravel` v2's server side is backward-compatible, but the **frontend
adapter must move to v2 as well**:

```bash
# package.json
npm install @inertiajs/vue3@^2.0
npm run build
```

Server-side Inertia usage (`app/Http/Middleware/HandleInertiaRequests.php`,
`Inertia::render(...)` calls) requires no changes. v2 only *adds* features
(deferred props, polling, prefetching); nothing existing breaks. Smoke-test a few
Inertia pages after building.

### 4. PHPUnit 11

`phpunit.xml` already uses the modern schema. After updating, if PHPUnit prints
schema deprecation warnings, run:

```bash
./vendor/bin/phpunit --migrate-configuration
```

PHPUnit 11 deprecates doc-block annotations (`/** @test */`, `@dataProvider` in
comments) in favor of attributes (`#[Test]`, `#[DataProvider]`). Existing
annotations still run in 11 (removed in 12) — migrate opportunistically, not as a
blocker.

### 5. Carbon 3 (shipped with L12) — audited SAFE

Carbon 3's main traps are (a) `diffIn*()` now returning floats and (b) `addX()`
rejecting string arguments. Audit results for this codebase:

- **`diffIn*` usage: none.**
- **`addX`/`subX` call sites: 5, all with integer literals** — safe:
  - `app/Filament/Widgets/StatsOverview.php` — `subDays(7)`
  - `app/Http/Controllers/SendMagicTrait.php` — `addMinutes(30)`
  - `app/Domains/Projects/DailyReportService.php` — `addDays(7)`
  - `app/Domains/Recurring/HalfHour.php` — `subMinutes(30)`
  - `app/Models/LoginToken.php` — `addMinutes(30)`

No changes required. Re-audit only if you add date math driven by `.env` values
(env values are strings — cast with `(int)` before passing to `addX`).

### 6. Verify

```bash
composer update --with-all-dependencies
npm install && npm run build
php artisan config:clear && php artisan migrate --graceful
vendor/bin/pint --test          # style
vendor/bin/phpstan analyse       # larastan 3
php artisan test                 # 172 test files
```

CI: `.github/workflows/ci-cd.yml` will exercise the same on push. Get it green
before merging.

---

## Codebase audit (already-modern, low risk)

- ✅ **Skeleton**: already Laravel 11 style (`bootstrap/app.php`,
  `bootstrap/providers.php`, `/up` health route). No structural migration needed.
- ✅ **Carbon 3**: safe (see §5).
- ✅ **PHP**: floor stays `^8.2` for L12 (raise to `^8.3` only for L13).
- ⚠️ **Inertia**: the one required coupled change (§3).

---

## Stage 2 — Laravel 13 (separate follow-up, do NOT bundle with Stage 1)

Only after Stage 1 is merged and stable:

1. **PHP floor → 8.3** (`"php": "^8.3"`); confirm the deploy/runtime image is 8.3+.
2. **`laravel/framework` → `^13.0`.**
3. **Filament 3 → 4** (the big one): `filament/filament ^4.0`. Forces Tailwind
   **3 → 4** on the admin panel, plugin re-checks (`saade/filament-fullcalendar`,
   `malzariey/filament-daterangepicker-filter`), and a Filament-side upgrade script.
   Budget this as its own PR — see Filament's v3→v4 upgrade guide.
4. **`nwidart/laravel-modules` → `^13.0`**, **`larastan/larastan`** already spans 13.
5. Re-run the full §6 verification.

Laravel 13 core is "zero breaking changes," so the effort is concentrated almost
entirely in **Filament 4 + Tailwind 4**, not the framework.

---

## Optional pattern modernizations (nice-to-have, separate PRs)

Keep these out of the upgrade PR to keep the diff reviewable:

- **`casts()` method**: 16 models still use the `protected $casts` property
  (`app/Models/*.php`). Laravel 11+ prefers a `protected function casts(): array`
  method (enables casting to enums/objects with constructor args). Functionally
  equivalent; migrate model-by-model.
- **First-class callable syntax** and readonly DTOs where `spatie/laravel-data`
  objects are constructed.
- **Pint ruleset refresh** to the current Laravel preset after the framework bump.
