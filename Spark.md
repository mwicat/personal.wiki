## Create dataframe

```python
df = spark.createDataFrame([('alice', 1), ('bob', 2)], ['name', 'age'])
df.filter(df.name.rlike('alice|bob') & (df.age < 20)).collect()
```

## Share data between hosts

### Share

```
echo '/var/tmp/spark-data  *(rw,sync,no_root_squash)' >> /etc/exports
sudo exportfs -ra
```

### Mount

```
mount driver_host:/var/tmp/spark-data /var/tmp/spark-data
```

## Save/load

### dataframe

```
fn = "/var/tmp/spark-data/users.parquet"
df = spark.read.load(fn)
df.write.save(fn)
```

### rdd

```
fn = "/var/tmp/spark-data/partners"
rdd.saveAsPickleFile(fn)
rdd2 = sc.pickleFile(fn)
```

### broadcast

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

## Tuning

http://stackoverflow.com/a/22742982


- If your nodes are configured to have 6g maximum for Spark (and are leaving a little for other processes), then use 6g rather than 4g, spark.executor.memory=6g. Make sure you're using as much memory as possible by checking the UI (it will say how much mem you're using)
- Try using more partitions, you should have 2 - 4 per CPU. IME increasing the number of partitions is often the easiest way to make a program more stable (and often faster). For huge amounts of data you may need way more than 4 per CPU, I've had to use 8000 partitions in some cases!
- Decrease the fraction of memory reserved for caching, using spark.storage.memoryFraction. If you don't use cache() or persist in your code, this might as well be 0. It's default is 0.6, which means you only get 0.4 * 4g memory for your heap. IME reducing the mem frac often makes OOMs go away. UPDATE: From spark 1.6 apparently we will no longer need to play with these values, spark will determine them automatically.
- Similar to above but shuffle memory fraction. If your job doesn't need much shuffle memory then set it to a lower value (this might cause your shuffles to spill to disk which can have catastrophic impact on speed). - - - - Sometimes when it's a shuffle operation that's OOMing you need to do the opposite i.e. set it to something large, like 0.8, or make sure you allow your shuffles to spill to disk (it's the default since 1.0.0).
- Watch out for memory leaks, these are often caused by accidentally closing over objects you don't need in your lambdas. The way to diagnose is to look out for the "task serialized as XXX bytes" in the logs, if XXX is larger than a few k or more than an MB, you may have a memory leak. See http://stackoverflow.com/a/25270600/1586965
- Related to above; use broadcast variables if you really do need large objects.
If you are caching large RDDs and can sacrifice some access time consider serialising the RDD http://spark.apache.org/docs/latest/tuning.html#serialized-rdd-storage. Or even caching them on disk (which sometimes isn't that bad if using SSDs).
- (Advanced) Related to above, avoid String and heavily nested structures (like Map and nested case classes). If possible try to only use primitive types and index all non-primitives especially if you expect a lot of duplicates. Choose WrappedArray over nested structures whenever possible. Or even roll out your own serialisation - YOU will have the most information regarding how to efficiently back your data into bytes, USE IT!
- (bit hacky) Again when caching, consider using a Dataset to cache your structure as it will use more efficient serialisation. This should be regarded as a hack when compared to the previous bullet point. Building your domain knowledge into your algo/serialisation can minimise memory/cache-space by 100x or 1000x, whereas all a Dataset will likely give is 2x - 5x in memory and 10x compressed (parquet) on disk.

## Application id

```sc._jsc.sc().applicationId()```