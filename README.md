# Complete Resolution of Problem 2.9 (V. Makaridina) from *The Lyapin's Notebook*

[![Verify Lean 4](https://github.com/sntntHb/lyapin-problem-2-9-ordered-semigroups-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/lyapin-problem-2-9-ordered-semigroups-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311571.svg)](https://doi.org/10.5281/zenodo.25311571)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![Unsolved Science PR](https://img.shields.io/badge/unsolved--science-PR%20%234971-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4971)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Problem Statement

From **Section 2** (*Varieties: structure problems and finiteness conditions*) of *The Lyapin's notebook: a collection of unsolved problems in Semigroup Theory* (edited by S. Bershadsky, S. Kublanovsky, G. Mashevitzky, `arXiv:2604.04763`, April 2026):

> **Problem 2.9 (V. Makaridina).** *Describe all varieties of ordered semigroups in which every semigroup has only the trivial order.*

Here an *ordered semigroup* is a semigroup $(S, \cdot)$ equipped with a partial order $\le$ compatible with multiplication ($a \le b \implies ca \le cb$ and $ac \le bc$), and a *variety of ordered semigroups* is a class $`\mathrm{Mod}_{\mathrm{ord}}(\Sigma)`$ defined by a system $\Sigma$ of semigroup identities $u = v$ and identical inequalities (identical relations of precedence) $u \le v$.

## Main Result

**Theorem (`MakaridinaProblem29.makaridina_problem_2_9_complete`).**
Let $\Sigma$ be any system of semigroup identities and identical inequalities defining a variety $`\mathrm{Mod}_{\mathrm{ord}}(\Sigma)`$ of ordered semigroups. The following four conditions are equivalent:

1. **Trivial-order property (at `Type`):** Every ordered semigroup $`(S, \cdot, \le) \in \mathrm{Mod}_{\mathrm{ord}}(\Sigma)`$ has only the trivial order ($\forall a, b \in S,\; a \le b \implies a = b$).
2. **Universe-polymorphic trivial-order property:** Every ordered semigroup $`(S, \cdot, \le) \in \mathrm{Mod}_{\mathrm{ord}}(\Sigma)`$ at every universe level `Type u` has only the trivial order.
3. **Bounded-exponent Burnside variety (and pure-identity collapse):** There exists an integer $d \ge 1$ such that every ordered semigroup in $`\mathrm{Mod}_{\mathrm{ord}}(\Sigma)`$ satisfies the semigroup identities
   $$x^{d+1} = x \qquad \text{and} \qquad x^d = y^d,$$
   and moreover $`\mathrm{Mod}_{\mathrm{ord}}(\Sigma) = \mathrm{Mod}_{\mathrm{ord}}(\Sigma^{=})`$, where $\Sigma^{=}$ is the pure identity system obtained by replacing each identical inequality $u \le v$ in $\Sigma$ with the identity $u = v$.
4. **Periodic group structure:** There exists an integer $d \ge 1$ such that every nonempty ordered semigroup $`(S, \cdot, \le) \in \mathrm{Mod}_{\mathrm{ord}}(\Sigma)`$ is a periodic group of uniform exponent dividing $d$, equipped with the trivial order.

In short, the varieties of ordered semigroups in which every member has only the trivial order are **precisely the varieties of periodic groups of bounded exponent** (subvarieties of the Burnside varieties $`\mathbf{B}_d = [x^{d+1} = x,\; x^d = y^d]`$ for $d \ge 1$, equipped with the trivial order).

### Additional Verified Theorems

- **Forbidden-Semigroup Characterization for Pure Identity Varieties (`pure_identity_forbidden_four`):** A pure identity variety $`\mathrm{Mod}_{\mathrm{ord}}(\Sigma^{=})`$ has the trivial-order property if and only if it omits the four 2-element ordered semigroups $`N_2`$ (null), $`Y_2`$ (semilattice), $`L_2`$ (left-zero), and $`R_2`$ (right-zero).
- **Burnside Family (`burnside_variety_has_trivial_order`):** Every Burnside variety $`\mathbf{B}_d`$ ($d \ge 1$) has the trivial-order property.
- **Sharpness (`sharp_omits_four_but_has_nontrivial_order`):** For general inequality systems $\Sigma$, omitting $`\{N_2, Y_2, L_2, R_2\}`$ with the standard orientation (`false < true`) is strictly weaker than the trivial-order property: the explicit system $`\Sigma_{\mathrm{sharp}} = \{x \le x^2,\; x \le yx,\; x \le xy\}`$ omits all four of $`N_2, Y_2, L_2, R_2`$ yet contains the dual-ordered null semigroup $`N_2^{\mathrm{op}}`$ (`true < false`), which carries a nontrivial compatible partial order.

## Files

- `MakaridinaProblem29.lean` — Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization of the complete characterization, corollaries, and sharpness witness.
- `lean-toolchain` — Pinned toolchain `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Portable stdlib-only verification script (exhaustive finite-semigroup check for orders 2 and 3, sharpness check, static audit, and Lean 4 kernel + axiom audit).
- `REPORT.md` — Full mathematical proof, literature audit through December 2026, and formalization audit.

## Reproduction

```bash
python verify_all.py
```
