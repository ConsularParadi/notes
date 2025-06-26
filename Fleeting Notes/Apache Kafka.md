---
tags:
  - dev/message-queue
status: ongoing
---
Broker that recieves and shares events between multiple services.

Overcomes:
- **Tight coupling**: each service directly calls each other.
- **Synchronous Execution**: services operate in a linear, step by step manner.
- **Single Point of Failure**: 10-min inventory service outage -> 2 hours of order backlogs.
- **Losing analytics data**: If analytics service goes down.

```mermaid
graph LR
subgraph Producers
A1["Order"]
end
subgraph Kafka
subgraph OrderTopic
B1((new order))
B2((cancel order))
B3((return order))
end
end
subgraph Consumers
C1[Notifications]
subgraph Inventory
C2A[replica 1]
C2B[replica 2]
end
C3[Payment]
end
A1 --> OrderTopic
B1 --> C2A
B2 --> C2B
B3 --> C2B
B1 --> C3
B1 --> C1
```

### Components
1. Producers
2. Topics -> message queues clubbing relevant events.
3. Consumers -> subscribe to (read & process) the events sent by producers
4. Stream APIs -> real time analytics; service does not request new records, they are automaticall sent continuously.
5. Partitions -> due to high number of read & writes, to increase scalibility and performance, we partition a topic into ex: new order, return order, cancelled order.
6. Consumer Groups -> to increase the read performance, multiple consumers can be grouped into a consumer group, creating multiple replicas of a consumer. These are automatically load balanced by Kafka.
7. Brokers -> Kafka servers that store data (messages) in topics, manage message distribution to consumers
8. Fault Tolerance -> topics partitions are distributed across multiple brokers; each partition has a leader broker and multiple replicas.
9. Zookeeper / KRaft -> Central management for all Kafka brokers (external dependency/newly introduced native tooling)

Pros
- Unlike other message queues like RabbitMQ where messages are deleted after consumption, Kafka stores messages on a disk for configurable retention period offering more time for offline analytics.
