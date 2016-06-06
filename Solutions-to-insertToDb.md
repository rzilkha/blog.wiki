#Solution 1 - Insert 1 at a time
```java

private BufferedReader getBufferedReader(String csvFile) throws FileNotFoundException {
     BufferedReader br;
     br = new BufferedReader(new FileReader(csvFile));
     return br;
}
public void insertInputToDb(String csvFile, int townId) throws IOException {
        BufferedReader br = getBufferedReader(csvFile);
        String line="";
        String insertQuery =
            "insert into survey_results (`person_id`,`town_id`,survey_answers) values(?,?,?)";
        boolean firstSkipped = false;
        while ((line = br.readLine()) != null) {
            if (!firstSkipped) {
                firstSkipped = true;
                continue;
            }
            Record record = createRecord(line.split(","), townId);
            jdbcTemplate.update(insertQuery, preparedStatement -> {
                preparedStatement.setInt(1, record.personId);
                preparedStatement.setInt(2, record.townId);
                preparedStatement.setString(3, record.surveyAnswers);
            });
        }
    }

```

#Solution 2 - Use jdbc batches
```java
 public void insertInputToDbBatch(String csvFile, int townId) throws IOException, SQLException {

        DataSource ds = jdbcTemplate.getDataSource();
        Connection connection = ds.getConnection();
        connection.setAutoCommit(false);
        BufferedReader br = getBufferedReader(csvFile);
        String line="";
        String insertQuery =
            "insert into survey_results (`person_id`,`town_id`,survey_answers) values(?,?,?)";
        PreparedStatement preparedStatement = connection.prepareStatement(insertQuery);
        boolean firstSkipped = false;
        List<Record> records = new ArrayList<>();
        int i=0;
        while ((line = br.readLine()) != null) {
            if (!firstSkipped) {
                firstSkipped = true;
                continue;
            }
            Record record = createRecord(line.split(","), townId);
            preparedStatement.setInt(1,record.personId);
            preparedStatement.setInt(2, record.townId);
            preparedStatement.setString(3, record.surveyAnswers);
            preparedStatement.addBatch();
            records.add(record);
        }

        preparedStatement.executeBatch();
        connection.commit();
        connection.close();
       // loadBatch(insertQuery, records);

    }

```
#Solution 3 - Multiple 1k small batches
```java
   public void insertInputToDbDividedBatches(String csvFile, int townId)
        throws IOException, SQLException {
        DataSource ds = jdbcTemplate.getDataSource();
        Connection connection = ds.getConnection();
        connection.setAutoCommit(false);
        BufferedReader br = getBufferedReader(csvFile);
        String line="";
        String insertQuery =
            "insert into survey_results (`person_id`,`town_id`,survey_answers) values(?,?,?)";
        PreparedStatement preparedStatement = connection.prepareStatement(insertQuery);
        boolean firstSkipped = false;
        List<Record> records = new ArrayList<>();
        int count=0;
        while ((line = br.readLine()) != null) {
            if (!firstSkipped) {
                firstSkipped = true;
                continue;
            }
            count++;
            Record record = createRecord(line.split(","), townId);
            records.add(record);

            preparedStatement.setInt(1,record.personId);
            preparedStatement.setInt(2, record.townId);
            preparedStatement.setString(3, record.surveyAnswers);
            preparedStatement.addBatch();

            if(count%1000==0){
                preparedStatement.executeBatch();
                preparedStatement.clearBatch();
            }
           
        }
        if(records.size()>0){
            preparedStatement.executeBatch();
            preparedStatement.clearBatch();
        }
        connection.commit();
        connection.close();
 ```
