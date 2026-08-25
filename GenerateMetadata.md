# Generate Metadata

The `generate` sub-command optionally accepts a metadata file via `-m`/`--metadata`. Metadata supplies *content* values that vary by deployment — titles, versions, namespaces, file prefixes and per-operation overrides — and is loaded on top of the language-specific defaults shipped inside the JAR.

Each output language reads its own metadata file. The file format is YAML or JSON.

> **Metadata vs. Options vs. `brapi-metadata`**
>
> * **Options** ([GenerateOptions](GenerateOptions)) control *how* generation works (endpoint shapes, naming conventions, paging).
> * **Metadata** (this page) supplies *content* (titles, versions, namespaces, paths).
> * **[brapi-metadata](BrAPIMetadata)** is the block embedded *inside each JSON Schema* that flags primary models, requests, parameters, action properties, token pagination, etc.

## OpenAPI

Defaults: [`openapi-metadata.yaml`](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-metadata.yaml).

```yaml
title: BrAPI
version: 3.0.1
titleFor:
    BrAPI-Core: BrAPI-Core
    BrAPI-Germplasm: BrAPI-Germplasm
    BrAPI-Phenotyping: BrAPI-Phenotyping
    BrAPI-Genotyping: BrAPI-Genotyping
```

| Key | Type | Description |
| --- | --- | --- |
| `title` | string | OpenAPI `info.title` for the combined specification. |
| `version` | string | OpenAPI `info.version`. |
| `titleFor` | map<module,string> | When generating per-module specs (`-y`), the `info.title` to use for each module. |

Per-operation metadata (summary, description, tags, response examples) can also be supplied via additional keys consumed by the OpenAPI generator (`getWithId`, `get`, `post`, `put`, `delete`, `search`). These keys mirror the [Options](GenerateOptions#endpoint-and-action-options-openapi) structure but carry content rather than configuration; in practice most projects only set `title`, `version` and `titleFor` here and leave operation-level text to be generated from the schema descriptions.

## GraphQL

Defaults: [`graphql-metadata.yaml`](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/graphql-metadata.yaml).

```yaml
title: BrAPI
version: 0.0.0
```

| Key | Type | Description |
| --- | --- | --- |
| `title` | string | Title injected as a schema-level comment. |
| `version` | string | Schema version injected as a schema-level comment. |

## OWL / Ont Model

Defaults: [`ont-model-metadata.yaml`](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/ont-model-metadata.yaml).

```yaml
namespace: http://brapi.org
language: en
```

| Key | Type | Description |
| --- | --- | --- |
| `namespace` | string (URI) | Base namespace IRI for the generated ontology. Class and property IRIs are minted under this namespace. |
| `language` | string | RDF language tag applied to `rdfs:label` and `rdfs:comment` values. |

## SQL

Defaults: [`sql-metadata.yaml`](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-metadata.yaml).

```yaml
tablePrefix: brapi_
```

| Key | Type | Description |
| --- | --- | --- |
| `tablePrefix` | string | String prepended to every generated table name (e.g. `brapi_germplasm`). Set to the empty string to disable. |

## R

Defaults: [`r-metadata.yaml`](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/r-metadata.yaml).

```yaml
filePrefix: generated_
```

| Key | Type | Description |
| --- | --- | --- |
| `filePrefix` | string | String prepended to every generated `.R` file name. |

## Python

Defaults: [`python-metadata.yaml`](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/python-metadata.yaml).

```yaml
filePrefix: generated_
commonDirectory: src/brapi
entitiesDirectory: src/brapi/entities
notebooksDirectory: notebooks
```

| Key | Type | Description |
| --- | --- | --- |
| `filePrefix` | string | String prepended to every generated `.py` file name. |
| `commonDirectory` | string | Sub-directory (relative to the output directory) into which common/shared modules are written. |
| `entitiesDirectory` | string | Sub-directory into which one module per entity is written. |
| `notebooksDirectory` | string | Sub-directory into which Jupyter notebooks are written when notebook generation is enabled in [options](GenerateOptions#python). |

## Markdown / XLSX

These generators do not currently consume a metadata file; all their content is taken from the schema descriptions and their [Options](GenerateOptions#markdown) file.
