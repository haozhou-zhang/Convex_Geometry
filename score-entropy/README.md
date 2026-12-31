# The Entropy of the Score for Log-Concave Measures

**Paper by Haozhou Zhang** · [Read the paper (PDF, 6 pages)](The-Entropy-of-the-Score-for-Log-Concave-Measures.pdf) · [All notes](../README.md)

*This README was generated entirely by AI. Please refer to the paper for the precise statements and proofs.*

Let $X$ have a log-concave density $f$ on $\mathbb{R}^d$. Its score $Z=\nabla\log f(X)$ is defined almost surely. If $X$ is isotropic, then

$$
h(Z)\leq h(X),
$$

with equality if and only if $X$ is standard Gaussian. Here $h$ denotes differential entropy, with $h(Z)=-\infty$ if the law of the score has a singular component.

## Stability in Wasserstein distance

**Theorem 1 (p. 1).** Let $\Sigma$ be the covariance matrix of $X$, let $\mu_0$ be the law of $\Sigma^{-1/2}(X-\mathbb{E}X)$, and let $\gamma_d$ be standard Gaussian measure. Then

$$
h(X)-h(Z)-\log\det\Sigma
\geq \frac{1}{2d} W_2^4(\mu_0,\gamma_d).
$$

Thus a small entropy gap forces the standardized law of $X$ to be close to Gaussian in quadratic Wasserstein distance. For arbitrary covariance, equality in $h(Z)\leq h(X)-\log\det\Sigma$ holds exactly for Gaussian $X$.

## Connection to the inverse logarithmic Sobolev inequality

Write $f=e^{-V}$. Equation (1.2) expresses the entropy difference in terms of the Alexandrov Hessian of $V$.

$$
h(Z)-h(X)=\mathbb{E}\log\det D^2V(X).
$$

The inverse logarithmic Sobolev inequality bounds this expectation by $d\log(2\pi e)-2h(X)$. Theorem 1 replaces that upper bound by $-\log\det\Sigma$. The improvement equals twice the relative entropy of $X$ with respect to the Gaussian with the same mean and covariance.

## Proof and sharpness

Sections 2 and 3 use the Brenier map from Gaussian measure and a curvature estimate. Section 4 treats general log-concave densities. The remark on p. 5 uses standardized gamma variables and their independent products to show that the fourth power of $W_2$ and the order $1/d$ are optimal.

[PDF of the original GitHub version](https://raw.githubusercontent.com/haozhou-zhang/Convex_Geometry/9cad415f83cd925935182482d0feb648b33e053e/The-Entropy-of-the-Score-for-Log-Concave-Measures.pdf)
