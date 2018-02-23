Garry did pipeline and CI stuff, we can make new tasks. Looks great.

Mandy and Maggie are half or more than half done scrapper, boys can test their key word algorithms but everyone needs testing and documentation. 

We can get a csv from the nserc site but then we have to go through and only get the ualberta info. This is a lot of work. We will deal with researcher id and orc id first.

We currently are skipping the elastic search tests until we can better mock an elastic search. Currently docker is creating struggles for us to test things. We need tests for everything else though.

Each 'team' is meeting again before classes start.

Team development does not need docker. Docker will just be for deployment.

We need to make a scrapp to json file to help out kengen guys.

Maybe get google scholar link eventually for scrapper

What we will do:
* garry will document everything he wrote, write the api for reading the publications.json 
* Lane/Mike/Dennis - take object, make to text and throw the keywords back


Elastic search demo:
* three things runing:
    * run.py
    * elastic search
    * kabana - to see elastic search
* local host: 8901
* get gross post man
* post a json object, with data thing, expecting a list of objects, 
* making a post saves things, want a 200 sign, refresh now there is 400 and some, this is how the scrapper should be getting info. 