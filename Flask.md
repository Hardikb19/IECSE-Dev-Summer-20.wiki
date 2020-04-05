For the first task, we will be creating simple backend applications using Flask, firstly we will build a simple Hello World App in Flask.

[Check it out here.](https://pythonprogramminglanguage.com/flask-hello-world/)

This is the most basic flask application.

```python
from flask import Flask # Here we import the flask package into our python application.

app = Flask(__name__) # Defines an instance of a flask application.

@app.route('/') # This an example of a decorator, which adds extra functionality to the index function.
def index():
    return 'Hello World from Python Flask!' 

app.run(host='0.0.0.0', port=5000) # Runs the application on localhost at port 5000
```

Now if you run this python script and go to `localhost:5000/` in your browser you can see the above text that we return from our function.

To run this script 
```
python3 app.py
```

Decorators are very powerful and useful tool in Python since it allows programmers to modify the behaviour of function or class. Decorators allow us to wrap another function in order to extend the behaviour of the wrapped function, without permanently modifying it.

`@app.route('/')`

This line is a decorator when we go to _localhost:5000/_ we are routed to this function `def index():`, so basically we added some functionality without editing or changing our main function.

### Routing 

Any web application can have multiple routes. In flask, it's mapping a given URL to a python function.

```python
@app.route('/hello')
def helloIndex():
    return 'Hello World from a different route!'
```

Here the route is `('/hello')` and it is mapped to a function that is `def helloIndex():`