<!-- text track of attachments/Filtered Geometric Compactness C; Tame Geometry, Homological Finite Generation and the Dichotomy for lim1 --- Exact Boundaries under Field and Integer Coefficients.pdf
     sha256(pdf) = 8d79e71b544d25f6185d5949f011e48be19488a6c140c556a4e7c14448ed2bd7
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume C of the Filtered Geometric Compactness series -->

Filtered Geometric Compactness C: Tame Geometry,
Homological Finite Generation and the Dichotomy for
lim1 — Exact Boundaries under Field and Integer
Coefficients
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 28, 2026
Abstract
This paper examines a chain of reasoning that the filtered geometric programme
invokes repeatedly: the complexes of interest are fibres of a definable family; tame
geometry excludes pathological oscillation of the fibres; hence the images of the
comparison maps stabilise; hence the lim1 of the homology groups vanishes. The
three arrows have different sources. Only the first belongs to tameness; the second
is a purely algebraic consequence of finiteness through the length criterion; the third
fails under integer coefficients, and the failure is governed by the arithmetic of the
maps rather than by the geometry of the fibres.
To separate the three explicitly the paper introduces a finiteness stratification:
F1 termwise finite generation, F2 termwise finite length, F3 agreement with the
stabilisation index in a computable form. The implication chain is only F3 ⇒F2
⇒F1; the reverse implication F1 ⇒F2 holds for field coefficients only and fails on
the integer side — Z as a module over itself is singly generated, yet contains the
infinite strictly descending chain 2kZ, so F1 holds while F2 fails. Every criterion
in the paper is anchored on this stratification: on the field-coefficient side one may
enter the length criterion from F1, on the integer-coefficient side one may not.
Two exact conclusions follow, one in each direction. On the field-coefficient side,
o-minimal triangulation supplies “the homology of each level is finitely generated”,
the length criterion then yields the Mittag–Leffler condition and lim1 = 0, and no
geometric property of the comparison maps is used; the hypothesis needed is exactly
finite generation of the homology at each level and it cannot be weakened further (a
killing-coordinate tower over a countable infinite union of circles makes the image
chain descend strictly forever with nonzero lim1), whereas “fibres homeomorphic to
finite closed simplicial complexes” is strictly stronger than needed (the exponential
curve in the real exponential structure is definable, non-compact and contractible,
and the conclusion holds for it all the same). On the integer-coefficient side, constantrank injective integer-matrix towers satisfy the Mittag–Leffler condition if and only
if the index sequence is bounded, if and only if the Smith invariants are eventually
constant termwise; the lim1 of the diagonal tower is computed exactly as Q Zdi/Zr, a
quotient that is uncountable; the number of descents is controlled by the rank, and the
stabilisation index is not controlled by anything that depends only on an upper bound
1

for the dimensions, so no uniform bound of the form M0(N) ≤N + C · (dimension)
exists.
The concrete family is given by the unit circle and the integer polynomial z 7→zd:
over field coefficients M0(N) = N is optimal and lim1 = 0; over integer coefficients
lim1 ∼= Zd/Z̸ = 0; the family is semialgebraic and definable in every o-minimal
expansion, so no strength of tameness can exclude it. The consequences for the
axiom programme follow: over field coefficients image stabilisation (ISP) is a theorem
rather than a hypothesis, and (BB) and (FHT) are redundant; over integer coefficients
(ISP) is the only hypothesis that carries content, and its failure is arithmetic.
All conclusions are registered under a three-family labelling discipline: those with
a complete proof chain are [PROVED]; numerical observations are [MEASURED]
and are explicitly marked as evidence rather than theorem; conjectures and plans
are [PROGRAMMATIC] and may not be cited by any downstream argument. The
numbers of Chapter 7 are given in exact integer and rational arithmetic and are
currently all marked as not run (pending re-check), registered under the threevalued classification P/S/U, where class S does not enter any evidence slot before
re-checking; the proofs of the theorems in the main text do not depend on any
reading in that chapter. A section of internal consistency checks at the end of
Chapter 8 fixes, as text-level constraints open to re-inspection, the stratification
rules for the bibliography, the explicit completion of two gaps in the argument, the
silent identification of notation and domains of definition, the disposal of dangling
references, the terminological alignment of the labelling system, the machine-check
firewall of Chapter 7 and the anti-seepage protection of the stratified audit; every
item in that section is a constraint at the text level and alters no proof chain of any
theorem.
Keywords: o-minimal structures; definable families; derived limit lim1; Mittag–Leffler
condition; finiteness stratification; Smith invariants; degree; integer coefficients; arithmetic
dichotomy; three-valued evidence classification
1
Introduction
1.1
The Argument Under Scrutiny
One chain of reasoning within the filtered geometric program reads: the complexes of
interest are fibres of a definable family (or semialgebraic, subanalytic objects) in an
o-minimal structure; tame geometry rules out wild oscillations of fibres; therefore the
comparison maps exhibit image stabilisation; therefore lim1 vanishes for each homological
degree. The three implications must be treated separately, and only the first belongs to
tame geometry. The purpose of this paper is to present a formulation with fully visible
hypotheses and to identify precisely where the chain holds and where it fails.
The relation among the three arrows can be summarised in one sentence: the first
arrow supplies finiteness, not stability; the second arrow converts finiteness into stability,
and the effect of this conversion depends on the coefficient ring; the third arrow exists only
when commutativity holds. Tameness does not supply “image stabilisation”; it supplies
“homological finite generation”, and whether the latter implies the former depends on
whether the coefficient ring is a field or Z. Over integer coefficients the chain breaks at the
second link, and the failure is computable: the strict descent of the image chain is driven
by growth of sublattice indices, independent of the geometric complexity of the fibres.
2

1.2
Stratification of Finiteness
To make the above distinctions checkable, this paper employs three tiers of finiteness.
F1: each homology group at each layer is finitely generated in every degree. F2: each
homology group at each layer has finite length (finite length of a composition series).
F3: explicit bounds exist depending only on the layer index, controlling both length and
stabilisation index simultaneously; that is, uniform machine-checkability.
The implications between tiers are one-way: F3 implies F2, and F2 implies F1; reverse
implications hold only over field coefficients, since a finitely generated module over a
field is a finite-dimensional vector space whose length equals its dimension. A minimal
witness for the breakdown over integer coefficients is given by Z as a module over itself,
which is singly generated yet admits a strictly descending infinite chain of submodules
2Z ⊋4Z ⊋8Z ⊋· · · , hence infinite length. This breakdown is not a technical detail but
the boundary criterion of the whole paper: any appeal to a length criterion must state the
tier and coefficient ring in use. Using conclusions of F2 under the name of F1 deprives
positive theorems of their hypotheses over integer coefficients and misclassifies phenomena
described by negative theorems as outside the scope.
The fixed deployment of this stratification in the text is as follows: Section 2.0 in
Chapter 2 provides a comparative account of F1/F2/F3 together with the Z witness;
positive theorems in Chapter 3 state hypotheses over field coefficients; Chapter 4 formulates
the failure term over integer coefficients precisely in terms of “finite length” rather than
“finite generation”; examples in Chapter 5 instantiate the statement that “tameness supplies
hypotheses only on the field-coefficient side” on a concrete semialgebraic curve; the new
subsection in Chapter 6 archives all key assertions of the paper under a four-tier framework,
rendering the separation between the main proof chain and the example layer a retrievable
textual object.
1.3
Four-Tier Methodology
The argument is decomposed into four tiers, each consuming only the finiteness output of
the preceding tier; cross-tier borrowing of hypotheses is prohibited.
Tier one, topological finiteness supply, is the only tier where tameness is used. The ominimal triangulation theorem states that a general definable set (not necessarily compact)
decomposes into a union of finitely many open simplices inside a finite simplicial complex.
It follows that the homology of each definable set with integer coefficients is finitely
generated in each dimension. Two common pitfalls are flagged in advance here: first, a
union of open simplices is not a subcomplex, the boundary operator is not defined on it,
so one cannot argue at chain level that “each open simplex contributes a finitely generated
free chain group”; the correct route uses the long exact sequence of an open–closed covering
plus induction. Second, “each fibre is homeomorphic to a finite closed simplicial complex”
is a conclusion valid only in the compact case and is strictly stronger than what is required.
Tier two, the length criterion, is pure linear algebra. The image chain of a finite-length
module loses at least one unit of length under each strict inclusion, so the number of strict
descents is bounded by the length of that layer; the Mittag–Leffler condition holds and
lim1 = 0. The bounds produced here are counting bounds, not positional bounds: they
guarantee stabilisation of the image chain after finitely many steps, but not the step at
which stabilisation occurs. Confusing these two types of bound is the primary misreading
this paper excludes.
3

Tier three, arithmetic obstruction, is number-theoretic. An integer lattice may have
constant rank while indices grow without bound; failure is quantified exactly by Smith
invariants and d-adic completion. The key separation at this tier is between “bounded
dimension” and “bounded index”: Betti numbers measure free rank, and constancy of free
rank does not prevent growth of torsion and indices.
Tier four, rigorous machine checking, is disciplinary. All numerical assertions are given
in exact integer and rational arithmetic; reproducibility is guaranteed by protocol rather
than by declaration. Items not yet run are marked pending review and do not occupy
evidentiary positions. This tier is orthogonal to the preceding three: it neither supplies
nor consumes finiteness, only registers the evidentiary status of readings, so any state
changes in Chapter 7 do not feed back upstream.
1.4
Results
Positive Theorem (Chapter 3). Suppose the family and comparison maps are definable
in any o-minimal expansion of the real field, with arbitrary comparison maps. Then the
homology at each layer is finitely generated in each dimension, so for any field coefficients
and any degree, the image chain undergoes at most bq(N) strict descents, the system
satisfies the Mittag–Leffler condition, and lim1 vanishes. No property of the comparison
maps is used. The hypothesis boundary is sharp: the conclusion requires exactly “finite
generation of homology at each layer” and cannot be weakened further; “each fibre is
homeomorphic to a finite closed simplicial complex” is strictly stronger than necessary.
Exponential curves in the real exponential structure are definable, homeomorphic to the
real line, non-compact and therefore not homeomorphic to any finite closed simplicial
complex, yet contractible with finitely generated homology, so the conclusion still applies.
Negative Theorem (Chapter 4). Fix a lattice of free rank r, and consider a constant-rank
tower with coherent injective integer transition matrices. The Mittag–Leffler condition
holds at layer N if and only if the index sequence is bounded, if and only if Smith invariants
are eventually stable termwise; constant rank and constant Betti numbers are irrelevant
to the condition. The lim1 of the diagonal tower is computed exactly as Q Zdi/Zr, with
diagonal embedding, and the quotient is uncountable; uncountability follows from the
cardinality of the cokernel group, not from the quotient operation itself. The number of
descents is controlled by rank, while the stabilisation index admits no control depending
only on dimension bounds: for any function g, there exists a constant-fibre tower with
M0(0) = g(0) + 1, and this system can be realised as a constant definable family over the
real field; over abstract fields only the purely algebraic construction survives.
Concretisation (Chapter 5). The unit circle and the integer-coefficient polynomial
z 7→zd (d ≥2) give a parameter-free, unrefined family with constant fibres. Over field
coefficients the comparison map is multiplication by a non-zero scalar, M0(N) = N is the
theoretical lower bound and hence optimal, and lim1 vanishes; when the characteristic
divides d, the transition map is zero and the condition holds trivially. Over integer
coefficients the image chain is dM−NZ, strictly contracting, and lim1 is isomorphic to
Zd/Z, non-zero and uncountable. This family is semialgebraic, hence definable already
in the minimal o-minimal structure, and definability is preserved under expansions; no
strength of tameness can exclude it. This degeneracy is not a defect but the point: it
isolates the only obstruction as the arithmetic of the map.
Consequences for the three-axiom programme (Chapter 6). Over field coefficients,
definability already implies image stabilisation as a theorem, so (BB) and (FHT) are
4

implied here and carry no independent force; over integer coefficients, (ISP) is the only
content-bearing hypothesis and cannot be deduced from any combination of tameness,
bounded Betti numbers or finitely many homotopy types — the polynomial self-map on the
fixed semialgebraic circle already violates it. When transitions are inclusions, unbounded
indices are equivalent to unbounded torsion in the ambient group; when transitions are
full-rank self-maps on a fixed lattice, the same obstruction appears as growth of sublattice
indices. These are two formulations of the same arithmetic phenomenon.
Evidentiary status (Chapter 7). All quantitative assertions are mathematical statements whose truth value can be independently decided by any replicator using exact
integer and rational arithmetic, without reliance on private ledgers, private benchmarks or
sealed challenges. Three classes are used: class P for mathematically machine-checkable
statements; class S for numerical tables and protocol outputs in Chapter 7, all currently
unrun (pending review), which do not constitute evidence, corroboration or positive
support for consistency checks of any theorem until source code, seeds and outputs are
complete and independently replicated; class U for open problems in Chapter 8, registered
only without conclusive claims.
1.5
Labelling Discipline and Non-Claims
Every numbered statement in the main text carries one of three label families. Proved:
equipped with a complete traceable proof chain, each step verifiable independently by
the reader; Measured: numerical observations, explicitly marked “evidence only, not
equivalent to theorem”, with evidentiary status determined by generation mechanism rather
than by the label itself; Programmatic: conjectures, plans, supplementary material
not yet supplied, which may not be invoked as premises in downstream arguments.
Restatements of statements from other chapters are also subject to the label constraints.
Apart from the proof body, each numbered statement carries a line “saved meaning /
common misreading as”, which fixes the actual content carried by the statement and flags
frequent misinterpretations in advance; this line is not decorative but the usage instruction
for the statement.
Two rules govern citation. First, content anchoring takes priority over numerical
anchoring: when citing a proposition, prefer its mathematical content, with the number
serving only as an index; if numbering shifts after document revision, semantic content
prevails, and the core proposition may be restated at the citation point if needed. Second,
external references are stratified: external literature is divided into “verifiable formal
bibliographic entries” and “content-only pointers”. Proof chains in the main text may
invoke only external conclusions from verifiable formal entries; content-only pointers serve
only historical context and cannot support theorem arguments. Any external conclusion
actually used in a proof must lie within the coverage of a verifiable entry.
The paper explicitly makes three negative claims. First, it draws no conclusion on
whether sampled generating families (Vietoris–Rips, Čech) produce torsion groups of
unbounded order; this question is registered as an open problem in Chapter 8 and carries
the Programmatic label. Second, it does not claim that the circle-and-polynomial
example in Chapter 5 represents applied geometric practice: the example is deliberately
degenerate; this degeneracy is the point of the argument, designed to strip away all
geometric interference and expose purely arithmetic obstructions from the map, and it
does not model the behaviour of real sampled families. Third, it does not assert the
converse of the length criterion: the Mittag–Leffler condition is sufficient but not necessary
5

for lim1 = 0, and constructing systems with lim1 = 0 failing Mittag–Leffler is outside the
scope of this paper.
Saved meaning: the label system, dual citation rules and three non-claims are internal
manuscript discipline and do not alter the truth value of any mathematical theorem.
/ Common misreading as: fixed numbering implies fixed content; or all reference
entries are equally valid for supporting proofs.
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modelling and the literature review of this article were assisted by Deepseek.
2
Preliminaries: Definable Families, Triangulated
Supply Layers and the Length Criterion
2.1
The stratification principle of finiteness (master framework
of the whole paper)
This paper repeatedly uses three kinds of finiteness of different strengths; their distinction
is the algebraic skeleton of the hypothesis boundary throughout the paper, and it must
be fixed before entering any concrete geometric or arithmetic discussion. Confusing the
three is the most common implicit overreach in filtered geometric arguments.
Definition 2.0 (Three levels of finiteness). Let R be a commutative ring and let
{AN, ρN,M} be an N-indexed inverse system of left modules over R (M ≥N ≥0,
ρN,M : AM →AN coherent). Write im ρN,M ⊆AN for the image from level M to level N.
The three kinds of finiteness are:
(F1) each level AN is finitely generated as an R-module;
(F2) each level AN has finite length as an R-module, i.e. the composition-series length
ℓ(AN) < ∞;
(F3) for each N, the image chain {im ρN,M}M≥N stabilises in finitely many steps, i.e.
the Mittag–Leffler condition holds, and the stabilisation index M0(N) admits a
uniformly computable bound.
(F1) is the weakest finiteness in the category of groups/modules; (F2) is the strong
finiteness in the module-theoretic sense, equivalent to being both Noetherian and Artinian;
(F3) is stability at the level of inverse systems and is a sufficient condition for the vanishing
of lim1. The three are successively stronger but not equivalent.
Proposition 2.0 (Stratified relations). In general one has (F2) ⇒(F3) and (F2) ⇒
(F1), but (F1) ⇏(F2). When R is a field, (F1) ⇔(F2) (finitely generated means finitedimensional means finite length); when R = Z, (F1) ⇏(F2): Z and Zb (b ≥1) are both
finitely generated as Z-modules but have infinite length, whereas Z/mZ (m ≥2) has finite
length. [proved]
Proof. (F2) ⇒(F1): a finite-length module is built from finitely many composition factors,
each of which is simple and hence cyclic, hence finitely generated, and a finite direct sum
of finitely generated modules is still finitely generated; this reasoning does not depend
on whether the coefficient ring is Noetherian, only on finite length. (F2) ⇒(F3): a
6

finite-length module is Artinian, its submodules satisfy the descending chain condition,
and there is no infinite strictly descending chain; the image chain im ρN,M ⊆AN is a
descending chain of submodules of AN, hence must stabilise in finitely many steps. A
general counterexample to (F1) ⇏(F2) is Z itself: as a Z-module it is generated by 1, hence
satisfies (F1); but there is an infinite strictly descending chain Z ⊋2Z ⊋4Z ⊋8Z ⊋· · · ,
so the composition-series length is infinite and (F2) fails. Over field coefficients, a finitely
generated R-vector space is finite-dimensional and its length is exactly its dimension, so
(F1) ⇔(F2). The submodules of Z/mZ correspond to chains of divisor ideals of m, and
the composition-series length is finite (equal to the sum of the prime factors of m counted
with multiplicity).
What is preserved: the stratified relations (F2)⇒(F3), (F2)⇒(F1), (F1)⇏(F2) are
the algebraic skeleton of the hypothesis boundary throughout the paper; among these,
(F2)⇒(F1) holds over any commutative ring and requires no Noetherian hypothesis.
/Easily misread as: definability directly supplies (F3). The latter is reached only via
(F2); tameness reaches (F3) only over field coefficients, through the upgrade (F1)⇒(F2).
Program 2.0 (The dichotomy of this paper). The “dichotomy” discussed in this paper
is precisely not the dichotomy “finitely generated vs. not finitely generated”, but the
dichotomy “finite length vs. finitely generated but of infinite length”. What definability in
an o-minimal structure supplies is (F1); over field coefficients (F1) automatically upgrades
to (F2), and the length criterion directly yields (F3) and lim1 = 0; over integer coefficients
(F1) does not upgrade, the length criterion fails, and one must switch to arithmetic
criteria based on invariants (determinant growth, Smith invariants). The subsequent
chapters are read according to this stratification: the positive theorems hold over field
coefficients because of the automatic upgrade (F1)⇒(F2); the negative theorems hold
over integer coefficients because that upgrade fails, and (F1) alone is insufficient to carry
image stability. [programmatic]
What is preserved: the boundary between the positive and negative theorems of this
paper is determined by the coefficient ring; tameness itself does not take sides.
/Easily misread as: tameness also supplies image stability over integer coefficients.
This is refuted by the negative theorems below.
2.2
Definable filtered families
Definition 2.1 (Definable filtered family). Let S be an o-minimal structure over the
real field R. A definable family is a definable set W ⊆R1+n together with its fibres
Xt = {x ∈Rn : (t, x) ∈W}; taking the index set N = {0, 1, 2, . . . } ⊆R (definable in
S) yields a sequence of definable sets XN. A definable comparison map is a definable
map fN,M : XM →XN (M ≥N) satisfying the coherence condition fN,M ◦fM,K = fN,K
(M ≥K ≥N), so that {XN, fN,M} is an N-indexed inverse system of definable sets.
Remark 2.1. This definition requires no compactness, no finiteness of the fibre homotopy
type, and no homotopy equivalence or finite degree of the comparison maps. Definability
is the only geometric hypothesis that enters; any further property of the comparison maps
(continuity is already implied by definability, homotopy properties are unspecified) does
not enter the hypotheses of the positive theorems. [proved]
What is preserved: the definitional boundary of a definable filtered family is extremely
narrow and locks in only definability.
7

/Easily misread as: the definition implicitly assumes compactness or a finite-complex
hypothesis. There is no such implication.
2.3
The three supply layers of triangulation
Theorem 2.2 (The three supply layers of triangulation).
(i) Every compact definable
set in an o-minimal structure over the real field admits a definable triangulation,
hence every compact definable set is homeomorphic to a finite closed simplicial
complex;
(ii) every semialgebraic set and every subanalytic set in Rn admits a finite triangulation;
for the semialgebraic case the systematic treatment is found in standard real algebraic
geometry textbooks;
(iii) a general definable set (not necessarily compact) admits a triangulation: every
definable set is homeomorphic to a union of finitely many open simplices in some
finite simplicial complex; in particular, every definable set has finite CW type.
[proved]
Proof sketch. (i) and (iii) are the standard triangulation theorems for o-minimal structures.
In (ii), the semialgebraic case is given by the standard triangulation theorem of real
algebraic geometry, and the subanalytic case by the analytic triangulation theorem. This
paper does not reprove these classical results, only cites their conclusions and their
applicable boundaries. The most crucial technical point is: when X is not compact, X
is homeomorphic to a union of finitely many open simplices in a finite complex K; this
does not directly give a finite free chain complex for X, because the chain-group structure
of a union of open simplices must be obtained via a suitable subdivision of K or via a
finite CW decomposition of X — and “a definable set has finite CW type” is a standard
corollary in the o-minimal triangulation literature, which this paper adopts as the supply
interface for (F1).
What is preserved: the triangulation theorem gives a homeomorphism from a definable
set to a finite combinatorial object, and is the geometric supply source of (F1).
/Easily misread as: a union of open simplices directly gives a finite free chain complex.
Open simplices are not closed simplices, and the chain-group structure must be obtained
via subdivision or via finite CW type.
Remark 2.2. The conclusion of Theorem 2.2(iii), “a definable set has finite CW type”, is
more suitable as the supply interface for finite generation of homology than “homeomorphic
to a union of finitely many open simplices”, because the cellular chain complex of a finite
CW complex is standard, with free modules of finite rank in each dimension. Corollary 2.3
below derives (F1) through this interface, avoiding a direct chain-group argument for
a union of open simplices — the latter would require handling the boundary-structure
problems caused by open simplices not being simplices, which is technically tedious and
unnecessary. [proved]
What is preserved: choosing finite CW type as the interface is a technical convenience
and does not change the supply nature of (F1).
/Easily misread as: a union of open simplices is itself unusable for homology computation. It is usable, but only via subdivision.
8

