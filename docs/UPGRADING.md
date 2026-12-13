# Upgrading

## Table of contents

- [Unreleased](#unreleased)
- [To 2.4.2](#to-242)
- [To 2.4.1](#to-241)
- [To 2.4.0](#to-240)
- [To 2.4.0](#to-240-1)
- [To 2.3.2](#to-232)
- [To 2.3.1](#to-231)
- [To 2.3.0](#to-230)
- [To 2.2.1](#to-221)
- [To 2.2.0](#to-220)
- [To 2.1.0](#to-210)
- [To 2.0.14](#to-2014)
- [To 2.0.13](#to-2013)
- [To 2.0.12](#to-2012)
- [To 2.0.11](#to-2011)
- [To 2.0.10](#to-2010)
  - [Notable behavior change](#notable-behavior-change)
  - [Breaking changes](#breaking-changes)
- [To 2.0.8](#to-208)
- [To 2.0.7](#to-207)
- [To 2.0.6](#to-206)
  - [Notable behavior change](#notable-behavior-change-1)
  - [Breaking changes](#breaking-changes-1)
- [To 2.0.5](#to-205)
  - [Notable behavior change](#notable-behavior-change-2)
  - [Breaking changes](#breaking-changes-2)
- [To 2.0.4](#to-204)
  - [Notable behavior change](#notable-behavior-change-3)
  - [Breaking changes](#breaking-changes-3)
- [To 2.0.3](#to-203)
  - [Notable behavior change](#notable-behavior-change-4)
  - [Breaking changes](#breaking-changes-4)
- [To 2.0.2](#to-202)
  - [Notable behavior change](#notable-behavior-change-5)
  - [Breaking changes](#breaking-changes-5)
- [To 2.0.1](#to-201)
  - [Notable behavior change](#notable-behavior-change-6)
  - [Breaking changes](#breaking-changes-6)
- [To 2.0.0](#to-200)
  - [Breaking changes](#breaking-changes-7)
  - [Notable behavior change](#notable-behavior-change-7)
  - [Removed](#removed)
- [To 1.0.4](#to-104)
  - [Notable behavior change](#notable-behavior-change-8)
  - [Breaking changes](#breaking-changes-8)
- [To 1.0.3](#to-103)
  - [Notable behavior change](#notable-behavior-change-9)
  - [Breaking changes](#breaking-changes-9)
- [To 1.0.2](#to-102)
  - [Notable behavior change](#notable-behavior-change-10)
  - [Breaking changes](#breaking-changes-10)
- [To 1.0.1](#to-101)
  - [Notable behavior change](#notable-behavior-change-11)
  - [Breaking changes](#breaking-changes-11)
- [To 1.0.0 (initial release)](#to-100-initial-release)
  - [Requirements](#requirements)
  - [Enable and configure](#enable-and-configure)
  - [Breaking changes](#breaking-changes-12)

## Unreleased

## To 2.4.2

From **2.4.1**:

```bash
composer update nowo-tech/controller-kit-bundle
```

## To 2.4.1

From **2.4.0**:

```bash
composer update nowo-tech/controller-kit-bundle
```

Target **2.4.1** (patch), from **2.4.0**.

```bash
composer update nowo-tech/controller-kit-bundle
```

**What changes (REQ-SEC-006, look-alike ids).** `#[MapScopedEntity]` re-checks the loaded entity: a string `field` or
owner value must equal the route value byte for byte. A route that relied on the database folding case, accents or
trailing spaces (`/acme/items/abc-1` finding `ACME`'s `ABC-1`) now answers 404. Links built from the stored values
are not affected. For a `guid` column the re-check accepts either letter case; SQL finds the other case only on
PostgreSQL `uuid` columns and case-insensitive collations.

**Recommended for MySQL / MariaDB hosts.** The bundle sets no collation on your columns. Give string id and owner
columns a binary NO PAD collation (see [USAGE](USAGE.md#exact-matching-look-alike-ids)). Before the `ALTER`, look
for values that collide under the current collation; a unique key on such a column fails the `ALTER` until they are
resolved:

```sql
-- values that fold together but differ in bytes (replace project / slug with your table and column)
SELECT slug, COUNT(DISTINCT HEX(slug)) AS variants, COUNT(*) AS row_count
FROM project GROUP BY slug HAVING COUNT(DISTINCT HEX(slug)) > 1;

-- MySQL 8.0.17+ (MariaDB: utf8mb4_nopad_bin). MODIFY redefines the column: restate every existing attribute
-- (length, nullability, DEFAULT, COMMENT ...)
ALTER TABLE project MODIFY slug VARCHAR(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin NOT NULL;
```

Do not compare with `TRIM`, `LOWER` alone, `DISTINCT` or `COLLATE …_ai_ci`: they fold too.

## To 2.4.0

From **2.3.2**:

```bash
composer update nowo-tech/controller-kit-bundle
```

## To 2.4.0

From **2.3.2** (target **2.4.0**, not yet released):

```bash
composer update nowo-tech/controller-kit-bundle
```

Nothing to change. Existing `#[MapScopedEntity]` arguments (owner = association) run the same query and give the
same answers and error messages.

- `parent` may now name a plain mapped field holding the owner id. Before, that was a `LogicException`
  (`has no association`); now the entity is matched on `e.<parent> = :parentId` and `parentField` is ignored. The
  identifier, the lookup field and an embeddable are still refused, as is the same route attribute for both ids.
- Optional SPI `Nowo\ControllerKitBundle\ValueResolver\ScopedEntityFinderInterface` (`supports()` + `findScoped()`):
  tagged services (autoconfigured) asked in priority order; the first that supports the argument class decides,
  otherwise the built-in Doctrine query runs. **Your finder is the owner check**: filter by the owner id in the same
  lookup. It can delegate to `DoctrineScopedEntityFinder`.
- If you construct `ScopedEntityValueResolver` yourself (an override under its service id), the constructor is
  unchanged for the Doctrine case; the second argument is now the iterable of finders.

## To 2.3.2

From **2.3.1**:

```bash
composer update nowo-tech/controller-kit-bundle
```

## To 2.3.1

From **2.3.0**:

```bash
composer update nowo-tech/controller-kit-bundle
```

No configuration or API change. `CsvSafeWriter::cell()` now inserts a space after a `;`, `,`, tab, `|`, CR or LF that is followed by a formula trigger inside a cell (`Hi;=x` is written `Hi; =x`), and a cell starting with a tab or CR reads `'\t =…` / `'\r =…`. Tests that compare exported CSV byte for byte may need their fixtures updated. CSV and JSON download responses now also send `X-Content-Type-Options: nosniff`.

## To 2.3.0

From **2.2.1**:

```bash
composer update nowo-tech/controller-kit-bundle
```

## To 2.2.1

From **2.2.0**:

```bash
composer update nowo-tech/controller-kit-bundle
```

## To 2.2.0

From **2.1.0** — new `#[MapScopedEntity]` owner-scoped entity argument resolver. No breaking changes; nothing new is registered unless `doctrine/orm` and `doctrine/doctrine-bundle` are installed.

```bash
composer update nowo-tech/controller-kit-bundle
```

- Replace `#[MapEntity]` + a manual owner check (`if ($issue->getProject() !== $project) { throw $this->createNotFoundException(); }`) with `#[MapScopedEntity(parent: 'project', parentField: 'uuid', id: 'issueId', field: 'uuid')] Issue $issue`. The owner check and the 404 move into one joined query.
- To replace a host resolver such as `#[MapProjectScoped(id:, field:, project:)]`: either use `#[MapScopedEntity]` directly (`project:` becomes `parentId:`, and set `parent: 'project', parentField: 'uuid'`), or keep the host attribute as a subclass of `MapScopedEntity` that presets the owner and delete the host value resolver. See [USAGE.md](USAGE.md#mapscopedentity).
- Differences from a typical host copy: route values are bound with the mapped field types; a malformed identifier is a 404 (not a DBAL error); a nullable argument receives `null`.

## To 2.1.0

From **2.0.14** — new `RequiresValidFormTrait` (form guards). No breaking changes.

```bash
composer update nowo-tech/controller-kit-bundle
# Only if you use RequiresValidFormTrait and do not have them yet:
composer require symfony/form symfony/security-core
```

- To replace a host copy of a "require valid form" trait: `use Nowo\ControllerKitBundle\Controller\RequiresValidFormTrait;` in the controller. `requireValidForm()` and `requireValidCsrfForm()` keep the usual signatures and messages.
- A host helper that flashed an invalid field (e.g. `acceptSubmittedRoleForm($form)`) becomes `acceptSubmittedForm($form, 'role', 'flash.your_invalid_role_key')`. The kit flashes only when **every** error comes from that field; if another field or the root form also has errors, it denies with 403. CSRF failures reported by Symfony's CSRF listener (root-level error) are detected and denied with `Invalid CSRF token.`.

## To 2.0.14

From **2.0.13** — fix - redirectToReferer matches GET routes after POST, ignores _-prefixed query keys, honours base path.

```bash
composer update nowo-tech/controller-kit-bundle
```

- Referer query keys starting with `_` (e.g. `_route`) are no longer passed to the generated route.

## To 2.0.13

From **2.0.12** — dependency refresh and repository maintenance.

```bash
composer update nowo-tech/controller-kit-bundle
```

- No breaking changes. No application upgrade steps.

## To 2.0.12

From **2.0.11** — dependency updates.

```bash
composer update nowo-tech/controller-kit-bundle
```

No breaking changes. No application upgrade steps.

## To 2.0.11

From **2.0.10** — REQ-CS-008 Igor FrankenPHP worker audit (igor-php require-dev, igor.json, make igor).

```bash
composer update nowo-tech/controller-kit-bundle
php bin/console cache:clear
```

- No application upgrade steps for require-dev Igor tooling (REQ-CS-008). Consumers do not pull `igor-php/igor-php` transitively.

## To 2.0.10

```bash
composer update nowo-tech/controller-kit-bundle
```

Or require explicitly:

```bash
composer require nowo-tech/controller-kit-bundle:^2.0.10
```

### Notable behavior change

- **`redirectToReferer()`** — Controllers extending `AbstractController` now resolve routes from a valid same-host Referer correctly. Previously the trait called a non-existent `getRouter()` and always fell back to `nowo_controller_kit.default_route` when a Referer was present. If you overrode `getRouter()`, that override still wins.

FrankenPHP: package remains worker-safe with **kernel not reset** between requests; see [FRANKENPHP-WORKER-AUDIT.md](FRANKENPHP-WORKER-AUDIT.md).

### Breaking changes

None.

---

## To 2.0.8

No application upgrade steps.

```bash
composer update nowo-tech/controller-kit-bundle
```

## To 2.0.7

No application upgrade steps. **Demos only:** Hot Reload Bundle `^1.4` (FrankenPHP Mercure/`hot_reload`, `dev`/`test`).

```bash
composer update nowo-tech/controller-kit-bundle
php bin/console cache:clear
```

## To 2.0.6

```bash
composer update nowo-tech/controller-kit-bundle
```

Or require explicitly:

```bash
composer require nowo-tech/controller-kit-bundle:^2.0.6
```

### Notable behavior change

None for application code. Maintainer/CI only: Makefiles detect Compose V2 (`docker compose`) first, with fallback to `docker-compose` V1 (REQ-MAKE-010), and resolve the `docker` binary via `command -v` to avoid a local `docker/` directory shadowing the CLI. Runtime API and configuration are unchanged from **2.0.5**.

### Breaking changes

None.

---

## To 2.0.5

```bash
composer update nowo-tech/controller-kit-bundle
```

Or require explicitly:

```bash
composer require nowo-tech/controller-kit-bundle:^2.0.5
```

### Notable behavior change

None for application code. Maintainer/CI only: Makefile soft-includes for optional monorepo `update-deps` helpers so GitHub Actions `demo-smoke` does not fail when those files are missing. Runtime API and configuration are unchanged from **2.0.4**.

### Breaking changes

None.

---

## To 2.0.4

```bash
composer update nowo-tech/controller-kit-bundle
```

Or require explicitly:

```bash
composer require nowo-tech/controller-kit-bundle:^2.0.4
```

### Notable behavior change

None for application code. This release adds CI PHPStan and scheduled/tag `demo-smoke` workflows, Packagist/GitHub keyword hygiene, docs TOCs, and Spec Kit inventory accuracy. Runtime API and configuration are unchanged from **2.0.3**.

### Breaking changes

None.

---

## To 2.0.3

```bash
composer update nowo-tech/controller-kit-bundle
```

Or require explicitly:

```bash
composer require nowo-tech/controller-kit-bundle:^2.0.3
```

### Notable behavior change

None for application code that uses the traits and `nowo_controller_kit.default_route` as documented. Runtime redirect/forward behaviour is unchanged from **2.0.2**.

Demo / maintainer-only: FrankenPHP Symfony 8 demo now targets **PHP 8.5**; `make demo-smoke` / `make check-open-prs` support release hygiene.

### Breaking changes

- **`final` classes** — `NowoControllerKitBundle`, `Nowo\ControllerKitBundle\DependencyInjection\Configuration`, and `ControllerKitExtension` are now `final`. Do not subclass them; configure the bundle via YAML/PHP config instead. Trait APIs (`RedirectToRefererTrait`, `SafeForwardTrait`) are unchanged.

---

## To 2.0.2

```bash
composer update nowo-tech/controller-kit-bundle
```

Or require explicitly:

```bash
composer require nowo-tech/controller-kit-bundle:^2.0.2
```

### Notable behavior change

None for application code. This release adds maintainer QA (PHPStan FrankenPHP rules), README worker-mode banner, `make down-dev`, and demo/docs hygiene for bundle standards. Runtime API and configuration are unchanged from **2.0.1**.

`nowo-tech/phpstan-frankenphp` is **`require-dev` only** and is not pulled when applications require this bundle.

### Breaking changes

None.

---

## To 2.0.1

```bash
composer update nowo-tech/controller-kit-bundle
```

Or require explicitly:

```bash
composer require nowo-tech/controller-kit-bundle:^2.0.1
```

### Notable behavior change

None for application code. This release only adjusts the FrankenPHP **demo** (`FRANKENPHP_MODE`). Runtime API and configuration are unchanged from **2.0.0**.

### Breaking changes

None.

---

## To 2.0.0

```bash
composer require nowo-tech/controller-kit-bundle:^2.0
```

### Breaking changes

- **PHP** — Minimum is now **8.2** (`>=8.2 <8.6`). PHP **8.1** is no longer supported.
- **Symfony** — Constraints are `^7.0 || ^8.0`. Symfony **6.x** is no longer supported.

Upgrade PHP and Symfony in your application first, then update the bundle. Applications still on PHP 8.1 or Symfony 6 should stay on `^1.0`.

### Notable behavior change

None for application code beyond the platform floor. Runtime API and configuration are unchanged from **1.0.x**. Mandatory tested minors remain Symfony **7.4**, **8.0**, and **8.1** (Symfony 8.x requires PHP **8.4+**). Symfony 7.0–7.3 still resolve when your app allows them.

### Removed

- **`demo/symfony7`** — use `demo/symfony8` only.

---

## To 1.0.4

```bash
composer update nowo-tech/controller-kit-bundle
```

Or require explicitly:

```bash
composer require nowo-tech/controller-kit-bundle:^1.0.4
```

### Notable behavior change

None for application code. This release only adjusts CI code-style jobs to PHP **8.4**. Runtime API and configuration are unchanged from **1.0.3**.

### Breaking changes

None.

---

## To 1.0.3

```bash
composer update nowo-tech/controller-kit-bundle
```

Or require explicitly:

```bash
composer require nowo-tech/controller-kit-bundle:^1.0.3
```

### Notable behavior change

None for application code. This release fixes Symfony **8.1** CI installs and bumps maintainer/dev tooling only. Runtime API and configuration are unchanged from **1.0.2**.

### Breaking changes

None.

---

## To 1.0.2

```bash
composer update nowo-tech/controller-kit-bundle
```

Or require explicitly:

```bash
composer require nowo-tech/controller-kit-bundle:^1.0.2
```

### Notable behavior change

None for application code. This release adds maintainer tooling (git hygiene / CI), Code of Conduct, docs, and an extra unit test. Runtime API and configuration are unchanged from **1.0.1**.

### Breaking changes

None.

---

## To 1.0.1

```bash
composer update nowo-tech/controller-kit-bundle
```

Or require explicitly:

```bash
composer require nowo-tech/controller-kit-bundle:^1.0.1
```

### Notable behavior change

- **`redirectToReferer()`** — A Referer header is accepted only when its **host matches the current request host** (case-insensitive) and its path resolves to a known route. Cross-host Referer values now redirect to `nowo_controller_kit.default_route` instead of an external URL. This is a security hardening; no configuration or signature changes are required.

### Breaking changes

None.

---

## To 1.0.0 (initial release)

This is the first stable release. Install or require the package:

```bash
composer require nowo-tech/controller-kit-bundle:^1.0
```

### Requirements

- PHP `>=8.1` (<8.6). Symfony **8.0** and **8.1** require **PHP 8.4+**.
- Symfony **7.4**, **8.0**, or **8.1** (minimum tested minors). The bundle also resolves on Symfony 6.x and 7.0–7.3 when `composer.json` constraints allow.
- `symfony/framework-bundle` in your application when using the traits with `AbstractController`.

### Enable and configure

1. Register the bundle (or use the Flex recipe).
2. Set `nowo_controller_kit.default_route` in `config/packages/nowo_controller_kit.yaml` to a route that exists in your app.

See [Installation](INSTALLATION.md) and [Configuration](CONFIGURATION.md).

### Breaking changes

None — there is no prior stable release.

For upgrade instructions between other versions, see the [Changelog](CHANGELOG.md).
