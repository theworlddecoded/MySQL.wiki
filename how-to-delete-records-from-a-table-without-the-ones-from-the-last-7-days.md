#### we will keep the records newer than 7 days and delete the rest

```mysql
DELETE FROM table_name 
WHERE (TO_DAYS(CURRENT_DATE)-TO_DAYS(date_column_from_table))>=7;
```