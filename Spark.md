Get first partition:

```python
parts = sc.runJob(entities, lambda p: p, partitions=[0])
```