Script example for consumers:

#!/bin/sh

$NUM_THREADS=$1
$TOPIC=records
$PARTITIONS=2
$GROUP_ID=test0
$ZK_HOSTS=d-amqws-app01.wirecard.sys:2181

java -cp scala-cookbook-0.0.1-SNAPSHOT-shaded.jar io.criticality.app.KafkaClientRunner $TOPIC $PARTITIONS $GROUP_ID $ZKHOSTS > logs/consumer/con.log.9 2> logs/err.log

