The comparison of OpenAPI specifications can be customised using an options yaml or json file.
See [default options](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-comparator-options.yaml)
## OpenAPI Comparator Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| comparisonAPI | The comparison library to use. Supported values: `OpenApiCompare`, `JsonDiff` | String | `"OpenApiCompare"` |
| tempFilePrefix | Prefix used for temporary files created during comparison | String | `null` |
| ignoreMissingEndpoints | List of URL path patterns (regex supported) to ignore when an endpoint is missing from the second specification | List<String> | see [openapi-comparator-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-comparator-options.yaml) |
| ignoreNewEndpoints | List of URL path patterns (regex supported) to ignore when a new endpoint appears in the second specification | List<String> | `null` |
| ignoreDepreciatedEndpoints | Whether to ignore endpoints that are marked as deprecated | boolean | `true` |
| ignoreDescriptions | Whether to ignore differences in `description` fields when comparing | boolean | `true` |
| asciiDoc | Options for AsciiDoc output | See [AsciiDoc Output Options](#asciidoc-output-options) | see [openapi-comparator-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-comparator-options.yaml) |
| html | Options for HTML output | See [HTML Output Options](#html-output-options) | see [openapi-comparator-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-comparator-options.yaml) |
| json | Options for JSON output | See [JSON Output Options](#json-output-options) | see [openapi-comparator-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-comparator-options.yaml) |
| markdown | Options for Markdown output | See [Markdown Output Options](#markdown-output-options) | see [openapi-comparator-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-comparator-options.yaml) |
### AsciiDoc Output Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| _(no additional options currently)_ | | | |
### HTML Output Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| title | The title shown in the HTML report | String | `"Changelog"` |
| linkCss | URL of an external CSS stylesheet to include in the HTML report | String | see [openapi-comparator-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-comparator-options.yaml) |
| showAllChanges | Whether to show all changes (including unchanged items) in the HTML report | boolean | `false` |
### JSON Output Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| prettyPrint | Whether to pretty-print the JSON output | boolean | `true` |
### Markdown Output Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| showChangedMetadata | Whether to show changed metadata (e.g. `description`, `summary`) in the Markdown report | boolean | `true` |
