# Upload Data to Server Side

 Before the data uploading process, make sure the table columns created in 
 server side is using collate utf8_bin.


* Use the following script to generate the table column collation change commands

```sql
SELECT CONCAT( 
     'ALTER TABLE `', TABLE_SCHEMA, '`.`', TABLE_NAME,
     '` CHANGE `', COLUMN_NAME, '` `', COLUMN_NAME, '` ',
     COLUMN_TYPE, ' CHARACTER SET ', CHARACTER_SET_NAME,
     ' COLLATE utf8_bin;'
   )
  FROM information_schema.COLUMNS
  where TABLE_SCHEMA   = 'abap'
    and COLLATION_NAME = 'utf8_general_ci'
    and COLUMN_KEY = 'PRI'
  order by TABLE_NAME, COLUMN_NAME;
```

* Run the generated SQL commands before triggering the data transfer process
