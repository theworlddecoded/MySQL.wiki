```mysql
CREATE DATABASE site1 CHARACTER SET utf8 COLLATE utf8_general_ci;
CREATE DATABASE site2 CHARACTER SET utf8 COLLATE utf8_general_ci;

CREATE USER 'user1'@'localhost' IDENTIFIED BY 'password1';
CREATE USER 'user2'@'localhost' IDENTIFIED BY 'password2';

GRANT ALL ON site1.* TO 'user1'@'localhost';
GRANT ALL ON site2.* TO 'user2'@'localhost';

FLUSH PRIVILEGES;