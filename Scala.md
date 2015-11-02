## Override package

``mwiewiorski@butapren:~/work/spark-cassandra-connector$ sbt publish-local``

``
libraryDependencies ++= Seq(
	"com.datastax.spark" %% "spark-cassandra-connector-java" % "1.2.5-SNAPSHOT"
)
``

``mwiewiorski@butapren:~/work/pyspark-cassandra$ sbt assembly``
