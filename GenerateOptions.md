The generation of files from JSON schema can be customised using an options yaml or json file.

## Open API

See [default options](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)

| Option | Description | Data Type | Default | 
| ------ | ----------- | --------- | ------- |
| separateByModule | Create a separate file per BrAPI module | boolean | false |
| generateNewRequest | Creates a separate schema creating objects from reading objects | boolean | true |
| generateNewRequestFor | Allows to override the generation of separate 'New Request' schemas for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)|
| newRequestNameFormat | | String format | "%sNewRequest" |
| singleResponseNameFormat | The format used to create the single response name for an entity. The %s is replaced by the entity name | String format |  "%sSingleResponse" |
| listResponseNameFormat | The format used to create the list response name for an entity. The %s is replaced by the entity name  | String format |  "%sListResponse" |
| searchRequestNameFormat | The format used to create a search request schema name for an entity. The %s is replaced by the entity name | String format |  "%sSearchRequest" | w
| pluralFor | The plural of an entity name is generated using English language conventions. You can override these for a specific entity | key-value pair (Map<String, String>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| pathItemNameFor | The path used for a specific entity. You can override these for a specific entity  | key-value pair (Map<String, String>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| singleGet | Options for Single Get Endpoint | See Single Get Endpoint Options | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| listGet | Options for List Get Endpoint| See List Get Endpoint Options | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| searchGet | Options for Search Endpoint| See search Endpoint Options | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| post | Options for Post Endpoint| See Post Endpoint Options | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| put| Options for Put Endpoint| See Put Endpoint Options | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| delete| Options for Delete Endpoint| See Delete Endpoint Options | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |

### Single Get Endpoint Options

| Option | Description | Data Type | Default | 
| ------ | ----------- | --------- | ------- |
| generate| Create the Endpoint for all Primary Model Entities | boolean | true |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description| String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| generateFor | Allows to override if the endpoint is created for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)|

### List Get Endpoint Options

| Option | Description | Data Type | Default | 
| ------ | ----------- | --------- | ------- |
| generate | Create the Endpoint for all Primary Model Entities | boolean | true |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description| String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| generateFor | Allows to override if the endpoint is created for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)|
| pagedDefault | Allows to override if the endpoint is paged for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)|
| inputFor | Allows to override if ... | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)|

### Search Endpoint Options

| Option | Description | Data Type | Default | 
| ------ | ----------- | --------- | ------- |
| generate| Create the Endpoints for all Primary Model Entities | boolean | true |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description| String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| submitDescriptionFormat| A String format that provides a template for the endpoint submit endpoint description| String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| retrieveDescriptionFormat| A String format that provides a template for the retrieve endpoint description| String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| generateFor | Allows to override if the endpoints are created for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)|

### Post Endpoint Options

| Option | Description | Data Type | Default | 
| ------ | ----------- | --------- | ------- |
| generate| Create the Endpoint for all Primary Model Entities | boolean | true |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description| String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| generateFor | Allows to override if the endpoint is created for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)|

### Put Endpoint Options

| Option | Description | Data Type | Default | 
| ------ | ----------- | --------- | ------- |
| generate| Create the Endpoint for all Primary Model Entities | boolean | true |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description| String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| generateFor | Allows to override if the endpoint is created for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)|

### Delete Endpoint Options

| Option | Description | Data Type | Default | 
| ------ | ----------- | --------- | ------- |
| generate| Create the Endpoint for all Primary Model Entities | boolean | true |
| summaryFormat | A String format that provides a template for the endpoint summary | String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| descriptionFormat | A String format that provides a template for the endpoint description| String format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| generateFor | Allows to override if the endpoint is created for a specific entity | key-value pair (Map<String, Boolean>) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)|

### Properties Options

| Option | Description | Data Type | Default | 
| ------ | ----------- | --------- | ------- |
| id | The options for creating IDs | Property Options | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| name | The options for creating Names | Property Options | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| pui | The options for creating PUIs | Property Options | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |

### Property Options

| Option | Description | Data Type | Default | 
| ------ | ----------- | --------- | ------- |
| nameFormat | The string format used to create the property name | string format | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| link| If the property will be used as foreign key link to another from another entity | boolean | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| propertyFor | Allows to override the property name for a specific entity | key-value pair (Map<String, String>) | see [openapi-options.yaml](https://github.com/plantbreedinang/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)|

## GraphQL

## OWL Semantic model

## XLSX (Excel)