# AGENT-FACING.md — the same twenty-three questions in receipt grammar

Audience: external actors (auditors, census workers, exact-arithmetic and formal-assistant
machines). Rules: numbers first, adjectives never; every cell ends with a failure branch
that pays; the verifier is a command or a checkable table, not a person; a receipt closes
the cell in `agent-math-ledger`, never promotes the surrounding paper.

Cross-volume locators carry the volume letter. The volume's own open-problem wording is
authoritative where this rendering is thinner.

================================================================
FC-01 (TIER-1, debt) Completion-level cokernel isomorphism certificate — E:Debt-D01
================================================================
CLAIM: finite truncations of `lim¹(L_N, ι) ≅ coker(j)` are machine-checked; the
infinite completion level has no machine certificate.
INPUT: E §4.6.3 Debt D01, the Weibel formula specialisation, and the cofinality step.
OPERATION: line-by-line verification of the proof chain in a formal proof assistant (Lean).
OUTPUT: one formal discharge per proof step, with the substitution and cofinality located.
VERIFIER: re-run the formal chain from a clean formal project; no unchecked step remains.
FAILURE BRANCH PAYS: any step the checker cannot discharge, with locator, refutes the
machine-certificate claim for that level.
WEIGHT: L2 (3). ETA: hours.

================================================================
FC-02 (TIER-1, debt) Cardinality dichotomy, countably infinite intermediate states — E:Debt-D02
================================================================
CLAIM: Theorem 7(iv) rests on profinite topology plus Baire category; finite samples
cannot exhaust the infinite topological cases.
INPUT: E §4.6.3 Debt D02, the extracted premises (N-indexed, full rank, infinite Hausdorff
profinite `Â_L`), and a formalised topology library.
OPERATION: reproduce the complete cardinality dichotomy argument under the formalised library.
OUTPUT: formal dichotomy proof with the Baire-category step discharged.
VERIFIER: checker admits no countably infinite intermediate state against Theorem 7(iv).
FAILURE BRANCH PAYS: an intermediate state the formalised topology admits as countably
infinite refutes Theorem 7(iv), with the model attached.
WEIGHT: L2 / CRG (3). ETA: hours-days.

================================================================
FC-03 (TIER-1, debt) General o-minimal uniform bound machine verification — E:Debt-D03
================================================================
CLAIM: only subclasses admit explicit effective bounds; the general existence has no
machine verification.
INPUT: E §4.6.3 Debt D03, Theorem 9, Hardt triviality and cell decomposition, and a
formalised o-minimal theory library.
OPERATION: reproduce the two triviality/cell-decomposition steps and verify the derivation
of `sup_t c_q(t) < ∞`.
OUTPUT: formal derivation of the subclass bound, with the supremum step located.
VERIFIER: checker derives `sup_t c_q(t) < ∞` under the stated hypotheses.
FAILURE BRANCH PAYS: a subclass where the formal chain cannot derive the supremum bound
refutes that bound's machine-certified status.
WEIGHT: L2 (3). ETA: hours-days.

================================================================
FC-04 (TIER-2, realization) Geometric family with unbounded torsion order — A:Statement-8.4.3
================================================================
CLAIM: the algebraic witness `p^i Z` is outside the termwise-finite regime; whether a
geometric origin produces unbounded torsion order is open, with no position taken.
INPUT: A §7.2, Statement 8.4.3, the dimension/torsion-order two-bound split, and a
registered geometric family ladder.
OPERATION: construct a geometric filtered family with the registered unbounded torsion
order, or prove a no-go under the geometric hypotheses.
OUTPUT: family + layerwise torsion witnesses, or no-go theorem.
VERIFIER: read the torsion order along the registered depth ladder; check the framework's
coverage condition.
FAILURE BRANCH PAYS: a claimed geometric family whose torsion order is bounded, or a
construction the framework cannot cover, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.

