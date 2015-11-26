# mysql-cdc-projects
A listing of projects to get data streams out of MySQL

List of projects that will let you do replication from MySQL to Kafka.

Project name                 | Site                                                   | Description
-----------------------------|--------------------------------------------------------|-------------
recordbus                    | https://github.com/pyr/recordbus                       | Directly maps MySQL events to JSON, with no interpretation. Written in Java. Replicates to Kafka.
databus                      |  https://github.com/linkedin/databus                   | Precursor to Kafka. Reads from MySQL and Oracle, and replicates to its own log structure. In production use at LinkedIn. No Kafka integration. Uses Open Replicator.
aesop                        | https://github.com/Flipkart/aesop                      | Built on top of Databus. In production use at http://www.flipkart.com/. Allows you to plug in your own code to transform/process the MySQL events.
mypipe                       | https://github.com/mardambey/mypipe                    | Reads MySQL event stream, and emits events corresponding to INSERTs, DELETEs, UPDATEs. Written in Scala. Emits Avro to Kafka.
Tungsten Replicator          |  https://code.google.com/p/tungsten-replicator         | Reads from MySQL and replicates to its own log structure. Allows plugging in your own code to process the events however you want. Open source component of [Continuent](http://www.continuent.com/solutions), a commercial company that does database replication.
Open Replicator              | https://code.google.com/p/open-replicator/             | Library that parses MySQL binary logs and calls your code to process them. Does not seem to be maintained.
mysql-binlog-connector-java  |  https://github.com/shyiko/mysql-binlog-connector-java | Library that parses MySQL binary logs and calls your code to process them. Fork/rewrite of Open Replicator. Has tests.
python-mysql-replication     | https://github.com/noplay/python-mysql-replication     | Pure python library that parses MySQL binary logs and lets you process the replication events. Basically, the python equivalent of mysql-binlog-connector-java
Maxwell                      | https://github.com/zendesk/maxwell                     | Reads MySQL event stream, output events as JSON.  Parses ALTER/CREATE TABLE/etc statements to keep schema in sync.  Written in java. Well maintained.
kafka-mysql-connector        | https://github.com/wushujames/kafka-mysql-connector    | A plugin for [Kafka Connect](http://kafka.apache.org/090/documentation.html#connect). Uses Maxwell to replicate MySQL to Kafka.
oltp-cdc-olap                | https://github.com/xmlking/nifi-examples/tree/master/oltp-cdc-olap | Uses Maxwell to replicate to Apache Nifi.
wombat                       | https://github.com/TiVo/wombat                         | Uses mysql-binlog-connector-java, outputs JSON to Kafka.
