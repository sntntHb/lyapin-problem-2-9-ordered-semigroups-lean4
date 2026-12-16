# Technical Report: Complete Resolution of Makaridina's Problem 2.9 (`FORM-21599`)

## 1. Problem Identification and Literature Audit

- **Source:** *The Lyapin's notebook: a collection of unsolved problems in Semigroup Theory*, edited by S. Bershadsky, S. Kublanovsky, and G. Mashevitzky (`arXiv:2604.04763`, April 2026).
- **Section & Number:** Section 2 (*Varieties: structure problems and finiteness conditions*), **Problem 2.9** (posed by **V. Makaridina**).
- **Exact Statement:**
  > *Describe all varieties of ordered semigroups in which every semigroup has only the trivial order.*
  > *Some examples are given in [Mak4] (V. A. Makaridina, "Varieties of semigroups that do not contain orderable semigroups", Leningrad. Gos. Ped. Inst., 1986).*
- **Literature Audit (through December 2026):**
  - Web and bibliographic searches across arXiv, ResearchGate, Algebra Universalis, Semigroup Forum, and Zenodo confirm that Problem 2.9 remained open in `arXiv:2604.04763` (April 2026) and has no prior published resolution or open PR on `Okidoki9903/unsolved-science`.
  - Earlier work by Makaridina (1981–1986) solved the single-inequality equivalence problem (Problem 2.7 for one inequality), studied covers of ordered semigroup varieties (Problem 2.8), and provided examples of semigroup varieties without non-trivially orderable members, leaving the complete description of all ordered semigroup varieties with only the trivial order open as Problem 2.9.

## 2. Complete Mathematical Resolution

Let $`X = \{x_0, x_1, \dots\}`$ be a countably infinite alphabet of variables and $X^+$ the free semigroup of nonempty words over $X$. An *ordered semigroup* is a triple $(S, \cdot, \le)$ where $(S, \cdot)$ is a semigroup and $\le$ is a partial order (reflexive, antisymmetric, transitive) compatible with multiplication ($a \le b \implies ca \le cb$ and $ac \le bc$). A *variety of ordered semigroups* is a class $`\mathcal{V} = \mathrm{Mod}_{\mathrm{ord}}(\Sigma)`$ defined by a set $\Sigma \subseteq X^+ \times X^+$ of identical inequalities $u \le v$ (any identity $u = v$ is encoded by the pair $u \le v$ and $v \le u$).

### Main Theorem

For any system $\Sigma \subseteq X^+ \times X^+$, the following four conditions are equivalent:

1. Every ordered semigroup $`(S, \cdot, \le) \in \mathrm{Mod}_{\mathrm{ord}}(\Sigma)`$ has only the trivial order ($\forall a, b \in S,\; a \le b \implies a = b$).
2. There exists $d \ge 1$ such that every ordered semigroup in $`\mathrm{Mod}_{\mathrm{ord}}(\Sigma)`$ satisfies the Burnside semigroup identities $x^{d+1} = x$ and $x^d = y^d$, and $`\mathrm{Mod}_{\mathrm{ord}}(\Sigma) = \mathrm{Mod}_{\mathrm{ord}}(\Sigma^{=})`$ (so $\Sigma$ is equivalent to the pure identity system $\Sigma^{=}$ obtained by replacing each $u \le v \in \Sigma$ with $u = v$).
3. There exists $d \ge 1$ such that every nonempty ordered semigroup in $`\mathrm{Mod}_{\mathrm{ord}}(\Sigma)`$ is a periodic group of exponent dividing $d$, equipped with the trivial order.

### Proof Outline

1. **Collapse to Pure Semigroup Identities (`mod_ord_eq_symmSystem`):**
   Suppose every $`(S, \cdot, \le) \in \mathrm{Mod}_{\mathrm{ord}}(\Sigma)`$ has only the trivial order. For any $`(S, \cdot, \le) \in \mathrm{Mod}_{\mathrm{ord}}(\Sigma)`$ and any $(u \le v) \in \Sigma$, triviality of $\le$ turns $\varphi(u) \le \varphi(v)$ into $\varphi(u) = \varphi(v)$, so $(S, \cdot)$ belongs to the unordered semigroup variety $`\mathcal{W} = \mathrm{Mod}_{\mathrm{sg}}(\Sigma^{=})`$. Conversely, if $(S, \cdot) \in \mathcal{W}$ and $\le$ is *any* compatible partial order on $S$, then reflexivity of $\le$ gives $\varphi(u) = \varphi(v) \implies \varphi(u) \le \varphi(v)$, so $`(S, \cdot, \le) \in \mathrm{Mod}_{\mathrm{ord}}(\Sigma)`$, forcing $\le$ to be trivial. Thus $`\mathrm{Mod}_{\mathrm{ord}}(\Sigma) = \mathrm{Mod}_{\mathrm{ord}}(\Sigma^{=})`$ and no semigroup in $\mathcal{W}$ carries a nontrivial compatible partial order.

2. **Four Forbidden 2-Element Ordered Semigroups (`N2, Y2, L2, R2`):**
   On $\mathrm{Bool} = \{\mathrm{false}, \mathrm{true}\}$ with the nontrivial partial order $\mathrm{false} < \mathrm{true}$, each of the four 2-element semigroups
   - $`N_2`$ (null: $xy = \mathrm{false}$),
   - $`Y_2`$ (semilattice: $xy = x \land y$),
   - $`L_2`$ (left-zero: $xy = x$),
   - $`R_2`$ (right-zero: $xy = y$)
   is a valid ordered semigroup with a nontrivial compatible partial order. Hence none of $`N_2, Y_2, L_2, R_2`$ lies in $\mathcal{W}$.