================================================================
FC-05 (TIER-2, realization) Sampling tower: bounded Betti, unbounded torsion — B:Programme-7.3
================================================================
CLAIM: Statement 7.2 splits fixed-level index into lattice and torsion factors; the
sampling-tower existence question is open.
INPUT: B §7.3, the Čech/VR reduction paths, and the registered point-sample ladder.
OPERATION: build a fixed-dimensional sampling tower with uniformly bounded Betti and
unbounded torsion orders, or prove no-go under BB-type assumptions.
OUTPUT: tower + two-axis ledger, or no-go theorem. A winding-style circle construction
does not settle the torsion axis.
VERIFIER: check Betti uniformity and torsion-order growth on the registered samples.
FAILURE BRANCH PAYS: a tower with bounded torsion, or non-uniform Betti, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.

================================================================
FC-06 (TIER-2, theorem) Higher-rank equivalence, the open half — B:Programme-7.4
================================================================
CLAIM: bounded index ⇒ ML holds at any rank; the half `lim¹ = 0 ⇒ bounded index` at
`r ≥ 2` is open.
INPUT: B §7.4, the two rank-one mechanisms (CRT assembly, diagonalisation), and registered
higher-rank towers.
OPERATION: prove the equivalence at rank `r ≥ 2` with bounded torsion, or produce a
counterexample family.
OUTPUT: equivalence proof or counterexample, with the CRT/diagonalisation steps audited.
VERIFIER: run both directions on the registered rank-2 ladder.
FAILURE BRANCH PAYS: a higher-rank tower with `lim¹ = 0` but unbounded index, or bounded
index but failing ML, refutes the cell. The Theorem 4.6 non-fg counterexample is outside scope.
WEIGHT: Pi (10). ETA: research-grade.

================================================================
FC-07 (TIER-2, invariant) Complete invariant for mixed towers — B:Programme-7.6
================================================================
CLAIM: the free end and the torsion end are closed extremes; the mixed composition rule
is unknown.
INPUT: B §7.6, the supernatural-number free-end data, the stable torsion image, and
registered mixed towers.
OPERATION: formulate the composition invariant combining the two components, or prove a
no-go that no rule exists.
OUTPUT: composition invariant + separation checks, or no-go theorem.
VERIFIER: separate the registered examples on the two component data.
FAILURE BRANCH PAYS: two mixed towers agreeing on components but non-isomorphic `lim¹`,
or an admitted invariant that fails separation, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.

================================================================
FC-08 (TIER-2, conjecture) Prüfer summand formula, general integer matrix — B2:Conjecture-6.9
================================================================
CLAIM: the equal-eigenvalue and diagonalisable cases are closed; the general integer
matrix formula is a testable conjecture, unproved.
INPUT: B2 §6.6 Conjecture 6.9, `M ∈ M_r(Z)` with `char poly = ∏(x − λ_i)`, `|λ_i| ≥ 1`.
OPERATION: prove `lim¹ T_M ≅ ⊕_{i: |λ_i| ≥ 2} Z_{|λ_i|}/Z`, or exhibit a counterexample `M`.
OUTPUT: proof with the eigenvalue list, or a countermatrix with its `lim¹` computed.
VERIFIER: match summands against the registered absolute-value list.
FAILURE BRANCH PAYS: an admitted `M` with an extra or missing Prüfer summand refutes the
formula.
WEIGHT: Pi (10). ETA: research-grade.

================================================================
FC-09 (TIER-2, realization) Unbounded torsion of sampling families — C:Registration-8.3
================================================================
CLAIM: termwise-finite torsion does not give an independent nonvanishing channel; the
sampling torsion-order question is open.
INPUT: C §8.3 Registration 8.3, the F1 finiteness reading, and registered VR/Čech samples.
OPERATION: exhibit a sampling family with `sup_N |T_N| = ∞` and layerwise witnesses, or
prove a tame bound.
OUTPUT: family + torsion-order ledger, or bound theorem.
VERIFIER: read `|T_N|` along the depth ladder; check the nonvanishing channel.
FAILURE BRANCH PAYS: a family with bounded `|T_N|`, or nonvanishing carried by the free
index, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.