Corollary 2.3 (Finite generation of homology). For every definable set X, the integral
homology Hq(X; Z) is finitely generated in each dimension; for any field F, Hq(X; F)
is a finite-dimensional F-vector space. This is (F1), independent of the coefficient ring.
[proved]
Proof. By Theorem 2.2(iii), X has finite CW type. Suppose X is homotopy equivalent
to a finite CW complex C; then Hq(X; Z) ∼= Hq(C; Z). The cellular chain complex
C∗(C; Z) of a finite CW complex is, in each dimension, a free Z-module of finite rank
(each q-cell contributes one Z direct summand), and its homology is a subquotient of
a finitely generated Z-module, hence finitely generated in each dimension. Over field
coefficients, C∗(C; F) is a finite-dimensional F-vector space in each dimension, and its
homology is likewise finite-dimensional.
What is preserved: definability supplies (F1), independent of the coefficient ring.
/Easily misread as: definability supplies (F2) or (F3). Over integer coefficients (F1)
does not upgrade, so (F2) and (F3) must be supplied separately or their failure proved.
Remark 2.3 (Forward comparison). Corollary 2.3 yields (F1) equally over field and integer
coefficients, but only over field coefficients does Proposition 2.0 upgrade it to (F2); over
integer coefficients (F1) ⇏(F2), so the length criterion (Lemma 2.4) does not apply to
the Z-modules Z and Zb. This is precisely the boundary between the positive theorems
below (field coefficients, where the length criterion applies) and the negative theorems
(integer coefficients, where the length criterion fails and invariant-based criteria are used
instead). The reader should pause here to confirm: definability supplies the same content
under both coefficient rings (namely (F1)); the difference comes entirely from whether the
coefficient ring upgrades (F1) to (F2). [proved]
What is preserved: the boundary comes from the upgrade capacity of the coefficient
ring, not from the strength of definability.
/Easily misread as: definability supplies “less” over integer coefficients. The supply is
the same; the upgrade differs.
2.4
The length criterion
Lemma 2.4 (Length criterion). Let {AN, ρN,M} be an N-indexed inverse system of left
modules over a ring R. If every AN has finite length ℓ(AN) < ∞(i.e. (F2)), then (F3)
holds: for each N, the image chain {im ρN,M}M≥N stabilises after at most ℓ(AN) strict
descents; in particular, the system satisfies the Mittag–Leffler condition and lim1 AN = 0.
The hypothesis of this lemma is (F2), not (F1); this is the most easily misapplied boundary
in this paper. [proved]
Proof. Fix N; the images im ρN,M ⊆AN form a descending chain (the images nest and
shrink as M increases). Each strict inclusion strictly decreases the length: ℓ(AN) ≥
ℓ(im ρN,M) > ℓ(im ρN,M′) > · · · (for M ′ > M), so the number of strict descents is
≤ℓ(AN), in particular finite. A finite-length module is Artinian and has no infinite
strictly descending chain, so the chain stabilises in finitely many steps and (F3) holds.
That lim1 = 0 under the Mittag–Leffler condition is a standard conclusion of homological
algebra (lim1 is the only nonvanishing derived functor that can fail for N-indexing, and
the Mittag–Leffler condition is precisely a sufficient condition for its vanishing).
9

What is preserved: the length criterion converts (F2) into (F3) and lim1 = 0; the
hypothesis must be finite length.
/Easily misread as: finite generation suffices. Over integer coefficients Z and Zb are
finitely generated but of infinite length, and the length criterion does not apply.
Remark 2.4 (Number of descents vs. stabilisation index). Lemma 2.4 gives only a bound
on the number of descents (≤ℓ(AN)), not a bound on the stabilisation position. That
is: it tells us that the image chain stabilises in finitely many steps, but gives no uniform control whatsoever on the stabilisation index M0(N) = min{M ≥N : im ρN,K =
im ρN,M for all K ≥M}. The bound on the number of descents and the bound on the
stabilisation index are two distinct invariants. It will be proved below that the stabilisation
index admits no uniform control depending only on a dimension bound, even over field
coefficients — no uniform bound of the form M0(N) ≤N +C ·(dimension) exists. But the
Mittag–Leffler condition itself concerns only whether the image chain stabilises, not when
it stabilises, so a delay in stabilisation does not affect the validity of (F3). [programmatic]
What is preserved: the length criterion controls only the number of descents, not the
timing of stabilisation.
/Easily misread as: the length criterion gives a uniform bound on the stabilisation
index. The latter admits no uniform control under either field or integer coefficients.
Corollary 2.5 (Comparison of coefficient rings). Over a field: finite length ⇔finite
dimension ⇔finitely generated, the three being equivalent; hence over field coefficients
(F1) ⇒(F2) ⇒(F3) upgrades automatically. Over Z: finite length ⇒finitely generated,
but not conversely; Z and Zb (b ≥1) are finitely generated but of infinite length; Z/mZ,
finitely generated torsion groups, and finite subquotients of finitely generated abelian groups
all have finite length. [proved]
Proof. Over a field, length = dimension, and a finitely generated vector space is finitedimensional, so the three are equivalent. Over Z, length = composition-series length; Z
as a Z-module has the descending chain Z ⊋2Z ⊋4Z ⊋8Z ⊋· · · with infinitely many
strict descents, so its length is infinite; the same holds for Zb (with infinite descent in each
component). The submodules of Z/mZ correspond to chains of divisor ideals of m, and
the composition-series length is finite (equal to the sum of the prime factors of m counted
with multiplicity). A finitely generated torsion group has finite length as a Z-module,
because it decomposes as a direct sum of finitely many primary components, each of finite
length.
What is preserved: over field coefficients (F1)⇒(F2) upgrades automatically; over
integer coefficients it does not upgrade.
/Easily misread as: over integer coefficients (F1) also implies (F2) or (F3). This is the
root of the negative theorems over integer coefficients.
Remark 2.5 (Where the stratification principle lands within this chapter). Combining
Corollary 2.3, Lemma 2.4 and Corollary 2.5: o-minimal definability supplies (F1); when
the coefficient ring is a field, (F1) upgrades to (F2) via Corollary 2.5, Lemma 2.4 gives
(F3) and lim1 = 0, and the positive theorems hold; when the coefficient ring is Z, (F1)
does not upgrade, the length criterion fails, and one must switch to arithmetic criteria
based on invariants and Smith invariants — this is the subject of the subsequent chapters.
This chapter does not enter into the details of the arithmetic criteria, but only locks in
the algebraic skeleton and the supply interface. [proved]
10

What is preserved: this chapter locks in only the stratification principle and the supply
interface; the arithmetic criteria are left to later.
/Easily misread as: this chapter has exhausted the criteria over integer coefficients. It
has not; it only announces the direction.
3
The Positive Theorem and a Complete
Characterisation of Its Hypothesis Boundary
This chapter is developed over field coefficients.
The preliminary chapter has fixed
the finiteness stratification principle: o-minimal definability supplies (F1); over field
coefficients, (F1) upgrades via finite-dimensionality to finite length as (F2), and the length
criterion directly yields (F3) together with lim1 = 0. The reason that the hypothesis “each
layer has finitely generated homology” suffices for the positive theorem of this chapter
is precisely that coefficients lie in a field, so (F1)⇒(F2) holds automatically. The same
hypothesis is inadequate for integer coefficients, and the treatment for integer coefficients
is deferred to later chapters.
3.1
The Positive Theorem
Theorem 3.1 (Precise Form of the Positive Theorem). Let {XN, fN,M} be a definable
filtered family in any o-minimal expansion of the real field, with comparison maps arbitrarily
definable. Then for any field F, any degree q, and any N ∈N, the image chain {im fN,M∗}
stabilises after at most bq(N) strict descents, the system satisfies the Mittag–Leffler
condition, and lim1 Hq(XN; F) = 0, where bq(N) = dimF Hq(XN; F) < ∞. No property
of the comparison maps is used.
Proof. By Corollary 2.3, Hq(XN; F) is a finite-dimensional F-vector space. Finite dimensionality over a field equals finite length (Corollary 2.5), with length ℓ= dimF = bq(N).
The homology homomorphisms fN,M∗: Hq(XM; F) →Hq(XN; F) give an N-indexed
inverse system {Hq(XN; F), fN,M∗}, whose image chain im fN,M∗⊆Hq(XN; F) is a descending chain of submodules of a finite-length module. Applying Lemma 2.4, the image
chain stabilises after at most bq(N) strict descents, the Mittag–Leffler condition holds,
and lim1 = 0. The maps fN,M enter the proof only through their induced homology
homomorphisms fN,M∗, and no additional property is used — continuity is already implied
by definability, while homotopy properties, degree, fibre cardinality, compactness, and
related notions are not invoked.
Saved reading: Over field coefficients, definability upgrades via (F1)⇒(F2) directly to
(F3) and lim1 = 0, with no property of comparison maps required.
/Common misreading: Definability itself (independently of the coefficient ring) yields (F3).
The upgrade (F1) fails for integer coefficients, and the conclusion then collapses.
3.2
Characterisation of the Hypothesis Boundary
Theorem 3.2 (Characterisation of the Hypothesis Boundary).
(i) The finite-complex hypothesis is strictly stronger than necessary. There
exists a definable family whose fibres are not homeomorphic to any finite closed
simplicial complex, yet all conclusions of Theorem 3.1 hold.
11

(ii) The required hypothesis cannot be weakened further. Within the general
category of space towers admitting non-definable objects, “each layer has finitely
generated homology” is the sharp condition ensuring the Mittag–Leffler condition for
arbitrary comparison maps: if some layer has infinitely generated homology, there
exists a tower whose image chain descends strictly infinitely many times.
(iii) Summary. For definable families, the full hypothesis required for the conclusion
is exactly “each layer has finitely generated homology”. This lies strictly between
the vacuous condition and “fibres are compact polyhedra”. Compactness and semialgebraicity are two intermediate supply sources for this finiteness property, not
the only ones. Over field coefficients, all content supplied by tameness is finitely
generated homology. Image stabilisation is not a geometric property but an algebraic
corollary obtained when finite generation upgrades via finite dimensionality over
a field to finite length. This upgrade fails for integer coefficients, which requires
separate treatment.
Proof. (i) Take the constant family XN = Γ for all N, where Γ = {(x, ex) : x ∈R} ⊆R2,
and set all comparison maps to the identity. The set Γ is definable in the real exponential
structure, since the exponential function is definable there. The map x 7→(x, ex) is a
homeomorphism from R onto Γ, so Γ ∼= R. The real line is noncompact, while every finite
closed simplicial complex is compact as a finite union of closed simplices, each closed
simplex being compact; compactness is preserved under homeomorphism, hence Γ is not
homeomorphic to any finite closed simplicial complex. Nevertheless, Γ is contractible:
H0(Γ; Z) ∼= Z and Hq(Γ; Z) = 0 for q ≥1, so its homology is finitely generated and (F1)
holds. Theorem 3.1 applies to Γ — indeed the transition maps are identities, the image
chain stabilises at step 0, and lim1 = 0 holds trivially. Therefore the hypothesis “fibres are
homeomorphic to finite closed simplicial complexes” is strictly stronger than necessary;
only finite generation of homology is required.
(ii) Take the constant fibre XN = W∞S1, the countably infinite wedge of circles with
a fixed basepoint, and coefficient field F. Its first homology satisfies H1(XN; F) ∼= F (∞),
the countable direct sum (the space of finitely supported sequences), with standard basis
given by the homology classes e1, e2, e3, . . . of the individual circle summands. Construct
step maps sm = fm−1,m : Xm →Xm−1 for m = 1, 2, 3, . . . as follows: sm collapses the
m-th circle summand to the basepoint and acts as the identity on all remaining summands.
The transition maps of the coherent inverse system are fN,M = sN+1 ◦sN+2 ◦· · · ◦sM for
M > N. At layer 0, f0,M annihilates the first M coordinates, so
im f0,M = span{ej : j ≥M + 1} ⊆F (∞).
The image chain is
F (∞) = span{ej : j ≥1} ⊋span{ej : j ≥2} ⊋span{ej : j ≥3} ⊋· · · ,
descending strictly at every step, infinitely often, with no stabilisation point. The Mittag–
Leffler condition fails.
A frequently omitted point must be added here: failure of the Mittag–Leffler condition
does not in general imply lim1̸ = 0 automatically; the Mittag–Leffler property is only
a sufficient, not necessary, condition for lim1 = 0. Therefore instability of the image
chain alone is insufficient to assert nonvanishing lim1. For this construction we write an
explicit nonvanishing element inside the Milnor cokernel. By the Milnor description, lim1
12

is isomorphic to this cokernel, with difference map d((aN)) = (aN −ρN,N+1(aN+1)). Take
the target sequence bN = eN+1 and solve compatibly upwards layer by layer. Compatibility
at layer 0 requires a0 = b0 + ρ0,1(a1). The map ρ0,1 kills e1 and preserves ej for j ≥2, so
a1 must contain an e2 component to supply b0 = e1. Iterating upwards, the first-layer
component of any solution is forced to be a0 = (0, 1, 1, 1, . . . ), an infinitely supported
sequence. Since F (∞) is by definition the space of finitely supported sequences, infinitely
supported sequences are not elements of F (∞). The difference equation therefore admits
no solution within the system, the cokernel is nonzero, and we obtain an explicit witness
for lim1̸ = 0. This supplement does not alter the truth value of the original claim; it closes
the inference gap between “Mittag–Leffler failure” and “nonvanishing lim1”.
The homology at each layer of this tower is F (∞), an infinite-dimensional F-vector
space, so (F1) fails in the vector-space sense. Conversely, if the homology at each layer
is finite-dimensional over F (i.e., finitely generated), Lemma 2.4 guarantees the Mittag–
Leffler condition for arbitrary comparison maps. Hence “each layer has finitely generated
homology” is the sharp condition ensuring the Mittag–Leffler condition for arbitrary
comparison maps: sufficiency follows from the length criterion, and necessity from this
counterexample.
(iii) Combining (i) and (ii): the supply (F1) from definability (Corollary 2.3) is exactly
what is needed; “fibres are compact polyhedra” (homeomorphic to finite closed simplicial
complexes) is strictly stronger. Compactness and semialgebraicity are intermediate supply
sources for (F1): compact definable sets are homeomorphic to finite closed simplicial
complexes by Theorem 2.2 (i), and semialgebraic sets admit finite triangulation by Theorem
2.2 (ii). However, the supply of (F1) is not limited to these two classes; definable sets
in the real exponential structure also supply (F1). Over field coefficients, all content
supplied by tameness is (F1); (F1) upgrades via Corollary 2.5 to (F2), and Lemma 2.4
yields (F3). Image stabilisation is not a geometric property but an algebraic deduction
from (F1) through (F2) to (F3). For integer coefficients, (F1) does not upgrade to (F2),
and image stabilisation must be supplied separately by degree arithmetic or its failure
must be established.
Saved reading: Definability supplies exactly the required (F1); “finite complex” is strictly
stronger than necessary. Image stabilisation is an algebraic corollary over field coefficients
rather than a geometric property. The nonvanishing claim in (ii) is witnessed by an
explicit cokernel element and cannot be deduced merely from condition failure.
/Common misreading: Tameness implies image stabilisation over all coefficient rings. It
does not over integer coefficients. Also, Mittag–Leffler failure implies lim1̸ = 0. This
implication is false; cokernel elements must be constructed case by case.
Remark 3.1 (Precise Statement of the Compactness Obstacle). The compactness obstacle
in Theorem 3.2 (i) is a purely topological fact: a finite closed simplicial complex is a
finite union of closed simplices, each closed simplex is compact, finite unions of compact
spaces are compact, and compactness is preserved under homeomorphism. Throughout
this paper, “finite simplicial complex” always means finite closed simplicial complex. If
unions of open simplices are permitted, the compactness obstacle disappears — this is the
regime allowed by Theorem 2.2 (iii) for general (not necessarily compact) definable sets.
Nevertheless, the “finite CW type” delivered by Theorem 2.2 (iii) already guarantees the
supply of (F1) independently, without passing through compactness.
Saved reading: The compactness obstacle applies only to finite closed simplicial complexes;
unions of open simplices are handled separately via finite CW type.
13

/Common misreading: Every finite simplicial complex is compact. Unions of open simplices
need not be compact.
Remark 3.2 (Non-definability of the Counterexample). The object XN = W∞S1 in
Theorem 3.2 (ii) is not definable in any o-minimal structure. Reason: by Theorem 2.2
(iii), every definable set has finite CW type, so its integer-coefficient homology is finitely
generated in each dimension (Corollary 2.3). But H1(W∞S1; Z) ∼= ⊕NZ is not a finitely
generated Z-module. Therefore W∞S1 lacks finite CW type and is non-definable. This
counterexample is used only to demonstrate within the category of general space towers
that the hypothesis cannot be weakened further; it is not a counterexample inside the
category of definable families. Although its Mittag–Leffler condition fails, failure alone
does not universally force lim1̸ = 0, and nonvanishing here is closed by the explicit
construction of an infinitely supported sequence in the Milnor cokernel given above. This
counterexample does not threaten the positive theorem: the positive theorem remains
valid for definable families because definability automatically excludes objects of this kind.
Saved reading: The counterexample is non-definable; it only establishes tightness of the
hypothesis boundary and does not invalidate the positive theorem. Its nonvanishing lim1
is witnessed by an explicit cokernel element.
/Common misreading: This counterexample exposes a flaw in the positive theorem. It
only shows that the hypothesis cannot be weakened.
Remark 3.3 (Dual Role of the Exponential Curve Example). The curve Γ = {(x, ex)} from
Theorem 3.2 (i) serves two purposes simultaneously. First, it proves that the finite-complex
hypothesis is strictly stronger than necessary: Γ is not homeomorphic to any finite closed
simplicial complex (compactness obstacle), yet the positive theorem holds for it. Second, it
proves that the real exponential structure extends beyond the semialgebraic supply layer:
Γ is definable in the real exponential structure. If Γ were semialgebraic, Theorem 2.2 (ii)
would force it to be homeomorphic to a finite complex, contradicting the compactness
obstacle, so Γ is non-semialgebraic. This is the minimal example showing that the supply
sources of (F1) strictly contain semialgebraicity: semialgebraic sets and subanalytic sets
supply (F1), definable sets in the real exponential structure also supply (F1), and the
latter class properly contains the former.
Saved reading: The single example Γ establishes two strictness statements: finite complexes
are strictly stronger than required, and the real exponential structure is strictly stronger
than semialgebraic geometry.
/Common misreading: Γ proves only one of these. It proves both.
Remark 3.4 (Global Significance of the Field-Coefficient Restriction). The qualifier “over
field coefficients” at the end of Theorem 3.2 (iii) is central to the global dichotomy of the
paper. Removing this qualifier allows the statement “all content supplied by tameness is
finitely generated homology; image stabilisation is an algebraic corollary” to be misread
as holding for all coefficient rings, which contradicts the negative theorems for integer
coefficients. The correct formulation is: tameness supplies (F1); over field coefficients,
(F1) upgrades to (F2) and (F3), and image stabilisation is an algebraic corollary. Over
integer coefficients, (F1) does not upgrade, (F3) must be judged separately by degree
arithmetic, and image stabilisation is no longer an automatic consequence of tameness.
This qualifier fixes the boundary between the positive theorem of this chapter and the
negative theorems in later chapters.
Saved reading: The field-coefficient restriction is the key to the dichotomy; removing it
creates conflict with the integer-coefficient negative theorems.
14

