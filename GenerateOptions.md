The generation of files from JSON schema can be customised using an options yaml or json file.

## Open API

See [default options](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)

| Option | Description | Data Type | Default | 
| -------- | ------- | ------- |  ------- |
| separateByModule | Create a separate file per BrAPI module | boolean | false |
| generateNewRequest | Creates a separate schema creating objects from reading objects | boolean | true |
| generateNewRequestFor | Allows to override the generation of separate 'New Request' schemas for a specific entity | key-value pair (map) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml)|
| newRequestNameFormat | | String format | "%sNewRequest" |
| singleResponseNameFormat | The format used to create the single response name for an entity. The %s is replaced by the entity name | String format |  "%sSingleResponse" |
| listResponseNameFormat | The format used to create the list response name for an entity. The %s is replaced by the entity name  | String format |  "%sListResponse" |
| searchRequestNameFormat | The format used to create a search request schema name for an entity. The %s is replaced by the entity name | String format |  "%sSearchRequest" |
| pluralFor | The plural of an entity name is generated using English language conventions. You can override these for a specific entity | key-value pair (map) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |
| pathItemNameFor |The plural used for an entity entity is generated using English language conventions. You can override these for a specific entity  | key-value pair (map) | see [openapi-options.yaml](https://github.com/plantbreeding/brapi-schema-tools/blob/main/java/core/src/main/resources/openapi-options.yaml) |

### Single Get Endpoint Options

singleGet:
    generate: true
    summaryFormat: Get the details of a specific %s
    descriptionFormat: Get details for a %s
    generateFor:
        AlleleMatrix: false
        Call: false
        Cross: false
        Event: false
        MarkerPosition: false
        PlannedCross: false


### List Get Endpoint Options

listGet:
    generate: true
    summaryFormat: Get a filtered list of %s
    descriptionFormat: Get a list of %s
    generateFor:
        AlleleMatrix: false
    pagedDefault: true
    paged:
        BreedingMethod: false
    inputFor:
        BreedingMethod: false


### Search Endpoint Options

search:
    generate: true
    summaryFormat: Submit a search request for `%s`
    descriptionFormat: Submit a search request for `%s`t
    submitDescriptionFormat:  |-
        Submit a search request for `%s`<br/>
        Search requests allow a client to send a complex query for data. However, the server may not respond with the search results immediately. 
        If a server needs more time to process the request, it might respond with a `searchResultsDbId`. 
        Use the corresponding `GET /search/%s/{searchResultsDbId}` to retrieve the results of the search. <br/> 
        Review the <a target="_blank" href="https://wiki.brapi.org/index.php/Search_Services#POST_Search_Entity">Search Services documentation</a> for additional implementation details.
    retrieveDescriptionFormat: |-
        Get the results of a `%s` search request <br/>
        Clients should submit a search request using the corresponding `POST /search/%s` endpoint.
        Search requests allow a client to send a complex query for data. However, the server may not respond with the search results immediately. 
        If a server needs more time to process the request, it might respond with a `searchResultsDbId`. 
        Use this endpoint to retrieve the results of the search. <br/> 
        Review the <a target="_blank" href="https://wiki.brapi.org/index.php/Search_Services#POST_Search_Entity">Search Services documentation</a> for additional implementation details.
    generateFor:
        AlleleMatrix: false
        BreedingMethod: false
        Cross: false
        CrossProject: false
        Method: false
        Ontology: false
        Scale: false
        Trait: false

### Post Endpoint Options

post:
    generate: true
    summaryFormat: Create new %s
    descriptionFormat: Add new %s to database
    generateFor:
        AlleleMatrix: false
        BreedingMethod: false
        Call: false
        CallSet: false
        Event: false
        GenomeMap: false
        MarkerPosition: false
        Reference: false
        Variant: false
        VariantSet: false

### Put Endpoint Options

put:
    generate: true
    summaryFormat: Update the details for an existing %s
    descriptionFormat: Update the details for an existing %s
    generateFor:
        AlleleMatrix: false
        BreedingMethod: false
        Call: false
        CallSet: false
        Cross: false
        Event: false
        GenomeMap: false
        MarkerPosition: false
        Reference: false
        Variant: false

### Delete Endpoint Options

delete:
    generate: false
    summaryFormat: Delete an existing %s
    descriptionFormat: Delete existing %s
    generateFor:
        AlleleMatrix: false
        Call: false
        CallSet: false
        Event: false
        GenomeMap: false
        MarkerPosition: false
        Reference: false
        Variant: false
        VariantSet: false

### Properties Options

properties:
    id:
        nameFormat: "%sDbId"
        link: true
        propertyFor:
            GermplasmAttribute: attributeDbId
            GermplasmAttributeValue: attributeValueDbId
    name:
        nameFormat: "%sName"
        link: true
        propertyFor:
            GermplasmAttribute: attributeName
            GermplasmAttributeValue: attributeValueName
    pui:
        nameFormat: "%sPUI"
        link: true
        propertyFor:
            GermplasmAttribute: attributePUI
            GermplasmAttributeValue: attributeValuePUI

## GraphQL

## OWL Semantic model

## XLSX (Excel)