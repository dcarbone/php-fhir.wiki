This page describes the configuration options for the code generator itself.

| Option          | Type     | Description |
|-----------------|----------|-------------|
| `outputPath`    | boolean  | (Required) Root output directory for all generated code. |
| `rootNamespace` | boolean  | (Required) Root namespace for all generated code. |
| `versions`      | iterable | (Required) Configuration of each version you wish to generate |
| `libxmlOpts`    | int      | (Optional) Option mask of [libxml options](https://www.php.net/manual/en/libxml.constants.php) to use when parsing version schema `.xsd` files. |