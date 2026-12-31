# The Expected Measure of a Random Polytope Need Not Have a Sharp Threshold

**Paper by Haozhou Zhang** · [Read the paper (PDF, 6 pages)](The-Expected-Measure-of-a-Random-Polytope-Need-Not-Have-a-Sharp-Threshold.pdf) · [All notes](../README.md)

*This README was generated entirely by AI. Please refer to the paper for the precise statements and proofs.*

How many independent samples from a probability measure are needed for their convex hull to capture most of the mass?

In [Conjecture 1](https://arxiv.org/pdf/2405.07253#page=10), Brazitikos and Chasapis predict a sharp threshold for the expected mass of the hull for every sequence of log-concave probability measures. The proposed threshold for the logarithm of the sample size is the mean of the Cramér transform. The example below rules out any sharp threshold, even for uniform measures on convex bodies.

## A counterexample inside the cube

Take $N=\lceil e^{an}\rceil$ independent uniform points in $[0,1]^{n+1}$. Dyer, Füredi and McDiarmid showed that as $n$ tends to infinity, the expected volume of their convex hull tends to zero for $0<a<\kappa_0$ and to one for $a>\kappa_0$, for a constant $\kappa_0>0$.

Fix any $b>\kappa_0$. There exist $\delta>0$ and convex bodies $K_n\subseteq[0,1]^{n+1}$ with

$$
|K_n|\geq 1-e^{-\delta n}
$$

such that sampling uniformly from $K_n$ gives a continuous transition. For this same sequence of bodies, the limiting expected hull volume is zero for $0<a\leq\kappa_0$, increases strictly from zero to one on $[\kappa_0,b]$, and equals one for $a\geq b$.

Since $|K_n|\to 1$, the expected fraction of $K_n$ covered by the hull has the same limit. Every $a$ strictly between $\kappa_0$ and $b$ gives a different intermediate limit.

## Which transition intervals are possible?

**Theorem 1.1 (p. 1)** treats products of a compactly supported, full-dimensional log-concave probability measure $\mu$. Condition $\mu^{\otimes(n+1)}$ on a set $K_n$ whose complement has probability at most $e^{-\delta n}$. Sample the points from this conditional law and measure their convex hull with the same law.

For fixed $\mu$ and $\delta$, a continuous transition from zero to one, strictly increasing on $[a_-,a_+]$, can be realized by convex sets $K_n$ if and only if

$$
\kappa\leq a_-<a_+\leq R(\delta).
$$

The bounds $\kappa$ and $R(\delta)$ come from minimizing relative entropy over martingale couplings, as in equation (1.1). The theorem gives convergence in $L^1$. Page 2 explains the implication for the conjecture.

[PDF of the original GitHub version](https://raw.githubusercontent.com/haozhou-zhang/Convex_Geometry/9cad415f83cd925935182482d0feb648b33e053e/The-Expected-Measure-of-a-Random-Polytope-Need-Not-Have-a-Sharp-Threshold.pdf)
