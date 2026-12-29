# Lower tail large deviations of the Directed Landscape

[Read the paper (PDF)](paper/directed-landscape-metric.pdf) · [LaTeX source](paper/directed-landscape-metric.tex)

How unlikely is it that the directed landscape lies below a prescribed ceiling for many pairs of endpoints at once? A single low passage requires every competing path to have small weight. When several passages cross the same region in different directions, how much of that cost can they share?

**Research status.** This AI-assisted draft presents proposed proofs for review. The new arguments, including the Airy₂ results in Section 9 and the separation result in Section 15, have not been independently verified.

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
- **The parabolic Airy₂ process** (Section 9). The draft derives a functional large deviation principle on compact sets and identifies the rate with the minimum of the Quastel–Rodriguez action under a ceiling.
- **Several sources** (Theorem 1.3 and Sections 10–11). The joint cost of finitely many directions can be recovered from a long interval on a single Airy sheet. Even with all starting times zero and ending times one, the scalar potential formula can underestimate the cost by an arbitrarily large factor.

## From the landscape to the Airy₂ process

At time one, the landscape from the origin has the law of $Z_n(y)=n^{-2/3}\mathcal A_2(n^{1/3}y)-y^2$ after rescaling. For a compact set $K$ and $f\in C(K)$, Theorem 9.2 gives the proposed rate in the uniform topology at speed $n^2$,

$$
J_K(f)=\min_{e:\ e((0,0),(y,1))\le f(y)\ \forall y\in K}\mathcal I(e).
$$

The metric bounds give the probability of staying below the ceiling. Brownian Gibbs resampling then moves the top curve into a uniform neighborhood of $f$ at no additional cost on the $n^2$ scale.

[Quastel and Rodriguez](https://arxiv.org/abs/2612.23660) study the occupation measure of **all** Airy lines. A single line carries mass $1/n$, so it can cross a ceiling without affecting the limiting measure. Theorem 9.3 uses their trajectory LDP and a resampling estimate to identify $J_K(f)$ with the minimum of their density and current action under the stationary ceiling $f(y)+y^2$. Theorem 9.6 gives a dual formula on paths and Section 9.6 constructs convergent upper and lower bounds.

For $a>0$, the draft computes three costs in these coordinates.

| Constraint on the parabolic process | Cost at speed $n^2$ | Reference |
| --- | --- | --- |
| $Z_n(0)\le -a$ | $a^3/12$ | Corollary 9.8 |
| $Z_n(y)\le -a$ for every real $y$ | $a^3/6$ | Corollary 9.9 |
| $Z_n(y)\le -y^2-a$ on $[-L/2,L/2]$ | $4La^{5/2}/(15\pi)+o(L)$ as $L\to\infty$ | Proposition 9.1 |

### Optimal profiles under lower-tail conditioning

Figure 2 compares a single pin with three interval ceilings. Each row shows the parabolic profile, the stationary profile obtained by adding $y^2$, and the optimal paths in spacetime. The rust point or arc marks the imposed constraint. The dashed green curve shows how the profile continues outside the observation set.

![Four Airy₂ profiles with their optimal paths. The off-center pin forms a cusp. The interval constraints give a rounded dip, a plateau, and a downward-curving arc.](paper/airy-lower-tail-shapes.png)

[Figure 2 as a vector PDF](paper/airy-lower-tail-shapes.pdf) · [Editable TikZ source](paper/airy-lower-tail-shapes.tex)

Proposition 9.10 gives the formulas. Corollary 9.11 proposes a proof of convergence of the conditioned top line to these profiles. The flat case gives a plateau on $[-1/\sqrt{2},1/\sqrt{2}]$ when the maximum is constrained to be at most $-1$. The paired views follow the upper-tail examples in [Das and Tsai, Figures 1–6](https://arxiv.org/pdf/2405.17041#page=5).

## Widely separated directions

Theorem 15.1 gives a proposed answer to the cost-sharing question. Let $\kappa(P)$ be the cost per unit area of imposing a finite list $P$ of affine ceilings. Write $Q^{[v]}$ for a second list with all its velocities shifted by $v$. The joint cost approaches the sum of the two costs as the velocities separate.

$$
\lim_{|v|\to\infty}\kappa(P\cup Q^{[v]})=\kappa(P)+\kappa(Q).
$$

The argument uses [temporal black noise](https://arxiv.org/abs/2404.16801) and [spatial reconstruction of the landscape](https://arxiv.org/abs/2607.18194) to separate two contributions to relative entropy. Figure 5 illustrates the geometry.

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

## How to cite

```bibtex
@misc{ai-lldpdl,
  author       = {{AI-generated text, unverified}},
  title        = {Lower tail large deviations of the Directed Landscape},
  howpublished = {\url{https://github.com/sayan-pq/Lower_tail_metricLDP}},
  note         = {Produced with AI agents run by S. Das. Version of 28 December 2026},
  year         = {2026}
}
```

## Building the paper

Both the source and the compiled PDF are in [paper/](paper/). The source includes all five TikZ figures and the bibliography. With TeX Live and `latexmk` installed, run the following from the repository root.

```sh
cd paper
latexmk -pdf -halt-on-error directed-landscape-metric.tex
```
