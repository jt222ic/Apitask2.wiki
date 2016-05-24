2016-04-17  9:00 - 21:00

I begin the day with planning exactly how Api works with connection to Client. The purpose is to find fault and be prepared for bugs. I found some good info out of stackoverflow forum regarding to the Rest API- Pattern.
http://stackoverflow.com/questions/21959312/creating-a-rest-api-using-php
The lauguage i think i will be using for the client and Api are PHP lauguage, which are required to built it on the web.

2016-04-18  10:00 - 20:00

I feel like I am stuck on a wall, where i have no clue to find or how to begin with Apitask2. I cannot decide if I will be using JSON or possibly javascript lauguage, this day I'm still sitting on Computer Lab to further develop my knowledge about Api: service and the way it is handling the file. 

2016-04-20 10:00 - 20:00

I started with the Api work by asking a friendly classmates (mi222eh, Michael), how to accomplish the task, where i could at least get some grounds on how to build up my application. Some recommend to build API separately from the client, and some other said to mix up,reason is to debug the problem easily. I started to build an artifact class, where I store Artifact info, and important thing, then I created a Collection class(Folder class we could call it ), to handle the position or location of each artifact. Because of the time constraint I asked Michael to help me and the code is inspired by him, so the code will somehow looks the same.  https://github.com/mi222eh/php-api

2016-05-23 9:00 -21:00

This time i reach a conclusion that i cannot make the api out of thin air, put at least i know how to structure up 
Artifact's function enough to understand the roles each function have. I have The RestFul pattern to help through this struggle.

2016-05-24 11:00 - 18:00

Succeeding in creating an artifact and the Path way to the artifact by creating variable with the content of searchpath:

"api/data/" + and the name of the file. Instead of finding on local drive shortcut C:drive, my friend told me to create a "Home", instead to easily access. The most confusing part is to be able to remove artifact from a collection without affecting other presence files. I did not find any solution to the problem, in which Michael helped me through by removing:

Collection----> Collection in collection --> Collection in collection by Id 



