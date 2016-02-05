## Install

```bash
cd /etc/apt/sources.list.d/
sudo wget http://archive.cloudera.com/impala/debian/squeeze/amd64/impala/cloudera.list -O cloudera-impala.list
apt-get update
sudo apt-get install impala             # Binaries for daemons
sudo apt-get install impala-server      # Service start/stop script
sudo apt-get install impala-state-store # Service start/stop script
sudo apt-get install impala-catalog     # Service start/stop script
```