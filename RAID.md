---
tags:
type:
author:
description:
aliases:
date created: Saturday, December 5th 2026, 12:48:42 am
date modified: Saturday, December 5th 2026, 12:48:51 am
---
#### Metrics for failure

Mean time to failure (MTTF)
Mean time to repair (MTTR)
Mean time between failures (MTBF) = MTTF + MTTR
Availability: MTTF / (MTTF + MTTR)

Count of nines
- Carrier airlines: 5 (99.9993%)
- Emergency phone service: 4 (99.994%)
- End-to-end internet availability: 1 or 2 (95% to 99.6%)

#### How to mitigate hard drive failures

Add additional information (bits) that can be used to verify the correctness or bring data into a correct state 

**Rate of replication:** bits of information sent / total number of bits

Example: just replicate each bit 3 times
- Can detect up to 2 bits of error
- Can correct up to 2 bits of erasure error
- Can correct only 1 bit of flip error
- Rate of 1/3

Example: parity bit
- Detect only 1 bit
- Can only correct erasure and not bit flips
- Rate of 7/8

Example: Hamming code
- 3 parity bits for every 4 bits
- $x_{1},x_{2},x_{3},x_{4}, x_{2} + x_{3} + x_{4}, x_{1} + x_{3} + x_{4}, x_{1} + x_{2} + x_{4}$
- Rate of 4/7
- Error detection of 2 bits
- Error correction of 1 bit (non-erasure)

#### RAID levels and performance

Redundant Array of Inexpensive Disks

**Assumption:** we **know** when a disk has failed.

Metrics:
- Capacity
- Reliability (disk failures we can tolerate)
- Performance (**random** reads/writes workload)
	- Latency: time to process *one* logical read/write
	- Throughput: maximum, steady-state throughput for many concurrent logical read/writes

Each logical read/write can be multiple physical
- Latency: how many physical operations must be done sequentially?
- Throughput: how many total?

# Single Disk

**Capacity:** B (blocks per disk)
**Reliability:** 0
**Write throughput:** R (R/W throughput per disk)
**Write latency:** D (time to R/W 1 block)
**Read throughput:** R
**Read latency:** D
# RAID 0

Striping. Interleaves data blocks across multiple disks.
E.g.: file 1234, each block goes to one disk.

**Capacity:** N disks * B
**Reliability:** 0
**Write throughput:** N * R
**Write latency:** D
**Read throughput:** N * R
**Read latency:** D
# RAID 1

Mirroring independent disks

**Capacity:** B
**Reliability:** N - 1
**Write throughput:** R
**Write latency:** D
**Read throughput:** N * R (read each block from different disks)
**Read latency:** D

# RAID 4

Uses a single parity disk instead of replication.

Use one disk to store $P = B_{1} \oplus B_{2} \oplus B_{3}$. 
If block $B_1$ is lost we do $B_{2} \oplus B_{3} \oplus P = B_{1}$, since $X \oplus X = 0$.

**Capacity:** (N - 1) * B
**Reliability:** 1
**Write throughput:** $\frac{R}{2}$ (every block must be accompanied with parity disk write, in parallel)
**Write latency:** 2D
**Read throughput:** (N - 1) * R
**Read latency:** D

# RAID 5 

Use parity blocks but stripe them across multiple disks.


**Capacity:** (N - 1) * B
**Reliability:** 1
**Write throughput:** $\frac{N \cdot R}{4}$
- Each write can access a different disk for parity (concurrent writes won’t block)
- Divide by 4 because four operations: read old data, read old parity, write new data, write new parity.
- It should also be $/4$ in RAID 4 but we were consider two disks (parity and data) there so it became $\frac{2R}{4}=\frac{R}{2}$.
**Write latency:** 2D
**Read throughput:** N * R (every disk can now help with reading, previously the parity one didn’t have any useful data to be read)
**Read latency:** D

# Estimating availability

**Mean Time to First Data Loss (MTTDL)**

- We want to store 200 disks worth of logical data

**RAID-1** mirroring only in one disk

- Will need 400 physical disks for 200 logical
- Compute 1 disk set’s
- Overall RAID system = a set of logical disks with $MTTF = MTTDL$
- RAID experiences data loss when any set experiences data loss
- MTTDL RAID= MTT first disk set failure

- MTTF of drive is ~1.2M hours
- With two disks: twice more likely to fail
- Mean time to first disk failure = MTTF / 2

**RAID 0**

- Data loss after first disk fails
- MTTDL = mean time to first disk failure = MTTDL drive / n

**RAID 1** (two copies)

- Expected time to first disk failure = MTTF drive / 2
- Expected time to second disk failure = MTTF drive / 1 (since tolerance is N - 1 = 2 - 1 = 1 we need a second failure for data loss)
- MTTDL set = 1.5 * MTTF drive

- MTTDL RAID 1 = MTTDL set / # sets

**RAID 4**

- 250 physical drives needed (1 in every 4 is parity only)
- 50 sets
- MTTDL = MTTF drive / 5 + MTTF drive / 4 (second failure) = 0.45 MTTF drive
- MTTDL RAID 4 = MTTDL / 50