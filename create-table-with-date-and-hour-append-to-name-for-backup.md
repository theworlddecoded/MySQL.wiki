```mysql
SET @date_and_hour = CONCAT(REPLACE(CURDATE(),"-","_"),"_hour_",REPLACE(CURRENT_TIME(),":","_"));

SET @table_name = "cars";

SET @create_table = CONCAT("create table _backup_",@table_name,"_",@date_and_hour," like ",@table_name);

PREPARE create_query from @create_table;
EXECUTE create_query;
DEALLOCATE PREPARE create_query;
```

#### tables
>cars

>_backup_cars_2017_02_15_hour_09_28_33
