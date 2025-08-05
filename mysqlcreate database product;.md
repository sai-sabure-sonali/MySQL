##### **1)Products table**



mysql>create database product;



mysql> use product;

Database changed



mysql> insert into product values(101,'Laptop','Electronics',500.00),(102,'Smartphone','Electronics',300.00),(103,'Headphones','Electronics',30.00),(104,'Keyboard','Electronics',20.00),(105,'Mouse','Electronics',15.00);

Query OK, 5 rows affected (0.01 sec)

Records: 5  Duplicates: 0  Warnings: 0



mysql> select\* from product;

+------------+------------+-------------+------------+

| product\_id | name       | category    | unit\_price |

+------------+------------+-------------+------------+

|        101 | Laptop     | Electronics |     500.00 |

|        102 | Smartphone | Electronics |     300.00 |

|        103 | Headphones | Electronics |      30.00 |

|        104 | Keyboard   | Electronics |      20.00 |

|        105 | Mouse      | Electronics |      15.00 |

+------------+------------+-------------+------------+

6 rows in set (0.00 sec)



mysql> select product\_id,unit\_price from product;

+------------+------------+

| product\_id | unit\_price |

+------------+------------+

|        101 |     500.00 |

|        102 |     300.00 |

|        103 |      30.00 |

|        104 |      20.00 |

|        105 |      15.00 |

+------------+------------+

6 rows in set (0.00 sec)



mysql> select \* from product where category='Electronics';

+------------+------------+-------------+------------+

| product\_id | name       | category    | unit\_price |

+------------+------------+-------------+------------+

|        101 | Laptop     | Electronics |     500.00 |

|        102 | Smartphone | Electronics |     300.00 |

|        103 | Headphones | Electronics |      30.00 |

|        104 | Keyboard   | Electronics |      20.00 |

|        105 | Mouse      | Electronics |      15.00 |

+------------+------------+-------------+------------+

6 rows in set (0.00 sec)



mysql> select product\_id,name from product where unit\_price>100;

+------------+------------+

| product\_id | name       |

+------------+------------+

|        101 | Laptop     |

|        102 | Smartphone |

+------------+------------+

3 rows in set (0.00 sec)



mysql> select avg(unit\_price) from product;

+-----------------+

| avg(unit\_price) |

+-----------------+

|      227.500000 |

+-----------------+

1 row in set (0.00 sec)



mysql> select name,unit\_price from product where unit\_price=(select max(unit\_price)from product);

+--------+------------+

| name   | unit\_price |

+--------+------------+

| Laptop |     500.00 |

+--------+------------+

2 rows in set (0.00 sec)



mysql> select name,unit\_price from product order by unit\_price desc;

+------------+------------+

| name       | unit\_price |

+------------+------------+

| Laptop     |     500.00 |

| Smartphone |     300.00 |

| Headphones |      30.00 |

| Keyboard   |      20.00 |

| Mouse      |      15.00 |

+------------+------------+

6 rows in set (0.00 sec)



mysql> select name,unit\_price from product where unit\_price>=20 and unit\_price<=600;

+------------+------------+

| name       | unit\_price |

+------------+------------+

| Laptop     |     500.00 |

| Smartphone |     300.00 |

| Headphones |      30.00 |

| Keyboard   |      20.00 |

+------------+------------+

5 rows in set (0.00 sec)



mysql> select name,category from product order by category asc;

+------------+-------------+

| name       | category    |

+------------+-------------+

| Laptop     | Electronics |

| Smartphone | Electronics |

| Headphones | Electronics |

| Keyboard   | Electronics |

| Mouse      | Electronics |

+------------+-------------+

6 rows in set (0.00 sec).



##### **2)Sales Table**



mysql> create database sales;

Query OK, 1 row affected (0.01 sec)



mysql> use sales;

Database changed



mysql> create table sales(sale\_id int,product\_id int,quantity\_sold int,sale\_date date,total\_price decimal(10,2));

Query OK, 0 rows affected (0.05 sec)



mysql> insert into sales values(1,101,5,'2024-01-01',2500.00),(2,102,3,'2024-01-02',900.00),(3,103,2,'2024-01-03',60.00),(4,104,4,'2024-01-03',80.00),(5,105,6,'2024-01-03',90.00);

Query OK, 5 rows affected (0.01 sec)

Records: 5  Duplicates: 0  Warnings: 0



mysql> select \* from sales;

+---------+------------+---------------+------------+-------------+

| sale\_id | product\_id | quantity\_sold | sale\_date  | total\_price |

+---------+------------+---------------+------------+-------------+

|       1 |        101 |             5 | 2024-01-01 |     2500.00 |

|       2 |        102 |             3 | 2024-01-02 |      900.00 |

|       3 |        103 |             2 | 2024-01-03 |       60.00 |

|       4 |        104 |             4 | 2024-01-03 |       80.00 |

|       5 |        105 |             6 | 2024-01-03 |       90.00 |

+---------+------------+---------------+------------+-------------+

5 rows in set (0.00 sec)



mysql> select sale\_id,sale\_date from sales;

+---------+------------+

| sale\_id | sale\_date  |

+---------+------------+

|       1 | 2024-01-01 |

|       2 | 2024-01-02 |

|       3 | 2024-01-03 |

|       4 | 2024-01-03 |

|       5 | 2024-01-03 |

+---------+------------+

5 rows in set (0.00 sec)



mysql> select total\_price from sales where total\_price>100;

+-------------+

| total\_price |

+-------------+

|     2500.00 |

|      900.00 |

+-------------+

2 rows in set (0.00 sec)



mysql> select sale\_id,total\_price from sales where sale\_date='2024-01-03';

+---------+-------------+

| sale\_id | total\_price |

+---------+-------------+

|       3 |       60.00 |

|       4 |       80.00 |

|       5 |       90.00 |

+---------+-------------+

3 rows in set (0.01 sec)



mysql> select sum(total\_price) from sales;

+------------------+

| sum(total\_price) |

+------------------+

|          3630.00 |

+------------------+

1 row in set (0.00 sec)



mysql> select sum(quantity\_sold) from sales;

+--------------------+

| sum(quantity\_sold) |

+--------------------+

|                 20 |

+--------------------+

1 row in set (0.00 sec)



mysql> select sale\_id,product\_id,total\_price from sales where quantity\_sold>4;

+---------+------------+-------------+

| sale\_id | product\_id | total\_price |

+---------+------------+-------------+

|       1 |        101 |     2500.00 |

|       5 |        105 |       90.00 |

+---------+------------+-------------+

2 rows in set (0.00 sec)



mysql> select avg(total\_price) from sales;

+------------------+

| avg(total\_price) |

+------------------+

|       726.000000 |

+------------------+

1 row in set (0.00 sec)

