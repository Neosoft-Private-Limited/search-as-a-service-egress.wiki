# Field Properties

### q paramerter

The query (q parameter), as the name suggests, is the main query used for searching. 
Example
```
 q = title:james
```
### queryField(name)

The name of the field. Field names should consist of alphanumeric or underscore characters only and not start with a digit. This is not currently strictly enforced, but other field names will not have first class support from all components and back compatibility is not guaranteed. Names with both leading and trailing underscores (e.g., _version_) are reserved. Every field must have a name.

Example
```
q = title:james
```
in above example title is our name and james is search term




### searchTerm(*)

The query (q parameter), as the name suggests, is the main query used for searching. 
Example
```
q = title:james
```
in search term * is default value which means wildcard search
Example
```
jam*
```



### startRecord(start)
Specifies an offset (by default, 0) into the responses at which Solr should begin displaying content.

You can use the start parameter this way for paging. For example, if the rows parameter is set to 10, you could display three successive pages of results by setting start to 0, then re-issuing the same query and setting start to 10, then issuing the query again and setting start to 20.


### pageSize(row)

You can use the rows parameter to paginate results from a query. The parameter specifies the maximum number of documents from the complete result set that Solr should return to the client at one time.

The default value is 5. That is, by default, Solr returns 5 documents at a time in response to a query.
<img width="442" alt="pf" src="">



### order(Sort)

Sorts the response to a query in either ascending or descending order based on the response’s score or another specified characteristic.

```
    @Autowired
    SolrSearchResponseDTO solrSearchResponseDTO;
    // call for solr client

    @Override
    public SolrSearchResponseDTO setUpSelectQueryAdvancedSearch(String tableName, String queryField, String searchTerm, String startRecord, String pageSize, String orderBy, String order) {
        /* Egress API -- solr collection records -- ADVANCED SEARCH */
        logger.debug("Performing ADVANCED solr search for given collection");
        MicroserviceHttpGateway microserviceHttpGateway = new MicroserviceHttpGateway();
        microserviceHttpGateway.setApiEndpoint(baseMicroserviceUrl + apiEndpoint + "/search/" + tableName + "?queryField=" + queryField + "&searchTerm=" + searchTerm + "&startRecord=" + startRecord
                + "&pageSize=" + pageSize + "&orderBy=" + orderBy + "&order=" + order);
        JSONObject jsonObject = microserviceHttpGateway.getRequest();

        solrSearchResponseDTO.setSolrDocuments(jsonObject);
        logger.debug("completed service run");

        return solrSearchResponseDTO;

    }

}

```