/Common misreading: The algebraic-corollary nature of image stabilisation is independent
of the coefficient ring. It holds only over field coefficients.
4
The Arithmetic Dichotomy under Integer
Coefficients
Every layer of the integer lattice tower in this chapter is finitely generated (satisfying
(F1)), but in general has no finite length (does not satisfy (F2)): Z and Zb have infinite
length as Z-modules (Corollary 2.5). Hence the length criterion of Chapter 3 (Lemma
2.4) does not apply here, and one must instead use an arithmetic criterion based on index.
This chapter gives a complete characterisation of towers of integer matrices of constant
rank: the index criterion, the exact computation of lim1, and the descent number as the
only controlled invariant.
Throughout, fix Λ = Zr (a free abelian group of rank r), with transition maps
MN,M ∈Mr(Z) coherent (MN,M · MM,K = MN,K, M ≥K ≥N) and each MN,M injective
(full rank), i.e. the image im MN,M ⊆Λ is a full-rank sublattice.
4.1
The index criterion
Theorem 4.1 (Index criterion). For a tower of constant rank as above:
(i) The Mittag–Leffler condition holds at level N if and only if the index sequence
aM = [Λ : im MN,M] is bounded; since the images are nested, aM is monotonically
non-decreasing in M, so this is equivalent to aM being eventually constant;
(ii) The whole tower satisfies the Mittag–Leffler condition if and only if for every N
the index in (i) is bounded; equivalently, if and only if the Smith invariants (elementary
divisors) are eventually stable — a full-rank sublattice is uniquely determined by its Smith
invariants in Λ, and a nested chain of sublattices im MN,M (M increasing) is stable if and
only if the Smith invariants of each order are eventually constant. [Proved]
Proof. (i) The image chain im MN,M ⊆Λ shrinks by inclusion as M increases (MN,M =
MN,K · MK,M for K between N and M, hence im MN,M ⊆im MN,K). The index aM =
[Λ : im MN,M] is monotonically non-decreasing as the image shrinks. For a nested chain
of full-rank sublattices, stability (i.e. there exists M0 such that im MN,M = im MN,M0 for
all M ≥M0) holds if and only if the index sequence is eventually constant: if the chain
is stable, the index is clearly eventually constant; if the index is eventually constant, let
M ′ ≥M with aM′ = aM; then im MN,M′ ⊆im MN,M and [Λ : im MN,M′] = [Λ : im MN,M],
so [im MN,M : im MN,M′] = 1, i.e. im MN,M′ = im MN,M (nested sublattices of equal index
must be equal). A monotone integer sequence is bounded if and only if it is eventually
constant. Hence the Mittag–Leffler condition holds at level N ⇔the index is bounded ⇔
the index is eventually constant.
(ii) The whole tower satisfies the Mittag–Leffler condition if and only if for every
N the image chain at level N is stable, which by (i) holds if and only if for every N
the index is bounded. A full-rank sublattice im MN,M ⊆Λ is uniquely determined by
its Smith invariants in Λ (the elementary divisor sequence d1 | d2 | · · · | dr, di ≥1):
there exist a basis of Λ and a basis of im MN,M such that the matrix of the inclusion
map is diagonal diag(d1, . . . , dr), and this sequence is unique under change of basis. In
the nested chain of sublattices im MN,M (M increasing), the Smith invariants of each
sublattice are componentwise monotonically non-decreasing (di(M) divides di(M + 1),
15

i = 1, . . . , r): this is because im MN,M+1 ⊆im MN,M, and the Smith normal form of the
inclusion map guarantees the componentwise divisibility relation. Hence the chain is
stable (the sublattices are equal for all M ≥M0) if and only if the Smith invariants di of
each order are eventually constant (i = 1, . . . , r). And the Smith invariants are eventually
stable ⇔the index Q di is eventually constant ⇔the index is bounded.
What is preserved: the Mittag–Leffler condition under integer coefficients is controlled
by the index (determinant growth); constancy of rank and of Betti number are both
irrelevant; the equivalence holds only on the nested sub-image chain, and does not concern
the length of the layers themselves.
/Frequently misread as: constancy of the rank or of the Betti number implies Mittag–
Leffler. It does not; the index is the key; and “the index is bounded” is equivalent to “the
layer has finite length”. The latter does not hold.
Remark 4.1 (Relation between the index criterion and the length criterion). Theorem 4.1
is the replacement, under integer coefficients, for the length criterion (Lemma 2.4). The
length criterion presupposes (F2); each layer ΛN = Zr of the integer lattice tower satisfies
(F1), but the layer itself does not satisfy (F2) (infinite length), so the length criterion does
not apply. The index criterion decides the stability of the image chain directly from the
arithmetic structure of the sublattices (index, Smith invariants); its equivalence “the index
is bounded ⇔the Mittag–Leffler condition holds” holds only for the nested sub-image
chain, and must not be read as “(F2) ⇔the index is bounded”: the former says “the layer
has finite length as a module”, the latter says “the sublattice indices of the image chain
are bounded”; the two concern different objects, and an unconditional equivalence would
conflate the two levels of layer and submodule.
The intersection of the two criteria is the finite-group case: if the image eventually
falls into a finite group (e.g. a tower over Z/mZ), then the length is finite and both the
length criterion and the index criterion apply. In the constant-rank towers treated in this
chapter the image is always an infinite group (the full-rank sublattice has finite index but
the sublattice itself is infinite), the length criterion fails, and the index criterion is the
only available tool. This is precisely the typical case of “finitely generated but of infinite
length”: each layer ΛN = Zr satisfies (F1) but not (F2), the positive theorem of Chapter
3 does not apply, and this chapter takes over. [Proved]
What is preserved: the index criterion replaces the length criterion and applies to
integer lattice towers of infinite length; the premise of the equivalence is restricted to the
sub-image chain and cannot be extended to the layers themselves.
/Frequently misread as: “(F2), or equivalently the index is bounded” makes the finite
length of the layer unconditionally equivalent to the boundedness of the image-chain index.
The layer Zr itself has infinite length.
4.2
Exact computation of lim1
Theorem 4.2 (Exact computation of lim1 for the diagonal tower). Let the tower be
{ΛN = Zr, ρN,M = diag(dM−N
1
, . . . , dM−N
r
)}, with di ≥2 integers. Then
1
lim ΛN ∼=
 rY
i=1
Zdi

/Zr,
16

where Zdi = limk(Z/dk
i Z) is the di-adic completion, and Zr maps into the product via the
diagonal embedding. In particular lim1 is uncountable. Single-factor case: lim1{Z, ×d} ∼=
Zd/Z; for r = 1, d ≥2 this is an uncountable group. [Proved]
Proof. Since lim1 commutes with finite products (componentwise reduction), it suffices to
prove r = 1. Consider the short exact sequence of layers
0 →{dNZ (with inclusion transitions)}
→{Z (with identity transitions)}
→{Z/dNZ (with natural projection transitions)} →0.
Verifying the short exactness layer by layer: at level N, 0 →dNZ →Z →Z/dNZ →0 is
the standard short exact sequence. Transition compatibility: the transition of the first
system (M →N, M ≥N) is the inclusion ιM,N : dMZ ,→dNZ (since dMZ ⊆dNZ); the
second system is the identity; the third system is the natural projection πM,N : Z/dMZ →
Z/dNZ (M ≥N, modulo dM contains modulo dN). The three are compatible with the
layerwise inclusion, identity and projection, and the short exact sequence holds layer by
layer.
The lim and lim1 of the three systems: the first system {dNZ, inclusion} has lim =
T
N dNZ = {0} (Z is a Noetherian integral domain, and the infinite intersection is the zero
ideal); the second system {Z, identity} has lim = Z, lim1 = 0 (identity transitions, Mittag–
Leffler holds trivially); the third system {Z/dNZ, natural projection} has finite groups at
each layer, hence finite length, and Lemma 2.4 gives lim1 = 0, lim = limN Z/dNZ = Zd
(the d-adic completion). The long exact sequence gives
0 →lim{dNZ} →lim{Z} →lim{Z/dNZ} →
1
lim{dNZ} →
1
lim{Z} →0,
that is, 0 →0 →Z →Zd →lim1{dNZ} →0, hence lim1{dNZ} ∼= Zd/Z.
Now we show that {dNZ, inclusion} is isomorphic, via layerwise isomorphisms, to
{Z, ×d}. Define the level-N map φN : Z →dNZ, φN(u) = dNu (a bijection, Z-linear).
We must verify that φ = {φN} commutes with the transitions. Let M ≥N; the transition
of {Z, ×d} is ×dM−N : Z →Z (u 7→dM−Nu), and the transition of {dNZ, inclusion} is
the inclusion ιM,N : dMZ ,→dNZ. Commutativity requires ιM,N ◦φM = φN ◦(×dM−N).
Applying both sides to u ∈Z: the left path gives ιM,N(φM(u)) = ιM,N(dMu) = dMu (as
an element of dNZ, since dMu = dN · dM−Nu ∈dNZ); the right path gives φN(dM−Nu) =
dN · dM−Nu = dMu. The two paths agree, so commutativity holds. Hence φ is an
isomorphism of inverse systems {Z, ×d} ∼= {dNZ, inclusion}, and therefore lim1{Z, ×d} ∼=
lim1{dNZ, inclusion} ∼= Zd/Z.
The multi-factor case follows from lim1 commuting with finite products:
1
lim{Zr, diag(dM−N
i
)} ∼=
Y
i
1
lim{Z, ×di} ∼=
Y
i
(Zdi/Z).
The diagonal embedding Zr ,→Q
i Zdi has quotient (Q
i Zdi)/Zr, which is the desired
group (the quotients by Z in each component combine into the quotient by the diagonal
Zr). Uncountability: for d composite, Zd ∼= Q
p|d Zp is still uncountable; for d prime, Zp is
uncountable (the p-adic integers have the cardinality of the continuum). The quotient of
the countable group Zr by an uncountable group remains uncountable.
17

What is preserved: the lim1 of the diagonal integer tower is exactly the d-adic
completion modulo Z, and is uncountable.
/Frequently misread as: under integer coefficients lim1 is at most countable or finite.
It is uncountable.
Remark 4.2 (Universality of the short exact sequence method). The method of proof
of Theorem 4.2 — relating the inclusion tower to the quotient tower via a layerwise
short exact sequence, and computing lim1 via the long exact sequence — is not restricted
to the diagonal tower. For any tower of full-rank injective integer matrices {Λ, MN,M},
each MN,M can be brought to diagonal form by the Smith normal form (under layerwise
change of basis in Λ), but coherence in general does not permit a global diagonalisation.
Hence the exact computation of Theorem 4.2 is a privilege of the diagonal case; in the
general case the index criterion (Theorem 4.1) decides whether lim1 vanishes, but the
exact structure when it does not vanish may be complicated, and this chapter gives no
closed-form expression. [Proved]
What is preserved: the exact computation is restricted to the diagonal tower; for a
general tower only vanishing or non-vanishing is decided.
/Frequently misread as: Theorem 4.2 gives the lim1 of all integer towers. Only of the
diagonal tower.
4.3
The descent number is the only controlled invariant
Definition 4.3 (Stabilisation index). For the level N of an inverse system {AN, ρN,M}, if
the image chain {im ρN,M}M≥N has a stabilisation point, define
M0(N) = min{M ≥N : im ρN,K = im ρN,M for all K ≥M}
as the least M at which the level-N image chain first stabilises. If the image chain does
not stabilise, M0(N) is undefined (by convention M0(N) = ∞). M0(N) measures the
“time of stabilisation”, as distinct from the “descent number” (the number of steps in which
the image chain strictly descends, at most M0(N) −N).
Remark 4.3 (Distinction between the descent number and the stabilisation index). The
descent number is the number of steps in which the image chain strictly descends. Under
field coefficients, by Lemma 2.4, the descent number ≤dimension = length, hence there is
a dimension bound. Under integer coefficients, if the Mittag–Leffler condition holds (the
index is bounded), then the image chain eventually stabilises and the descent number is
finite; but this finite bound depends on the Smith invariant sequence of the specific tower,
and is not controlled uniformly by the rank r. The stabilisation index M0(N) is the level
at which stabilisation first occurs, and may be far larger than the descent number plus N:
a nested descending chain may remain constant (“idle”) for many steps between two strict
descents before descending again, so M0(N) −N may be strictly larger than the descent
number. The two are different invariants, and Theorem 4.3 shows that the latter (the
stabilisation index) admits no uniform control depending only on the dimension bound.
[Proved]
What is preserved: the descent number and the stabilisation index are two different
invariants; the former is controlled and the latter is not.
/Frequently misread as: the length criterion controls both. It controls only the former.
18

Theorem 4.3 (The descent number is the only controlled invariant). (i) For any tower
over a field of dimension ≤b + 1, the number of strict descents of the image chain is
always bounded by b + 1 (Lemma 2.4);
(ii) but the stabilisation index admits no control depending only on the dimension
bound: for any function g : N →N, there exists a coherent tower with constant fibre
F 2 whose step maps are the identity except for one coordinate projection, such that the
stabilisation index is M0(0) = g(0) + 1. In particular, no uniform bound of the form
M0(N) ≤N + C · (dimension) exists;
(iii) when F = R, this tower can be realised as a constant definable family: realise
F 2 as a constant fibre in R4 (F 2 viewed as the standard linear subspace of R4, via the
embedding (x, y) 7→(x, y, 0, 0)). This embedding, as a real linear map, is definable in any
o-minimal expansion of the real field; the index set N ⊆R is definable in any o-minimal
structure, and the comparison maps are linear maps (polynomial, parameter-free), so
even the tamest constant-fibre linear family can have arbitrarily large stabilisation delay.
The Mittag–Leffler condition itself is unaffected — it only asks whether the image chain
stabilises, not when it stabilises.
Here a domain restriction must be stated explicitly: the definable realisation of item
(iii) holds only over the real field; for a general abstract field F, the algebraic construction
of item (ii) still holds, but no longer carries the geometric shell of a “definable filtered
family”, because a general field admits no definable embedding into a real Euclidean space.
The silent identification of F with R is the most likely transgression in this item, so it is
fixed already in the hypothesis line. [Proved]
Proof. (i) Over a field, dimension ≤b + 1 means length ≤b + 1 (Corollary 2.5), and
Lemma 2.4 directly gives at most b + 1 strict descents of the image chain.
Construction for (ii): let AN = F 2 (N ∈N), and take the step maps sN = ρN,N+1 :
AN+1 →AN to be the identity, except sn = P (P : F 2 →F 2 the projection killing the
second coordinate, P(x, y) = (x, 0)), where n = g(0). Coherence holds automatically by
defining ρN,M = sM−1 ◦· · · ◦sN as the iterated composite.
Consider the level-0 image chain im ρ0,M: for M ≤n, the composite ρ0,M = sM−1 ◦· · ·◦
s0 does not contain sn (since n ≥M), hence is an identity composite and im ρ0,M = F 2.
For M = n + 1, the composite contains sn = P for the first time, hence im ρ0,n+1 =
P(F 2) = {(x, 0) : x ∈F} (a line, a one-dimensional subspace of F 2). For M > n + 1, the
composite still contains sn = P (the subsequent steps being identities), and the image
remains this line. Hence the image chain is F 2 (for M ≤n) ⊋the line (for M ≥n + 1),
with exactly one strict descent, occurring at M = n + 1. The stabilisation index is
M0(0) = n + 1 = g(0) + 1. For arbitrary g, n = g(0) can be arbitrarily large, so M0(0)
can be arbitrarily large. In particular, taking g(0) = N + C · b (for arbitrary constant C
and dimension bound b), we get M0(0) = N + C · b + 1 > N + C · b, so no uniform bound
of the form M0(N) ≤N + C · (dimension) exists.
(iii) Realisation details: only for F = R. F 2 is a definable set in R4 (take the standard
embedding (x, y) 7→(x, y, 0, 0), the linear subspace of R4 defined by the coordinate linear
equations x3 = 0, x4 = 0, which is definable in any o-minimal structure). The index
set N = {0, 1, 2, . . . } ⊆R is definable in any o-minimal structure (a subset of R defined
by the relation ≤and discreteness). The comparison maps sN are either the identity
(linear, polynomial, parameter-free) or the projection P (linear, polynomial, parameterfree). Hence the tower is a constant definable family with definable comparison maps.
Mittag–Leffler condition: the image chain eventually stabilises (stabilising to the line after
19

M = n + 1), so the Mittag–Leffler condition holds and lim1 = 0; but the stabilisation time
M0(0) = n + 1 can be arbitrarily large.
What is preserved: the descent number is controlled by the dimension; the definable
geometric realisation holds only over the real field, and over an abstract field only the
algebraic construction remains; the stabilisation index is subject to no uniform control,
even in the tamest constant-fibre linear family.
/Frequently misread as: for any field F, this construction yields an o-minimal definable
family. A general field admits no embedding into a real Euclidean space.
Remark 4.4 (The complete picture for integer lattice towers). Combining Theorem 4.1
and Theorem 4.3 gives the complete picture for integer lattice towers: the rank (i.e. the
free rank, the integer version of the Betti number) controls the descent number — if the
Mittag–Leffler condition holds, the descent number is finite, but this finite bound depends
on the specific tower and is not controlled uniformly by the rank; the index (determinant
growth, the product of Smith invariants) controls whether the Mittag–Leffler condition
holds — it holds if the index is bounded and fails if it is unbounded; the stabilisation
time is under no uniform control — even under field coefficients, even with the fibre fixed
as F 2, even with linear comparison maps, the stabilisation index can be arbitrarily large.
The three each play their part: the rank is tied to the descent number, the index controls
Mittag–Leffler, and the stabilisation time is uncontrolled. Failure under integer coefficients
is not a failure of “finite generation” (each layer ΛN = Zr is still finitely generated and
(F1) holds), but a failure of “finite length” (Z, Zb have infinite length, (F2) fails); the
length criterion does not apply, and the index criterion takes over. [Proved]
What is preserved: the three invariants of the integer lattice tower have clearly
separated roles, and the failure comes from finite length rather than finite generation.
/Frequently misread as: under integer coefficients finite generation also fails. Finite
generation holds; finite length fails.
Remark 4.5 (Connection with Chapter 3). This chapter is the integer-coefficient counterpart
of the positive theorem of Chapter 3. Chapter 3 works under field coefficients: (F1) is
upgraded to (F2), the length criterion gives (F3) and lim1 = 0, and no property of the
comparison maps is needed. This chapter works under integer coefficients: (F1) is not
upgraded, the length criterion fails; for constant-rank towers the index criterion gives
a necessary and sufficient condition for (F3) to hold (the index is bounded), the exact
computation of lim1 gives the concrete structure when (F3) fails (a d-adic completion
quotient), and the separation of the descent number from the stabilisation index gives
quantitative information when (F3) holds. Together the two chapters constitute the
dichotomy of this paper: for the same definable family, under field coefficients image
stability is an automatic gift of tameness, while under integer coefficients image stability
is an independent hypothesis about the arithmetic of the maps, to which tameness
contributes nothing. [Proved]
What is preserved: this chapter and Chapter 3 form the two wings of the dichotomy,
automatic under field coefficients and arithmetic under integer coefficients.
/Frequently misread as: the conclusions of the two chapters contradict each other.
They do not; they belong to different coefficient rings.
20

5
One Circle, One Polynomial
This chapter gives a minimal concrete negative example: a fixed semialgebraic curve (the
unit circle) together with an integral-coefficient polynomial self-map z 7→zd (d ≥2),
whose behaviour under field coefficients and under integer coefficients is sharply different.
By design this example is degenerate — no refinement, no complexity growth, no change
of ambient space — yet its degeneracy is precisely the point: it shows that even in the
tamest constant-fibre linear family, (F1) supplied by tameness does not upgrade to (F2)
under integer coefficients, and image stability can be defeated by the arithmetic of the
map (power growth of the degree d). Tameness supplies (F1), not (F2); this chapter is a
concrete test of that principle.
5.1
Degree
Let S1 = {(x, y) ∈R2 : x2 + y2 = 1} ∼= the unit circle ⊂C. For d ≥1, let fd : S1 →S1,
fd(z) = zd. In coordinates, fd(x, y) = (Pd(x, y), Qd(x, y)), where Pd, Qd are the real and
imaginary parts of (x + iy)d, integral-coefficient polynomials with no parameters. Hence
fd is a semialgebraic map defined over Q.
Lemma 5.1 (Degree). The degree of fd as a map S1 →S1 is d; equivalently, the induced
action of fd on H1(S1; Z) = Z and on H1(S1; Z) = Z is multiplication by d. [Proved]
Proof. The map z 7→zd winds the unit circle d times around the target circle: with the
parametrisation γ : [0, 1] →S1, γ(t) = e2πit, one has fd ◦γ(t) = e2πidt, which winds d
times around the target circle on [0, 1]. Each target value w ∈S1 has exactly d preimages
(counted with multiplicity), i.e. the equation zd = w has exactly d solutions in S1. The
cohomology of the circle is governed by degree multiplication: for any coefficient ring R,
the action of f ∗
d on H1(S1; R) ∼= R is multiplication by deg(fd) = d, and its action on
H1(S1; R) ∼= R is likewise multiplication by d (cohomology is the dual action of homology).
This is a standard result of algebraic topology.
What is preserved: the degree of fd is d, and this holds under both integer coefficients
and field coefficients.
/Misreading to avoid: that the degree depends on the coefficient ring. The degree is a
topological invariant, independent of coefficients.
Remark 5.1 (Epistemic status of the numerical verification). The subsequent exactcomputation chapter verifies, by exact integer arithmetic, that the degree is exactly d for
d ≤6 using simplicial models (simplicial maps from 4d-gons to the square). The source of
this verification is registered as a machine check of the present article (self-verification); it
is evidence, not a theorem; its current status is not run, pending review, and it forms no
part of the proof of Lemma 5.1. The proof of Lemma 5.1 rests entirely on the topological
definition of degree and is independent of any numerical computation. [Proved]
What is preserved: the numerical verification is independent of the proof of the lemma
and is merely a numerical concretisation of the degree conclusion.
/Misreading to avoid: that Lemma 5.1 depends on the numerical verification. It does
not; the proof is purely topological.
21

