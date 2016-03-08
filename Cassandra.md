## Connect to cassandra

```
sudo pip install python-driver
```

```python
keyspace = 'mykeyspace'
from cassandra.cluster import Cluster
cluster = Cluster(['localhost'], port=9042)
session = cluster.connect(keyspace)
session.execute("select count(*) from mytable")
```