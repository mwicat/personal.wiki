## Add access

```sql
GRANT ALL PRIVILEGES ON database.* TO 'newuser'@'localhost';
flush privileges;
```

## Show access

```sql
select Host, User from mysql.user;
```

## Duplicate row

```sql
select group_concat(column_name order by ordinal_position) from information_schema.columns where table_schema = 'database_name' and table_name = 'table_name';
INSERT INTO table (col1, col2, col3) SELECT col1, col2, col3  FROM table WHERE id = 1
```

## Export rows to CSV

```sql
SELECT order_id,product_name,qty
FROM orders
WHERE foo = 'bar'
INTO OUTFILE '/var/lib/mysql-files/orders.csv'
FIELDS TERMINATED BY ','
ENCLOSED BY '"'
LINES TERMINATED BY '\n';
```

## Get insert clause from select statement

```bash
mysqldump -t mydb mytable --no-create-db --no-create-info --complete-insert --single-transaction --where="ID = myid"
```