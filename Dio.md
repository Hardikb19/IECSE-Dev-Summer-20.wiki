 Fetching Data from APIs

To fetch data from an API you can use the Dio package.
Dio is a package in flutter that can be used to send get or post requests and to download files.

## Encoding and Decoding JSON

To encode or decode JSONs back and forth to Maps in Dart, we will use the dart:convert package. \
https://medium.com/flutter-community/parsing-complex-json-in-flutter-747c46655f51 \
Essentially,
```dart
import 'dart:convert';

main() {
  String exampleJsonString = '{"a": 1, "b": "c"}'; 
  Map jsonDecoded = json.decode(exampleJsonString);
  ....
  Map exampleMapData = { "data" : 1 };
  String jsonEncoded = json.encode(exampleMapData);
  ....
}
```

Before we dive deep into HTTP Requests and the client we use for it in Flutter, we shall try to understand asynchronous programming in Dart i.e. Futures, async and await. \
An asynchronous operation executes in a thread, separate from the main application thread. When an application calls a method to perform an operation asynchronously, the application can continue executing while the asynchronous method performs its task. \
Refer the following link, \
https://www.tutorialspoint.com/dart_programming/dart_programming_async.htm

Now we'll look into Dio, The HTTP client most commonly used in Dart. \
https://pub.flutter-io.cn/packages/dio

We will use this to make GET and POST requests to interact with our API.

A simple example,
```dart
import 'package:dio/dio.dart';
void getHttp() async {
  try {
    Response response = await Dio().get("http://www.google.cn");
    print(response);
  } catch (e) {
    print(e);
  }
}
```

Refer https://pub.flutter-io.cn/packages/dio#examples for more examples.

You can use different states to update your app after data has been fetched. \
For example, 
```dart
void fetchData() async {
  try {
    Response response = await Dio().get("http://api.icndb.com/jokes/random");
    Map dat = response.data;
    if( dat['type'] == 'success' ){
      setState( (){
        _dataToBeDisplayed = dat['value']['joke'];
      } );   
    }
  } catch (e) {
    print(e);
  }
}
```
Or you can use a [FutureBuilder](https://api.flutter.dev/flutter/widgets/FutureBuilder-class.html), one of the Async Widgets. \
https://flutter.dev/docs/development/ui/widgets/async
```dart
FutureBuilder(
  future: Dio().get("http://api.icndb.com/jokes/random"),
  builder: (context,snapshot){
    if( !snapshot.hasData ) return CircularProgressIndicator();
    else if( snapshot.hasError ) return Text('Error');
    else{
      Response response = snapshot.data;
      Map dat = response.data;
      if( dat['type'] == 'success' ){
        return Text(dat['value']['joke']);  
      }else{
        return Text('Error');
      }
    }
  },
)
```

## Using the Dio Package
Import the dio package using the line:

```Dart
import 'package:dio/dio.dart';
```

Also import the dart:convert and dart:async packages using:
```Dart
import 'dart:async';
import 'dart:convert';
```

To fetch the data from an api, make a function like the one below:

```Dart
Future<Map> getData() async {
Response response = await Dio().get("_insert api link here_");
print(response);
return json.decode(response.body);
}
```

A Future is used to represent a potential value, or error, that will be available at some time in the future.

## Displaying the Data
If you notice that when you are fetching data, your code initially has nothing to render on screen so you get a red error screen, now you need to build the data at runtime so that live data can be displayed to the User

We use the FutureBuilder widget for this purpose.

```Dart
  Widget displayData()
  {
    return new FutureBuilder(future: getData() ,
                  builder: (BuildContext context, AsyncSnapshot<Map> snapshot){

                    if(snapshot.hasData)
                    {
                          return ....
                    }
          }
}
```
FutureBuilder is a widget that builds itself based on the latest snapshot of interaction with a Future.

Links :
- [Async and Await in Flutter](https://youtu.be/g9Uk1Xou0m4)
- [Future Builder](https://www.youtube.com/watch?v=EwHMSxSWIvQ&t=25s)