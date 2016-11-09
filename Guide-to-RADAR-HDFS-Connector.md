An adapted Connector to write stream data to HDFS, using [Confluent HDFS Connector](http://docs.confluent.io/3.0.1/connect/connect-hdfs/docs/index.html) with an adapted [AvroFormat](https://github.com/RADAR-CNS/RADAR-Backend/blob/master/src/main/java/org/radarcns/sink/HDFS/AvroFormatRadar.java) to write both key and value data.
## Using HDFS Connector with Custom Format
Adapted HDFS Connector should be added to the `$CLASS_PATH` to be used. 
