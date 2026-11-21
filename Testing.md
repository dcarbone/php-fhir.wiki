# Testing

php-fhir has two layers of tests:

1. **Generator tests** — unit tests for the generator itself (the `src/` code).
2. **Generated code tests** — PHPUnit tests produced _by_ the generator alongside the FHIR type
   classes, plus hand-written integration tests exercising the generated translation runtime.

---

## Generator Tests

Located in `tests/` and run with the PHPUnit configs under `phpunit/`.

```bash
# Run the generator's own unit tests (Config, etc.)
vendor/bin/phpunit -c phpunit/Builder.xml
```

---

## Generated Code Tests

During generation the builder writes a full suite of PHPUnit tests into the configured `testsPath`.
Omitting `testsPath` or calling `Builder::render(testFiles: false)` skips core and version tests
without deleting existing output.
These tests cover:

* Core constants and encoding/client configuration classes.
* Per-version constants, type maps, and individual type serialization round-trips.

### How the Bootstrap Works

The test bootstrap (`phpunit/bootstrap.php`) performs three steps:

1. Requires the Composer autoloader.
2. Generates code for the requested test target (unless `PHPFHIR_TEST_SKIP_GENERATE=true`).
3. Requires the generated `Autoloader.php` **and** `TestAutoloader.php`.

The test target is selected via the `PHPFHIR_TEST_TARGET` environment variable.

### PHPUnit Configuration Files

| File                   | Target     | Description                                                      |
|------------------------|------------|------------------------------------------------------------------|
| `phpunit/Core.xml`     | `Core`     | Only generates & tests shared core classes (no FHIR versions).   |
| `phpunit/Versions.xml` | `Versions` | Generates all configured versions, tests version-level entities. |
| `phpunit/DSTU1.xml`    | `DSTU1`    | Generates & tests DSTU1 only.                                    |
| `phpunit/DSTU2.xml`    | `DSTU2`    | Generates & tests DSTU2 only.                                    |
| `phpunit/STU3.xml`     | `STU3`     | Generates & tests STU3 only.                                     |
| `phpunit/R4.xml`       | `R4`       | Generates & tests R4 only.                                       |
| `phpunit/R4B.xml`      | `R4B`      | Generates & tests R4B only.                                      |
| `phpunit/R5.xml`       | `R5`       | Generates & tests R5 only.                                       |
| `phpunit/Translation.xml` | `Translation` | Generates DSTU1–R5 plus configured xver maps, then runs translation integration tests. |
| `phpunit/Builder.xml`  | —          | Tests for the generator code itself.                             |

### Running a Specific Version's Tests

```bash
# Generate + test R4:
PHPFHIR_TEST_TARGET=R4 vendor/bin/phpunit -c phpunit/R4.xml

# Skip regeneration if output already exists:
PHPFHIR_TEST_SKIP_GENERATE=true PHPFHIR_TEST_TARGET=R4 vendor/bin/phpunit -c phpunit/R4.xml
```

### Running All Tests

```bash
# Core (shared) tests
PHPFHIR_TEST_TARGET=Core vendor/bin/phpunit -c phpunit/Core.xml

# All versions
PHPFHIR_TEST_TARGET=Versions vendor/bin/phpunit -c phpunit/Versions.xml
```

---

## Translation Integration Tests

`phpunit/Translation.xml` sets `PHPFHIR_TEST_TARGET=Translation` and runs
`tests/Integration/Translation`. It needs the six XSD bundles under `input/DSTU1`, `input/DSTU2`,
`input/STU3`, `input/R4`, `input/R4B`, and `input/R5`, plus these local xver archives:

```bash
mkdir -p output/src output/tests
for package in hl7.fhir.uv.xver-r5.r4 hl7.fhir.uv.xver-r4.r3 hl7.fhir.uv.xver-r3.r4; do
    mkdir -p "input/profiles/$package"
    curl -fL -o "input/profiles/$package/package.tgz" \
        "https://packages.fhir.org/$package/0.1.0"
done

vendor/bin/phpunit -c phpunit/Translation.xml
```

The package versions match `.github/actions/load-fhir-profiles/action.yaml`; the source paths
and directions are defined in `phpunit/config.php`. This target does not require the US Core
profile dependency set or a live FHIR server.

Coverage includes chained Patient translation, date precision, exact Coding version matching,
mapped target versions, and package-backed intermediate routes. It also covers missing-field
policies, xver emission/unfolding and longer round trips, decimal JSON representation, and
custom translators/metadata factories. Builder tests cover conditional/product exclusion,
R4 `equal` mappings, version-aware map merging, and ambiguous shortest-route rejection.

After a successful generation for this target, run a focused subset without regenerating:

```bash
PHPFHIR_TEST_SKIP_GENERATE=true vendor/bin/phpunit -c phpunit/Translation.xml \
    --filter 'CodeMappingTranslationTest|XverExtensionEmissionTest|XverExtensionUnfoldingTest'
```

Do not skip generation after changing templates, packages, or selected versions, or after another
test target has rewritten `output/`: its version registry and hop maps may differ. These targets
share output paths and should not regenerate them concurrently.

---

## Integration / Server Tests

Resource types include serialization tests that can optionally run against a live FHIR server.
The test server companion project is:
**[dcarbone/php-fhir-test](https://github.com/dcarbone/php-fhir-test)**

Set the following environment variable to enable server tests:

```bash
export PHPFHIR_TEST_SERVER_ADDR=http://localhost:8080/fhir
```

When this variable is unset, server-dependent assertions are skipped.

---

## Test Resource Downloads

Some tests download real FHIR example bundles.  The download directory can be controlled via:

```bash
export PHPFHIR_TEST_RESOURCE_DOWNLOAD_DIR=/path/to/cache
```

---

**Next:** [Contributing →](./Contributing)
