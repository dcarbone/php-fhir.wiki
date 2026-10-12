# Testing

php-fhir has two layers of tests:

1. **Generator tests** — unit tests for the generator itself (the `src/` code).
2. **Generated code tests** — PHPUnit tests produced _by_ the generator alongside the FHIR type
   classes.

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

## Serialization Benchmarks

The `benchmarks/` directory contains a harness that measures unserialization **and** serialization time and memory (PHP
peak, retained, and OS peak RSS) for each registered *strategy*: `decode` (SimpleXML/`json_decode` only, a lower bound),
`tree` (the current `ResourceParser` unserialization path) and `serialize` (`xmlSerialize()` / `json_encode()` of an
already unserialized Bundle; building the Bundle is setup and is not measured).  Each runs against large synthetic Bundles built from committed sample resources in
`benchmarks/fixtures/<version>`.  Each measurement runs in an isolated process after a warm-up that loads every
sample type, so class loading is not counted.

```bash
# Requires generated code for the version (see above)
php benchmarks/run.php --version=STU3 --sizes=200,1000 --iterations=3

# Compare against an earlier run
php benchmarks/run.php --version=STU3 --save=/tmp/before.json
php benchmarks/run.php --version=STU3 --compare=/tmp/before.json

# Add a new strategy: register it in strategies() in benchmarks/lib.php, then:
php benchmarks/run.php --list
```

**Regression tests.**  PHP-allocator memory is deterministic for a given PHP minor version, so the `Benchmarks` PHPUnit
suite compares it against committed baselines in `benchmarks/baselines/<version>-php<major.minor>.json` and fails when
peak or retained memory grows more than 5% (override with `PHPFHIR_BENCH_TOLERANCE`).  Improvements never fail.  Time is
deliberately not asserted.

```bash
PHPFHIR_TEST_TARGET=STU3 vendor/bin/phpunit -c phpunit/Benchmarks.xml

# Accept an intentional change (or lock in an improvement)
php benchmarks/run.php --version=STU3 --sizes=200,1000 --iterations=3 --update-baseline
```

If no baseline exists for the current version / PHP minor, the test is skipped.

**Trends.**  The `Benchmarks` GitHub workflow records every metric (including time) with
[github-action-benchmark](https://github.com/benchmark-action/github-action-benchmark) on each push to `main` and
comments on pull requests that regress more than 150% against the previous `main` result.

**Versions.**  The harness supports every version from DSTU2 onward (DSTU2, STU3, R4, R4B, R5).  The `Benchmarks` workflow
runs each on PHP 8.3.  It generates the code and runs `composer rector:generated` before measuring, so the benchmarks
measure the same code that is released to `dcarbone/php-fhir-generated`.  Baselines currently exist for PHP 8.3 only;
add other minors with `--update-baseline` on that PHP version.

**Fixtures.**  Fixtures in `benchmarks/fixtures/<version>` are committed on purpose: a fixed input is what makes baselines
comparable over time.  They are `<Name>.xml` / `<Name>.json` pairs, one per resource type, up to 100 KB each.  To
(re)build them, point `--samples` at a directory of HL7 examples and export:

```bash
# Files named <Name>-v<release>.{xml,json} (DSTU2, STU3)
php benchmarks/run.php --version=STU3 --samples=tmp/fhir_test_resources --export-fixtures

# Official examples.zip contents (R4, R4B, R5): XML names carry "(id)" suffixes that do not pair with JSON,
# so use --no-suffix; the JSON side is derived from the XML via the generated types
php benchmarks/run.php --version=R5 --samples=tmp/ex/R5-xml --no-suffix --export-fixtures

# Optional: cap per-sample size (default for export is 100000 bytes)
php benchmarks/run.php --version=R5 --samples=tmp/ex/R5-xml --no-suffix --export-fixtures --max-sample-bytes=50000
```

Bundles in the examples are unwrapped into individual resources (nested Bundles are skipped), a sample available in only
one format is converted to the other via the generated types, and one sample is kept per resource type.  Always
regenerate the version's baseline after changing fixtures; the test compares input sizes and fails on drift.

---

## Test Resource Downloads

Some tests download real FHIR example bundles.  The download directory can be controlled via:

```bash
export PHPFHIR_TEST_RESOURCE_DOWNLOAD_DIR=/path/to/cache
```

---

**Next:** [Contributing →](./Contributing)
