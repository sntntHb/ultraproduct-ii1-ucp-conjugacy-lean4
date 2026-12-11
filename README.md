# Negative Resolution of Problem 32 in `arXiv:2511.20377v3` (Ultraproduct $\mathrm{II}_1$ Factors)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4720](https://img.shields.io/badge/unsolved--science-PR%20%234720-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4720)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990820.svg)](https://doi.org/10.5281/zenodo.24990820)
[![Verify Lean 4](https://github.com/sntntHb/ultraproduct-ii1-ucp-conjugacy-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/ultraproduct-ii1-ucp-conjugacy-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization disproving **Problem 32** (`source/main.tex`, lines 430–432) of S. Kunnawalkam Elayavalli, *50 Open Problems: Ultraproduct II1 factors* (`arXiv:2511.20377v3`, August 2026).

> **Problem 32.** Suppose $M$ is a separable subfactor having two embeddings $\pi_i: M \to N^{\mathcal{U}}$ and further suppose $\varphi_n: N \to N$ are a sequence of unital completely positive maps, such that $\Phi = (\varphi_n)_{\mathcal{U}}$ conjugates $\pi_1$ to $\pi_2$. Then does there exist a unitary $u \in N^{\mathcal{U}}$ that conjugates $\pi_1$ and $\pi_2$?

**Answer: No** (unconditionally in ZFC, for every non-principal ultrafilter $\mathcal{U}$ on $\mathbb{N}$, with no CH assumption).

## Construction & Proof Sketch

- Take $N = M = L(\mathbb{F}_2)$ (a separable Connes-embeddable $\mathrm{II}_1$ factor; or $M = L(\mathbb{F}_2) \subsetneq L(\mathbb{F}_3) = N$ for a proper subfactor), the generator-flip automorphism $\alpha_0(a) = b$, $\alpha_0(b) = a$ inducing $\alpha \in \mathrm{Aut}(L(\mathbb{F}_2))$, $\pi_1 = \mathrm{diag}$, $\pi_2 = \mathrm{diag} \circ \alpha$, and $\varphi_n = \alpha$ (every $\varphi_n$ is a trace-preserving star automorphism, hence ucp, and $\Phi = \alpha^{\mathcal{U}}$ satisfies $\Phi \circ \pi_1 = \pi_2$).
- Under the twisted conjugation action $g \cdot y = \alpha_0(g) y g^{-1}$ on all of $\mathbb{F}_2$ (including $e$), let $E$ be the set of reduced words starting with $b^{\pm 1}$. Then $a \cdot (\mathbb{F}_2 \setminus E) \subseteq E$ (`twisted_a_compl_subset_E`), while $E$, $b \cdot E$, and $b^2 \cdot E$ are pairwise disjoint (`twisted_b_E_disjoint_E`, `twisted_b2_E_disjoint_E`, `twisted_b_E_disjoint_b2_E`).
- This paradoxical decomposition yields the explicit quantitative $L^2$ obstruction (`paradoxical_lower_bound`, `unitary_conjugation_obstruction_in_N`, `no_unitary_in_ultrapower_conjugates`):

$$
\max\big(\|u \lambda(a) u^{\ast} - \lambda(b)\|_2,\; \|u \lambda(b) u^{\ast} - \lambda(a)\|_2\big) \ge \frac{1}{18}
$$

for every unitary $u \in \mathcal{U}(L(\mathbb{F}_2))$, and hence the same $\ge 1/18$ lower bound for every unitary $U \in \mathcal{U}(L(\mathbb{F}_2)^{\mathcal{U}})$.

## Repository Contents

- [`Problem32Counterexample.lean`](Problem32Counterexample.lean) — Standalone pure Lean `4.36.0` formalization (990 lines, 8 exported theorems, standard axioms only).
- [`REPORT.md`](REPORT.md) — Full mathematical proof, prior-art audit, and remark on the hyperfinite case $N = R$.
- [`verify_all.py`](verify_all.py) — Portable stdlib-only verification script (hygiene, Lean 4 compilation and `#print axioms` audit, exhaustive combinatorial verification on $\mathbb{F}_2$ and $\mathbb{F}_3$, and numerical $L^2$ checks).

## Quick Verification

```bash
python verify_all.py
```

Expected result: exit code `0`, zero warnings, all 8 exported theorems verified with standard axioms only.
