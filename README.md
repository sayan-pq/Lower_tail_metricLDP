# Lower tail large deviations of the Directed Landscape

[Read the paper (PDF)](paper/directed-landscape-metric.pdf) · [LaTeX source](paper/directed-landscape-metric.tex)

How unlikely is it that the directed landscape lies below a prescribed ceiling for many pairs of endpoints at once? A single low passage requires every competing path to have small weight. When several passages cross the same region in different directions, how much of that cost can they share?

**Research status.** This AI-assisted draft presents proposed proofs for review. The new arguments, including the separation result in Section 15, have not been independently verified.

## Main result

Let $\mathcal L$ be the directed landscape and set $L_n(p,q)=n^{-1}\mathcal L(np,nq)$. For $p=(x,s)$ and $q=(y,t)$ with $s<t$, the typical value is $d(p,q)=-(y-x)^2/(t-s)$.

Theorem 1.1 gives a **one-sided large deviation principle at speed $n^2$**. In particular, for a compact set $K$ of endpoint pairs and a continuous ceiling $g$ on $K$, the proposed formula is

$$
\lim_{n\to\infty}-\frac{1}{n^2}\log\mathbb P\big(L_n|_K\le g\big)
=\min_{e:\ e|_K\le g}\mathcal I(e).
$$

The minimum ranges over continuous directed metrics satisfying the reverse triangle inequality. The same limit holds for a strict ceiling. Theorem 2.1 gives a counterexample to the ordinary full large deviation principle at this speed.

## What the paper derives

- **A common source or target** (Theorem 1.2). The cost is the infimum of $\frac{4\sqrt{3}}{5\pi}\int V^{5/2}\,dx\,dt$ over smooth, compactly supported, nonnegative potentials. A feasible potential must raise the action $\int(\dot\gamma^2+V(\gamma(t),t))\,dt$ of every path between each prescribed pair to at least the negative of its ceiling.
- **A single low passage** (Section 8). A drop of depth $a>0$ below the parabola over time $\tau$ costs $a^3/(12\tau)$. The paper computes the optimizing potential and the family of optimal paths. Conditional on $L_n((0,0),(0,1))\le-a$, the midpoint profile $L_n((0,0),(x,1/2))$ converges in probability to $-a/2$ uniformly on $|x|\le\sqrt{a/8}$.
- **A long ceiling for the Airy₂ process** (Proposition 9.1). For passages from $(0,0)$ to $(y,1)$ with $|y|\le L/2$ and ceiling $-y^2-a$, the cost per unit length tends to $4a^{5/2}/(15\pi)$ as $L\to\infty$. Section 9 also derives the corresponding lower bound from the [Airy occupation measure principle of Quastel and Rodriguez](https://arxiv.org/abs/2612.23660).
- **Several sources** (Theorem 1.3 and Sections 10–11). The joint cost of finitely many directions can be recovered from a long interval on a single Airy sheet. Even with all starting times zero and ending times one, the scalar potential formula can underestimate the cost by an arbitrarily large factor.

## Widely separated directions

Theorem 15.1 gives a proposed answer to the cost-sharing question. Let $\kappa(P)$ be the cost per unit area of imposing a finite list $P$ of affine ceilings. Write $Q^{[v]}$ for a second list with all its velocities shifted by $v$. The joint cost approaches the sum of the two costs as the velocities separate.

$$
\lim_{|v|\to\infty}\kappa(P\cup Q^{[v]})=\kappa(P)+\kappa(Q).
$$

The argument uses [temporal black noise](https://arxiv.org/abs/2404.16801) and [spatial reconstruction of the landscape](https://arxiv.org/abs/2607.18194) to separate two contributions to relative entropy. Figure 4 illustrates the geometry.

Corollary 15.5 gives $\beta=\infty$, where $\beta$ is the supremum of the ratio of joint cost to scalar cost. A smooth, compactly supported potential $V\ge 0$ with $V\not\equiv 0$ can impose a finite-cost ceiling from one source, yet the metric $e_V$ it defines has **infinite rate** when tested on all pairs.

## Which metrics have finite rate?

Theorem 12.1 measures the loss of a metric $e$ on short straight segments. For $z=(x,t)$ and velocity $v$, put

$$
B_h^e(z,v)=\left[-v^2-\frac{e(z,z+h(v,1))}{h}\right]_+ .
$$

The rate is finite exactly when both conditions hold.

1. For every rational $v$, the functions $B_{2^{-k}}^e(\cdot,v)$ are bounded in $L^{5/2}$ uniformly over $k\ge 0$. This excludes singular losses and gives a limiting velocity profile $G_e$ almost everywhere.
2. The joint local cost $\mathcal K(G_e(z,\cdot))$ is integrable over spacetime. Its integral equals $\mathcal I(e)$.

This characterization is deterministic given the variational formula and the properties of the local box cost. Theorem 13.1 gives a second test using weak derivatives from rational starting points. Corollary 15.8 shows that finite rate requires $G_e(z,v)\to 0$ as $|v|\to\infty$ at almost every spacetime point $z$.

## Open questions

- What is the exact joint cost at a fixed nonzero velocity separation? Do two equal-depth constraints always cost more than either one alone?
- Is square integrability of the velocity profile over spacetime and velocity necessary for finite rate?
- Does a weak large deviation principle hold with an upper bound for compact sets and a lower bound for all open sets?

## Building the paper

Both the source and the compiled PDF are in [paper/](paper/). The source includes all four TikZ figures and the bibliography. With TeX Live and `latexmk` installed, run the following from the repository root.

```sh
cd paper
latexmk -pdf -halt-on-error directed-landscape-metric.tex
```
