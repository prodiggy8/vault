---
tags:
type:
author:
description:
aliases:
date created: Wednesday, December 2nd 2026, 6:22:38 pm
date modified: Wednesday, December 2nd 2026, 6:22:47 pm
---
Let $C(x)=A(x)B(x)$.
$$C(x)=c_{0}+c_{1}x+\dots c_{2d}x^{2d}$$
The coefficients of $C$ can be expressed in the following:
$$c_{k}=\sum_{0\leq i \\ j \leq d \\ i+j=k}a_{i} * b_{j}=\sum_{0 \leq i \leq k} a_{i}*b_{k-i}$$
If we think of $A$ and $B$ as vectors of numbers, $C$ is called the **convolution** of $A$ and $B$.

### Multiplying Large Numbers

Two $n$-bit $P$ and $Q$. Compute product.

Karatsuba is $T(n)=3T(n/2)+n=O(n^{\log_{2} 3})$.

Write $P$ and $Q$ as:
$$\begin{align}
P=\sum_{0 \leq i < n}2^ia_{i} && Q=\sum_{0 \leq 1 < n}2^ib_{i}
\end{align}$$
We can see that $P=A(2)$ and $Q=B(2)$ where $A$ and $B$ are two polynomials. So $C(2)=A(2) * B(2)=P * Q$. Compute the coefficients using FFT in $O(n \log n)$.

The result $C$ is not going to be binary though.
```pseudo title=Conversion
AC = 0
for i from 0 to 2n-2:
	AC += ci
	ci = AC mod 2
	AC /= 2
```

### String Matching

Pattern $P=p_{0}p_{1}p_{2}\dots$ and text $T=t_{0}t_{1}t_{2}t_{3}\dots$ where all characters come from alphabet $\Sigma=\{ 0,1,\dots,\ell-1 \}$.

Note: in the unit circle, $e^{i\phi} = \cos \phi + i\sin \phi$. Triangle with sides $\sin \phi$ and $\cos \phi$ and angle $\phi$.

If we have two points in the circle:



### Three Evenly Spaced 1s within a Binary String

Binary string $S$ of length $n$, let $S[i]$ denote the $i$th bit. $L=\{ i| S[i]=1 \}$ be the positions with 1s. We have to decide whether there are three evenly spaced 1s within $S$.

1. Naive: try all starting indices $i$ and all gap lengths $d$ and check. $i \leq n$ and $d \leq n$ so $O(n^2)$.
2. Convolutions:

Construct a polynomial: $$p(x)=\sum_{i=0}^{n-1} S[i]x^i$$
For instance, if we have 110110010 we would have $x^0 + x^1 + x^3 + x^4+x^7$. This step is $O(n)$.

Compute $p(x)^2$ using FFT multiplication.