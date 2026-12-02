---
tags:
  - algorithms
type: note
author:
description:
aliases:
date created: Friday, November 13th 2026, 11:36:59 am
date modified: Friday, November 13th 2026, 11:37:03 am
---
- Find a polynomial algorithm that gives a semi-optimal (within 10%) solution
- Find a faster algorithm than the naive one.

> [!definition] Approximation Algorithm
> Given an optimization problem with optimal value $\text{OPT}$ and algorithm that produces feasible solution $\text{ALG}$, we say the algorithm is a $c$-approximation algorithm if $\text{ALG}$ is **always** within a factor of $c$ of $\text{OPT}$.
> 
> **Minimization:** $c$-approximation ($c>1$) if for **all inputs**, $\text{ALG} \leq c \cdot \text{OPT}$
> **Maximization:** $c$-approximation ($0 < c < 1$) if for **all inputs** $\text{ALG} \geq c \cdot \text{OPT}$

# Scheduling Problem

$m$ identical machines, want to schedule $n$ jobs. Each job has processing time $p_{i} > 0$. 
Minimize load of most loaded machine.

If $S_{j}$ is the set of jobs assigned to machine $j$, we minimize:
$$\max_{1 \leq j \leq m} \sum_{i \in S_{i}}p_{i}$$
**Alternative definition**

$n$ blocks, block $i$ has height $p_{i}$.
Arrange into $m$ stacks such that we minimize the height of the shortest.

![[Approximation Algorithms.png]]

**Problem 1** Give a concise argument that makespan of 8 is optimal for the block stacking example above.

> Since we have 3 stacks and the sum of all blocks is 22, we must have height at least 22 / 3 = 7.33. Since we only have integer heights, the minimum height must be $\lceil 7.33 \rceil = 8$.

### Bad greedy algorithm

Start with $m$ empty stacks, then for each block, place it in the shortest one so far.

> [!Theorem]
> This algorithm is a 2-approximation

- Let height of last block $i*$ added to tallest stack be $p_{i*}$
- Let remaining height of tallest stack $L$
- $\text{ALG}=L + p_{i*}$

- Every block must be placed somewhere, so $\forall i \; \text{OPT} \geq p_{i}$ and $\text{OPT} \geq p_{i*}$
- Algorithm chooses the *shortest* stack so $L$ must be the shortest until before $p_{i*}$
- Hence $\text{OPT} \geq L$

- $\text{ALG}=L + p_{i*}\leq OPT + OPT = 2OPT$

### Better greedy algorithm

Sort the blocks from biggest to smallest, then perform the greedy algorithm.

> [!Theorem]
> This algorithm is a 1.5-approximation

- Last block $i*$ added to tallest stack has height $p_{i*}$
- Remaining height is $L$
- $\text{OPT} \geq L$ and $\text{OPT} \geq p_{i*}$

Case $L>0$:
- $L$ was shortest stack, so all others have blocks too
- Blocks were processed in sorted order
- If we have $m$ stacks, we have at least $m+1$ blocks of size $\geq p_{i*}$
- By pigeonhole principle, since there are $m$ stacks, at least one block will contain 2 blocks of size at least $p_{i*}$
- Hence $\text{OPT} \geq 2p_{i*}$ or $p_{i*} \leq \frac{1}{2}OPT$
- $\text{ALG} = L + p_{i*} \leq \text{OPT} + \frac{1}{2} \text{OPT}=1.5 \text{OPT}$

Case $L=0$:
- $\text{ALG}=p_{i*}$
- Since $\text{OPT} \geq p_{i*}$, $\text{ALG}=\text{OPT}$

# Vertex Cover

