---
tags:
type:
author:
description:
aliases:
date created: Wednesday, December 2nd 2026, 6:22:38 pm
date modified: Wednesday, December 2nd 2026, 6:22:47 pm
---
Let $A(x)$ and $B(x)$ be two polynomials of degree $d$.
$$\begin{align}
A(x)&=a_{0} + a_{1}x+a_{2}x^2+\dots+a_{d}x^d \\
B(x)&=b_{0} + b_{1}x+b_{2}x^2+\dots+b_{d}x^d
\end{align}$$
Let $C(x)$ be the product of both.
$$C(x)=c_{0}+c_{1}x+\dots c_{2d}x^{2d}$$
The coefficients of $C$ can be expressed in the following:
$$c_{k}=\sum_{0\leq i \\ j \leq d \\ i+j=k}a_{i} * b_{j}=\sum_{0 \leq i \leq k} a_{i}*b_{k-i}$$
If we think of $A$ and $B$ as vectors of numbers, $C$ is called the **convolution** of $A$ and $B$.

Can be done naively in $O(n^2)$. The FFT can be used to do it in $O(n \log n)$.

### Three Evenly Spaced 1s within a Binary String

Binary string $S$ of length $n$, let $S[i]$ denote the $i$th bit. $L=\{ i| S[i]=1 \}$ be the positions with 1s. We have to decide whether there are three evenly spaced 1s within $S$.

1. Naive: try all starting indices $i$ and all gap lengths $d$ and check. $i \leq n$ and $d \leq n$ so $O(n^2)$.
2. Convolutions:

Construct a polynomial: $$p(x)=\sum_{i=0}^{n-1} S[i]x^i$$
For instance, if we have 110110010 we would have $x^0 + x^1 + x^3 + x^4+x^7$. This step is $O(n)$.

Compute $p(x)^2$ using FFT multiplication.