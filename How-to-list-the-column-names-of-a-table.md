> replace "HERE_DATABASE_NAME"

> replace "HERE_TABLE_NAME"

```mysql
SELECT column_name 
from information_schema.columns 
where table_schema = "HERE_DATABASE_NAME" and table_name like "HERE_TABLE_NAME%";
```