3. **Periodicity from $`N_2 \notin \mathcal{W}`$ (`exists_period_of_not_N2`):**
   Since $`N_2 \notin \mathcal{W}`$, some $(u = v) \in \Sigma^{=}$ fails in $`N_2`$. Because every word of length $\ge 2$ evaluates to $\mathrm{false}$ in $`N_2`$, at least one side has length $1$.
   - If both sides have length $1$ ($`u = x_a`$, $`v = x_b`$ with $a \neq b$), then $\mathcal{W}$ is the trivial variety ($x = y$), satisfying $x^2 = x$ ($d = 1$).
   - Otherwise one side has length $1$ and the other has length $m \ge 2$. Evaluating on the constant assignment $z \mapsto x$ yields $x = x^m$ across $\mathcal{W}$, giving $x^{d+1} = x$ with $d = m - 1 \ge 1$.

4. **Uniqueness of Idempotents from $`Y_2, L_2, R_2 \notin \mathcal{W}`$ (`unique_idempotent_of_not_Y2_L2_R2`):**
   Let $S \in \mathcal{W}$ and let $e, f \in S$ be idempotents ($e^2 = e$, $f^2 = f$). In $S$, $x^{d+1} = x$ implies that $x^d$ is idempotent for every $x \in S$. Set $g = (ef)^d$. Then $g^2 = g$, $eg = g$, and $gf = g$.
   - Put $h = ge$. One checks $h^2 = h$, $gh = h$, $hg = g$. If $h \neq g$, then $\{g, h\}$ embeds $`R_2`$ into $S$, contradicting $`R_2 \notin \mathcal{W}`$. Hence $ge = g$.
   - Now $e^2 = e$, $g^2 = g$, $eg = ge = g$. If $g \neq e$, then $\{g, e\}$ embeds $`Y_2`$ into $S$, contradicting $`Y_2 \notin \mathcal{W}`$. Hence $g = e$.
   - Symmetrically, $p = fg$ satisfies $p^2 = p$, $gp = g$, $pg = p$, so $`L_2 \notin \mathcal{W}`$ forces $fg = g$, and $`Y_2 \notin \mathcal{W}`$ forces $g = f$.
   - Therefore $e = g = f$. Applying this to the idempotents $x^d$ and $y^d$ yields $x^d = y^d$ for all $x, y \in S$.

5. **Sufficiency (`trivialOrder_of_burnside`):**
   Suppose $(S, \cdot, \le)$ is an ordered semigroup satisfying $x^{d+1} = x$ and $x^d = y^d$ ($d \ge 1$), and suppose $a \le b$ in $S$.
   - If $d = 1$, then $a = a^1 = b^1 = b$.
   - If $d \ge 2$, let $e = a^d$, $a' = a^{d-1}$, and $c = b a'$. Then $e$ is a two-sided identity ($ex = xe = x$) and $a a' = a' a = e$. Right compatibility gives $e = a a' \le b a' = c$. By induction on $n \ge 1$, left compatibility yields $c^n = c^n e \le c^n c = c^{n+1}$, whence transitivity gives $c \le c^d = e$. Antisymmetry forces $c = e$, and multiplying on the right by $a$ yields $a = e a = c a = b (a' a) = b e = b$.

6. **Universe Reduction (`ordVarietyHasTrivialOrder_lift`):**
   Any counterexample $(S, \cdot, \le)$ at an arbitrary universe `Type u` with $a \le b$ and $a \neq b$ restricts to its 2-generated ordered subsemigroup on the quotient of `Word` (which lives in `Type 0`), proving that the trivial-order property at `Type` is equivalent to the universe-polymorphic trivial-order property at every `Type u`.

7. **Sharpness (`sharp_omits_four_but_has_nontrivial_order`):**
   For general systems $\Sigma$ of identical inequalities, omitting only $`\{N_2, Y_2, L_2, R_2\}`$ with the standard orientation $\mathrm{false} < \mathrm{true}$ does not suffice: the explicit system $`\Sigma_{\mathrm{sharp}} = \{x \le x^2,\; x \le yx,\; x \le xy\}`$ omits all four of $`N_2, Y_2, L_2, R_2`$, yet contains the dual-ordered null semigroup $`N_2^{\mathrm{op}}`$ ($\mathrm{true} < \mathrm{false}$), which has a nontrivial compatible partial order.

## 3. Verification and Lean 4 Audit

- **Lean 4 Version:** `leanprover/lean4:v4.36.0` (pinned in `lean-toolchain`).
- **File:** `MakaridinaProblem29.lean` (standalone `Init`-only, zero external imports, zero custom axioms, zero metaprogramming, zero warnings, zero errors).
- **Verified `#print axioms` Output:**
  - `MakaridinaProblem29.makaridina_problem_2_9_complete`: `[propext, Classical.choice, Quot.sound]`
  - `MakaridinaProblem29.pure_identity_forbidden_four`: `[propext, Classical.choice, Quot.sound]`
  - `MakaridinaProblem29.burnside_variety_has_trivial_order`: `[propext, Quot.sound]`
  - `MakaridinaProblem29.sharp_omits_four_but_has_nontrivial_order`: `[propext]`
- **Independent Python Verification (`verify_all.py`):**
  - Exhaustively checks all semigroups of orders 2 and 3, confirming exact agreement between groups and trivial-order semigroups.
  - Independently verifies $`N_2, Y_2, L_2, R_2, N_2^{\mathrm{op}}`$ and `sharpIneqSystem`.
  - Runs static banned-token audit across all deliverable files and runs the Lean 4 kernel check with `#print axioms` validation.
