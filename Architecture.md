# Architecture

This page describes how the php-fhir code-generation pipeline works, from configuration to rendered
PHP files.

## High-Level Flow

```
┌───────────────────────────────┐
│  Config (+ VersionConfig[])   │  ← user-supplied settings
└──────────────┬────────────────┘
               ▼
┌───────────────────────────────┐
│          Builder              │  orchestrates the whole process
└──────────────┬────────────────┘
               │
    ┌──────────┴──────────┐
    ▼                     ▼
 Core Files         Per-Version Pipeline
 (shared)           (repeated for each FHIR version)
    │                     │
    │         ┌───────────┼──────────────┐
    │         ▼           ▼              ▼
    │    Definition   Version Core   Type Classes
    │    (XSD parse)  Files          + Test Classes
    │
    └──► output/src   output/tests
```

After writing version classes, shared-core generation also writes cross-version hop maps and
their registry. Those maps use the selected version definitions and optional local xver packages.

> **Note:** the diagram above covers `Builder`'s own rendering pipeline. A separate, optional
> post-processing step — running [Rector](https://github.com/rectorphp/rector) against
> `output/src`/`output/tests` to prune leftover unused imports and apply safe modernizations — can
> be run afterward via `composer rector:generated`. It is not part of `Builder::render()` itself;
> see [Contributing → Code Quality](./Contributing#code-quality-rector-on-generated-output) for
> details on when and how it runs.

## Key Classes

### `Config`

_Namespace: `DCarbone\PHPFHIR\Config`_

Holds all generation-time settings: output paths, namespace prefix, libxml options, configured
versions, and optional translation packages. Created by the user (or via `Config::fromArray()`),
then handed to `Builder`.

### `Config\VersionConfig`

Per-version settings (`name`, `schemaPath`, `namespace`, `defaultConfig`, and optional profile
packages). `Config` wraps each one inside a full `Version` at construction time.

### `Version`

_Namespace: `DCarbone\PHPFHIR\Version`_

Represents a single FHIR version within a generation run.  Provides:

* **`getDefinition()`** — lazy-loaded `Definition` (parses XSDs on first access).
* **`getVersionCoreFiles()` / `getVersionTestCoreFiles()`** — `CoreFiles` for this version.
* **`getSourceMetadata()`** — FHIR copyright, generation date, and semantic version parsed from `fhir-base.xsd`.

### `Version\Definition`

Parses a version's XSD schemas and builds a typed model of every FHIR type.  The pipeline is:

1. **`TypeExtractor::parseTypes()`** — walks each `.xsd` and creates raw `Type` instances.
2. **`TypeDecorator`** (multiple passes) — resolves parent types, restriction bases, component-of
   relationships, primitive flags, contained-type flags, comment containers, per-version overrides,
   and import lists.
3. **`TypePropertyDecorator`** — resolves property types, names, and overloaded properties.
4. **`TypeDecorationValidator`** — performs sanity checks on the fully-decorated type graph.

The result is a `Types` collection accessible via `Definition::getTypes()`.

### `Version\SourceMetadata`

Parses the XML comment block at the top of `fhir-base.xsd` to extract:

* The FHIR copyright notice.
* The FHIR generation date.
* The FHIR semantic version string (e.g. `v4.0.1` or `v6.0.0-ballot4`).

During parsing the version string is split on the first `-`:

* `_fhirVersionBase` — the clean `vX.Y.Z` portion, used for all Semver range comparisons.
* `_fhirPreRelease` — the suffix after `-` (e.g. `ballot4`), or `null` for GA releases.

This separation is necessary because Composer Semver rejects non-standard pre-release identifiers
such as `ballot4`; by stripping the suffix before calling `Semver::satisfies()` every range check
works correctly regardless of whether the source is a ballot build or a GA release.

Public API:

| Method                     | Returns        | Description                                                                   |
|----------------------------|----------------|-------------------------------------------------------------------------------|
| `getSemanticVersion(bool)` | `string`       | Full version string, optionally with `v` prefix stripped.                     |
| `getShortVersion()`        | `string`       | `Major.Minor` form of the base version (e.g. `6.0`).                          |
| `getVersionInteger()`      | `int`          | Integer derived from the base version; pre-release and GA share the same int. |
| `getPreRelease()`          | `null\|string` | Pre-release identifier (e.g. `ballot4`), or `null` for GA.                    |
| `isPreRelease()`           | `bool`         | `true` when a pre-release suffix is present.                                  |
| `isDSTU1()` … `isR5()`     | `bool`         | Range checks against the base version.                                        |
| `isR6()`                   | `bool`         | `true` for `>= v6.0.0, < v7.0.0` (catches ballot builds as well as GA).       |

### `Builder`

_Namespace: `DCarbone\PHPFHIR\Builder`_

Orchestrates the entire render pipeline.  `Builder::render()` calls, in order:

1. **`writeLibraryCoreEntities()`** — shared interfaces, traits, enums, the FHIR client, encoding
   helpers, validation framework, and translation engine/selected-version registry.
2. **`writeLibraryTestClasses()`** — shared test mock classes and core tests, when tests are enabled.
3. **`writeFHIRVersionCoreEntities()`** — per-version `Version`, `VersionConstants`,
   `VersionTypeMap`, `VersionClient`, enums, and interfaces.
4. **`writeFHIRVersionTypeClasses()`** — one PHP class per FHIR type (primitives, elements,
   resources, resource containers, XHTML).
5. **`writeLibraryTranslationMaps()`** — schema-diff maps for adjacent selected versions, plus
   direct two-way maps for configured non-adjacent xver package pairs. Rewrites the hop-map registry
   and standalone autoloader with their paths.
6. **`writeFHIRVersionTestClasses()`** — per-version test core files, when tests are enabled.
7. **`writeFHIRVersionTypeTestClasses()`** — one test class per non-abstract FHIR type, when tests are enabled.
8. **`renderProfiles()`** — optional; for versions with profile packages configured, reads the
   implementation guide packages and writes the `Profiles` namespace (profile classes, package maps
   and autoloaders). Built from `src/Profiles/` and `template/versions/profiles/`; see
   [Profiles](./Profiles).

`coreFiles: false` skips shared code, shared tests, and translation-map generation. Test generation
also requires a configured `testsPath`; `testFiles: false` suppresses both core and version tests.
Skipping generation does not delete previously generated files.

### Translation package readers and hop maps

`Config\TranslationPackageConfig` specifies a local package's source, source-version name, and
target-version name. `Translation\TranslationPackageReader` and `Translation\XverExtensionReader`
read ConceptMaps and extension StructureDefinitions into typed `CodeMapDefinition` and
`XverExtensionDefinition` objects. `Translation\HopMapBuilder` produces an immutable
`HopMapDefinition` with removed types, code maps, and xver definitions for rendering.
Code maps preserve source and target code-system versions separately from the FHIR release
names. Their merge identity includes both systems and both code-system versions.

These are generator-side objects. The generated runtime consumes `CodeMap` and `XverExtension`
objects embedded in hop maps; it does not read package archives. See
[Cross-Version Translation](./Cross-Version-Translation) for directionality and routing.

### `CoreFiles` / `CoreFile`

A `CoreFiles` instance scans a template directory, pairs each template with an output path and
namespace, and wraps them in `CoreFile` objects.  Each `CoreFile` knows:

* its template source path,
* its entity type (class, interface, trait, enum, test, exception),
* its output filepath,
* its fully-qualified namespace and class name,
* its `Imports` (use-statements).

### `Render\Templates`

Static methods that `require` a template file and return the rendered PHP string.  Templates are
plain PHP files that `return` a string; they receive contextual variables (`$config`, `$version`,
`$type`, `$coreFile`) via `extract()`. Each template documents its supplied variables with
top-level `@var` PHPDocs; the input set depends on the template family.

---

## Template Layout

Templates live under the `template/` directory:

```
template/
├── core/                       ← shared core entities
│   ├── class_autoloader.php
│   ├── class_constants.php
│   ├── class_fhir_version.php
│   ├── client/                 ← FHIR REST client
│   ├── encoding/               ← (Un)serialize config, XML writer, resource parser
│   ├── translation/            ← Translation engine, code mapper, xver emitter/unfolder
│   ├── types/                  ← Core interfaces & traits (TypeInterface, etc.)
│   ├── validation/             ← Validator, rules, traits
│   └── versions/               ← VersionConfig, VersionInterface, VersionTypeMapInterface
├── translation/                ← Per-hop map template
├── versions/
│   ├── core/                   ← Per-version core (Version, VersionConstants, VersionTypeMap, …)
│   ├── profiles/               ← Profile classes, maps and autoloaders
│   └── types/                  ← Per-type class templates
│       ├── class_default.php
│       ├── class_primitive.php
│       ├── class_resource_container.php
│       ├── class_xhtml.php
│       ├── methods/            ← Getter/setter method fragments
│       ├── primitives/         ← Primitive-specific helpers
│       ├── properties/         ← Property declaration fragments
│       └── serialization/      ← JSON & XML (de)serialization fragments
└── tests/
    ├── core/                   ← Shared test templates (mocks, etc.)
    └── versions/
        ├── core/               ← Per-version test core templates
        └── types/              ← Per-type test class template
```

Template filenames follow the convention `<entity-type>_<name>.php`:

| Prefix       | Generated entity   |
|--------------|--------------------|
| `class_`     | Class              |
| `interface_` | Interface          |
| `trait_`     | Trait              |
| `enum_`      | Enum               |
| `exception_` | Exception class    |
| `test_`      | PHPUnit test class |

---

## Enum Reference (Generator-Side)

These enums drive decisions during type decoration and rendering:

| Enum                | Purpose                                                                           |
|---------------------|-----------------------------------------------------------------------------------|
| `TypeKindEnum`      | Classifies each FHIR type (Primitive, Element, Resource, ResourceContainer, etc.) |
| `PrimitiveTypeEnum` | Maps FHIR primitive names to PHP scalar types                                     |
| `PropertyUseEnum`   | Indicates how a property is used (required, optional, prohibited)                 |
| `AttributeNameEnum` | Standard XSD attribute names encountered during parsing                           |
| `ElementNameEnum`   | Standard XSD element names encountered during parsing                             |

---

**Next:** [Generated Code →](./Generated-Code)
