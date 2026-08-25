# BrAPIMetadata

`brapi-metadata` is an optional JSON object that may appear inside any BrAPI JSON Schema file. It carries BrAPI-specific semantics that all generators consume to decide *what kind of thing* a schema represents and *which properties* deserve special treatment.

It is parsed by the schema reader and surfaced as `BrAPIMetadata` ([`core/src/main/java/org/brapi/schematools/core/model/BrAPIMetadata.java`](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/java/org/brapi/schematools/core/model/BrAPIMetadata.java)) on the parsed `BrAPIClass`.

## Example

```jsonc
{
  "$defs": {
    "VariantSet": {
      "type": "object",
      "brapi-metadata": {
        "primaryModel": true,
        "actionProperties": ["extract"]
      },
      "properties": {
        "variantSetDbId": { "type": "string" },
        "extract": {
          "description": "Extract a VCF from the variant set.",
          "$ref": "VariantSet.json#/$defs/VariantSet"
        }
      }
    }
  }
}
```

Token-paginated response wrapper example:

```jsonc
{
  "$defs": {
    "VariantListResponse": {
      "type": "object",
      "brapi-metadata": {
        "response": true,
        "tokenPagination": true
      }
    }
  }
}
```

## Fields

| Field | Type | Description |
| --- | --- | --- |
| `primaryModel` | bool | Marks the type as a top-level BrAPI entity. Primary models drive endpoint generation in the OpenAPI / R / Python / SQL generators. Mutually exclusive with `request`, `parameters`, and `response`. |
| `request` | bool | Marks the type as a request body schema (e.g. `*SearchRequest`, action request bodies). Request schemas are looked up by name from properties such as the OpenAPI [`actionRequestNameFormat`](GenerateOptions#actions--post-entityaction). |
| `parameters` | bool | Marks the type as a *parameters* helper schema (a container of query-parameter style properties to be expanded onto endpoints). |
| `response` | bool | Marks the type as a response wrapper schema. |
| `tokenPagination` | bool | When set on a **response** class, OpenAPI list/single wrappers reference the `metadataTokenPagination` component instead of ordinary `metadata`. Primary-model list endpoints can also opt into token pagination via options (`get.pagedToken` / `search.pagedToken`) without a dedicated response class. |
| `interface` | bool | Marks the type as an abstract interface implemented by other primary models (e.g. `Variable`, `Attribute`). Serialised under the JSON key `interface` (the corresponding Java field is `interfaceClass`). Interface types are merged into implementing `allOf` primary models during schema reading. |
| `controlledVocabularyProperties` | list&lt;string&gt; | Names of properties whose values are controlled vocabularies. The OpenAPI / SQL generators emit a dedicated lookup endpoint or table for each. |
| `subQueryProperties` | list&lt;string&gt; | Names of properties that should be exposed as a *separate* sub-resource endpoint rather than embedded. Equivalent in effect to `linkTypeFor: ... : sub-query` in [Generate Options](GenerateOptions). |
| `updatableProperties` | list&lt;string&gt; | Properties that may be modified via `PUT` operations. Other properties are excluded from the generated update request body. |
| `writableProperties` | list&lt;string&gt; | Properties that may be set on `POST` operations. Other properties are excluded from the generated create request body. |
| `noSingularizeProperties` | list&lt;string&gt; | Plural property names that must **not** be singularised when the generator derives a path segment or field name from them. |
| `actionProperties` | list&lt;string&gt; | Properties that represent **action endpoints** (e.g. `POST /variantsets/extract`) rather than data fields. The property's type is treated as the response payload; the request body schema is looked up by the `actionRequestNameFormat` convention (default `<Plural><Action>Request`). If no matching request schema exists the action is generated without a body. Action properties are excluded from the data schema and from list/search/table query parameters. See OpenAPI [`actions`](GenerateOptions#actions--post-entityaction). |
| `discriminatorPropertyName` | string | When the type acts as an `interface` or polymorphic `oneOf`, the property used as the discriminator in the generated OpenAPI schema. |

## Where it goes

| Generator | Consumes |
| --- | --- |
| OpenAPI | All fields. `actionProperties`, table/search-table/bulk-delete endpoints, token pagination, and the action endpoint mechanism are currently OpenAPI-first. |
| GraphQL | `primaryModel`, `interface`, `subQueryProperties`, `discriminatorPropertyName`, `updatableProperties`, `writableProperties`. |
| OWL | `primaryModel`, `interface`. |
| R / Python | `primaryModel`, `request`, `controlledVocabularyProperties`. Action properties are **filtered out** of data schemas so the generated clients are not confused; equivalent action methods are not yet emitted. |
| SQL | `primaryModel`, `controlledVocabularyProperties`, `subQueryProperties`. Action properties are filtered out. |
| Markdown / XLSX | `primaryModel`, `interface`, `request`, `parameters`, `response` (Markdown can opt in to non-primary classes via [options](GenerateOptions#markdown)). |

For a per-generator breakdown of which fields are currently honoured versus which are filtered out, see `FUTURE_WORK.md` in the repository root.
