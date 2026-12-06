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
	- **Lazy**, result not im
- Actions -> compute a result based on an RDD and either returned or saved to storage

