---
tags:
type:
author:
description:
aliases:
date created: Friday, December 4th 2026, 6:18:53 pm
date modified: Friday, December 4th 2026, 6:19:17 pm
---
### Problem 1

##### a)
On the unit sphere $\rho=1$, normal is $n=(x,y,z)$. $F \cdot n = -(x^2 + y^2 + z^2)=-1$.

$$\iint_{S} F \cdot n \; dS = - \text{area}=-4\pi$$
##### b)
$$\frac{\partial}{\partial x}\left( -\frac{x}{\rho^3} \right)=-\rho^{-3} + (-x)(-3\rho^{-4}) \frac{x}{\rho}=-\rho^{-3}+3x^2\rho^{-5}$$
Same for $y$, $z$ derivatives.
$$\nabla \cdot F = -3p^{-3} + 3(x^2 + y^2 + z^2)\rho^{-5}=0$$
It doesn’t contradict the divergence theorem because $F$ is undefined at origin, but theorem requires continuity.

##### c)
The new sphere doesn’t contain the origin, so the divergence theorem will apply now:
$$\iint_{S} F \cdot n \; dS = \iiint_{E} \nabla \cdot F \; dV = 0$$
##### d)
Define a small sphere of radius $\epsilon$ centered at origin so the divergence theorem applies for the rest of the region.

The boundary for the remaining region will be the original boundary plus the small sphere. On the small sphere boundary the normal has opposite direction: $n=-\hat{\rho}$. 
$$\iint_{S_{\epsilon}}\left( -\frac{\hat{\rho}}{\epsilon^2} \cdot (-\hat{\rho}) \right)dS=\frac{1}{\epsilon^2}(4\pi \epsilon^2)=4\pi$$
Since the total will be 0, the remaining part (flux for outer boundary) will be $-4\pi$.

### Problem 2
##### a)
$$F=f(r)\hat{r}$$
Given two circles centered at origin, with radius $a,b$ such that $0 < a < b$.  The outer normals are $\hat{r}$ in the outer circle and $-\hat{r}$.
$$
\begin{align}
F \cdot n = f(b)\hat{r} \cdot \hat{r}=f(b) \\
\end{align}
$$
And same for the inner circle. So outer flux is $f(b) \cdot 2\pi b$ and $-f(a)\cdot 2\pi a$. Since divergence is 0 we have: 
$$0 = 2\pi b f(b)-2\pi a f(a) \implies bf(b)=af(a)$$
Since this holds for any radius $r$, we define $C=rf(r)$ and substituting back:
$$F=\frac{C}{r}\hat{r}$$
##### b)
$$F=f(\rho)\hat{\rho}$$Same as in part a) we define two spheres with radius $a \leq \rho \leq b$, $0 < a < b$. By divergence theorem:
$$0=4\pi b^2 f(b)-4\pi a^2f (a)$$
Since holds for any $\rho$, $C=\rho^2f(p)$, then:
$$F=\frac{C}{\rho^2}\hat{\rho}$$

### Problem 3

Pick any $0<a<b$ and let $E$ be the region between the circles $r=a$ and $r=b$. Since $E$ doesn’t include the origin and the zero circulation given, the curl is 0 throughout $E$. So by Stokes’ (normal k):
$$\oint_{\partial E}F \cdot dr=\iint_{E}(\nabla \times F)\cdot kdA=0$$
The outer circle $C_{b}$ is oriented counterclockwise so unit tangent is $\hat{\theta}$. The inner circle is clockwise so $-\hat{\theta}$.
$$\begin{aligned} \int_{C_b}\mathbf F\cdot d\mathbf r &=\int_{C_b}\mathbf F\cdot\mathbf T\,ds\\ &=\int_{C_b}f(b)\hat{\theta}\cdot\hat{\theta}\,ds\\ &=f(b)\int_{C_b}ds\\ &=2\pi b f(b). \end{aligned}$$
Similarly:
$$\int_{C_{a}}F \cdot dr = -2\pi af(a)$$
Once again, $bf(b)=af(a)$ and this holds for any radius so we define $C=r f(r)$ and $f(r)=\frac{C}{r}$.

