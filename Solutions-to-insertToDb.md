#Solution 1 - Insert 1 at a time
```java
public void insertInputToDb(String csvFile, int townId) throws IOException {
        BufferedReader br = getBufferedReader(csvFile);
        String line="";
        String insertQuery =
            "insert into survery_results (`person_id`,`town_id`,survery_answers) values(?,?,?)";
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
                preparedStatement.setString(3, record.surveryAnswers);
            });
        }
    }

```

#Solution 2 - Use batch jdbcTemplate batch Insert
```java
  public void insertInputToDbBatch(String csvFile, int townId) throws IOException {
        BufferedReader br = getBufferedReader(csvFile);
        String line="";
        String insertQuery =
            "insert into survery_results (`person_id`,`town_id`,survery_answers) values(?,?,?)";
        boolean firstSkipped = false;
        List<Record> records = new ArrayList<>();
        while ((line = br.readLine()) != null) {
            if (!firstSkipped) {
                firstSkipped = true;
                continue;
            }
            Record record = createRecord(line.split(","), townId);
            records.add(record);
        }

        jdbcTemplate.batchUpdate(insertQuery, new BatchPreparedStatementSetter() {
            @Override public void setValues(PreparedStatement preparedStatement, int i)
                throws SQLException {
                Record record = records.get(i);
                preparedStatement.setInt(1, record.personId);
                preparedStatement.setInt(2, record.townId);
                preparedStatement.setString(3, record.surveryAnswers);
            }

            @Override public int getBatchSize() {
                return records.size();
            }
        });

    }

 ```
#Solution 4 - create mysql input csv file and use LoadFromFile
```java
   public void insertInputToDbByLoadFromFile(String csvFile, int townId) throws IOException {
        BufferedReader br = getBufferedReader(csvFile);
        String line;
        boolean firstSkipped = false;
        String tempFile = "C:\\examples\\temp.csv";
        FileWriter csvFileWriter = new FileWriter(tempFile);
        while ((line = br.readLine()) != null) {
            if (!firstSkipped) {
                firstSkipped = true;
                continue;
            }
            Record record = createRecord(line.split(","), townId);
            csvFileWriter.write(String
                .format("%d,%d,\"%s\"", record.personId, record.townId, record.surveryAnswers));
            csvFileWriter.write("\n");
        }
        csvFileWriter.close();
        tempFile = tempFile.replaceAll("\\\\","\\\\\\\\");
        String loadFromFileQuery = String.format(
            "LOAD DATA LOCAL INFILE '%s' INTO TABLE survery_results  FIELDS TERMINATED BY ',' ESCAPED BY '\"' ENCLOSED BY '\"' LINES TERMINATED BY '\\n' ",
            tempFile);
        jdbcTemplate.execute(loadFromFileQuery);
    }
```
#Solution 5 - Use Inputstream at
```java
 public void insertInputToDbByLoadFromInputStream(String csvFile, int townId)
        throws IOException, SQLException {
        BufferedReader br = getBufferedReader(csvFile);
        String line;
         boolean firstSkipped = false;
        List<InputStream> inputStreams = new ArrayList<>();
        while ((line = br.readLine()) != null) {
            StringBuilder builder = new StringBuilder();
            if (!firstSkipped) {
                firstSkipped = true;
                continue;
            }
            Record record = createRecord(line.split(","), townId);
            builder.append(String
                .format("%d,%d,\"%s\"", record.personId, record.townId, record.surveryAnswers));
            builder.append("\n");
            byte[] lineByteArray = builder.toString().getBytes();
            inputStreams.add(new ByteArrayInputStream(lineByteArray));
        }
        SequenceInputStream sequenceInputStream = new SequenceInputStream(Collections.enumeration(inputStreams));
        String query =
            "LOAD DATA LOCAL INFILE 'input.csv' INTO TABLE survery_results  FIELDS TERMINATED BY ',' ESCAPED BY '\"' ENCLOSED BY '\"' LINES TERMINATED BY '\\n'";
        Connection conn = jdbcTemplate.getDataSource().getConnection();
        PreparedStatement statement;
        statement = conn.prepareStatement(query);
        com.mysql.jdbc.PreparedStatement mysqlStatement = null;
        mysqlStatement = statement.unwrap(com.mysql.jdbc.PreparedStatement.class);
         if (mysqlStatement == null) {
            return;
        }
        mysqlStatement.setLocalInfileInputStream(sequenceInputStream);
        mysqlStatement.execute();
    }