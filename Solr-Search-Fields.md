# Description

In this Egress Search as Service apllication, we have two API's and using those api we can get the records of collections. we can get the records using partial search with queryField, searchTerm and via query. So, in this we can get the records using multiple query with the help of AND and OR operator.

## Field Properties

### tenantId 

tenantID is a Unique indetity of user where using that ID get collections which is created by that ID.

### tableName

tableName is a collection name. collection is a single index is distributed across multiple servers. collection having one or more columns to store the data.

### searchQuery

In this search query we can pass the field name and value. In this if the partial search is enable i.e. true then we can pass the half value of that field and if partial search is not enable i.e. false then we have to pass the whole value of that field.
Example

partial search is not enable

```
title:james
```

partial search is enable
```
title:ja
```

If we have execute the query with multiple values then we can use AND and OR operator.
Example

```
(title:james AND id : 1) OR (category : abc)
```

### searchTerm(*)

In searchTerm, we have to pass the value of queryFiled.
Example

If partial search is not enable

```
james
```
If partial search is enable

```
jam
```

![search term](https://user-images.githubusercontent.com/65208936/154896976-6194c414-d7a5-4279-91bb-91af4552af4b.png)

### startRecord(start)

In StartRcord, suppose we have 10 record and we want record from index 2 onwards then we have to provide index value of startRecord i.e. 2.

![start Record](https://user-images.githubusercontent.com/65208936/154897044-3a505c55-8e86-4926-9718-ba6c6b37d650.png)

### pageSize(row)

In paseSize, suppose we have 10 record and we want only 5 record per page then we have to provide the page size i.e. 5


![page Size](https://user-images.githubusercontent.com/65208936/154897154-31ca0ff0-0db5-45ce-b317-2d7ad090c592.png)

### order(Sort)

Sorts the response to a query in either ascending or descending order based on the response’s score or another specified characteristic.

![order](https://user-images.githubusercontent.com/65208936/154897227-6b6b22c4-4cc3-4e6e-a844-b56ce50f9aff.png)

## search-resource - Get record

In this we can get the record via queryfield and searchTerm.

### Request

![request](https://user-images.githubusercontent.com/65208936/159212184-6eb009d2-891f-42a8-bda7-117c09bfb1f4.png)

### Response

![response](https://user-images.githubusercontent.com/65208936/159212232-8de98884-cf1e-4fb2-9b73-1b68a2336fc8.png)

## search-resource - Get record via query

In this API we can get the record by passing query

Example

```
(title:james AND id : 1) OR (category : abc)
```


### Request

![Request](https://user-images.githubusercontent.com/65208936/158617439-200f236f-0821-4dab-a0c4-3ee52f43cf0f.png)

### Response

![Response](https://user-images.githubusercontent.com/65208936/158617779-83c15a09-8b67-41e6-b632-b49f080f0d95.png)

