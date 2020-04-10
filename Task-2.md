We now come to Task 2 \
if you are up to speed with the resources of NoSQL and PyMongo, we need you to create routes which you will use to maintain a database, you can create multiple tables if you need. We require minimum 2 routes which will be used to add data to database, and 3 routes to access it. You can use the previous routes created and add new routes for the aforesaid purpose.

## For example

```python
from flask import Flask
from flask import jsonify
from flask import request
from flask_pymongo import PyMongo

app = Flask(__name__)

app.config['MONGO_DBNAME'] = 'restdb'
app.config['MONGO_URI'] = 'mongodb://localhost:27017/restdb'

mongo = PyMongo(app)

@app.route('/star', methods=['GET'])
def get_all_stars():
  star = mongo.db.stars
  output = []
  for s in star.find():
    output.append({'name' : s['name'], 'distance' : s['distance']})
  return jsonify({'result' : output})

@app.route('/star/', methods=['GET'])
def get_one_star(name):
  star = mongo.db.stars
  s = star.find_one({'name' : name})
  if s:
    output = {'name' : s['name'], 'distance' : s['distance']}
  else:
    output = "No such name"
  return jsonify({'result' : output})

@app.route('/star', methods=['POST'])
def add_star():
  star = mongo.db.stars
  name = request.json['name']
  distance = request.json['distance']
  star_id = star.insert({'name': name, 'distance': distance})
  new_star = star.find_one({'_id': star_id })
  output = {'name' : new_star['name'], 'distance' : new_star['distance']}
  return jsonify({'result' : output})

if __name__ == '__main__':
    app.run(debug=True)
```

This code provides you with a database for stars with 2 GET request and 1 POST request to add star information to database

> Get request on route /star/

![GET](https://www.bogotobogo.com/python/images/MongoDB/FlaskRESTAPI/GETRequestOne.png)

> POST request on route /star

![POST](https://www.bogotobogo.com/python/images/MongoDB/FlaskRESTAPI/POST-Request.png)