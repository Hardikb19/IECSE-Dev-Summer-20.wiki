**NoSQL** is a collection of data items represented in a **key-value store**, **document store**, **wide column** store, or a **graph database**.

We will mostly focus on the **key-value** store in this project.

# Key-value store

A key-value store generally allows for O(1) reads and writes and is often backed by memory or SSD. Datastores can maintain keys in lexicographic order, allowing efficient retrieval of key ranges. Key-value stores can allow for storing of metadata with a value.

![](https://github.com/itsnitigya/dev_resources/blob/master/Screenshot%202020-04-10%20at%203.30.36%20AM.png)

A key-value store is a basis for more complex systems such as a document store, and in some cases, a graph database.

Keys are unique here, for every key there will be some value associated with it.

We will be using **MongoDB** as our NoSQL DataBase in python.

Further Reading: https://www.mongodb.com/nosql-explained

