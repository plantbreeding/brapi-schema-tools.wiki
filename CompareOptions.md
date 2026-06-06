# Compare Options

The `compare` sub-command accepts an options file (`-o`) controlling the comparison engine and the per-format report rendering. The defaults live in [`openapi-comparator-options.yaml`](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-comparator-options.yaml) and any value you supply via `-o` overrides only the matching keys.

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
```

## Top-level options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `comparisonAPI` | string | `OpenApiCompare` | Comparison engine. `OpenApiCompare` (single-file inputs only) gives a structural per-operation diff. `JsonDiff` does a generic JSON-level diff and works on directory inputs too. |
| `ignoreMissingEndpoints` | list of regex | `[/vendor/\S+]` | Paths whose absence from either specification should not be reported (e.g. ignore vendor extensions). |
| `ignoreDepreciatedEndpoints` | boolean | `true` | Suppress reports about endpoints that are flagged deprecated in either specification. |
| `ignoreDescriptions` | boolean | `true` | Ignore differences that only touch `description` fields. |

The CLI also exposes `-k`/`--comparisonAPI` which overrides `comparisonAPI` after the options file is loaded.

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
| `showChangedMetadata` | boolean | `true` | Include a section listing changes to metadata (`info`, `tags`, server URLs, ...) above the operation diff. |

## `asciidoc` — AsciiDoc report

Currently no per-format options; the renderer accepts the report and produces a standard AsciiDoc document.
