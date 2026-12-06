---
tags:
type:
author:
description:
aliases:
date created: Sunday, December 6th 2026, 2:55:49 am
date modified: Sunday, December 6th 2026, 12:37:59 pm
---

### DNS

Goals for designing DNS:

- many domain names, updates, users creating and looking up names
- ultra available
- correct
- fast lookups

#### Hierarchical distribution

**Top-level domains:** like .com or .edu, globally recognized organizers and historically might represent countries, classes of services or infrastructure.

**Domain names:** can be registered (usually purchased) from the authority managing top-level domain. The .edu organization only allows educational institutions to buy.

**Subdomains:** can be created however administrator wants.

##### Zones

A contiguous section of the name space managed by a specific entity

The DNS root servers are at the top of all zones. But they don’t store all domain names. Each delegates authority to the next level name servers (e.g. .edu). Primary job is to delegate to the next level.

##### Resource Records

Format: `(class, name, value, type, ttl)`, where class is always `Internet (IN)`

**Type A:** name -> IP address

**Type NS:** name -> authoritative name server.

- Which DNS server to ask about the name?

Type **CNAME**: alias name -> canonical name

##### Queries

In **iterative** the DNS server queries every necessary name server for final answer. In **recursive**, each DNS server completes the request on the requester’s behalf if it does not have the final answer.

- Servers **high in the hierarchy** use iterative
	- They receive an enormous number of queries. If they used recursive they would have to contact other servers and track outstanding lookups.

- Servers at lower level often use recursive
	- It can cache the results.
	- Even wrong queries (e.g. misspellings) are cached.

##### Cache

Cached DNS entries expire based on TTL. The size of the value depends:

- Top-level NS records have **very high** TTL to avoid requerying root.
- The lower you go in the hierarchy, the less TTL becomes, because load becomes less of a worry and you can focus on consistency.

### CDNs

The largest distributed cache system in the world. Origin servers store content, but users are located at the edge.

CDNs work with ISPs to install points of presence (PoPs) at the edge. Users retrieve static data by first contacting the closes PoP.

**Which PoP?** No universal answer: could be based on round trip time, throughput, load of server.

**How to tell users which one?**
- DNS below
- IP routing anycast is also an alternative: multiple CDN edge locations advertise the same IP address, Internet routing determines which receives your packets.
###### DNS
- Origin server’s DNS uses CNAME record to alias CDN
- Client’s DNS resolver will query the CDN’s DNS, which chooses the best PoP

### Load Balancing

A CDN edge location contains multiple servers. Which server inside should handle each request?

1. Round robin load balancer? Leads to high cache miss rate.
2. Static partitioning: divide based on something unchangeable, like first letter of name? This leads to very unequal loads on each server.
3. Hashing partitioning? This works, with the con that adding or removing servers will be hard.

If we add a server to a system of 9, the documents that won’t need moving are:
$$id \pmod{9}=id\pmod{10} $$
Which is about $\frac{9}{9 \cdot 10}=10\%$.

4. Consistent hashing partitioning

- Give both servers and documents positions in a **ring**
- Crucially, these positions **don’t change** when the number of servers change
- Assign each document to the next server clockwise