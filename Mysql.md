## Add access

```sql
GRANT ALL PRIVILEGES ON database.* TO 'newuser'@'localhost';
flush privileges;
```

## Show access

```sql
select Host, User from mysql.user;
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