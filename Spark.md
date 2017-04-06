## Create dataframe

```python
df = spark.createDataFrame([('alice', 1), ('bob', 2)], ['name', 'age'])
df.filter(df.name.rlike('alice|bob') & (df.age < 20)).collect()
```

## Save/load

```
df = spark.read.load("/var/tmp/users.parquet")
df.write.save("/var/tmp/users.parquet")
```

```
users_bc = sc.broadcast(users)
```

## Get first partition:

```python
rows = sc.runJob(tbl, lambda p: p, partitions=[0])
```

Limit concurrency: spark.cores.max

## Alluxio

http://www.alluxio.org/documentation/en/Running-Alluxio-Locally.html

```
wget http://alluxio.org/downloads/files/1.0.1/alluxio-1.0.1-bin.tar.gz
tar xvfz alluxio-1.0.1-bin.tar.gz
cd alluxio-1.0.1
cp conf/alluxio-env.sh.template conf/alluxio-env.sh
vi conf/alluxio-env.sh
./bin/alluxio format
./bin/alluxio-start.sh local
```

page: http://localhost:19999/


http://www.alluxio.org/documentation/en/Running-Spark-on-Alluxio.html