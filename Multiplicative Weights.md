---
tags:
type:
author:
description:
aliases:
date created: Tuesday, December 8th 2026, 12:19:20 am
date modified: Tuesday, December 8th 2026, 1:23:00 am
---

$n$ experts, and each day:

- see predictions
- make our own predictions
- the actual outcome is revealed

Goal: after $T$ days, we want to make less mistakes than the best expert.

**Strategy:** if best expert makes no mistakes, predict what the majority says and eliminate everyone who got it wrong. In $\log n$ mistakes time we would find the best expert.

**Without perfect expert:** if best expert makes $\leq M$ mistakes, run the above majority-and-halving, but when we finished discarding all experts, bring them back and restart.

- in each phase everyone makes at least one mistake
- we make $\log n + 1$
- if best expert makes $M$ mistakes there would be $M$ phases + a final that never finishes
- $(M+1)(\log n+1)$ mistakes

##### Deterministic Weighted Majority

Assign weights $w_{j}$ meaning how important their opinion is

- Initialize each $w_{j}=1$
- Each time an expert makes a mistake, half its weight
- Output the weighted majority (assuming a binary outcome)

> [!Theorem]
> If expert makes $M$ mistakes, the deterministic weighted majority algorithm makes $\leq 2.41(M+ \log n)$ mistakes.

*Proof.* 

Define $\Phi=\sum_{i=1}^nw_{i}$ with $\Phi_{0}=n$.

Each time a mistake is made, $\Phi_{i}\leq \frac{3}{4}\Phi_{i-1}$, since at least half of the weights gets halved. Hence $\Phi_{\text{final}}\leq\left( \frac{3}{4} \right)^m \cdot \Phi_{0}=\left( \frac{3}{4} \right)^m \cdot n$ for $m$ mistakes made in total.

In addition, the best expert $i*$ made $M$ mistakes. Since potential is sum of all, it must be more than the best, so $\Phi_{\text{final}}\geq w_{i*}=\left( \frac{1}{2} \right)^M$.

$$\begin{align}
\left( \frac{1}{2} \right)^M \leq \left( \frac{3}{4} \right)^m \cdot n \implies \left( \frac{4}{3} \right)^m \leq n2^M \\
m \cdot \log\left( \frac{4}{3} \right) \leq \log n + M \\
m \leq \frac{\log n+M}{\log\left( \frac{4}{3} \right)}=2.41(\log n+M)
\end{align}$$

**Lower bound:** no deterministic algorithm can make $<2M$ mistakes.
##### Randomized Weighted Majority

Start with unit weights. At each time pick a random expert, where expert $i$ is picked with probability $\frac{w_{i}}{\sum_{j}w_{j}}$ and use his prediction. Decrease weight by $(1-\epsilon)$ if mistake.

> [!Theorem]
> Let $\epsilon \leq \frac{1}{2}$. If best expert makes $M$ mistakes, the expected number of mistakes for this algorithm is at most $(1+\epsilon)M + \frac{\ln n}{\epsilon}$

*Proof.*

Same potential $\Phi=\sum_{j} w_{j}$. 