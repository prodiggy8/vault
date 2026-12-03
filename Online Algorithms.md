---
tags:
type:
author:
description:
aliases:
date created: Wednesday, December 2nd 2026, 5:24:59 pm
date modified: Wednesday, December 2nd 2026, 5:39:00 pm
---

A problem where input arrives over time rather than being known up front. The goal is to perform well relative to an optimal *omniscient* algorithm.

**Competitive Ratio**: an online algorithm is called $c$-competitive if for all possible inputs $\sigma$,

$$\text{ALG}(\sigma) \leq c \cdot \text{OPT}(\sigma)$$

$c$ is the competitive ratio.

### Rent or buy?

- Can rent a pair of skis at $\$r$ per day or buy a pair for $\$b$ and keep them forever.
- Want to ski as many days as possible but don’t know how many days are possible to

Say $r=50$ and $b=500$. If we know all days we buy if $\# \text{ days} \geq 10$

**Strategy:** buy immediately.

Worst case with $\# \text{ days} = 1$. Competitive ratio is $\frac{500}{50}=10$.

**Strategy:** always rent.

Worst case is $\infty$ if ski season lasts forever.

**Strategy:** rent 5 times then buy.

Worst case is 6 days of ski season. We pay $750$ and optimal is always rent for $300$. A ratio of $2.5$.

##### Better-late-than-never algorithm

Rent for $\frac{b}{r}-1$ days, then we buy. We buy on day $\frac{b}{r}$.

> [!Theorem]
> This is a 2-competitive algorithm for the rent-or-buy problem

- Weather good for $n$ days
1. If $nr <b$, then optimal is always rent. But we don’t buy in this case ($n<\frac{b}{r}$), so our algorithm is optimal!
2. If $nr \geq b$, the optimal buys immediately. Ratio:

$$\frac{\left( \frac{b}{r}-1 \right)r +b}{b}=\frac{b-r+b}{b}=2-\frac{r}{b}\leq 2$$

### List update

- We start with a list of $n$ items $1,2,\dots ,n$
- An item $x$ can be accessed, the cost is the position of $x$
- The algorithm can rearrange the list by swapping adjacent elements, the cost of a swap is 1.

The goal is to devise an algorithm for doing all the accesses $\text{Access}(\sigma_1),\dots, \text{Access}(\sigma_{n})$ at a small competitive ratio. We don’t know what’s the next element to be accessed.

##### Move-to-front algorithm

After accessing $x$, move it to front of list.

>[!Theorem]
>This is a 4-competitive algorithm

Define potential that depends on state of the move-to-front algorithm and the state of the “opponent algorithm” $B$, which can see the future.
$$\Phi_{t}=2 \cdot (\text{number of inversions between B's list and MTF's list at time t})$$
An **inversion** is a pair of distinct $(x,y)$ that appears in one order in $B$ and another in MTF. It’s a measure of similarity.

For any particular step let $C_{MTF}$ and $C_{B}$ be the actual costs on the step. $AC_{MTF}=C_{MTF}+\Delta \Phi$ is the amortized cost. We want to show:
$$AC_{MTF} \leq 4 \cdot C_{B}$$

