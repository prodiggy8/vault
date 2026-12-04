---
tags:
type:
author:
description:
aliases:
date created: Friday, December 4th 2026, 9:10:41 am
date modified: Friday, December 4th 2026, 9:32:40 am
---
To show: through every point on the hyperboloid $x^2+y^2-z^2=1$ pass two distinct straight lines lying entirely on the surface.

*Proof.*

For each $\theta$, define the two lines
$$\begin{align}
r(t)&=(\cos\theta,\sin\theta,0)+t(-\sin\theta,\cos\theta,1) \\
r(t)&=(\cos\theta,\sin\theta,0)+t(-\sin\theta,\cos\theta,-1)
\end{align}$$
Each is a straight line because it has the form $p+tv$, where $p$ and $v$ are constant.

Substituting into the equation of the hyperboloid gives
$$\begin{aligned}
x^2+y^2-z^2
&=(\cos\theta-t\sin\theta)^2+(\sin\theta+t\cos\theta)^2-(\pm t)^2\\
&=\cos^2\theta+\sin^2\theta+t^2(\sin^2\theta+\cos^2\theta)-t^2\\
&=1
\end{aligned}$$
Thus every line we defined lies entirely on the hyperboloid.

Now fix height $z=h$. For the $+$ lines, set $t=h$ and for the $-$ lines, set $t=-h$. For either fixed value of $t$, let $\alpha=\arctan t$. Then
$$\begin{aligned}
x&=\cos\theta-t\sin\theta=\sqrt{1+t^2}\,\cos(\theta+\alpha)\\
y&=\sin\theta+t\cos\theta=\sqrt{1+t^2}\,\sin(\theta+\alpha)
\end{aligned}$$
As $\theta$ ranges over $[0,2\pi)$, these coordinates trace the entire circle
$$x^2+y^2=1+h^2,$$
which is the cross-section of the hyperboloid at height $h$. Therefore every point on the surface lies on a line from each family.

Finally we show that no line in one family coincides with a line in the other. Each line meets the plane $z=0$ exactly once, at $(\cos\theta,\sin\theta,0)$. However, their direction vectors
$$(-\sin\theta,\cos\theta,1)\quad\text{and}\quad(-\sin\theta,\cos\theta,-1)$$
are not parallel: they match in their first two numbers, so if they were parallel they'd have to be identical, but they're not, because one ends in +1 and the other in −1.

Hence through every point pass two distinct lines contained in the surface, so the hyperboloid is doubly ruled.

### The model

I built the hyperboloid $x^2+y^2-\left( \frac{z}{2.5} \right)^2=1.5$. I printed a 3d model by picking lines evenly spaced by 15 degrees in both directions so it’s clear the surface is doubly ruled and attached a disk in the bottom to make it a pen cup!

![[WhatsApp Image 2026-12-04 at 09.27.46 (1).jpeg|219]]

![[WhatsApp Image 2026-12-04 at 09.27.46.jpeg|220]]