#Solution 4 - create mysql input csv file and use LoadFromFile
```java
    public void insertInputToDbByLoadFromFile(String csvFile, int townId) throws IOException {
        BufferedReader br = getBufferedReader(csvFile);
        String line;
        boolean firstSkipped = false;
        String tempFile = "C:\\examples\\temp.csv";
        FileWriter csvFileWriter = new FileWriter(tempFile);
        Stopwatch watch = Stopwatch.createStarted();
        while ((line = br.readLine()) != null) {
            if (!firstSkipped) {
                firstSkipped = true;
                continue;
            }
            Record record = createRecord(line.split(","), townId);
            csvFileWriter.write(String
                .format("%d,%d,%s", record.personId, record.townId, StringEscapeUtils.escapeCsv(record.surveyAnswers)));
            csvFileWriter.write("\n");
        }
        csvFileWriter.close();
        tempFile = tempFile.replaceAll("\\\\","\\\\\\\\");
        String loadFromFileQuery = String.format(
            "LOAD DATA LOCAL INFILE '%s' INTO TABLE survey_results  FIELDS TERMINATED BY ',' ESCAPED BY '\"' ENCLOSED BY '\"' LINES TERMINATED BY '\\n' ",
            tempFile);
        jdbcTemplate.execute(loadFromFileQuery);
    }
```

#Solution 5 - use jdbc input stream load 
```java
  String query =
            "LOAD DATA LOCAL INFILE 'input.csv' INTO TABLE survey_results  FIELDS TERMINATED BY ',' ESCAPED BY '\"' ENCLOSED BY '\"' LINES TERMINATED BY '\\n'";
        Connection conn = jdbcTemplate.getDataSource().getConnection();
        PreparedStatement statement;
        statement = conn.prepareStatement(query);
        com.mysql.jdbc.PreparedStatement mysqlStatement;
        mysqlStatement = statement.unwrap(com.mysql.jdbc.PreparedStatement.class);
        mysqlStatement.setLocalInfileInputStream(new CustomInputStream(getBufferedReader(csvFile),townId));
        mysqlStatement.execute();
```
## Custom input stream implementation 

 
```java
 
package com.leadspace.bulk.target.list.amq;
import com.google.gson.Gson;
import org.apache.commons.lang3.StringEscapeUtils;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStream;
import java.util.ArrayList;
import java.util.List;

public class CustomInputStream extends InputStream {
    BufferedReader bufferedReader;
    private Gson gson = new Gson();
    private int townId;
    private byte[] currentRecord;
    private int currentBufferIndex;

    public CustomInputStream(BufferedReader bufferedReader, int townId) throws IOException {
        this.bufferedReader = bufferedReader;
        this.townId = townId;
        //skip headers
        bufferedReader.readLine();
        getNextRecord();
    }

    private void getNextRecord() throws IOException {
        String csvLineString = bufferedReader.readLine();
        String[] csvLine;
        if(csvLineString!=null){
            csvLine = csvLineString.split(",");
        }else{
            currentRecord=null;
            return;
        }
        currentBufferIndex=0;
        StringBuilder builder = new StringBuilder();
        int personId = 0;
        personId = Integer.valueOf(csvLine[0]);
        String question1 = csvLine[1];
        String question2 = csvLine[2];
        String question3 = csvLine[3];
        List<String> surveyAnswers = new ArrayList<>();
        surveyAnswers.add(question1);
        surveyAnswers.add(question2);
        surveyAnswers.add(question3);
        String surveyAnswersJson = gson.toJson(surveyAnswers);
        builder.append(String
            .format("%d,%d,%s", personId, townId, StringEscapeUtils.escapeCsv(surveyAnswersJson)));
        builder.append("\n");
        currentRecord = builder.toString().getBytes();
    }

    @Override public int read() throws IOException {
        if (currentRecord == null) {
            return -1;
        }
        if (currentBufferIndex == currentRecord.length) {
            getNextRecord();
            currentBufferIndex = 0;
            if (currentRecord == null) {
                return -1;
            }
        }
        int retValue = currentRecord[currentBufferIndex];
        currentBufferIndex++;
        return retValue;
    }
}

```
  