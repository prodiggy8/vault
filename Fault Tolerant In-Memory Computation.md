---
tags:
type:
author:
description:
aliases:
date created: Sunday, December 6th 2026, 2:49:37 pm
date modified: Sunday, December 6th 2026, 2:49:44 pm
---

**Limitations of MapReduce**
- Lots of disk accesses, they are super slow
	- Remember Dean’s table comparing time it takes

- 90% of the time is spend on IO instead of computation
- Abstraction from MapReduce is not expressive enough, so a bunch of other systems appear

### In-Memory Computation

Idea: keep and share data sets in main memory
Why not?
- Because it wasn’t obvious how to deal with fault tolerance

So far we have learned:
- Checkpointing
- Logging to persistent storage
- Replicating data across node

All of this is expensive.

##### Spark’s approach

**Resilient Distributed Datasets** (RDDs)
- Limit update interface to coarse-grained operations (map, groupBy, filter, sample)
- Fault recovery using **lineage**
	- Data gets partitioned and each operation is applied to every partition
	- Recompute lost partitions on failure

Two qualities make this possible in memory:
- Immutability -> data stored in RDDs distributed in-memory over cluster is immutable
- Functional transformations: map, filter, reduce can be applied in parallel over cluster

Why immutable?
- Deterministic functions of input -> can rebuild
- Simplifies consistency

#### Components of Spark
- Driver program (application)
- Context (your handle to your Spark cluster)
- Worker program (what runs on cluster nodes)
- Executor (what actually does the work on each cluster node)

![[Fault Tolerant In-Memory Computation.png]]

**TWO classes of operations on RDDs**
- Transformations -> return other RDDs
	- **Lazy**, result not immediately computed
	- Example: map
- Actions -> compute a result based on an RDD and either returned or saved to storage
	- **Eager**, result immediately computed
	- Example: reduce


Distinct([numtasks]) return new dataset that contains distinct elements of the source

flatMap(func) -> similar to map, but each input can be mapped to 0 or more output items (fun returns a Seq rather than an item)

![[Fault Tolerant In-Memory Computation-1.png]]

**Actions**

reduce
take(n) -> returns array with first n elements
collect() -> returns all the elements as an array
takeOrdered(n, key=func) -> returns n elements ordered in ascending oredr or as specified by the optional key func

##### narrow vs wide dependencies

Narrow: each parent partition feeds at most one child partition

Wide: a parent partition may feed multiple child partitions


**Stage**: cut wherever data is shuffled

Losing a partition: if narrow dependency so far, cheap.

#### Unified Computation Abstraction

Spark is not a good fit for:
- non batch workloads
	- applications with fine-grained updates share state
- datasets that don’t fit into memory
- direct training of ML (cleaning + prep is fine)
