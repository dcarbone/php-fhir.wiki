This page describes the configuration options for the code generator itself.

| Option          | Type     | Description |
|-----------------|----------|-------------|
| `outputPath`    | boolean  | (Required) Root output directory for all generated code. |
| `rootNamespace` | boolean  | (Required) Root namespace for all generated code. |
| `versions`      | iterable | (Required) Configuration of each version you wish to generate |
| `libxmlOpts`    | int      | (Optional) Option mask of [libxml options](https://www.php.net/manual/en/libxml.constants.php) to use when parsing version schema `.xsd` files. |

# Version Configuration

The `versions` configuration key must be defined as either an array of associative arrays, or an array of objects.

## Version Configuration Options

These options are used when generating code for a particular FHIR version.

| Option          | Type   | Description |
|-----------------|--------|-------------|
| `name`          | string | (Required) Unique name for version. |
| `namespace`     | string | (Required) Namespace for version.  This is nested UNDER the `rootNamespace` value. |
| `schemaPath`    | string | (Required) Fully qualified path to directory containing version schema `.xsd` files.  The generator does NOT recurse into sub-directories. |
| `defaultConfig` | object | (Optional) Default configuration options for the generated code.  These options may be overridden at runtime. |

## Version Default Configuration Options

These options are set as the defaults for a particular generated version's code.  They may be overridden at runtime when using the code.

| Option              | Type   | Description |
|---------------------|--------|-------------|
| `unserializeConfig` | object | (Optional) Configuration to use when unserializing from JSON or XML into modeled types. |
| `serializeConfig`   | object | (Optional) Configuration to use when serializing from modeled types into JSON or XML. |
