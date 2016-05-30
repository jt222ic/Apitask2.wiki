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

"api/data/" + and the name of the file. Instead of finding on local drive shortcut C:drive, my friend told me to create a "Home", instead to easily access as root for collection. The most confusing part is to be able to remove artifact from a collection without affecting other presence files. I did not find any solution to the problem, in which Michael helped me through by removing:

Collection----> Collection in collection --> Collection in collection by Id 

2016-05-25 9:00 -21:00

Testphasing, where i try to rerun the application so the function sending the right value to each by using console.log and f12 on web browser to see for the missing part. The Most part is checking if the value is sending to DAL class and backwards.

2016-05-26 
Still in progress, trying to understand the collection part and the solution to improve the already confusing code. And at the same time i check on how to upload file with the html http://www.w3schools.com/php/php_file_upload.asp.
By adding a temporary collection if the folder Home does not exist, after it create the temporary folder, the "HOME" folder will be added and the collection will keep adding from the sources "HOME".

2016-05-27

This time i started to jump on client, where i instantiate all the necessary classes and a Master controller to communicate between the server and client. The MasterController will have the role to as Admin, where you are free to choose the available options to pick ("CREATE Collection, Create Artifact, Remove etc). The view class will handle the display of the server, which consist of two classes so far, one for rendering borderpage(backgroundpage, and one for the contain of information.

 



