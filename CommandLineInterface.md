# Command Line Interface

The BrAPI CLI is invoked via the `brapi` script in `cli/build/install/BrAPI/bin/` after building with `./gradlew :cli:installDist`.

```
brapi [--help] [--version] <command> [<args>]
```

The following sub-commands are available:

| Command | Purpose |
| --- | --- |
| [validate](#validate) | Validate a BrAPI JSON Schema directory tree |
| [generate](#generate) | Generate an artifact (OpenAPI, GraphQL, OWL, SQL, R, Python, Markdown, Excel) |
| [compare](#compare) | Compare two OpenAPI specifications and produce a change report |
| [analyse](#analyse) | Analyse a live BrAPI server and produce a conformance report |
| [markdown](#markdown) | Generate Markdown from a GraphQL schema (or live endpoint) |
| [examples](#examples) | Generate JSON example documents from tabular (CSV/XLSX) data |
| [loginWithPassword](#loginwithpassword) | Acquire and cache an OAuth (SSO) access token |
| [logout](#logout) | Discard a cached access token |
| [version](#version) | Print version information |

All commands accept `--help` / `-h` to print their own usage.

---

## validate

Validates a BrAPI JSON Schema directory tree against the configured JSON Schema spec version.

```
brapi validate <schemaDirectory> [-o <optionsFile>]
```

| Argument / Option | Description |
| --- | --- |
| `<schemaDirectory>` | (positional) Directory containing the BrAPI JSON schema (e.g. `Specification/BrAPI-Schema`) |
| `-o`, `--options` | Path to a reader options file (YAML or JSON). If omitted the defaults from `brapi-reader-options.yaml` are used (spec version, duplicate-property handling, etc.) |

Prints `The BrAPI JSON schema is valid` on success; otherwise reports each validation error to standard error.

---

## generate

Generates an artifact from a BrAPI JSON Schema directory.

```
brapi generate <schemaDirectory>
              [-l <language>] [-c <componentsDir>] [-f <outputPath>]
              [-o <optionsFile>] [-m <metadataFile>]
              [-r] [-y]
```

| Argument / Option | Description |
| --- | --- |
| `<schemaDirectory>` | (positional) Directory containing the BrAPI JSON schema |
| `-l`, `--language` | Output format. One of: `OPEN_API`, `OPEN_API_JSON`, `GRAPHQL`, `GRAPHQL_INTROSPECTION`, `OWL`, `MARKDOWN`, `R6`, `SQL`, `PYTHON`, `XLSX`. Default: `GRAPHQL`. |
| `-c`, `--components` | Directory containing the OpenAPI Components (required for `OPEN_API` / `OPEN_API_JSON`) |
| `-f`, `--file` | Output file or directory. If omitted, output goes to stdout (where the artifact is a single text file). |
| `-o`, `--options` | Path to an [options](GenerateOptions) file (YAML or JSON). If omitted the language-specific defaults are used. |
| `-m`, `--metadata` | Path to a [metadata](GenerateMetadata) file (YAML or JSON). If omitted the language-specific defaults are used. |
| `-r`, `--overwrite` | Overwrite the output file(s) if they already exist. Off by default. |
| `-y`, `--separate` | When supported by the language, emit one file per module/type instead of a single file. (Not supported for GraphQL.) |

The available output formats and their typical use:

| `-l` value | Notes |
| --- | --- |
| `OPEN_API` | OpenAPI **3.1** YAML. Single file by default, or split per module with `-y`. Supports supplemental specs, actions, table/search-table, bulk delete, and token pagination. |
| `OPEN_API_JSON` | OpenAPI **3.1** JSON. Same options as `OPEN_API`. |
| `GRAPHQL` | GraphQL IDL (`.graphqls`). Always single-file. |
| `GRAPHQL_INTROSPECTION` | GraphQL introspection result as JSON. |
| `OWL` | OWL ontology in Turtle. |
| `MARKDOWN` | Markdown documentation per type. Output path must be a directory. |
| `R6` | R client using the `R6` package. Output path must be a directory. |
| `SQL` | Single `.sql` file with `CREATE TABLE` statements. |
| `PYTHON` | Python client (with optional Jupyter notebooks). Output path must be a directory. |
| `XLSX` | Excel workbook describing the schema. |

---

## compare

Compares two OpenAPI specifications (file vs. file or directory vs. directory) and produces a change report. Equivalent nullable `$ref` / `allOf` / `anyOf` encodings and local component inheritance can be normalised before diffing — see [CompareOptions](CompareOptions).

```
brapi compare <firstPath> <secondPath>
              [-l <language>] [-w <format>] [-f <outputPath>]
              [-o <optionsFile>] [-c <componentsDir>]
              [-k <comparisonAPI>] [-r] [-p]
```

| Argument / Option | Description |
| --- | --- |
| `<firstPath>` | (positional) First OpenAPI file or directory |
| `<secondPath>` | (positional) Second OpenAPI file or directory |
| `-l`, `--language` | Input format. Currently only `OPEN_API` is supported. Default: `OPEN_API`. |
| `-w`, `--output` | Output format. One of: `ASCIIDOC`, `HTML`, `JSON`, `MARKDOWN`. Default: `MARKDOWN`. |
| `-f`, `--file` | Output file (single-file inputs) or directory (directory inputs) for the report. |
| `-o`, `--options` | Path to a [comparator options](CompareOptions) file. If omitted, defaults from `openapi-comparator-options.yaml` are used. |
| `-c`, `--components` | OpenAPI Components directory — required when comparing OpenAPI inputs. |
| `-k`, `--comparisonAPI` | Comparison engine: `OpenApiCompare` (default) or `JsonDiff`. `OpenApiCompare` only operates on single files. |
| `-r`, `--overwrite` | Overwrite the output file if it already exists. |
| `-p`, `--prettyprint` | Pretty-print the JSON output (when `-w JSON`). |

Both paths must both be directories or both be regular files. When directories, an equivalent directory tree of reports is produced under `-f`.

---

## analyse

Runs a query pipeline against a live BrAPI endpoint and produces a conformance report (Excel by default, or stdout).

```
brapi analyse <specificationPath> <baseURL>
              [-e <entities>] [-o <optionsFile>] [-r <reportPath>]
              [-a <oauthURL>] [-u <username>] [-p [<password>]]
              [-c <clientId>] [-s <clientSecret>]
              [-vb] [-i] [-b] [-d] [-ar]
```

| Argument / Option | Description |
| --- | --- |
| `<specificationPath>` | (positional) Path to the analysis specification file |
| `<baseURL>` | (positional) Base URL of the BrAPI server to be analysed |
| `-e`, `--entities` | One or more entity names, or a file listing entity names, to restrict the analysis to |
| `-o`, `--options` | Path to an analysis options file. Defaults from `analyse-options.yaml` are used otherwise. |
| `-r`, `--report` | Path to the Excel workbook that will receive the report. If omitted, the report is written to stdout. |
| `-a`, `--oauth` | OAuth access token URL (used when the server requires SSO) |
| `-u`, `--username` | Username for authentication (defaults to the OS user) |
| `-p`, `--password` | Password (interactive — pass with no value to be prompted) |
| `-c`, `--clientId` | OAuth client id |
| `-s`, `--clientSecret` | OAuth client secret |
| `-vb`, `--verbose` | Verbose progress logging |
| `-i`, `--individualReportsByEntity` | One report file per entity |
| `-b`, `--batchProcess` | Process API calls in batches per entity (requires `-i`). **The output file is deleted before the batch starts.** |
| `-d`, `--validate` | Dry run — validate options and print the endpoints that would be queried |
| `-ar`, `--summariseAcrossReports` | Add a cross-entity summary to the report |

If you have already authenticated with [`loginWithPassword`](#loginwithpassword), the cached token is reused and the password options can be omitted.

---

## markdown

Generates Markdown documentation from a GraphQL schema. The input can be:

* a `.graphqls` file,
* the JSON result of an introspection query, or
* a URL — in which case the tool sends an introspection query to it.

```
brapi markdown <schemaPath>
               [-l <language>] [-f <outputDir>]
               [-o <optionsFile>]
               [-m <method>]
               [-a <oauthURL>] [-u <username>] [-p [<password>]]
               [-c <clientId>] [-s <clientSecret>] [-b <bearer>]
               [-r]
```

| Argument / Option | Description |
| --- | --- |
| `<schemaPath>` | (positional) URL, file path, or introspection JSON |
| `-l`, `--language` | Input format. Currently only `GRAPHQL` is supported. Default: `GRAPHQL`. |
| `-f`, `--file` | Output directory for the generated Markdown files. If omitted, output goes to stdout. |
| `-o`, `--options` | Path to a `GraphQLMarkdownGeneratorOptions` file |
| `-m`, `--method` | When `<schemaPath>` is a URL, the HTTP method (`GET` or `POST`). Default `GET`. |
| `-a`, `--oauth` | OAuth access token URL (if the introspection endpoint requires auth) |
| `-u`, `--username` | Username for basic/OAuth authentication |
| `-p`, `--password` | Password (interactive) |
| `-c`, `--clientId` | OAuth client id |
| `-s`, `--clientSecret` | OAuth client secret |
| `-b`, `--bearer` | Bearer token (alternative to username/password) |
| `-r`, `--overwrite` | Overwrite existing output files. |

---

## examples

Generates JSON example documents from tabular data (CSV or XLSX).

```
brapi examples <inputPath> <outputDir>
               [-l <language>] [-o <optionsFile>]
               [-r] [-p] [-x] [-t]
```

| Argument / Option | Description |
| --- | --- |
| `<inputPath>` | (positional) Path to the input file |
| `<outputDir>` | (positional) Directory into which the JSON examples are written |
| `-l`, `--language` | Input format. `CSV` (default) or `XSLX`. |
| `-o`, `--options` | Path to an `ExamplesGeneratorOptions` file. |
| `-r`, `--overwrite` | Overwrite existing output files. |
| `-p`, `--prettyPrint` | Pretty-print the generated JSON. |
| `-x`, `--throwExceptionOnFail` | Throw an exception on failure instead of just reporting errors. |
| `-t`, `--stackTrace` | Print full stack traces for any errors. |

---

## loginWithPassword

Authenticates against a BrAPI OAuth (SSO) provider and caches the resulting access token under `${user.home}` so that subsequent commands (`analyse`, `markdown`) can pick it up automatically.

```
brapi loginWithPassword [-a <oauthURL>] [-u <username>] [-p [<password>]]
                        [-c <clientId>] [-s <clientSecret>] [-n <name>]
```

| Option | Description |
| --- | --- |
| `-a`, `--oauth` | OAuth access-token URL |
| `-u`, `--username` | Username (defaults to the OS user) |
| `-p`, `--password` | Password (interactive — pass with no value to be prompted) |
| `-c`, `--clientId` | OAuth client id |
| `-s`, `--clientSecret` | OAuth client secret |
| `-n`, `--name` | Friendly name for the cached token directory (defaults to the host portion of the URL) |

At least one of `--password` or `--clientSecret` must be supplied.

---

## logout

Removes a cached token for a given client / user.

```
brapi logout -c <clientId> [-u <username>]
```

| Option | Description |
| --- | --- |
| `-c`, `--client` | (required) Client id whose cached token should be removed |
| `-u`, `--username` | Username (defaults to the OS user) |

---

## version

Prints the version of the CLI.

```
brapi version
```