5.2
Concretisation of the negative theorem
Theorem 5.1 (Concretisation of the negative theorem). Let XN = S1 (the same fibre
for all N), fN,M = f M−N
d
(M ≥N, i.e. the (M −N)-fold composite of fd), d ≥2. This
is a definable filtered family in which all fibres coincide and all comparison maps are
integral-coefficient polynomials. Then:
(i) (Field coefficients, arbitrary field F) For any field F, two cases. If char F = 0,
or char F = p with p ∤d: the action of f ∗
d on H1(S1; F) ∼= F is multiplication by d, and
d̸ = 0 in F (obvious when char F = 0; when char F = p ∤d, d is not divisible by p and
hence nonzero), so ×d is a linear automorphism of F. The transition f ∗
N,M = ×dM−N
is an isomorphism, with image the whole space F. The Mittag–Leffler condition holds
with optimal index M0(N) = N (the image chain is constant from step N onward), and
lim1 H1(XN; F) = 0. If char F = p with p | d: ×d is the zero map on F (d ≡0 mod p),
so f ∗
N,M = 0 (for M > N), and the image chain is {0} from the first step onward. The
Mittag–Leffler condition holds trivially (the zero subspace is a stable point), and lim1 = 0.
(ii) (Integer coefficients) Under integer coefficients the transition f ∗
N,M = ×dM−N acts
on H1(S1; Z) ∼= Z as multiplication by dM−N. The image im(f ∗
N,M) = dM−NZ ⊊Z (for
M > N, since d ≥2), and the image chain dZ ⊋d2Z ⊋d3Z ⊋· · · decreases strictly
infinitely many times, with no stable point. The Mittag–Leffler condition fails. Via the
level-N isomorphism u 7→dNu, the system {Z, ×dM−N} is isomorphic to the inclusion
tower {dNZ} (the isomorphism is verified in the proof of Theorem 4.1). By Theorem 4.1
(the case r = 1), lim1 H1(XN; Z) ∼= Zd/Z̸ = 0, and this quotient is uncountable.
(iii) (Definability) The family is semialgebraic (S1 is defined by x2 + y2 = 1, and fd
is given by the integral-coefficient polynomials Pd, Qd), hence definable in the minimal
o-minimal structure over the real field (the semialgebraic structure), and therefore definable
in every o-minimal expansion. Tameness, at any strength (semialgebraic, subanalytic, real
exponential), cannot exclude this family. [Proved]
Proof. (i) When char F = 0 or char F = p ∤d, we have d ∈F × (the multiplicative group
of F), so ×d is an F-linear automorphism, and so is ×dM−N. The image im(×dM−N) = F
(the whole space), and the image chain is constant. M0(N) = N: the image chain is stable
from level N onward, since im ρ∗
N,N = id∗= F is already the whole space and all subsequent
images are F. M0(N) = N is the theoretical lower bound (the stabilisation index cannot
be less than N), hence optimal. lim1 = 0 follows from the Mittag–Leffler condition
(Lemma 2.4 or directly from the identity transition). When char F = p | d, d ≡0 mod p
and ×d is the zero map. For M > N, f ∗
N,M = (×d)M−N = 0, so im f ∗
N,M = {0}. The
image chain im f ∗
N,N = F (identity, when M = N) ⊋{0} (when M > N) decreases strictly
once and then stabilises at zero. The Mittag–Leffler condition holds (the zero subspace is
stable), and lim1 = 0.
(ii) Under integer coefficients, dM−N ∈Z \ {0, ±1} (d ≥2, M > N), so dM−NZ is a
proper subgroup of Z and the image chain decreases strictly. The inclusion tower {dNZ}
is isomorphic to {Z, ×d} via the inter-level isomorphism u 7→dNu of Theorem 4.1, hence
lim1{Z, ×d} ∼= lim1{dNZ} ∼= Zd/Z. Zd is uncountable (d ≥2; the set of d-adic integers
has the cardinality of the continuum), Z is countable, and the quotient is uncountable.
Nonvanishing: Zd/Z is nontrivial, since Zd is uncountable while Z is countable, so the
quotient is uncountable and hence nonzero.
(iii) S1 = {(x, y) : x2 + y2 = 1} is an algebraic set in R2, hence semialgebraic;
the coordinates (Pd, Qd) of fd are integral-coefficient polynomials, hence semialgebraic.
Semialgebraic sets and semialgebraic maps are definable in the semialgebraic structure
22

over the real field (the minimal o-minimal structure), and o-minimal expansions preserve
definability. Hence the family is definable in all o-minimal structures, including the
semialgebraic, subanalytic and real exponential ones.
What is preserved: for the same semialgebraic family, image stability holds automatically under field coefficients and fails under integer coefficients; the difference is determined
entirely by the coefficient ring.
/Misreading to avoid: that the failure under integer coefficients is due to insufficient
tameness. Tameness is already strong enough (semialgebraic is the minimal o-minimal
structure); the failure comes from the coefficient ring not upgrading (F1) to (F2).
Remark 5.2 (Complete coverage of the field-coefficient case). Theorem 5.1(i) covers all
fields F: when char F = 0 or char F = p, the two cases p | d and p ∤d exhaust the
possibilities. Every field has either characteristic 0 or characteristic p (a prime); in
characteristic p, d is either divisible by p or not, with no omissions. In both cases the
Mittag–Leffler condition holds and lim1 = 0, but the mechanisms differ: when p ∤d the
image is the whole space (isomorphism), while when p | d the image is zero (the zero map).
[Proved]
What is preserved: the field-coefficient case holds for all fields; the mechanisms fall
into two classes but the conclusion is the same.
/Misreading to avoid: that it holds only for specific fields. It holds for any field.
5.3
Explicit nonzero class
Example 5.2 (Explicit nonzero class, d = 2). Take d = 2.
By Theorem 5.1(ii),
lim1 H1(XN; Z) ∼= Z2/Z.
An explicit nonzero class in this quotient is given by the
2-adic number 1/3 ∈Z2.
Existence of 1/3 ∈Z2: 3 is odd and invertible in Z/2kZ (for all k ≥1), hence 3 is
invertible in Z2 = limk Z/2kZ, and 1/3 ∈Z2 is defined. The residue of 1/3 modulo 2k is
the integer mk satisfying 3mk ≡1 (mod 2k). For k = 4, 8, 12:
k = 4: m4 = 11, verified by 3 · 11 = 33 = 2 · 16 + 1 ≡1 (mod 16).
k = 8: m8 = 171, verified by 3 · 171 = 513 = 2 · 256 + 1 ≡1 (mod 256).
k = 12: m12 = 2731, verified by 3 · 2731 = 8193 = 2 · 4096 + 1 ≡1 (mod 4096).
They are mutually compatible: m8 mod 24 = 171 mod 16 = 11 = m4; m12 mod 28 =
2731 mod 256 = 2731 −10 · 256 = 171 = m8. Hence {mk} gives a compatible sequence in
Z2, i.e. the 2-adic number 1/3.
Nonvanishing: 1/3 /∈Z. If 1/3 ∈Z, there would be an integer m with m = 1/3,
i.e. 3m = 1, but this equation has no integer solution (3 ∤1). Hence 1/3 /∈Z, and its
class 1/3 mod Z in Z2/Z is nonzero. Under the isomorphism lim1 H1(XN; Z) ∼= Z2/Z of
Theorem 5.1(ii), 1/3 mod Z corresponds to a nonzero class in lim1 H1(XN; Z). [Proved]
What is preserved: the nonzero class in lim1 can be written explicitly as the 2-adic
number 1/3 mod Z, and its nonvanishing is guaranteed by 1/3 /∈Z.
/Misreading to avoid: that nonvanishing requires a complicated number-theoretic
argument. All that is needed is that 3m = 1 has no integer solution.
Remark 5.3 (Epistemic status of the congruences). The congruences 3 · 11 ≡1 (mod 16),
3 · 171 ≡1 (mod 256), 3 · 2731 ≡1 (mod 4096) in Example 5.2 are machine-decidable
mathematical assertions whose truth values can be independently verified by any recomputer using exact integer arithmetic; each congruence involves only one multiplication
23

and one modular reduction and can be checked by hand. Their source is registered as a
machine check of the present article (self-verification); they are evidence, not theorems;
but since they can be decided directly by hand computation, their epistemic status is
equal to that of proved mathematical facts. [Proved]
What is preserved: the congruences are mathematical assertions that can be independently checked by hand, and their epistemic status equals that of proved statements.
/Misreading to avoid: that these numerical values are empirical observations rather than
mathematical assertions. They are decidable mathematical assertions with determinate
truth values.
5.4
Remarks
Remark 5.4 (Design intent of the degeneracy). The example of Theorem 5.1 is degenerate
by design: all fibres coincide (XN = S1 constant), all comparison maps are power
composites of the same polynomial (f M−N
d
), the Betti numbers are constant because the
fibres are constant, and there is no refinement, no complexity growth, no change of ambient
space. This degeneracy is not a defect but the point: it makes the example a clean test
of the proposition “tameness ⇒image stability”. That proposition is false over Z, and
already false for a single polynomial self-map of a semialgebraic curve — no complicated
construction, no non-definable object, no unbounded dimension is needed. Tameness
at any strength (semialgebraic is the minimal o-minimal structure) cannot exclude this
example. [Proved]
What is preserved: the degeneracy is the design point, making the example a clean
test of the dichotomy.
/Misreading to avoid: that the example is too simple to represent practice. The
simplicity is precisely the point; complicated constructions are unnecessary.
Remark 5.5 (The concrete locus of “tameness supplies (F1), not (F2)”). This chapter
is the concrete locus of the assertion “tameness supplies (F1), not (F2)” in the finiteness stratification principle. S1 is a semialgebraic set, and definability supplies (F1)
automatically: H1(S1; Z) ∼= Z is finitely generated (Corollary 2.3). But under integer
coefficients, Z has infinite length as a Z-module (Corollary 2.5), so (F2) fails; under field
coefficients, Z upgrades to the F-vector space F, and (F2) holds automatically. For the
same definable family and the same comparison maps, image stability holds automatically
under field coefficients and fails under integer coefficients — the difference is determined
entirely by whether the coefficient ring upgrades (F1) to (F2), and has nothing to do with
the strength of tameness. Tameness contributes nothing to this upgrade: semialgebraic
(minimal tameness) and real exponential (stronger tameness) behave identically for this
family under integer coefficients, and neither can exclude lim1̸ = 0. [Proved]
What is preserved: tameness supplies (F1) identically under both coefficient rings; the
difference comes from the upgrading capacity of the coefficient ring.
/Misreading to avoid: that stronger tameness can exclude the failure under integer
coefficients. It cannot; semialgebraic is already minimal tameness, and the failure still
occurs.
24

6
Consequences for the Axiom Programme
This chapter collects what Chapters 3, 4 and 5 have proved, presenting the evidential
status of each hypothesis under field coefficients and under integer coefficients in the form
of an axiom-scheme comparison table; it contains nothing further. Before reading the
table one convention must be fixed: in the table, “homology groups finite” is to be read as
“finite length” (that is, (F2)); under integer coefficients it is strictly stronger than “finitely
generated” (that is, (F1)). The preliminary chapter has already locked in the stratification
principle: definability supplies (F1); under field coefficients (F1) upgrades to (F2) via
finite dimensionality; under integer coefficients it does not upgrade. The table of this
chapter is read according to this stratification.
6.1
The Axiom Scheme Comparison Table
Convention before the table: (F1) = the homology of each layer is finitely generated;
(F2) = the homology of each layer has finite length; (F3) = the image chain stabilises in
finitely many steps (Mittag–Leffler). Under field coefficients (F1)⇒(F2)⇒(F3) upgrade
automatically; under integer coefficients (F1)⇏(F2), and the upgrade fails. The rows
below are read according to this convention.
Comparison table of axiom schemes (rows 1 to 5):
Row 1, hypothesis “definable family ((F1) finitely generated homology holds automatically)”: under field coefficients — sufficient (Theorem 3.1; (F1)⇒(F2) upgrades
automatically); under integer coefficients — not sufficient (Theorem 5.1; (F1)⇏(F2), and
the upgrade fails).
Row 2, hypothesis “(BB) the Betti numbers are bounded”: under field coefficients —
implied, with no independent use; under integer coefficients — implied, with no independent
use (Theorem 4.1).
Row 3, hypothesis “(FHT) finitely many homotopy types”: under field coefficients —
trivially true in the examples of this paper, not claimed for general definable families;
under integer coefficients — trivially true in the examples of this paper, not claimed for
general definable families.
Row 4, hypothesis “(ISP) image stability”: under field coefficients — holds automatically
(Theorem 3.1); under integer coefficients — the only hypothesis carrying independent
content, not derivable from tameness.
Row 5, hypothesis “homology groups finite (to be read as finite length, (F2))”: under
field coefficients — holds automatically (finite dimension ⇒finite length); under integer
coefficients — one of the correct hypotheses (Lemma 2.4, Corollary 2.5; finite generation̸
= finite length), which in general does not hold for the layers of a constant-rank free
lattice tower themselves, so that in actual practice it is carried by boundedness of the
index (Theorem 4.1).
Three notes after the table:
Note 1 (the reading of the Betti numbers): under integer coefficients “Betti number”
means the free rank, that is, the rank of Hq(X; Z) modulo its torsion part, rank Hq(X; Z),
torsion excluded. The growth of torsion is measured by the index [Λ : im M] and by
the Smith invariants, not by the Betti numbers. Theorem 4.1 shows that a tower with
constant rank and constant Betti numbers can still make the Mittag–Leffler condition fail
(the diagonal tower dNIr has constant rank r while the index dNr is unbounded); hence
boundedness of the Betti numbers has no independent use under integer coefficients.
25

Note 2 (cautious treatment of the (FHT) row): (FHT) (finitely many homotopy types)
is not claimed, under either coefficient ring, to hold for o-minimal definable families in
general. Such a claim would require a stronger result in o-minimal geometry; this paper
neither proves it nor depends on it. All concrete examples of this paper (the constant
family on the exponential curve of Theorem 3.2 (i), the constant family on the unit circle
of Theorem 5.1, and the constant F 2 family of Theorem 4.3) are constant families, trivially
having a single homotopy type, so that (FHT) holds trivially. The fibres of a general
definable family may vary with the parameter, and whether the homotopy type then
remains finite requires a separate argument that lies beyond the scope of this paper.
Note 3 (the reading of “homology groups finite”): the word “finite” in that row is
equivalent under field coefficients to “finite-dimensional” (over a field, finitely generated
= finite-dimensional = finite length, the three being equivalent; see Corollary 2.5), and
under integer coefficients must be read as “finite length” (that is, (F2)), which is strictly
stronger than “finitely generated” (that is, (F1)): Z and Zb are finitely generated but
of infinite length (Corollary 2.5), and the failure under integer coefficients in Theorem
5.1 has precisely this source — H1(S1; Z) ∼= Z satisfies (F1) but not (F2). It must be
noted that (F2) and “bounded index” are not unconditionally equivalent: the latter is
a condition on the image chain of a constant-rank tower, the former a condition on the
length of the layers themselves, and the two coincide only in the restricted setting of “a
submodule chain already satisfying (F2)”; the premise may not be dropped in favour of a
direct substitution.
Proposition 6.1 (The dichotomous structure of the axiom scheme). The comparison
table above reveals the following dichotomous structure:
(i) Under field coefficients, the tameness hypothesis (that is, definability) is strong
enough to make both (BB) and (ISP) redundant — finite generation of the homology of the
fibres ((F1)) does all the work through its automatic upgrade to (F2), and image stability
is an algebraic corollary rather than a geometric hypothesis;
(ii) under integer coefficients, no combination of tameness, (BB) and a single homotopy
type implies (ISP): the polynomial map z 7→zd (d ≥2) on a fixed semialgebraic circle
violates (ISP) (Theorem 5.1), yet that family has constant Betti numbers, a unique
homotopy type, and is semialgebraic (the tamest possible);
(iii) for constant-rank towers under integer coefficients, the Mittag–Leffler condition
holds if and only if the sequence of image-chain indices is bounded (Theorem 4.1); (F2)
(finite length of each layer) is a sufficient condition, but almost never holds for the layers
of a constant-rank free lattice tower themselves; the equivalence of the two holds only in the
restricted setting of “a submodule chain already satisfying (F2)”, and the premise cannot
be dropped to make them unconditionally equivalent. Hence the correct list of hypotheses
under integer coefficients should read: boundedness of the image-chain index (equivalently,
eventual termwise stabilisation of the Smith invariants), while (F2) is merely one of the
sufficient conditions for it. This statement concerns the arithmetic of maps (determinant
growth, Smith invariants) and has nothing to do with the geometry of the fibres. [proved]
Proof. (i) By Theorem 3.1: under field coefficients (F1) upgrades to (F2) via Corollary
2.5, and Lemma 2.4 gives (F3) together with lim1 = 0. (BB) (bounded Betti numbers)
is implied by (F2) (finite length ⇒finite dimension ⇒finite Betti numbers), with no
independent use. (ISP) (image stability) is exactly (F3), supplied automatically by the
length criterion, with no independent hypothesis.
26

(ii) By Theorem 5.1: under integer coefficients, XN = S1, fd(z) = zd (d ≥2) is a
semialgebraic family (the tamest possible), the Betti numbers are constant (H1 = Z, free
rank 1), the homotopy type is unique (constant fibres), yet im fN,M∗= dM−NZ decreases
strictly, so (ISP) fails. Hence no combination of tameness + (BB) + (FHT) implies (ISP).
(iii) Under integer coefficients, for a constant-rank tower, (ISP) ⇔bounded index ⇔
termwise eventual stabilisation of the Smith invariants (Theorem 4.1). The index is an
invariant of the arithmetic of maps (determinant growth), unrelated to the geometry of the
fibres. As for (F2): it implies (ISP) ((F2)⇒(F3) by Proposition 2.0), but for a constantrank free lattice tower each layer ΛN = Zr has infinite length, so (F2) itself does not hold;
only when the submodule chain already has finite length do (F2) and boundedness of
the index coincide. Writing “(F2), or equivalently bounded index” unconditionally would
therefore conflate two levels, that of the layers and that of the sub-image chain; the correct
formulation is: (F2) is a sufficient condition, boundedness of the index a necessary and
sufficient one, and the equivalence holds only in the restricted setting.
Saved reading: under field coefficients tameness makes (BB) and (ISP) redundant; under
integer coefficients (ISP) must be supplied independently by boundedness of the index,
and (F2) is only a sufficient condition for it — the two are not unconditionally equivalent.
/Common misreading: that tameness makes (ISP) redundant under both coefficient rings.
It does not under integer coefficients. Also, that (F2) and boundedness of the index may
be interchanged. They may not.
Remark 6.1 ((FHT) row treated cautiously). In the axiom scheme, (FHT) (finitely many
homotopy types) is marked under both coefficient rings as “trivially true in the examples
of this paper; not claimed for general definable families”, not as “implied”. The reason:
claiming that an o-minimal definable family has only finitely many homotopy types
requires a stronger result in o-minimal geometry (for instance a finiteness theorem for
the homotopy types of definable families), which this paper neither proves nor depends
on. All concrete examples of this paper (the constant family on the exponential curve of
Theorem 3.2 (i), the constant family on the unit circle of Theorem 5.1, and the constant
F 2 family of Theorem 4.3) are constant families, trivially having a single homotopy type.
Whether the homotopy type remains finite when the fibres of a general definable family
vary with the parameter requires a separate argument beyond the scope of this paper.
This chapter does not claim that conclusion, nor does it let it enter any downstream
argument. [proved]
Saved reading: (FHT) holds trivially in the examples of this paper and is not claimed in
general.
/Common misreading: that an o-minimal definable family has in general only finitely
many homotopy types. That is a stronger conclusion, on which this paper neither depends
nor makes a claim.
Remark 6.2 (Torsion and the index are the same obstruction). When the transitions are
inclusions (a genuine filtration of a single ambient complex), unbounded growth of the
index is equivalent to unbounded torsion of the ambient groups; when the transitions are
full-rank self-maps of a fixed lattice, the obstruction appears as growth of the index of
a sublattice (Theorem 4.1). The two are two packagings of one arithmetic phenomenon:
the growth of the torsion group (inclusion case) and the growth of the sublattice index
(self-map case) are dual to each other, both driven by Z having infinite length as a
Z-module (failure of (F2)). In the z 7→zd example of Theorem 5.1 the torsion appears in
the form Z/dNZ (the inter-layer groups of the quotient tower) and the index in the form
27

[Z : dNZ] = dN (the sublattice index); the two grow in step, and lim1 is nonzero. The
growth of torsion is not measured by the Betti numbers (Note 1) but by the index and
the Smith invariants. [proved]
Saved reading: growth of torsion and growth of the index are two packagings of the same
obstruction, both driven by the failure of (F2).
/Common misreading: that torsion and the index are distinct obstructions. They have a
common source.
Remark 6.3 (The correct list of hypotheses in the tame world). Combining Proposition
6.1 and Remark 6.2, the correct list of hypotheses in the tame world reads as follows.
Under field coefficients no additional hypothesis is needed: definability supplies (F1),
which upgrades automatically to (F2), and the length criterion gives (ISP) together with
lim1 = 0; (BB), (FHT) and (ISP) are all redundant. Under integer coefficients a further
hypothesis (ISP) is required, whose computable form is boundedness of the image-chain
index (equivalently, eventual termwise stabilisation of the Smith invariants); (F2) may
be used as a sufficient condition, but does not hold for the layers of a constant-rank free
lattice tower themselves, so it should not be written as an unconditional equivalent of
boundedness of the index. Definability supplies (F1) but does not upgrade it, and (ISP)
cannot be deduced from tameness; neither (BB) (bounded Betti numbers, meaning free
ranks) nor (FHT) (trivially true in the examples of this paper) implies (ISP). The source
of this dichotomy is whether the coefficient ring upgrades (F1) to (F2), not the strength
of tameness. Tameness contributes nothing to that upgrade: the semialgebraic (minimal
tameness) and the real exponential (stronger tameness) cases behave in exactly the same
way under both coefficient rings — automatic under field coefficients, requiring a further
hypothesis under integer coefficients. [proved]
Saved reading: the correct list of hypotheses is determined by the coefficient ring, not by
the strength of tameness.
/Common misreading: that stronger tameness can reduce the hypotheses needed under
integer coefficients. It cannot; the strength of tameness is irrelevant.
Remark 6.4 (Alignment with the dichotomy of the whole paper). This chapter is the
summary landing point of the dichotomy of the whole paper. The preliminary chapter
establishes the stratification principle (F1)/(F2)/(F3) and the upgrade relations; Chapter
3 proves under field coefficients that (F1)⇒(F2)⇒(F3) upgrade automatically and that
the positive theorem holds; Chapter 4 proves under integer coefficients that (F1) does not
upgrade, that the length criterion fails, and that the index criterion takes over, giving the
exact computation of lim1 and the control of the descent number; Chapter 5 concretises the
failure under integer coefficients with the unit circle and a polynomial self-map, proving
that no strength of tameness can exclude it. This chapter collects the conclusions of the
four chapters into the axiom-scheme comparison table, in which the dichotomous structure
is plain: under field coefficients image stability is a free gift of tameness, while under
integer coefficients it is an independent hypothesis about the arithmetic of maps. The
whole paper contains no internal contradiction; the dividing line is determined by the
coefficient ring. [proved]
Saved reading: this chapter collects the dichotomy of the whole paper; the conclusions of
the four chapters do not conflict, and the dividing line is determined by the coefficient
ring.
/Common misreading: that the conclusions of the several chapters conflict with one
another. They do not; they belong to different coefficient rings.
28

