# Options

These are the configuration options available when generating code using the Builder

| Option                    | Type                       | Description                                                                                                                                     |
|---------------------------|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| `libraryPath`             | string                     | (Required) Output directory for generated Library code.                                                                                         |
| `versions`                | iterable of assoc. arrays  | (Required) Configuration of each version you wish to generate.  See [Version Configuration](#version-configuration) for details.                |
| `libraryNamespacePrefix`  | string                     | (Optional) Namespace prefix for the generated library.                                                                                          |
| `librarySchemaLibxmlOpts` | integer                    | (Optional) Option mask of [libxml options](https://www.php.net/manual/en/libxml.constants.php) to use when parsing version schema `.xsd` files. |
| `testsPath`               | string                     | (Optional) Output directory for generated Test code.  Leaving this blank will disable test generation.                                          |
| `testsNamespacePrefix`    | string                     | (Optional) Namespace prefix for generated tests.                                                                                                |
| `logger`                  | `\Psr\Log\LoggerInterface` | (Optional) Instance of `\Psr\Log\LoggerInterface` logger to use.  If not defined, logging will be silenced.                                     |

# Version Configuration

The `versions` configuration key must be defined as either an array of associative arrays, or an array of objects.

## Options

These options are used when generating code for a particular FHIR version.

| Option          | Type         | Description                                                                                                                                                        |
|-----------------|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`          | string       | (Required) Unique name for version.  By default this is also used as the version's namespace, but you may override this with the `namespace` option.               |
| `schemaPath`    | string       | (Required) Fully qualified path to directory containing version schema `.xsd` files.  The generator does NOT recurse into sub-directories.                         |
| `namespace`     | string       | (Optional) Namespace for version.  This is nested under the `$rootNamespace\\Versions`.  If not set, `name` value will be used if it is a valid PHP namespace key. |
| `defaultConfig` | assoc. array | (Optional) Default configuration options for the generated code.  These options may be overridden at runtime.                                                      |

## Default Configuration

These options are set as the defaults for a particular generated version's code.  They may be overridden at runtime when using the code.

| Option              | Type         | Description                                                                             |
|---------------------|--------------|-----------------------------------------------------------------------------------------|
| `unserializeConfig` | assoc. array | (Optional) Configuration to use when unserializing from JSON or XML into modeled types. |
| `serializeConfig`   | assoc. array | (Optional) Configuration to use when serializing from modeled types into JSON or XML.   |

### Unserialization Options

These are the default options that the generated code for a given version will use when unserializing from XML or JSON.  You may override these values at runtime.

| Option               | Type    | Description                                                                                                                                                                         |
|----------------------|---------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `libxmlOpts`         | integer | (Optional) Option mask of [libxml options](https://www.php.net/manual/en/libxml.constants.php) to use when unserializing types from XML. Mutually exclusive with `libxmlOptMask`.   |
| `libxmlOptMask`      | string  | (Optional) String value of [libxml options](https://www.php.net/manual/en/libxml.constants.php).  Can result in "prettier" generated output.  Mutually exclusive with `libxmlOpts`. |
| `jsonDecodeMaxDepth` | integer | (Optional) Maximum depth to decode JSON objects.  Defaults to language default.                                                                                                     |
| `jsonDecodeOpts`     | integer | (Optional) Option mask of [json options](https://www.php.net/manual/en/json.constants.php) to use when decoding JSON.  Mutually exclusive with `jsonDecodeOptMask`.                 |
| `jsonDecodeOptMask`  | string  | (Optional) String value of [json options](https://www.php.net/manual/en/json.constants.php).  Can result in "prettier" generated output.  Mutually exclusive with `jsonDecodeOpts`. | 

### Serialization Options

These options are set as the defaults for a particular generated version's code.  They may be overridden at runtime when using the code.

| Option                | Type    | Description                                                                                                                                                                                  |
|-----------------------|---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `overrideSourceXMLNS` | boolean | (Optional) If true, will override the XMLNS parsed from the source when unserializing XML with the value provided to `rootXMLNS`.                                                            |
| `rootXMLNS`           | string  | (Optional) XMLNS value to use when serializing to XML. Will always be used if source did not contain XMLNS, or if `overrideSourceXMLNS` is true.  Required if `overrideSourceXMLNS` is true. |
| `xhtmlLibOpts`        | integer | (Optional) Option mask of [libxml options](https://www.php.net/manual/en/libxml.constants.php) to use when encoding fields with the XHTML type.                                              |

# Example

There are two primary ways to construct a Config object:

## Config with Parameters

The below example configuration assumes you wish to generate code for FHIR [R4](https://www.hl7.org/fhir/R4/) and 
FHIR [R5](https://www.hl7.org/fhir/R5/).

```php
<?php

use DCarbone\PHPFHIR\Config;
use DCarbone\PHPFHIR\Config\VersionConfig;

$config = new Config(
    libraryPath: 'destination path for generated library code',
    libraryNamespacePrefix: '\\Your\\Desired\\Library\\Namespace',
    
    // if you wish for tests to be generated, as well:
    // testsPath: 'destination path for generated tests code',
    // testNamespacePrefix: '\\Tests\\',
    
    // if you wish to have the builder produce logs:
    // logger: new \DCarbone\PHPFHIR\Logger( any PSR logger instance),
    
    // "versions" is required, with each value being either a valid version configuration map or an instance
    // of VersionConfig:  
    versions: [
        [
            'name' => 'R4',
            'schemaPath' => 'path to extracted .xsd R4 version schema files',
            
            // if this version is intended to be used against a server with some esoteric requirements, you can
            // alter the default configuration for the generated code by providing a "defaultConfig" key:
            // 'defaultConfig' => ['unserializeConfig' => [], 'serializeConfig' => []],
        ],
        new VersionConfig(
            name: 'R5',
            schemaPath: 'path to extracted .xsd R5 version schema files',
        ),
    ]
);

// from here, you may provide the config instance to a builder for generation:

// $builder = new Builder($config);
// $builder->render();
```
