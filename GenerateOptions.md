# Generate Options

The `generate` sub-command accepts a YAML or JSON options file via `-o`/`--options`. The file is loaded *on top of* the defaults shipped inside the JAR for the chosen language, so you only need to supply the values you want to change.

| Language | `-l` value | Defaults file |
| --- | --- | --- |
| OpenAPI (YAML & JSON) | `OPEN_API`, `OPEN_API_JSON` | [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| GraphQL | `GRAPHQL`, `GRAPHQL_INTROSPECTION` | [graphql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/graphql-options.yaml) |
| OWL | `OWL` | [ont-model-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/ont-model-options.yaml) |
| Markdown | `MARKDOWN` | [markdown-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/markdown-options.yaml) |
| Excel (XLSX) | `XLSX` | [xlsx-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/xlsx-options.yaml) |
| SQL | `SQL` | [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
| R | `R6` | [r-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/r-options.yaml) |
| Python | `PYTHON` | [python-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/python-options.yaml) |

Two conventions are used throughout:

* Keys ending in `For` (e.g. `generateFor`, `paged`, `pathItemNameFor`) take a map keyed by **primary model name**. The map override only applies to those keys; all others fall back to the top-level default.
* Keys whose name is a `*Format` string take a Java [`String.format`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Formatter.html#syntax) template applied to the type/property name (and sometimes the action name).

---

## OpenAPI

The OpenAPI options are the richest of all generators. The top-level structure is:

```yaml
generate: true
descriptionFormat: TODO Description for %s
supplementalSpecification: ''
supplementalSpecificationFor: { ... }
separateByModule: true

# Naming
generateNewRequest: true
generateNewRequestFor: { ... }
newRequestNameFormat:           "%sNewRequest"
singleResponseNameFormat:       "%sSingleResponse"
listResponseNameFormat:         "%sListResponse"
searchRequestNameFormat:        "%sSearchRequest"
tableNameFormat:                "%sTable"
tableResponseNameFormat:        "%sTableResponse"
searchTableResponseNameFormat:  "%sTableResponse"

pluralFor:           { AlleleMatrix: AlleleMatrix }
pathItemNameFor:     { ... }       # type -> path
pathItemNameForProperty: { ... }   # type -> property -> path
tagFor:              { ... }

# Endpoints
getWithId:   { ... }
get:         { ... }
search:      { ... }
table:       { ... }
searchTable: { ... }
actions:     { ... }
post:        { ... }
put:         { ... }
delete:      { ... }

# Properties
properties: { ... }

# Vocabularies and media types
controlledVocabulary: { ... }
defaultMediaType: application/json
mediaTypeForProperty: { ... }
```

### Top-level keys

| Key | Type | Description |
| --- | --- | --- |
| `generate` | bool | Master switch. `false` disables OpenAPI generation entirely. |
| `descriptionFormat` | format string | Fallback description used when a schema description is missing. |
| `supplementalSpecification` | path | Optional OpenAPI YAML file whose content is merged into the generated specification. |
| `supplementalSpecificationFor` | map<module,path> | Per-module supplemental files (used when `separateByModule` is `true`). |
| `separateByModule` | bool | When `true` and `-y` is passed, emit one specification per BrAPI module. |
| `generateNewRequest` | bool | Generate a `*NewRequest` schema for POST bodies derived from each primary model. |
| `generateNewRequestFor` | map<type,bool> | Per-type override for `generateNewRequest`. |
| `newRequestNameFormat` | format | Name of the generated "create" request schema. |
| `singleResponseNameFormat` | format | Name of the single-object response wrapper. |
| `listResponseNameFormat` | format | Name of the list response wrapper. |
| `searchRequestNameFormat` | format | Name of the search request schema. |
| `tableNameFormat` | format | Name of the row type used in `/table` responses. |
| `tableResponseNameFormat` | format | Name of the table response wrapper. |
| `searchTableResponseNameFormat` | format | Name of the search-table response wrapper. |
| `pluralFor` | map<type,string> | Plural override for types whose plural cannot be inferred. |
| `pathItemNameFor` | map<type,string> | Path item path override (e.g. `GenomeMap` → `/maps`). |
| `pathItemNameForProperty` | map<type,map<property,string>> | Path overrides for sub-property endpoints (e.g. `/attributes/categories`). |
| `tagFor` | map<type,string> | OpenAPI tag override (e.g. group `BreedingMethod` under tag `Germplasm`). |
| `defaultMediaType` | string | Default `Content-Type` for response bodies. |
| `mediaTypeForProperty` | map<type,map<property,mediaType>> | Override the media type for specific properties (e.g. `Image.imageContent` → `image/*`). |

### Endpoint and action options (OpenAPI)

Each of these blocks supports a common base — `generate` (bool), `generateFor` (per-type override), `summaryFormat`, `descriptionFormat`, `addNotFoundResponse` — plus the additional fields listed below.

#### `getWithId` — `GET /{entity}/{id}`

| Field | Type | Description |
| --- | --- | --- |
| (base) | | Generate, generateFor, summaryFormat, descriptionFormat, addNotFoundResponse |

#### `get` — `GET /{entity}` (filtered list)

| Field | Type | Description |
| --- | --- | --- |
| `list` | bool | Wrap responses in a list response object. |
| `listFor` | map<type,bool> | Per-type list override. |
| `pagedDefault` | bool | Whether the list is paged by default. |
| `paged` | map<type,bool> | Per-type paging override. |
| `pagedTokenDefault` | bool | Whether to use token-based paging by default. |
| `pagedToken` | map<type,bool> | Per-type token-paging override. |
| `inputFor` | map<type,bool> | Whether to expose request fields as URL query parameters. |
| `propertiesFromRequest` | bool | Convert fields on the corresponding `*Request` schema into query parameters. |
| `propertyFromRequestFor` | map<type,map<property,bool>> | Per-property override for `propertiesFromRequest`. |
| `addNotFoundResponseForSingleFor` | map<type,bool> | Add a 404 response for the singular sub-form (e.g. `GET /pedigree`). |

#### `search` — `POST /search/{entity}` + `GET /search/{entity}/{id}`

| Field | Type | Description |
| --- | --- | --- |
| `pathFormat` | format | URL template (default `/search%s`). |
| `searchIdFieldName` | string | Name of the deferred-result id field (default `searchResultsDbId`). |
| `submitDescriptionFormat` | format | Description of the `POST /search/...` operation. |
| `retrieveDescriptionFormat` | format | Description of the `GET /search/.../{id}` operation. |
| `list`, `listFor`, `pagedDefault`, `paged`, `pagedTokenDefault`, `pagedToken`, `propertiesFromRequest`, `propertyFromRequestFor` | | Same semantics as `get`. |

#### `table` — `GET /{entity}/table`

| Field | Type | Description |
| --- | --- | --- |
| `pathFormat` | format | URL template (default `%s/table`). |
| `pagedDefault` / `pagedTokenDefault` | bool | Paging defaults for the table endpoint. |
| `propertiesFromRequest`, `propertyFromRequestFor` | | As in `get`. |
| `propertyTypeOverrideFor` | map<type,map<property,jsonType>> | Override the JSON type of a property in the table representation (e.g. flatten complex types to `string`). |

#### `searchTable` — `POST /search/{entity}/table`

`pathFormat`, `summaryFormat`, `descriptionFormat` only; this endpoint publishes a CSV and returns a URI.

#### `actions` — `POST /{entity}/{action}`

Generates additional `POST` endpoints for properties flagged in [`brapi-metadata.actionProperties`](BrAPIMetadata#actionproperties) on the parent type. The request body schema name is derived by convention and must exist; the response wraps the property's declared type.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `generate` | bool | `true` | Master switch for the actions endpoints. |
| `pathFormat` | format | `%s/%s` | URL template — first `%s` is the type path, second is the action name. |
| `summaryFormat` | format | `Perform action on \`%s\`` | Path-item summary (no action context). |
| `descriptionFormat` | format | `Perform an action on \`%s\`.` | Path-item description. |
| `actionSummaryFormat` | format | `Perform \`%s\` on \`%s\`` | Operation summary; first `%s` is action name, second is type name. |
| `actionDescriptionFormat` | format | `Perform the \`%s\` action on \`%s\`.` | Operation description. |
| `actionRequestNameFormat` | format | `%s%sRequest` | Schema name lookup — first `%s` is the plural type name, second is the capitalised action name (e.g. `VariantSetsExtractRequest`). If a schema with this name is not present in the BrAPI Schema cache, the action is generated **without** a request body. |
| `addNotFoundResponse` | bool | `true` | Add a 404 response. |

#### `post` — `POST /{entity}`

| Field | Type | Description |
| --- | --- | --- |
| `multiple` | bool | Accept an array of objects in the request body. |
| `multipleFor` | map<type,bool> | Per-type override. |
| `addNotFoundResponseForSingleFor` | map<type,bool> | Add a 404 to the singular form. |

#### `put` — `PUT /{entity}/{id}` (and bulk `PUT /{entity}`)

| Field | Type | Description |
| --- | --- | --- |
| `multiple` | bool | Generate the bulk-update form. |
| `multipleFor` | map<type,bool> | Per-type bulk override. |
| `singleAlsoFor` | map<type,bool> | When `multipleFor` is true, *also* generate the singular `PUT /{entity}/{id}` form for these types. |
| `useAdditionalProperties` | map<type,bool> | Model the request body as an open `additionalProperties` map (used when ids are keys rather than fields). |
| `addNotFoundResponseForSingleFor` | map<type,bool> | 404 on singular form. |
| `addNotFoundResponseForMultipleFor` | map<type,bool> | 404 on bulk form. |

#### `delete` — `DELETE /{entity}/{id}` (and bulk `POST /delete{entity}`)

| Field | Type | Description |
| --- | --- | --- |
| `bulkPathFormat` | format | URL template for the bulk delete (default `/delete%s`). |
| `bulkSummaryFormat` / `bulkDescriptionFormat` | format | Operation text for the bulk delete. |
| `bulkResponseNameFormat` | format | Name of the bulk response schema (`%sDeleteResponse`). |
| `bulkResultFieldNameFormat` | format | Field name carrying the deleted ids (`%ss`). |
| `bulkResultFieldDescriptionFormat` | format | Description for that field. |
| `bulkGenerateFor` | map<type,bool> | Per-type override enabling the bulk delete. |

### `properties`

Controls how scalar id / name / PUI properties are minted on derived schemas and how relationships are realised. The top-level shape is:

```yaml
properties:
    descriptionFormat: Property %s for type %s
    id:   { nameFormat: "%sDbId", link: true, propertyFor: { ... }, ... }
    name: { nameFormat: "%sName", link: true, propertyFor: { ... }, ... }
    pui:  { nameFormat: "%sPUI",  link: true, propertyFor: { ... }, ... }
    linkTypeFor:
        VariantSet:
            calls:    sub-query     # one of: id | embedded | sub-query | none
            variants: sub-query
```

| Field | Description |
| --- | --- |
| `id.nameFormat` / `name.nameFormat` / `pui.nameFormat` | Format used to derive the field name from the entity name. |
| `id.propertyFor` / `name.propertyFor` / `pui.propertyFor` | Per-type override — use this exact field name instead of the format. |
| `*.link` | Whether the field acts as a link (target of a relationship). |
| `*.linkFor` | Per-type link override. |
| `*.linkPropertyFor` | Per-type/per-property override for whether a specific link sub-field is generated. |
| `*.nullablePropertyFor` | Per-type/per-property override for the field's nullability. |
| `*.requiredPropertyFor` | Per-type/per-property override for required status. |
| `linkTypeFor` | The most important map — chooses how each relationship is rendered: <ul><li>`id` — embed just the linked id(s)</li><li>`embedded` — inline the full target object</li><li>`sub-query` — generate a dedicated sub-resource path</li><li>`none` — omit the relationship from this side</li></ul> |

### `controlledVocabulary`

Endpoints for properties listed in a type's `brapi-metadata.controlledVocabularyProperties`.

| Field | Description |
| --- | --- |
| `generate` | Master switch. |
| `summaryFormat` / `descriptionFormat` | Templates supporting `${property}` and `${type}` placeholders. |
| `pagedDefault` | Whether the endpoint is paged by default. |

---

## GraphQL

Top-level structure of [graphql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/graphql-options.yaml):

```yaml
generate: true
descriptionFormat: TODO Description for %s
pluralFor: { AlleleMatrix: AlleleMatrix }
input:
    name: input
    nameFormat:     "%sInput"
    typeNameFormat: "%sInput"
queryType:
    name: Query
    partitionedByCrop: true
    singleQuery: { ... }
    listQuery:   { ... }
    searchQuery: { ... }
mutationType:
    name: Mutation
    createMutation: { ... }
    updateMutation: { ... }
    deleteMutation: { ... }
properties:
    ids:    { useIDType: true, nameFormat: "%sDbId", fieldFor: { ... } }
```

| Key | Type | Description |
| --- | --- | --- |
| `generate` | bool | Master switch. |
| `descriptionFormat` | format | Fallback description. |
| `pluralFor` | map<type,string> | Plural overrides. |
| `input.name` | string | Name of the field carrying the input argument on root queries / mutations. |
| `input.nameFormat` | format | Input argument's typed name. |
| `input.typeNameFormat` | format | GraphQL input type name (e.g. `GermplasmInput`). |
| `queryType.name` | string | Root query type name (default `Query`). |
| `queryType.partitionedByCrop` | bool | Partition top-level queries into per-crop fields. |
| `queryType.singleQuery` | block | Per-entity single-object lookup. Fields: `generate`, `pluralisingName`, `nameFormat`, `descriptionFormat`, `generateFor`. |
| `queryType.listQuery` | block | Per-entity list query. Adds `responseTypeNameFormat`, `dataFieldName`, `pagedDefault`, `paged`, `input`, `pagingInputName`, `pageInputTypeName`, `pageTypeName`, `pageFieldName`. |
| `queryType.searchQuery` | block | Search query. Adds `responseTypeNameFormat`, `searchIdFieldName`. |
| `mutationType.createMutation` | block | Create mutation. Common fields: `pluralisingName`, `multiple`, `nameFormat`, `descriptionFormat`, `generateFor`. |
| `mutationType.updateMutation` | block | Update mutation, same fields as `createMutation`. |
| `mutationType.deleteMutation` | block | Delete mutation, same fields as `createMutation`. |
| `properties.ids.useIDType` | bool | Use the GraphQL `ID` scalar for id fields rather than `String`. |
| `properties.ids.nameFormat` | format | Field name for ids (`%sDbId`). |
| `properties.ids.fieldFor` | map<type,string> | Per-type id-field name override. |

---

## OWL / OntModel

Top-level structure of [ont-model-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/ont-model-options.yaml):

```yaml
name: test
generate: true
descriptionFormat: TODO Description for %s
```

| Key | Type | Description |
| --- | --- | --- |
| `name` | string | Identifier embedded in the ontology header (companion to `metadata.namespace`). |
| `generate` | bool | Master switch. |
| `descriptionFormat` | format | Fallback `rdfs:comment` for types/properties without a description. |

---

## Markdown

Top-level structure of [markdown-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/markdown-options.yaml):

```yaml
generate: true
overwrite: false
generateParameterClasses: false
generateRequestClasses: false
generateProperties: true
descriptionFormat: TODO Description for %s
addGeneratorComments: true
generateDuplicateProperties: true
```

| Key | Type | Description |
| --- | --- | --- |
| `generate` | bool | Master switch. |
| `overwrite` | bool | Overwrite existing files (also exposed as `-r` on the CLI). |
| `generateParameterClasses` | bool | Emit pages for `*Parameter` helper schemas. |
| `generateRequestClasses` | bool | Emit pages for `*Request` schemas. |
| `generateProperties` | bool | Emit per-property sub-sections. |
| `descriptionFormat` | format | Fallback description. |
| `addGeneratorComments` | bool | Add HTML comments tagging the output as generated. |
| `generateDuplicateProperties` | bool | Re-emit inherited properties on every concrete type. |

---

## XLSX (Excel)

[xlsx-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/xlsx-options.yaml) describes which columns appear in the generated workbook. It has three blocks:

```yaml
dataClassProperties:
    - name: name
    - name: module
    - name: metadata
      label: Primary Model
      key: metadata
      defaultValue: false
      childProperty:
          name: primaryModel
    - name: description
dataClassFieldHeaders:
    - Class Name
    - BrAPI Module
dataClassFieldProperties:
    - name: name
    - name: description
```

| Key | Type | Description |
| --- | --- | --- |
| `dataClassProperties` | list of column descriptors | Columns of the "Classes" sheet. Each descriptor has `name` (the property), and optionally `label`, `key`, `defaultValue` and a `childProperty` block for descending into nested objects (e.g. `metadata.primaryModel`). |
| `dataClassFieldHeaders` | list of strings | Column headers for the "Fields" sheet (one per element of `dataClassFieldProperties`). |
| `dataClassFieldProperties` | list of column descriptors | Columns of the "Fields" sheet (same shape as `dataClassProperties`). |

---

## SQL

Top-level structure of [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml):

```yaml
generate: true
overwrite: false
addTableHeaderComments: true
addTableComments: true
addTableColumnComments: true
addGeneratorComments: true
addPrimaryKeyConstraints: true
addForeignKeyConstraints: false
generateDropScript: true
generateForeignKeyConstraintScript: true
addConstraintIfExists: true
addNotNullConstraints: true
addConstraintsInArrayStructs: false
indent: 2
descriptionFormat: TODO Description for %s
generateLinkTables: true
snakeCaseTableNames: false
pluralTableNames: true
generateFor: { AlleleMatrix: false, MarkerPosition: false }
properties:
    id:    { nameFormat: "%sDbId",  pluralNameFormat: "%sDbIds", ... }
    name:  { nameFormat: "%sName",  pluralNameFormat: "%sNames", ... }
    pui:   { nameFormat: "%sPUI",   pluralNameFormat: "%sPUIs",  ... }
    linkTypeFor: { ... }            # one of: id | embedded | none
    maximumClusteringProperties: 4
    clustering: [ commonCropName ]
    clusteringFor:
        Observation:
            observationTimeStamp: true
brAPISchemaReader:
    ignoreDuplicateProperties: true
controlledVocabulary: { generate: true, summaryFormat: ..., descriptionFormat: ..., pagedDefault: ... }
```

Key options:

| Key | Type | Description |
| --- | --- | --- |
| `generate` / `overwrite` | bool | Master switch and overwrite flag. |
| `addTableHeaderComments` / `addTableComments` / `addTableColumnComments` | bool | Emit comments on the table or columns. |
| `addGeneratorComments` | bool | Add a "generated by …" header. |
| `addPrimaryKeyConstraints` / `addForeignKeyConstraints` | bool | Whether to emit PK / FK constraints. |
| `generateDropScript` | bool | Prepend `DROP TABLE` statements. |
| `generateForeignKeyConstraintScript` | bool | Emit FK constraints in a separate script. |
| `addConstraintIfExists` | bool | Add `IF EXISTS` to drop statements. |
| `addNotNullConstraints` | bool | Add `NOT NULL` where required. |
| `addConstraintsInArrayStructs` | bool | Constraints inside array struct definitions. |
| `indent` | int | Indent width in spaces. |
| `generateLinkTables` | bool | Generate join tables for many-to-many relationships. |
| `snakeCaseTableNames` | bool | Convert `CamelCase` to `snake_case`. |
| `pluralTableNames` | bool | Use plural form for table names. |
| `generateFor` | map<type,bool> | Per-type generation override. |
| `properties.linkTypeFor` | map<type,map<property,style>> | Relationship rendering — `id`, `embedded`, or `none`. |
| `properties.clustering` / `clusteringFor` | list / map | Default clustering keys and per-type overrides; capped at `maximumClusteringProperties`. |
| `brAPISchemaReader.ignoreDuplicateProperties` | bool | Tolerate duplicate property declarations in the source schema. |
| `controlledVocabulary` | block | Same shape as the OpenAPI version; controls per-vocabulary table generation. |

---

## R

Top-level structure of [r-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/r-options.yaml). The R generator reuses the OpenAPI-style endpoint blocks (`getWithId`, `get`, `search`, `table`, `searchTable`, `actions`, `post`, `put`, `delete`) and the `properties` block.

```yaml
generate: true
descriptionFormat: TODO Description for %s
overwrite: false
addGeneratorComments: true
pluralFor: { ... }
pathItemNameFor: { ... }
pathItemNameForProperty: { ... }

getWithId:   { ... }
get:         { ... }
search:      { ... }
table:       { ... }
searchTable: { ... }
actions:     { ... }
post:        { ... }
put:         { ... }
delete:      { ... }
properties:  { ... }
```

| Key | Description |
| --- | --- |
| `generate` / `overwrite` / `addGeneratorComments` | Master switch, overwrite flag, comment toggle. |
| `descriptionFormat` | Fallback description. |
| `pluralFor`, `pathItemNameFor`, `pathItemNameForProperty` | Same semantics as OpenAPI. |
| Endpoint blocks | Same field set as the [OpenAPI endpoint blocks](#endpoint-and-action-options-openapi). The R generator only emits client method bindings; `addNotFoundResponse` is effectively unused but kept for symmetry with the YAML schema. |
| `properties` | Same shape as OpenAPI (id/name/pui plus link rules). |

---

## Python

Top-level structure of [python-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/python-options.yaml). The Python generator shares the same endpoint and property structure as R, with one additional flag:

```yaml
generate: true
descriptionFormat: TODO Description for %s
overwrite: false
addGeneratorComments: true
generateNotebooks: true
pluralFor: { ... }
pathItemNameFor: { ... }
pathItemNameForProperty: { ... }

getWithId:   { ... }
get:         { ... }
search:      { ... }
table:       { ... }
searchTable: { ... }
actions:     { ... }
post:        { ... }
put:         { ... }
delete:      { ... }
properties:  { ... }
```

| Key | Description |
| --- | --- |
| `generateNotebooks` | When `true`, also write per-entity Jupyter notebooks into the `notebooksDirectory` configured in the [Python metadata](GenerateMetadata#python). |
| All other keys | Same as the [R](#r) / [OpenAPI](#openapi) blocks. |

The output is split across the directories declared in the [Python metadata file](GenerateMetadata#python): common modules under `commonDirectory`, per-entity modules under `entitiesDirectory`, notebooks (when enabled) under `notebooksDirectory`.
