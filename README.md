# A weak law for Fréchet means in negative curvature

**Zhouding Liu** · Research preprint · 4 pages

[Read the paper](Frechet_Means.pdf) · [LaTeX source](Frechet_Means.tex) · [Original question, pp. 4–5 and Appendix D](https://arxiv.org/pdf/2509.02074v2#page=5) · [Journal article](https://doi.org/10.1016/j.spl.2026.110875)

## Can a sample Fréchet mean converge when the Kolmogorov–Feller tail condition fails?

Jongmin Lee and Sungkyu Jung proved a sufficient condition for convergence in probability under geodesic symmetry. They proved its necessity in flat space and conjectured that necessity could fail on noncompact symmetric spaces.

Corollary 1.3 shows that the converse holds for every symmetric i.i.d. law on a symmetric Hadamard manifold exactly when the manifold is flat. In a hyperbolic plane, take independent radii with tail $1/r$ for $r\ge 1$ and independent directions uniform on the four rays of two perpendicular lines. The sample mean converges in probability to the center even though $n\,\mathbb P(R>n)=1$. Put all the mass on one line with fair signs and convergence fails.

## Further results

- Theorem 1.1 gives a matrix criterion for independent symmetric data in pinched negative curvature. The directions may depend on the radii.
- Theorem 1.2 gives an exact tail test for i.i.d. samples with independent radii and directions spread over more than one line.
- Proposition 4.1 identifies the stable limit of the logarithm of the sample mean multiplied by $\log n$ in real hyperbolic space at the Pareto boundary.

This is an AI-assisted, unrefereed proof. Independent checks are welcome.

Build with `latexmk -pdf Frechet_Means.tex` using TeX Live.

**Keywords** — Fréchet means, heavy tails, Kolmogorov–Feller weak law, Hadamard manifolds, negative curvature, Lee–Jung converse, stable laws.
