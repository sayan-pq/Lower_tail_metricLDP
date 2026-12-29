# Metric lower tails of the directed landscape and joint costs on the Airy sheet

[Read the paper (PDF)](paper/directed-landscape-metric.pdf) · [LaTeX source](paper/directed-landscape-metric.tex)

How unlikely is it that the directed landscape lies below a prescribed ceiling for many pairs of endpoints at once? A single low passage requires every competing path to have small weight. When several passages cross the same region in different directions, how much of that cost can they share?

**Research status.** This AI-assisted draft presents proposed proofs for review. The new arguments have not been independently verified. The joint cost for two distinct directions remains open.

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
- **A long ceiling for the Airy₂ process** (Proposition 9.1). For passages from $(0,0)$ to $(y,1)$ with $|y|\le L/2$ and ceiling $-y^2-a$, the cost per unit length tends to $4a^{5/2}/(15\pi)$ as $L\to\infty$.
- **Several sources** (Sections 10–11). The joint cost of finitely many directions can be recovered from a long interval on a single Airy sheet. If the scalar potential formula underestimates the cost of any finite family of constraints, it already does so for some family with all starting times zero and ending times one.

## Which metrics have finite rate?

Theorem 12.1 measures the loss of a metric $e$ on short straight segments. For $z=(x,t)$ and velocity $v$, put

$$
B_h^e(z,v)=\left[-v^2-\frac{e(z,z+h(v,1))}{h}\right]_+ .
$$

The rate is finite exactly when both conditions hold.

1. For every rational $v$, the functions $B_{2^{-k}}^e(\cdot,v)$ are bounded in $L^{5/2}$ uniformly over $k\ge 0$. This excludes singular losses and gives a limiting velocity profile $G_e$ almost everywhere.
2. The joint local cost $\mathcal K(G_e(z,\cdot))$ is integrable over spacetime. Its integral equals $\mathcal I(e)$.

This characterization is deterministic given the variational formula and the properties of the local box cost. Theorem 13.1 gives a second test using weak derivatives from rational starting points.

## Open questions

Section 14 relates the finite-rate domain to a constant $\beta$ measured by uniformly depressing the centered Airy sheet over a growing range of velocities. Is $\beta$ finite? If so, a single scalar potential suffices to characterize finiteness. Is $\beta=1$? That would give the exact scalar formula for every metric. A weak large deviation principle with the upper bound restricted to compact sets also remains open.

## Building the paper

Both the source and the compiled PDF are in [paper/](paper/). The source includes all three TikZ figures and the bibliography. With TeX Live and `latexmk` installed, run the following from the repository root.

```sh
cd paper
latexmk -pdf -halt-on-error directed-landscape-metric.tex
```