================================================================
FC-10 (TIER-2, mechanism) Non-constant fibres, non-degree failure mechanism — C:Registration-8.4
================================================================
CLAIM: the diagonal fixed-lattice tower is an algebraic model; the non-diagonal
varying-fibre geometric realisation is open.
INPUT: C §8.4 Registration 8.4, the D1 non-diagonal premise, and a registered definable
family ladder.
OPERATION: realise non-diagonal index growth from definable-family homology transitions
by a mechanism other than self-map degrees, or prove only degree arithmetic works.
OUTPUT: definable-family tower with non-diagonal growth, or no-go theorem.
VERIFIER: check rank stabilisation and the transition map structure on the registered fibres.
FAILURE BRANCH PAYS: a claimed non-diagonal tower reducing to diagonal degree arithmetic,
or a varying-fibre family with unstabilised rank, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.

================================================================
FC-11 (TIER-2, bound) Quantitative tame bounds — C:Registration-8.5
================================================================
CLAIM: the criterion decides whether stabilisation occurs, not when; the complexity
bound is an internal tame-geometry D0 problem.
INPUT: C §8.5 Registration 8.5, field-coefficient definable families, and the registered
complexity data.
OPERATION: give a definable family-complexity → triangulation-complexity function, proved
uniformly bounded in `N`, or prove no-go.
OUTPUT: complexity function + uniform `N` bound + effective stabilisation index, or no-go.
VERIFIER: compute the effective index from the registered complexity on the sample ladder.
FAILURE BRANCH PAYS: a family on which the proposed bound fails uniformly in `N`, or a
non-computable effective index, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.

================================================================
FC-12 (TIER-2, ledger) Unbounded free index under the sampling rule — D:Residual-Question-1
================================================================
CLAIM: the Smith-index divisibility pattern along depth is the restart rule; the verdict
is open (D0).
INPUT: D Appendix F RQ1, the sampled-family first-homology transition matrices.
OPERATION: compute the Smith-invariant divisibility pattern against depth; report
unbounded ⇒ `lim¹ ≠ 0` via dichotomy (ii), bounded ⇒ `lim¹ = 0`.
OUTPUT: index pattern + registered verdict, or a no-go for unbounded index.
VERIFIER: recompute the divisibility pattern from the transition matrices.
FAILURE BRANCH PAYS: a family whose registered index stays bounded while the rule predicts
growth, or vice versa, refutes the cell.
WEIGHT: Pi (10, D0). ETA: research-grade.

================================================================
FC-13 (TIER-2, invariant) Mixed-tower `lim¹` characterisation — D:Residual-Question-2
================================================================
CLAIM: the vanishing criterion and diagonal `d`-adic quotient are closed; the general
non-diagonal complete invariant is open, independent of D1.
INPUT: D Appendix F RQ2, layerwise variable Smith bases, and registered mixed towers.
OPERATION: absorb variable Smith basis changes into a globally compatible family, or prove
a structure decomposition theorem for mixed-tower `lim¹`.
OUTPUT: compatible-family construction or decomposition theorem, with separation checks.
VERIFIER: align Smith bases level by level on the registered examples.
FAILURE BRANCH PAYS: two towers the proposed invariant fails to separate, or a basis-change
obstruction the construction cannot absorb, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.

================================================================
FC-14 (TIER-2, criterion) Non-diagonal o-minimal families, `r ≥ 2` — D:Residual-Question-3
================================================================
CLAIM: the criterion is D1 for general tame families; it drops to D0 only under simultaneous
diagonalisation.
INPUT: D Appendix F RQ3, the triangulation/`α` simultaneous-diagonalisation condition, and
registered non-diagonal o-minimal families.
OPERATION: self-contained proof downgrading the subcase to D0, or a counterexample showing
D1 cannot be eliminated.
OUTPUT: D0 self-contained criterion, or a non-diagonal `α` with no simultaneous
diagonalising triangulation.
VERIFIER: check the diagonalisation premise on the registered triangulation ladder.
FAILURE BRANCH PAYS: a non-diagonal family the self-contained criterion fails on, or an `α`
admitting no simultaneous triangulation, refutes the cell.
WEIGHT: Pi (10, D1 conditional). ETA: research-grade.

