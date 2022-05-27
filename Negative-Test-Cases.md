# Description

* In Search as a Service product we got some positive response like 200 for successful and as well as we got some negative response resulting in request to be a Bad Request.

# Search Resource APIs
* In Search Resource we have two API's one is for fetching the data using query field and other is by using custom query. In both the cases if we attempt to fetch the records while the server is down or not available , then we would be getting response as 400 along with message stating connection refused by the server. For example , here we would be executing query field api. 