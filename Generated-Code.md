# Generated Code

After running the generator you will have a self-contained PHP library under your configured
`libraryPath`.  This page describes its layout and the main entities you'll work with.

## Output Directory Structure

Using the default namespace `DCarbone\PHPFHIRGenerated` and two versions (R4 + R5), the generated
tree looks like this:

```
output/src/DCarbone/PHPFHIRGenerated/
├── Autoloader.php                 ← register with spl_autoload_register or Composer
├── Constants.php                  ← library-wide constants
├── FHIRVersion.php                ← version metadata class
├── Client/                        ← FHIR REST client
│   ├── Client.php
│   ├── ClientInterface.php
│   ├── Config.php
│   ├── Request.php
│   ├── Response.php
│   ├── ResponseHeaders.php
│   ├── HTTPMethodEnum.php
│   ├── SortDirectionEnum.php
│   └── *Exception.php
├── Encoding/                      ← serialization helpers
│   ├── SerializeConfig.php
│   ├── UnserializeConfig.php
│   ├── SerializeFormatEnum.php
│   ├── ResourceParser.php
│   ├── XMLWriter.php
│   ├── ValueXMLLocationEnum.php
│   └── *Trait.php
├── Types/                         ← shared type interfaces & traits
│   ├── TypeInterface.php
│   ├── LeafTypeInterface.php
│   ├── PrimitiveTypeInterface.php
│   ├── ElementTypeInterface.php
│   ├── ResourceTypeInterface.php
│   ├── ContainedTypeInterface.php
│   ├── CommentContainerInterface.php
│   ├── ProfileTypeInterface.php
│   ├── ...Trait.php
│   └── ...
├── Translation/                   ← beta cross-version translation
│   ├── Translator.php
│   ├── TypeTranslatorInterface.php
│   ├── TranslationConfig.php
│   ├── TranslationContext.php
│   ├── TranslationResult.php
│   ├── HopMapRegistry.php
│   ├── Maps/
│   │   ├── HopMap_R4ToR5.php
│   │   └── HopMap_R5ToR4.php
│   └── ...
├── Validation/                    ← validation framework
│   ├── Validator.php
│   ├── RuleInterface.php
│   ├── TypeValidationsTrait.php
│   └── Rules/
└── Versions/
    ├── VersionInterface.php
    ├── VersionConfigInterface.php
    ├── VersionTypeMapInterface.php
    ├── VersionConfig.php
    ├── R4/
    │   ├── Autoloader.php
    │   ├── Version.php
    │   ├── VersionConstants.php
    │   ├── VersionTypeMap.php
    │   ├── VersionClient.php
    │   ├── VersionResourceTypeEnum.php
    │   ├── VersionContainedTypeInterface.php
    │   ├── VersionResourceTypeInterface.php
    │   ├── Types/
    │   │   ├── FHIRPatient.php
    │   │   ├── FHIRObservation.php
    │   │   └── ... (hundreds of type classes)
    │   └── Profiles/              ← only when profile packages are configured, see Profiles
    │       ├── ProfileMap.php
    │       ├── ProfileAutoloader.php
    │       ├── PackageMapInterface.php
    │       ├── PackageAutoloaderInterface.php
    │       └── USCore/            ← one namespace per package
    │           ├── PackageMap.php
    │           ├── PackageAutoloader.php
    │           └── FHIRResource/FHIRDomainResource/USCorePatientProfile.php
    └── R5/
        └── ... (same structure)
```

## Core Entities (Shared)

These entities are version-independent and live directly under the library namespace.

### Autoloader

`Autoloader.php` registers a custom `spl_autoload_register` handler for all generated classes.
If you use Composer's autoloader for the generated code you may not need this, but it's available
for standalone use.

### Client

A minimal FHIR REST client built on `ext-curl`.  Key classes:

| Class                  | Purpose                                            |
|------------------------|----------------------------------------------------|
| `Client`               | Sends HTTP requests to a FHIR server.              |
| `Config`               | Client base URL, query defaults, format, and cURL options. |
| `Request` / `Response` | Value objects wrapping HTTP request/response data. |
| `ResponseHeaders`      | Parsed HTTP response headers.                      |
| `HTTPMethodEnum`       | `GET`, `POST`, `PUT`, `DELETE`, etc.               |
| `SortDirectionEnum`    | `ASC` / `DESC` for search sorting.                 |

