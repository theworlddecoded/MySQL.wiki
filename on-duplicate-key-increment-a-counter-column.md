>you can use the PRIMARY KEY to check for duplicates and increment a counter column.

```mysql
CREATE TABLE `log` (
	`ip` VARCHAR(255) NOT NULL,
	`counter` BIGINT(20) UNSIGNED NOT NULL DEFAULT '1',
	PRIMARY KEY (`ip`)
);

insert into log (ip) VALUES ("192.168.0.1") ON DUPLICATE KEY UPDATE counter = counter+1;
insert into log (ip) VALUES ("192.168.0.1") ON DUPLICATE KEY UPDATE counter = counter+1;
...
insert into log (ip) VALUES ("192.168.0.2") ON DUPLICATE KEY UPDATE counter = counter+1;
```
```less
"192.168.0.1"	"2"
"192.168.0.2"	"1"
```