Hence: $$F=\frac{C}{r}\hat{\theta}$$

### Problem 4

$F=\langle P,Q,R \rangle$
$\nabla \times F=\langle R_{y}-Q_{z}, P_{z}-R_{x}, Q_{x}-P_{y} \rangle$
$$\nabla\times(\nabla\times\mathbf F) = \begin{pmatrix} \displaystyle \frac{\partial}{\partial y} \left(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right) - \frac{\partial}{\partial z} \left(\frac{\partial P}{\partial z}-\frac{\partial R}{\partial x}\right) \\[8pt] \displaystyle \frac{\partial}{\partial z} \left(\frac{\partial R}{\partial y}-\frac{\partial Q}{\partial z}\right) - \frac{\partial}{\partial x} \left(\frac{\partial Q}{\partial x}-\frac{\partial P}{\partial y}\right) \\[8pt] \displaystyle \frac{\partial}{\partial x} \left(\frac{\partial P}{\partial z}-\frac{\partial R}{\partial x}\right) - \frac{\partial}{\partial y} \left(\frac{\partial R}{\partial y}-\frac{\partial Q}{\partial z}\right) \end{pmatrix}$$
$$\nabla \times (\nabla F)= \begin{pmatrix}
Q_{xy}+R_{xz}-P_{yy}-P_{zz}\\
P_{xy}+R_{yz}-Q_{zz}-Q_{zz} \\
P_{xz} + Q_{yz} - R_{xx} - R_{yy}
\end{pmatrix}$$
Now the right hand side:
$$\nabla  \cdot F=P_{x}+Q_{y}+R_{z}$$
$$\begin{aligned} \nabla(\nabla\cdot\mathbf F) &= \begin{pmatrix} \frac{\partial}{\partial x}(P_x+Q_y+R_z)\\ \frac{\partial}{\partial y}(P_x+Q_y+R_z)\\ \frac{\partial}{\partial z}(P_x+Q_y+R_z) \end{pmatrix}\\[4pt] &= \begin{pmatrix} P_xx+Q_{xy}+R_{xz}\\ P_{xy}+Q_{yy}+R_{yz}\\ P_{xz}+Q_{yz}+R_{zz} \end{pmatrix} \end{aligned}$$
$$\nabla^2\mathbf F = \begin{pmatrix} \nabla^2P\\ \nabla^2Q\\ \nabla^2R \end{pmatrix} = \begin{pmatrix} P_{xx}+P_{yy}+P_{zz}\\ Q_{xx}+Q_{yy}+Q_{zz}\\ R_{xx}+R_{yy}+R_{zz} \end{pmatrix}$$
$$\begin{aligned} \nabla(\nabla\cdot\mathbf F)-\nabla^2\mathbf F &= \begin{pmatrix} P_{xx}+Q_{xy}+R_{xz}-(P_{xx}+P_{yy}+P_{zz})\\ P_{xy}+Q_{yy}+R_{yz}-(Q_{xx}+Q_{yy}+Q_{zz})\\ P_{xz}+Q_{yz}+R_{zz}-(R_{xx}+R_{yy}+R_{zz}) \end{pmatrix}\\[4pt] &= \begin{pmatrix} Q_{xy}+R_{xz}-P_{yy}-P_{zz}\\ P_{xy}+R_{yz}-Q_{xx}-Q_{zz}\\ P_{xz}+Q_{yz}-R_{xx}-R_{yy} \end{pmatrix}\end{aligned}$$
which is the same as LHS.

### Problem 5

