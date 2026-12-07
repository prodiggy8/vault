---
tags:
type:
author:
description:
aliases:
date created: Monday, December 7th 2026, 12:38:01 am
date modified: Monday, December 7th 2026, 12:38:06 am
---
**Time decoupling:** sender can send while the receiver is unavailable
**Space decoupling:** sender does not need to know which particular receivers will receive the message

Publisher, consumer

Topic or content based subscription
Topic is what I’m used to
Content is based on the **message** itself
- E.g. only receive weather message if about Pittsburgh

**Kafka**

Terminology:
- Record -> event
- Topic
- Partition -> ordered, append-only log containing part of a topic’s record
- Broker -> Kafka server that stores and serves partitions
- Cluster -> set of brokers
- Replica -> copy of a partition
- Offset -> record’s position within a partition
- Consumer group

A **topic** is divided into partitions, which can be distributed across brokers.

The **producer** chooses the destination partition.
Common approach: $\text{partition}=h(\text{key}) \mod P$ with $P$ partitions

Kafka preserves partition order but **does not guarantee** ordering across partitions

##### Producer sending modes
- Fire-and-forget
- Synchronous (waits for completion before continuing)
- Asynchronous (waits with a callback)

**Batching**
A producer can combine records into batches
- Fewer requests, less overhead

##### Retention and reading

Kafka retains records independently if consumer read them
Cleanup based on:
- Age
- Size of the log
- Key-based compaction: retain latest value for a key rather than every historical update

Consumer pulls records from Kafka
- Consumer can move his position backward

**Consumer Groups**
Divides the work of reading a topic among its members

- Each partition is assigned to **one consumer** at a time
- A consumer can handle multiple partitions

**Delivery guarantees**
At-least-once delivery.

Applications must handle through deduplication or idempotent processing.

### Replication, leaders, acks

Kafka replicates partitions across brokers

- Each partition has one leader replica (handling R/W)
- Follower replicas copy the log

If leader fails, another replica can become leader.

