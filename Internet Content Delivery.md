---
tags:
type:
author:
description:
aliases:
date created: Sunday, December 6th 2026, 2:55:49 am
date modified: Sunday, December 6th 2026, 2:55:54 am
---
Goals for designing DNS:
- many domain names, updates, users creating and looking up names
- ultra available
- correct
- fast lookups

###### Hierarchical distribution

**Top-level domains:** like .com or .edu, globally recognized organizers and historically might represent countries, classes of services or infrastructure.

**Domain names:** can be registered (usually purchased) from the authority managing top-level domain. The .edu organization only allows educational institutions to buy.

**Subdomains:** can be created however administrator wants.

Each of these are zones. At the top of all zones is the DNS root.
- Root servers don’t store all domain names
- Each delegates authority to next level name servers
- Main job is merely to redirect to next level

**Resource records (RRs)** store various information about names and IP

Format: (class, name, value, type, ttl), class = Internet (IN)

Type A: name is a hostname, value is IP address

Type NS: name is domain (e.g. foo.com), value is the name of authoritative name server for this domain.

Type CNAME: name is an alias name, value is canonical name.

#### Demo

- Recursive
- Iterative

- Servers **high in the hierarchy** use iterative
	- They have high load
- Servers at lower level often use recursive
	- Faster response due to caching