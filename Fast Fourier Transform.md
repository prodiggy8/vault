---
tags:
type:
author:
description:
aliases:
date created: Tuesday, December 8th 2026, 1:54:49 am
date modified: Tuesday, December 8th 2026, 1:54:53 am
---
$$p(x)=\sum_{i=0}^d c_{i}x^i=c_{0} + c_{1}x + c_{2}x^2 + \dots$$
They can be multiplied, for
$$C(x)=A(x) \cdot B(x)=c_{0}+c_{1}x + c_{2}x^2+\dots$$
$$c_{k}=\sum_{0\leq i \\ j \leq k \\ i + j = k}a_{i}b_{j} =\sum_{0 \leq i \leq k}a_{i}b_{k-i}$$
**Roots of unity** is an $n^{\text{th}}$ root of 1 for some value of $n$, i.e., a complex number $\omega$ is an $n^{\text{th}}$ root if
$$\omega^n=1$$
There are exactly $n$ complex $n^{\text{th}}$ roots of unity:
$$e^\frac{{2\pi ik}}{n}=(e^{\frac{2\pi i}{n}})^k$$ for $k=0,1,\dots,n-1$.

And they are equally spaced in the complex unit circle. We can choose $\omega = (e^{2\pi i / n})^k$. The complete list then becomes $\omega, \omega^2, \dots, \omega^{n-1}$.

A **primitive** is a root of unity whose powers first return to 1 at exponent $n$ (not counting 0).
$$\begin{align}
\omega^n=1 \\
\omega^j \neq 1 && 0 < j < n
\end{align}$$
> [!Theorem] Halving lemma
> For any **even** $n\geq 0$, the squares of the complex $n^{\text{th}}$ roots of unit are precisely the $(n/2)^{\text{th}}$ roots of unity.

- That’s because $z^2=(-z)^2=(z^2)^{n/2}=1$

### Polynomial multiplication

If we know the value of a degree $d$ polynomial at $d+1$ distinct points, that uniquely determines it.

Let $N=2d+1$ so the degree of $C$ is less than $N$
1. Pick $N$ points $x_{0},x_{1},\dots$ 
2. Evaluate $A(x_{0}),\dots,A(x_{N-1})$ and $B(x_{0}),\dots,B(x_{N-1})$
3. Compute $C(x_{0}),\dots,C(x_{N-1})$ where $C(x)=A(x)B(x)$.
4. Interpolate to get coefficients of $C$

Best algorithms to perform steps 2 and 4 are $O(n^2)$.

### Point-Value Form

We write:
$$
\begin{align}
A_{\text{even}}(x)=a_{0} + a_{2}x + \dots \\
A_{\text{odd}}(x)=a_{1} + a_{3}x + \dots
\end{align}
$$
Notice we halved all the powers (the odd ones are one less than that even):
$$A(x)=A_{\text{even}}(x^2)+x \cdot A_{\text{odd}}(x^2)$$

Now we can use **root of units** as the points, because if we square them we just get half the points!

Let $A(x)$ be the polynomial. The Discrete Fourier Transform of the coefficient vector to another vector of $N$ numbers as follows:
$$F_{N}(a_{0}, a_{1}, \dots)=(A(\omega^0),A(\omega^1),A(\omega^2),\dots)$$
#### FFT

$$
\begin{align}
F_{N}(A)_{j} &= A(\omega^j)  \\
&=\sum_{i}a_{i}(\omega^j)^i \\
&=\sum_{i \text{ even}}a_{i}(\omega^j)^i + \sum_{i \text{ odd}}a_{i}(\omega^j)^i \\
&=\sum_{i=0}^{N/2 - 1}a_{2i}(\omega^j)^{2i} + \sum_{i=0}^{N/2 - 1}a_{2i+1}(\omega^j)^{2i+1} \\
&=\sum_{i=0}^{N/2 - 1}a_{2i}(\omega^2)^{ij}  + \omega^j \sum_{i=0}^{N/2 - 1}a_{2i+1}(\omega^2)^{ij} \\
&=\sum_{i=0}^{N/2 - 1}a_{2i}(\omega_{N / 2})^{i(j \mod N / 2)}  + \omega_{N}^j \sum_{i=0}^{N/2 - 1}a_{2i+1}(\omega_{N/2})^{i(j \mod N/2)}
\end{align}
$$
$$=F_{N/2}(A_{\text{even}})_{j \mod N / 2} + \omega^j_{N} F_{N / 2}(A_{\text{odd}})_{j \mod N / 2}$$
```pseudo title=FFT
FFT([a0, a1, ...], omega, N):
	if N = 1 then return a0
	
	F_even = FFT([a0, a2, ...], omega^2, N/2)
	F_odd = FFT([a1, a3, ...], omega^2, N/2)
	F = []
	x = 1
	
	for j = 0 to N - 1:
		F[j] = F_even[j mod N/2] + x * F_odd[j mod N/2]
		x = x * omega
		
	return F
```

Recurrence: $2T\left( \frac{N}{2} \right) + O(N) = O(N \log N)$

#### Inverse DFT

The previous solves step 2 of the algorithm We still need to interpolate to get back the coefficients.

The forward transofrm takes the coefficients and computes its **values** at the roots of unity. **Interpolation** will take the values and recover the coefficients.
$$F^{-1}_{N}(F_{N}(A) \cdot F_{N}(B))$$
