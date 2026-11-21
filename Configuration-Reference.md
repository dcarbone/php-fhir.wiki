# Configuration Reference

Configuration is handled by two primary classes:

* **`DCarbone\PHPFHIR\Config`** — top-level settings (output paths, namespace, versions).
* **`DCarbone\PHPFHIR\Config\VersionConfig`** — per-version settings (schema path, namespace override, serialization defaults).

A `Config` can be created either via its constructor or from a plain PHP array with
`Config::fromArray(array $data)`.

---

## Top-level Options (`Config`)

| Key                       | Type                      | Required | Default                                                                                                                    | Description                                                                                                                     |
|---------------------------|---------------------------|----------|----------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| `libraryPath`             | `string`                  | **Yes**  | —                                                                                                                          | Existing readable and writable directory for generated library source code; absolute or relative.                              |
| `versions`                | `iterable`                | **Yes**  | —                                                                                                                          | Array of version configurations (associative arrays or `VersionConfig` instances).                                              |
| `libraryNamespacePrefix`  | `string`                  | No       | `DCarbone\PHPFHIRGenerated`                                                                                                | Root PHP namespace for all generated code.                                                                                      |
| `librarySchemaLibxmlOpts` | `int`                     | No       | `LIBXML_NONET \| LIBXML_BIGLINES \| LIBXML_PARSEHUGE \| LIBXML_HTML_NOIMPLIED \| LIBXML_HTML_NODEFDTD \| LIBXML_NOXMLDECL` | Bitmask of [libxml options](https://www.php.net/manual/en/libxml.constants.php) used when parsing version schema `.xsd` files.  |
| `testsPath`               | `string\|null`            | No       | `null`                                                                                                                     | Existing readable and writable directory for generated tests. Omit or set to `null` to skip both core and version tests.         |
| `testsNamespacePrefix`    | `string`                  | No       | `Tests`                                                                                                                    | Namespace prefix for generated tests. The library namespace is appended automatically (e.g. `Tests\DCarbone\PHPFHIRGenerated`). This is the canonical array key; `testNamespacePrefix` is also accepted as a legacy alias. The direct constructor parameter is singular. |
| `translationPackages`     | `iterable<array\|TranslationPackageConfig>` | No | `[]` | Local FHIR NPM packages containing ConceptMaps and xver definitions for beta translation. Separate from profile packages; entries declare `sourceVersion`, `targetVersion`, and `source`. |
| `logger`                  | `Psr\Log\LoggerInterface` | No       | `NullLogger`                                                                                                               | PSR-3 logger instance. Omit to silence all output.                                                                              |

### Constructor Example

```php
use DCarbone\PHPFHIR\Config;
use DCarbone\PHPFHIR\Config\VersionConfig;

$config = new Config(
    libraryPath: '/path/to/output/src',
    versions: [
        new VersionConfig(name: 'R4', schemaPath: '/schemas/R4'),
        new VersionConfig(name: 'R5', schemaPath: '/schemas/R5'),
    ],
    libraryNamespacePrefix: 'Acme\\FHIR',
    testsPath: '/path/to/output/tests',
);
```

### `fromArray()` Example

The same configuration as a plain array — handy for `bin/config.php` files:

```php
use DCarbone\PHPFHIR\Config;

$config = Config::fromArray([
    'libraryPath'            => '/path/to/output/src',
    'libraryNamespacePrefix' => 'Acme\\FHIR',
    'testsPath'              => '/path/to/output/tests',
    'testsNamespacePrefix'   => 'Tests',
    'versions' => [
        ['name' => 'R4', 'schemaPath' => '/schemas/R4'],
        ['name' => 'R5', 'schemaPath' => '/schemas/R5'],
    ],
]);
```

### Translation Packages (`Config\TranslationPackageConfig`)

| Key | Meaning |
|---|---|
| `sourceVersion` | Source `VersionConfig::name`, such as `R5`. |
| `targetVersion` | Different target `VersionConfig::name`, such as `R4`. |
| `source` | Readable local FHIR NPM package directory or `.tgz` archive containing `package.json`. |

Use `new TranslationPackageConfig(...)` in the `Config` constructor's `translationPackages`
list, or these same keys in a `Config::fromArray()` entry. The generator does not download
packages. `.tgz` sources require `phar` and `zlib`.

A package is embedded only when both versions are selected. It contributes code mappings and
extension definitions only in its declared direction, but a non-adjacent pair gets direct hop maps
in both directions. Those direct maps take precedence over intermediate-version chaining.
Restoring an extension on the reverse hop uses the original package; it does not invert code maps.
See [Cross-Version Translation](./Cross-Version-Translation#configure-local-xver-packages)
for a complete configuration and round-trip example.

### Generation Flags

`Builder::render(testFiles: false)` suppresses both core and version tests even when `testsPath`
is configured. With no `testsPath`, tests are skipped regardless of that flag. Existing generated
test files are not deleted.

`coreFiles: false` also skips translation-map and registry generation. Regenerate shared core
and maps whenever the selected versions or translation packages change.

---

## Version Options (`VersionConfig`)

Each entry in the `versions` array is either an associative array or a `VersionConfig` object.

| Key             | Type                                | Required | Default        | Description                                                                                                                           |
|-----------------|-------------------------------------|----------|----------------|---------------------------------------------------------------------------------------------------------------------------------------|
| `name`          | `string`                            | **Yes**  | —              | Unique version name (e.g. `R4`, `STU3`). Also used as the sub-namespace unless `namespace` is set.                                    |
| `schemaPath`    | `string`                            | **Yes**  | —              | Fully-qualified path to the directory containing the version's `.xsd` files. The generator does **not** recurse into sub-directories. |
| `namespace`     | `string\|null`                      | No       | Same as `name` | Override the PHP sub-namespace for this version. Placed under `Versions\` within the library namespace.                               |
| `defaultConfig` | `array\|VersionDefaultConfig\|null` | No       | `null`         | Default serialization / unserialization settings baked into the generated code. See below.                                            |
| `profiles`      | `array\|VersionProfilesConfig\|null` | No       | `null`         | Profile packages to generate classes from. This is the array key; the direct `VersionConfig` constructor parameter is `profilesConfig`. See [Profiles](./Profiles). |

### Default Config (`VersionDefaultConfig`)

These values become the _defaults_ in the generated code.  Consumers can override them at runtime.

The top-level keys are `unserializeConfig` and `serializeConfig`, each containing an associative array.

#### Unserialization Options

| Key                  | Type     | Description                                                                                                                                                       |
|----------------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `libxmlOpts`         | `int`    | Bitmask of [libxml options](https://www.php.net/manual/en/libxml.constants.php) for XML parsing. Mutually exclusive with `libxmlOptMask`.                         |
| `libxmlOptMask`      | `string` | String representation of libxml option constants (e.g. `"LIBXML_NONET \| LIBXML_BIGLINES"`). Produces nicer generated code. Mutually exclusive with `libxmlOpts`. |
| `jsonDecodeMaxDepth` | `int`    | Maximum JSON nesting depth. Defaults to the PHP language default.                                                                                                 |
| `jsonDecodeOpts`     | `int`    | Bitmask of [JSON decode options](https://www.php.net/manual/en/json.constants.php). Mutually exclusive with `jsonDecodeOptMask`.                                  |
| `jsonDecodeOptMask`  | `string` | String representation of JSON option constants. Mutually exclusive with `jsonDecodeOpts`.                                                                         |

#### Profile Resolution Options

Only meaningful when [profile classes](./Profiles) have been generated.  Resolution only happens when parsing through
`ResourceParser` (including resources contained in a `Bundle`, etc.); calling `FHIRPatient::jsonUnserialize()` directly
always produces the type you called it on.

In configuration arrays the values below are strings.  On the generated `UnserializeConfig` they are also accepted as,
and always read back as, the matching enums: `ProfileResolutionEnum`, `OnUnknownProfileEnum`, `OnAmbiguousProfileEnum`,
`OnProfileVersionMismatchEnum` and `OnProfileViolationEnum`.

| Key                        | Values (default first)                              | Description                                                                                                                   |
|----------------------------|-----------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| `profileResolution`        | `off`, `auto`                                       | `auto` unserializes a resource into a generated profile class based on its `meta.profile` values.                              |
| `onUnknownProfile`         | `fallback`, `exception`                             | A declared profile has no generated class, or constrains a different type: ignore it, or throw.                                |
| `onAmbiguousProfile`       | `firstDeclared`, `fallback`, `exception`            | Several declared profiles match and none refines all the others: use the first declared, use the base type, or throw.          |
| `onProfileVersionMismatch` | `ignoreVersion`, `fallback`, `exception`            | A declared `url\|version` differs from the generated profile's version: ignore the version, ignore the profile, or throw.      |
| `onProfileViolation`       | `keep`, `fallback`, `exception`                     | The resource violates the profile's constraints: keep the profile type, use the base type, or throw.                           |

#### Serialization Options

| Key                   | Type           | Description                                                                                              |
|-----------------------|----------------|----------------------------------------------------------------------------------------------------------|
| `overrideSourceXMLNS` | `bool`         | When `true`, replaces the XMLNS parsed from the source with the value in `rootXMLNS`.                    |
| `rootXMLNS`           | `string\|null` | XMLNS to write into serialized XML. Required if `overrideSourceXMLNS` is `true`.                         |
| `xhtmlLibxmlOpts`     | `int`          | Bitmask of libxml options used when encoding XHTML fields. Mutually exclusive with `xhtmlLibxmlOptMask`. |
| `xhtmlLibxmlOptMask`  | `string`       | String representation of libxml options for XHTML encoding. Mutually exclusive with `xhtmlLibxmlOpts`.   |

### Full Version Config Example

```php
new VersionConfig(
    name: 'R4',
    schemaPath: '/schemas/R4',
    defaultConfig: [
        'unserializeConfig' => [
            'libxmlOptMask'      => 'LIBXML_NONET | LIBXML_BIGLINES',
            'jsonDecodeMaxDepth' => 128,
        ],
        'serializeConfig' => [
            'overrideSourceXMLNS' => true,
            'rootXMLNS'           => 'https://hl7.org/fhir',
        ],
    ],
);
```

---

**Next:** [Architecture →](./Architecture)