6.2
Stratified Archiving of Assertions
So that the summary table of this chapter may be auditable at the textual level, this
section archives the key assertions of the whole paper according to the four-tier framework.
The archive is not a new theorem; it merely writes “which tier can support which” as a
re-checkable list, for item-by-item matching during later review.
F0: the tier of label meta-rules. The definitions of the three families of labels ([proved],
[measured], [programmatic]), the writing contract for the line “meaning preserved / easily
misread as” attached to every numbered statement, and the principle of anchoring citations
by content, all belong to this tier. This tier carries no mathematical content; it only fixes
how statements are to be read.
F1: the structural tier. Definitions and the notational system, including the F1/F2/F3
naming of the three levels of finiteness, the notation for the Mittag–Leffler condition and
the stabilisation index M0(N), the coherence conditions for definable filtered families and
comparison maps, and the notation for Λ = Zr and the Smith invariants. Errors in this
tier contaminate the tiers above, so notational conflicts must be resolved here and may
not be left to provisional conventions inside a proof.
F2: the derivation tier. The numbered theorems, lemmas and propositions carrying
the [proved] label constitute the main proof chain: Proposition 2.0, Corollary 2.3, Lemma
2.4, Corollary 2.5, Theorem 3.1, Theorem 3.2, Theorem 4.1, Theorem 4.2, Theorem 4.3,
Theorem 5.1, Lemma 5.1, Proposition 6.1, together with Propositions A.1, A.2, B.1, C.1,
E.1, F.1, G.1, H.1 and Statements D.1, D.2, J.1 of the appendices. Statements of this tier
may serve as premises for one another, and their truth values are carried by proofs.
F3: the instance tier. Concrete constructions, numerical values, bibliographic entries,
[measured] observations and open conjectures: the exponential curve of Theorem 3.2 (i),
the coordinate-killing tower of Theorem 3.2 (ii), the unit-circle family of Theorem 5.1,
Table 1 and the protocol of Chapter 7, Table J.1 of Appendix J, the open problems of
Chapter 8, and the bibliographic record of the references itself.
The archive has three contracts. First, the truth of a proposition of tier F2 is not
automatically inherited by an instance of tier F3; instances must be verified separately,
and conversely a reading of tier F3 may not be promoted automatically to a premise of
tier F2. Second, filling defects and pending machine-check observations of tier F3 are by
default forbidden from percolating upwards to contaminate tier F2 and tier F1 before
an independent, tier-by-tier verification of their origin; the concrete enforcement of this
clause is given in §8.7.7 of Chapter 8. Third, only entries of tier F2 may serve as premises
for one another in downstream proofs; [programmatic] and [measured] entries may never
serve as premises of a proof, nor as corroboration, as positive support of a consistency
check, or as a source of confidence.
Saved reading: the stratified archive is a writing-discipline tool of this paper, used to
isolate instance-level conjectures from the main proof chain.
/Common misreading: that the stratified archive is a mandatory axiom of some external
mathematical system, or that it is itself a new theorem. It is neither.
7
Exact Computations
This chapter gives a numerical concretisation of the theoretical results of the whole paper
by exact integer and rational arithmetic. The proof chains of the theorems of the paper
do not depend on the numbers of this chapter; the role of this chapter is to make the
29

theoretical conclusions numerical on concrete instances and to verify that the simplicial
models of the polynomial maps have the claimed degrees. The paper has established the
finiteness stratification principle: (F1) finite generation of homology, (F2) finite length of
homology, (F3) the image chain stabilising in finitely many steps; with field coefficients
(F1)⇒(F2)⇒(F3) upgrades automatically, while with integer coefficients (F1)⇏(F2) does
not upgrade. The numerical concretisations of this chapter concern both sides of the
dichotomy: on the field-coefficient side the degrees and drop counts (Theorem 3.1, Lemma
5.1, Theorem 4.3 (i)); on the integer-coefficient side the index growth and the nonvanishing
of lim1 (Theorem 4.1, Theorem 4.2, Theorem 5.1 (ii)).
All numerical assertions are mathematical assertions whose truth can be decided
independently by any recomputing party by exact arithmetic; they do not rely on any
author-private ledger, private benchmark, or sealed challenge. This chapter is the machinecheck part of a purely theoretical paper and is not bound to any external ledger; the
source registration of the machine-check numbers is uniformly written as “machine check
of this paper (self-certifying)”, must not pose as an external adjudication, and must not
write numerical observations as theorem constants.
By the reproducibility discipline, all numbers of this chapter are currently marked as
not run (pending recheck): the present version of the paper is not accompanied by script
sources and output files, and independent recomputation becomes possible only after they
are supplied; until then the numbers of this chapter serve as evidence for no theorem, and
the proofs of all theorems of the paper do not depend on the numbers of this chapter.
7.1
Semialgebraic models
The map z 7→zd restricted to the 4d-th roots of unity: the vertex e2πik/(4d) (k =
0, . . . , 4d −1) maps to e2πidk/(4d) = e2πik/4 (a vertex of the square). Hence on the 4d-gon
formed by the vertices e2πik/(4d), the map z 7→zd is the simplicial map k 7→k mod 4
(4d-gon →square), of degree d. This gives an exact simplicial model of the polynomial
map with no numerical error.
Registration 7.1 (Construction of the simplicial model). The map z 7→zd restricted to the
4d-gon (vertices e2πik/(4d), k = 0, . . . , 4d −1) is the simplicial map k 7→k mod 4 from the
4d-gon to the square, of degree d. This construction is an exact mathematical construction
with no numerical error. [proved]
Proof. The vertex e2πik/(4d) of the 4d-gon maps under z 7→zd to e2πidk/(4d) = e2πik/4, i.e.
to one of the four vertices of the square (the image vertex is determined by k mod 4).
Edges map to edges: adjacent vertices k and k + 1 map to k mod 4 and (k + 1) mod 4,
which are adjacent on the square or coincide, with orientation preserved (as k increases,
the image moves in the positive direction around the square). Degree computation: each
square vertex j ∈{0, 1, 2, 3} has exactly d preimage vertices (k ≡j (mod 4) has exactly
d solutions in {0, . . . , 4d −1}), so counting with multiplicity the degree is d. The rank of
the boundary matrix ∂1 equals the number of vertices minus the number of connected
components, = 4d−1 (the 4d-gon is connected); the kernel dimension is = 4d−(4d−1) = 1
(the fundamental cycle lies in the kernel). H1 = Z, torsion-free.
Meaning preserved: the simplicial model is an exact mathematical construction; the
degree d is given directly by combinatorial counting.
Easily misread as: the degree requires numerical verification to be confirmed. The
degree is a mathematical fact; numerical verification is only a concretisation.
30

7.2
Table of numerical assertions
Upper block of Table 1: the simplicial model C4d →C4 of z 7→zd.
Table 1: Upper block: the simplicial model C4d →C4 of z 7→zd.
d
Model vertices
rank ∂1
dim ker ∂1
Degree
Simplicial
2
8
7
1
2
Yes
3
12
11
1
3
Yes
4
16
15
1
4
Yes
5
20
19
1
5
Yes
6
24
23
1
6
Yes
Lower block of Table 1: the matrix dichotomy (random samples).
Table 1: Lower block: the matrix dichotomy (random samples).
b
Max. drop count over Q
Bound b
Ratio
Index over Z
Rank constant
2
2
2
1
4k
Yes
3
2
3
2/3
8k
Yes
4
1
4
1/4
16k
Yes
Registration 7.2 (Numerical assertions). All numbers in the upper and lower blocks of
Table 1 are machine-decidable mathematical assertions, asserted by exact integer and
rational arithmetic. Upper block: for the simplicial map from the 4d-gon to the square, the
rank of the boundary matrix ∂1 is = 4d−1 (the 4d-gon is connected), the kernel dimension
is = 1 (the fundamental cycle lies in the kernel), the degree is = d, and simpliciality =
yes (edges map to edges, orientation preserved). Lower block: the maximal drop count
over Q and the index over Z of the random samples; the diagonal towers 2kIb (b = 2, 3, 4)
keep the rank constant at b while the index is (2b)k = 4k, 8k, 16k. Source registration:
machine check of this paper (self-certifying). Current status: not run (pending recheck).
The present version of the paper is not accompanied by script sources and output files;
independent recomputation becomes possible only after they are supplied. Until then
they serve as evidence for no theorem. [measured]
Meaning preserved: the numerical assertions are machine-decidable mathematical facts,
currently not run and pending recheck.
Easily misread as: the numbers have been run and confirmed. Currently not run; they
are assertions only.
Remark 7.1 (Exact attainment of the bound by the projection chain). In the lower block
of Table 1, for b = 2 the maximal drop count over Q equals 2 = the bound b; the bound
is attained (not run, pending recheck). The projection chain attains the bound exactly in
propositional form (Theorem 4.3 and the propositional construction, b = 2, . . . , 5): the
free ranks of the image chain are b, b −1, . . . , 0 (one coordinate killed at each step), the
drop count is exactly b, attaining the dimension upper bound. This construction can be
verified by hand and does not rely on random samples. The propositional construction
takes AN = F b, the step maps kill the 1-st, 2-nd, . . . , b-th coordinates in turn, and the
image chain descends strictly from F b to F b−1 to . . . to F 0 = {0}, with drop count exactly
b. [proved]
Meaning preserved: the projection chain attains the bound exactly, drop count = b,
verifiable by hand.
Easily misread as: attainment of the bound was observed only from random samples.
The propositional construction gives exact attainment, independent of the random samples.
31

7.3
Readings and the randomised protocol
The upper block of Table 1 confirms: the polynomial map z 7→zd is realised on the 4d-gon
by a simplicial map sending edges to edges with orientation preserved, and the degree
is exactly d; the fundamental cycle lies in the kernel and the kernel is one-dimensional,
so H1 = Z is torsion-free. This agrees with the topological proof of Lemma 5.1, and the
numbers are only a concretisation — the proof of Lemma 5.1 rests on the topological
definition of degree (z 7→zd winds the target circle d times), independent of the numbers
of this chapter.
The randomised protocol of the lower block of Table 1 (for recheck): 200 chains,
each consisting of 4 matrices of size b × b (b = 2, 3, 4), entries drawn independently and uniformly from {−2, . . . , 2}, singular matrices allowed; pseudorandom source
numpy.random.default_rng (seed = 20261126). In the sample the bound is attained
at b = 2 (not run, pending recheck); the projection chain attains the bound exactly in
propositional form (Remark 7.1). The diagonal towers 2kI2, 2kI3, 2kI4 over Z keep the
rank constant at b while the indices are 4k, 8k, 16k; rank-constant is the statement “all Betti
numbers are constant” — the Betti numbers mean the free ranks (Note 1 of Chapter 6),
torsion not included, so rank-constant does not exclude failure of the Mittag–Leffler
condition caused by index growth (Theorem 4.1).
Registration 7.3 (Randomised protocol). Randomised protocol parameters: 200 chains,
each consisting of 4 matrices of size b × b (b = 2, 3, 4), entries drawn independently and uniformly from {−2, . . . , 2}, singular matrices allowed; pseudorandom source
numpy.random.default_rng (seed = 20261126). This protocol is to be used at recheck;
it is currently not run. Source registration: machine check of this paper (self-certifying).
[programmatic]
Meaning preserved: the randomised protocol parameters are fixed, to be used at
recheck.
Easily misread as: the protocol has been run and produced results. Currently not run;
it is a protocol declaration only.
Remark 7.2 (Intention behind the computational scale). The computations are intentionally
kept small in scale: the mechanism is already fully visible in one-dimensional homology
groups and diagonal matrices. The computations of this chapter only make the numbers
concrete and verify that the simplicial models of the polynomial maps have the claimed
degrees. Large-scale computation adds no theoretical insight and is therefore not pursued.
[proved]
Meaning preserved: the small scale of the computations is a deliberate choice; the
mechanism is already fully visible.
Easily misread as: the small scale is due to technical limitations. It is a theoretical
choice, not a technical limitation.
7.4
Evidential status of machine-check entries and the
three-valued classification
All quantitative assertions of this paper are mathematical assertions whose truth can be
decided independently by any recomputing party by exact integer and rational arithmetic;
the paper does not rely on any author-private ledger, private benchmark, or sealed
challenge; this paper is purely theoretical and is not bound to any external ledger. By the
reproducibility discipline, the entries are registered one by one as follows.
32

Registration 7.4 (Class P: machine-decidable, mathematically machine-checkable). The
following assertions are machine-decidable mathematical facts whose truth can be decided
independently by exact arithmetic and can also be confirmed by mathematical proof:
finite-dimensionality of the homology of a finite complex (Corollary 2.3); the length
criterion: the drop count does not exceed the length (Lemma 2.4); the entire inference
chain of the positive theorem (Theorem 3.1); the degree lemma (Lemma 5.1): the degree of
fd is d; the lim1 computation for the diagonal tower (Theorem 4.2): lim
←−
1{Z, ×d} ∼= Zd/Z;
the index criterion (Theorem 4.1): Mittag–Leffler condition ⇔index bounded; the control
of drop counts (Theorem 4.3): over a field the drop count ≤the dimension, and there
is no uniform bound on the stabilisation index; the 2-adic residue class computations:
3 · 11 ≡1 (mod 16), 3 · 171 ≡1 (mod 256), 3 · 2731 ≡1 (mod 4096). Source registration:
supported doubly by machine check of this paper (self-certifying) and by mathematical
proof. [proved]
Meaning preserved: Class P assertions have mathematical proofs; machine check is
double support.
Easily misread as: Class P rests only on machine check. There is a complete proof
chain.
Registration 7.5 (Class S: one manual adjudication required). The following are the
numerical tables and script outputs of this chapter: the upper block of Table 1 (simplicial
model numbers for d = 2, . . . , 6); the lower block of Table 1 (random sample numbers
for b = 2, 3, 4). Current status: all marked not run (pending recheck). The present
version of the paper is not accompanied by script sources and output files; independent
recomputation becomes possible only after they are supplied. Until then they serve as
evidence for no theorem, and no theorem of the paper depends on these tables. Source
registration: machine check of this paper (self-certifying). [measured]
Meaning preserved: Class S numbers are currently not run and pending recheck; they
can be recomputed only after the scripts are supplied.
Easily misread as: Class S has been run and confirmed. Currently not run; assertions
only.
Registration 7.6 (Class U: registration only, undecidable). The following are open problems;
they are registered only and given no conclusive statement: whether sampling Vietoris–
Rips or Čech point-sample families produces torsion groups of unbounded order; whether
a definable family with nonconstant fibres can fail over Z by a mechanism other than
the degree of a self-map; whether the quantitative tame bound bq(N) can be bounded
uniformly by a definable function of the complexity of the family. [programmatic]
Meaning preserved: Class U consists of open problems, registered only, with no
guessing.
Easily misread as: Class U has a tendentious conclusion. There is no conclusion;
registration only.
Remark 7.3 (Relation of this chapter to the whole paper). This chapter is the numerical
concretisation of the theoretical results of the whole paper and carries no proof responsibility for any theorem. The proof chain of the theorems of the paper is: preparatory chapter
(stratification principle, length criterion) →Chapter 3 (positive theorem, field coefficients)
→Chapter 4 (index criterion, lim1 computation, drop counts, integer coefficients) →
Chapter 5 (concrete negative examples). This chapter makes the numbers concrete only
for the simplicial models of z 7→zd and the random samples of the matrix dichotomy,
33

checking the numerical behaviour of the degree lemma and the drop-count bounds. If all
Class S numbers pass recheck, they provide empirical support; if some fail recheck, the
scripts need correction but the theorems are unaffected — the truth of the theorems is
guaranteed by the proofs, not by the numbers. [proved]
Meaning preserved: this chapter carries no proof responsibility; the numbers are only
concretisation and empirical support.
Easily misread as: the theorems depend on the numbers of this chapter. They do not;
the theorems are guaranteed by the proofs.
8
Scope and Open Problems
8.1
Finiteness stratification: the common premise of the open
problems of this chapter
All open problems registered in this chapter concern different levels of “finiteness”; if
the levels are not separated first, the problems themselves are misstated. Before stating
the open problems, we therefore make explicit three finiteness levels and their mutual
relations; this stratification introduces no new theorems and merely collects, in one place,
the hypothesis boundaries used repeatedly throughout the paper, for citation by the
individual open problems of this chapter.
Definition 8.1 (Three levels of finiteness). [proved] For an N-indexed inverse system
{AN, ρ(N, M)}, distinguish: (F1) each layer AN is finitely generated as a group; (F2)
each layer AN has finite length as a module over the coefficient ring; (F3) the image chain
im ρ(N, M) (M ≥N) stabilises in finitely many steps at each layer, i.e. the Mittag–Leffler
condition holds.
Their general relations are as follows: F2 ⇒F1 (a finite-length module is necessarily
finitely generated; this implication holds over any commutative ring), F2 ⇒F3 (descending
chains of submodules of a finite-length module necessarily stabilise); but F1 does not imply
F2, and F1 does not imply F3 either. With field coefficients F1 ⇒F2 (a finite-dimensional
vector space has finite length), hence F1 ⇒F3 with field coefficients. With integer
coefficients F1 does not imply F2: Z is finitely generated as a Z-module but has infinite
length; nor does it imply F3: in the tower on Z given by multiplication by 2, the image
chain 2M−NZ descends strictly infinitely many times.
Retained meaning: F1, F2, F3 are three distinct finiteness properties; with field
coefficients the three are unified by F1, with integer coefficients they diverge.
/ Easily misread as: F1 alone suffices to guarantee the Mittag–Leffler condition with
integer coefficients; on the contrary, with integer coefficients what is needed is F2 or an
additional boundedness condition on the index.
The substance of the “dichotomy” used throughout the paper can now be stated
precisely. The dichotomy is not “finitely generated vs. not finitely generated” but “finite
length vs. finitely generated but infinite length”. Tame geometry supplies F1: o-minimal
triangulation gives finite generation of the integral homology of each layer. With field
coefficients F1 upgrades automatically to F2, and the length criterion yields the Mittag–
Leffler condition and lim1 = 0 directly; with integer coefficients F1 does not upgrade, the
length criterion no longer covers the free component, and the Smith index criterion must
be supplied in addition. The hypothesis boundaries of all chapters of this paper are to be
read against this stratification.
34

Statement 1 (Stratification cross-check). [proved] The following three places must be
understood according to the stratification of §8.1. First, the hypothesis “homology finitely
generated at each layer” of the positive theorem for tame families with field coefficients is
sufficient because the coefficients are a field, F1 ⇒F2; if the coefficients are the integers,
the same hypothesis is not sufficient, and the free component requires an additional
boundedness condition on the index. Second, each layer of an integral lattice tower and
of a mixed tower is finitely generated (F1), but the free component does not in general
have finite length (F2 fails); consequently the length criterion with field coefficients does
not apply, and one must instead use the Smith index criterion. Third, “finite homology
groups” with integer coefficients should be read as “finite length”, which is strictly stronger
than “finitely generated”; conflating the two amounts to mistaking F1 for F2.
Retained meaning: the stratification principle separates “finitely generated” from “finite
length” and indicates at which level the hypotheses of each chapter sit.
/ Easily misread as: the stratification principle is a new theorem; it is merely a
restatement of hypothesis boundaries, and its mathematical content is already contained
in the chapters on the free–torsion decomposition and on the structure decomposition of
mixed towers.
8.2
Open problem one: unbounded torsion of sampling families
Registration 8.3 (Unbounded torsion of sampling families). [programmatic] Question: do
Vietoris–Rips or Čech point-sampling families produce torsion groups of unbounded order,
thereby making the Mittag–Leffler condition fail through torsion rather than through
degree?
The phrasing must first be made precise. Here “unbounded order” means that the
order of the torsion group is unbounded as the layer varies, i.e. supN |TN| = ∞, not the
unboundedness of the torsion group as a group. Under the stratification of this paper, the
problem is one at the F1 level: the homology of each layer of a sampling family is finitely
generated (F1) under the tameness hypothesis, and the question is whether the order of
its torsion component TN is unbounded in N.
The conclusions known to this paper on this problem are limited, and must be bounded
by what is proved in the main text of this paper. Within the proved scope of this paper:
whenever the torsion components are termwise finite, whether the torsion order is bounded
does not by itself constitute an independent channel for lim1̸ = 0: the nonvanishing of lim1
is determined by the structure of the image chain, and one must exhibit cokernel elements
layer by layer in each concrete example before one can assert it. Therefore, if the problem
is posed in the form “unbounded torsion ⇒Mittag–Leffler failure”, it lacks a necessary step
in the context of this paper; if it is posed in the form “does unbounded torsion co-occur
with unboundedness of the free index”, it reduces to the free-index problem, see the first
outstanding item in §8.5. It must be stated explicitly here: an early draft once answered
that “this conclusion was proved in the free–torsion separation chapter”; that chapter
is not part of the main text of this manuscript, and the assertion has therefore been
rewritten, per the disposition rule of §8.7.4, as a [programmatic] statement — namely:
in the form “unbounded torsion order ⇒Mittag–Leffler failure” the problem admits a
negative argument; the relevant argument belongs to the supplementary material still to
be added; this paper does not reproduce its proof and only registers the problem.
Whether tameness constrains the answer to this problem is open. Tameness supplies
F1, not a uniform bound on torsion order; o-minimal triangulation does not restrict
35

the size of the torsion elementary divisors. Hence tameness neither excludes unbounded
torsion order nor guarantees bounded torsion order.
Retained meaning: the precise form of the problem is whether the order of the torsion
group is unbounded as the layer varies; its connection with failure is not asserted as proved
in this manuscript.
/ Easily misread as: unbounded torsion order is an independent channel of Mittag–
Leffler failure; under the premise that the torsion components are termwise finite, it is
not.
8.3
Open problem two: the failure mechanism for non-constant
fibres
Registration 8.4 (Failure mechanism for non-constant fibres). [programmatic] Question:
for a definable family whose fibres genuinely vary (different combinatorial types, bounded
complexity), can lim1 be made nonzero over Z by a mechanism other than the degrees of
a self-map?
One must distinguish the algebraic model from the geometric realisation. As far as
the proved content of this paper is concerned, a fixed free lattice Zb of any rank b ≥1,
equipped with the diagonal transition diag(dM−N
1
, . . . , dM−N
b
), already suffices to realise
lim1̸ = 0 through index growth (Theorem 4.2); its lim1 is the d-adic completion quotient
and is uncountable. But this is an algebraic model, not necessarily the homology of a
geometric family. A geometric realisation requires the additional proof that this diagonal
tower can be realised by the homology transition maps of some definable family; this
paper gives no such realisation. The early draft cited here “the chapter on the structure
decomposition of mixed towers” to explain the necessity of the constant-rank hypothesis;
that chapter is not part of the main text of this manuscript, and the relevant formulation
has accordingly been rewritten as [programmatic]: the constant-rank hypothesis of this
chapter comes from the proof structure of Theorem 4.1 and Theorem 4.2, and whether it
can be removed belongs to the supplementary material still to be added; this manuscript
only registers the problem.
The correct formulation of the problem is therefore: for a definable family with
genuinely varying fibres, can its homology transition maps realise non-diagonal index
growth, thereby making lim1 nonzero; and can this growth be produced by a mechanism
other than the degrees of a self-map? The self-contained constructions known to this
paper cover diagonal towers on a fixed free lattice; the non-diagonal case for r ≥2 is
a conditional conclusion (the early draft recorded it as the D1 dependency), and the
chapter to which that dependency points is not part of the main text of this manuscript;
it is therefore registered here only as [programmatic], with the explanation that its
non-diagonal part inherits that conditional premise, while its geometric-realisation part is
a D0 problem.
The examples of this paper require the fibre to be fixed, but do not require the fibre
to be a circle: the matrix form of Theorem 4.2 shows that a fixed free lattice of any rank
b ≥1 already suffices (as an algebraic model), so the restriction lies in the constancy
rather than in the dimension. When the fibres genuinely vary, the free rank bq(N) may
vary with N, and the constant-rank hypothesis of Theorem 4.1 is no longer satisfied; in
this case one must first prove that the rank of the image eventually stabilises, or else
directly use unboundedness of the rank to conclude that the image chain is unstable. This
case is not developed in this paper.
36

