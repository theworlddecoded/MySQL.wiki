```mysql
CREATE TABLE cars2 LIKE cars
ALTER TABLE cars2 ADD UNIQUE INDEX unique_color(color)
INSERT IGNORE into cars2 (select * from cars)
```