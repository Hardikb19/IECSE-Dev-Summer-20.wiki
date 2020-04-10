For this task we want all of you to be prepared with the resources provided and create a program on python using flask and host it in PythonAnywhere. Your program should handle POST and GET requests.

Here is an example code for you
```python
from flask import Flask, request , Response, jsonify
import json

app = Flask(__name__)

data = {
    "chakshu" : {
        "email" : "chakshusaraswat@gmail.com",
        "contact": 9934127828
    },
    "jeet" : {
        "email":"jeetsmehta13@gmail.com",
        "contact" : 7990644046
    },
    "nitigya" : {
        "email" : "kapoornitigya@gmail.com",
        "contact" : 9999259584
    },
    "hardik" : {
        "email" : "hardikbharunt@gmail.com",
        "contact": 8777089724
    }
}

@app.route('/check',methods=['POST','GET'])
def test():
    content = request.get_json()#holds the request body
    if(request.method == 'POST'): #checks if its a POST request
        if "name" in content:
            try:
                name = content["name"]
                if name in data:
                    ret = {}
                    ret["name"] = name
                    ret["email"] = data[name]["email"]
                    ret["success"] = True
                    return Response( json.dumps(ret) , status = 200 , mimetype='application/json')
                else:
                    return Response( "{\"success\":\"false\"}" , status = 200 , mimetype='application/json' )
            except:
                return Response( "{\"success\":\"false\"}" , status = 200 , mimetype='application/json' )
        return Response( "{\"success\":\"false\"}" , status = 200 , mimetype='application/json' )
    elif(request.method == 'GET'): # Checks if it is a get request
        return '<html><head><title>Get Request</title></head><body><h1>I got a GET Request</h1></body></html>' 
#returns an html doc to render



if __name__ == '__main__':
    app.run(debug=True)
```

You can check the above program hosted on this url \
https://dahardik.pythonanywhere.com/check

This will take handle both GET and POST request, to get desired response your request body should be in this format
```javascript


{
  "name":"hardik" //Gives you desired response
}
//request body like this
{
  "data":"hello"
}
//OR
{
  "abc":"xyz"
}
//Will give you {success:fail} for a POST request


```

### Task

Make a route:
- /all : which handles POST request and returns name, email, contact and 3 other details, anything of your choice about the user
- /name : which handles POST request and returns name, email of about the user
- /email : - which handles POST request and returns email of the user

for all routes, request body should only take name and handle exceptions properly.

> Send the url and routes for the program you host on the discord server for your mentors to test