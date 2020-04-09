For using **MongoDB** with python we need to use a python driver to access the Mongo Database.

Firstly we need to install [MongoDB.](https://docs.mongodb.com/manual/installation/)

We need to install **pymongo** with **pip**.

`pip3 install pymongo`

### Create a Database

```python
import pymongo

client = pymongo.MongoClient("mongodb://localhost:27017/")

db = client["mydatabase"]
```

### Create a Collection

```python

user = db["users"] 

```


### Inserting a document

```python

data = { "name": "Nitigya", "surname": "Kapoor" }

res = user.insert_one(data)

```

### Inserting multiple documents

```python

datalist = [
  { "name": "Hardik", "surname": "Bharunt"},
  { "name": "Nitigya", "surname": "Kapoor" }
]

res = user.insert_many(datalist)

```


### Finding a document 

```python

res = user.find_one()
print(res) # This will return the first occurence in the selection

```

There are so many more operations like querying data from the collection, deleting, updating records.

Check them out [here.](https://www.w3schools.com/python/python_mongodb_create_db.asp)