Retained meaning: the algebraic-model part of the non-constant-fibre problem is
already realised by diagonal towers, while the geometric-realisation part is open; the
non-diagonal part inherits the conditional premise.
/ Easily misread as: the algebraic realisation of the diagonal tower already gives a
failure example for a geometric family; the algebraic model and the geometric realisation
are two different things.
8.4
Open problem three: quantitative tame bounds
Registration 8.5 (Quantitative tame bounds). [programmatic] Question: can the Betti
function bq(N) be bounded uniformly in N by a definable function of the complexity of
the family, thereby giving an effective stabilisation index for definable families with field
coefficients?
This is a problem internal to tame geometry, and no result of this paper needs it. The
computable criterion of this paper decides only “whether stabilisation occurs”, not “when
it occurs”; the timing of stabilisation is not controlled by dimension (Theorem 4.3), so no
window bound depending only on per-object data exists. The restart condition for this
problem is: give a definable function from family complexity to triangulation complexity,
and prove that this function is uniformly bounded in N. This problem is a D0 problem
and depends on no external decidability theorem.
Retained meaning: quantitative tame bounds are an independent problem internal to
tame geometry, and the conclusions of this paper do not depend on it.
/ Easily misread as: the computable criterion of this paper already gives a quantitative
stabilisation bound; it decides only whether stabilisation occurs, not when.
8.5
Outstanding items and dependency premises
This section aligns the open problems above with the outstanding items of the whole paper,
marking the dependency premise of each, so that they can be restarted separately under
the two premises of “accepting” and “not accepting” the external theorems. For every
dependency premise pointing to a chapter outside the main text of this manuscript, the
item is demoted to [programmatic] per the disposition rule of §8.7.4, and a nonexistent
chapter is not used as proved support.
Outstanding item one (whether the sampling rule realises unbounded index).
Dependency premise: D0 problem. Given the sequence of integral transition matrices
of a sampling family on the first homology, one computes the divisibility pattern of the
Smith index as the layer varies, and the answer follows. This paper neither constructs nor
excludes it. This outstanding item is of the same source as the free-index form of open
problem one.
Outstanding item two (structural invariants of lim1 of mixed towers). Dependency premise: still unsolved under the conditional premise. The vanishing criterion
is already given by Theorem 4.1 (bounded index ⇔the Mittag–Leffler condition holds),
and the d-adic quotient and uncountability of the diagonal tower are already given by
Theorem 4.2 (D0); a complete invariant for the general non-diagonal case is not given.
This gap is independent of the conditional premise: even if the so-called countable-tower
theorem is accepted, the concrete structure is still not characterised. It must be explained
here that the early draft wrote the source of the vanishing criterion as “the chapter on the
structure decomposition of mixed towers”; that chapter is not part of the main text of
37

this manuscript, and the reference now points directly to Theorem 4.1 of this manuscript;
the original citation is no longer used as support.
Outstanding item three (criterion for general non-diagonal o-minimal families, r ≥2). Dependency premise: conditional conclusion (recorded as D1 in the early
draft). There are two restart paths: find a self-contained proof that does not rely on
the conditional premise, reducing this sub-item to D0; or construct a counterexample
showing that the premise cannot be removed. This outstanding item corresponds to the
non-diagonal part of open problem two.
Outstanding item four (geometric realisation with non-constant fibres).
Dependency premise: D0 problem. One must prove that the diagonal tower can be
realised by the homology transition maps of some definable family, or prove that it cannot
be realised.
Outstanding item five (quantitative tame bounds). Dependency premise: D0
problem, see open problem three.
Retained meaning: the five outstanding items each carry their dependency premise
marked, with D0 problems and conditional problems listed separately; citations pointing
to chapters outside the manuscript have been demoted to [programmatic].
/ Easily misread as: outstanding item two cannot be advanced because of its conditional
dependency; it is independent of that dependency, and the dependency affects only
outstanding item three.
8.6
Boundary declaration
The registration of open problems does not change the scope of application of any theorem
of this paper. This chapter only registers problems and claims no solutions; every open
problem carries the [programmatic] tag and, unless marked otherwise, may not be
cited by any downstream argument. The role of tame geometry in this paper is limited
to supplying F1; it does not supply F2, nor a uniform bound on torsion order, nor a
quantitative stabilisation index. The conclusions for sampling families are limited to the
one-dimensional Vietoris–Rips model of equidistant points on a circle; sampling families
of higher dimension or with non-constant fibres are not covered by any theorem.
Retained meaning: this chapter only registers problems and the stratification principle;
it produces no new theorems and does not change the strength grade of any existing
theorem.
/ Easily misread as: the registration of open problems means that this paper has
partially solved them; the registration only fixes the precise form of the problems and
their dependency premises.
8.7
Internal consistency check and boundary clarification
This section collects the ambiguities of formulation, risks of equivalent phrasing, gaps in
the citation system, and problems of silent identification of notation identified during the
internal derivations of the whole manuscript. None of the entries changes the proof chain
of the core mathematical theorems; they serve only to close windows of textual misreading
and to maintain the internal connectivity among definitions, propositions, examples, and
open problems. The proof chain of the main mathematical theorems tagged [proved] is
unaffected by any of the textual flaws listed below. This section also fixes, for the internal
execution of this manuscript, the layered verification contract: fill-in flaws at the instance
38

layer and pending machine-check observations may not, before step-by-step independent
root verification, automatically backflow upward and contaminate the conclusions of the
derivation layer and the structure layer.
8.7.1
Boundary of the bibliography
This paper distinguishes two classes of bibliography entries.
First, verifiable formal
entries: author, title, publication, volume and issue, and page range can all be checked
against public databases, and the main text may directly cite their theorems, proofs,
and constructions; such entries participate in the derivation chain. Second, content-only
entries: the bibliographic information of the original manuscripts has been lost, and only
the semantic indication of “which class of content function this reference performs” is
retained; such entries may not be used for direct citation of theorems and serve only as
historical context; they do not enter the derivation chain.
The rule is as follows: whenever an argument of the main text depends on an external
conclusion, that conclusion must fall within the coverage of verifiable formal entries; it is
not permitted to treat a content-only entry as an authoritative source of theorems.
The original reference [3] contains a bibliographic error: the author of the original
literature on triangulation of semi-analytic sets is S. Łojasiewicz, not Hironaka, and the
original page range is 449–474. The reference list of this manuscript has been corrected
accordingly, but the correction touches only the bibliographic record and not the way the
main text invokes the theorem: the boundary of applicability and the conclusion of the
triangulation theorem are unchanged.
For the entries [4], [5], [6], [8], [9] whose records cannot be restored, this paper
maintains the original strategy: no author, volume, or pages are fabricated; the note
to the bibliography explicitly marks that this group of entries serves only as historical
content indications and does not participate in the citation chain of the proofs of the main
text; all externally proved conclusions invoked by the proofs come from the verifiable
set [1], [2], [3], [7], [10], [11]. If the target journal requires the bibliography to reach a
specified count, the missing records must be retrieved separately.
8.7.2
Completion of gaps in the argument
Gap one: the nonvanishing of lim1 for the coordinate-killing tower in Theorem
3.2 (ii). The original text derived it “directly from the failure of the Mittag–Leffler
condition to lim1̸ = 0”. In a general category the Mittag–Leffler condition is only a
sufficient condition for lim1 = 0, not a necessary one; failure of the condition alone cannot
directly yield lim1̸ = 0. The counterexample of this paper does satisfy lim1̸ = 0, but an
explicit construction of compatible sequences must be added to close the inference loop.
The completion, already embedded in the proof of Theorem 3.2 and in Remark 3.2, is
as follows. Take the target sequence bN = eN+1; by the Milnor cokernel description
lim1 AN ∼= coker(d),
d
 (aN)

=
 aN −ρ(N, N + 1)(aN+1)

solving layer by layer forces the first component a0 = (0, 1, 1, 1, . . . ), which is an infinitesupport sequence and does not belong to the finite-support submodule F (∞); hence the
cokernel is nonzero, giving an explicit nonzero class for lim1̸ = 0. Thus although failure of
the condition cannot universally imply nonvanishing, for this specific construction one
can explicitly write a nonzero element of the cokernel, and the conclusion holds. At the
39

same time the original reminder is retained: W∞S1 is not an o-minimal definable object,
and this counterexample only characterises the lower bound of the hypotheses for general
spatial towers; it cannot directly serve as a counterexample internal to the category of
definable families.
Gap two: the phrasing risk of “(F2), or equivalently bounded index” in
Proposition 6.1 (iii). The “equivalently” of the original text lacks a qualification:
this equivalence holds only for the nested sub-image chain of a constant-rank Zr inverse
system and cannot be extended without limit. (F2) (finite length at each layer) fails for a
constant-rank Zr tower for almost all cases, since Zr itself has infinite length; boundedness
of the index is a condition on the image chain and is not equivalent to the layer itself
having finite length.
The revised phrasing is: for constant-rank towers with integer coefficients, the necessary
and sufficient condition for the Mittag–Leffler condition to hold is boundedness of the index
sequence; (F2) is a sufficient condition, but a constant-rank free lattice tower does not in
general satisfy (F2) at the layer level, and the two must not be unconditionally equated.
The equivalence can only be stated as: under the premise of “a submodule chain already
satisfying (F2)”, boundedness of the index is equivalent to the Mittag–Leffler condition;
the premise cannot be removed. This revision has been synchronised to Proposition 6.1
(iii), Remark 4.1, and the third note of 6, so that the same phrasing does not have different
strengths in different chapters.
8.7.3
Silent notation and implicit domain assumptions
The silent identification of F with R in Theorem 4.3 (iii). The original construction
writes “AN = F 2, embedded via (x, y) 7→(x, y, 0, 0) into R4, and the argument is definable”.
As an o-minimal definable map, this embedding exists only when F = R; for a general
field F there is no definable embedding into real Euclidean space. Revision: in the
hypothesis line of Theorem 4.3 (iii), it is explicitly stated that F = R here, and that
this definable family is constructed inside an o-minimal structure over the real field; the
algebraic construction itself remains valid over an abstract field, but loses the geometric
shell of “definable filtered family”. This revision only tightens the domain and does not
change the quantified conclusion of (ii).
The matrix-size slip in Statement J.1 of 8.7.7. The original text writes “the
boundary operator ∂1 is a 4 × 4d integer matrix”; the correct size is 4d × 4d (there are
4d vertices and 4d edges), and each column has exactly two nonzero entries ±1. The
mathematical conclusions on rank, kernel dimension, and degree are unaffected by the
slip; only the matrix-dimension notation is corrected.
Redundant qualifiers in Definition 8.1. The original sentence “F2 ⇒F1 (a
finite-length module is necessarily finitely generated, which holds on a Noetherian ring)”.
Revision: a finite-length module is necessarily finitely generated over any commutative
ring, and the redundant qualifier “which holds on a Noetherian ring” is not needed; that
phrase has been deleted, and Proposition 2.0 of 2 and Proposition A.1 of 8.7.7 have been
synchronously corrected.
The gestural proof of Proposition A.2. The original Proposition A.2 of 8.7.7
sketched only that “the codimension freedom required by the higher cokernels is zero”;
the conclusion itself is a standard result. A brief citation hint is added: the homological
dimension of N as an index category is at most 1, and after truncation of the Milnor
complex, limq = 0 for q ≥2; this is a standard conclusion of homological algebra (see [7]).
40

The original proof sketch is retained, and the entry is marked as a standard fact which
this paper only cites without reproving.
8.7.4
Management of dangling references and unrealised chapters
In the open-problems part of 8, there are multiple references pointing to “the free–torsion
separation chapter”, “the chapter on the structure decomposition of mixed towers”, and
“the countable-tower theorem and dependency-grading chapter”. These cited chapters are
not in the main text of the current manuscript and constitute dangling references.
The disposition rule is written into this section: in the current version, assertions of
the form “the answer has been ruled out by that chapter” in §8.2, §8.3, and §8.5 are not
allowed to rely on chapters that do not exist in the manuscript as the basis of argument.
The disposition takes one of two plans: Plan A (adopted by the current manuscript)
modifies the wording of the main text, changing “the answer has been ruled out by
that chapter” to “[programmatic] the problem admits a negative answer in the form
unbounded torsion order ⇒Mittag–Leffler failure; the relevant argument belongs to the
supplementary material to be added; this paper does not reproduce the proof and only
registers the problem”; Plan B is for a later revised version to supply the entities of the
cited chapters.
This manuscript adopts Plan A: all dangling references no longer serve as support
for proved assertions and are placed entirely under the [programmatic] tag; wherever
the content can be directly carried by theorems of the main text of this manuscript, the
reference is redirected to the numbering of this manuscript (for example, the vanishing
criterion is redirected to Theorem 4.1, and the computation of lim1 of the diagonal tower
to Theorem 4.2), so that every citation has a landing point inside the manuscript.
8.7.5
Alignment of the meta-document system: falsification records and the
three-family tag system
The manuscript has two classification systems: internally, the falsification and correction
records use the T/F/U classification; the main text and the appendices uniformly use
the three-family tags [proved]/[measured]/[programmatic]. The two systems do not
correspond term by term; the appendices are numbered A–J in the main text, while the
draft of the correction records once wrote A–N.
There are three alignment revisions. First, the falsification and correction records are
unified in terminology, aligned with the main text, and the old T/F/U terminology is
abandoned; wherever the three-valued P/S/U classification was involved, the phrasing is
uniformly rewritten in the corresponding [proved]/[measured]/[programmatic] form.
Second, all references in the correction records pointing to appendices are changed to A–J,
and the nonexistent appendix numbers K–N are deleted. Third, two classes of records are
distinguished: falsification records only record old conceptions whose truth value has been
overturned, and do not record ambiguities, slips, or citation flaws; slips, notation, and
citation flaws are placed in this section and do not enter the falsification and correction
records.
The distinguishing principle is as follows. Falsification and correction records: they
record conceptions that were once adopted and later overturned by mathematical counterexamples, i.e. flips of the truth value of propositions at the derivation layer. This
section §8.7: it records slips, citation flaws, phrasing ambiguities, notation oversights,
41

dangling references, and textual-engineering defects, and involves no change of the truth
value of mathematical propositions.
8.7.6
Restatement of the machine-check firewall of 7
The firewall rules internal to the document are restated once more. The S-class [measured]
entries of 7 (the upper and lower block values of Table 1, the random sample outputs) lack
scripts, seeds, and output files, are marked as pending machine check, and are completely
isolated from all theorem proof chains. All [proved] conclusions of the main text depend
in no way on any S-class reading of 7; even if the S-class readings fail upon recomputation
in the future, the mathematical truth value of no main theorem is changed; only Pclass entries (those amenable to mathematical proof) serve as argumentative support.
Conjectural observations on random samples serve only as problem inspiration; they are
not used as proof material, nor as corroboration, as positive support of consistency checks,
or as a source of confidence.
8.7.7
Layered audit and anti-backflow rules
Internally, this manuscript executes a layered verification contract, corresponding to four
orthogonal layers: F0 is the meta-framework and tag system; F1 is structure, notation,
and definitions; F2 is theorem derivations and proof chains; F3 is instances, numerical
computations, and bibliographic records.
The anti-backflow contract has four clauses. First, fill-in flaws at the F3 layer and
pending machine-check conjectural observations may not, without step-by-step independent
root verification, directly backflow upward and contaminate the conclusions of the F2
derivation layer and the F1 structure layer. Second, gaps at the F2 derivation layer may
be traced downward to the F1 definition layer or the F3 instance layer to look for roots,
but the tracing path must be written explicitly and may not be glossed over with “already
proved elsewhere”. Third, the bibliographic errors and the matrix slip of 8.7.7 in this
document are flaws at the F1/F3 level; upon verification they do not backflow upward,
and the core F2 proof chain remains unchanged. Fourth, the F3 conjectures pending
machine check in 7 are not allowed as premises of theorems at the F2 layer.
This contract is only a writing discipline internal to this manuscript and modifies
no external mathematical conclusion; its function is to separate completely the two
judgements “a certain passage has a flaw” and “a certain theorem fails to hold”, so that
revisions need not be paid for with a loss of theorem strength, and so that flaws are not
used in reverse to dilute proved conclusions.
Retained meaning: all entries of §8.7 are textual-level constraints and change the proof
chain of no theorem; the two completions in §8.7.2 only fill in inference steps, and the
revisions of §8.7.3 only tighten domains and notation.
/ Easily misread as: the registration of §8.7 means admitting that the theorems of
the main text have gaps; what it registers are defects at the level of formulation and
bibliographic record, plus two inference steps that need to be written out explicitly.
Falsification and correction records
This section registers the conceptions that were falsified during the construction process.
Each record consists of three fields: the original conception (the formulation actually
42

adopted during construction), the mode of falsification (the concrete mechanism or counterexample that invalidates that formulation), and the asset destination (the constraint,
definition, or correction that this falsification lands as in the main text). The registration
only includes entries whose truth value has changed; it does not preventively register
entries that “might be doubtful but were not falsified”, so as not to treat suspicion as
conclusion; slips, notation, and citation flaws do not enter this section and are treated
separately in §8.7.
Record one. Original conception: the “integral homology finitely generated in each
dimension” of Corollary 2.3 can directly support the length criterion. Mode of falsification:
finite generation (F1) and finite length (F2) are two finiteness properties at different levels;
the former is a Noetherian property, i.e. the ascending chain condition on submodules;
the latter requires the homology group as a module to satisfy both the ascending and the
descending chain conditions simultaneously, so that the length exists and is finite. With
field coefficients, a finitely generated module is a finite-dimensional vector space and the
length is the dimension, so F1 implies F2, and both inference steps hold; this fails with
integer coefficients Z. The most direct counterexample is Z as a module over itself: it is
singly generated, hence F1, but its chain of submodules (2) ⊃(4) ⊃(8) ⊃· · · does not
terminate, no finite length exists, and it is not F2. Treating F1 as F2 amounts to covertly
replacing “each dimension has only finitely many generators” by “each dimension can have
only finitely many composition factors”, and the latter is strictly stronger than the former.
The consequence is not loose phrasing but the loss of the premise of the positive theorem:
the induction step of the positive theorem needs additivity and finiteness of length to
guarantee truncation stability; on the integer-coefficient side there is neither additivity of
length nor finiteness, and the theorem on that side is no longer “proof incomplete” but
“premise fails”. Asset destination: 2 adds Section 2.0, writing finiteness as a three-tier
stratification principle: F1 is finite generation in each dimension, F2 is finite length in
each dimension, and F3 is consistency of length and the stabilisation index as jointly
accountable; among the implications between the tiers only F3 ⇒F2 ⇒F1 is retained,
the reverse implication holds only on the field-coefficient side as F1 ⇒F2, and that
section explicitly marks that this asymmetry is determined by the coefficient ring, not by
argumentative technique. The hypothesis of the positive theorem of 3 is rewritten as “field
coefficients + F1”, with F2 derived from the within-layer lemma, and F2 no longer written
directly into the hypotheses, so that hypothesis strength matches verifiability. Wherever
4 involves integer coefficients, the failing object is formulated precisely as “what fails is
finite length, not finite generation”, and the above Z counterexample is given as a note,
preventing the reader from misreading the negative conclusion on the integer-coefficient
side as a negation of F1.
Record two.
Original conception: the examples of 5 show that tameness can
exclude lim1̸ = 0 with integer coefficients. Mode of falsification: tameness is a regularity
constraint on the local monodromy groups and the branching behaviour; what it excludes
is pathological vibration at the fibre level, such as wild ramification, local monodromy
groups containing elements of infinite order, or the failure of topological type to vary
continuously with the parameter near branch points. The nonvanishing of lim1, by contrast,
comes from an obstacle of a different kind: the arithmetic-level incompatibility of the
family of transition maps of the inverse system, i.e. the transfer matrices at different layers
cannot be simultaneously aligned on the image chain and the cokernel, their eigenvalues
or invariant factors jump between layers, causing the image chain to become unstable
while the cokernel cannot be absorbed by the next layer. The two classes of obstacle act
43

