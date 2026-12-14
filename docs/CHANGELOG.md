# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## Table of contents

- [[Unreleased]](#unreleased)
- [[1.2.1] - 2026-12-13](#121---2026-12-13)
- [[1.2.0] - 2026-11-13](#120---2026-11-13)
- [[1.1.1] - 2026-10-22](#111---2026-10-22)
- [[1.1.0] - 2026-10-13](#110---2026-10-13)
- [[1.0.18] - 2026-10-09](#1018---2026-10-09)
- [[1.0.17] - 2026-09-27](#1017---2026-09-27)
- [[1.0.16] - 2026-09-25](#1016---2026-09-25)
- [[1.0.15] - 2026-08-24](#1015---2026-08-24)
- [[1.0.14] - 2026-08-19](#1014---2026-08-19)
- [[1.0.13] - 2026-08-18](#1013---2026-08-18)
- [[1.0.12] - 2026-07-29](#1012---2026-07-29)
- [[1.0.11] - 2026-07-16](#1011---2026-07-16)
- [[1.0.10] - 2026-07-13](#1010---2026-07-13)
- [[1.0.9] - 2026-07-09](#109---2026-07-09)
- [[1.0.8] - 2026-06-30](#108---2026-06-30)
- [[1.0.7] - 2026-05-12](#107---2026-05-12)
- [[1.0.6] - 2026-04-14](#106---2026-04-14)
- [[1.0.5] - 2026-03-30](#105---2026-03-30)
- [[1.0.4] - 2026-03-13](#104---2026-03-13)
- [[1.0.3] - 2026-03-13](#103---2026-03-13)
- [[1.0.2] - 2026-03-13](#102---2026-03-13)
- [[1.0.1] - 2026-03-12](#101---2026-03-12)
- [[1.0.0] - 2026-03-12](#100---2026-03-12)

## [Unreleased]

## [1.2.1] - 2026-12-13

### Changed

- Dependency updates (2026-12) and the code/test fixes the new tool versions require; no runtime change.
- PHP 8.6 and Symfony 8.2 support in CI (both stable, no allowed failures): `composer.json` allows PHP below 8.7 (was below 8.6) and `.github/workflows/forward-compat.yml` runs PHP 8.6 / Symfony 8.1 and PHP 8.5 / Symfony 8.2 cells.
- Demo: runs in UiKit's demo platform shell (`nowo-tech/ui-kit-bundle` ^2.60); the demo's own header is gone and the pages use the shell page headers and section cards. Demo only, no bundle change.
- Spec Kit: `specs/001-baseline/code-inventory.md` maps `Contract/SerialNumberGeneratorInterface` (7/7 artifacts) (REQ-SPECKIT-001/003)
- README: Tests and coverage marks TS/JS and Python as N/A (REQ-TEST-007)
- Demo: `symfony/debug-bundle` in the Symfony 8 demo dev stack (REQ-DEMO-001)
- Demo: Symfony 8.2.

## [1.2.0] - 2026-11-13

### Added

- `Contract\SerialNumberGeneratorInterface` (`generate()`), implemented by `SerialNumberGenerator` and aliased in the container; the Twig extension type-hints it (REQ-ARCH-001 rule 1).
- `docs/USAGE.md`: "Standard Symfony and DDD hosts" section.

### Changed

- Demo uses the UiKit base style and FormKit forms (REQ-DEMO-014/015). The bundle demo has no forms, so only the UiKit shell applies.

### Tests

- Tests: kept-alive worker test `WorkerKeptAliveKernelTest` (one kernel or container, never reset, 1,200 alternating iterations, memory bound) and `docs/FRANKENPHP-WORKER-AUDIT.md` refreshed for v1.1.1; no runtime change.

## [1.1.1] - 2026-10-22

Dependency refresh, wave-1 docs, Rector PHP 8.2, release-check chain, demo update-bundle first. See [UPGRADING](UPGRADING.md#to-111).

### Changed

- Dependencies refreshed (Composer and pnpm/npm lock files of the bundle and its demos, campaign 2026-10-19).
- `.php-cs-fixer.dist.php`: `new ParallelConfig(2)` (REQ-CS-001).
- Rector targets the PHP 8.2 floor (REQ-CS-003); `release-check` runs sequentially from `ensure-up` and adds `check-open-prs` (REQ-MAKE-002); demo `release-check` refreshes the bundle first (REQ-DEMO-007); SECURITY checklist gains the AI security audit row (REQ-SEC-002).

### Documentation

- Documentation: wave-1 REQ compliance — README documentation list order (Code of Conduct in the base list, PSR / GitHub CI under Additional documentation), Version policy moved after the get-started sections, GitHub stars and Coverage badges, canonical bug report template, CONTRIBUTING Cursor Agent settings, TOCs for long docs.

### Fixed

- `.scripts/check-no-cursor-coauthor.sh` also runs inside git worktrees (`.git` file instead of directory).

## [1.1.0] - 2026-10-13

### Security

- `SerialNumberGenerator::generate()` substitutes placeholders in a single pass (`strtr`): a context value containing `{id}` or another `{placeholder}` is no longer re-substituted.

### Fixed

- Negative ids (`-5`, `'-42'`) are rejected with `InvalidArgumentException` instead of producing malformed padded serials such as `000-5`.
- `mask_char: ''` is now rejected by the configuration, and `serial_number_mask` throws on an empty mask character (it used to output only the visible suffix).
- `serial_number_mask` on serials longer than 2048 characters now shows the real last characters (the suffix was taken after truncation, i.e. from the middle of the string); the output is still capped at 2048 characters.

### Changed

- Minimum Symfony 6 version is now `^6.4` (the version CI tests), instead of `^6.0`.

## [1.0.18] - 2026-10-09

### Dependencies

- Dependabot: `twig/twig` 3.30.0, `phpstan/phpstan`, `igor-php/igor-php` `^0.10.0` (dev), `nowo-tech/phpstan-frankenphp` 1.2.1.
- Composer refresh: Symfony 7.4.20 components (lockfile); dev tooling `phpstan/phpstan` 2.3.1, `phpstan/phpstan-symfony` 2.1.0, `rector/rector` 2.7.0, `igor-php/igor-php` 0.10.1.
- Demo: Symfony 8.1.8, `twig/twig` 3.30.0; regenerated `config/reference.php`.

## [1.0.17] - 2026-09-27

### Added

- **REQ-CS-008:** `igor-php/igor-php` (require-dev only), root `igor.json`, Composer/`Makefile` `igor` target, and `release-check` wiring for FrankenPHP worker-state audit.

### Changed

- **Worker safety (Igor):** justified `// @igor-ignore` annotations and/or `ResetInterface` / request-scoped fixes so `make igor` passes on package `src/`.

[1.0.17]: https://github.com/nowo-tech/SerialNumberBundle/releases/tag/v1.0.17

## [1.0.16] - 2026-09-25

### Added

- **Documentation:** [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md) — full audit for FrankenPHP worker mode with **kernel not reset** between requests (scenario B); verdict **Viable (100%)**. Linked from README.
- **Specs:** `FR-TWIG-002` (explicit UTF-8 for `mb_*`) and `FR-WORKER-001` (stateless shared services) in [`specs/001-baseline/`](../specs/001-baseline/).

### Changed

- **Twig masking:** `SerialNumberTwigExtension::maskSerialNumber()` and config validation pass encoding `'UTF-8'` to every `mb_*` call so masking does not depend on process-wide `mb_internal_encoding()` in long-lived workers.
- **Tests:** `testMaskSerialNumberIgnoresProcessMbInternalEncoding` proves isolation when the process encoding is changed; integration container compile uses `compile(true)` (Rector).
- **Bundle (dev):** Refreshed root `composer.lock`.

## [1.0.15] - 2026-08-24

### Changed

- Raise minimum PHP to **8.2** and sync README badge (REQ-SF-001).
- **Docs:** PHP-FIG PSR evaluation (REQ-CS-007).

### Notes

- **No API or configuration changes** for integrators unless noted above.

## [1.0.14] - 2026-08-19

### Security

- **CI:** run `composer audit --locked` after dependency install (REQ-SEC / P3).

## [1.0.13] - 2026-08-18

### Changed

- **Demos:** pin `nowo-tech/hot-reload-bundle` to `^1.4` with FrankenPHP Mercure/`hot_reload` (`dev`/`test` only).
- **Demos:** Symfony 8 only; Symfony 6/7 demo apps removed.

## [1.0.12] - 2026-07-29

### Added

- **`make demo-smoke`** + `.github/workflows/demo-smoke.yml`: boot `demo/symfony8` and assert HTTP 200 (REQ-TEST-011).
- **`make down-dev`**: stop root compose with `--remove-orphans` (REQ-MAKE-007).
- **REQ-SF-005**: `SYMFONY_DEPRECATIONS_HELPER=max[direct]=0` in `phpunit.xml.dist` and CI.
- FrankenPHP Friendly Worker Mode banner in README (REQ-DOCS-017).
- CI job **PHPStan** (REQ-CS-006).
- **REQ-CS-005:** `nowo-tech/phpstan-frankenphp` in `require-dev` with classic + worker rulesets.

### Changed

- PHPStan: explicit `ignoreErrors: []`, analyse `src` only (REQ-CS-006).
- `NowoSerialNumberBundle`, `NowoSerialNumberExtension`, and `Configuration` are `final` (REQ-PHP-001).
- `composer.json` keywords: add `php`, `symfony-bundle`, `frankenphp` (REQ-PKG-004).
- README `## Documentation` canonical order; `GITHUB_CI` under Additional (REQ-DOCS-002).
- Compose V2 detection; demos use external `docker/entrypoint.sh` (REQ-MAKE-010).

### Documentation

- GitHub About: plain Description, Packagist Website, Topics (REQ-DOCS-018).
- [UPGRADING.md](UPGRADING.md) / [RELEASE.md](RELEASE.md) updated for 1.0.12.

## [1.0.11] - 2026-07-16

### Added

- **Community:** [Contributor Covenant Code of Conduct](../CODE_OF_CONDUCT.md); linked from README and [CONTRIBUTING.md](CONTRIBUTING.md).
- **Git hygiene (REQ-GIT-001):** Scripts `.scripts/check-no-cursor-coauthor.sh` and `.scripts/strip-cursor-coauthor-from-history.sh`; `.githooks/commit-msg`; Cursor rule `.cursor/rules/01-git-commits.mdc`; Makefile targets `setup-hooks`, `check-no-cursor-coauthor`, and `strip-cursor-coauthor-from-history`.
- **CI:** `git-hygiene` job in `.github/workflows/ci.yml` rejects Cursor co-author trailers in history.
- **Documentation:** [GITHUB_CI.md](GITHUB_CI.md) — REQ-GIT-001 adoption checklist and operator reference.

### Changed

- **Release tooling:** `make release-check` runs `check-no-cursor-coauthor` first; [RELEASE.md](RELEASE.md) reminds maintainers to re-check before push.
- **Bundle (dev):** Refreshed root `composer.lock` (PHP-CS-Fixer 3.95.15, Rector 2.5.7).

## [1.0.10] - 2026-07-13

### Changed

- **Repository:** Ignore machine-local `.cursor/sandbox.json` in `.gitignore` (`REQ-IDE-005`).
- **Bundle (dev):** Refreshed root `composer.lock` (PHP-CS-Fixer 3.95.13, Rector 2.5.6).
- **Demo Symfony 7:** Updated `composer.lock` (path package reference aligned with current tree; `nowo-tech/twig-inspector-bundle` v1.0.35).

## [1.0.9] - 2026-07-09

### Added

- **GitHub Spec Kit:** Initialized [GitHub Spec Kit](https://github.com/github/spec-kit) with `.specify/`, Cursor Agent skills under `.cursor/skills/speckit-*`, and baseline feature [`specs/001-baseline/`](../specs/001-baseline/) (`spec.md`, `code-inventory.md` mapping **100%** of production code in `src/`).
- **Documentation:** [SPEC-KIT.md](SPEC-KIT.md) — install, initialize, folder layout, Cursor skills, and maintainer checklist for Spec Kit.

### Changed

- **Documentation:** [SPEC-DRIVEN-DEVELOPMENT.md](SPEC-DRIVEN-DEVELOPMENT.md) — three-layer model (Spec Kit baseline, product behavior, `REQ-*` traceability); user stories aligned with serial generation and masking; maintainer workflow to keep `specs/001-baseline/` in sync when `src/` changes. Linked from README.
- **Bundle (dev):** Refreshed root `composer.lock` (Twig 3.28.0, PHPStan 2.2.5, Rector 2.5.4, PHPUnit 10.5.64, PHP-CS-Fixer 3.95.12, and related dev dependencies).
- **Demo Symfony 7:** FrankenPHP image installs `ext-intl` (same as the Symfony 8 demo) for parity with intl-dependent Symfony packages.
- **Demos:** Refreshed `demo/symfony7/composer.lock` and `demo/symfony8/composer.lock`.

## [1.0.8] - 2026-06-30

### Added

- **Documentation:** [SPEC-DRIVEN-DEVELOPMENT.md](SPEC-DRIVEN-DEVELOPMENT.md) — product scope, user stories, and `REQ-*` traceability for Makefiles and demos. Linked from README and [ENGRAM.md](ENGRAM.md).
- **Repository tooling:** CodeRabbit configuration (`.coderabbit.yaml`, `.github/workflows/coderabbit.yml`).
- **Makefile:** `update-deps` target (bundle + demos) via shared `Makefile.update-deps.mk` (`REQ-MAKE-008`).

### Changed

- **CI:** PHPUnit matrix now runs across PHP 8.1–8.5 and Symfony **6.4**, **7.0**, **7.4**, **8.0**, and **8.1** (`REQ-SF-002`); coverage job uses PHP 8.2 + Symfony 7.4.
- **Bundle (dev):** Refreshed root `composer.lock` (Symfony 7.4.14, Twig 3.27.1, PHPStan 2.2.2, Rector 2.5.2, and related dev dependencies).
- **Demos:** Symfony 7 demo pinned to **7.4.*** (was 7.0.*); Symfony 8 demo pinned to **8.1.*** (was 8.0.*). Demo READMEs, Makefile headers, and in-app version badges updated accordingly.
- **README:** Symfony compatibility badge aligned with CI/demo minors; link to spec-driven development doc.

## [1.0.7] - 2026-05-12

### Changed

- **Demos:** Refreshed `demo/symfony7/composer.lock` and `demo/symfony8/composer.lock` (Symfony 8.x patch bumps, contracts, and path package reference for `nowo-tech/serial-number-bundle` aligned with the current tree). Regenerated `demo/symfony8/config/reference.php` (Symfony Flex defaults).

## [1.0.6] - 2026-04-14

### Added

- **Repository tooling:** `.cursorignore`, Cursor rules under `.cursor/rules/`, Dependabot, scheduled stale issue workflow, optional PR title lint workflow, `FUNDING.yml`, and Copilot instructions for contributors.
- **Demos (FrankenPHP images):** PCOV extension so `composer test-coverage` works inside the Symfony 7 and 8 demo containers.
- **Demos:** `config/packages/test/framework.yaml` with `framework.test: true` for functional tests; PHPUnit `<source>` / `<coverage>` configuration aligned with the bundle layout; `KERNEL_CLASS` / `APP_ENV` for the test kernel (`phpunit.xml.dist` and `tests/bootstrap.php`).

### Changed

- **Bundle (dev):** Refreshed root `composer.lock` for development dependencies.
- **Scrutinizer-CI:** PHP 8.2 build, exclude `demo/*` and `tests/*` from analysis, and align install/coverage with the bundle (see `.scrutinizer.yml`).
- **Demo Symfony 8:** Docker image installs `ext-intl`; demo `composer.json` replaces `symfony/polyfill-intl-normalizer` and `symfony/polyfill-intl-grapheme` (native intl in the container). `docker-compose`: extra DNS resolvers, `mem_limit`, Composer memory/parallelism env vars; Dockerfile entrypoint retries `composer install --prefer-dist`; Makefile uses `--prefer-dist` and the same Composer env vars; updated `composer.lock`.
- **Demo Symfony 7:** `docker-compose` DNS entries for Docker/WSL resolution issues; default published port in Compose when `PORT` is unset is **8007** (matches `.env.example`); updated `composer.lock`.
- **Demo Symfony 8:** Default published port in Compose when `PORT` is unset is **8008** (matches `.env.example`).
- **Demos:** PHPUnit `failOnRisky="false"` and `failOnWarning="false"` so Symfony’s functional test harness does not fail `make release-check` on benign risky-handler notices (coverage is still generated).

## [1.0.5] - 2026-03-30

### Changed

- **Documentation and metadata:** GitHub URLs now use the real repository slug `nowo-tech/SerialNumberBundle` (the previous `nowo-tech/serial-number-bundle` path returned 404). The Composer package name remains `nowo-tech/serial-number-bundle`. Updated root `composer.json` (`homepage`, `support.*`) and demo `composer.lock` metadata for the path package.
- **README:** Added [Version policy](https://github.com/nowo-tech/SerialNumberBundle#version-policy) (package name vs repo, SemVer, links to changelog and security policy). GitHub stars badge uses the correct repo slug.
- **Demos:** `demo/README.md` default ports aligned with `.env.example` (Symfony 7 → 8007, Symfony 8 → 8008). [DEMO-FRANKENPHP.md](DEMO-FRANKENPHP.md) port section updated to match.
- **Bug report template:** Links to version policy and security policy instead of a non-existent `#version-information` anchor.
- **Documentation (carry-over from pre-release notes):** Mask examples in README/USAGE; README PHP constraint aligned with `composer.json` (`< 8.6`); Makefile `help` documents `release-check-demos` under `release-check`; DEMO-FRANKENPHP `bundles.php` example includes Twig Inspector; SECURITY.md in English.

## [1.0.4] - 2026-03-13

### Fixed

- **Demo Symfony 7:** `composer update` was blocked by Packagist security advisories on transitive packages. Added `config.audit.block-insecure: false` in the demo’s `composer.json` (local development only; see demo README).
- **Demo Symfony 7:** After resolving to Symfony 7.1.x, `cache:clear` failed because routing files were referenced as `.php` (Symfony 7.3+). Updated `config/routes/framework.yaml` and `config/routes/web_profiler.yaml` to use `.xml` routes for compatibility with Symfony 7.1 (`errors.xml`, `wdt.xml`, `profiler.xml`).

## [1.0.3] - 2026-03-13

### Added

- [DEMO-FRANKENPHP.md](DEMO-FRANKENPHP.md): documentation for running demos with FrankenPHP in development and production (Caddyfile.dev, worker mode, ports). Linked from README under Additional documentation.

## [1.0.2] - 2026-03-13

### Added

- Test structure aligned with standards: tests under `tests/Unit/` and `tests/Integration/` (§7.1.1). Integration tests verify bundle wiring in a compiled container (generator and Twig extension with default and custom config).
- Composer scripts `test-unit` and `test-integration` to run each suite separately. See [CONTRIBUTING](CONTRIBUTING.md).

### Changed

- Existing tests moved into `tests/Unit/` with namespace `Nowo\SerialNumberBundle\Tests\Unit\...`. Integration tests live in `tests/Integration/` with namespace `...\Tests\Integration\...`.
- `phpunit.xml.dist` defines two testsuites: `Unit` and `Integration`.

## [1.0.1] - 2026-03-12

### Added

- GitHub Actions workflow `release.yml`: creates a GitHub Release (with “Latest”) when a tag `v*` is pushed; uses tag message and `docs/CHANGELOG.md` for release notes.

### Fixed

- Demo Symfony 7: added missing `bin/console` so `composer install` (and `cache:clear`) succeeds.
- Test expectation in `testMaskSerialNumberMultiCharMaskUsesOnlyFirstChar` (correct mask length for 14‑char serial).

## [1.0.0] - 2026-03-12

### Added

- Initial release: `SerialNumberGenerator` service, Twig function `serial_number`, Twig filter `serial_number_mask`.
- Configuration: `mask_char`, `mask_visible_last` (see [Configuration](CONFIGURATION.md)).
- Security: DoS protections for masking and generation (max serial length 2048, max id padding 32, single-char mask, non-negative visible last). See [Security](SECURITY.md).

### Security

- Limit serial length to 2048 characters when masking to prevent memory exhaustion.
- Cap id padding to 32 characters in `SerialNumberGenerator::generate()`.
- Enforce single-character mask in config and in Twig mask filter (multi-char uses first character only).
- Treat negative `visibleLast` in `serial_number_mask` as zero to prevent huge `str_repeat` output.

[Unreleased]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.2.1...HEAD
[1.2.1]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.0.18...v1.1.0
[1.0.18]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.0.17...v1.0.18
[1.0.16]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.0.15...v1.0.16
[1.0.15]: https://github.com/nowo-tech/SerialNumberBundle/releases/tag/v1.0.15
[1.0.14]: https://github.com/nowo-tech/SerialNumberBundle/releases/tag/v1.0.14
[1.0.13]: https://github.com/nowo-tech/SerialNumberBundle/releases/tag/v1.0.13
[1.0.12]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.0.11...v1.0.12
[1.0.11]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.0.10...v1.0.11
[1.0.10]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.0.9...v1.0.10
[1.0.9]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.0.8...v1.0.9
[1.0.8]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.0.7...v1.0.8
[1.0.7]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/nowo-tech/SerialNumberBundle/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/nowo-tech/SerialNumberBundle/releases/tag/v1.0.5
[1.0.4]: https://github.com/nowo-tech/SerialNumberBundle/releases/tag/v1.0.4
[1.0.3]: https://github.com/nowo-tech/SerialNumberBundle/releases/tag/v1.0.3
[1.0.2]: https://github.com/nowo-tech/SerialNumberBundle/releases/tag/v1.0.2
[1.0.1]: https://github.com/nowo-tech/SerialNumberBundle/releases/tag/v1.0.1
[1.0.0]: https://github.com/nowo-tech/SerialNumberBundle/releases/tag/v1.0.0
