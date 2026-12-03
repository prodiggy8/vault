---
tags:
type:
author:
description:
aliases:
date created: Wednesday, December 2nd 2026, 9:52:59 pm
date modified: Wednesday, December 2nd 2026, 9:53:07 pm
---
1. Given $A$ and $B$, and a bipartite graph $G$ with $n$ vertices in each part. The cost of an edge from $i$ to $j$ is $a_{i} * b_{j}$.

a) Compute for each $k \in \{ 1,2,\dots,n \}$ $H(k)$ which is the cost of the maximum matching of $k$ edges in $G$. 

Sort $A$ and $B$ in decreasing order. Output $H(k)=\sum_{i=1}^k a_{i}b_{i}$ for every $k$.

**Correctness**

Let $M$ be a maximum cost $k$-matching.

It uses the k largest $a$’s. Suppose it uses some left vertex $i>k$. Then some vertex $i'\leq k$ is unmatched, and $a_{i'}>a_{i}$. Same for the right side.

$M$ pairs them in the same order. Suppose not. Then it has edges $(i,j)$ and $(i', j')$ with $i<i'$ 