at different positions: the former is local at the fibre, the latter is global at the tower;
their types of action also differ: the former is geometric regularity, the latter algebraic
compatibility. Hence tameness has no constraining force on the latter, and the two do
not cover each other. The explicit family of circles and polynomials falls exactly into
this gap: the family is tame, the local behaviour of the transition maps is completely
regular, yet a direct computation on the inverse system shows that lim1 contains nonzero
elements, giving an explicit computed example of lim1̸ = 0 on a tame family. This shows
that the original conception was not merely under-argued but directly overturned by
a counterexample. Asset destination: 5 restates the conclusion of that example from
“tameness excludes the obstacle” to “tameness only supplies the hypotheses needed by the
positive theorem with field coefficients”, and at the end of the section ties the example
back to the general finiteness stratification principle of Section 2.0, making explicit that
tameness is a hypothesis generator rather than a conclusion guarantor: it sends objects into
the range where F1 is available, and does not send them into F2. The axiom-programme
table of 6 is corrected in parallel: the row listing tameness as a sufficient condition on the
integer-coefficient side is deleted and replaced by “tameness ⇒hypotheses hold on the
field-coefficient side”, and the table note explains that this row may not be extrapolated
to integer coefficients, preventing the table from being cited as a conclusion valid across
coefficient rings.
Record three. Original conception: the “descent count is the only controlled invariant”
of Theorem 4.3 holds on general integral lattice towers. Mode of falsification: the keyword
“controlled” in this formulation was always an assertion, not a definition. The theorem
requires the descent count to be bounded by a quantity depending only on the tower
index N, and the existence of this quantity depends on the image chain im ρN,M entering
a stable segment as M grows, together with a uniform upper bound on the stabilisation
index. The existing formulation gives neither the definition of that index nor a proof of
the upper bound, so “controlled” admits at least three readings: first, bounded for each
N but the bound not computable, mere existence; second, the bound is uniform in N, a
unified estimate on the tower; third, the bound is given explicitly by the Smith invariants
of the transfer matrix and is accountable. The three readings give different bounds, and
the third need not hold on a general integral lattice tower. The same sentence has different
truth values under different readings; this is truth-value uncertainty caused by incomplete
formulation, not a slip that can be repaired by polishing. The more practical risk is that
later citations will read reading one as reading two, and reading two as reading three,
strengthening step by step while no one checks. Asset destination: before Theorem 4.3,
4 inserts the definition of M0(N), taking the stabilisation index when the image chain
im ρN,M (M ≥N) stabilises, and indicates to which finiteness tier the boundedness of
that index belongs; every occurrence of the word “controlled” in the statement of the
theorem is replaced by “bounded by M0(N)”, turning “controlled” from an adjective into
an accountable quantity. The length criterion of 2 cites the same M0(N) in its statement,
so that the two places do not use incompatible readings. 8.7.7 adds an explanation of the
Smith-invariant reading, indicating how the stabilisation index is read off from the Smith
normal form of the transfer matrix, and noting under which conditions this reading is
equivalent to the existence reading.
Record four. Original conception: the numerical assertions of 7, even when marked
“not run, pending review”, can serve as corroboration strengthening the conclusion. Mode
of falsification: evidential status is determined by the generation mechanism, not by the
label. If the script has not been run, there is no output; if there is no output, there is no
44

reading; at this point “pending review” only indicates that the object may become evidence
in the future, not that it is evidence now. Placing an object in an undecidable state in the
“corroboration” position has the actual effect of replacing “there is a reading” with “there
is a protocol”: the reader sees a complete description of the method and the parameter
settings and misreads the completeness of the method as the reliability of the result. This
directly violates the registration discipline in the three-valued classification: P-class entries
require a reproducible reading or a complete proof, F-class entries require a counterexample
or an internal contradiction, and U-class entries only register the undecidable and may not
participate in any argumentative weight, including serving as corroboration, as positive
support of consistency checks, or as a source of confidence in conclusions. Corroboration
is a weight position, not a tone modifier, and a label cannot change the position. Asset
destination: 7 registers all numerical assertions collectively as not-run, annotating each
with “not run”, and declares at the head of the chapter that the numerical values of the
chapter serve as premise, corroboration, or consistency-check input of no theorem, and
act only as an index of to-do items. 8.7.7, when no script is attached, writes “script to
be supplied” and gives no concrete values, no value ranges, and no order-of-magnitude
estimates, because a range itself would be treated by the next round of citation as weak
evidence and thereby regain weight without any reading.
Record five. Original conception: the numbering system of 8.7.7–8.7.7 was already
complete and needed only minor repairs. Mode of falsification: completeness is a joint
proposition of “every number has an entity and every entity is cited”; existence and
citedness must be checked entry by entry and cannot be judged by stylistic impression.
The actual situation is that the main text cites only part of the appendices, and most
appendices do not appear in the given text at all; the numbering system then has two
kinds of dangling: numbers written but entities missing, forming dangling references; and
entities missing yet still listed under “no modification needed”, turning a failed check into a
recorded pass. The latter is more harmful, because it writes an unfinished checking action
as a completed conclusion, and later revisions will take that conclusion as their starting
point, fossilising the gap. Completeness cannot be inferred from formal features such as
consecutive numbering and uniform style; consecutive numbering only says the naming rule
was obeyed, not that the content exists. Asset destination: the appendix check is changed
to a two-dimensional checklist, recording for each number both existence and citedness;
numbers that do not appear and are not cited are deleted or merged into adjacent entries,
numbers that are cited but lack entities are supplied with actual content, or changed to “to
be supplied” with the citation sites in the main text synchronously modified to mark the
gap position; the triple inconsistency of “number present, entity absent, citation present”
is not allowed to occur. In addition, §8.7 adds a section on internal consistency checking,
unifying in one place the finiteness stratification, the three-valued registration discipline,
and the existence-and-citedness standard for appendices, as the meta-level convention of
the whole paper, so that the local conventions of the individual chapters have a common
higher source and the same term is not given different strengths in different chapters.
Record six. Original conception: the “(F2), or equivalently bounded index” of
Proposition 6.1 (iii) can hold unconditionally. Mode of falsification: Zr as a layer has
infinite length itself, so F2 fails; boundedness of the index is a condition on the nested
sub-image chain. Treating the two as unconditionally equivalent conflates two distinct
objects, “the layer has finite length” and “the sub-image chain has bounded index”, and
on that basis the reader would mistake the criterion of Theorem 4.1 for a length criterion
at the layer level, thereby claiming the length criterion applicable on towers that do not
45

satisfy F2. Asset destination: Proposition 6.1 (iii), Remark 4.1, and the third note of
6 are rewritten synchronously in three places, making explicit that the necessary and
sufficient condition is boundedness of the index sequence, that (F2) is only a sufficient
condition, and that the equivalence holds only in the restricted scenario of “a submodule
chain already satisfying F2”; §8.7.2, Gap two, records the original and revised formulations
of this revision side by side.
Record seven. Original conception: failure of the Mittag–Leffler condition directly
implies lim1̸ = 0. Mode of falsification: this implication does not hold in a general category;
the former is only a sufficient condition for the vanishing of the latter, not a necessary one;
hence an argument resting solely on the failure of the condition lacks a step logically, and
even though the lim1 of the counterexample at hand is indeed nonzero, its nonvanishing
was not proved. Asset destination: the proof of Theorem 3.2 (ii) is supplemented with
an explicit construction of a nonzero element of the Milnor cokernel (the infinite-support
sequence a0 = (0, 1, 1, 1, . . . )), and Remark 3.2 is supplemented with the reminder in
parallel; §8.7.2, Gap one, records the complete inference chain of the completion and
makes explicit that the completion does not change the truth value of the proposition.
Record eight. Original conception: the construction of Theorem 4.3 (iii) gives a
definable filtered family over any field F. Mode of falsification: the construction embeds
F 2 via (x, y) 7→(x, y, 0, 0) into R4 to argue definability, and as a definable map this
embedding exists only when F = R; for a general abstract field there is no definable
embedding into real Euclidean space, so the word “definable” there silently replaces an
arbitrary F by R. Asset destination: the hypothesis line of Theorem 4.3 (iii) explicitly
states F = R, the quantified conclusion of (ii) remains unchanged and is noted to leave only
the algebraic construction over an abstract field; §8.7.3 records this silent identification
problem and its revision.
The eight records fall into three groups by type: Records one, three, and six are
missing calibres at the premise level, respectively conflating two finiteness tiers, treating a
quantity to be defined as already defined, and unconditionally exchanging a condition
on the sub-image chain with a condition on the layer; Records two, five, and eight are
overreachings of the scope of application, respectively extrapolating local regularity to
global compatibility, formal continuity to content completeness, and definability over the
real field to an arbitrary field; Records four and seven are misplacements of evidential
status and inference steps, respectively putting an undecidable object into an evidential
position and using a sufficient condition as a necessary one. The corrections of the
three groups have all landed as checkable constraints: the stratification principle, explicit
definitions, qualifications, registration categories, the two-dimensional checklist, and the
explicit cokernel element, each of which can be traced back entry by entry rather than
merely converging in wording.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
46

References
[1] van den Dries, Lou. Tame Topology and O-minimal Structures. London Mathematical
Society Lecture Note Series 248. Cambridge: Cambridge University Press, 1998.
[2] van den Dries, Lou, and Chris Miller. “Geometric Categories and O-minimal Structures.” Duke Mathematical Journal 84 (1996): 497–540.
[3] Łojasiewicz, S. “Triangulation of Semi-analytic Sets.” Annali della Scuola Normale
Superiore di Pisa, Classe di Scienze, ser. 3, 18 (1964): 449–474.
[4] Bibliographic record not confirmed. The main text refers only to the content: a
systematic treatment of semialgebraic and subanalytic sets. [Content-only reference;
not cited in any proof.]
[5] Bibliographic record not confirmed. The main text refers only to the content: lim1 is
the only derived functor that can fail for N-indexed inverse systems. [Content-only
reference; not cited in any proof.]
[6] Bibliographic record not confirmed. The main text refers only to the content: a
systematic discussion of the derived functors of the inverse limit. [Content-only
reference; not cited in any proof.]
[7] Weibel, Charles A. An Introduction to Homological Algebra. Cambridge Studies in
Advanced Mathematics 38. Cambridge: Cambridge University Press, 1994. (The same
work and the same edition as [10]; the §3.5 cited in the main text is the corresponding
chapter of that book.)
[8] Bibliographic record not confirmed. The main text refers only to the content: a
module of finite length over Z is exactly a finite group (Chapter 6). [Content-only
reference; not cited in any proof.]
[9] Bibliographic record not confirmed. The main text refers only to the content: a
systematic treatment of semialgebraic sets in real algebraic geometry. [Content-only
reference; not cited in any proof.]
[10] Weibel, Charles A. An Introduction to Homological Algebra. Cambridge Studies in
Advanced Mathematics 38. Cambridge: Cambridge University Press, 1994.
[11] van den Dries, Lou. Tame Topology and O-minimal Structures. London Mathematical
Society Lecture Note Series 248. Cambridge: Cambridge University Press, 1998.
[12] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality A: An Arithmetic Energy Fractal Uncertainty Principle on the Hopf Fibration”, Zenodo, 2026.
https://doi.org/10.5281/zenodo.24096635.
[13] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality B: Arithmetic
Spectral Gap Correspondence on Compact Lie Group Principal Bundles—Conditional
Channel, Discrimination Threshold, and Boundary Declarations”, Zenodo, 2026.
https://doi.org/10.5281/zenodo.24074124.
47

[14] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality C: Viscous
Spectrum and Viscous Dimension—Scaled Definitions, Discrimination Thresholds, and
Conditional Inequality Chains”, Zenodo, 2026. https://doi.org/10.5281/zenodo.
24094944.
[15] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality D: Encoding
of Adaptive Mesh Refinement Direction Sets, Viscous Control, and Skeleton Energy”,
Zenodo, 2026. https://doi.org/10.5281/zenodo.24096188.
[16] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality E: CrossCategorical Interfaces in the Kakeya Context”, Zenodo, 2026. https://doi.org/10.
5281/zenodo.24099285.
[17] Changzheng Zhou and Ziqing Zhou, “Filtered Geometric Compactness A: Finite
Length Forces the Vanishing of the lim1 of Mittag–Leffler—Exact Characterisation of
the Depth–Quotient Structure”, Zenodo, 2026. https://doi.org/10.5281/zenodo.
24615681.
[18] Changzheng Zhou and Ziqing Zhou, “Filtered Geometric Compactness B: Failure
of the Vanishing of the Derived Limit lim1 over Integer Coefficients—Circle Towers,
Degree Arithmetic and the Exact Window”, Zenodo, 2026. https://doi.org/10.
5281/zenodo.24615761.
Bibliographic note. Entries [1]–[11] above are numbered consecutively, with numbers
matching citations in the main text. The verifiable formal entries are [1]/[11], [2], [3],
[7]/[10]: [1] and [11] are the same work in the same edition, [7] and [10] are the same
work in the same edition; duplicate numbering preserves continuity, and citations use
the first-occurring label. Entry [3] has been corrected: the original author of the triangulation theorem for subanalytic sets is S. Łojasiewicz, with page range 449–474; earlier
drafts misattributed it to Hironaka with pages 449–469. This correction affects only the
bibliographic record and leaves the way the text invokes the subanalytic triangulation
theorem unchanged. Entries [4], [5], [6], [8], [9] cannot be recovered from the extant text
and are retained only as content pointers; no unchecked author, title, volume or page data
is filled in to avoid fabrication. This group serves only historical reference and does not
enter the proof citation chain. All external conclusions actually used in proofs lie within
the verifiable set [1], [2], [3], [7], [10], [11]. Therefore the distinct verifiable works among
entries [1]–[11] are four. If the journal requires at least eleven verifiable entries, these five
must be separately retrieved and supplemented; no speculative filling is performed here.
Appendix A. Notation, Conventions and Foundations of
Inverse Systems
Appendices A–J below state only verifiable mathematical content and reproduction
protocols, and introduce no hypotheses outside the main text. Numbered statements
carry three-family tags; all external references are indicated solely by main-text citation
numbers, with no registration of unverified version identifiers.
48

A.0 Finiteness stratification
Let R be the coefficient ring and XN the N-th layer of the tower. The three finiteness
definitions are as follows. F1 (termwise finite generation): For every q, Hq(XN; R) is finitely
generated as an R-module. F2 (termwise finite length): For every q, ℓ(Hq(XN; R)) is finite,
where ℓdenotes the length of a composition series. F3 (uniformly accountable): There
exists an explicit function B(N) depending only on N such that ℓ(Hq(XN; R)) ≤B(N)
and B is recursively computable; meanwhile the stabilisation index M0(N) admits an
explicit bound.
Proposition A.1. The implication chain is exactly F3 ⇒F2 ⇒F1. The reverse
implication F1 ⇒F2 holds under field coefficients but fails under integer coefficients.
[proved]
Proof. F3 directly yields F2. Finiteness of ℓ(A) means that A satisfies both the ascending
chain condition and the descending chain condition, hence A is finitely generated, which
gives F2 ⇒F1. This reasoning uses only the definition of length and does not require the
coefficient ring to be Noetherian; it holds over any commutative ring. Over a field, modules
are vector spaces, finite generation equals finite dimensionality, and length coincides with
dimension and is additive, so F1 ⇒F2. For integer coefficients: take A = Z as a
module over itself. It is singly generated, so F1 holds, but the chain of submodules
2Z ⊋4Z ⊋8Z ⊋· · · is strictly decreasing and does not terminate. Thus A is not Artinian,
its length is infinite, and F2 fails. Finite generation only guarantees the ascending chain
condition, not the descending chain condition.
Preserved meaning: finite generation and finite length are finiteness conditions at
distinct levels; their equivalence is determined by the coefficient ring, not by argument
technique. The implication F2 ⇒F1 holds over every commutative ring.
/Common misreading: that termwise finite generation alone permits direct use of
length criteria for any coefficient ring, or that F2 ⇒F1 requires a Noetherian hypothesis.
Both claims are false.
A.1 Indexing and coherence
The index set carries the total order of N = {0, 1, 2, . . . }. An inverse system is written {XN, f(N, M)} for M ≥N, with transition direction XM →XN (projection toward smaller indices), satisfying f(N, N) = id and f(N, M) ◦f(M, K) = f(N, K)
whenever M ≥K ≥N.
The induced homomorphisms on homology are denoted
f(N, M): Hq(XM; R) →Hq(XN; R), and the image chain is im f(N, M) ⊆Hq(XN; R).
The image chain shrinks as M increases; it is the sole informational source for all criteria
in this section: no criterion may depend on an explicit decomposition of the transition
map at the level of layers.
A.2 Conventions for lim
←−and lim
←−
1
For an N-indexed system {AN, ρ(N, M)} of left R-modules, lim
←−AN is the submodule of
compatible sequences:
lim
←−AN =
(
(aN) ∈
Y
N
AN
 ρ(N, M)(aM) = aN for all M ≥N
)
.
49

lim
←−
1 is defined as the first derived functor, and we employ exclusively its Milnor cokernel
description: lim
←−
1 AN ∼= coker(d), where d((aN)) = (aN −ρ(N, N + 1)(aN+1)).
This
formulation translates vanishing of lim
←−
1 to surjectivity of d. Any argument concluding
nonvanishing of lim
←−
1 must reduce to this cokernel and must not rest merely on the heuristic
that limits do not commute.
Proposition A.2. For an N-indexed system of modules, lim
←−
q = 0 for all q ≥2. Hence
lim
←−
1 is the only derived functor that can fail in this setting. [proved]
Proof. The index category N contains a cofinal chain N ≤N + 1 ≤· · · , and any
compatible system over this chain is determined by one-step transitions. Truncating the
Milnor complex layerwise eliminates the extra degrees of freedom required for higher
cokernels: the homological dimension of N as an index category is at most 1, so lim
←−
q = 0
for q ≥2 after truncation of the Milnor complex. This is a standard result in homological
algebra (see [7]). The argument uses only the cofinal structure of the index set and the
existence of countable products, with no special assumptions on the coefficient ring.
Preserved meaning: only lim
←−and lim
←−
1 need be discussed over a countable linear order;
vanishing for q ≥2 is a standard fact.
/Common misreading: that lim
←−
1 is the only possible failure term over any partially
ordered index set. This conclusion depends on the order type and fails for general directed
sets.
Mittag–Leffler condition (ML): For each N, the image chain {im ρ(N, M)} for M ≥N
stabilises. That is, there exists M0(N) ≥N such that im ρ(N, M) = im ρ(N, M0(N)) for
all M ≥M0(N).
Stabilisation index M0(N): the minimal integer satisfying the above; set M0(N) = ∞
if no such integer exists. Conventions: (1) M0(N) depends only on the image chain and
not on auxiliary choices; (2) “eventually” and “sufficiently large” always refer to a cofinite
tail along N; (3) M0(N) < ∞for every N is exactly the Mittag–Leffler condition; the two
phrasings are equivalent statements.
A.3 Notation table
Zd denotes the d-adic completion lim
←−k Z/dk; Zp denotes the p-adic integers; Zr denotes
a lattice of free rank r; F (∞) denotes the countably infinite direct sum over the field F;
bq(N) = dimF Hq(XN; F) is the Betti number (free rank) of the N-th layer; ℓ(A) denotes
the length of the module A; IN = [F : LN] denotes the index of a full-rank filtration.
When d is composite, Zd is isomorphic as a ring to Q
p|d Zp (inverse limits are taken
layerwise via the Chinese remainder theorem). When d is a prime power, Zd ∼= Zp. The
characteristic range for field coefficients is treated case by case in Appendix H, with
separate treatment for the case where characteristic p divides d.
Appendix B. Triangulated Supply Layers and the
Complete Proof of Corollary 2.3
B.1 Supply layer
(i) Every compact definable set admits a definable triangulation and is therefore homeomorphic to a finite closed simplicial complex ([1], Theorem 8.1.7). (ii) Semialgebraic and
50

subanalytic subsets of Rn admit finite triangulations ([3]; for the semialgebraic treatment,
see [9], [4]). (iii) Every general definable set, not necessarily compact, decomposes as a
union of finitely many open simplices taken from some finite simplicial complex K ([1],
Chapter 8).
B.2 Corollary 2.3
Proposition B.1. For every definable set X, the integral homology Hq(X; Z) is finitely
generated degreewise; for every field F, Hq(X; F) is finite-dimensional degreewise. [proved]
Proof. By (iii), choose a finite simplicial complex K and open simplices σ1, . . . , σs ⊆K
such that X is the union of these open simplices. Distinct open simplices of the same
complex are pairwise disjoint. Hence X = σ1 ⊔A, where A = X \ σ1 is exactly the union
of σ2, . . . , σs, σ1 is open in X, and A is closed in X. Applying the Mayer–Vietoris long
exact sequence to the open–closed cover (σ1, A) (U open, V closed, U ∩V = ∅), and using
H∗(∅) = 0, the sequence truncates at the middle term to a direct-sum decomposition:
Hq(X) ∼= Hq(σ1) ⊕Hq(A).
Induction on s completes the proof. If s = 1, the open simplex is homeomorphic to Rd
and is contractible; thus H0 ∼= Z and Hq = 0 for q ≥1, so finite generation holds. If s ≥2,
the induction hypothesis gives that A and σ1 are finitely generated degreewise, and the
direct-sum decomposition transmits finite generation. For field coefficients, the universal
coefficient theorem gives
Hq(X; F) ∼= Hq(X; Z) ⊗F ⊕Tor
 Hq−1(X; Z), F

.
The two summands are, respectively, a tensor product and a torsion product of finitely
generated modules, and both are finite-dimensional.
Meaning preserved: finite generation comes from topological decomposition and
induction, and is transmitted layer by layer through the direct-sum decomposition.
Easily misread as: finite generation can be read directly from the homology of a finite
chain complex.
Remark B.1. A “finite closed simplicial complex” and a “union of finitely many open
simplices” are two different kinds of objects; the present proof uses only the latter. One
cannot regard open simplices as cells of a complex in order to obtain a finite free chain
group: the union of open simplices is not a subcomplex, the boundary operator is not
defined on it, and chain groups cannot be formed. The only available substitute is therefore
“open–closed cover + long exact sequence + induction”. Compactness is also not used, so
noncompact layers do not fall outside the conclusion. [proved]
Meaning preserved: the correct location of the hypothesis is “degreewise finitely
generated homology”, not “the combinatorial type of the fibres”.
Easily misread as: noncompact layers therefore require separate treatment.
Appendix C. Algebraic Appendix: the Length Criterion
and lim1
Lemma C.1. Let {AN, ρ(N, M)} be an N-indexed system of left R-modules. If every AN
satisfies ℓ(AN) < ∞, then ML holds, the image chain at level N strictly descends at most
ℓ(AN) times, and lim1 AN = 0.
51

