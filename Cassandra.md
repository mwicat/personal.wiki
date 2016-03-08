## Connect to cassandra

```
sudo pip install python-driver
```

```
keyspace = 'mykeyspace'
from cassandra.cluster import Cluster
cluster = Cluster(['localhost'], port=9042)
session = cluster.connect(keyspace)
session.execute('select * from mytable')
```