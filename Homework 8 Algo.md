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
Devise $\frac{2}{3}$-approximation algorithm for maximum matchings.

a)
Consider the components of $M\Delta M*$. If a component is an augmenting path then it must have $k$ edges from $M$ and $k+1$ from $M*$. Since no paths of length 1 and 3, $r\geq 2$.
$$\frac{r}{r+1}\geq \frac{2}{3}$$
Other components have the same amount of edges from $M$ and $M*$. As for edges that are shared between both, they obviously contribute the same to both counts.

Summing, we have $|M| \geq \frac{2}{3}|M*|$.

b)
Proposed approximation algorithm:
1. Construct greedy maximal matching $M_0$ and set $M=M_0$
2. Process each edge $(u,v) \in M_{0}$ once
3. If there are distinct currently free vertices $x$ and $y$ with $(x,u), (y,v)\in E$, replace $(u,v)$ in $M$ by them.
4. Return $M$

Only edges of the original matching $M_0$ are processed, newly added matching edges are never processed.

Prove the resulting matching has no augmenting path of length $1$ or $3$. In particular, explain why later changes cannot create a length $3$ augmenting path whose middle edge has already been processed or never added.

Every replacement $(u,v) \rightarrow (x,u),(y,v)$ matches two previously free vertices and leaves $u,v$ matched. Therefore the set of free vertices only shrinks.

Since $M_{0}$ is maximal, no two initially free vertices are adjacent, ruling out length-$1$ augmenting paths.

A length-$3$ augmenting path must have a matching edge in the middle. It can be of two types:

- An original edge $(u,v)$ that remains in $M$

When it was processed, no distinct free neighbors $x$ and $y$ existed, otherwise it would have been replaced. Since the free set only shrinks, such a pair cannot appear later.

- A newly added edge $(x,u)$

Vertex $x$ was initially free. Maximality of $M_{0}$ implies that $x$ has no initially free neighbor, and hence no finally free neighbor. A length-$3$ augmenting path with middle edge $(x,u)$ would require a free neighbor of $x$, which is impossible. The same argument applies to $(v,y)$.

Hence the final matching has no augmenting path of length $1$ or $3$. By part (a), the algorithm is a $\frac{2}{3}$-approximation.

c)
Maintain an array storing each vertex’s partner or indicating that it’s free. Construct $M_0$ by scanning the edges and matching endpoints whenever both are free. Save the original matching edges in a list.

For each $(u,v) \in M_{0}$, scan each endpoint’s adjacency list and retain up to two distinct currently free neighbors. Check the at most four pairs of retained neighbors for $x \neq y$. If such a pair exists, perform the replacement and update the partner array in constant time.

Two neighbors per endpoint suffice: if both retained lists are nonempty and either contains two