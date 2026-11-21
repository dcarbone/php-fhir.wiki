# CLI Usage

php-fhir ships with a shell helper script at `bin/generate.sh` that wraps `bin/generate.php`.
It handles configuration file discovery, flag parsing, optional logging, and code generation in one
invocation.

## Basic Usage

```bash
./bin/generate.sh
```

By default, the script looks for a configuration file at `bin/config.php`. If found, it generates
the shared core, all configured versions, configured profile classes, and tests when `testsPath` is
set.

## Flags

| Flag                 | Description                                                                                                                         | Example                                    |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|
| `--help`             | Print help text and exit.                                                                                                           | `./bin/generate.sh --help`                 |
| `--config <path>`    | Path to configuration file. Overrides env and default.                                                                              | `./bin/generate.sh --config my-config.php` |
| `--versions <list>`  | Comma-separated list of version names to generate. Others are skipped.                                                              | `./bin/generate.sh --versions STU3,R4`     |
| `--onlyCore`         | Generate only the shared core classes (interfaces, traits, enums, client, encoding, etc.); profiles and version classes are skipped. Mutually exclusive with `--onlyLibrary`. | `./bin/generate.sh --onlyCore`             |
| `--onlyLibrary`      | Generate per-version library classes (types, type maps, etc.); configured profiles are also generated unless `--noProfiles` is used. Mutually exclusive with `--onlyCore`. | `./bin/generate.sh --onlyLibrary`          |
| `--logLevel <level>` | Set log verbosity. Accepts any PSR-3 level (`debug`, `info`, `warning`, `error`, …). Default: `warning`.                            | `./bin/generate.sh --logLevel debug`       |
| `--profiles`         | Require profile class generation for the selected versions; fails if none have profile packages configured. See [Profiles](./Profiles). | `./bin/generate.sh --profiles`             |
| `--noProfiles`       | Skip profile class generation even if configured. Mutually exclusive with the other profile flags.                                  | `./bin/generate.sh --noProfiles`           |
| `--onlyProfiles`     | Generate only profile classes. Mutually exclusive with `--onlyCore` and `--onlyLibrary`.                                            | `./bin/generate.sh --onlyProfiles --versions R4` |
| `--profilePackages <list>` | Comma-separated profile package names to limit profile generation to.                                                         | `./bin/generate.sh --profilePackages hl7.fhir.us.core` |

Flags accept both `--flag value` and `--flag=value` syntax.

When changing the selected versions or top-level `translationPackages`, regenerate shared core
and version code together. `--onlyLibrary` does not refresh the translation registries or hop maps;
`--onlyCore` has no selected version types from which to build them.

## Configuration File Discovery

The script resolves the config file using the **first match** from:

1. `--config` CLI flag.
2. The `PHPFHIR_GENERATE_CONFIG_FILE` environment variable.
3. The default path `bin/config.php`.

If none of these yield a readable file, the script prints an error with instructions and an example
config, then exits.

## Default Configuration File

The built-in `bin/config.php` generates all six supported FHIR versions using schemas from the
`input/` directory and writes output to `output/`. It also configures R4 profile packages; the
excerpt below shows the version list, while the [Profiles](./Profiles) page covers that configuration:

```php
return [
    'libraryPath'             => __DIR__ . '/../output/src',
    'libraryNamespacePrefix'  => '\\DCarbone\\PHPFHIRGenerated',
    'testsPath'               => __DIR__ . '/../output/tests',
    'testsNamespacePrefix'    => '\\Tests',
    'versions' => [
        ['name' => 'DSTU1', 'schemaPath' => __DIR__ . '/../input/DSTU1'],
        ['name' => 'DSTU2', 'schemaPath' => __DIR__ . '/../input/DSTU2'],
        ['name' => 'STU3',  'schemaPath' => __DIR__ . '/../input/STU3'],
        ['name' => 'R4',    'schemaPath' => __DIR__ . '/../input/R4'],
        ['name' => 'R4B',   'schemaPath' => __DIR__ . '/../input/R4B'],
        ['name' => 'R5',    'schemaPath' => __DIR__ . '/../input/R5'],
    ],
];
```

The default xver profile dependency does not enable code mapping or xver emission at runtime.
Configure top-level `translationPackages` separately; see
[Cross-Version Translation](./Cross-Version-Translation#configure-local-xver-packages).

## Logging

If [Monolog](https://github.com/Seldaek/monolog) is installed (it's a dev-dependency), the script
automatically creates a console logger at the requested level.  Otherwise a `NullLogger` is used.

Typical invocation for verbose output:

```bash
./bin/generate.sh --logLevel info
```

## Examples

Generate only R4 with debug logging:

```bash
./bin/generate.sh --versions R4 --logLevel debug
```

Generate only the shared core (no FHIR version types):

```bash
./bin/generate.sh --onlyCore
```

Generate R4 and R5 using a custom config:

```bash
./bin/generate.sh --config /path/to/my-config.php --versions R4,R5
```

---

**Next:** [Configuration Reference →](./Configuration-Reference)
