> replace "HERE_DATABASE_NAME"

> replace "HERE_TABLE_NAME"

```mysql
SELECT column_name 
FROM information_schema.columns 
WHERE table_schema = "HERE_DATABASE_NAME" AND table_name LIKE "HERE_TABLE_NAME%";
```