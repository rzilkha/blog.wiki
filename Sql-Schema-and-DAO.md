#Schema 
```sql
 CREATE TABLE surveys.survery_results (
`id` INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
person_id int  ,
town_id int  ,
survery_answers text 
)ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

#DAO
```java
public class Record {
    public int personId;
    public String surveryAnswers;
    public int townId;
}