##### a)
$$\begin{align}
\nabla \times B = \frac{\partial E}{\partial t}+J\\
\nabla (\nabla \times B)=\nabla \cdot \frac{\partial E}{\partial t} + \nabla \cdot J
\end{align}$$
And since the divergence of a curl is zero this equals 0. Assuming continuous second partials, we can use Clairauts theorem:
$$
\begin{aligned} \nabla\cdot\left(\frac{\partial\mathbf E}{\partial t}\right) &= \frac{\partial}{\partial x}\left(\frac{\partial E_x}{\partial t}\right) +\frac{\partial}{\partial y}\left(\frac{\partial E_y}{\partial t}\right) +\frac{\partial}{\partial z}\left(\frac{\partial E_z}{\partial t}\right)\\ &=\frac{\partial}{\partial t} \left( \frac{\partial E_x}{\partial x} +\frac{\partial E_y}{\partial y} +\frac{\partial E_z}{\partial z} \right)\\ &=\frac{\partial}{\partial t}(\nabla\cdot\mathbf E) \end{aligned}
$$
Since $\nabla \cdot E=\rho$ then
$$\nabla \cdot \left( \frac{\partial E}{\partial t} \right)=\frac{\partial \rho}{\partial t}$$
and
$$\nabla J + \frac{\partial \rho}{\partial t}=0$$
##### b)
If $\rho=0$ and $J=0$ then:
$$\begin{align}
\nabla \cdot E = 0 \\
\nabla \cdot B = 0 \\
\nabla \times E = -\frac{\partial B}{\partial t}\\
\nabla \times B = \frac{\partial E}{\partial t}
\end{align}$$
Using that fact:
$$\begin{aligned} \nabla\times(\nabla\times\mathbf E) &=-\frac{\partial}{\partial t}(\nabla\times\mathbf B)\\ &=-\frac{\partial}{\partial t} \left(\frac{\partial\mathbf E}{\partial t}\right)\\ &=-\frac{\partial^2\mathbf E}{\partial t^2} \end{aligned}$$
Also by problem 4 and the fact that $\nabla \cdot E = 0$:
$$\nabla\times(\nabla\times\mathbf E) =\nabla(\nabla\cdot\mathbf E)-\nabla^2\mathbf E =-\nabla^2\mathbf E$$
Equating we get:
$$\frac{\partial^2\mathbf E}{\partial t^2}=\nabla^2\mathbf E$$
Now we do the same for the last equation:
$$\begin{aligned} \nabla\times(\nabla\times\mathbf B) &=\frac{\partial}{\partial t}(\nabla\times\mathbf E)\\ &=\frac{\partial}{\partial t} \left(-\frac{\partial\mathbf B}{\partial t}\right)\\ &=-\frac{\partial^2\mathbf B}{\partial t^2} \end{aligned}$$
$$\nabla\times(\nabla\times\mathbf B)=-\nabla^2\mathbf B$$
$$\frac{\partial^2\mathbf B}{\partial t^2}=\nabla^2\mathbf B$$
### Problem 6
Let $A(r)$ be the average value of $\phi$ on the circle at the boundary of $B_r$ (call it $C_r$)
$$
A(r)=\frac{1}{2\pi r}\int_{C_r}\phi\,ds
$$
Let $(x,y)=(r\cos\theta,r\sin\theta)$, where $0\le\theta\le2\pi$:
$$
A(r)=\frac{1}{2\pi}\int_0^{2\pi} \phi(r\cos\theta,r\sin\theta)\,d\theta
$$
$$
A'(r)=\frac{1}{2\pi}\int_0^{2\pi} \left( \phi_x(r\cos\theta,r\sin\theta)\cos\theta +\phi_y(r\cos\theta,r\sin\theta)\sin\theta \right)\,d\theta
$$

The outward unit normal is $n=(\cos\theta,\sin\theta)$, so the integrand is $\nabla\phi\cdot n$
$$
A'(r)=\frac{1}{2\pi r} \int_{C_r}\nabla\phi\cdot n\,ds
$$
Since $\phi$ is harmonic, the divergence theorem gives
$$
\begin{aligned}
A'(r)
&=\frac{1}{2\pi r}\iint_{B_r}\nabla\cdot(\nabla\phi)\,dA\\
&=\frac{1}{2\pi r}\iint_{B_r}\nabla^2\phi\,dA\\
&=0
\end{aligned}
$$
So $A(r)$ is constant, and continuity gives
$$
\lim_{r\to0^+}A(r)
=\frac{1}{2\pi}\int_0^{2\pi}\phi(0,0)\,d\theta
=\phi(0,0)
$$
Thus, using $|C_r|=2\pi r$,
$$
\phi(0,0)=\frac{1}{|C_r|} \int_{C_r}\phi\,ds
$$
