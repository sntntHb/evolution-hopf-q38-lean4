# Complete Negative Resolution of Question 38 (`q:hopf`) on Evolution Algebras

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue)](https://lean-lang.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE) [![unsolved-science PR #5009](https://img.shields.io/badge/unsolved--science-PR%20%235009-purple)](https://github.com/Okidoki9903/unsolved-science/pull/5009) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542737.svg)](https://doi.org/10.5281/zenodo.25542737)

This directory contains a complete, machine-verified negative resolution of **both** parts of **Question 38 (`q:hopf`)** from:

> I. Kaygorodov, C. Martín González, and A. Viruel,  
> *"Evolution algebras: a survey of results and a list of open problems"*,  
> `arXiv:2610.22248` (October 2026).

## Problem Statement (Question 38 / `q:hopf`)

1. **Part 1:** For perfect evolution algebras of arbitrary dimension, is a faithful tight $p$-algebra isomorphic to the Hopf algebra representing $\mathbf{Aut}(A)$?
2. **Part 2:** Is $\mathrm{Aut}(A) = 1$ equivalent to the non-existence of faithful associative commutative representations?

Both properties were proved in dimension two in Y. Cabrera Casado, M. I. Cardoso Gonçalves, D. Gonçalves, D. Martín Barquero, C. Martín González, and I. Ruiz Campos (`arXiv:2407.15769`).

## Summary of Results

We prove that **both** parts have a **negative** answer:

- **Part 1 is false in every dimension $n \ge 3$ over every field $K$:**  
  For the $n$-dimensional diagonal perfect evolution algebra $A = K^n$ ($`e_i^2 = e_i`$, $`e_i e_j = 0`$ for $i \neq j$) and the involution product $p(a,b) = a b^*$, the tight universal $p$-algebra is $(K^n, \mathrm{id})$ (faithful, with $`|\mathrm{Hom}_{\mathrm{Alg}_K}(K^n, K)| = n`$). In contrast, any unital commutative associative algebra $\mathcal{H}$ representing $\mathbf{Aut}(K^n)$ satisfies $`|\mathrm{Hom}_{\mathrm{Alg}_K}(\mathcal{H}, K)| = |\mathrm{Aut}_K(K^n)| = n! > n`$ for all $n \ge 3$ (proved constructively via $n+1$ explicit pairwise distinct coordinate permutations and the pigeonhole principle). Thus no tight universal $p$-algebra of $K^n$ is isomorphic as a $K$-algebra to $\mathcal{H}$. (The dimension-two coincidence arose solely because $2! = 2$.)

- **Part 2 ($\Leftarrow$) is false in dimension $3$ (and all $n \ge 3$) over every field $K$:**  
  The $3$-dimensional perfect evolution algebra $`E_3 = \langle e_0, e_1, e_2 \mid e_0^2 = e_0,\ e_1^2 = e_0 + e_1,\ e_2^2 = e_0 + e_2 \rangle`$ has a nontrivial automorphism swapping $`e_1 \leftrightarrow e_2`$, yet for **every** commutative associative $K$-algebra with involution $(X, *)$ (unital or non-unital) and **every** involution product $`p(a,b) = \lambda_0 ab + \lambda_1 a b^* + \lambda_2 a^* b + \lambda_3 a^* b^*`$, every representation $`\sigma : E_3 \to X`$ satisfies $`\sigma(e_0) = 0`$ and is therefore not faithful.

- **Part 2 ($\Rightarrow$) is also false:**
  - Over **every** field $K$ in dimension $1$: $A = K^1$ is perfect with $`\mathrm{Aut}_K(K^1) = \{1\}`$, yet has the faithful representation $\mathrm{id} : K^1 \to (K^1, \mathrm{id})$ for $p(a,b) = a b^*$.
  - Over $\mathbb{Q}$ in dimension $2$ (non-associative and perfect): $`A_{2,2} = \langle e_0, e_1 \mid e_0^2 = e_1,\ e_1^2 = 2 e_0 \rangle`$ is non-associative and perfect with $`\mathrm{Aut}_{\mathbb{Q}}(A_{2,2}) = \{1\}`$ (proved via strict monotonicity of $x \mapsto x^3$ and infinite descent for $2a^3 = b^3$), yet has an explicit faithful associative commutative representation into the $6$-dimensional involution algebra $\mathbb{Q}[u]/(u^3-2) \times \mathbb{Q}[v]/(v^3-4)$ for $p(a,b) = a^* b^*$.

## Files

- `EvolutionHopfQ38.lean` — Standalone pure Lean 4 formalization (`leanprover/lean4:v4.36.0`, `Init`-only, zero external imports, zero custom axioms, 3,100 lines).
- `lean-toolchain` — Specifies `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Independent stdlib-only Python verification script.
- `REPORT.md` — Detailed technical report of theorems, proofs, and axiom audit.

## Verification

```bash
lean EvolutionHopfQ38.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542737](https://doi.org/10.5281/zenodo.25542737)
- **Concept DOI (all versions):** [10.5281/zenodo.25542736](https://doi.org/10.5281/zenodo.25542736)
- **Zenodo Record:** https://zenodo.org/record/25542737
