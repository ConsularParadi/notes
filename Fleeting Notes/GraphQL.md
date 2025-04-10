 **Type**: API Query Language / Data Query Protocol
 **Purpose**: Used to query and manipulate data in a flexible way. It allows clients to request exactly the data they need from multiple services or resources in one request, instead of over-fetching or under-fetching data like traditional REST APIs.
 **Communication Style**: Typically over HTTP (though it can work over other protocols). It uses a single endpoint to handle multiple types of queries and mutations.
 **Best For**: Scenarios where you want to optimize data retrieval, such as in frontend applications that need to consume data from multiple backend services.

##### Schema
All possible data that a cilent can query from the server. Helps in query and mutation

Two type:
Types and Input
##### Query
Gets data from server
##### Resolver
Fetches data from multiple sources and organizes them in requested format.
##### Mutation
Modifies data on sever

| REST                       | GRAPHQL                                                |
| -------------------------- | ------------------------------------------------------ |
| Returns full dataset.      | Query based fetching.                                  |
| Better for CRUD.           | Better for complex data requests.                      |
| Ex: Ecommerce user orders. | Ex: Financial tools that aggregate all financial info. |




