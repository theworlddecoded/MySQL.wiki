### CONCAT
```mysql
SELECT CONCAT(field1,field2,null,field3) AS result 
FROM table1
```
> will return NULL

***

### CONCAT_WS
```mysql
SELECT CONCAT_WS(field1,field2,null,field3) AS result 
FROM table1
```
> will return the concatenated field1,field2,field3 ...