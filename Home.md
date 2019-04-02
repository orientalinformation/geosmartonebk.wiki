Welcome to the geosmartonebk wiki!
# script create database
> CREATE TABLE IF NOT EXISTS users (
>     id INT AUTO_INCREMENT,
>     username VARCHAR(255) NOT NULL,
>     email VARCHAR(255) NOT NULL,
>     password VARCHAR(255) NOT NULL,
>     status TINYINT NOT NULL,
>     PRIMARY KEY (id)
> )  ENGINE=INNODB DEFAULT CHARSET=utf8;