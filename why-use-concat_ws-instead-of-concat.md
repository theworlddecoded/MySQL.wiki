### CONCAT
```mysql
select CONCAT(field1,field2,null,field3) as result from table1
```
> will return NULL

***

### CONCAT_WS
```mysql
select CONCAT_WS(field1,field2,null,field3) as result from table1
```
> will return the concatenated field1,field2,field3 ...