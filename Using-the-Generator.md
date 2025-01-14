The only supported mechanisms to use this library are "standalone" and "composer dependency".  Both require the following:

1. PHP 8.1 or newer.
1. [composer](https://getcomposer.org/).
1. Extracted FHIR version schema(s).

## Preparing FHIR Version Schemas

You will need to download and extract the desired FHIR schema XSD's yourself prior to using this library.  You can find the complete list of schemas here: [hl7.org/fhir/history.html](hl7.org/fhir/history.html)

### FHIR Version Schema Quick Links

| Version         | Documentation                         | Schema Download                                 |
|-----------------|---------------------------------------|-------------------------------------------------|
| DSTU1 (v0.0.82) | https://hl7.org/fhir/DSTU1/index.html | https://hl7.org/fhir/DSTU1/fhir-all-xsd.zip     |
| DSTU2 (v1.0.2)  | https://hl7.org/fhir/DSTU2/index.html | https://hl7.org/fhir/DSTU2/fhir-codegen-xsd.zip |
| STU3  (v3.0.2)  | https://hl7.org/fhir/STU3/index.html  | https://hl7.org/fhir/STU3/fhir-codegen-xsd.zip  |
| R4    (v4.0.1)  | https://hl7.org/fhir/R4/index.html    | http://hl7.org/fhir/R4/fhir-codegen-xsd.zip     |
| R4B   (v4.3.0)  | https://hl7.org/fhir/R4B/index.html   | http://hl7.org/fhir/R4B/fhir-codegen-xsd.zip    |

You can include as many versions as you wish when running the generator, including multiple copies of the same version with different configuration / naming, if you wish.

Once you have downloaded your desired version(s), extract each version's `.xsd` files into a separate directory.

**NOTE**: The files must be located in the ROOT of the directory, the generator _does not_ recurse into sub-directories to find `.xsd` files.

# Standalone Usage



