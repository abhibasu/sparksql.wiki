This Wiki explains how to configure Cloudera Hadoop Distribution (CDH 5.3) to enable SparkSQL with Hive Metastore access.

CDH 5.3 ships with Spark 1.2.0 which also includes SparkSQL - the in-memory SQL-on-Hadoop engine. However, SparkSQL is not enabled for interacting with Hive metastore, which is a mystery to me, as Hive metastore is the most common Hadoop data warehouse in use today. 

After CDH 5.3 is installed and SparkSQL is enabled, follow these steps to enable Hive access:
1.
2.
3.

