**REST** or RESTful API design (Representational State Transfer) is designed to take advantage of existing protocols. While REST can be used over nearly any protocol, it usually takes advantage of HTTP when used for Web APIs. 

If you don't know what API's are read them about [here.](https://github.com/Hardikb19/IECSE-Dev-Winter-19/wiki/Understanding-APIs)

There are some protocols that need to be followed while making **REST API's** -

1. Each operation uses its own HTTP method:

```

GET - getting the information
POST - creation
PUT - update (modification)
DELETE - removal

```

All these methods (operations) are generally called [CRUD.](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete)

2. All resources in REST are entities. They can be independent like:

```

GET /members - get all members
GET /member/123 - get a particular member with id = 123

```
3. Information is transferred using some light-weight representation of the data like **XML** or **JSON**.

4. The most important of this design is the [Client-Server](https://www.geeksforgeeks.org/client-server-model/) model, where we separate the user interface from the backend.

Further Reading - https://www.mulesoft.com/resources/api/what-is-rest-api-design
