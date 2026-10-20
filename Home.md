# php-fhir

**Tools for generating PHP classes from the [HL7 FHIR](https://hl7.org/fhir/) specification.**

php-fhir reads FHIR XSD schema files and produces a fully-typed PHP library complete with models, (un)serialization, validation, and a FHIR REST client — ready to drop into any PHP 8.1+ project.

## Pre-generated Code

If you don't need to customise the generation process and just want usable FHIR models, grab the
pre-built package:
**[dcarbone/php-fhir-generated](https://github.com/dcarbone/php-fhir-generated)**

## Support Matrix

| PHPFHIR Version | PHP Versions  | FHIR Versions                                      | Supported |
|-----------------|---------------|-----------------------------------------------------|-----------|
| v4              | >= 8.1        | DSTU1, DSTU2, STU3, R4, R4B, R5, R6 (pre-release)  | **Yes**   |
| v3              | >= 8.1, < 8.5 | DSTU1, DSTU2, STU3, R4, R4B, R5                    | No        |
| v2              | 5.4–7.4       | DSTU1, DSTU2, STU3, R4                             | No        |

## Wiki Contents

| Page                                                 | Description                                                   |
|------------------------------------------------------|---------------------------------------------------------------|
| [Getting Started](./Getting-Started)                 | Prerequisites, installation, and downloading FHIR schemas     |
| [CLI Usage](./CLI-Usage)                             | Running the generator from the command line                   |
| [Configuration Reference](./Configuration-Reference) | All `Config` and `VersionConfig` options                      |
| [Architecture](./Architecture)                       | How the generator pipeline works internally                   |
| [Profiles](./Profiles)                               | Generating classes for FHIR profiles such as US Core          |
| [Generated Code](./Generated-Code)                   | Understanding the output: namespaces, types, client, encoding |
| [Testing](./Testing)                                 | Running tests on the generator and on generated code          |
| [Contributing](./Contributing)                       | Developer workflow and code-style notes                       |

## Quick Links

* **Source:** <https://github.com/dcarbone/php-fhir>
* **Generated code:** <https://github.com/dcarbone/php-fhir-generated>
* **FHIR specification:** <https://hl7.org/fhir/>
* **License:** Apache-2.0
