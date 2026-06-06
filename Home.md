Welcome to the brapi-schema-tools wiki!

The Java BrAPI Schema Tools validate the BrAPI JSON Schema and generate a wide range of artifacts from it, including:

* OpenAPI specification (YAML or JSON, single file or per-module)
* GraphQL schema (IDL or introspection JSON)
* OWL semantic model (Turtle)
* Markdown documentation
* Excel (`.xlsx`) workbook
* SQL `CREATE TABLE` DDL (ANSI)
* R client (R6)
* Python client (with optional Jupyter notebooks)

You can either invoke the Java code directly or use the [Command Line Interface](CommandLineInterface).

The tool also supports

* [comparing](CommandLineInterface#compare) two OpenAPI specifications and producing a change report,
* [analysing](CommandLineInterface#analyse) a live BrAPI server and producing an Excel report of endpoint conformance,
* generating Markdown descriptions [from a live GraphQL endpoint](CommandLineInterface#markdown), and
* generating JSON example documents [from tabular data](CommandLineInterface#examples).

## Customisation

Generation is driven by two YAML/JSON inputs:

* an [options](GenerateOptions) file (`-o`) — controls *how* artifacts are generated (endpoint shapes, naming conventions, paging, link styles, ...);
* a [metadata](GenerateMetadata) file (`-m`) — supplies *content* metadata (titles, versions, namespaces, file prefixes, per-operation overrides).

Inside each JSON Schema the optional [brapi-metadata](BrAPIMetadata) block annotates types and properties with BrAPI-specific semantics that all generators consume.

Comparison is also configurable via a [compare options](CompareOptions) file.
