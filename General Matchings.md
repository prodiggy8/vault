---
tags:
type:
author:
description:
aliases:
date created: Thursday, December 3rd 2026, 1:30:42 am
date modified: Thursday, December 3rd 2026, 1:30:44 am
---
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

