# Mathematical preprints

Research manuscripts by [Siyu Liu](https://orcid.org/0009-0008-3992-4653) and collaborators. Each entry links to the original preprint and to a versioned archive of the accompanying materials. Formal verification is described separately for each paper.

## 2026

<!-- preprint:beiduoa620-jpg/discrete-spherical-maximal-d4:begin -->
### [The endpoint for the discrete spherical maximal function in four dimensions](https://github.com/beiduoa620-jpg/discrete-spherical-maximal-d4)

**Xudong Lai and Siyu Liu** · Preliminary Research Manuscript · Not peer reviewed

[PDF](https://github.com/beiduoa620-jpg/discrete-spherical-maximal-d4/releases/download/v1.0.0/discrete-spherical-maximal-d4-v1.0.0.pdf) · [Repository](https://github.com/beiduoa620-jpg/discrete-spherical-maximal-d4) · [Release v1.0.0](https://github.com/beiduoa620-jpg/discrete-spherical-maximal-d4/releases/tag/v1.0.0) · [Zenodo 10.5281/zenodo.25558432](https://doi.org/10.5281/zenodo.25558432) · [AI disclosure](https://github.com/beiduoa620-jpg/discrete-spherical-maximal-d4/blob/v1.0.0/AI_USAGE.md)

**Abstract.** On $\mathbb{Z}^4$ we consider probability averages over spheres whose squared radii are positive integers not divisible by four. We prove that the associated maximal function is of weak type $(2,2)$. In particular, the maximal function over odd squared radii is bounded on $\ell^p$ for every $p>2$, as conjectured by Hughes. Our main result is a strong $\ell^2$ estimate for the maximal function obtained by removing one largest summand from each average of a nonnegative function. The proof uses congruences between the squared radii chosen at different centres. These congruences either yield orthogonality on hyperplanes over finite fields or force the chosen squared radii to agree with a quadratic polynomial on a large set of centres. For a nonconstant polynomial $P$, we bound the norm of a finite field operator applied to $f$ in terms of the $\ell^2$ mass of $f$ on the level sets of $P$. For a constant polynomial, we use a fourth moment estimate for Kloosterman sums. We also determine, up to constant factors, the norms of maximal functions with weights depending on the power of two dividing the squared radius.

**GitHub release** · v1.0.0, 2026-12-23 UTC

**Lean** · The Lean 4 project proves the weak type bound for odd squared radii, Theorem 1.1, Corollary 1.2, Proposition 6.1 and Theorem 10.1. Parts of the formal proof follow a different argument from the manuscript. [Details](https://github.com/beiduoa620-jpg/discrete-spherical-maximal-d4/blob/v1.0.0/lean/README.md)
<!-- preprint:beiduoa620-jpg/discrete-spherical-maximal-d4:end -->

<!-- preprint:beiduoa620-jpg/exact-divergence-sets:begin -->
### [Exact Divergence Sets of Fourier Series](https://github.com/beiduoa620-jpg/exact-divergence-sets)

**Xudong Lai and Siyu Liu** · Harmonic analysis · Preliminary Research Manuscript · Not peer reviewed

[PDF](https://github.com/beiduoa620-jpg/exact-divergence-sets/releases/download/v1.0.0/exact-divergence-sets-v1.0.0.pdf) · [Repository](https://github.com/beiduoa620-jpg/exact-divergence-sets) · [Release v1.0.0](https://github.com/beiduoa620-jpg/exact-divergence-sets/releases/tag/v1.0.0) · [Zenodo 10.5281/zenodo.25534223](https://doi.org/10.5281/zenodo.25534223) · [AI disclosure](https://github.com/beiduoa620-jpg/exact-divergence-sets/blob/v1.0.0/AI_USAGE.md)

**Abstract.** For an integrable function $f$ on the circle, let $D$ and $K$ denote the divergence and unboundedness sets of its symmetric Fourier partial sums. We characterize $(D,K)$ for continuous real functions by weighted lengths on adjacent arcs and for the disc algebra by an arc density condition. In both classes and in every $L^p$ with $1<p\le\infty$, the possible sets $K$ are precisely the null $G_\delta$ sets. Ul'yanov asked whether every such set $E$ admits a continuous real function with $D=K=E$. The answer is negative even for bounded functions. Indeed, if $f\in L^\infty$ and $K$ is dense in an open arc, every nonempty open subarc contains a nonempty perfect subset of $D\setminus K$. For every null $G_\delta$ set $E$, however, there is a real $f\in\bigcap_{1\le p<\infty}L^p$ with $D=K=E$. The class of divergence sets increases strictly from the disc algebra to continuous real functions and then to bounded real functions. We exhibit both strict inclusions using functions with uniformly bounded partial sums.

**GitHub release** · v1.0.0, 2026-12-22 UTC
<!-- preprint:beiduoa620-jpg/exact-divergence-sets:end -->

<!-- preprint:beiduoa620-jpg/sl3-ccap:begin -->
### [Completely contractive approximation on noncommutative L^p-spaces of SL₃ lattices](https://github.com/beiduoa620-jpg/sl3-ccap)

**Xudong Lai and Siyu Liu** · Operator algebras · Preliminary Research Manuscript · Not peer reviewed

[PDF](https://github.com/beiduoa620-jpg/sl3-ccap/releases/download/v1.0.0/sl3-ccap-v1.0.0.pdf) · [Hexagon 2612.04201v1](https://hexagonmath.org/2612.04201v1) · [Earlier version on arXiv (2612.13184v1)](https://arxiv.org/abs/2612.13184v1) · [Repository](https://github.com/beiduoa620-jpg/sl3-ccap) · [Release v1.0.0](https://github.com/beiduoa620-jpg/sl3-ccap/releases/tag/v1.0.0) · [Zenodo 10.5281/zenodo.25415129](https://doi.org/10.5281/zenodo.25415129) · [AI disclosure](https://github.com/beiduoa620-jpg/sl3-ccap/blob/v1.0.0/AI_USAGE.md)

**Abstract.** De la Salle asked whether L^p(VN(SL₃(ℤ))) has the completely bounded approximation property (CBAP) for some 2 < p ≤ 4. We prove that it has the completely contractive approximation property (CCAP) for every such p. More generally, let F be a non-discrete local field and Γ a lattice in SL₃(F). For 1 < p < ∞, the operator space approximation property, the CBAP and the CCAP of L^p(VN(Γ)) are equivalent and hold exactly when 4/3 ≤ p ≤ 4. For every discrete subgroup Γ of SL₃(F), a single sequence of finitely supported Fourier multipliers establishes the CCAP throughout this range. We deduce that SL₃(F) has the completely bounded Schur approximation property exactly for 4/3 ≤ p ≤ 4. At p = 4, the approximation theorem shows that the group factors VN(SL₃(ℤ)) and VN(PSLᵣ(ℤ)) are not stably isomorphic for any integer r ≥ 5.

**Current archive** · v1.0.0, 19 December 2026 UTC. The PDF and source match Hexagon 2612.04201v1. At the time of archiving, the authors had submitted v2 to [arXiv](https://arxiv.org/abs/2612.13184), where only v1 was publicly listed.
<!-- preprint:beiduoa620-jpg/sl3-ccap:end -->

### [Failure of weak type (1,1) for the lacunary spherical maximal operator](https://github.com/beiduoa620-jpg/lacunary-spherical-maximal)

**Xudong Lai and Siyu Liu** · Harmonic analysis · Preliminary Research Manuscript · Not peer reviewed

[PDF](https://github.com/beiduoa620-jpg/lacunary-spherical-maximal/releases/download/v1.0.0/lacunary-spherical-maximal-v1.0.0.pdf) · [arXiv:2612.26394](https://arxiv.org/abs/2612.26394) · [Repository](https://github.com/beiduoa620-jpg/lacunary-spherical-maximal) · [Release v1.0.0](https://github.com/beiduoa620-jpg/lacunary-spherical-maximal/releases/tag/v1.0.0) · [Zenodo 10.5281/zenodo.25409928](https://doi.org/10.5281/zenodo.25409928)

**Abstract.** The lacunary spherical maximal operator fails to be of weak type (1,1) in every dimension at least two. For M consecutive powers of two, the weak type constant grows at least logarithmically in M, even for indicators of finite unions of cubes. The proof uses common directions at several radii and estimates for line projections of random densities. A single compactly supported integrable function exhibits both almost everywhere divergence on the unit cube at small scales and superlevel sets of infinite measure in every large-radius tail.

**First public announcement** · 17 December 2026 UTC on arXiv (submitted 16 December).  
**Current archive** · v1.0.0, 19 December 2026 UTC.  
**Lean 4** · Partial formalization of the paper, including Theorems 1.1 and 1.2, Lemma 2.1 and the dyadic case of Corollary 6.1 for starting exponents at least 3. Theorem 1.3 for general radii remains outside the formalization. [Verification details](https://github.com/beiduoa620-jpg/lacunary-spherical-maximal/blob/v1.0.0/lean/README.md) · [AI disclosure](https://github.com/beiduoa620-jpg/lacunary-spherical-maximal/blob/v1.0.0/AI_USAGE.md)