================================================================
FC-15 (TIER-2, bound) Uniform effective Betti bounds, definable families — D:Residual-Question-4
================================================================
CLAIM: whether a complexity → triangulation function, uniform in `N`, makes the effective
stabilisation index computable is open (D0).
INPUT: D Appendix F RQ4, the registered family-complexity data.
OPERATION: produce the complexity function with uniform `N`-comparison and the computable
effective index, or prove no-go.
OUTPUT: complexity function + uniform comparison + computable index, or no-go theorem.
VERIFIER: bound the effective index from the registered complexity along the sample ladder.
FAILURE BRANCH PAYS: a family whose index cannot be bounded from complexity, or a bound
drifting with `N`, refutes the cell.
WEIGHT: Pi (10, D0). ETA: research-grade.
Correspondence: same tame-bound problem as FC-11 (C:Registration-8.5).

================================================================
FC-16 (TIER-2, decidability) Computable-rule transition sequences — D:Residual-Question-5
================================================================
CLAIM: the criterion is "indices constant from some term onward"; the restricted rule
class and its decidability boundary are open.
INPUT: D Appendix F RQ5, candidate rule classes (finite support, periodic, monotone).
OPERATION: reduce the Π₂ condition to a decidable property within a restricted class, and
delineate the class boundary; or prove no such decidable restriction exists.
OUTPUT: decidability algorithm + proved boundary, or no-go theorem.
VERIFIER: test the criterion on sequences inside the claimed restricted class.
FAILURE BRANCH PAYS: an inside-class sequence on which the criterion is undecidable, or a
boundary admitting a registered outside counterexample, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.
Correspondence: same Π₂ rule-class question as FC-22 (E:Open-Ledger-3).

================================================================
FC-17 (TIER-2, criterion) Higher-rank sufficiency — D2:Prob-suff
================================================================
CLAIM: rank one and bounded-index vanishing are closed; the general higher-rank sufficiency
is unknown.
INPUT: D2 §8.10 `prob:suff`, finitely generated finite-torsion layers, torsion-compatible maps.
OPERATION: prove unbounded image index ⇒ `lim¹ ≠ 0` at higher rank, or construct a
higher-rank tower with unbounded index and vanishing derived limit.
OUTPUT: sufficiency theorem or counterexample tower.
VERIFIER: check index and derived-limit verdict on the registered rank-2 ladder.
FAILURE BRANCH PAYS: a higher-rank tower with unbounded index but `lim¹ = 0`, or a tower
the sufficiency proof cannot cover, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.

================================================================
FC-18 (TIER-2, realization) Two-dimensional nesting window — D2:Prob-2d
================================================================
CLAIM: the one-dimensional inclusion window is empty; the two-dimensional torus window
is unknown.
INPUT: D2 §8.10 `prob:2d`, equispaced 2-torus samples, constant threshold, inclusion transfers.
OPERATION: exhibit a window where every layer VR ≃ torus and maps are inclusions, or prove
the 2D window is empty.
OUTPUT: explicit window + homotopy readings, or no-go theorem.
VERIFIER: check torus homotopy type and inclusion on the registered layer ladder.
FAILURE BRANCH PAYS: a proposed window whose layers fail torus homotopy, or whose maps are
not inclusions, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.

