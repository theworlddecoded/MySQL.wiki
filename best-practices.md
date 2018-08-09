#### ORDER BY
>DO NOT USE IT , it will slow down the query
#### LIMIT 1
>USE IT , when you are 100% sure that you have only one result , the select WILL not search the table when he will find a result

#### allow NULL values fields in a table column
>DO NOT USE IT , if you have this values in a column
* 1
* 2
* 0
* NULL
```mysql
SELECT * FROM test WHERE column!='1'
```
> the null value is not returned ... this is the only query that will return that value
```mysql
SELECT * FROM test WHERE column is null
```
#### USE only InnoDB engine
> If you have a JOIN with (MyISAM and InnoDB) it will use "TABLE LOCK" instead of "ROW LOCK"