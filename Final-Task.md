This will be the final task for the backend part, next we will start with flutter or swift whichever you feel like learning. 

As we will integrate the final API that you make with App. So the final project for this project, you guys will have an app which will take a picture of something, then using the ML kit by firebase which will return with the details of the that, and using that you using the Wikipedia package, we will display the details about that product.

So for this part, we need to make an API that interacts with the Wikipedia package. For example, you make a post request about "MacOS" it should return the first paragraph on the Wikipedia page.

To decrease the number of times we use the Wikipedia package, we will store the results and also cache the data, caching is much faster than retrieving data from the database. 

So suppose a user makes a request about "MacOS", you need cache the result for some short amount of time and then also store in MongoDB. Now after some time let's say another user requests for "MacOS", we will check the cache first and then if the cache has expired we will check the database, and then if suppose it's the first time then we make another request. 

We will use Redis as our cache, learn about using Redis and python here: https://opensource.com/article/18/4/how-build-hello-redis-with-python
 