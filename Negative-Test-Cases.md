# Description

* In Search as a Service product we got some positive response like 200 for successful and as well as we got some negative response resulting in request to be a Bad Request.

# Search Resource APIs
* In Search Resource we have two API's one is for fetching the data using query field and other is by using custom query. In both the cases if we attempt to fetch the records while the server is down or not available , then we would be getting response as 400 along with message stating connection refused by the server. For example , here we would be executing custom query request. 

### Request

![image](https://user-images.githubusercontent.com/52093993/170659127-2f640ada-f53c-4d9f-a8a6-1ada67d3a4c4.png)

### Response

![image](https://user-images.githubusercontent.com/52093993/170659191-06e7a04d-65f4-487c-b4a3-b017240ad00b.png)
