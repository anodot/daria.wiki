A single pipeline can consume about 1000 eps. In case you have more than 1000 eps in your Kafka topic you need to split the load between pipelines so data could arrive at Anodot in real-time. You can do that either by partitioning the data or by filtering data within the pipeline.

## Partitioning the Kafka topic
You can split data to different partitions and create multiple pipelines with the **same consumer group**

![Kafka partitions](https://github.com/anodot/daria/blob/master/docs/img/kafka_partitions.png)

### Managing the order of Kafka data records when streaming to Anodot

Kafka data records are converted to data points in Anodot metrics.
Data points are processed in the order they arrive to Anodot - out-of-order data points (in the context of the same metric) are discarded.

Kafka guarantees the order of records within a partition.
To enable ordered processing of the Kafka records you need to make sure that:

The number of partitions is larger than or equal to the number of consumers, thus each consumer is handling a single partition or more, resulting in ordered handling of the records
The producers of a given combination of measure and dimensions are storing such records to the same partition.

For additional information on consumers and ordering, please refer to [Kafka documentation](https://kafka.apache.org/documentation/#intro_consumers)

## Filtering data 
Also, you can use the [filtering](https://github.com/anodot/daria/wiki/Kafka:-filtering) option to limit the traffic. 

Example: You have a dimension `event_status` with values `SUCCESS`, `FAIL`, `CANCELLED`. 
* You create two pipelines with **different consumer groups**. 
* In one pipeline you specify a filtering option `"event_status" == "SUCCESS"`
* In another pipeline you specify `"event_status" == "FAIL" || "event_status" == "CANCELLED"`

This way different metrics will go to different pipelines.   