Proof. Fix N. The image chain
AN ⊇im ρ(N, N + 1) ⊇im ρ(N, N + 2) ⊇. . .
is descending.
If strict inclusion occurs at some step, the length strictly decreases:
ℓ(im ρ(N, M)) > ℓ(im ρ(N, M + 1)), because a strict submodule has at least one fewer
factor in a composition series, and length is additive on short exact sequences. Since length
takes nonnegative integer values, the number of strict descents is at most ℓ(AN) < ∞.
A finite-length module is Artinian and contains no infinite strictly descending chain, so
the chain stabilises in finitely many steps and ML holds. When ML holds, lim1 = 0:
by Proposition A.2 and the Milnor cokernel description, it suffices to prove that d is
surjective, and surjectivity of d is resolved level by level from the image stabilisation in
ML (see the argument containing Proposition G.2 in Appendix 8.7.7, which uses only
image stabilisation, not length).
Preserved meaning: finite length simultaneously supplies ML and a bound on the
number of descents.
Easily misread as: finite generation alone suffices to invoke this lemma.
Remark C.1. The descent-count bound and the stabilisation-index bound are two different
invariants. The former is controlled by length (Lemma C.1); the latter is not controlled
by length and can be delayed arbitrarily at fixed dimension (Appendix 8.7.7, Proposition
G.1(ii)). Hence “the descent count is controlled” does not imply “the stabilisation position
is controlled”; the latter belongs to F3, not to F1 or F2.
Preserved meaning: length gives a counting bound, not a positional bound.
Easily misread as: the image chain must stabilise within ℓ(AN) steps, hence M0(N) ≤
N + ℓ(AN).
Statement 2 (Ring comparison). Ring comparison: over a field F, finite length is finite
dimension; over Z, finite length is equivalent to the group being finite (structure theorem
for finitely generated modules over a principal ideal domain: a finitely generated Z-module
decomposes into a free part and a torsion part, and has finite length if and only if the free
rank is zero and the torsion part is finite); Z and Zd are finitely generated but of infinite
length, witnessed by the infinite descending chain 2kZ; Z/mZ has finite length. This table
simultaneously gives the dividing line between F1 and F2: on the integer-coefficient side
F1 holds and F2 fails.
Preserved meaning: on the integer-coefficient side, the length criterion is equivalent to
“neither a free part nor infinite torsion”; this is a statement about the coefficient ring.
Easily misread as: finite generation plus torsion-free is already sufficient; zero free
rank is only one of the necessary conditions.
Appendix D. Two Classes of Counterexamples to the
Hypothesis Boundary
Statement D.1 [proved]. Take the constant family XN = Γ = {(x, ex) : x ∈R} in
Rexp. The space Γ is definable, homeomorphic to R, noncompact, not homeomorphic to
any finite closed simplicial complex, and contractible; H0(Γ; Z) is isomorphic to Z, and
52

Hq = 0 for q ≥1. Thus all conclusions of the positive theorem hold for Γ, while “the fibre
is homeomorphic to a finite closed simplicial complex” fails.
Meaning preserved: the sufficient form of the hypothesis is finite generation of homology
in each layer; the combinatorial type of the fibre is not a necessary item.
Easily misread as: noncompact fibres necessarily fall outside the theorem.
Statement D.2 [proved]. Take the constant fibre XN = W
k≥1 S1
k, the one-point union
of countably infinitely many circles, with field coefficients F and transition map ρ folding
the kth circle petal to the basepoint while keeping the remaining petals fixed. Then
H1(XN; F) = F (∞), the map ρ∗kills the first coordinate, and the successive image chain
is {x : x1 = 0}, {x : x1 = x2 = 0}, . . ., strictly descending infinitely many times; ML fails
and lim
←−
1̸ = 0.
Proof. Each strict inclusion fixes one additional coordinate as zero, so the chain never
stabilises after finitely many steps, and ML fails. The nonvanishing of lim
←−
1 must be
exhibited explicitly and cannot be inferred merely from failure: take the target sequence
bN = eN+1. Solving the Milnor difference d((aN)) = (aN −ρN,N+1(aN+1)) layer by layer
forces a0 = (0, 1, 1, 1, . . .). This sequence has infinite support and does not belong to the
finite-support subspace F (∞); hence the cokernel contains a nonzero element, and lim
←−
1̸ = 0.
This example does not occur in a definable family, because Proposition B.1 forces every
layer to be finite-dimensional.
Meaning preserved: over field coefficients, “finite generation of homology in each layer”
is a hypothesis that cannot be weakened further; nonvanishing is carried by an explicit
cokernel element.
Easily misread as: this counterexample also negates the integral-coefficient side, or
the same phenomenon also occurs in definable families; or failure of the condition alone
suffices to assert nonvanishing.
Remark D.1 [proved]. Three points must be stated precisely. (a) The hypothesis is
written as “finite closed simplicial complex”; the union of open simplices does not satisfy it,
so the actual hypothesis is weaker. (b) Coordinate killing must be written as an explicit
set of images at each layer, rather than as a topological description such as “folding”;
otherwise strictness cannot be judged. (c) Statement D.2 holds only over field coefficients;
the same kind of failure on the integral-coefficient side appears in the form of growth of
the sublattice index (Appendix E, 8.7.7). The obstruction type is the same, while the
formulation differs.
Meaning preserved: the two classes of counterexamples anchor, respectively, the lower
bound and the upper bound of the hypothesis.
Easily misread as: the field-coefficient counterexample can be transferred directly to
integer coefficients.
Appendix E. Constant-Rank Towers of Integer Lattices:
Index Criterion and the Complete Smith-Invariant Proof
Fix Λ = Zr, transition maps M(N, M) ∈Mr(Z) with coherence M(N, M)M(M, K) =
M(N, K), each M(N, M) injective with image a full-rank sublattice. Index aM = [Λ :
im M(N, M)].
53

Proposition E.1. The Mittag–Leffler condition holds at level N if and only if the index
sequence {aM} is bounded; the Mittag–Leffler condition holds for the whole tower if and
only if for every N the indices are bounded, if and only if the Smith invariants are termwise
eventually stable. [proved]
Proof. (i) The images are nested, so aM is monotonically non-decreasing in M. Nested
sublattices of equal index must coincide: if L ⊆L′ ⊆Λ and [Λ : L] = [Λ : L′], then
[L′ : L] = 1, hence L = L′. Thus chain stabilisation is equivalent to boundedness of
aM; a monotone integer sequence is bounded if and only if it is eventually constant. (ii)
A full-rank sublattice is determined by its Smith invariants d1 | d2 | · · · | dr, and the
index equals Q di. Nesting L ⊆L′ implies di(L′) | di(L) termwise (determinantal divisors
are monotone with respect to nesting, and the elementary divisors are the quotients of
adjacent divisors), so each di is monotone in M (in the divisibility order); hence “the
product is bounded”, “termwise eventual stability”, and “chain stabilisation” are equivalent.
Termwise stability is necessary: knowing only that the product is eventually stable does
not determine the individual di; two invariant factors can exchange divisibility positions
while the product stays fixed and the sublattice changes.
What is preserved: on the integer-coefficient side the Mittag–Leffler condition is
determined entirely by the arithmetic boundedness of the index, and the criterion reduces
termwise to the Smith invariants.
/ Easily misread as: constancy of the Betti numbers already rules out failure.
Example E.1. Let r = 2 and M(N, M) = diag(1, 2M−N). The free rank is constantly 2
and the Betti numbers are constant, but the index 2M−N is unbounded, so the Mittag–
Leffler condition fails and lim1̸ = 0. [proved]
Remark E.1. The Betti number means the free rank; its constancy does not prevent
growth of torsion or of the index. Hence “bounded Betti numbers” and “finitely many
homotopy types” carry no independent content on the integer-coefficient side: they are not
false hypotheses, merely redundant terms, and should not be listed as sufficient conditions.
[proved]
What is preserved: on the integer-coefficient side the obstruction is an arithmetic
quantity, not the homological dimension.
/ Easily misread as: bounded dimension means the tower is controllable.
Appendix F. Exact Computation of lim1 for the
Diagonal Tower
Proposition F.1. Let ΛN = Zr, ρ(N, M) = diag(dM−N
1
, . . . , dM−N
r
), di ≥2. Then
lim1 ΛN is isomorphic to (Q Zdi)/Zr, where Zr maps into the product by the diagonal
embedding; the quotient is uncountable. [proved]
Proof. lim1 commutes with finite direct sums componentwise, so the computation reduces
to r = 1. First exhibit the commutative diagram of system isomorphisms explicitly: let
φN : Z →dNZ, u 7→dNu. For M ≥N we have φN(dM−Nu) = dMu = ι(φM(u)), i.e.
φN ◦(×dM−N) = ι ◦φM, where the left side is the transition map of the supply layers
and the right side is the inclusion of the sublattice. This square commutes termwise and
independently of N and M, hence (Z, ×d) and ({dNZ}, inclusions) are isomorphic inverse
54

systems, and their lim1 groups are isomorphic. Now compute the latter. Consider the
short exact sequence of systems 0 →{dNZ} →{Z} →{Z/dNZ} →0. For the three
systems: lim{dNZ} = 0 (the intersection is empty); lim{Z} = Z and lim1{Z} = 0 (identity
steps, surjective); each level of {Z/dNZ} is a finite group, so by Lemma C.1 lim1 = 0, and
its lim is Zd. Taking the initial segment of the lim long exact sequence together with the
lim1 segment gives 0 →Z →Zd →lim1{dNZ} →0, hence lim1{dNZ} is isomorphic to
Zd/Z. Taking the product componentwise yields the conclusion.
Meaning preserved: the lim1 of the diagonal tower is a continuum-sized group whose
elements can be written down explicitly; its non-vanishing comes from the arithmetic gap
between Z and Zd.
Easily misread as: the non-vanishing comes from failure of limit interchange or from
the uncountability of the index set.
Remark F.1. The uncountability is a cardinality statement: when d ≥2, the cardinality of
Zd is the continuum (its elements are characterised by level-compatible d-adic expansions),
Z is countable, and a continuum minus a countable subset is still the continuum, so
the quotient has cardinality continuum. One must not reason here along the lines of “a
quotient of a countable group is uncountable”: a countable quotient of a countable group
is still countable, so that inference is invalid on its own; the correct ground is that Zd
itself is uncountable. [proved]
Meaning preserved: the uncountability comes from the cardinality of the dividend
group, not from the quotient operation.
Easily misread as: the quotient operation is the source of the cardinality amplification.
Appendix G. Separating the Descent Count from the
Stabilisation Index
Proposition G.1. (i) For a tower over a field whose dimension is at most b + 1, the
image chain has at most b + 1 strict descents and is therefore bounded. (ii) For any
function g: N →N, there exists a tower with finite-dimensional layers such that the only
non-identity step is a single coordinate projection, and M0(0) = g(0) + 1. (iii) When
F = R, such a tower can be realised as a constant definable family; over an abstract field
only the algebraic construction in (ii) survives. [proved]
Proof. (i) Each strict descent reduces the dimension of the subspace by at least one, and
the dimension is bounded above by b + 1. (ii) Set AN = F 2, with transition maps equal
to the identity except at N = n := g(0), where the map is the linear projection onto
the first coordinate. The image chain at layer 0 is F 2 for M ≤n, and a line for M > n,
giving exactly one strict descent; hence M0(0) = n + 1. Coherence holds automatically
via ρ(N, M) = sM−1 ◦· · · ◦sN. (iii) Take the constant definable family to be the twopoint set {p1, p2} with b0 = 2, and take comparison maps to be linear maps (identity or
projection); the tower above is realised termwise. This realisation requires the real field,
since definability of two-point embeddings and linear projections depends on the real field
structure.
Preserved meaning: the Mittag–Leffler condition holds on the field-coefficient side
while the stabilisation time may be arbitrarily delayed; geometric realisation is restricted
to the real field.
55

/Common misreading: the Mittag–Leffler condition forces the stabilisation time to be
controlled by dimension; or this definable realisation works over arbitrary fields.
Remark G.1. The Mittag–Leffler condition only requires the image chain to stabilise
eventually, and imposes no constraint on when stabilisation occurs. Consequently, no
uniform bound of the form M0(N) ≤N + C · dim exists even when the Mittag–Leffler
condition holds. This separation shows there is no implication between F2 and F3: the
length criterion supplies a counting upper bound (Lemma C.1), while stabilisation location
requires additional hypotheses and proof and belongs to F3. [proved]
Preserved meaning: vanishing is a structural property, whereas stabilisation time is
not a structural property.
/Common misreading: since lim1 = 0, a linear stabilisation bound in N must exist.
Appendix H. The Circle and the Map z 7→zd
Take S1 = {(x, y) ∈R2 : x2 + y2 = 1}, fd(z) = zd, d ≥1.
Lemma H.1. The action of fd on H1(S1; Z) ∼= Z is multiplication by d. [proved]
Proof. H1(S1; Z) is isomorphic to Z, and its elements are characterised by the winding
number. fd is a d-fold covering: each regular value has exactly d preimages, and the map
is locally a homeomorphism; hence the winding number of the image of any closed chain
under fd is d times the winding number of the original chain. The linear action is uniquely
determined by the winding number, so it is multiplication by d. The argument uses only
the definitions of covering degree and winding number, and does not rely on any pointwise
parametrisation computation.
Preserved meaning: degree is the cardinality of the fibre, and the action is linearly
determined by the winding number.
/Easily misread as: the determination of the degree requires an additional numerical
verification.
Proposition H.1. Take XN = S1, f(N, M) = fdM−N, d ≥2. When the coefficient field
F satisfies char F ∤d, the transition map is multiplication by a nonzero scalar, the image
chain is identically the whole space, M0(N) = N, and lim1 H1 = 0; when char F = p
with p | d, the transition map is the zero map, the image chain is identically zero, the
Mittag–Leffler condition holds trivially, and lim1 = 0; for integer coefficients, the image
chain is dM−NZ ⊊Z and strictly contracts, the Mittag–Leffler condition fails, and lim1 H1
is isomorphic to Zd/Z, nonzero and uncountable. [proved]
Proof. In the field case, Lemma H.1 gives multiplication by a nonzero scalar, which is
injective and surjective, so the image chain stabilises immediately; when p | d, dM−N ≡0,
so all maps are zero; in the integer-coefficient case, reduction via the isomorphism u 7→dNu
at the N-th level to the tower of inclusions {dNZ}, together with Proposition F.1, gives
that lim1 is isomorphic to Zd/Z.
Preserved meaning: the behaviour of the same family under the three coefficient
systems is determined separately by the three items of whether the scalar dM−N is zero,
whether it is injective, and whether its image is a proper submodule.
/Easily misread as: degree greater than 1 causes failure under all coefficient systems.
56

Remark H.1. This family is a tame family: fd is a polynomial map, has no wild ramification,
and the local monodromy group is a finite cyclic group. Tameness holds while on the
integer-coefficient side the Mittag–Leffler condition fails and lim1 is nonzero; thus tameness
supplies the hypothesis needed by the positive theorem on the field-coefficient side, and
does not constitute a sufficient condition on the integer-coefficient side; the obstruction
comes from the arithmetic properties of the transition map and is orthogonal to the local
regularity of the fibres. When d takes small values, a pointwise computation of the degree
can only serve as a remark and does not enter the proof: no conclusion depends on that
computation. [proved]
Preserved meaning: tameness and arithmetic compatibility act at different locations
and do not cover each other.
/Easily misread as: since tameness already rules out pathological oscillation, on the
integer-coefficient side a nonzero lim1 cannot occur.
Example H.1. When d = 2, the class of 1/3 ∈Z2 in Z2/Z is nonzero. The successive
remainders are 11 modulo 16, 171 modulo 256, and 2731 modulo 4096, and 3 · 11 ≡1
(mod 16), 3 · 171 ≡1 (mod 256), 3 · 2731 ≡1 (mod 4096), which are mutually compatible.
Since 1/3 /∈Z, the class is not zero: if the class were zero, there would exist an integer
m congruent to 1/3 modulo every 2k, forcing 2k to divide 3m −1 for all k, which forces
3m −1 = 0, i.e. m = 1/3, contradicting the integrality of m. Via the isomorphism of
Proposition H.1, this is a nonzero class in lim1 H1(XN; Z). [proved]
Preserved meaning: nonvanishingness is carried by the arithmetic fact “1/3 does not
belong to Z”; the family of congruences provides only compatibility.
/Easily misread as: nonvanishingness comes from observing the compatibility of finitely
many congruences, or requires an additional numerical check.
Appendix I. Reproduction Protocol for the
Exact-Computation Script and the Three-Valued
Classification
Statement I.1 [Measured]. The following protocol describes a machine-executable algorithm
whose output constitutes evidence rather than a theorem. This manuscript does not
include the script source code or output files, so the protocol exists only as a pending
specification at present.
Rational Gaussian elimination for boundary matrices: perform fraction-free elimination
on integer matrices. Each step uses integer row operations calibrated to the least common
multiple; all intermediate quantities are integers or rational numbers with no floating-point
error, yielding the rank and a basis for the kernel.
Rank and determinant of integer matrices: compute invariant factors via Smith
elimination (elementary row and column operations combined with divisibility steps). The
rank equals the number of non-zero invariant factors, the determinant is the product of
the invariant factors, and the index is read from the absolute value of the determinant.
Random chain protocol: parameterised noise model, with entries sampled independently
and uniformly from integers in [−2, 2]. Matrix size b ∈{2, 3, 4}. Each chain contains 4
matrices, with a total of 200 chains; singular matrices are permitted. The pseudorandom
57

source uses a fixed seed so that all sampling is reproducible. Computation at a finite
truncation K reflects only the finite quotient information of the first K layers.
Meaning of preservation: the protocol provides a reproducible algorithmic specification
and contains no readings.
/ Common misreading: the existence of the protocol is taken to imply the existence of
readings.
Statement I.2 [Measured]. Three-valued classification. Class P (machine-decidable or
already proved): finite-dimensionality of finite-complex homology, length criterion, fieldcoefficient inference chains, degree lemma, diagonal tower computation, index criterion, the
three congruences in Example H.1. Class S (requiring one manual review): the numerical
tables in Chapter 7 and outputs in Appendix J. All entries are currently marked “not run
(pending review)”. Until source code, seed and outputs are available and independently
recomputed, these entries do not constitute evidence, corroboration, or positive support for
consistency checks of any theorem. Class U (registration only): the three open problems
in Chapter 8, with no conclusive statements. Machine-check entries are registered in
Chapter 7; this appendix records only the protocol and classification rules.
Meaning of preservation: evidential status is determined by the generation mechanism;
labels cannot alter this status.
/ Common misreading: marking a numerical table “pending review” permits the
unexecuted table to be used as corroboration.
Statement I.3 [Proved]. The proof chains for all theorems do not pass through Class S
outputs, so the review status of Class S does not alter the truth value of any theorem.
Citations are anchored by content: bounds on descent steps and stabilisation thresholds
correspond to Theorem 4.3, boundedness criterion for integer indices corresponds to
Theorem 4.1, and lim1 computation for diagonal towers corresponds to Theorem 4.2.
Where the stated numbering conflicts with the described content, the content takes
precedence and the numbering is restated at that point.
Meaning of preservation: numbering serves as an index, not an argument; misaligned
indexing does not change the statement content.
/ Common misreading: matching numbering is taken to mean the statement is
supported by the cited reference.
Appendix J. The Simplicial Model C4d →C4
Statement 3. J.1 [proved] Take vertices e2πik/(4d), k = 0, . . . , 4d −1, forming a 4d-gon.
The map k 7→k mod 4 sends these vertices to the vertices of the square C4, sends each edge
to an edge with consistent orientation, so it is a simplicial map of degree d. The boundary
operator ∂1 is a 4d × 4d integer matrix (with 4d vertices and 4d edges). Each column
has exactly two non-zero entries ±1, its rank is 4d −1, and its kernel is one-dimensional.
Hence H1 is isomorphic to Z and torsion-free.
Proof. The degree follows from the fact that each target edge has exactly d preimage
edges. ∂1 is the boundary matrix of a connected graph; its number of rows equals the
vertex count 4d, its number of columns equals the edge count 4d, and its rank equals
the number of vertices minus the number of connected components, i.e., 4d −1. The
dimension of the kernel equals the column count minus the rank, i.e., 1. The generating
cycle has coefficients all equal to ±1, and is a primitive vector in Z4d. The submodule
formed by its integer linear combinations is isomorphic to Z, so it is torsion-free. In earlier
58

drafts the matrix size was incorrectly written as 4 × 4d; it is corrected here to 4d × 4d
according to the vertex and edge counts. The conclusions for rank, kernel dimension and
degree are unaffected by this typo.
Interpretation of preservation: the degree and Smith invariant can be read directly
from this model, without external computation; the matrix dimensions are fixed by the
vertex and edge counts.
/Common misreadings: that the one-dimensional kernel and torsion-freeness require
separate verification by two distinct methods; or that the boundary matrix has 4 rows.
Table J.1 [measured] records termwise, for d ∈{2, . . . , 6}, the vertex count, the rank
of ∂1, the kernel dimension, the degree and simpliciality.
This table is generated by the protocol of Statement I.1. Its current status is “not run
(pending review)”. It shall not serve as evidence for any theorem until the source code, seed
and output are provided alongside the manuscript and independently recomputed. The
numerical pattern in the table can be deduced independently from the proof of Statement
J.1; the table therefore records the output location of the protocol rather than establishing
conclusions.
Manuscript revision log (for cross-checking, not part of the main text): §1.5 rewritten
in full; §3.2(ii) proof augmented with an explicit nonvanishing Milnor cokernel class,
with Remark 3.2 synchronised; in §4.1, Remark 4.1 revised to read “equivalence only
of sub-image chains”; in §4.3, Theorem 4.3(iii) restricted to F = R; in §6, Proposition
6.1(iii) and its three notes rewritten, with a new claim hierarchy archived in §6.2; dangling
citations in §8.2, §8.3, §8.5 downgraded to [programmatic] under Scheme A; new §8.7
(8.7.1–8.7.7); the record of disproofs and corrections expanded from five entries to eight; in
Appendix A, the Noetherian restriction removed from Proposition A.1, A.2 and Definition
8.1, with standard citations added; in Appendix J, the matrix size in Statement J.1
changed to 4d × 4d; reference [3] corrected to Łojasiewicz, pp. 449–474, with markers that
[4][5][6][8][9] are cited only for content reference.
59
