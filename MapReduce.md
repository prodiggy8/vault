---
tags:
type:
author:
description:
aliases:
date created: Sunday, December 6th 2026, 1:04:16 pm
date modified: Sunday, December 6th 2026, 1:29:25 pm
---

# High Performance Computing

A typical machine has a high-end processor, lots of RAM, specialized and high performance networks, and a RAID-based disk array.

**Machine-dependent** programming model

Application is mostly running directly on the hardware, with a small number of packages to support it.

- Long lived processes
- Partitioning: exploit spatial locality
- Hold all program data in memory
- High bandwidth communication

### Message Passing Interface

Standardized message-passing library for programming parallel computers

- Virtual topology
	- Finding number of processes, processor identity for a process, neighboring processes, etc
- Synchronization
	- **Barrier**, processes stop at the barrier to wait for the others
	- One slow process can hold others at the barrier
- Communication
	- Besides barrier: we have broadcast and scatter (like distribute evenly)
	- Receiving:
		- Gather (grab from multiple other nodes)
		- Reduce
		- All-to-all

Fault tolerance:

- Checkpointing!

Requires regularity, intolerant of any variability.

**Actor Model**
- Actor is a process that has a mailbox (a message queue)
- Don’t ever block
- It’s **not promised** that a message arrives at all
- Messages arrive in the order **one sender** sent them
- Does not guarantee ordering between different senders

Actor is the opposite of MPI: **no knowledge of the hardware at all** vs. programmed for the hardware itself.

# Cluster Computing

Collocates compute and storage
- Medium performance processors, modest memory, few disks, network is conventional.

**Disk R/W takes much longer than network**
- Key idea: parallelize and send to different disks, compute there without moving data around.

Machine independent programming model: runtime system between hardware and application! It controls scheduling, load balancing, etc.

### MapReduce Cluster Model

**Map** computation across many input objects $x_{n}$
Distribute/sort the values (**shuffle**)
**Reduce** values with same key via reduction function

Runtime system resolves allocation and reliability.

#### Hadoop

File system + MapReduce
HDFS Fault Tolerance: 3 copies of file
Locality: place a file in:
- Same node as HDFS, if not in same rack, if not anywhere else

**API**
- Programmers supply Mapper and Reducer classes
- **Mapper**
	- Steps through file one line at time
	- Code generates sequence of key, value pairs
	- Default types for key and values are strings
- **Shuffling**
	- Built in aggregation by key
- **Reducer**
	- Given key + iterator that generates sequence of values
	- Generate one or more key, value pairs

Example: counting friends in common given adjacency list

- Map (a, other nodes) gives (a, node) -> (friends of a)
- Shuffling matches (a, b) with (b, a) and we’ll end up with both of their friends list
- Reduce computes intersection between them

**MapReduce**
- Computation broken into many, short-lived tasks
- Use disk storage to hold intermediate results
- Failure -> reschedule task

- Great flexibility in placement, scheduling, load balancing
- Can access large datasets

- Higher overhead and lower performance

![[MapReduce.png]]