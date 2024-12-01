# Kafka Set Up in container no native download

**We dont use Zookeeper!**
- Its not nessesary since kafka version 3.3
- We use Kafka raft mode to manage the brokers ect.

ToDO: 
- use [Conduktor](https://conduktor.io/) for UI to our cluster.
- Change path `/opt/kafka/bin/` to ENV


Steps for implementation:
- Create a new folder.
- Create a `docker-compose.yml` file.

We will create 3 brokers in this case.
- kafka1 - PORT 9092
- kafka2 - PORT 9093
- kafka3 - PORT 9094

**We need a uuid key to use as CLUSTER_ID. Cluster ID must be the same for all brokers in order to communicate each other.**
- Replace the ID in `KAFKA_CLUSTER_ID`
- `KAFKA_CLUSTER_ID: xTd1fKalQSaZfrYuTOBgHw`


```
version: '3'

services:
  kafka1:
    image: apache/kafka:latest
    container_name: kafka1
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_CLUSTER_ID: xTd1fKalQSaZfrYuTOBgHw
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka1:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka1:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 3
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 3
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 2
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      KAFKA_NUM_PARTITIONS: 3
    ports:
      - "9092:9092"
    networks:
      - kafka-net

  kafka2:
    image: apache/kafka:latest
    container_name: kafka2
    environment:
      KAFKA_NODE_ID: 2
      KAFKA_CLUSTER_ID: xTd1fKalQSaZfrYuTOBgHw
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka2:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka1:9093,2@kafka2:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 3
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 3
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 2
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      KAFKA_NUM_PARTITIONS: 3
    ports:
      - "9093:9093"
    networks:
      - kafka-net

  kafka3:
    image: apache/kafka:latest
    container_name: kafka3
    environment:
      KAFKA_NODE_ID: 3
      KAFKA_CLUSTER_ID: xTd1fKalQSaZfrYuTOBgHw
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka3:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka1:9093,2@kafka2:9093,3@kafka3:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 3
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 3
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 2
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      KAFKA_NUM_PARTITIONS: 3
    ports:
      - "9094:9094"
    networks:
      - kafka-net

networks:
  kafka-net:
    driver: bridge
```

Use the following command to access the container:

```
docker exec -it kafka1 bash
```

To access it with root privileges use:

```
docker exec -u 0 -it kafka1 bash
```
**The image is `Alpine Linux v3.20`**

- Update
```
apk update
```

- Install sudo 
```
apk add sudo
```
- Install nano
```
apk add nano
```

We can navigate through the container for kafka on path:

`/opt/kafka/bin/kafka-topics.sh`

To create a topic we can use the following command:

```
/opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka1:9092 --create --topic basedata --partitions 3 --replication-factor 1
```

**This topic will have 5 partitions and 3 replicas of each partition (Because we have 3 brokers). (We set these values and to `docker-compose.yml`)**

To show us the current topics, use:

```
/opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka1:9092 --list
```

To delete a topic use:

```
/opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka1:9092 --topic basedata --delete
```

## Producer CLI Side

**We have access through the path `/opt/kafka/bin/kafka-console-producer.sh`**

Just to write a manually message and test.

```
/opt/kafka/bin/kafka-console-producer.sh --bootstrap-server kafka1:9092 --topic basedata
```

If we want to change for example acks mode and send to brokers acked messages for test:

```
/opt/kafka/bin/kafka-console-producer.sh --bootstrap-server kafka1:9092 --topic basedata --producer-property acks=all
```

If we want to use keys for message ordering to write some values to a specific broker:

```
/opt/kafka/bin/kafka-console-producer.sh --bootstrap-server kafka1:9092 --topic basedata --property parse.key=true --property key.separator=:
```

## Consumer CLI Side

**We have access through the path `/opt/kafka/bin/kafka-console-consumer.sh`**

To read from a topic:
```
/opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server kafka1:9092 --topic basedata
```

To read the messages from the beginning (Like a history when it runs again after a pre-communication):
```
/opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server kafka1:9092 --topic basedata --from--beginning
```

To read message from the beginning included keys:
```
/opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server kafka1:9092 --topic basedata --formatter org.apache.kafka.tools.consumer.DefaultMessageFormatter --property print.timestamp=true --property print.key=true --property print.value=true --property print.partition=true --from-beginning
```

Create groups:
```
/opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server kafka1:9092 --topic basedata --group firstapp
```

## Consumer Groups CLI Side
```
/opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server kafka1:9092 --describe --group firsttapp
```
```
/opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server kafka1:9092 --list
```
