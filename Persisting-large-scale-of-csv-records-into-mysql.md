 Schema:
``Schema:  ``
``CREATE TABLE surveyResults (``
```id` INT NOT NULL AUTO_INCREMENT PRIMARY KEY,``
``personId int  ,``
``townId int  ,``
``surveryAnswers text ,``
``)ENGINE=InnoDB;``

 DAO  
` public class Record {`
    `public int personId;`

    `public String surveryAnswers;`
    `public int townId;`
`}`
