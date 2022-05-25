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
</div></b><!--EndFragment-->
</body>
</html>

### 1. Table Under Deletion
* The tables which are under deletion , cannot be used for accessing their details and updation and as well as their names cannot be used while creating a new table. For all such scenarios UNDER_DELETION_PROCESS will be thrown.

### 2. Table Not Found
* The Table Not Found Exception is thrown when we attempt to perform various with the table which does not existing on the backend server.