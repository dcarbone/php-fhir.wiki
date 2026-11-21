# Contributing

Thank you for your interest in contributing to php-fhir! This page covers the development workflow,
code layout, and conventions used in the project.

---

## Development Setup

```bash
git clone https://github.com/dcarbone/php-fhir.git
cd php-fhir
composer install
```

You will also need extracted FHIR schema XSDs in the `input/` directory if you intend to run
generation or generated-code tests. The default `bin/config.php` expects one sub-directory per
version:

```
input/
├── DSTU1/
├── DSTU2/
├── STU3/
├── R4/
├── R4B/
└── R5/
```

See [Getting Started](./Getting-Started) for download links.

---

## Repository Layout

```
php-fhir/
├── bin/              CLI entry points (generate.sh, generate.php, config.php)
├── files/            Autoloaded constants and helper functions
│   ├── constants.php    Global constants (paths, namespace segments, entity names)
│   └── funcs.php        require_with(), pretty_var_export()
├── input/            Extracted FHIR XSD schemas (one dir per version)
├── output/           Default generation output (src/ + tests/)
├── phpunit/          PHPUnit bootstrap and per-target XML configs
├── src/              Generator source code
│   ├── Builder.php        Orchestrates the render pipeline
│   ├── Config.php         Top-level configuration
│   ├── CoreFile.php       Single generated entity metadata
│   ├── CoreFiles.php      Collection of CoreFile for a template dir
│   ├── Logger.php         PSR-3 wrapper with break-logging
│   ├── Version.php        A configured FHIR version
│   ├── Builder/           Import tracking, type builder helpers
│   ├── Config/            VersionConfig
│   ├── Enum/              Generator-side enums (TypeKindEnum, PrimitiveTypeEnum, …)
│   ├── Render/            Templates static renderer
│   ├── Utilities/         File, name, import, copyright, doc, type-hint utilities
│   └── Version/           Definition, SourceMetadata, VersionDefaultConfig, type model
├── template/         PHP template files that produce generated code
│   ├── core/             Shared library entities (interfaces, traits, client, encoding, …)
│   ├── versions/         Per-version entities + per-type class templates
│   └── tests/            Test class templates (core + per-version + per-type)
├── tests/            Generator unit tests
└── vendor/           Composer dependencies
```

---

## How Code Generation Works (Quick Summary)

1. User creates a `Config` with one or more `VersionConfig` entries.
2. `Builder::render()` is called.
3. **Core files** — templates under `template/core/` are rendered and written to the library path.
4. **Per-version core** — templates under `template/versions/core/` are rendered for each version.
5. **Per-version types** — FHIR XSDs are parsed into a `Definition` → `Types` graph, then each
   `Type` is rendered using `template/versions/types/` templates.
6. **Tests** — the same process repeats for `template/tests/`.

See [Architecture](./Architecture) for the full pipeline description.

---

## Template Conventions

* Templates are plain `.php` files that `return` a string of generated PHP code.
* Filename prefix determines the entity type: `class_`, `interface_`, `trait_`, `enum_`,
  `exception_`, `test_`.
* Templates receive variables via `extract()` — typically `$config`, `$version`, `$type`, or
  `$coreFile`.
* Sub-templates are included using the global `require_with()` helper (defined in `files/funcs.php`)
  which provides a clean variable scope per include.

---

## Coding Style

* **PHP 8.1+** — use typed properties, enums, named arguments, `match`, union types.
* **`declare(strict_types=1)`** on every file.
* Private properties are prefixed with `_` (e.g. `$_config`, `$_types`).
* PSR-4 autoloading under `DCarbone\PHPFHIR\` → `src/`.
* No external runtime dependencies beyond `psr/log` and `composer/semver`.

---

## Running Tests

See the [Testing](./Testing) page for full details.  Quick reference:

```bash
# Generator unit tests
vendor/bin/phpunit -c phpunit/Builder.xml

# Generate + test R4
PHPFHIR_TEST_TARGET=R4 vendor/bin/phpunit -c phpunit/R4.xml

# Core only (no FHIR versions)
PHPFHIR_TEST_TARGET=Core vendor/bin/phpunit -c phpunit/Core.xml
```

---

## Code Quality: Rector on Generated Output

[Rector](https://github.com/rectorphp/rector) runs as a **final cleanup pass over generated code**
(`output/src`, `output/tests`) — never over the generator's own source. Its config lives at
`rector/generated.php`, and is invoked via Composer scripts:

```bash
# Apply fixes in place (used before committing/publishing generated output)
composer rector:generated