================================================================
FC-19 (TIER-2, arithmetic) Inclusion determinant > 1 — D2:Prob-det
================================================================
CLAIM: determinant is 1 under equispaced refinement; the general point-distribution value
is unknown.
INPUT: D2 §8.10 `prob:det`, inclusion-type tower, general point distributions.
OPERATION: find a layer where the inclusion-matrix determinant exceeds 1, or prove the
determinant stays 1 under the stated geometry.
OUTPUT: distribution + layer determinant > 1, or a 1-bound theorem.
VERIFIER: recompute the inclusion determinant on the registered distribution.
FAILURE BRANCH PAYS: a proposed distribution whose determinant stays 1, or a >1 determinant
the geometry cannot realise, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.
Register correspondence: anchored as ROW-2026-0167 (FGC-LIM1-02).

================================================================
FC-20 (TIER-2, classification) Cokernel isomorphism classification, non-diagonal — E:Open-Ledger-1
================================================================
CLAIM: normal form, cardinality dichotomy, and non-zero class are closed; the complete
isomorphism classification is open.
INPUT: E §9.2 OL1, non-diagonal integer transition maps, registered explicit families.
OPERATION: compute cokernel isomorphisms for an explicit non-diagonal family and prove
distinct non-diagonal towers can be non-isomorphic; or prove all full-rank non-diagonal
cokernels are isomorphic to a standard family.
OUTPUT: classification criterion, or standard-family isomorphism theorem.
VERIFIER: match cokernels on cardinality and class data for the registered towers.
FAILURE BRANCH PAYS: two non-diagonal towers listed as isomorphic but differing on registered
cardinality or class data, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.

================================================================
FC-21 (TIER-2, bound) Geometric-side general effective bounds — E:Open-Ledger-2
================================================================
CLAIM: existence, reduction, and subclass effectiveness are closed; general polynomially
bounded non-semialgebraic non-Pfaffian bounds are open.
INPUT: E §9.2 OL2, effective Wilkie adjacency, real-exponential decidability.
OPERATION: derive effective cellular complexity control for general polynomially bounded
structures; or prove effective Wilkie; or resolve real-exponential decidability.
OUTPUT: one of the three, with the effective bound derivation attached.
VERIFIER: check the uniform computable Betti bound on the registered structure ladder.
FAILURE BRANCH PAYS: a polynomially bounded family with no computable uniform bound under
the proposed control, or an unsupported effective Wilkie bound, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.
Register correspondence: anchored as ROW-2026-0170 (FGC-LIM1-05).

================================================================
FC-22 (TIER-2, decidability) Π₂ mixed-tower criterion — E:Open-Ledger-3
================================================================
CLAIM: the criterion is a Π₂ condition; the restricted-rule-class reduction and boundary
are open; registered for completeness only.
INPUT: E §9.2 OL3, the N-indexed mixed-tower criterion.
OPERATION: give a decidability algorithm for the Π₂ condition within an explicitly bounded
restricted rule class, and prove boundary tightness.
OUTPUT: algorithm + tight boundary theorem.
VERIFIER: run the criterion on bounded-class sequences in the registered ladder.
FAILURE BRANCH PAYS: a bounded-class sequence on which the criterion is undecidable, or a
boundary admitting an outside counterexample, refutes the cell.
WEIGHT: Pi (10). ETA: research-grade.
Correspondence: same Π₂ rule-class question as FC-16 (D:Residual-Question-5).

================================================================
FC-23 (TIER-3, moon) Decidability on the uncovered region — B3:Prob-uncovered
================================================================
CLAIM: the three criteria cover full-rank, periodic, rank-one classes; the uncovered
region's decision status is a classification hole.
INPUT: B3 §7.9 `prob:uncovered`, `r ≥ 2`, `det = 0` some layer, non-eventually-constant
rank profile.
OPERATION: give a decision procedure for the region, or an undecidability classification
with the exact completeness level.
OUTPUT: decidability result, or Π₂-completeness (or a finer hierarchy position) with proof.
VERIFIER: run the classification on the registered alternating-rank example.
FAILURE BRANCH PAYS: a region tower admitting a decision procedure under the proposed
classification, or a reduction the completeness claim cannot absorb, refutes the cell.
WEIGHT: Pi (10). ETA: long suspension.