A version-specific client combines the shared HTTP client with that version's `Version` object:

```php
require __DIR__ . '/vendor/autoload.php';

use DCarbone\PHPFHIRGenerated\Client\Client;
use DCarbone\PHPFHIRGenerated\Client\Config as ClientConfig;
use DCarbone\PHPFHIRGenerated\Encoding\SerializeFormatEnum;
use DCarbone\PHPFHIRGenerated\Versions\R4\Version;
use DCarbone\PHPFHIRGenerated\Versions\R4\VersionClient;

$version = new Version();
$httpClient = new Client(new ClientConfig(
    address: 'https://fhir.example.org',
    defaultFormat: SerializeFormatEnum::JSON,
));
$client = new VersionClient($httpClient, $version);
$patient = $client->readOnePatient('123');
```

The shared client defaults to XML; the example configures JSON. Replace the example base URL with
your FHIR server's base URL.

### Encoding

Handles JSON ↔ PHP ↔ XML conversion.

| Class                  | Purpose                                                                      |
|------------------------|------------------------------------------------------------------------------|
| `SerializeConfig`      | Options for serializing types to JSON/XML.                                   |
| `UnserializeConfig`    | Options for parsing JSON/XML into types.                                     |
| `ResourceParser`       | Detects the `resourceType` field and delegates to the correct type class.    |
| `XMLWriter`            | Extended `XMLWriter` with FHIR-aware helpers.                                |
| `SerializeFormatEnum`  | `JSON` / `XML`.                                                              |
| `ValueXMLLocationEnum` | Tracks whether a primitive value is rendered as an XML attribute or element. |
| `JSONSerializationOptionsTrait` | Shared per-type JSON encode/decode option handling, composed into generated types. |
| `XMLSerializationOptionsTrait`  | Shared per-type XML encode/decode option handling, composed into generated types.  |

### Types (Interfaces & Traits)

Every generated FHIR type implements one or more of these interfaces:

| Interface                         | Meaning                                                           |
|-----------------------------------|-------------------------------------------------------------------|
| `TypeInterface`                   | Root interface for all types.                                     |
| `LeafTypeInterface`               | Marker for primitives and XHTML, whose values are copied directly during translation. |
| `PrimitiveTypeInterface`          | Wraps a PHP scalar value (string, int, bool, float).              |
| `ElementTypeInterface`            | A FHIR Element (complex type with properties).                    |
| `PrimitiveContainerTypeInterface` | An Element whose primary purpose is to carry a primitive `value`. |
| `ValueContainerTypeInterface`     | Has a `value` property.                                           |
| `ResourceTypeInterface`           | A FHIR Resource (has an `id`, `meta`, etc.).                      |
| `ContainedTypeInterface`          | A Resource that can appear inside a `contained` array.            |
| `ResourceContainerTypeInterface`  | The polymorphic "contained resource" wrapper.                     |
| `ResourceIDTypeInterface`         | A type that serves as a resource ID.                              |
| `CommentContainerInterface`       | Supports XML comment preservation.                                |
| `ProfileTypeInterface`            | A generated profile class (see [Profiles](./Profiles)).           |

Shared traits (`ValueContainerTrait`, `CommentContainerTrait`, `SourceXMLNamespaceTrait`) provide
default implementations.

### Translation

The shared core includes a beta `Translation` API for converting resources between generated
FHIR versions. Generate the core, versions, and hop maps together; older generated packages may
not contain the current API.

| Entity | Role |
|---|---|
| `Translator` / `TypeTranslatorInterface` | Public facade and per-hop, per-type customization contract. |
| `TranslationConfig` / `OnUnmappableFieldEnum` | Choose `EXTENSION` (default), `THROW`, or `DROP`. |
| `TranslationResult` / `TranslationNotice` | Translated resource and collected notices about dropped values. |
| `FieldMetadataFactoryInterface` / `FieldMetadataFactory` | Replace or decorate the default reflection-based field discovery. |
| `VersionRegistry` / `HopMapRegistry` | Resolve generated versions and the available direct maps. |
| `GenericTypeTranslator` / `CodingCodeMapper` / `CodeMapResult` | Default field copying and typed Coding-map resolution; a custom translator can wrap the generic translator. |
| `XverExtensionEmitter` / `XverExtensionUnfolder` | Preserve supported missing fields with official extensions and restore compatible values on the reverse hop. |

