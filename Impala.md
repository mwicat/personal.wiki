## Install

```bash
cd /etc/apt/sources.list.d/
sudo wget http://archive.cloudera.com/impala/debian/wheezy/amd64/impala/cloudera.list -O cloudera-impala.list
apt-get update
sudo apt-get install impala impala-server impala-state-store impala-catalog
```

### Install Hive

```bash
sudo apt-get install hive hive-metastore hive-server2
```