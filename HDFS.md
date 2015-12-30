etc/hadoop/core-site.xml:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://localhost:9000</value>
    </property>
</configuration>
```

etc/hadoop/hdfs-site.xml:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
    <property>
        <name>dfs.replication</name>
        <value>1</value>
    </property>
    <property>
        <name>dfs.webhdfs.enabled</name>
        <value>true</value>
    </property>
</configuration>
```

format:
``bin/hdfs namenode -format``

list nodes:
``bin/hdfs dfsadmin -report``

start:
``sbin/start-dfs.sh``

namenode: http://localhost:50070/

datanode: http://localhost:50075/

webhdfs: http://localhost:50070/webhdfs/v1/?op=GETHOMEDIRECTORY
