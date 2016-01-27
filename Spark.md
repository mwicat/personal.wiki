Get first partition:

```python
rows = sc.runJob(tbl, lambda p: p, partitions=[0])
```

Limit concurrency: spark.cores.max