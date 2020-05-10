 Fetching Data from APIs

To fetch data from an API you can use the Dio package.
Dio is a package in flutter that can be used to send get or post requests and to download files.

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