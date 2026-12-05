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

# RAID 0

Striping. Interleaves data blocks across multiple disks.
E.g.: file 1234, each block goes to one disk.

**Capacity:** N disks * B blocks
**Reliability:** 0 (NOT fault tolerant)
**Write throughput:** N * B
**Write latency:** D time to R/W 1 block
**Read throughput:** N * B
**Read latency:** D
# RAID 1

Mirroring independent disks

**Capacity:** B blocks
**Reliability:** N - 1
**Write throughput:** R (throughput per disk)
**Write latency:** D
**Read throughput:** N * B
**Read latency:** D

# RAID 4

Data striping plus parity disk

# RAID 5 

Data striping plus stripped (rotating) parity