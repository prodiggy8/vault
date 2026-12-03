---
tags:
type:
author:
description:
aliases:
date created: Wednesday, December 2nd 2026, 9:52:59 pm
date modified: Wednesday, December 2nd 2026, 9:53:07 pm
---
# Problem 1
Given $A$ and $B$, and a bipartite graph $G$ with $n$ vertices in each part. The cost of an edge from $i$ to $j$ is $a_{i} * b_{j}$.

a)

Sort $A$ and $B$ in decreasing order. Output $H(k)=\sum_{i=1}^k a_{i}b_{i}$ for every $k$, using prefix sum.

**Correctness**

- Why largest?
Since all elements are positive, swapping one with a larger one gives $\geq$ product.

- Why pairing?
Suppose $a_i \leq a_{j}$ is paired with $b_{t} \geq b_{s}$. Swapping their partners changes the cost by:
$$(a_{i}b_{s}+a_{j}b_{t}) - (a_{i}b_{t} + a_{j}b_{s})=(a_{j}-a_{i})(b_{t}-b_{s})\geq 0$$
b)

Sort smallest first. We pair in opposite order:
$$L(k)=\sum_{i=1}^k a_{i}b_{k+1-i}$$
Define $A(x)=a_{1}+a_{2}x+\dots$ and $B(x)=b_{1}+b_{2}x+\dots$ and use FFT to multiply the polynomials in $O(n \log n)$. Return first $n$ coefficients.

**Correctness**

- Why smallest?
Similarly, an optimal matching of size $k$ can use the $k$ smallest elements of each sequence: replacing a selected element with a smaller unused one cannot increase the cost.

- Why pairing?
Suppose $a_{i}\leq a_{j}$ is paired with $b_{s}\leq b_{t}$. Swapping their partners changes the cost by:
$$(a_{i}b_{t}+a_{j}b_{s})-(a_{i}b_{s}+a_{j}b_{t})=-(a_{j}-a_{i})(b_{t}-b_{s})\leq 0$$
- Why returning first $n$?
By definition: $c_{k}=\sum_{0\leq i\leq k}a_{i} * b_{k-i}$

# Problem 2
