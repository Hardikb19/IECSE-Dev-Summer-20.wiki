Welcome to the IECSE-Dev-Summer-20 wiki!

Hey guys!
Before we can begin with the tasks, there are a few things we would be needing. Here's a list to help you out
- *Python 3* ( https://www.python.org/ ) with *Flask* dependencies ( http://flask.pocoo.org/ )
- *Postman* ( https://www.getpostman.com/ )
- A text editor of your choice
- Github Student Pack, required for bonus deployment tasks ( https://education.github.com/pack )

We recommend going through basics of python first
[Python Basics](https://www.programiz.com/python-programming)

By the end you should know basic stuff like loops , functions , control statements.

Then you should get familiar with[Virtual Environment](https://www.geeksforgeeks.org/python-virtual-environment/)

## Flask

For the first task for making backend using Flask , we will building a simple Hello-World App in Flask.

[Check it out here.](https://pythonprogramminglanguage.com/flask-hello-world/)

This is the most basic flask application.
```python
from flask import Flask # Here we import the flask package into our python application.

app = Flask(__name__) # Defines an instance of a flask application.

@app.route('/') # This an example of a decorator , which adds an extra functionality to the index function.
def index():
    return 'Hello World from Python Flask!' 

app.run(host='0.0.0.0', port=5000) # Runs the application on localhost at port 5000
```

### Routing 

Any web application can have multiple routes. In flask it's basically mapping a given url to a python function.

```python
@app.route('/hello')
def helloIndex():
    return 'Hello World from a different route!'
```

Here the routes is `('/hello')` and it is mapped to a function that is `def helloIndex():`