# Report only, make no changes (used as a CI quality gate)
composer rector:generated:dry-run
```

### Where it runs

| Context                               | Script                     | Mode                                                                                                                               |
|---------------------------------------|----------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| `tests.yaml` CI (per PR/push)         | `rector:generated:dry-run` | Non-blocking (`continue-on-error: true`) — reports drift without failing the build.                                                |
| `publish-generated.yaml` (on release) | `rector:generated`         | Applies fixes before the result is committed and pushed to [`php-fhir-generated`](https://github.com/dcarbone/php-fhir-generated). |

### Why the ruleset is deliberately small

`rector/generated.php` uses a hand-picked, provably-safe subset of rules rather than a broad preset
like Rector's full `DEAD_CODE` set. Rules that rely on inferred types (including from docblocks) can
be dangerous against generated code — enabling the full set once surfaced a real bug where an
incorrect `@return true` docblock caused Rector to delete a genuinely conditional call site, a
correctness regression rather than a cleanup.

Every rule currently enabled is one of:

* **Purely syntactic** — no type inference involved (e.g. removing no-op `$x = $x;` assigns, dead
  code after `return`/`throw`, duplicate array keys).
* **Docblock-only** — touches comments only, zero effect on runtime behavior (e.g. removing
  `@var`/`@return` tags made redundant by native PHP types).

### Adding new rules

Broader cleanups (e.g. unused private members, dead conditionals) are valuable but must be
evaluated individually before being enabled:

1. Enable the candidate rule in isolation.
2. Run a full version-matrix generation (all configured FHIR versions).
3. Confirm `vendor/bin/phpunit` and `php -l` parity against the previous output.
4. Only merge once the diff has been manually reviewed and shown to be behavior-preserving.

### Scope

`rector/generated.php` restricts itself to `output/src` and `output/tests` via `paths()`, and
explicitly `skip()`s the generator's own `src/`, `bin/`, `tests/`, and `template/` directories as a
defense-in-depth measure — the generator's hand-written code and the code it produces are separate
concerns with different risk profiles and are never touched by the same pass.

---

## Release Process

Publishing to [`php-fhir-generated`](https://github.com/dcarbone/php-fhir-generated) is fully
automated by `.github/workflows/publish-generated.yaml` — maintainers never generate and push that
repository's content by hand. The workflow:

1. **Triggers on `release: published`** — cutting a GitHub release on this repo (`php-fhir`) is the
   only thing that starts a publish run.
2. **Downloads every supported FHIR version's XSD sources** in parallel (`DSTU1` through `R5`; `R6`
   ballot builds are not part of the automated release matrix yet), along with the configured
   implementation guide packages needed by the default profile configuration.
3. **Runs the generator** (`bin/generate.php --config bin/config.php`) against all of them in a
   single tree.
4. **Runs `composer rector:generated`** (fix mode, not dry-run) against the freshly generated
   `output/src` and `output/tests` — see [Code Quality](#code-quality-rector-on-generated-output)
   above. This is the only place Rector is allowed to actually rewrite files rather than just
   report on them.
5. **Syncs the result into a clone of `php-fhir-generated`**, replacing only `src/` and `tests/` (
   the target repo's own `README.md`, `composer.json`, `LICENSE`, etc. are left untouched), then
   commits with an SSH-signed commit and pushes to its `main` branch, retrying with a rebase if the
   push is rejected by a concurrent run.
6. **Mirrors the release** — creates a matching tag/release on `php-fhir-generated` with the same
   name, notes, and pre-release flag as the triggering `php-fhir` release.

The workflow has a repo-level `concurrency` group (`publish-generated`, `cancel-in-progress:
false`) so two releases published in quick succession queue instead of racing each other's push —
an in-flight publish is never cancelled, since that could leave `php-fhir-generated` mid-way
through a commit/tag/release sequence.

---

## Pull Request Guidelines

1. Fork and branch from `main` — this is the actively developed branch and the target for all PRs.
2. Keep changes focused — one feature or fix per PR.
3. Add or update tests where applicable.
4. Run the generator and generated-code tests for at least one FHIR version before submitting.
5. Follow the existing code style (see above).

---

## License

php-fhir is released under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
By contributing you agree that your contributions will be licensed under the same terms.

---

**← Back to [Home](./Home)**
