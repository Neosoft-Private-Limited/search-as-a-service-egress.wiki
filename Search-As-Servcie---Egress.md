# Description

* **Search as a service(SaaS) :**   It's a product for searching documents which is based on apache lucene. Solr is highly reliable, scalable and fault tolerant, providing distributed indexing, replication and load-balanced querying, automated failover and recovery, centralized configuration and more. Solr powers the search and navigation features of many of the world's largest internet sites.

# Solr Search Fields

* In this Egress Search as Service apllication, we have two API's and using those api we can get the records of collections. we can get the records using partial search with queryField, searchTerm and via query.

## Field Properties

### 1. tenantId 

* tenantID is a Unique indetity of user where using that ID get collections which is created by that ID.

### 2. tableName

* tableName is a collection name. collection is a single index is distributed across multiple servers. collection having one or more columns to store the data.

### 3. searchQuery

* In this search query we can pass the field name and value. In this if the partial search is enable i.e. true then we can pass the half value of that field and if partial search is not enable i.e. false then we have to pass the whole value of that field.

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

### 4. searchTerm(*)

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

![Screenshot (346)](https://user-images.githubusercontent.com/87603623/170458305-257325a6-10e6-4fd9-8be1-9a92b0bca68c.png)


### 5. startRecord(start)

In StartRcord, suppose we have 10 record and we want record from index 2 onwards then we have to provide index value of startRecord i.e. 2.

![start Record](https://user-images.githubusercontent.com/65208936/154897044-3a505c55-8e86-4926-9718-ba6c6b37d650.png)

### 6. pageSize(row)

In paseSize, suppose we have 10 record and we want only 5 record per page then we have to provide the page size i.e. 5


![page Size](https://user-images.githubusercontent.com/65208936/154897154-31ca0ff0-0db5-45ce-b317-2d7ad090c592.png)

### 7. order(Sort)

Sorts the response to a query in either ascending or descending order based on the response’s score or another specified characteristic.

![order](https://user-images.githubusercontent.com/65208936/154897227-6b6b22c4-4cc3-4e6e-a844-b56ce50f9aff.png)

## Get record via query field

* In this we can get the record via queryfield and searchTerm.

### Request

![request](https://user-images.githubusercontent.com/65208936/159212184-6eb009d2-891f-42a8-bda7-117c09bfb1f4.png)

### Response

![response](https://user-images.githubusercontent.com/65208936/159212232-8de98884-cf1e-4fb2-9b73-1b68a2336fc8.png)

## Get record via query

* In this API we can get the record by passing query

Example

```
(title:james AND id : 1) OR (category : abc)
```

### Request

![Request](https://user-images.githubusercontent.com/65208936/158617439-200f236f-0821-4dab-a0c4-3ee52f43cf0f.png)

### Response

![Response](https://user-images.githubusercontent.com/65208936/158617779-83c15a09-8b67-41e6-b632-b49f080f0d95.png)
# Generate JWT Token

JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

Although JWTs can be encrypted to also provide secrecy between parties, we will focus on signed tokens. Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties. When tokens are signed using public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it.

# user-resource

Here we are generate JWT token and for that we are passing username and password which created in keycloak User section.

## Request

![JWT Request](https://user-images.githubusercontent.com/65208936/159251631-5d69d709-3d0f-451c-9aac-3943049580a4.png)

## Response

![JWT Response](https://user-images.githubusercontent.com/65208936/158611787-242866ef-4305-4176-b67e-e8e35a426757.png)

# Generate JWT Token

JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

Although JWTs can be encrypted to also provide secrecy between parties, we will focus on signed tokens. Signed tokens can verify the integrity of the claims contained within it, while encrypted tokens hide those claims from other parties. When tokens are signed using public/private key pairs, the signature also certifies that only the party holding the private key is the one that signed it.

# user-resource

Here we are generate JWT token and for that we are passing username and password which created in keycloak User section.

## Request

![JWT Request](https://user-images.githubusercontent.com/65208936/159251631-5d69d709-3d0f-451c-9aac-3943049580a4.png)

## Response

![JWT Response](https://user-images.githubusercontent.com/65208936/158611787-242866ef-4305-4176-b67e-e8e35a426757.png)


# Search Resource APIs

### 1. Get record by Query Field API

In this we can get the record via queryfield and searchTerm.

### Request

![request](https://user-images.githubusercontent.com/65208936/159212184-6eb009d2-891f-42a8-bda7-117c09bfb1f4.png)

### Response

![response](https://user-images.githubusercontent.com/65208936/159212232-8de98884-cf1e-4fb2-9b73-1b68a2336fc8.png)

### 2. Get record by Custom Query API

In this API we can get the record by passing query

Example

```
(title:james AND id : 1) OR (category : abc)
```


### Request

![Request](https://user-images.githubusercontent.com/65208936/158617439-200f236f-0821-4dab-a0c4-3ee52f43cf0f.png)

### Response

![Response](https://user-images.githubusercontent.com/65208936/158617779-83c15a09-8b67-41e6-b632-b49f080f0d95.png)
# Custom Exception

### Need For Custom Exceptions

These are the main reasons for introducing custom exceptions:
* **Business logic exceptions** – exceptions that are specific to the business logic and workflow. These help the application users or the developers understand what the exact problem is.
* To catch and provide specific treatment to a subset of existing Java exceptions

### Advantage
The Advantages of Custom Exception are as follows: 
* Greater Code Trace-ability
* Greater Code Usability
* Improved Exception Handling
* Ease in Debugging

### Types Of Custom Exceptions
* The Types of Custom Exceptions are as follows:
<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-cafb4fc6-7fff-6f41-2227-4ca10ba4f99e"><div dir="ltr" style="margin-left:0pt;" align="center">

HTTP Status Code | Error Message | HTTP Status
-- | -- | --
107 | under deletion process | UNDER_DELETION_PROCESS
108 | does not exist | TABLE_NOT_FOUND
117 | Couldn't parse the search query. | INVALID_QUERY_FORMAT
118 | Query-field validation unsuccessful. | INVALID_QUERY_FIELD
</div></b><!--EndFragment-->
</body>
</html>

### 1. Table Under Deletion
* The tables which are under deletion , cannot be used for accessing their details and updation and as well as their names cannot be used while creating a new table. For all such scenarios UNDER_DELETION_PROCESS will be thrown.

* **Request API**

![Screenshot (342)](https://user-images.githubusercontent.com/87603623/170424480-17fd4d22-3c37-42e3-b2db-87ebb9dff6a5.png)

* **Exception Response**

![Screenshot (343)](https://user-images.githubusercontent.com/87603623/170424699-37f95ea5-7a8e-4759-a650-b5969801e4f9.png)


### 2. Table Not Found
* The Table Not Found Exception is thrown when we attempt to perform various with the table which does not existing on the backend server.

* **Request API**

![Screenshot (72)](https://user-images.githubusercontent.com/68751450/170251170-1d52e97c-59e9-46d2-ab12-9e668372629a.png)

* **Exception Response**

![Screenshot (73)](https://user-images.githubusercontent.com/68751450/170251299-f7bbaf53-d58d-4f6e-8abb-9ca0a1342b9e.png)

### 3. Invalid Query Format
* The Invalid Query Format Exception is thrown when the custom query used to fetch the data is improper or not in an acceptable form by the server.

* **Request API**

![image](https://user-images.githubusercontent.com/52093993/170633431-31c725ff-fb0c-49e8-b031-74bf61261172.png)

* **Exception Response**

![image](https://user-images.githubusercontent.com/52093993/170633454-3d2ae33c-f657-45b5-9057-d36b0b119192.png)

### 4. Invalid Query Field 
* The Invalid Query Field Exception is thrown when we try to pass a invalid query field such as an underscore or any other special character.

* **Request API**

![Screenshot (344)](https://user-images.githubusercontent.com/87603623/170426791-d8c0cb1b-f8c5-45ee-a0c0-744e54c067ba.png)

* **Exception Response**

![Screenshot (345)](https://user-images.githubusercontent.com/87603623/170427009-d452e193-f741-46cc-b4a5-e2901450f308.png)


# Negative Test Cases

* In Search as a Service product we got some positive response like 200 for successful and as well as we got some negative response resulting in request to be a Bad Request.

# Search Resource APIs
* In Search Resource we have two API's one is for fetching the data using query field and other is by using custom query. In both the cases if we attempt to fetch the records while the server is down or not available , then we would be getting response as 400 along with message stating connection refused by the server. For example , here we would be executing custom query request. 

### Request

![image](https://user-images.githubusercontent.com/52093993/170659127-2f640ada-f53c-4d9f-a8a6-1ada67d3a4c4.png)

### Response

![image](https://user-images.githubusercontent.com/52093993/170659191-06e7a04d-65f4-487c-b4a3-b017240ad00b.png)

