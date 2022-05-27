# Description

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
