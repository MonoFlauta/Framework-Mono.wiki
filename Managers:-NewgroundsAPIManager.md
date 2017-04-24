The NewgroundsAPIManager.as script will help you as a facade of the Newgrounds API. The goal of this facade is to make things easier when using the api. Though most of them are already simple, it will simplify a few more. Note: You will need a public static instance of mono in the Main.as

## How to start the NewgroundsAPIManager
In order to start the manager you will need first to have a public static instance of mono in the Main.as.

Once you already have it, just create an instance of the NewgroundsAPIManager.as doing something like this:

    newgroundsAPIManager = new NewgroundsAPIManager("theIdGoesHere", "theAPIEncryptGoesHere", Main.mono.mainStage);

The first parameter is the id of the project, the second is the api encrypt code and the third is a display object. The last one you can get it from Mono.as

Once you have this, you can use all the functions from it.