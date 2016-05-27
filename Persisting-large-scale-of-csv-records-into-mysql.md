Persisting large scale of records into Mysql

Here in Leadspace we live and breathe data on a daily basis , we analyze it ,  manipulate it , merge  different chunks of data together and also persist it when required to run it through our work flows , which is what i’ve decided to write about in this post.

Some of our input files can reach up to millions of records , all of them can be pushed into our services at the very same time ,from the same file or any other input stream ,  so how exactly can we save that data without having the customer or analyst waiting for extremely long time before getting the final acknowledgement  ?  

Lets think this through.. , given the following example :

You work for a survey company and every month you are getting ~100KB csv files from different towns in your state , each contains the list of people and their votes 
Your job is to load all this records into a relational database after manipulating the record (such as jsonizing surveryAnswers) and adding additional meta data (so you can’t just load the file as mysql input since it’s not structured as you hoped it would be). 

First , lets define our schema and give a small example :

``Schema:  ``
``CREATE TABLE surveyResults (``
```id` INT NOT NULL AUTO_INCREMENT PRIMARY KEY,``
``personId int  ,``
``townId int  ,``
``surveryAnswers text ,``
``)ENGINE=InnoDB;``

 

Solution 1 
Insert each row while reading the file 

Code-snippet here 
Duration:

So what happens behind the scenes  for every single record :
Opening a TCP connection (handshake between client and service) 
Query is being sent to the server
The server insert the records and indexes
Connection closed 

Surely  we can open a single connection for the entire set of insert operations but we are still experiencing the overhead of sending 1K TCP packages through the network .
Another way would be inserting records concurrently but as we all know , developing and maintaining a multithreaded component has it’s own complexity  , let’s not forget that we also still sending 1K tcp packages through the network . 
 T =  propogation duration +  packageSize*R 





Solution 2
1 very large multiple insert query 

Yes that will definitely do the trick , but aren’t we forgetting something ? we have millions of records in our hands , can we really make such a large query and pass it through the network ?  how about a possible memory overflow  and how long will it take the query to get to the server , processed and invoked ?
 

Solution 3 - spring batch ...

Solution 4 - use Load from file command
Input.csv <- Create a mysql csv input file  out of normalized data
loadFromFile(input.csv)
Delete input.csv

Code-snippet here 
Duration:

Great ! we have a major improvement, but wait ? what about the time it takes to write the file , we also need to remember to delete it , overall it doesn’t look quite right - we write a file and use it as an input straight away  

Solution 5 - Load From Input stream 
Jdbc also enables us to write to an input stream which later be read by the load file statement and even closed automatically by the driver

Code-snippet here 
Duration:
