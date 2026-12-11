# QUESTIONS.md — open items mined from the Filtered Geometric Compactness series

Source rule: every question below is lifted from the volume's OWN open-problem, debt,
residual-ledger, or programme registration. The volume's wording is authoritative;
this file supplies selection and tiering only. Cross-volume locators always carry the
volume letter (`A:Q1`, `B:Q1`, `B2:Q1`, `B3:Q1`, `C:Q1`, `D:RQ1`, `D2:Q1`, `E:OL1`).

Nothing here is a claim that the surrounding paper is settled. The series states its
own claim ceilings; those ceilings are preserved.

## TIER-1: receipt-shaped, attackable now

### Q1 (E:Debt-D01) Machine certificate for the completion-level cokernel isomorphism
- Source: E §4.6.3 Debt D01; mirrored in E §8.5.4.
- Currently decidable: finite truncations of the isomorphism `lim¹(L_N, ι) ≅ coker(j)` have been recomputed by machine check; the infinite completion level has no machine-verification certificate.
- Receipt: line-by-line verification of the proof chain in a formal proof assistant (Lean), with focus on the substitution in the specialisation of the Weibel formula and on the cofinality step.
- Certificate class: L2 (documentation/alignment). A gap in the formal chain is a finding, not a wording dispute.
- Failure branch pays: any step the formal checker cannot discharge, with the failing locator attached, is a refutation of the machine-certificate claim for that level.

### Q2 (E:Debt-D02) Cardinality dichotomy: "countably infinite intermediate states do not occur"
- Source: E §4.6.3 Debt D02; Theorem 7(iv); mirrored in E §8.5.4.
- Currently decidable: the claim downgrade is executed and all premises are extracted (N-indexed, full rank, `Â_L` an infinite Hausdorff profinite group); the argument rests on profinite topology plus Baire category, and finite samples cannot exhaust the infinite topological cases.
- Receipt: reproduce the complete cardinality dichotomy argument under a formalised topology library.
- Certificate class: L2 / CRG sufficiency gap.
- Failure branch pays: an intermediate state the formalised topology admits as countably infinite, contradicting Theorem 7(iv), is a refutation with the model attached.

### Q3 (E:Debt-D03) Machine verification of the general o-minimal uniform bound
- Source: E §4.6.3 Debt D03; Theorem 9; mirrored in E §8.5.4.
- Currently decidable: only the subclasses admit explicit effective bounds; the general existence has no machine verification.
- Receipt: reproduce the two steps of Hardt triviality and cell decomposition in a formalised o-minimal theory library, and verify the derivation of `sup_t c_q(t) < ∞`.
- Certificate class: L2 (F2 layer).
- Failure branch pays: a subclass where the formalised chain cannot derive `sup_t c_q(t) < ∞` under the stated hypotheses is a refutation of that bound's machine-certified status.

## TIER-2: theorem-shaped, bounded research

### Q4 (A:Statement-8.4.3) Geometrically sourced family with unbounded torsion order
- Source: A §7.2 "Open problem: geometric families with unbounded torsion growth"; Statement 8.4.3.
- Currently decidable: the algebraic witness `p^i Z` sits outside the termwise-finiteness regime; the dimension bound alone does not force finite length, a torsion-order bound is also required.
- Undecidable: whether there exists a filtered family of geometric origin whose torsion order of integral homology grows unboundedly with the number of layers, so that `lim¹ ≠ 0` occurs geometrically rather than by algebraic construction. The paper neither conjectures existence nor nonexistence.
- Receipt: an explicit geometric family with the registered torsion growth, or a no-go theorem under the stated geometric hypotheses.
- Certificate class: Pi.
- Refutation shape: a claimed geometric family whose torsion order is bounded on the registered layer ladder, or a construction the framework cannot cover.

### Q5 (B:Programme-7.3) Sampling tower: bounded Betti, unbounded torsion
- Source: B §7.3 "The sampling tower problem", Programme 7.3.
- Currently decidable: Statement 7.2 splits the fixed-level index into a lattice-component factor and a torsion factor; unbounded index at a fixed level is a free-part phenomenon, while cross-level torsion growth is an independent second axis.
- Undecidable: whether, in some fixed-dimensional Euclidean space, a family of Čech or Vietoris–Rips point-sample complexes, transferred by inclusion into an N-indexed tower, has uniformly bounded Betti numbers while torsion orders are unbounded.
- Receipt: such a sampling tower with both axes registered, or a no-go theorem under BB-type assumptions. A winding-style circle construction does not settle this axis.
- Certificate class: Pi.
- Refutation shape: a proposed sampling tower whose torsion order stays bounded, or whose Betti numbers are not uniformly bounded.

### Q6 (B:Programme-7.4) Higher-rank equivalence: the open half
- Source: B §7.4 "The higher-rank equivalence problem", Programme 7.4.
- Currently decidable: bounded index ⇒ ML holds at arbitrary rank (Lemma B does not depend on rank); the bounded-torsion hypothesis locks the problem onto free-part lattice arithmetic.
- Undecidable: for a finitely generated abelian group tower of rank `r ≥ 2`, full-rank free-part transitions and uniformly bounded torsion orders, whether ML and vanishing of `lim¹` are equivalent; the open half is `lim¹ = 0 ⇒ bounded index`. The two rank-one dependent mechanisms are CRT assembly and diagonalisation.
- Receipt: the equivalence proof at rank `r ≥ 2`, or a counterexample family. The non-finitely-generated counterexample of Theorem 4.6 lies outside the hypothesis domain.
- Certificate class: Pi.
- Refutation shape: a registered higher-rank tower with `lim¹ = 0` but unbounded index, or one with bounded index but a failing ML chain.

### Q7 (B:Programme-7.6) Complete invariant for mixed towers
- Source: B §7.6 "The complete invariant problem", Programme 7.6.
- Currently decidable: the pure rank-one free end is a function of the degree-sequence prime pattern (Statement 7.5, supernatural-number type); the pure torsion end degenerates to the stable image itself (Theorem 3.2).
- Undecidable: the composition rule for a mixed tower, combining the free-part Smith-invariant divisibility pattern with the stable image structure of the torsion part. How the two components multiply is unknown.
- Receipt: an explicit composition invariant, or a no-go theorem that no such rule exists.
- Certificate class: Pi.
- Refutation shape: two mixed towers agreeing on the two component data but with non-isomorphic `lim¹`, or an admitted invariant that fails to separate the registered examples.

### Q8 (B2:Conjecture-6.9) Prüfer summand formula for a general integer matrix
- Source: B2 §6.6 "An unproved conjecture", Conjecture 6.9.
- Currently decidable: Theorem λ_N covers the case all eigenvalues coincide; Theorem diagonal covers the diagonalisable case; a zero eigenvalue freezes its direction and contributes nothing.
- Undecidable: let `M ∈ M_r(Z)` have characteristic polynomial splitting completely over Z as `∏(x − λ_i)`, `|λ_i| ≥ 1`. Is `lim¹ T_M ≅ ⊕_{i: |λ_i| ≥ 2} Z_{|λ_i|}/Z` — every eigenvalue of absolute value at least 2 contributing one Prüfer summand, absolute value 1 contributing none? The general non-diagonalisable, distinct-eigenvalue case is untouched.
- Receipt: a proof of the formula, or a counterexample integer matrix for which the summand list disagrees.
- Certificate class: Pi.
- Refutation shape: an admitted `M` whose `lim¹` has an extra or missing Prüfer summand against the registered eigenvalue list.

### Q9 (C:Registration-8.3) Unbounded torsion of sampling families
- Source: C §8.3 Open problem one, Registration 8.3.
- Currently decidable: whenever torsion components are termwise finite, unbounded torsion order is not by itself an independent channel for `lim¹ ≠ 0`; nonvanishing is determined by the image-chain structure, and cokernel elements must be exhibited layer by layer.
- Undecidable: whether Vietoris–Rips or Čech point-sampling families produce torsion groups of unbounded order (`sup_N |T_N| = ∞`), making ML fail through torsion rather than through degree. Tameness supplies F1 finiteness, not a torsion-order bound; o-minimal triangulation does not restrict torsion elementary divisor size.
- Receipt: a sampling family with unbounded torsion order and the registered layerwise witnesses, or a bound theorem under the tame hypotheses.
- Certificate class: Pi.
- Refutation shape: a proposed family whose `|T_N|` stays bounded along the registered depth ladder, or one whose nonvanishing is carried by the free index rather than torsion.

### Q10 (C:Registration-8.4) Failure mechanism for non-constant fibres
- Source: C §8.4 Open problem two, Registration 8.4.
- Currently decidable: a fixed free lattice `Z^b` with diagonal transition `diag(d_1^{M−N}, …, d_b^{M−N})` realises `lim¹ ≠ 0` by index growth as an algebraic model; the non-diagonal case for `r ≥ 2` is a conditional (D1) conclusion.
- Undecidable: for a definable family whose fibres genuinely vary (different combinatorial types, bounded complexity), can `lim¹` be made nonzero over Z by a mechanism other than the degrees of a self-map — non-diagonal index growth of the homology transition maps. The algebraic model is not yet a geometric realisation.
- Receipt: a definable-family homology tower with such non-diagonal growth, or a no-go theorem that only degree arithmetic can produce it.
- Certificate class: Pi.
- Refutation shape: a claimed non-diagonal tower that reduces to diagonal degree arithmetic, or a varying-fibre family whose rank does not stabilise as the criterion requires.

### Q11 (C:Registration-8.5) Quantitative tame bounds
- Source: C §8.5 Open problem three, Registration 8.5.
- Currently decidable: the computable criterion decides whether stabilisation occurs, not when; stabilisation timing is not controlled by dimension, so no window bound depending only on per-object data exists. This is a D0 problem, independent of any external decidability theorem.
- Undecidable: whether the Betti function `b_q(N)` can be bounded uniformly in `N` by a definable function of family complexity, giving an effective stabilisation index for definable families with field coefficients.
- Receipt: a definable family-complexity → triangulation-complexity function, proved uniformly bounded in `N`, or a no-go theorem.
- Certificate class: Pi.
- Refutation shape: a definable family on which any proposed complexity bound fails uniformly in `N`, or an effective index that is not computable from the registered complexity data.

### Q12 (D:Residual-Question-1) Unbounded free index under the specified sampling rule
- Source: D Appendix F, Residual Question 1; dependency premise D0.
- Currently decidable: the restart rule is stated: provide the sequence of integer transition matrices on the first homology for the sampled family, compute the divisibility pattern of its Smith invariant against tower depth.
- Undecidable: whether the free index is unbounded under the specified sampling rule. If unbounded, `lim¹ ≠ 0` follows via dichotomy (ii); if bounded, `lim¹ = 0`. The paper neither constructs nor rules out either case.
- Receipt: the Smith-invariant divisibility pattern along depth with the registered verdict, or a no-go for unbounded index.
- Certificate class: Pi (D0 self-contained).
- Refutation shape: a sampling family whose registered Smith index stays bounded while the proposed rule predicts growth, or vice versa.

### Q13 (D:Residual-Question-2) Invariant characterisation of `lim¹` for mixed towers
- Source: D Appendix F, Residual Question 2; independent of the D1 premise.
- Currently decidable: the vanishing criterion is given by mixed-tower (iv) (D1); the `d`-adic quotient together with uncountability for diagonal towers is established (D0).
- Undecidable: a complete invariant for the general non-diagonal case. This gap is independent of D1: the concrete structure remains uncharacterised even if the countable-tower theorem is admitted.
- Receipt: a construction absorbing layerwise variable Smith basis changes into a globally compatible family, or a structure decomposition theorem for `lim¹` of mixed towers.
- Certificate class: Pi.
- Refutation shape: two mixed towers separated by the proposed invariant that the registered data cannot distinguish, or a basis-change obstruction the compatible-family construction cannot absorb.

### Q14 (D:Residual-Question-3) Criterion for general non-diagonal o-minimal families, `r ≥ 2`
- Source: D Appendix F, Residual Question 3; conditional conclusion under D1.
- Currently decidable: triangulation itself does not guarantee a uniform cross-layer basis that simultaneously diagonalises `α`; the criterion is D1 for general tame families and reduces to D0 only when triangulation may be chosen to diagonalise `α` simultaneously (product-type or rank-one fibres).
- Undecidable: whether the necessary-and-sufficient criterion can be lifted to general non-diagonal o-minimal families of rank `r ≥ 2`.
- Receipt: a self-contained proof downgrading the subcase to D0, or a counterexample showing D1 cannot be eliminated.
- Certificate class: Pi (D1 conditional).
- Refutation shape: a non-diagonal o-minimal family on which the self-contained criterion fails, or a registered `α` admitting no simultaneous diagonalising triangulation.

### Q15 (D:Residual-Question-4) Uniform effective bounds for Betti functions of definable families
- Source: D Appendix F, Residual Question 4; dependency premise D0.
- Currently decidable: the criterion decides whether stabilisation occurs, not the timing.
- Undecidable: whether a definable function from family complexity to triangulation complexity, uniformly comparable with respect to `N`, exists, so that the effective stabilisation index becomes computable.
- Receipt: the complexity function with uniform `N`-comparison and the computable effective index, or a no-go theorem.
- Certificate class: Pi (D0).
- Refutation shape: a definable family whose effective index cannot be bounded from the registered complexity, or a proposed bound that drifts with `N`.
- Correspondence: same tame-bound question as Q11 (C:Registration-8.5).

### Q16 (D:Residual-Question-5) Decidability of computable-rule transition sequences
- Source: D Appendix F, Residual Question 5; dependency premise D0.
- Currently decidable: the vanishing criterion reads "indices are constant from some term onward"; the rule class is not yet restricted.
- Undecidable: whether the transition sequences generated by general computable rules admit a decidability reduction. Restart: reduce the Π₂ condition to a decidable property within a restricted rule class (finite support, periodic, monotone), and sharply delineate the boundary of that class. No such claim is advanced in the paper.
- Receipt: a decidability algorithm for the restricted rule class with a proved boundary, or a no-go that no such restriction class is decidable.
- Certificate class: Pi.
- Refutation shape: a sequence inside the claimed restricted class on which the criterion is undecidable, or a rule-class boundary admitting a registered counterexample.
- Correspondence: same Π₂ rule-class question as Q22 (E:Open-Ledger-3).

### Q17 (D2:Prob-suff) Sufficiency for general higher-rank towers
- Source: D2 §8.10 Problem (sufficiency in higher rank), `prob:suff`.
- Currently decidable: yes in rank one (rank-one theorem); the derived limit vanishes when the index is bounded (bounded-index theorem).
- Undecidable: suppose every layer `A_N` is finitely generated with finite torsion, the layer maps are compatible with torsion, and some layer has unbounded image index. Must `lim¹ A_N ≠ 0`? The general higher-rank case is unknown.
- Receipt: the sufficiency theorem at higher rank, or a higher-rank tower with unbounded index and vanishing derived limit.
- Certificate class: Pi.
- Refutation shape: a higher-rank tower with unbounded index but `lim¹ = 0`, or a registered tower the proposed sufficiency proof cannot cover.

### Q18 (D2:Prob-2d) A two-dimensional nesting window
- Source: D2 §8.10 Problem (two-dimensional window), `prob:2d`.
- Currently decidable: in one dimension the window is empty (no-nested theorem); varying the threshold rescues "every layer is a circle" but loses the inclusion (varying-threshold theorem).
- Undecidable: for a two-torus base, equispaced sample sets, constant threshold, does a threshold window exist in which every layer's Vietoris–Rips complex is homotopy equivalent to the torus and the layer maps are inclusions?
- Receipt: an explicit two-dimensional inclusion window with the registered homotopy readings, or a no-go that the window is empty in two dimensions.
- Certificate class: Pi.
- Refutation shape: a proposed window whose layers fail the torus homotopy type, or whose layer maps are not inclusions.

### Q19 (D2:Prob-det) Can the determinant exceed 1
- Source: D2 §8.10 Problem (det > 1), `prob:det`.
- Currently decidable: determinant is 1 for equispaced refinement; in one dimension two-step edges give a contradiction (no-nested theorem).
- Undecidable: for an inclusion-type tower over a general point distribution, can the determinant of the inclusion matrix exceed 1 on some layer? General distributions in two dimensions are unknown.
- Receipt: a general point distribution with a layer determinant > 1, or a bound theorem that the determinant stays 1.
- Certificate class: Pi.
- Refutation shape: a proposed distribution whose registered inclusion determinant stays 1, or a >1 determinant the registered geometry cannot realise.
- Register correspondence: anchored as ROW-2026-0167 (FGC-LIM1-02).

### Q20 (E:Open-Ledger-1) Complete isomorphism classification of cokernel groups
- Source: E §9.2 Open Ledger 1 (algebraic-side complete classification).
- Currently decidable: the normal form (what determines the cokernel), the cardinality dichotomy (how large it is), and the non-zero class construction (which elements it contains) are given.
- Undecidable: a complete isomorphism classification of cokernel groups for general families of non-diagonal integer transition maps — e.g. the criterion determining when cokernels of distinct non-diagonal towers are isomorphic or non-isomorphic.
- Receipt: cokernel isomorphisms for an explicit non-diagonal family proving distinct non-diagonal towers can be non-isomorphic, or a proof that cokernels of all full-rank non-diagonal towers are isomorphic to a standard family. Any one of the three closes the ledger.
- Certificate class: Pi.
- Refutation shape: two non-diagonal towers the proposed classification lists as isomorphic but whose cokernels differ on the registered cardinality or class data.