Local top-level `translationPackages` contribute directional ConceptMaps and xver definitions;
profile package configuration alone does not enable them. Unfolding uses the original emitting
direction's package and runs under every policy. Primitive containers are still traversed so their
nested metadata is handled; only primitive values and XHTML are leaves.

Translation can lose data and does not perform target validation or profile migration. See
[Cross-Version Translation](./Cross-Version-Translation) for package setup, round-trip and
code-mapping examples, notices, and limitations.

### Validation

| Class           | Purpose                                                                                                                 |
|-----------------|-------------------------------------------------------------------------------------------------------------------------|
| `Validator`     | Runs a set of rules against a type instance.                                                                            |
| `RuleInterface` | Contract for individual validation rules.                                                                               |
| `TypeValidationsTrait` | Composed into generated types to expose `_getFHIRValidationRules()`, `_getCombinedValidationRules()`, and `_getValidationErrors()`. |
| `PathResolver` | Resolves dotted rule keys (`contact.relationship`, `deceased[x]`) to concrete parent instances and values. |
| `ValueMatcher` | Exact (fixed) and subset (pattern, slice) matching of values against profile definitions. |
| Built-in rules  | `MinOccursRule`, `MaxOccursRule`, `ValueMinLengthRule`, `ValueMaxLengthRule`, `ValueOneOfRule`, `ValuePatternMatchRule`, `FixedValueRule`, `PatternValueRule`, `SliceOccursRule`, `ChoiceOccursRule`, `CodeBindingRule` |

---

## Per-Version Entities

Each configured FHIR version gets its own sub-namespace (e.g. `Versions\R4`).

### Version

`Version.php` implements `VersionInterface` and provides the version's name, FHIR semantic version,
and access to its `VersionTypeMap` and `VersionConfig`.

Key constants and methods:

| Constant / Method          | Type           | Description                                                                      |
|----------------------------|----------------|----------------------------------------------------------------------------------|
| `NAME`                     | `string`       | The version name (e.g. `'R4'`).                                                  |
| `FHIR_SEMANTIC_VERSION`    | `string`       | Full version string as reported by the source XSD (e.g. `'v6.0.0-ballot4'`).     |
| `FHIR_SHORT_VERSION`       | `string`       | `Major.Minor` form (e.g. `'6.0'`).                                               |
| `FHIR_VERSION_INTEGER`     | `int`          | Integer derived from the base version.  Pre-release and GA share the same value. |
| `FHIR_PRE_RELEASE`         | `null\|string` | Pre-release suffix (e.g. `'ballot4'`), or `null` for GA releases.                |
| `FHIR_GENERATION_DATE`     | `string`       | Date the FHIR source schemas were generated.                                     |
| `static getFHIRVersion()`  | `FHIRVersion`  | Singleton `FHIRVersion` value object for this version.                           |
| `getFHIRSemanticVersion()` | `string`       | Returns `FHIR_SEMANTIC_VERSION`.                                                 |
| `getFHIRShortVersion()`    | `string`       | Returns `FHIR_SHORT_VERSION`.                                                    |
| `getFHIRVersionInteger()`  | `int`          | Returns `FHIR_VERSION_INTEGER`.                                                  |
| `getFHIRPreRelease()`      | `null\|string` | Returns `FHIR_PRE_RELEASE`.                                                      |
| `isFHIRPreRelease()`       | `bool`         | `true` when `FHIR_PRE_RELEASE` is not `null`.                                    |
| `getFHIRGenerationDate()`  | `string`       | Returns `FHIR_GENERATION_DATE`.                                                  |

