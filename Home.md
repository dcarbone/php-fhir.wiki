# php-fhir

**Tools for generating PHP classes from the [HL7 FHIR](https://hl7.org/fhir/) specification.**

php-fhir reads FHIR XSD schema files and produces a fully-typed PHP library complete with models, (un)serialization, validation, and a FHIR REST client — ready to drop into any PHP 8.1+ project.

The generated core also includes a beta cross-version translation API, with optional local HL7
code mappings and xver extension round trips. See [Cross-Version Translation](./Cross-Version-Translation)
for examples and the limits of this non-lossless conversion.

## Pre-generated Code

If you don't need to customise the generation process and just want usable FHIR models, grab the
pre-built package:
**[dcarbone/php-fhir-generated](https://github.com/dcarbone/php-fhir-generated)**

## Support Matrix

| PHPFHIR Version | PHP Versions  | FHIR Versions                                      | Supported |
|-----------------|---------------|-----------------------------------------------------|-----------|
| v4              | >= 8.1        | DSTU1, DSTU2, STU3, R4, R4B, R5                   | **Yes**   |
| v3              | >= 8.1, < 8.5 | DSTU1, DSTU2, STU3, R4, R4B, R5                    | No        |
| v2              | 5.4–7.4       | DSTU1, DSTU2, STU3, R4                             | No        |

R6 pre-release metadata is recognized, but R6 generation is not included in the default configuration
or the generated-package release workflow yet.

## Wiki Contents

| Page                                                 | Description                                                   |
|------------------------------------------------------|---------------------------------------------------------------|
| [Getting Started](./Getting-Started)                 | Prerequisites, installation, and downloading FHIR schemas     |
| [CLI Usage](./CLI-Usage)                             | Running the generator from the command line                   |
| [Configuration Reference](./Configuration-Reference) | All `Config` and `VersionConfig` options                      |
| [Architecture](./Architecture)                       | How the generator pipeline works internally                   |
| [Profiles](./Profiles)                               | Generating classes for FHIR profiles such as US Core          |
| [Generated Code](./Generated-Code)                   | Understanding the output: namespaces, types, client, encoding |
| [Cross-Version Translation](./Cross-Version-Translation) | Beta translation, code mapping, xver round trips, and custom translators |
| [Testing](./Testing)                                 | Running tests on the generator and on generated code          |
| [Contributing](./Contributing)                       | Developer workflow and code-style notes                       |

## Quick Links

* **Source:** <https://github.com/dcarbone/php-fhir>
* **Generated code:** <https://github.com/dcarbone/php-fhir-generated>
* **FHIR specification:** <https://hl7.org/fhir/>
* **License:** Apache-2.0
