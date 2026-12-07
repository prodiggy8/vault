---
tags:
type:
author:
description:
aliases:
date created: Thursday, December 3rd 2026, 1:30:42 am
date modified: Thursday, December 3rd 2026, 1:30:44 am
---
# Augmenting Paths
Matching is a set of edges such that none of them have endpoints in common.

Let $R$ be the current matching. Suppose there’s another matching $B$ bigger than $R$. Take $P$, the set of edges in $R$ or $B$, but not both. Color the edges in $B$ blue and the edges in $R$ red and look at the connected components of $P$.

- The degree of the vertices on $P$ is either 1 or 2
	- Since matching, each vertex touches at most one $R$ and at most one $B$
	- Hence they are paths or cycles
- Colors must alternate
	- Cycles have to be even otherwise two edges of same color will touch
	- Even length paths must contain same number of edges from $R$ and $B$
	- Odd must contain more $B$ since it’s the bigger one
		- It begins and ends with $B$ -> this is an **augmenting path**

An **augmenting path** in $G$ and $R$ is a path which alternates between unmatched and matched edges. It is of odd length and starts and ends with unmatched vertex.

> [!Theorem]
> Consider $G$ and matching $M$. There exists an augmenting path for $M$ in $G$ if and only if $M$ is not a maximum matching in $G$.

- Given an augmenting path, we can find a bigger matching by toggling all edges on the augmenting path in and out of the matching.

# Blossoms

> [!Theorem]
> $\text{Blossom-BFS}(G, M)$ either finds an augmenting path, finds a blossom, or proves that there is no augmenting path (and $M$ is a maximum matching)

- Do a BFS in $G$, partitioning the vertices into layers
	- Layer 0 are all unmatched vertices in $M$
	- Layer $i$ are contains vertices we discover for the first time from vertices in $i-1$
		- For each vertex we keep track of the “parent” who allowed us to discover
	- 