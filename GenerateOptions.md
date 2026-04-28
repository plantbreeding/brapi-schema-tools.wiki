The generation of files from JSON schema can be customised using an options yaml or json file.
## Open API
See [default options](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| descriptionFormat | A String format template used to create the description for each primary model | String format | `"TODO Description for %s"` |
| supplementalSpecification | Path to a supplemental OpenAPI specification file to be merged into the generated output | String | `""` |
| supplementalSpecificationFor | Allows overriding the supplemental specification path per BrAPI module | key-value pair (Map<String, String>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| separateByModule | Create a separate file per BrAPI module | boolean | `true` |
| generateNewRequest | Creates a separate schema for creating objects from reading objects | boolean | `true` |
| generateNewRequestFor | Allows overriding the generation of separate 'New Request' schemas for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| newRequestNameFormat | String format used to create the New Request schema name. `%s` is replaced by the entity name | String format | `"%sNewRequest"` |
| singleResponseNameFormat | The format used to create the single response name for an entity. `%s` is replaced by the entity name | String format | `"%sSingleResponse"` |
| listResponseNameFormat | The format used to create the list response name for an entity. `%s` is replaced by the entity name | String format | `"%sListResponse"` |
| searchRequestNameFormat | The format used to create a search request schema name for an entity. `%s` is replaced by the entity name | String format | `"%sSearchRequest"` |
| pluralFor | Override the plural of a specific entity name (English pluralisation is used by default) | key-value pair (Map<String, String>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| pathItemNameFor | Override the URL path used for a specific entity | key-value pair (Map<String, String>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| pathItemNameForProperty | Override the URL path used for list endpoints of a specific object property | nested key-value pair (Map<String, Map<String, String>>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| tagFor | Override the OpenAPI tag name for a specific primary model | key-value pair (Map<String, String>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| defaultMediaType | The default media type for all endpoints | String | `"application/json"` |
| mediaTypeForType | Override the media type for a specific primary model | key-value pair (Map<String, String>) | `{}` |
| mediaTypeForProperty | Override the media type for a specific property of a specific model | nested key-value pair (Map<String, Map<String, String>>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| singleGet | Options for the Single Get Endpoint | See [Single Get Endpoint Options](#single-get-endpoint-options) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| listGet | Options for the List Get Endpoint | See [List Get Endpoint Options](#list-get-endpoint-options) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| search | Options for the Search Endpoints | See [Search Endpoint Options](#search-endpoint-options) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| table | Options for the Table GET Endpoint | See [Table Endpoint Options](#table-endpoint-options) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| searchTable | Options for the Search Table Endpoint | See [Search Table Endpoint Options](#search-table-endpoint-options) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| post | Options for the Post Endpoint | See [Post Endpoint Options](#post-endpoint-options) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| put | Options for the Put Endpoint | See [Put Endpoint Options](#put-endpoint-options) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| delete | Options for the Delete Endpoint | See [Delete Endpoint Options](#delete-endpoint-options) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| properties | Options for entity properties | See [Properties Options](#properties-options) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| controlledVocabulary | Options for controlled vocabulary endpoints | See [Controlled Vocabulary Options](#controlled-vocabulary-options) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
### Single Get Endpoint Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| generate | Create the Endpoint for all Primary Model Entities | boolean | `true` |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| generateFor | Allows overriding whether the endpoint is created for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
### List Get Endpoint Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| generate | Create the Endpoint for all Primary Model Entities | boolean | `true` |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| generateFor | Allows overriding whether the endpoint is created for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| pagedDefault | Whether list endpoints are paged by default | boolean | `true` |
| paged | Override paging for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| pagedTokenDefault | Whether list endpoints use a page token (cursor) by default | boolean | `false` |
| pagedToken | Override page-token paging for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| inputFor | Allows overriding whether the endpoint has query parameter inputs for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| propertiesFromRequest | Whether request body properties are automatically promoted to query parameters | boolean | `true` |
| propertyFromRequestFor | Override whether a specific property is promoted to a query parameter for a specific entity | nested key-value pair (Map<String, Map<String, Boolean>>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
### Search Endpoint Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| generate | Create the Endpoints for all Primary Model Entities | boolean | `true` |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| submitDescriptionFormat | A String format that provides a template for the POST (submit) endpoint description | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| retrieveDescriptionFormat | A String format that provides a template for the GET (retrieve) endpoint description | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| generateFor | Allows overriding whether the endpoints are created for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| searchIdFieldName | The name of the field that holds the search result ID | String | `"searchResultsDbId"` |
| pagedDefault | Whether search result endpoints are paged by default | boolean | `true` |
| paged | Override paging for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| propertiesFromRequest | Whether request body properties are automatically included in the search schema | boolean | `true` |
| propertyFromRequestFor | Override whether a specific property is included in the search schema for a specific entity | nested key-value pair (Map<String, Map<String, Boolean>>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
### Table Endpoint Options
Used when generating CSV-table GET endpoints (e.g. for `ObservationUnit`).
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| generate | Create the Table Endpoint globally | boolean | `false` |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| generateFor | Allows enabling the table endpoint for specific entities | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
### Search Table Endpoint Options
Used when generating asynchronous CSV-table endpoints (search + retrieve by URI).
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| generate | Create the Search Table Endpoint globally | boolean | `false` |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
### Post Endpoint Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| generate | Create the Endpoint for all Primary Model Entities | boolean | `true` |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| generateFor | Allows overriding whether the endpoint is created for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| multiple | Whether the POST endpoint accepts an array of entities by default | boolean | `false` |
| multipleFor | Override whether a specific entity's POST endpoint accepts an array | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
### Put Endpoint Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| generate | Create the Endpoint for all Primary Model Entities | boolean | `true` |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| generateFor | Allows overriding whether the endpoint is created for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| multiple | Whether the PUT endpoint is a bulk-update (no ID parameter) by default | boolean | `false` |
| multipleFor | Override whether a specific entity uses bulk-update | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| useAdditionalProperties | Whether the PUT request body uses `additionalProperties` to wrap the entity for a specific model | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
### Delete Endpoint Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| generate | Create the Endpoint for all Primary Model Entities | boolean | `false` |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| generateFor | Allows overriding whether the endpoint is created for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
### Properties Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| id | The options for creating IDs | [Property Options](#property-options) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| name | The options for creating Names | [Property Options](#property-options) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| pui | The options for creating PUIs | [Property Options](#property-options) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| linkTypeFor | Override the link type for a specific property of a specific entity | nested key-value pair (Map<String, Map<String, String>>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
### Property Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| nameFormat | The string format used to create the property name. `%s` is replaced by the entity name | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| link | Whether the property is used as a foreign key link from another entity | boolean | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| propertyFor | Override the property name for a specific entity | key-value pair (Map<String, String>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
### Controlled Vocabulary Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| generate | Generate controlled vocabulary endpoints globally | boolean | `true` |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description  | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| pagedDefault | Whether controlled vocabulary endpoints are paged by default | boolean | `true` |
## GraphQL
## OWL Semantic model
## XLSX (Excel)
## SQL
See [default options](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml)
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| generate | Whether to generate SQL files at all | boolean | `true` |
| overwrite | Overwrite existing SQL files | boolean | `false` |
| addTableHeaderComments | Add a description comment header above each table's `CREATE TABLE` statement | boolean | `true` |
| addTableComments | Add a comment inside the `CREATE TABLE` statement | boolean | `true` |
| addTableColumnComments | Add a comment for each column in the `CREATE TABLE` statement | boolean | `true` |
| addGeneratorComments | Add a generator footer comment to each file | boolean | `true` |
| addPrimaryKeyConstraints | Add `PRIMARY KEY` constraints for primary key columns | boolean | `true` |
| addForeignKeyConstraints | Add `FOREIGN KEY` constraints inline in `CREATE TABLE` (mutually exclusive with `generateForeignKeyConstraintScript`) | boolean | `false` |
| addNotNullConstraints | Add `NOT NULL` constraints for non-nullable columns | boolean | `true` |
| addConstraintsInArrayStructs | Add `NOT NULL` and `PRIMARY KEY` constraints on columns nested inside `ARRAY<STRUCT<...>>` types. Disable for dialects (e.g. Databricks Delta Lake) that do not support nested constraints | boolean | `false` |
| addConstraintIfExists | Add `IF EXISTS` to `ALTER TABLE ... ADD CONSTRAINT` statements. Required for some dialects (e.g. Databricks) that do not allow adding a constraint that already exists | boolean | `true` |
| indent | Number of spaces used for indentation | integer | `2` |
| tableUsing | Optional `USING` clause appended to `CREATE TABLE` (e.g. for Databricks Delta tables) | String | `null` |
| tableProperties | Additional key-value properties appended to the `CREATE TABLE` statement | Map<String, Object> | `{}` |
| clustering | Whether to add a `CLUSTER BY` clause to `CREATE TABLE` statements | boolean | `false` |
| ifNotExists | Add `IF NOT EXISTS` to `CREATE TABLE` statements (mutually exclusive with `dropTable`) | boolean | `false` |
| dropTable | Add a `DROP TABLE` statement before each `CREATE TABLE` (mutually exclusive with `ifNotExists`) | boolean | `false` |
| generateLinkTables | Generate link tables for many-to-many relationships using the `SUB_QUERY` link type | boolean | `true` |
| snakeCaseTableNames | Use `snake_case` for all table names | boolean | `false` |
| pluralTableNames | Use plural names for entity tables | boolean | `true` |
| generateDropScript | Generate a separate SQL file with `DROP TABLE` statements for all tables | boolean | `true` |
| generateForeignKeyConstraintScript | Generate a separate SQL file with `ALTER TABLE ... ADD CONSTRAINT` statements for foreign keys (mutually exclusive with `addForeignKeyConstraints`) | boolean | `true` |
| generateFor | Override whether a table is generated for a specific entity | key-value pair (Map<String, Boolean>) | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
| properties | Options for SQL column / property generation | See [SQL Properties Options](#sql-properties-options) | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
| controlledVocabulary | Options for controlled vocabulary tables | See [SQL Controlled Vocabulary Options](#sql-controlled-vocabulary-options) | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
### SQL Properties Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| descriptionFormat | String format for column descriptions | String format | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
| id | Options for ID (primary key) columns | [SQL Property Options](#sql-property-options) | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
| name | Options for Name columns | [SQL Property Options](#sql-property-options) | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
| pui | Options for PUI columns | [SQL Property Options](#sql-property-options) | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
| linkTypeFor | Override the link type for a specific property of a specific entity | nested key-value pair (Map<String, Map<String, String>>) | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
| maximumClusteringProperties | Maximum number of properties added to the `CLUSTER BY` clause | integer | `4` |
| clustering | List of property names always included in the `CLUSTER BY` clause | List<String> | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
| clusteringFor | Override clustering for specific properties of specific entities | nested key-value pair (Map<String, Map<String, Boolean>>) | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
### SQL Property Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| nameFormat | String format for the column name. `%s` is replaced by the entity name | String format | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
| pluralNameFormat | String format for the plural column name (used in link tables) | String format | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
| link | Whether the property is used as a foreign key link | boolean | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
| propertyFor | Override the column name for a specific entity | key-value pair (Map<String, String>) | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
### SQL Controlled Vocabulary Options
| Option | Description | Data Type | Default |
| ------ | ----------- | --------- | ------- |
| generate | Generate controlled vocabulary tables | boolean | `true` |
| summaryFormat | String format for the controlled vocabulary table description | String format | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
| descriptionFormat | String format for the controlled vocabulary table description | String format | see [sql-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/sql-options.yaml) |
## R
## Python