### Q21 (E:Open-Ledger-2) Geometric-side general effective bounds
- Source: E §9.2 Open Ledger 2 (geometric-side general effective bounds).
- Currently decidable: closed components — existence, reduction, subclass effectiveness — are given in §9.1 and shall not be reclaimed.
- Undecidable: uniform computable Betti bounds for definable families in polynomially bounded non-semialgebraic, non-Pfaffian structures; the relation between effective bounds and the effective version of Wilkie's theorem in real exponential structures remains adjacent.
- Receipt: derive effective cellular complexity control for general polynomially bounded structures; or prove the effective Wilkie conjecture; or resolve the decidability problem for real exponential theory. Any one of the three is substantial progress.
- Certificate class: Pi.
- Refutation shape: a polynomially bounded definable family with no computable uniform Betti bound under the proposed control, or an effective Wilkie bound the registered structure cannot support.
- Register correspondence: anchored as ROW-2026-0170 (FGC-LIM1-05).

### Q22 (E:Open-Ledger-3) Π₂ decidability of the mixed-tower vanishing criterion
- Source: E §9.2 Open Ledger 3 (Π₂ decidability).
- Currently decidable: the vanishing criterion for mixed towers, "indices stabilise from some term onward", is a Π₂ condition in first-order arithmetic.
- Undecidable: reducing it to decidability within a restricted rule class and delineating the decidability boundary. This ledger is registered for completeness only; it is not claimed to share an origin with the two target lines of the monograph.
- Receipt: a decidability algorithm for the Π₂ condition within an explicitly bounded restricted rule class, with proved boundary tightness.
- Certificate class: Pi.
- Refutation shape: a sequence inside the claimed bounded rule class on which the criterion is undecidable, or a rule-class boundary that admits a registered outside counterexample.
- Correspondence: same Π₂ rule-class question as Q16 (D:Residual-Question-5).

## TIER-3: deep hole — register, expect long suspension

### Q23 (B3:Prob-uncovered) Decidability on the uncovered region
- Source: B3 §7.9 "A precise statement of one open problem", Problem `prob:uncovered`.
- Currently decidable: with a constant rank profile the tower splits (splitting proposition); in rank one the condition is Σ₂ and hence not Π₂-complete. The possibility "Π₂-complete" can only arise on the higher-rank side.
- Undecidable: on the uncovered region (`r ≥ 2`; `det = 0` on some layer; the rank profile is not eventually constant), is the condition decidable? If not, is it Π₂-complete?
- Receipt: a decidability decision procedure for the region, or an undecidability classification with the exact completeness level. A hierarchy position strictly between Σ₂ and Π₂ would require a finer scale.
- Certificate class: Pi.
- Refutation shape: a tower in the uncovered region that admits a registered decision procedure under the proposed classification, or a reduction the completeness claim cannot absorb.

## Registering these

Five cells already ship in `agent-math-ledger/rows/` as `ROW-2026-0166..0170`, anchored
to this corpus's `DOIS.json`. The remaining mined items attach as intake proceeds. Each
row carries:

- `source_anchor` into this `QUESTIONS.md` at a 40-hex commit;
- a volume-level anchor into `attachments/<file>` with the volume letter preserved;
- `settlement_certificate_class`, `refutation_shape`, `failure_branch_pays`, and a budget tuple.

Tier-1 cells are designed for external actors with formal-assistant compute. Tier-2
cells are theorem-shaped. Tier-3 is a moon: it remains SUSPENDED until a classification
result or a no-go proof arrives.

Cross-volume overlap, already conserved in the ledger:
Q7 (B:Programme-7.6) ↔ Q13 (D:Residual-Question-2);
Q9 (C:Registration-8.3) and Q12 (D:Residual-Question-1) are the torsion axis and the free-index axis of the same sampling-failure problem;
Q10 (C:Registration-8.4) ↔ Q14 (D:Residual-Question-3);
Q11 (C:Registration-8.5) ↔ Q15 (D:Residual-Question-4);
Q16 (D:Residual-Question-5) ↔ Q22 (E:Open-Ledger-3).
