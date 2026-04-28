## Quick Start
1. Download the Command Line Interface (CLI) from the
   [Releases](https://github.com/plantbreeding/brapi-schema-tools/releases) page
2. Run the application on your terminal, to get a help page of options
    ```
    brapi
    ```
## Commands
There are four main commands: validate, generate, analyse and compare.
### Validate
Validates the JSON Schema and provides a list of errors if they are present. For example to validate the JSON schema files in the directory Specification\BrAPI-Schema, use the command
    brapi validate Specification\BrAPI-Schema
To list all the arguments for the **validate** command use:
    brapi validate -h
### Generate
Validates the JSON Schema and then generates different types of files. For example to generate the OpenAPI specification from the JSON schema files in Specification\BrAPI-Schema, use the command
    brapi generate Specification\BrAPI-Schema -l OPEN_API -f out\generated-files\brapi_openapi.json -c Specification\OpenAPI-Components
In this example the JSON Schema is in Specification\BrAPI-Schema, the output language is OPEN_API, which will be written to out\generated-files\brapi_openapi.json. OpenAPI generation requires additional component files in Specification\OpenAPI-Components.
Possible output 'languages' are
* OPEN_API
* OPEN_API_JSON
* GRAPHQL
* GRAPHQL_INTROSPECTION
* OWL
* MARKDOWN
* XLSX
* SQL
* R6
* PYTHON
For some outputs you can provide [options](GenerateOptions) and/or [metadata](GenerateMetadata).
To list all the arguments for the **generate** command use:
    brapi generate -h
### Analyse
Analyses a BrAPI server based on the JSON schema.
To list all the arguments for the **analyse** command use:
    brapi analyse -h
### Compare
Compares two BrAPI OpenAPI specifications and outputs a change report.
For example to compare two OpenAPI JSON files and output a Markdown report:
    brapi compare first\brapi_openapi.json second\brapi_openapi.json -c Specification\OpenAPI-Components -f out\comparison.md
Or to compare two directories of OpenAPI files:
    brapi compare first\openapi second\openapi -c Specification\OpenAPI-Components -f out\comparison
Available output formats (-w / --output) are
* MARKDOWN (default)
* HTML
* ASCIIDOC
* JSON
The comparison API can be selected with -k / --comparisonAPI:
* OpenApiCompare (default) – works on single files only
* JsonDiff – works on both single files and directories
For [comparison options](CompareOptions) use the -o / --options argument.
To list all the arguments for the **compare** command use:
    brapi compare -h
