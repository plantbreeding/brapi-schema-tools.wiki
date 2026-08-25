# Compare Options

The `compare` sub-command accepts an options file (`-o`) controlling the comparison engine, pre-processing normalisation, and per-format report rendering. The defaults live in [`openapi-comparator-options.yaml`](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-comparator-options.yaml) and any value you supply via `-o` overrides only the matching keys.

```yaml
comparisonAPI: OpenApiCompare       # or 'JsonDiff'
html:
    title: Changelog
    linkCss: http://deepoove.com/swagger-diff/stylesheets/demo.css
    showAllChanges: false
json:
    prettyPrint: true
markdown:
    showChangedMetadata: true
asciidoc:                            # currently no options
ignoreMissingEndpoints:
    - /vendor/\S+
ignoreDepreciatedEndpoints: true
ignoreDescriptions: true
normalizeNullableSchemas: true
```

## Top-level options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `comparisonAPI` | string | `OpenApiCompare` | Comparison engine. `OpenApiCompare` (single-file inputs only) gives a structural per-operation diff. `JsonDiff` does a generic JSON-level diff and works on directory inputs too. |
| `ignoreMissingEndpoints` | list of regex | `[/vendor/\S+]` | Paths whose absence from either specification should not be reported (e.g. ignore vendor extensions). |
| `ignoreNewEndpoints` | list of regex | _(empty)_ | Paths that appear only in the new specification and should not be reported as additions. |
| `ignoreDepreciatedEndpoints` | boolean | `true` | Suppress reports about endpoints that are flagged deprecated in either specification. |
| `ignoreDescriptions` | boolean | `true` | Ignore differences that only touch `description` / `summary` fields (stripped before diffing). |
| `normalizeNullableSchemas` | boolean | `true` | Canonicalise equivalent nullable schema encodings on **both** inputs before diffing (see below). Genuine nullable vs non-nullable differences are still reported. |

The CLI also exposes `-k`/`--comparisonAPI` which overrides `comparisonAPI` after the options file is loaded.

## Pre-processing normalisation

When enabled, both OpenAPI documents are rewritten in memory before the diff engine runs. This avoids false positives from encoding differences that are semantically identical.

### Nullable `$ref` equivalence (`normalizeNullableSchemas`)

The following forms are rewritten to the canonical shape `{ "allOf": [ <non-null schema> ], "nullable": true }`:

| Source encoding | Notes |
| --- | --- |
| `anyOf` / `oneOf`: exactly one non-null member + pure `{ "type": "null" }` | Typical hand-authored OpenAPI 3.1 / JSON Schema 2020-12 style |
| `type: [ "object", "null" ]` (or other single non-null type + `"null"`) | Array-form nullability |
| bare `$ref` with sibling `nullable: true` | Invalid OpenAPI 3.0 siblings-of-`$ref`; still seen in the wild |

Multi-member unions and schemas that are not nullable are left unchanged. Example: hand-authored

```yaml
coordinates:
  anyOf:
    - $ref: '#/components/schemas/geoJSONSearchArea'
    - type: 'null'
```

is treated as equal to generated

```yaml
coordinates:
  nullable: true
  allOf:
    - $ref: '#/components/schemas/geoJSONSearchArea'
```

and will **not** report `Type changed: object -> null`. Comparing either form to a non-nullable `$ref` / `allOf` **will** still report a nullability change.

### Local component `allOf` / alias flattening

In addition to nullable normalisation, the comparator flattens common local-component patterns so equivalent composed and expanded schemas do not produce false endpoint-wide property deletions or additions:

* **Local `allOf` inheritance** — component schemas that `allOf` a local `$ref` plus an inline object have the referenced `properties` / `required` merged into the parent before comparison (e.g. response wrappers sharing `metadata.datafiles`, `metadata.pagination`, `metadata.status`).
* **Pure local aliases** — components whose only content is a single local `$ref` (e.g. `MethodNewRequest` → `MethodBaseClass`) are dereferenced so inherited fields are not reported as additions on the alias side.

These steps run whenever documents are pre-processed (description stripping and/or nullable normalisation). They only rewrite **local** `#/components/schemas/...` references; external URLs are left alone.

## `html` — HTML report

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | string | `Changelog` | Document title rendered at the top of the HTML report. |
| `linkCss` | string (URL) | swagger-diff demo CSS | Stylesheet URL injected into the `<head>`. Replace with a local/internal URL for offline use. |
| `showAllChanges` | boolean | `false` | When `true`, include unchanged endpoints alongside changed ones. |

## `json` — JSON report

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `prettyPrint` | boolean | `true` | Indent the JSON output. |

The CLI flag `-p`/`--prettyprint` overrides this.

## `markdown` — Markdown report

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `showChangedMetadata` | boolean | `true` | Include a section listing changes to metadata (`info`, `tags`, server URLs, ...) above the operation diff. When enabled, the detailed renderer also expands per-property type / nullable / required / enum changes. |

## `asciidoc` — AsciiDoc report

Currently no per-format options; the renderer accepts the report and produces a standard AsciiDoc document.
