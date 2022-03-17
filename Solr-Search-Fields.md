# Description

## Field Properties

### tenantId 

tenantId is a id which having one or more collection and we can search the collection or data using tenantId. 

### tableName

tableName is a collection name. collection is a single index is distributed across multiple servers. collection having one or more columns to store the data.

### queryField(name)

The name of the field. Field names should consist of alphanumeric or underscore characters only and not start with a digit. This is not currently strictly enforced, but other field names will not have first class support from all components and back compatibility is not guaranteed. Names with both leading and trailing underscores (e.g., _version_) are reserved. Every field must have a name.

Example
```
q = title:james
```
in above example title is our name and james is search term

![Query Field](https://user-images.githubusercontent.com/65208936/154896681-08f709b3-ef37-48f0-bcc6-4d5c4104dd35.png)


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

![search term](https://user-images.githubusercontent.com/65208936/154896976-6194c414-d7a5-4279-91bb-91af4552af4b.png)

### startRecord(start)
Specifies an offset (by default, 0) into the responses at which Solr should begin displaying content.

You can use the start parameter this way for paging. For example, if the rows parameter is set to 10, you could display three successive pages of results by setting start to 0, then re-issuing the same query and setting start to 10, then issuing the query again and setting start to 20.

![start Record](https://user-images.githubusercontent.com/65208936/154897044-3a505c55-8e86-4926-9718-ba6c6b37d650.png)

### pageSize(row)

You can use the rows parameter to paginate results from a query. The parameter specifies the maximum number of documents from the complete result set that Solr should return to the client at one time.

The default value is 5. That is, by default, Solr returns 5 documents at a time in response to a query.
<img width="442" alt="pf" src="">

![page Size](https://user-images.githubusercontent.com/65208936/154897154-31ca0ff0-0db5-45ce-b317-2d7ad090c592.png)

### order(Sort)

Sorts the response to a query in either ascending or descending order based on the response’s score or another specified characteristic.

![order](https://user-images.githubusercontent.com/65208936/154897227-6b6b22c4-4cc3-4e6e-a844-b56ce50f9aff.png)

## search-resource - Get record

### Request

![request](https://user-images.githubusercontent.com/65208936/158614587-392c177b-dcd5-4e70-b8c2-1ec02d573d12.png)

### Response

![response](https://user-images.githubusercontent.com/65208936/158614405-b66ee98e-dede-459d-b29a-92db4b8120de.png)

## search-resource - Get record via query

### Request

![Request](https://user-images.githubusercontent.com/65208936/158617439-200f236f-0821-4dab-a0c4-3ee52f43cf0f.png)

### Response

![Response](https://user-images.githubusercontent.com/65208936/158617779-83c15a09-8b67-41e6-b632-b49f080f0d95.png)

