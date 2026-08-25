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

* [comparing](CommandLineInterface#compare) two OpenAPI specifications and producing a change report (with nullable/`$ref`/`allOf` normalisation so equivalent encodings do not produce false diffs),
* [analysing](CommandLineInterface#analyse) a live BrAPI server and producing an Excel report of endpoint conformance,
* generating Markdown descriptions [from a live GraphQL endpoint](CommandLineInterface#markdown), and
* generating JSON example documents [from tabular data](CommandLineInterface#examples).

## Customisation

Generation is driven by two YAML/JSON inputs:

* an [options](GenerateOptions) file (`-o`) — controls *how* artifacts are generated (endpoint shapes, naming conventions, paging, link styles, response-only embeds, ...);
* a [metadata](GenerateMetadata) file (`-m`) — supplies *content* metadata (titles, versions, namespaces, file prefixes, per-operation overrides).

Inside each JSON Schema the optional [brapi-metadata](BrAPIMetadata) block annotates types and properties with BrAPI-specific semantics that all generators consume (primary models, requests, action properties, token pagination, ...).

Comparison is also configurable via a [compare options](CompareOptions) file.

## Recent capability highlights

These features were added after the previous full wiki rewrite. See [GenerateOptions](GenerateOptions), [CompareOptions](CompareOptions) and [BrAPIMetadata](BrAPIMetadata) for full detail.

* **OpenAPI endpoint family**: action endpoints, table / search-table endpoints, bulk delete, single+bulk PUT (`singleAlsoFor`), nested collection page tokens (`get.subPathPagedToken`).
* **Request / response shaping**: exclude properties from NewRequest schemas (`propertyFromSchemaFor`), embed properties only on GET-by-ID or PUT responses (`embeddedResponsePropertiesFor`), optional IDs on embedded primary models (`embeddedPrimaryIdOptionalFor`).
* **Nullability**: nullable many-to-one primary refs project as `*DbId` / `*Name` links; list GET query parameters strip nullability; comparator normalises equivalent nullable `$ref` encodings.
* **Pagination metadata**: `brapi-metadata.tokenPagination` and list `pagedToken` drive `metadataTokenPagination` wrappers.
* **Markdown class filters**: opt-in generation for interface / response / request / parameter classes.