The shared `FHIRVersion` value object exposes `getName()`, the semantic/short version, version
integer, and prerelease getters. The generation date belongs to the per-version `Version` class.
`FHIRVersion` also exposes `R6_MIN_VERSION_INTEGER` alongside the existing
`DSTU2_MIN_VERSION_INTEGER` through `R5_MIN_VERSION_INTEGER` constants for release comparisons.

### VersionConstants

Contains string constants for every type name in the version, plus the FHIR semantic version and
generation date.

### VersionTypeMap

Maps FHIR type names (strings) to their PHP class names.  Used by `ResourceParser` to resolve
`resourceType` → class during unserialization.

When [profile classes](./Profiles) are generated, `ResourceParser` also asks the type map to resolve a resource's
`meta.profile` to a profile class (see the `profileResolution` unserialize option).

### VersionClient

A version-scoped FHIR client that automatically wires up the correct type map for parsing
responses.

### VersionResourceTypeEnum

A PHP `enum` listing every resource type name in the version.

### Type Classes

Each FHIR type becomes a PHP class under `Versions\<Name>\Types\`.  Type classes vary by kind:

| Kind                                                   | Template                       | Notes                                                                                   |
|--------------------------------------------------------|--------------------------------|-----------------------------------------------------------------------------------------|
| **Primitive**                                          | `class_primitive.php`          | Wraps a PHP scalar; has `getValue()` / `setValue()`.                                    |
| **Resource Container**                                 | `class_resource_container.php` | The polymorphic `contained` wrapper.                                                    |
| **XHTML**                                              | `class_xhtml.php`              | Special handling for the narrative `div` element.                                       |
| **Default** (Element, Resource, BackboneElement, etc.) | `class_default.php`            | Standard class with typed properties, getters, setters, and JSON/XML (de)serialization. |

Generated type classes support:

* Construction using typed constructor arguments (named arguments are convenient for optional fields).
* `jsonSerialize()` (implements `\JsonSerializable`).
* `xmlSerialize()` / static `xmlUnserialize()`.
* Validation via the shared `Validator`.

### Parse, validate, and serialize a resource

The generated `ResourceParser` uses a version's type map to select the concrete resource class from
the JSON `resourceType` field. Composer's autoloader is sufficient for the pre-generated package:

```php
<?php declare(strict_types=1);

require __DIR__ . '/vendor/autoload.php';

use DCarbone\PHPFHIRGenerated\Encoding\ResourceParser;
use DCarbone\PHPFHIRGenerated\Versions\R4\Types\FHIRResource\FHIRDomainResource\FHIRPatient;
use DCarbone\PHPFHIRGenerated\Versions\R4\Version;

$version = new Version();
$json = '{"resourceType":"Patient","name":[{"family":"Example"}]}';
$resource = ResourceParser::parse($version, $json);

if (!$resource instanceof FHIRPatient) {
    throw new \UnexpectedValueException('Expected an R4 Patient resource.');
}

$errors = $resource->_getValidationErrors();
if ([] !== $errors) {
    throw new \DomainException('Patient did not pass generated validation.');
}

echo json_encode($resource, JSON_PRETTY_PRINT | JSON_THROW_ON_ERROR), PHP_EOL;
```

---

## Generated Tests

When `testsPath` is configured, the generator also produces PHPUnit test classes:

```
output/tests/Tests/DCarbone/PHPFHIRGenerated/
├── TestAutoloader.php
├── Mock/                          ← shared mock types/traits used across generator-level tests
│   ├── AbstractMockType.php
│   ├── MockElementType.php
│   ├── MockResourceType.php
│   ├── MockVersion.php
│   └── ...
├── Client/                        ← Client + Config tests
├── Encoding/                      ← SerializeConfig/UnserializeConfig/ResourceParser/XMLWriter tests
├── Validation/                    ← Validator + validation rule tests
│   └── Rules/
└── Versions/
    ├── MockVersionTest.php        ← generator-level version tests, not tied to one FHIR version
    ├── VersionConfigTest.php
    └── R4/
        ├── ConstantsTest.php      ← per-version VersionConstants tests
        ├── VersionTypeMapTest.php
        └── Types/
            ├── FHIRPatientTest.php
            └── ...
```

See [Testing](./Testing) for how to run them.

---

**Next:** [Testing →](./Testing)
