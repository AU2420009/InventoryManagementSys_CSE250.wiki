## Install & Configure MariaDB on Ubuntu
* [Command-line for installation](https://www.geeksforgeeks.org/mariadb/how-to-install-configure-mariadb-on-ubuntu/)

* Brief after installation 
> Login to wsl write command: * sudo mysql -uroot -p* 
> 
> Enter your * Password* 
> 
> Verify the installation by entering the MariaDB shell and running: * sudo mysql -uroot -p* 
>
> Enter your * Password* 

***
>  CREATE DATABASE Equipment;

> CREATE TABLE IF NOT EXISTS Orders (
  OrderID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
  Title VARCHAR(100) NOT NULL,
  SalesID INT,
  BuyerID INT
);

> CREATE TABLE IF NOT EXISTS Stock (
  id INT NOT NULL PRIMARY KEY AUTO_INCREMENT
  -- You would typically add more columns like name, etc.
);

> CREATE TABLE IF NOT EXISTS Customer (
  id INT NOT NULL PRIMARY KEY AUTO_INCREMENT
  -- You would typically add more columns like series_name, etc.
);

> INSERT INTO Orders (OrderID, Title, SalesID, BuyerID) VALUES
  (1,'A',1,1),
  (2,'B',2,2),
  (3,'C',3,3),
  (4,'D',4,4),
  (5,'E',5,5),
  (6,'F',6,6),
  (7,'G',7,7); 

> SHOW DATABASES; * This display my database * 
> 
> USE Equipment; * For using particular database syntax * 
> 
> SHOW TABLES; * To know my table in Equipment * 
> 
> DESCRIBE Orders; * To View table structure for Orders * 
> 
> SELECT * FROM Orders; * To view data inside table for Orders *
> 
> SELECT OrderID, Title FROM Orders; * To check Specific Columns* 
> 
###  To know syntax click below
* [Basic Guide for Mariadb](https://mariadb.com/docs/server/mariadb-quickstart-guides/basics-guide)