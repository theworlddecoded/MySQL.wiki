> replace "DATABASE_NAME"

> replace "TABLE_NAME"

```mysql
SELECT column_name 
FROM information_schema.columns 
WHERE table_schema = "DATABASE_NAME" AND table_name LIKE "TABLE_NAME%";
```