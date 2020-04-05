For this task we want all of you to be prepared with the resources provided and create a program on python using flask and host it in PythonAnywhere. Your program should handle POST and GET requests.

Here is an example code for you
```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route('/check',methods=['POST','GET'])
def test():
    req_body = request.get_json()#holds the request body
    if(request.method == 'POST'): #checks if its a POST request
        if("name" in req_body["data"]): #if proper data is sent, you give this as response for POST request
            return jsonify({
                 "you said":req_body["data"]
                })
        else:
            return 'Send Data Correctly' #handles if data is missing
    elif(request.method == 'GET'): # Checks if it is a GET request
        return '<html><head><title>Get Request</title></head><body><h1>I got a GET Request</h1><p>'+reqg+'</p></body></html>' 
#returns an HTML doc to render

if __name__ == '__main__':
    app.run()
```

You can check the above program hosted on this url \
https://dahardik.pythonanywhere.com/check

This will take handle both GET and POST request, to get desired response your request body should be in this format
```javascript


{
  "data":"my name is ...." //Gives you proper response
}
//request body like this
{
  "data":"hello"
}
//OR
{
  "abc":"xyz"
}
//Will not give you correct response for a POST request


```

> Send the url and routes for the program you host on the discord server for your mentors to test