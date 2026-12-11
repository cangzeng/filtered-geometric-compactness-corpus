<!-- text track of attachments/Filtered Geometric Compactness D; The Vanishing Boundary for Torsion Growth and the Free-Torsion Decomposition of Mixed Towers.pdf
     sha256(pdf) = 835fc1870fe27730069b9e1617dde60a0dfd18a26c01dc04d1f40635a72bd92b
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume D of the Filtered Geometric Compactness series -->

Filtered Geometric Compactness D: The Vanishing
Boundary for Torsion Growth and the Free–Torsion
Decomposition of Mixed Towers
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 28, 2026
Abstract
A filtered geometric system is given by an N-indexed inverse system of nested
finite complexes together with its homology transition maps, and the vanishing
of the first derived limit lim1 decides whether the strict limit and the homotopy
limit agree. The earlier volumes of this series characterised vanishing and failure on
three separate levels — finite length, integer-coefficient circle towers, tame definable
families — and three times registered the same open inference: that torsion in the
integral homology growing without bound with the level would destabilise the image
chain and make lim1 nonzero. This volume addresses that inference directly. The
conclusion is that it splits into two mechanisms which have been conflated, and that
the half reading “unbounded torsion ⇒failure” does not hold.
The main result is a free–torsion decomposition: for an N-tower of finitely
generated Abelian groups AN ∼= Zr ⊕TN with TN finite, the homomorphisms
from torsion to free part vanish, the morphisms are upper triangular in blocks,
the projection π onto the free component is a morphism of inverse systems, and
lim1 A ∼= lim1 F; the order of the torsion may grow without bound while vanishing
is unchanged. In the constant-rank full-rank case a structural decomposition of
mixed towers is given in addition: the standard building blocks are the Smith
normal form and the torsion elementary divisors, the morphisms are π and satisfy
three compatibility laws of composition, the decomposition is AN ∼= FN ⊕TN, and
boundedness of the free Smith index chain is equivalent to the vanishing of lim1.
The sufficient direction of that equivalence uses only “subgroups of bounded index
in a finitely generated free group are finite” and is self-contained and elementary;
the reverse implication, in the rank-one case or when the transition matrices can be
diagonalised simultaneously, is a self-contained construction by p-adic truncation,
the Chinese remainder theorem and diagonal killing, while in the general case of rank
r ≥2 and non-diagonal transitions it depends on the criterion “ML is equivalent to
lim1 = 0” for inverse sequences of countable Abelian groups (Gray 1966; Emmanouil),
a dependence registered throughout as D1 and not to be passed off as an independent
proof.
Dependency grading and the calibration of criterion strength are collected in
a dedicated chapter. There are three grades: D0 is self-contained and elementary,
using only the Milnor exact sequence, the vanishing of homomorphisms from torsion
to free part, the finiteness of bounded-index subgroups, the stability of descending
1

chains in terms of finite length, and elementary properties of the Smith normal
form; D1 depends on the countable-tower criterion above and is irremovable only
for r ≥2 with non-diagonal transitions, descending to D0 when r = 1 or when
simultaneous diagonalisation is possible; D2 depends on the Adamaszek–Adams
theorem on the homotopy type of Vietoris–Rips complexes of finite point sets on the
circle and is used only for the first Betti bound of sampling complexes at general
scale. That chapter gives a sub-item by sub-item dependency table, an inheritance
rule (a downstream citation must state explicitly within its own statement the grade
of the sub-item cited and the condition for its downgrading; an ungraded citation
is treated at the highest grade), a self-contained coverage statement (the rank-one
branch covers circle towers and circle samplings whose bases are consistent across
levels, the simultaneously diagonalisable branch covers Moore ×p and product-type
towers, and general r ≥2 non-diagonal o-minimal families lie outside the coverage),
and a reading-versus-strength calibration. Level and dependency grade are two
independent dimensions: L4 means syntactic completeness of the paradigm and does
not mean that the reverse implication of its necessary-and-sufficient criterion is D0;
the two cannot substitute for each other.
The machine-check ledger is read-only. The engine runs with a fixed seed, the
two implementations share no critical decision logic, all arithmetic is integer and
rational, and no floating point enters the evidence. The nine readings R1 to R9 are
all frozen at F-v, registered as an external ledger, their line numbers and readings
are not rewritten, and numerical observations are not written as theorem constants.
The correspondence of readings to theorem sub-items is registered sub-item by
sub-item, together with the range that is not supported: R1 and R2 support the
length budget of the torsion component and do not support the index criterion of the
free component; R3 supports the residue classes 11, 171, 2731 of the circle tower and
the levelwise congruences, and does not support the number of descents of the whole
chain, nor the composite case; the branch-II determination of the torsion component
in R4 cites the free–torsion separation and supports only the separation, not the
reverse implication; R5 supports the claim that the length and index counts cannot
replace each other; R6 supports that the timing of stabilisation is not controlled
by the dimension; R7 and R9 are confined to the one-dimensional case of circle
sampling, the first Betti bound at general scale is supported by D2, and R9 re-checks
only the chord-structure counterexample; R8 is a logical combination reading and
supports only the dichotomy. None of the nine readings independently verifies the
reverse implication for r ≥2 non-diagonal, and that sub-item is registered as having
no supporting reading. The two corrections and one audit-added reading at the
implementation level are all kept in the original ledger, not silently deleted, and
change no dependency grade of any theorem.
The integral criterion for tame families reduces to an explicit integer procedure
on finite simplicial chain complexes: triangulation supplies finite generation of the
integral homology at each level, the Smith invariants of the boundary matrices
give the free rank and the torsion elementary divisors, and the Smith indices of
the transition matrices decide whether the image chain is bounded; the cost is
estimated in three parts, the single-level Smith form, the transition Smith form,
and the index arithmetic. The triangulation procedure itself does not guarantee
that a uniform basis across levels can be chosen so that the transition matrices are
simultaneously diagonal, so on general non-diagonal families this criterion is a D1
conditional conclusion, descending to D0 only for product-type or rank-one fibres;
this volume makes no decidability claim for general computable sequences.
On the sampling side, the Vietoris–Rips complex of equidistant points on the
2

circle has first Betti number at most one for t > 0 and is trivial at t = 0; the first
scale is read off directly from the n-cycle skeleton, and general scales are supported
by D2. Hence the necessary channel of failure for sampling towers is growth of the
free index rather than growth of torsion; whether a concrete sampling rule realises
that channel is left open, neither constructed nor excluded.
Finally an explicit dichotomy is given: the Moore projection tower realises unbounded torsion order with lim1 = 0, while the circle tower realises an unbounded free
index with lim1̸ = 0, the nonzero class being given by the compatible residue sequence
of 1/(d + 1). The whole text is stated under the three-family labelling methodology, each numbered statement carrying exactly one of [PROVED], [MEASURED],
[PROGRAMMATIC]: [PROVED] means a complete proof chain, [MEASURED] a
numerical observation that is evidence and not theorem, [PROGRAMMATIC] a
conjecture or a plan that may not be cited by any downstream argument unless
explicitly marked; each numbered statement also carries a line giving the meaning
preserved and the reading that is easily mistaken.
Keywords: inverse systems; first derived limit; Mittag–Leffler condition; finitely generated
Abelian groups; Smith invariants; torsion; tame geometry; Vietoris–Rips complexes;
dependency grading
1
Introduction
1.1
Origin of the Problem
A filtered geometric system consists of a family of nested finite complexes KN together
with homology transition maps ρ(N, M): Hq(KM) →Hq(KN). As soon as the first
derived limit lim
←−
1 Hq(KN) vanishes, the Milnor exact sequence guarantees that the strict
inverse limit agrees with the homotopy limit, so that limit-level diagnoses can be read off
from the honest limit without contamination by phantom terms. The standard sufficient
condition for the vanishing of lim
←−
1 is the Mittag–Leffler condition: for each N, the image
chain im ρ(N, M) (M ≥N) is eventually constant.
Earlier instalments of this series have broken this matter apart on three levels. The
finite-length paper proved, within module categories over a ring, that termwise finite
length already forces image stabilisation, so that lim
←−
1 equals zero, and gave an exact
description of the stable kernel and the number of strict descents; the integer-coefficient
circle-tower paper wrote vanishing as a fourfold characterisation—ML, lim
←−
1 = 0, bounded
index, and eventual units in degree—and gave the window upper bound together with
the negative conclusion that per-object data cannot delimit the stabilisation window;
the tame paper proved that o-minimal definable families automatically satisfy ML with
lim
←−
1 = 0 over arbitrary field coefficients, and gave on integer-lattice constant-rank towers
a Smith-invariant criterion together with the exact computation of d-adic quotients.
The three papers each close with one question pointing in the same direction: does
there exist a geometrically sourced filtered family for which the torsion of integer-coefficient
homology grows without bound in layer, so that lim
←−
1 occurs in a geometric manner; after
towers formed by inclusion from fixed-dimension point-sampling families, do they contain
torsion groups of unbounded order so that Betti numbers stay bounded while ML fails;
and does tameness constrain this answer. The same inference registered three times in
three contexts is the true and only main gap of this series.
3

1.2
Mechanisation of the Inference and the Three-Sentence
Registration
The main inference contains an arithmetic part that can be directly adjudicated by
machine check: it binds “unbounded torsion order” to “failure of image stabilisation”. The
quantities computed in this paper are the Smith index chain of a tower of finitely generated
abelian groups, the p-torsion valuation chain, the stable kernel and the number of strict
descents, the block behaviour of the Milnor map, and the exact rank of the boundary
matrix of sampling complexes on the circle. Machine check precedes writing; all nine
groups of readings are consistent and frozen in the ledger. The framework-level signals are:
the Moore projection tower with unbounded torsion order 3N has an image chain with
zero strict descents, ML holds, and lim
←−
1 = 0; the circle tower with unbounded free index
2N has an image chain with infinitely many strict descents, ML fails, and lim
←−
1̸ = 0. The
half “unbounded torsion ⇒failure” of the main inference is a false premise and requires
positive reconstruction rather than being left on the open ledger.
1.3
List of Results
Free–torsion separation (L3). Morphisms of a termwise finitely generated abelian
group tower are upper-triangular block; homomorphisms from torsion to free are zero;
the projections onto free components are morphisms of inverse systems; and lim
←−
1 A and
lim
←−
1 F are naturally isomorphic. Unbounded torsion order neither breaks ML nor produces
lim
←−
1. The tower-level isomorphism and the vanishing of the torsion component of this
result are self-contained elementary; the failure implication from unbounded free index is
self-contained in the rank-one or simultaneously diagonalisable cases, while in the general
non-diagonal rank case it relies on the decidability theorem for countable towers.
Mixed tower structure decomposition (L4). Under constant rank and full rank,
the standard building blocks are the Smith normal form and the torsion elementary
divisors, the morphisms are π satisfying three composition compatibility laws, and the
decomposition is AN ∼= FN ⊕TN; boundedness of the free Smith index chain and vanishing
of lim
←−
1 are mutually equivalent. The sufficient direction is self-contained; the reverse
implication in the general-rank case is a conditional conclusion, with two further selfcontained constructions given in the rank-one and simultaneously diagonalisable cases;
in the simultaneously diagonalisable case with unbounded index, lim
←−
1 is uncountable,
explicitly the quotient by the d-adic completion.
Integer-coefficient computable criterion for tame families (L3). Vanishing of
integer-coefficient lim
←−
1 holds if and only if the free-rank Smith index is eventually bounded;
the decision can be carried out on the integer matrices of finite simplicial chain complexes,
with the cost estimated in three parts. This criterion is a conditional conclusion for general
non-diagonal o-minimal families and is self-contained only for product-type or rank-one
fibres; no claim of decidability for general computably presented towers is made.
Exclusion of torsion sources from sampling complexes (L3). The first Betti
number of the Vietoris–Rips complex of an n-point sample on the circle is at most one,
so integer-coefficient first homology supplies no source of unbounded torsion growth; if
failure of a sampling tower occurs, it can only come from growth of the free index. The
bound at general scale is supported by the Adamaszek–Adams theorem, the bound at
the first scale is read directly from the n-cycle skeleton, and the chord-structure reading
delimits the boundary of applicability of the latter argument.
4

Dichotomy and explicit realisation (L3). Unbounded torsion order with termwise
finiteness forces ML to hold and lim
←−
1 = 0, realised by the Moore projection tower;
unbounded free index forces ML to fail and lim
←−
1̸ = 0, realised by the circle tower, with
the nonzero class given by a compatible sequence of residues. The two realisations merge
the scattered piZ counterexamples, the circle tower, and the circle polynomial examples
into a single dichotomy.
1.4
Status, Scope, and Discipline
All conclusions are confined to the scope of N-indexed towers, finitely generated abelian
groups, exact integer arithmetic, and explicit integer transition matrices. This paper
claims neither that any concrete sampling rule does nor does not produce unbounded
index; nor that tameness excludes integer-coefficient failure; nor any decidability claim for
towers given in general computable form. The five theorems are all fully proved, and the
nine groups of readings are all finite verifications; the readings serve only as corroboration
and are not written as theorems.
The dependency boundary must be marked already at the introduction. The whole
paper is registered under a three-level dependency grading: D0 is self-contained elementary;
D1 relies on the decision theorem “ML is equivalent to lim
←−
1 = 0” for inverse sequences
of countable abelian groups, which is irremovable only in the non-diagonal case r ≥2
and drops to D0 in the rank-one or simultaneously diagonalisable cases; D2 relies on the
Adamaszek–Adams theorem. Whenever a subitem of D1 or D2 is cited, the grade and
the downgrade condition must be written out explicitly inside the statement; it is not
permitted to write merely “by such-and-such a theorem”. Level and dependency grade
are independent of each other: L4 means that the paradigm syntax is complete, not that
the reverse implication of its necessary-and-sufficient criterion is D0. The self-contained
coverage is: the rank-one branch covers the circle tower and circle sampling with a basis
choice consistent across layers; the simultaneously diagonalisable branch covers Moore×ptype and product-type towers; general non-diagonal o-minimal families with r ≥2 lie
outside the coverage, and their necessity-and-sufficiency is a conditional conclusion.
Statements throughout are presented according to the three-family tag methodology.
Each numbered statement carries one of the tags [proved], [measured], or [programmatic]:
[proved] means a complete proof chain; [measured] means a numerical observation, which
is evidence rather than a theorem, must not be written as a theorem constant, and must
not be passed off as an external adjudication; [programmatic] means a conjecture or a
plan, which may not be cited by any downstream argument unless marked. The sources
of machine-check numerical values are in every case registered as an external ledger,
with line numbers and readings left unrewritten; implementation-level corrections and
review-added readings are kept in the original ledger, not silently deleted, and do not
change the dependency grade of any theorem. Each numbered statement is additionally
accompanied by a line “preserved meaning / easily misread as”.
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
5

2
Machine-Check Ledger and Frozen Readings
2.1
Engine and the dual-path discipline
The engine chain_engine.py, seed 20261126, outputs chain_ledger.json; the complete
ledger is given in the appendix. Path A is the object-level implementation: it enumerates
the set of subgroup indices, tracks the image chain element by element, computes ranks
of integer boundary matrices by exact Fraction elimination, and compares lattice chains
via integer determinants. Path B is the formula-level implementation: length and Ω
counting, index-doubling counting, Smith invariants and divisibility chains, independent
recomputation of modular-inverse residue columns, and graph-theoretic formulas. Apart
from the input, the two paths share no decision logic. All arithmetic is integer and
Fraction rational; no floating point participates in the evidence. The prerequisites are
N-indexing, finitely generated Abelian groups, and exact integer arithmetic. Readings are
uniformly F-v, the theorem bodies are F-i, and no reading may be written as a theorem.
One independence gap must be declared separately: both paths of R1 rely on the
object fact that the modular projection is surjective. This is cross-validation of two
implementations of an isomorphism and does not pose as two independent evidence
chains. In the remaining eight groups, Path A and Path B proceed respectively by object
enumeration and by arithmetic formulas, with no sharing of key code.
2.2
Reading R1: Moore projection tower
Specification: AN = Z/3N, ρ(N, M) is the projection modulo 3N, N = 0..13. Path A
directly records the set of subgroup indices containing the image of the element 1;
the number of strict descents is zero. Path B uses doubling counting with the index
[AN : im ρ(N, M)] = 1 constant, giving zero strict steps. The outputs agree 14/14, all
strict descents zero. This reading shows only that the image chain remains stable even
when the torsion order 3N is unbounded; since both paths share the surjectivity fact, it
serves merely as F-v corroboration. It provides object-side support for sample A of the
R8 dichotomy.
2.3
Reading R2: length budget of the Moore ×p tower
Specification: AN = Z/3N, ρ(N, M) = ×3M−N, N = 1..12. Path A tracks the image
3M−NZ/3N of length N −(M −N), strictly descending step by step on the interval from
M = N to M = 2N. Path B gives the same value via ℓ(Z/3N) = Ω(3N) = N and
the stable kernel SN = 0. The outputs agree 12/12; at N = 1/3/6/10 the strict steps
are respectively 1/3/6/10. This reading separates two things: a large torsion order by
itself is not a budget—length is the budget. It provides boundary-side corroboration for
Theorem 1’s “finite torsion components automatically satisfy ML”.
2.4
Reading R3: free index and residue column of the circle
tower
Specification: d = 2, finite window K = 12. Path A counts strict descents within the
window using the index chain [Z : 2tZ] = 2t, obtaining 12; the image chain of the circle
tower itself strictly descends infinitely many times, and 12 is only the finite-window reading
6

at K = 12, not the descent count of the full chain. Path B independently recomputes,
via modular inverses, the residue column of 1/(d + 1) in Zd; at k = 4/8/12 it obtains
11, 171, 2731, satisfying 3ak ≡1 (mod 2k) layer by layer, pairwise compatible, and with
3ak −1̸ = 0 as integers. The two paths agree. This supports Theorem 2’s uncountability
and Theorem 5’s nonzero-class realisation. F-v corroboration.
2.5
Reading R4: component separation of the mixed tower
Specification: AN = Z ⊕Z/3N, ρ(N, N + 1) = (×2, projection), N = 0..11. Path A
tracks the full group element by element: the free index 2N yields 11 strict steps, and the
torsion-component image is constantly 1. Path B takes the three-layer residue column of
1/3 as the nonzero-class criterion for the free component, and treats the torsion component
by “each term finite ⇒ML ⇒lim1 = 0”. The outputs agree: the free strict steps are 11,
image stabilisation of the torsion component holds, and lim1 is contributed solely by the
free component. This reading is the core numerical support for Theorem 1 and Theorem 2.
F-v corroboration.
2.6
Reading R5: separation of the two counting specifications
Specification: the lattice chain I2 ⊃diag(2, 2) ⊃diag(4, 8). Path A obtains 2 strict
steps by integer determinant comparison. Path B gives the bound ⌊log2 32⌋= 5, and
2 ≤5. A separate finite-group specification computes Ω(3k) = k (at k = 1..7 yielding
1..7), which is distinct from free-lattice doubling counting. The two paths agree. This
reading prevents conflating the “Ωbudget” with the “index-logarithm budget”, and directly
supports Theorem 2’s Smith specification. F-v corroboration.
2.7
Reading R6: stabilisation timing is not controlled by
dimension
Specification: constant fibre F 2, the unique non-identity step is the projection killing the
second coordinate, g(0) = 0..20. Path A tracks image dimensions step by step, obtaining
M0(0) = g(0) + 1; Path B uses the same formula. The outputs agree 21/21: M0(0) ranges
over 1 to 21 while the dimension is constantly 2. This reading shows that no uniform
stabilisation bound exists, while ML itself is unaffected by stabilisation delay; it marks the
boundary that Theorem 3’s algorithm decides only “whether stable” without committing
to “when stable”. F-v corroboration.
2.8
Reading R7: first Betti number of the circle sampling
complex
Specification: n = 6/8/10/12 equally spaced points on the circle. Path A constructs the
integer boundary matrices ∂1, ∂2 and computes ranks by Fraction elimination; at the
tight threshold t = 1/n it obtains b1 = 1, and at the wide threshold t = 0.45 it obtains
b1 = 0. Path B computes against the connected 1-skeleton graph formula E −V + 1 = 1.
The outputs agree 8/8. This reading supports Theorem 4: the one-dimensional homology
of circle sampling provides no source of unbounded torsion growth; if the sampling tower
fails, the failure must occur on the free index. However, Path B’s formula in R7 holds
only when the 1-skeleton is an n-cycle (first-order scale 1/n ≤t < 2/n); at general scales
7

the matter is delineated by R9, and b1 ≤1 is given by the Adamaszek–Adams theorem.
F-v corroboration; it does not replace the theorem on general sampling towers.
2.9
Reading R8: dichotomy ledger
Specification: sample A takes torsion order 312 unbounded, each term finite, ML holds,
lim1 = 0; sample B takes free index 212 unbounded, ML fails, lim1̸ = 0. All assertions of
both samples hold simultaneously. This reading is a direct refutation of the main inference
and the entry point of its reconstruction: “unbounded torsion” and “failure” are split onto
two different channels, supporting Theorem 5. It is a logical composition reading, not an
independent dual-path verification, and serves only as F-v corroboration.
2.10
Reading R9: chord structure of the wide-threshold
1-skeleton (added under forced review evidence, A-2)
Specification: the circulant graph Ck
n, each vertex connected to ±1, . . . , ±k, giving nk
undirected edges in total (k = ⌊nt⌋). Path A constructs the integer incidence matrix
and uses Fraction elimination to compute the dimension of ker ∂1; Path B uses the
graph-theoretic formula E −V + 1 = n(k −1) + 1. The outputs agree 4/4: n = 7, k = 2
gives 8; n = 8, k = 2 gives 9; n = 9, k = 3 gives 19; n = 10, k = 4 gives 31. This
reading delineates the scope boundary of R7’s Path B formula: at k = 1 (first-order scale),
ker ∂1 = 1 and the 1-skeleton is exactly an n-cycle; at k ≥2, ker ∂1 = n(k −1)+1 > 1, and
the claim “the 1-skeleton is an n-cycle subgraph” is false. At general scales the conclusion
b1 ≤1 is instead supported by the Adamaszek–Adams theorem and is not derived from a
subgraph argument. The reading directly re-checked the n = 7, k = 2 counterexample
supplied by external review. F-v corroboration.
2.11
Grading, retraction, and ledger status
All nine readings are F-v; the theorem bodies are F-i. The engine itself corrected two
entries: E-1 records that R4’s first draft wrote the strict steps of the image chain of K
points as K, whereas the value is K −1; after re-running, the count was locked at 11. The
nonzero-class criterion had been mistakenly written as a self-comparison that is identically
false; it was changed to a three-item criterion—three-layer residues pairwise distinct,
layer-by-layer congruence, and integer nonzero. E-2 records that R9’s first draft used a < b
to filter directed edges and thereby missed the edges crossing 0; it was changed to forward
generation followed by undirected deduplication, and re-locked after 4/4 agreement. R9,
added under forced review evidence, is registered as A-2. All three are corrections made
before the first number-lock or at the review stage; they do not retroactively alter existing
readings and are not silently deleted. The ledger also records the residuals and their
restart conditions; see the final chapter. No entry was retroactively altered after being
written down.
8

3
Preliminaries: Inverse Systems, Block Structure and
Finiteness Supply
3.1
Inverse systems and the Milnor map
Take N with its usual total order. An N-indexed inverse system in the category of Abelian
groups consists of a family of objects AN and morphisms ρ(N, M) : AM →AN (N ≤M)
satisfying ρ(N, N) = id and ρ(N, M)ρ(M, K) = ρ(N, K). The functor lim is left exact
and N has cohomological dimension one, so the only derived functors are lim and lim1.
Write d : Q
N AN →Q
N AN for d((aN)) = (aN −ρ(N, N + 1)(aN+1)); the Milnor exact
sequence is
0 →lim AN →
Y
N
AN
d−→
Y
N
AN →
1
lim AN →0,
(1)
so lim1 AN = coker d. The system is said to satisfy ML if for every N there exists M0 ≥N
such that im ρ(N, M ′) = im ρ(N, M0) for all M ′ ≥M0. In the category of modules over
a ring, it is a classical theorem that ML implies lim1 = 0; this paper uses only this
implication and does not assert its converse in the module category over a general ring.
The converse is invoked only within the explicitly delimited range below: for countable
inverse sequences of Abelian groups, ML is equivalent to lim1 = 0 (Gray 1966; Emmanouil
states this equivalence explicitly in the introduction to his paper on the structure of
lim1 and points to earlier literature). This equivalence is not a fact of general module
categories; this paper only records the literature dependency and does not use it beyond
that range. The stable kernel and the strict descent count follow the conventions of the
first paper: SN = T
M≥N im ρ(N, M), and s(N) is the number of strict inclusions in the
image chain; when the terms have finite length, s(N) ≤ℓ(AN) −ℓ(SN). [Proved]
What is preserved: this paragraph fixes the Milnor presentation of lim1 and the imagechain definition of ML, and places “ML⇒lim1 = 0” and “lim1 = 0 ⇒ML” under different
categorical hypotheses. / Commonly misread as: on a countable tower of Abelian groups
“ML⇔lim1 = 0” is an unconditional elementary fact, and hence may be transplanted at
will to the module category over an arbitrary ring.
3.2
Block structure and homomorphism constraints for finitely
generated Abelian groups
A finitely generated Abelian group A decomposes as A ∼= Zr ⊕T, where r is the free rank
and T is a finite torsion subgroup. The decomposition is unique up to isomorphism, and
the elementary divisors of T are unique. This paper fixes one decomposition and writes
FN ∼= ZrN for the free summand and TN for the finite torsion summand.
Lemma 3.1. [Proved] If T is a finite group and F is a free Abelian group, then
Hom(T, F) = 0.
Proof. Take x ∈T; there exists k ≥1 with kx = 0. For any φ ∈Hom(T, F) one has
kφ(x) = φ(kx) = 0. A free Abelian group has no nonzero elements of finite order, so
φ(x) = 0. Since x is arbitrary, φ = 0.
What is preserved: a homomorphism from a finite torsion group to a free group can
only be zero; this is the sole source of the upper-right zero block in the block uppertriangular form. / Commonly misread as: this zero block may be generalised to “the
9

torsion summand does not affect the free summand at any level”, whereas in fact it only
cuts off Hom(T, F) and does not cut off Hom(F, T).
Consequently, any homomorphism ρ : AM →AN necessarily has, under the block
decomposition A = F ⊕T, the upper-triangular block form
ρ(N, M) =
"
α(N, M)
0
γ(N, M)
δ(N, M)
#
,
(2)
where α : FM →FN, γ : FM →TN, δ : TM →TN. The vanishing of the upper-right corner
is guaranteed by Lemma 3.1; this is one of the load-bearing points of the whole paper: it
decouples the free-summand equations from the torsion-summand input. The lower-left
corner γ is in general nonzero; it feeds free input into the torsion equations but does not
contaminate the free equations in return.
Lemma 3.2. [Proved] If ρ is coherent, then α and δ are each coherent, and γ satisfies
γ(N, K) = γ(N, M)α(M, K) + δ(N, M)γ(M, K).
Proof. Expand ρ(N, M)ρ(M, K) = ρ(N, K) block by block.
The upper-right block
is α(N, M) · 0 + 0 · δ(M, K) = 0, consistent with the upper-right block of ρ(N, K).
The upper-left block gives α(N, M)α(M, K) = α(N, K); the lower-right block gives
δ(N, M)δ(M, K) = δ(N, K); the lower-left block gives
γ(N, M)α(M, K) + δ(N, M)γ(M, K) = γ(N, K).
What is preserved: α and δ each constitute an N-indexed inverse system, and γ is
the extension data between the three systems. / Commonly misread as: the coherence
equation for γ is mere bookkeeping and contributes nothing to lim1; in fact, under the
condition that the torsion summands have finite length term by term, γ only affects the
connecting homomorphism at the lim level.
Therefore F• = (FN, α(N, M)) and T• = (TN, δ(N, M)) are both N-indexed inverse
systems, and the levelwise projection πN : AN →FN is a morphism of inverse systems, since
πNρ(N, M)(x, y) = α(N, M)x = α(N, M)πM(x, y). This structure-preserving property is
used directly in the L4 normal-form statement of the mixed tower. [Proved]
What is preserved: the block decomposition is functorial at the level of inverse systems;
the free-summand tower and the torsion-summand tower are each systems in their own
right. / Commonly misread as: π is a split natural morphism; in fact the splitting is not
canonical, and γ measures precisely the part by which the splitting fails to be a tower
map.
3.3
Smith invariants and index conventions
Let α : Zr →Zr have full rank. Its Smith normal form is diag(d1, . . . , dr) with d1 | d2 |
· · · | dr, and the sublattice index is [Zr : im α] = Q di = | det α|. For a tower of constant
full rank, the LM = im α(N, M) form a descending chain of lattices in Zr; the index
I(M) = [Zr : LM] is monotonically nondecreasing in M and forms a divisibility chain;
nested sublattices of equal index must coincide, so the image chain is stable if and only if
the index sequence is bounded, if and only if it is eventually constant. A strict inclusion
LM+1 ⊊LM implies I(M + 1) ≥2I(M), hence the number of strict descents is at most
10

⌊log2 I⌋. The above equivalence uses only the elementary fact that “among the subgroups
of a finitely generated free group there are only finitely many with bounded index”, and
does not use the countable-tower theorem. [Proved]
What is preserved: on a tower of constant full rank, “bounded index” and “stable
image chain” are mutually necessary and sufficient, and the number of strict descents
has a logarithmic upper bound. / Commonly misread as: this equivalence automatically
yields a necessary-and-sufficient criterion for lim1 = 0, i.e. “bounded index” is directly
identified with “vanishing of lim1”; this identification is self-sufficient only in rank one or
when the maps can be simultaneously diagonalised, and the equivalence in general rank is
given in dependency grading table D1.
Another convention comes from length: if each term has finite length, the number
of strict descents is at most ℓ(AN) −ℓ(SN), which for a finite group AN may be written
Ω(|AN|), where Ωcounts prime factors with multiplicity. The two conventions count
different objects: the Ωconvention counts the total budget of prime factors, the ⌊log2 I⌋
convention counts the number of doublings. The machine-check (self-certified) reading R5
of this paper gives the split 2 ≤5 and Ω(3k) = k, and forbids adding them or substituting
one for the other; this reading is evidence, not a theorem. This paper uses only the Smith
index convention on the free summand and only the length convention on the torsion
summand, the two being connected by the free–torsion separation theorem. [Proved]
What is preserved: the free summand uses the index convention, the torsion summand
uses the length convention; the two budgets may not be mixed. / Commonly misread as:
the two conventions may be added into a single budget, or may be substituted for one
another.
3.4
Length supply and tame geometry
The length ℓ(M) of a module M over a ring is the supremum of the lengths of strictly
descending chains of simple quotient factors. A Z-module has finite length if and only
if it is a finite group; the length of a finite-dimensional vector space over a field equals
its dimension. In any o-minimal structure over the real field, every definable set admits
a triangulation as a union of finitely many open simplices, so the integral homology
is finitely generated in each dimension, and finite-dimensional in each dimension with
field coefficients. This supply does not depend on compactness, and no property of the
comparison map is used.
Combining the triangulation supply with the block decomposition yields the correct
reading for tame families with integer coefficients: in each layer Hq(XN; Z) ∼= Zbq ⊕TN
with TN finite. The free vanishing with field coefficients comes from finite length; with
integer coefficients the free rank bq is bounded but Zbq has infinite length, so freeness
of vanishing fails. Whether the failure occurs is not determined by bq but by the Smith
index of α; the sufficient direction of this criterion is D0, the reverse implication in the
general-rank non-diagonal case is D1, and its grading and inheritance rules are given in
3.7. [Proved (supply part) / D1 (reverse direction of the criterion)]
What is preserved: an o-minimal family yields finitely generated integral homology
in each layer, so the free–torsion decomposition is available. / Commonly misread as:
the triangulation supply simultaneously yields that α can be simultaneously diagonalised;
triangulation only guarantees that the matrix exists, not that its Smith structure is simple,
nor that a uniform diagonal basis across layers exists.
11

3.5
Block action of the Milnor map
Write a ∈Q AN as aN = (xN, yN) with xN ∈FN, yN ∈TN. By the block form (2) and
the right-hand zero block, the components of the Milnor map satisfy
(da)F
N = xN−α(N, N+1)(xN+1),
(da)T
N = yN−γ(N, N+1)(xN+1)−δ(N, N+1)(yN+1).
(3)
This formula is the core of the proof of free–torsion separation: the free equations read
only free variables, the torsion equations read both free and torsion variables, and the
information flow is one-way. Hence the cokernel of the free summand can be defined
independently, and the projection of im d to the free summand is exactly the image
of dF. This one-way property is not an extra hypothesis but a direct consequence of
Hom(T, F) = 0. [Proved]
What is preserved: the free-summand equation of d is completely decoupled from the
torsion variables, and the free part of lim1 can be computed independently. / Commonly
misread as: the torsion summand does not appear in the Milnor equations; in fact the
torsion equation contains γ(xN+1), so free input does enter the torsion equations, except
that the right-hand side of the torsion equation lands in a system of finite length term by
term, dT is always surjective, and any free input can be absorbed.
3.6
Scope, hypotheses and prohibition of extrapolation
The hypotheses of this paper are: N-indexing, each term a finitely generated Abelian
group, and transition maps given, under the fixed decomposition, by integer matrices and
homomorphisms. We do not assume the transitions invertible, do not assume the free
rank constant (except in the constant-rank theorem), and do not assume any decidability.
When degree sequences given by general computable rules are involved, “eventually all
units from some term on” is a Π2-type condition, encodable via the halting problem, and
this paper makes no decidability claim. The VR sampling model on the circle is only a
one-dimensional toy and does not replace conclusions about general sampling towers. All
theorem proofs are F-i, the machine-check readings of this paper are F-v, and the two are
never written interchangeably. The sources of the machine-check numerical values of this
paper are registered uniformly as “machine check of this paper (self-certified)”; they do
not purport to be external determinations, and numerical observations are not written as
theorem constants. [Proved]
What is preserved: the scope of application of this chapter and of the subsequent
theorems is fixed as towers of finitely generated Abelian groups with N-indexing and
explicit integer matrices. / Commonly misread as: this scope may be extrapolated to
general computable sequences or to module categories over arbitrary rings.
3.7
Dependency grading, inheritance rules and self-sufficiency
coverage statement
This subsection gives the uniform dependency-boundary statement of the whole paper, so
that the strength grade of each downstream theorem can be inherited item by item at
the point of citation, avoiding reading conditional conclusions as unconditional criteria.
The grading marks only the external theorems on which the proof depends, and does not
change the truth value of the proved propositions.
12

Definition 3.3. [Proved] For each numbered statement of this chapter and of the
subsequent chapters, and for each of its sub-items, mark the external determination
used in its proof:
D0: self-sufficient and elementary; the proof uses only the elementary facts of 3.1–3.5 of
this chapter (the Milnor exact sequence, Hom(T, F) = 0, finiteness of the set of subgroups
of bounded index in a finitely generated free group, stability of descending chains of finite
length term by term, elementary properties of the Smith normal form).
D1: depends on the “ML⇔lim1 = 0” criterion theorem for countable inverse sequences
of Abelian groups (Gray 1966; Emmanouil). This dependency is irremovable only when
r ≥2 and α is not simultaneously diagonalisable; when r = 1 or when α is simultaneously
diagonalisable, the same conclusion has a self-sufficient construction and the grade drops
to D0.
D2: depends on the Adamaszek–Adams theorem on the homotopy type of the Vietoris–
Rips complex of a finite point set on the circle.
What is preserved: D1 and D2 are labels of “dependency on an external determination”,
not labels of “the conclusion is false”. / Commonly misread as: a D1 conclusion is unusable;
in fact it holds on the premise of accepting the countable-tower theorem, it merely cannot
purport to be a self-sufficient elementary fact.
Dependency grading table [Proved]. The table below registers by sub-item; D1 subitems also state the condition under which the grade drops to D0.
Free–torsion separation theorem: (i) block form and structure-preserving property of
π, D0; (ii) natural isomorphism lim1 A ∼= lim1 F, D0 (its proof uses only the stability of
the descending chain of finite torsion summands term by term); (iii) torsion summands
of finite length term by term ⇒ML and lim1 T = 0, D0; (iv) reverse implication “α
has unbounded image index ⇒lim1 A̸ = 0”: D0 when r = 1 or when simultaneously
diagonalisable, D1 when r ≥2 and non-diagonal.
Mixed tower structure decomposition theorem: (i) standard building blocks and
composition compatibility laws, D0; (ii) factorisation of π, D0; (iii) bounded index
⇒lim1 = 0, D0 (using finiteness of subgroups of bounded index); (iv) necessary-andsufficient criterion, D1, D0 when r = 1 or when simultaneously diagonalisable; (v)
uncountability and d-adic quotients, D0 (the construction is a direct computation for a
rank-one diagonal tower); (vi) transient splitting under a uniform length bound, D0.
Tame family integral-coefficient computable criterion theorem: (i) bounded index
⇒lim1 = 0 is D0, the reverse is D1; the triangulation procedure itself does not guarantee
that a uniform basis across layers can be chosen making α simultaneously diagonalisable, so
this necessary-and-sufficient criterion is D1 on general tame families, and is D0 only when
the triangulation can be chosen so that α is simultaneously diagonalisable (product type
or rank-one fibres); (ii) vanishing of freeness with field coefficients, D0; (iii) computable
procedure on finite chain complexes, D0 (cost estimates are in the statement of that
theorem); (iv) no decidability claim, D0 (negative boundary).
Sampling complex theorem: (i) b1 ≤1 for t > 0 is D2, t = 0 is trivial D0; (ii)
in the rank-one case, bounded index ⇔vanishing of lim1, D0 (rank-one self-sufficient
construction); (iii) sharpening of the failure channel, D0 (with (i)(ii) as premises).
Dichotomy and explicit realisation theorem: (i) vanishing channel, D0; (ii) failure
channel, D0 (the circle tower is rank one, and the remaining columns are constructed
self-sufficiently); (iii) exhaustiveness: the torsion summand itself produces no nonzero
lim1, D0; unbounded free index ⇒lim1̸ = 0 is D0 when r = 1 or when simultaneously
13

diagonalisable, and D1 when r ≥2 and non-diagonal; (iv) infinite-length boundary, D0 (a
registration-type statement).
What is preserved: the dependency grade of each sub-item can be inherited directly by
downstream statements. / Commonly misread as: a whole theorem has only one grade; in
fact different sub-items of the same theorem may have different grades, and the sub-item
must be specified at the point of citation.
Inheritance rules [Proved]. Whenever a downstream statement cites any of the above
D1 sub-items, it must explicitly write “(D1; D0 when r = 1 or when simultaneously
diagonalisable)” or an equivalent phrase within that statement, and may not write merely
“by theorem so-and-so (iv)”. Whenever a D2 sub-item is cited, “(D2)” must be written. A
citation without a grade is treated according to the highest grade among the sub-items
cited. A D1 sub-item may not be used as a link in a proof chain of D0 sub-items; if a proof
requires a D1 conclusion, that proof inherits D1 as a whole. [Programmatic (regulatory
convention, produces no mathematical truth value)]
What is preserved: dependency grades propagate upward along citation chains and
are not diluted. / Commonly misread as: as long as some step of the final conclusion is
D0, the whole chain is D0.
Self-sufficiency coverage statement [Programmatic (the coverage scope is a planning
statement; its mathematical content is borne by the proofs of the individual theorems)].
The self-sufficient construction of the rank-one branch covers: the circle tower (transitions
given by multiplication by an integer dM−N) and the sampling complex on the circle in
the case b1 = 1 with a basis chosen consistently across layers and transitions written,
via the basis, as multiplication by an integer. The self-sufficient construction of the
simultaneously diagonalisable branch covers: Moore×p type towers, product type towers,
and all mixed towers whose α is a diagonal matrix in a uniform basis. General r ≥2
non-diagonal o-minimal families lie outside the self-sufficient coverage; in that case the
necessity and sufficiency of “vanishing of lim1 ⇔bounded index” is a D1 conditional
conclusion, and its sufficient direction remains D0. If the triangulation can be chosen
so that α is simultaneously diagonalisable (product-type fibres or rank-one fibres), then
that family falls within the D0 coverage. The boundary of self-sufficient coverage is not
enlarged by machine-check readings: among the machine-check (self-certified) readings of
this paper, no set of readings covers the r ≥2 non-diagonal reverse implication.
What is preserved: the range of application of the self-sufficient construction is explicitly
delimited, and the D1 dependency cannot be absorbed under the name of a self-sufficient
construction. / Commonly misread as: since two self-sufficient routes have been given,
the general-rank case is also self-sufficient; in fact the non-diagonal case still requires D1.
Reading–strength calibration [Proved (the calibration statement itself is a bookkeeping
fact)]. The evidential relation of the machine-check (self-certified) readings R1–R9 of this
paper to the sub-items of the theorems is as follows, and constitutes only evidence, not
theorem: R1 supports “unbounded torsion order with stable image chain”, corresponding
to free–torsion separation (iii), and does not support the reverse direction of (iv); R2
supports the length budget of the finite torsion summand, corresponding to the boundary
side of (iii); R3 supports the remaining columns 11/171/2731 of the circle tower and the
layerwise congruences, corresponding to the explicit nonzero classes of the failure channel,
and does not support the “infinitely many times” of the whole chain (that assertion is given
by the construction proof); R4 supports the core numerical form of free–torsion separation
and of the mixed tower decomposition, and its path-B torsion-summand determination
cites free–torsion separation (iii), being a citation rather than an independent computation,
14

so R4 supports only the separation and not the r ≥2 non-diagonal reverse direction; R5
supports the split between the two counting conventions; R6 supports that the stabilisation
time is not controlled by dimension; R7 supports the first-order scale b1 = 1 and the wide
threshold b1 = 0 of the sampling on the circle, corresponding to the sample of sampling
theorem (i), and does not purport to be the general-scale D2; R8 is a logical-combination
reading, not an independent dual-path verification, and supports only the dichotomy,
not the reverse implication; R9 only rechecks the counterexample ker ∂1 > 1 for k ≥2,
delimiting the range of application of the subgraph argument, while the general-scale
conclusion b1 ≤1 is supported by D2, and R9 does not purport to be evidence for
that theorem. Among the nine sets of readings, none independently verifies the r ≥2
non-diagonal reverse implication.
What is preserved: machine-check readings serve as F-v support only on their corresponding sub-items and do not raise the dependency grade of any sub-item. / Commonly
misread as: agreement of readings equals independent proof of that sub-item; readings
and theorems belong to F-v and F-i respectively and may not be written interchangeably.
3.8
Description of the key algorithms (technical scheme
replacing code implementation)
This subsection gives the computational procedure for reading off the free rank, the torsion
elementary divisors and the Smith index from a finite simplicial chain complex and integer
transition matrices, for use in the finite-step decision of the tame-family criterion and the
sampling-complex criterion; the procedure is an algorithm description and is bound to no
external code library, and its correctness is guaranteed by the classical results on Smith
normal forms and integer elimination. [Proved (correctness of the algorithm) / Measured
(the cost is an asymptotic upper bound, not an empirical constant)]
Algorithm A (single-layer homological invariants). Input: the integer boundary matrix
∂q of dimension q (of size mq−1 × mq) and ∂q+1. Steps: (1) reduce ∂q to Smith form by
integer column and row operations, obtaining the invariant factors d1 | · · · | ds and the
number of zero factors; (2) the free rank of ker ∂q equals mq −rank ∂q, where rank ∂q is
the number of nonzero invariant factors in the Smith form; (3) the rank of im ∂q+1 is read
off likewise from the Smith form of ∂q+1; (4) the free rank bq = (mq −rank ∂q) −rank ∂q+1
of Hq, and the torsion elementary divisors of Hq are the invariant factors greater than
one in the Smith form of ∂q+1 (counted with multiplicity). Output: bq and the elementary
divisors of Tq. Cost: on the order of O(m3
q) integer operations.
Algorithm B (Smith index of the free-summand transition). Input: the integer matrix
α(N, M) in the bases of the free summands of two adjacent layers (of size bq(N) × bq(M)).
Steps: (1) if bq(N) = bq(M) and α has full rank, reduce to Smith form diag(e1, . . . , er)
and set the index I = Q ei; (2) if the ranks of the two layers differ, take the saturation of
the image lattice of α in FN, and compute the index as the ratio of the lattice indices
before and after saturation; (3) compare I with the index of the preceding layer to decide
whether the image chain strictly descends. Output: the index sequence I(M) and the
number of strict descent steps. Cost: Smith form on the order of O(bq(N)2 ·bq(M)) integer
operations, with the integer operations of the index product counted separately; the total
cost is the sum of the three parts, and no claim of lower complexity is made.
Algorithm C (dependency-grade determination). Input: a numbered statement and
its proof chain. Steps: (1) scan every citation of an external determination in the proof
chain; (2) if the countable Abelian tower criterion theorem is cited, mark D1 and check
15

whether the citation satisfies r = 1 or α simultaneously diagonalisable, and if so drop
to D0; (3) if the Adamaszek–Adams theorem is cited, mark D2; (4) by the inheritance
rules, take the highest grade on the proof chain as the grade of the statement. Output:
the dependency grade of the statement and the downgrading conditions. This algorithm
is a bookkeeping procedure and produces no mathematical truth value. [Programmatic
(procedural convention)]
What is preserved: Algorithms A and B give a finite-step executable path from
matrices to invariants, and Algorithm C gives an executable path for grade bookkeeping.
/ Commonly misread as: the grade determination of Algorithm C has the status of a
mathematical theorem; it is only a bookkeeping rule for citation chains.
4
Dependency Grading and Calibration of Criterion
Strength
4.1
Motivation and the Grading Convention
The central criterion of the whole paper is “lim
←−
1 vanishes if and only if the Smith indices
of the free components are bounded”. The two directions of this criterion are not of
equal strength: the sufficient direction (bounded indices ⇒lim
←−
1 vanishes) uses only the
elementary fact that a finitely generated free group has only finitely many subgroups
of bounded index, whereas the reverse implication (lim
←−
1 vanishes ⇒bounded indices)
admits a self-contained construction via the rank-one valuation and the Chinese remainder
theorem when the free rank r = 1 or the transition matrices can be simultaneously
diagonalised; but in the general case of rank r ≥2 with α non-diagonal, the existing proof
must invoke the criterion theorem “ML ⇔lim
←−
1 = 0” for inverse sequences of countable
abelian groups. This theorem is stated explicitly in Gray 1966 and in Emmanouil’s
structural paper on lim
←−
1, with pointers to earlier literature, and does not belong to the
self-contained scope of this paper.
If this dependency is not registered uniformly at the level of the whole paper, downstream theorems will read conditional conclusions as unconditional criteria through the
shorthand “by Theorem (iv)”. This chapter performs only grading, inheritance rules,
coverage, and calibration of readings; it repeats no proof of any theorem and changes
the truth value of no proved proposition. The grading labels mark only the external
determinations used by the proof chain, not the truth or falsity of the conclusions.
4.2
Definition of the Dependency Grades
Definition 4.1 (Dependency grades). For each sub-item of every numbered statement in
this paper, assign a grade according to the external determinations used in its proof:
D0: self-contained and elementary. The proof uses only the elementary facts of Sections
3.1–3.5 of Chapter 3, namely the Milnor exact sequence, Hom(T, F) = 0, the finiteness
of bounded-index subgroups of a finitely generated free group, the descending-chain
stabilisation of termwise finite-length modules, and the elementary properties of Smith
normal form.
D1: depends on the criterion theorem “ML ⇔lim
←−
1 = 0” for inverse sequences of
countable abelian groups (Gray 1966; Emmanouil). This dependency is removable only
when r ≥2 fails or α is simultaneously diagonalisable; when r = 1 or α is simultaneously
16

diagonalisable, the same conclusion has a self-contained construction and the grade drops
to D0.
D2: depends on the theorem of Adamaszek–Adams on the homotopy type of Vietoris–
Rips complexes of finite subsets of the circle.
Preserved meaning: D0, D1, D2 are labels for the external-determination dependencies
of the proof chain; different sub-items of the same theorem may carry different grades.
Easily misread as: D1 means the conclusion is unusable or its truth is undecided; in fact
it holds once the countable-tower theorem is accepted, but it must not masquerade as a
self-contained elementary fact.
The grading must be carried out sub-item by sub-item, for three reasons. First, the
sufficient direction and the reverse implication of the same theorem often use different
proof tools, and a uniform grade would conceal the conditionality of the reverse implication.
Second, the conditions for downgrade depend on the structural parameters of the specific
tower (the free rank r, whether α is simultaneously diagonalisable), not on the syntactic
form of the theorem, so the grade must be registered together with the parameters. Third,
D1 cannot be absorbed by the proof chain of a D0 sub-item: if any step of a proof invokes
a D1 conclusion, the proof as a whole inherits D1 and is not downgraded because its
remaining steps are self-contained. [proved]
4.3
Table of Dependency Grades
Table 1 registers the dependency grades by sub-item; D1 sub-items also record the
conditions under which they drop to D0. [proved]
Table 1: Dependency grades of the sub-items (part 1).
Theorem and
sub-item
Statement
Grade
Free–torsion separation (i)
Block form and structure preservation of π
D0
Free–torsion separation (ii)
Natural isomorphism lim
←−
1 A ∼
= lim
←−
1 F; its proof uses
only the descending-chain stabilisation of the image
chain of termwise finite torsion components and does
not use the countable-tower theorem
D0
Free–torsion separation (iii)
Torsion components termwise finite ⇒ML and
lim
←−
1 T = 0
D0
Free–torsion separation (iv)
Reverse implication “unbounded α-image indices ⇒
lim
←−
1 A̸ = 0”
D0 when r = 1 or α is
simultaneously
diagonalisable; D1 when
r ≥2 and non-diagonal
Mixed-tower structure decomposition
(i)
Standard components and composition compatibility
law
D0
Mixed-tower structure decomposition
(ii)
π factorisation
D0
Mixed-tower structure decomposition
(iii)
Bounded indices ⇒lim
←−
1 = 0; uses finiteness of
bounded-index subgroups
D0
Mixed-tower structure decomposition
(iv)
Criterion in both directions
D1; D0 when r = 1 or α is
simultaneously
diagonalisable
Mixed-tower structure decomposition
(v)
Uncountability and the d-adic quotient; the
construction is a direct computation on the rank-one
diagonal tower
D0
Mixed-tower structure decomposition
(vi)
Transient splitting under a uniform length bound
D0
17

Table 1: Dependency grades of the sub-items (continued).
Theorem and
sub-item
Statement
Grade
Tame-family integer-coefficient
computability criterion (i)
Bounded indices ⇒lim
←−
1 = 0 is D0; the reverse is D1.
The triangulation procedure itself does not guarantee
that a cross-layer common basis making α
simultaneously diagonalisable can be chosen, so the
criterion in both directions is D1 for general tame
families; D0 only when the triangulation can be
chosen so that α is simultaneously diagonalisable
(product-type fibres or rank-one fibres)
D1
Tame-family integer-coefficient
computability criterion (ii)
Free vanishing with field coefficients
D0
Tame-family integer-coefficient
computability criterion (iii)
Computable procedure on finite chain complexes; cost
estimate in the statement of that theorem
D0
Tame-family integer-coefficient
computability criterion (iv)
No decidability claim (negative boundary)
D0
Sampling-complex theorem (i)
b1 ≤1: D2 for t > 0; b1 = 0 trivial for t = 0, D0
D2 / D0
Sampling-complex theorem (ii)
Rank-one case: bounded indices ⇔lim
←−
1 vanishes
(rank-one self-contained construction)
D0
Sampling-complex theorem (iii)
Sharpening of the failure channel (on the premises of
(i) and (ii))
D0
Dichotomy and explicit realisation (i)
Vanishing channel
D0
Dichotomy and explicit realisation
(ii)
Failure channel (the circle tower is rank one; the
residual-column construction is self-contained)
D0
Dichotomy and explicit realisation
(iii)
Exhaustiveness: torsion components produce no
nonzero lim
←−
1 is D0; unbounded free indices ⇒
lim
←−
1̸ = 0 is D0 when r = 1 or simultaneously
diagonalisable, D1 when r ≥2 and non-diagonal
D0 / D1
Dichotomy and explicit realisation
(iv)
Infinite-length boundary (registration statement)
D0
Preserved meaning: the dependency grade of each sub-item can be inherited directly
by downstream statements, with the downgrade conditions registered together with the
sub-item.
Easily misread as: a whole theorem has only one grade; in fact a citation must name the
sub-item and its grade.
4.4
Inheritance Rules
Remark 4.2 (Dependency inheritance). [programmatic (a rule-level convention producing
no mathematical truth)] Whenever a downstream statement cites any sub-item of Table 1,
the grade marker of the cited sub-item must be written explicitly inside that statement—
“(D0)”, “(D1; D0 when r = 1 or simultaneously diagonalisable)”, “(D2)”, or equivalent
wording—and one must not write merely “by Theorem (iv)”. A citation without a grade
marker is handled at the highest grade of the cited sub-item. A D1 sub-item must not be
used as a step in the proof chain of a D0 sub-item; if a proof needs a D1 conclusion, the
proof as a whole inherits D1. A D2 sub-item may serve as the basis only for the proof of
sub-item (i) of the sampling-complex theorem, and must not be extrapolated to other
geometric models.
Preserved meaning: dependency grades propagate upward along the citation chain and
are not diluted by the number of citations or by the self-contained parts of downstream
conclusions.
Easily misread as: as long as some step of the final conclusion is D0, the whole chain is
D0; the inheritance rule takes the highest grade along the proof chain, not the grade of
the form of the conclusion.
18

This rule is an executable bookkeeping convention; its functions are two: first, it
lets the reader identify the conditional parts of any theorem statement, and second, it
prevents the shorthand “by Theorem (iv)” in later proofs from using a D1 conclusion as
a D0 premise. The execution of the rule changes no mathematical conclusion, only the
registration of conclusions.
4.5
Declaration of Self-Contained Coverage
Statement 1 (Scope of self-contained coverage). [programmatic (the coverage is a planlevel statement; its mathematical content is borne by the proofs of the theorems)] The
self-contained construction of the rank-one branch covers the following two classes of
towers. First, the circle tower, namely the tower whose transition is multiplication by
the integer dM−N (d ≥2), whose nonzero classes are given by the compatible residual
column of 1/(d + 1). Second, the case of sampling complexes on the circle with b1 = 1,
where the basis is chosen consistently across layers and the transition can be written,
in the basis, as multiplication by an integer. The self-contained construction of the
simultaneously-diagonalisable branch covers: Moore×p-type towers, product-type towers,
and all mixed towers in which α is a diagonal matrix in a common basis.
General r ≥2 non-diagonal o-minimal families are not within the self-contained
coverage. In this case the criterion “lim
←−
1 vanishes ⇔bounded indices” in both directions is
a D1 conditional conclusion, while its sufficient direction remains D0. If the triangulation
can be chosen so that α is simultaneously diagonalisable (product-type fibres or rank-one
fibres), the family falls within the D0 coverage; if the triangulation yields only nondiagonal integer matrices, the existing proof of the reverse implication must pass through
the countable-tower theorem, with grade D1.
The boundary of self-contained coverage is not enlarged by machine-check readings.
None of the reading sets in the machine check (self-certification) of this paper covers the
reverse implication for r ≥2 non-diagonal; the corroboration scope of the readings is
given in Section 4 reading–strength calibration.
Preserved meaning: the applicability of self-contained constructions is delimited
explicitly, and D1 dependencies cannot be absorbed under the name of self-contained
constructions.
Easily misread as: since the rank-one and simultaneously-diagonalisable self-contained
routes are given, the general-rank case is also self-contained; in fact the non-diagonal case
still requires D1, and self-contained coverage extends only to the diagonal and rank-one
cases.
4.6
Reading–Strength Calibration
The corroboration relations between the machine-check (self-certification) readings R1–R9
of this paper and the sub-items of Table 1 are as follows. All readings are of F-v rank:
they are evidence, not theorems; their F-v status is not conflated with the F-i status of
theorems, and their source is registered as “machine check (self-certification) of this paper”.
[measured (numerical observation, evidence rather than theorem)]
R1 corroborates “unbounded torsion orders with a stable image chain”, corresponding to
free–torsion separation (iii), and does not corroborate the reverse of (iv). R2 corroborates
the length budget of finite torsion components, corresponding to the boundary side of (iii),
and does not corroborate the index criterion for the free components. R3 corroborates
19

the residual column 11/171/2731 of the circle tower and the layerwise congruences,
corresponding to the explicit nonzero class of the failure channel; its K = 12 window
reading is used only to lock down the residual column and the congruences, and does not
support the whole-chain assertion “strictly descends infinitely often”, which is given by
the constructive proof. R4 corroborates the core numerical morphology of free–torsion
separation and mixed-tower decomposition; its Route B determination of the torsion
components cites free–torsion separation (iii) and is a citation rather than an independent
computation, so R4 corroborates only the separation and not the r ≥2 non-diagonal reverse
implication. R5 corroborates the split between the two counting conventions, corresponding
to the non-interchangeability of the Smith-index convention and the length convention. R6
corroborates that the timing of stabilisation is not controlled by the dimension, marking
the boundary that the computability criterion determines only “whether stabilisation
occurs”. R7 corroborates the first-scale b1 = 1 on the circle sampling and the wide
threshold b1 = 0, corresponding to the samples of sub-item (i) of the sampling-complex
theorem, and does not masquerade as the general scale D2. R8 is a logical-combination
reading, not an independent dual-path verification; it corroborates only the dichotomy,
not the reverse implication. R9 only rechecks the counterexample with ker ∂1 > 1 for
k ≥2, marking the applicability boundary of the subgraph argument; the general-scale
conclusion for b1 ≤1 is supported by D2, and R9 does not masquerade as evidence for
that theorem.
Among the nine reading sets, not one independently verifies the reverse implication for
r ≥2 non-diagonal. The corroboration scope of R4 and R8 is limited to separation and
dichotomy and does not extend to the reverse implication; R1 and R2 are limited to the
torsion components; R3 is limited to the rank-one explicit nonzero class; R5 and R6 are
limited to the counting conventions and the timing of stabilisation; R7 and R9 are limited
to the one-dimensional case of the sampling complex. The correspondence between any
reading and the grades of Table 1 is sub-item by sub-item, never theorem by theorem.
Preserved meaning: machine-check readings act as F-v corroboration only on their
corresponding sub-items and upgrade the dependency grade of no sub-item.
Easily misread as: consistency of the readings amounts to an independent proof of the
sub-item; readings and theorems belong to F-v and F-i respectively and must not be
conflated, and a numerical observation must not be written as a theorem constant.
4.7
Completeness and Boundary of the Grading Table
Table 1 covers all sub-items of the five theorems of this paper, but there are two classes of
situations not contained in it, which must be registered separately.
First, the concrete structure of lim
←−
1 in the general r ≥2 non-diagonal case. Even
granting the countable-tower theorem and hence the reverse implication of (iv), the
complete invariant of lim
←−
1 in this case is still not characterised by this paper; the paper
gives only the explicit uncountability and the d-adic quotient for the rank-one and
simultaneously-diagonalisable cases. This problem is independent of the D1 dependency:
D1 guarantees only the criterion of “whether it vanishes”, not the characterisation of “the
concrete structure of lim
←−
1 as a group”. The restart condition for this residue is given in
the final chapter.
Second, the applicability scope of D2. Sub-item (i) of the sampling-complex theorem,
b1 ≤1, depends on the Adamaszek–Adams theorem, whose conclusion is limited to
Vietoris–Rips complexes of finite point sets on the circle; sampling families of higher
20

dimension or with non-constant fibres are not within the D2 coverage, and their free-index
criterion is likewise D1 when r ≥2 non-diagonal. The D0 conclusions of this paper are
limited to rank-one sampling on the circle.
Statement 2 (Boundary of the grading table). [proved] The grading of Table 1 is not
altered by corrections in the machine-check implementation: a machine-check correction
belongs to the implementation level and changes no external determination used by any
theorem proof, hence changes the grade of no sub-item. The grading table also makes no
claim about “whether the external theorem itself can be replaced”; it registers only the
dependencies of the existing proof chain and does not exclude the future appearance of a
self-contained proof independent of the countable-tower theorem that would downgrade
some D1 sub-item to D0.
Preserved meaning: the grading table registers the dependency structure of the existing
proof chain, not the final strength of the conclusions.
Easily misread as: D1 is a permanent grade label; it varies with the proof chain and can
be downgraded if a self-contained proof appears.
4.8
The Key Bookkeeping Algorithm
This section gives the executable procedure for determining dependency grades, for the
maintenance of Table 1 and for checking downstream citations. This procedure is a
bookkeeping convention and produces no mathematical truth.
Algorithm D (dependency-grade determination). Input: a numbered statement and
its proof chain. Steps: (1) scan every citation of an external determination in the proof
chain; (2) if the criterion theorem for countable abelian towers is cited, mark D1, and
check whether the site satisfies r = 1 or α simultaneously diagonalisable; if so, downgrade
to D0; (3) if the Adamaszek–Adams theorem is cited, mark D2; (4) take the highest grade
along the proof chain according to the inheritance rule as the grade of the statement; (5)
if both a D1 citation and a D2 citation occur in the proof chain, take the stronger of
the two (D1 and D2 do not imply each other; handle by the registered grade of the cited
sub-item and do not merge them into a higher grade). Output: the dependency grade of
the statement and the downgrade conditions. [programmatic (procedural convention)]
Preserved meaning: Algorithm D gives an executable path of grade bookkeeping, so
that Table 1 can be maintained consistently when new statements are added.
Easily misread as: the grade determination of Algorithm D has the status of a mathematical
theorem; it is only a bookkeeping rule for citation chains, and its output changes the truth
value of no proposition.
5
Theorem One: Free–Torsion Separation
5.1
Statement of the Theorem
Theorem 5.1 (Free–Torsion Separation). [Proved] Let {AN, ρ(N, M)} be an N-indexed
inverse system of finitely generated abelian groups, and fix a decomposition AN ∼= FN ⊕TN,
where FN is free and TN is finite. Then:
(i) Under any chosen splitting, each ρ(N, M) takes the block form
ρ(N, M) =
"
α(N, M)
0
γ(N, M)
δ(N, M)
#
.
21

Moreover, F• = (FN, α) and T• = (TN, δ) are N-indexed inverse systems, and
the projection πN : AN →FN onto each layer is a morphism of inverse systems.
Splittings are not canonical; γ measures the deviation of the splitting from the tower
map, but the conclusion is independent of the choice of splitting. (D0)
(ii) There is a natural isomorphism lim
←−
1 A• ∼= lim
←−
1 F•. In particular, lim
←−
1 A• = 0 if and
only if lim
←−
1 F• = 0. (D0; this isomorphism itself does not involve boundedness of
indices)
(iii) T• has finite length termwise, so it automatically satisfies the Mittag–Leffler condition
and lim
←−
1 T• = 0. Whether the torsion order supN |TN| is finite or unbounded does
not alter the isomorphism in (ii). (D0)
(iv) If FN = 0 for all N, then necessarily lim
←−
1 A• = 0 (D0 branch). If each FN has free
rank r ≥1 and the index of the image of α is unbounded, then lim
←−
1 A•̸ = 0. The
reverse implication in this sentence is D0 for r = 1 or when α is simultaneously
diagonalizable (rank-one self-contained construction), and D1 for r ≥2 with nondiagonal α (relying on the criterion “ML ⇐⇒lim
←−
1 = 0” for inverse sequences of
countable abelian groups, see the dependency grading table in Chapter 4).
Preserved reading: (ii) is a tower-level isomorphism at the D0 layer. Among the
index criteria for the free component in (iv), only the reverse implication inherits D1.
/ Common misreading: The “if and only if” in (ii) places the entire vanishing criterion
at D0, so (iv) is also unconditional. In fact, lim
←−
1 A = 0 ⇐⇒lim
←−
1 F = 0 and lim
←−
1 F =
0 ⇐⇒the index of α is bounded are two separate statements; only the latter carries a
D1 dependency.
This theorem is graded L3: it reduces the vanishing problem for mixed towers entirely
to free towers, and the proofs of all subsequent theorems pass through it. It does not
take the syntactic form of L4, because no canonical scheme is given for decomposing an
arbitrary mixed tower into standard building blocks; such building blocks are supplied by
the mixed-tower structure decomposition theorem.
The irreplaceability of the grading must be emphasized. The proof of the isomorphism
in (ii) uses only the Milnor exact sequence and stabilization of descending chains of
finite-length modules, which is completely elementary. The second half of (iv) requires
translating “lim
←−
1 F = 0” into “the index of α is bounded”; for r ≥2 and non-diagonal
maps, this translation is exactly the content of the countable tower theorem. Therefore
this chapter separates (ii) and (iv) into distinct dependency grades, and does not classify
(iv) as D0 merely because (ii) is D0.
22

AN
∼=
FN ⊕TN
FN ∼= Z r
free component
TN
finite torsion
lim
←−
1 F• ∼= coker(j)
can be nonzero
lim
←−
1 T• = 0
always vanishes
lim
←−
1 A•
∼=
lim
←−
1 F•
Figure 1: Free–torsion separation of a mixed tower, under any chosen splitting. The torsion
component is termwise finite, hence Mittag–Leffler, and contributes nothing to lim
←−
1; the entire
obstruction is carried by the free component and equals coker(j).
5.2
Proof
Item (i) restates Lemmas 3.1 and 3.2 from Chapter 3. Hom(TM, FN) = 0 forces the
upper-right block to vanish. Coherence gives coherence for α and δ separately. The
identity πNρ(N, M) = α(N, M)πM holds pointwise, so π is a morphism of inverse systems.
Splittings are non-canonical: changing the splitting corresponds to changing the inclusion
FN →AN, which changes γ, while π and the isomorphism in (ii) remain unchanged.
[Proved (Lemmas 3.1, 3.2)]
Preserved reading: The block form and the structural preservation of π hold under any
splitting. / Common misreading: γ may be taken to be zero, i.e., the tower map preserves
the splitting. This is generally false; γ precisely quantifies the non-canonicity of splittings.
Item (ii). The splitting gives a short exact sequence at the level of inverse systems:
0 →T• →A• →F• →0,
where TN ,→AN is the inclusion of the torsion component, whose restriction is exactly δ;
the quotient map AN →FN is π, and the quotient morphism is exactly α. γ is extension
data and does not affect exactness. The derived long exact sequence under the N-index
reads
0 →lim
←−T →lim
←−A →lim
←−F →
1
lim
←−T →
1
lim
←−A →
1
lim
←−F →0.
Two points must be checked here.
First, the elementary nature of lim
←−
1 T• = 0. Termwise finite length of T• means each
TN is a finite group, and its image chain im δ(N, M) for M ≥N is a descending chain
of subgroups inside the finite group TN. A proper inclusion in a descending chain of
subgroups of a finite group reduces the order by at least a factor of two, so the number of
strict descents is bounded above by log2 |TN|, and the chain stabilizes after finitely many
23

steps. This step uses only the fact that finite groups have no strictly infinite descending
chains of subgroups; it invokes neither the countable tower theorem nor the axiom of
choice, and the countability of T• is not used at all. Hence lim
←−
1 T• = 0 is D0.
Second, the meaning of degeneration in the middle of the long exact sequence. The
connecting homomorphism lies between lim
←−
1 T and lim
←−
1 A. Since lim
←−
1 T = 0, the source
of this connecting homomorphism vanishes, and exactness directly yields lim
←−
1 A ∼= lim
←−
1 F.
More strongly: γ only affects the connecting homomorphism lim
←−F →lim
←−
1 T at the lim
←−
layer, and is cut off at the lim
←−
1 layer by lim
←−
1 T = 0. Therefore the isomorphism in (ii) is
independent of γ, and independent of whether the torsion orders are unbounded.
The isomorphism can also be verified directly, and this verification exposes where
countability enters. Sufficiency: suppose dF is surjective. Given c = (cF
N, cT
N), first solve
xN −α(N, N +1)(xN+1) = cF
N, then solve yN −δ(N, N +1)(yN+1) = cT
N +γ(N, N +1)(xN+1).
The right-hand side lies in Q TN, a termwise finite-length system, and surjectivity of
dT supplies a solution; set aN = (xN, yN) to obtain da = c. This direction uses only
surjectivity of dT, which follows from termwise finite length of T•, hence D0. Necessity:
suppose d is surjective. Take target (cF, 0) and solve a = (x, y). The free-component
equation does not involve y, so dFx = cF and dF is surjective. This direction is likewise
elementary. Countability is used in (iv): to equate “dF surjective” with “the index of α is
bounded”, one requires F• countable and invokes the countable tower theorem. [Proved]
Preserved reading: lim
←−
1 A ∼= lim
←−
1 F is a D0 tower-level isomorphism whose proof
depends only on termwise finiteness of the torsion components. / Common misreading:
this isomorphism also gives lim
←−
1 F = 0 ⇐⇒bounded index; the latter is the content of
(iv) and belongs to a separate grade from (ii).
Item (iii). TN finite ⇒ℓ(TN) < ∞⇒the image chain is a descending chain of
finite-length modules ⇒the number of strict descents is bounded by ℓ(TN) ⇒eventual
stabilization ⇒Mittag–Leffler ⇒lim
←−
1 T• = 0. The torsion order |TN| may grow without
bound in N (for example TN = Z/3N), yet each term has finite length ℓ(TN) = Ω(|TN|).
The length criterion only requires finiteness termwise, not uniform boundedness. Thus
supN |TN| = ∞and lim
←−
1 T• = 0 can hold simultaneously. The machine-check (self-proved)
reading R1 for this paper gives 14/14 consistent Moore projection towers with all strict
descents zero; R2 gives strict steps equal to ℓ(Z/3N) = N for the ×3 tower. Both readings
fall within the length framework; they are evidence, not theorems, and do not overreach.
[Proved]
Preserved reading: vanishing of the torsion component is an immediate consequence of
termwise finiteness and is independent of whether torsion orders are bounded. / Common
misreading: unbounded torsion orders break the Mittag–Leffler condition by exhausting
the length budget. The length budget only requires termwise finiteness, not uniform
boundedness.
Item (iv). If FN = 0, then AN = TN is finite termwise and (iii) already gives lim
←−
1 = 0;
this branch is D0. Assume hereafter that each FN has free rank r ≥1.
First the elementary part concerning instability of the image chain. If the index of the
image of α(N, M) is unbounded, then in constant-rank cases the image chain im α(N, M)
does not stabilize eventually (bounded index is equivalent to image stabilization, see 3.3
of Chapter 3, D0). In variable-rank cases, the rank of the image must first stabilize; if the
rank is unbounded, the free component plainly fails Mittag–Leffler; if the rank stabilizes
eventually, the discussion reduces to the constant-rank case. This step only certifies “image
chain unstable” and does not yet yield lim
←−
1 F̸ = 0.
24

Next, translate instability of the image chain into lim
←−
1 F̸ = 0, with grading here:
Rank-one branch (D0). α(N, M) is multiplication by an integer m(N, M) = Q
i<N di.
Unbounded index means infinitely many growth steps satisfy |di| ≥2. If the p-adic
valuation for a single prime is unbounded, assemble a compatible family using p-adic
truncation and the Chinese remainder theorem. If valuations for each prime are bounded
but infinitely many distinct primes appear, diagonalize over enumerated integers, choosing
sN ∈{0, . . . , |dN| −1} such that sN̸ ≡k (mod |dN|); the condition |dN| ≥2 guarantees
such a choice exists. Both subbranches produce a compatible family outside im dF, so
lim
←−
1 F̸ = 0. This construction does not use the countable tower theorem.
Simultaneously diagonalizable branch (D0). Fix a uniform basis so that α(N, M) =
diag(a1(N, M), . . . , ar(N, M)).
lim
←−
1 commutes with finite direct sums, so lim
←−
1 F• ∼=
L
j lim
←−
1(Z, aj(•)). By the rank-one branch, unbounded index in some coordinate implies
nonvanishing of that summand, and boundedness in all coordinates implies vanishing by
the sufficiency direction of (iii). Layerwise Smith bases are taken only layerwise and are
not aligned across layers, but this branch suffices to establish the conclusion.
General r ≥2 non-diagonal branch (D1). Existing proofs for “image chain unstable
⇒lim
←−
1 F̸ = 0” treat F• as an inverse sequence of countable abelian groups and invoke
the criterion “Mittag–Leffler ⇐⇒lim
←−
1 = 0” (Gray 1966; Emmanouil). This theorem is
applicable under the premise that each FN is countable, which holds since Zr is countable.
The dependency is stated explicitly in the sentence and is not presented as an elementary
fact.
Finally, the contrapositive of (ii) yields lim
←−
1 A̸ = 0. Note that the contrapositive uses
exactly the D0 isomorphism from (ii). Therefore the overall grade of (iv) is determined
by the step “image chain unstable ⇒lim
←−
1 F̸ = 0”: D0 when r = 1 or when simultaneous
diagonalization is possible, D1 for r ≥2 and non-diagonal maps. The proof is complete.
[Proved (D0 branch and D1 branch hold separately)]
Preserved reading: the conclusion of (iv) is two-graded: certification of image instability
is D0, while “unstable ⇒lim
←−
1 F̸ = 0” is D1 for general non-diagonal ranks. / Common
misreading: the whole statement (iv) is either D0 or D1. In fact it splits into different
grades by rank and diagonalizability; citations must specify the branch.
5.3
Relation to the Main Inference
The main inference places “unbounded torsion” on the failure side. Theorem 5.1 moves
it to the vanishing side: as long as each torsion term is finite, regardless of order, the
torsion component automatically satisfies Mittag–Leffler; the free component via α is
the true determinant of vanishing. Machine-check (self-proved) reading R4 of this paper
implements the mixed sample AN = Z ⊕Z/3N: torsion images stabilize, free index 2N,
strict steps equal to 11, and lim
←−
1 is contributed solely by the free component. Path B of
R4 cites (iii) for the torsion-component criterion, which is citation rather than independent
computation, so R4 only corroborates separation and does not corroborate the reverse
implication of (iv); this reading is evidence, not a theorem.
Closure of the false half of the main inference (unbounded torsion ⇒failure) is D0
and uses no external theorems: its proof employs only (iii) and (ii), both D0. This must
be sharply distinguished from the D1 dependency in (iv): the former negates “unbounded
torsion causes failure”, while the latter asserts “unbounded free index causes failure”; the
two directions differ and carry different grades.
One frequent misreading must be blocked: Theorem 5.1 states that torsion components
25

do not produce lim
←−
1, which does not mean torsion components are absent from the Milnor
equation. The torsion equation contains γ(N, N + 1)(xN+1), so free inputs do enter the
torsion equation. The vanishing criterion only looks at the free component because the
right-hand side of the torsion equation lies in a termwise finite-length system and dT is
always surjective; any free input can be absorbed. Remove the hypothesis “TN finite”,
and this step fails immediately, so (ii) no longer holds. The inclusion tower piZ →pi−1Z
over Z sits exactly on this boundary: the quotient Z/pi is finite, but the tower terms
piZ themselves are infinite-length Z-modules and therefore fall outside the scope of this
theorem. This boundary reappears in the boundary registration of the dichotomy and
explicit realization theorem as a case outside its domain of applicability.
5.4
Positional Relation with Other Manuscripts
The finite-length manuscript proves finite length ⇒Mittag–Leffler ⇒lim
←−
1 = 0, but
does not separate the contributions of free and torsion components to lim
←−
1 for mixed
groups. The rank-one manuscript gives four characterizations on circle towers and registers
the equivalence for rank ≥2 as open. The tame manuscript gives free vanishing from
finite-generation supply under field coefficients, and index criteria for constant-rank free
towers over integer coefficients, but does not handle mixtures of free and torsion parts.
Theorem 5.1 supplies this interface: it separates the independently valid channels from
each manuscript along free / torsion lines.
Generalization to mixed towers with r ≥2 must be graded: the sufficiency direction
(bounded index ⇒lim
←−
1 = 0) is D0, and the reverse direction is D1; the rank-one results
of the rank-one manuscript are themselves D0. Therefore Theorem 5.1 does not transfer
rank-one results unconditionally to higher ranks; it transfers the full D0 part and the
D1 part with explicit marking. Clause (iv) of the mixed-tower structure decomposition
theorem is precisely the registration of this D1 part within the normal form, and citations
must follow the inheritance rules of Chapter 4.
Preserved reading: the integration of prior results by Theorem 5.1 is stratified by D0/D1.
Rank-one and diagonal cases are fully self-contained, while general non-diagonal higher
ranks retain the D1 label. / Common misreading: Theorem 5.1 unconditionally extends
rank-one conclusions to all mixed towers. The reverse direction of the generalization
remains D1 and is not self-contained.
5.5
Boundary and Counterexample Examination
This section lists three families of cases requiring separate verification, confirming that
the hypotheses of Theorem 5.1 cannot be weakened.
First, non-termwise-finite torsion components. If some TN contains an element of
infinite order, then TN has infinite length, the descending-chain stabilization argument of
(iii) fails, dT need not be surjective, and the isomorphism in (ii) collapses. The tower of
p-adic integers Zp, viewed as an inverse limit object over Z, falls into this class: its terms
are not finitely generated and lie outside the hypotheses of this theorem. This boundary
shows that “TN finite” is not a technical convenience but a critical condition for (ii).
Second, non-constant free rank. Theorem 5.1 does not assume constant rN; (i), (ii),
and (iii) remain valid for variable rank because the block decomposition and long exact
sequence do not rely on constant rank. For the “image index” in (iv) under variable rank,
one first requires eventual stabilization of the rank of the image; if the rank is unbounded,
26

instability of the image chain follows directly and the conclusion still holds, though the
index formulation is no longer applicable. The full statement of (iv) should therefore be
read as: image chain unstable (unbounded rank or unbounded index under constant rank)
⇒lim
←−
1 F̸ = 0, with grading unchanged.
Third, the effect of splitting choice. Item (i) already states the conclusion is splittingindependent. The isomorphism in (ii) comes from the long exact sequence, which depends
only on the short exact sequence, and the short exact sequence holds under any splitting. Changing the splitting alters only γ and the connecting homomorphism, not the
isomorphism at the lim
←−
1 layer. This addresses the potential objection that the conclusion
depends on splitting.
Preserved reading: the three hypotheses of Theorem 5.1 (N-indexed, finitely generated
each term, torsion finite termwise) are each non-negotiable, corresponding respectively
to the exact sequence, block decomposition, and surjectivity of dT in the arguments. /
Common misreading: these hypotheses are merely notational conventions. Removing any
one of them invalidates (ii) or (iii).
6
Theorem Two: Decomposition Normal Form for
Mixed Towers and the Smith Criterion
6.1 Statement of the normal form and text of the theorem
Theorem 6.1 (Structure decomposition of mixed towers and the Smith criterion). [Proved
((i)(ii)(iii)(v)(vi)) / D1 ((iv), reverse implication, D0 when r = 1 or when simultaneously
diagonalisable]. Let {AN, ρ} be an N-indexed inverse system with AN ∼= Zr ⊕TN, TN finite,
and suppose every α(N, M): Zr →Zr has full rank. Write IN(M) = [Zr : im α(N, M)].
Then:
(i) (Standard constituents, D0) Each AN decomposes into a free constituent FN ∼= Zr
and a torsion constituent TN; the transition α(N, M) on the free constituent has
a unique Smith normal form diag(d1 | · · · | dr), d1 | · · · | dr, Q di = IN(M); the
elementary divisors of the torsion constituent are unique.
(ii) (Structure-preserving morphisms and composition compatibility laws, D0) The layerwise projections πN : AN →FN satisfy πNρ(N, M) = α(N, M)πM and form a
morphism of inverse systems; the data (α, γ, δ) constitute an inverse system if
and only if for all N ≤K ≤M the three equations α(N, M) = α(N, K)α(K, M),
δ(N, M) = δ(N, K)δ(K, M), γ(N, M) = δ(N, K)γ(K, M) + γ(N, K)α(K, M) hold.
The first derived limit lim1 factorises through π, that is, lim1 A• ∼= lim1 F•.
(iii) (Sufficient criterion, D0) If for every N the index chain IN(M) is bounded in M,
then lim1 A• = 0. Equivalently, if the sequence of Smith invariants is eventually
stable, then lim1 A• = 0.
(iv) (Necessary and sufficient criterion, D1; D0 when r = 1 or when simultaneously
diagonalisable) For every N, lim1 A• = 0 if and only if IN(M) is bounded, if and
only if the sequence of Smith invariants is eventually stable, if and only if F• satisfies
ML. The general case of this reverse implication relies on the criterion theorem
“ML⇔lim1 = 0” for inverse sequences of countable abelian groups (Gray 1966;
27

Emmanouil); the manner in which it is invoked is given in 6.3; the cases r = 1 and
simultaneous diagonalisability admit self-contained constructions and are graded D0.
The SNF basis is taken layer by layer only and is not aligned across layers.
(v) (Structure in the unbounded case, D0) When the conditions of (iv) hold and
α(N, M) = diag(dM−N
1
, . . . , dM−N
r
) with di ≥2, one has lim1 A• ∼= (Qr
i=1 Zdi) /Zr;
in particular this group is uncountable; the explicit nonzero class is the compatible
remainder sequence of 1/(d + 1), which for r = 1, d = 2 gives 11, 171, 2731.
(vi) (Corollary flow, D0) Under the uniform length bound supN ℓ(AN) ≤L, the stable
kernel SN is finite, dN = ℓ(SN) is eventually constant, the kernel maps are eventually
isomorphisms, and the transient splitting AM ∼= SM ⊕ker ρ(N, M) holds; the uniform
bound guarantees a finite asymptotic shape, not vanishing itself.
What is preserved: (i)(ii)(iii)(v)(vi) constitute the normal form and the corollary flow;
the necessary and sufficient character of (iv) is graded in two tiers: the sufficient direction
is D0, and the reverse implication is D1 when r ≥2 and non-diagonal. / What is easily
misread: the heading “necessary and sufficient criterion” of (iv) is taken to mean that the
whole of (iv) holds unconditionally; in fact the reverse implication must inherit D1 when
the general rank is non-diagonal, and any citation of (iv) must mark the branch according
to the inheritance rules of Chapter 4.
Dependency grading note. This theorem satisfies the three syntactic requirements
of L4: it gives the concrete form of the standard constituents (Smith normal form and
torsion elementary divisors), it gives the morphism (π) and proves structure preservation,
and it gives the decomposition AN ∼= FN ⊕TN together with the factorisation of lim1.
Once its normal form holds, (iii)(v)(vi) flow out automatically as corollaries, so it is not
demoted to L3. The L4 tier refers only to the syntactic completeness of the normal form,
not to the reverse implication of (iv) being D0: L4 is a structural grading and D0/D1 is
a dependency grading; the two are mutually independent and cannot substitute for one
another. The reverse implication of (iv) remains D1 when the general rank is non-diagonal.
6.2 Proof: (i)(ii)(iii) and (vi)
Item (i). Uniqueness of the constituents follows from the fundamental theorem of finitely
generated abelian groups and the uniqueness of the Smith normal form. The Smith
invariants d1 | · · · | dr of the free constituent and the elementary divisors of the torsion
constituent are unique within their respective categories; after fixing a splitting, the Smith
form of α(N, M) is uniquely determined and independent of the splitting (changing the
splitting amounts to multiplying α on the left and right by invertible integer matrices,
under which the Smith form is invariant). [Proved]
What is preserved: the standard constituents are unique up to isomorphism at each
layer, and the Smith indices are invariants of the tower. / What is easily misread: the
Smith basis can be aligned across layers into a global basis of the tower; in general it
cannot, and the SNF basis is taken layer by layer only.
Item (ii). Structure preservation follows from the right-hand zero block of Lemma
3.1 of Chapter 3 and the α-coherence of Lemma 3.2: πNρ(N, M)(x, y) = α(N, M)x =
α(N, M)πM(x, y). The three composition equations are obtained block by block by expanding ρ(N, M)ρ(M, K) = ρ(N, K) in blocks. The factorisation of lim1 is the isomorphism
of the free–torsion separation theorem (ii). [Proved]
28

What is preserved: the block decomposition is functorial at the level of inverse systems,
and π is a morphism of towers. / What is easily misread: π is a natural splitting morphism;
the splitting is not canonical, and γ measures its deviation.
Item (iii). Fix N. The index IN(M) is a monotonically nondecreasing sequence of
integers in a divisibility chain; boundedness means eventual constancy. Nested full-rank
sublattices of equal index must coincide, so im α(N, M) is eventually constant, the free
component satisfies ML, and lim1 F• = 0. By (ii) one obtains lim1 A• = 0. The equivalent
formulation “the Smith invariants are eventually stable” is synonymous with the index
being eventually constant, because Q di = IN(M) and each di in the divisibility chain is
monotonically nondecreasing.
There is also an elementary argument that does not depend on the Smith form and
that at the same time exposes the exact use of the fact “subgroups of bounded index
are finite”: if IN(M) ≤B holds uniformly in M, then each im α(N, M) is a subgroup
of FN ∼= Zr of index at most B. There are only finitely many subgroups of a finitely
generated free group with a given upper bound on the index, for the following reason:
let H ≤Zr have index k ≤B; then kZr ≤H (since the quotient Zr/H has order k,
multiplication by k carries every element into H), hence B! · Zr ≤kZr ≤H, that is, H
must contain the lattice B! · Zr; but Zr/B! · Zr is a finite group with only finitely many
subgroups, so H has only finitely many possibilities. The descending chain im α(N, M)
(M ≥N) takes values in a finite set and must therefore be constant after finitely many
steps, which again yields ML. This direction uses no diagonalisation hypothesis on r and
is therefore unconditional D0. [Proved]
What is preserved: the sufficient direction uses only “subgroups of bounded index are
finite” and is independent of whether α is diagonalisable. / What is easily misread: the
sufficient direction also requires the Smith form; in fact the Smith form only supplies the
index language, and the bounded-index argument does not depend on it.
Item (vi). Under supN ℓ(AN) ≤L, SN = T
M≥N im ρ(N, M) is a subgroup of AN of
length at most L. Here the hypothesis of the theorem must be used explicitly: since AN is
finitely generated, a subgroup of finite length must be finite (a Z-module of finite length
is a finite group; a finitely generated subgroup of finite length must be finite). Hence SN
is finite. dN = ℓ(SN) takes values in the finite set {0, . . . , L}; from ρ(N, M)(SM) ⊆SN
and the surjectivity for sufficiently large M it follows that dN is eventually equal to
some d∗≤L; the restriction map is then an index-preserving surjection and hence an
isomorphism; the kernel meets SM in zero and the lengths add, giving the transient
splitting AM ∼= SM ⊕ker ρ(N, M). This corollary has already appeared separately in the
rank-one part and the tameness part; here it is placed within the decomposition normal
form as the concrete content of “corollaries flow out automatically” of the L4 normal
form. Note: the uniform bound guarantees a finite asymptotic shape, not vanishing itself;
vanishing must still be decided by (iii) or (iv). [Proved]
What is preserved: under a uniform length bound the stable kernel is finite and the
transient splitting holds; this is the asymptotic-shape corollary of the normal form. / What
is easily misread: a uniform length bound implies vanishing of lim1; it only guarantees a
finite asymptotic shape, not vanishing.
6.3 Proof: the grading of (iv) and the uncountability of (v)
Item (iv) is treated in three parts, each marked with its grade.
Sufficient direction (D0). This is (iii), already proved.
29

General case of the reverse implication (D1). FN ∼= Zr is countable; an N-indexed
inverse sequence of countable abelian groups satisfies ML if and only if lim1 = 0, so
lim1 F• = 0 directly implies that the image chain of F• stabilises layer by layer, which
is equivalent to IN(M) being bounded and eventually constant; then (ii) carries the
conclusion over to A•. This paragraph does not claim an independent proof of that
countable-tower theorem; it only invokes it within the decomposition normal form, its
dependency is registered as D1, and any citation must mark it according to the inheritance
rules of Chapter 4.
Self-contained branches of the reverse implication (D0). The following two constructive
routes cover the common cases and do not use the external theorem above.
Rank-one branch: α(N, M) is multiplication by m(N, M) = Q
i<N di. Unbounded
index means that there are infinitely many growth steps |di| ≥2. If the valuation at a
single prime is unbounded, assemble a compatible family by p-adic truncation and the
Chinese remainder theorem; if the valuation at each prime is bounded while infinitely
many primes are involved, kill the enumerated integers by diagonalisation, choosing at
each step sN ∈{0, . . . , |dN|−1} with sN̸ ≡k (mod |dN|), which is possible since |dN| ≥2.
Both subbranches produce a compatible family not lying in im dF, so lim1 F•̸ = 0.
Simultaneously diagonalisable branch (D0). Choose a common basis so that α(N, M) =
diag(a1(N, M), . . . , ar(N, M)).
lim1 commutes with finite direct sums, so lim1 F• ∼=
L
j lim1(Z, aj(·)); by the rank-one branch, if the index of some coordinate is unbounded
then that component is nonzero, while if all are bounded the group vanishes by the
sufficient direction of (iii). The layerwise Smith basis is taken layer by layer only and is
not aligned across layers, but this branch already suffices to give the conclusion.
Grading conclusion: the reverse implication is D0 when r = 1 or when simultaneously
diagonalisable, and D1 when r ≥2 and non-diagonal. Any citation of (iv) must specify
the branch and must not merely write “by (iv)”. [Proved (the D0 branch and the D1
branch hold separately)]
What is preserved: the conclusion of (iv) is graded in two tiers: the decision that the
image chain is unstable is D0, and “unstable ⇒lim1 F̸ = 0” is D1 for non-diagonal general
rank. / What is easily misread: the whole sentence of (iv) is D0 or the whole sentence is
D1; in fact it splits into different grades according to r and the diagonalisability condition,
and the branch must be specified when citing it.
Item (v). The lim1 of a diagonal tower commutes with finite products, reducing to the
short exact sequence 0 →{dNZ} →{Z} →{Z/dNZ} →0 for r = 1. The first term’s lim
is T
N dNZ = 0, the second term’s lim is Z with lim1 = 0, and the third term is termwise
finite so lim1 = 0. The long exact sequence gives lim1{dNZ} ∼= Zd/Z.
The argument for uncountability must proceed in two steps and uses only the additive
group structure.
First step, Zd is uncountable. Here Zd is regarded only as the additive group of the
d-adic completion of the countable discrete group Z; its elements correspond one-to-one to
d-adic expansions P
k≥0 akdk (ak ∈{0, . . . , d −1}), so its cardinality is |Zd| = dℵ0, which
is uncountable.
At this point a local ledger marker must be inserted, forming a two-way index with
the consolidated ledger of 8.5.1 of Chapter 8, so that a reader of the main text is not left
completely unaware of the existence of this local defect.
[Local F3-tier ledger marker, see the complete ledger in 8.5.1] The first draft contains
a defect in the formulation of the additive-group isomorphism formula; the uncountability
conclusion at the upper tier is not contaminated and this is a local error at the F3 instance
30

tier; per the DLVP rules, anti-contamination isolation is applied and the F2 derivation
chain is not polluted upwards. Correction: if d contains a square prime factor, the
additive-group isomorphism should be written Zd ∼= Q
pa∥d Zpa; only when d is squarefree
does Zd ∼= Q
p|d Zp hold. This paper uses only the corollary that a finite product of this
product is uncountable: each Zpa is uncountable and a finite product of uncountable
groups is uncountable, so the uncountability conclusion in the composite case is unaffected
by this local defect in the isomorphism formula. This paper does not enter into a discussion
of isomorphisms at the ring level; all arguments remain at the level of the cardinality of
additive groups.
Second step, the quotient is uncountable. Zd is uncountable while Z is countable, so
the quotient Zd/Z is uncountable.
The remainder sequence ak = (d + 1)−1 mod dk is layerwise compatible, satisfies
(d + 1)ak ≡1 (mod dk), and cannot be realised by an integer, since (d + 1)m = 1 has
no integer solution. Hence the remainder sequence gives a nonzero class. When d is
composite, the compatible remainder sequence of 1/(d+1) in Zd still satisfies (d+1)ak ≡1
(mod dk) layer by layer and still cannot be realised by an integer, so it still gives a nonzero
class; this is a constructive assertion.
The machine-check (self-verification) reading R3 of this part independently recomputes
with d = 2, k = 4/8/12 and obtains 11/171/2731, in agreement with the three criteria of
layerwise congruence, integer non-vanishing, and pairwise compatibility; this reading is
evidence, not a theorem, and pins down only the sample d = 2; the composite case has
not been machine-checked. [Proved (uncountability and construction of the nonzero class)
/ measured (R3 numerical values)]
What is preserved: the lim1 of a diagonal tower is the quotient of the d-adic completion,
uncountability depends only on the cardinality of the additive group, and the remainder
sequence gives an explicit nonzero class. / What is easily misread: when d is composite
there are further conclusions at the level of ring structure; this paper uses only the additive
group structure and does not assert compatibility of ring isomorphisms with lim1.
6.4 Tier, dependencies, and residues
The L4 claim stops here: the standard constituents, the structure-preserving morphisms,
and the decomposition are all present, and the corollary flow of (iii)(v)(vi) is carried out
automatically by the normal form. Two grading dimensions must be distinguished: L4 is
a structural grading, referring to the syntactic completeness of the normal form; D0/D1 is
a dependency grading, indicating the external decision theorems used by the proof chain.
The two are mutually independent and cannot substitute for one another. Concretely,
the general case of the reverse implication of (iv) borrows the ML criterion theorem for
countable abelian towers and is graded D1; the contribution of this part is to invoke
that theorem within mixed towers via lim1 A ∼= lim1 F, and to give two self-contained
constructions (D0) for the rank-one and diagonalisable cases that do not depend on that
external theorem. Any citation of (iv) must mark the branch grade according to the
inheritance rules of Chapter 4.
Residual problems must be distinguished from the D1 dependency. This paper lists “a
characterisation of the structural invariants of lim1 for mixed towers” as a residue: this part
gives the uncountability and the d-adic quotient in the diagonal case, but does not give a
complete invariant for the general non-diagonal case. This residue is independent of the D1
dependency — even granting the countable-tower theorem, the concrete structure of lim1
31

in the general non-diagonal case remains uncharacterised by this paper. D1 guarantees
only the criterion of “vanishing or not”, not a characterisation of “the concrete structure of
lim1 as a group”. The restart condition for this residue is given in the final chapter.
7
Theorems Three and Four: Computable Criteria for
Tame Families and the Sampling Boundary
7.1
Integer-coefficient computable criterion for tame families
Theorem 7.1 (Integer-coefficient computable criterion for tame families). [proved
((ii)(iii)(iv) and the sufficient direction of (i)) / D1 (the reverse implication of (i),
D0 when rank one or simultaneously diagonalisable)] Let {XN, fN,M} be a definable filtered
family in an arbitrary o-minimal structure over a real closed field, with comparison maps
arbitrary and definable. Fix a dimension q and write Hq(XN; Z) ∼= Zbq(N) ⊕TN. Then:
(i) (criterion, graded) If for each N the Smith index chain [Zbq(N) : im α(N, M)] of
the free-component transition α(N, M) is bounded in M, then lim
←−
1 Hq(XN; Z) = 0; this
sufficient direction is D0. The reverse implication lim
←−
1 = 0 ⇒the index chain is bounded:
it is D0 only when the triangulation can be chosen so that α is simultaneously diagonalised
(fibres of product type or rank one); for a general o-minimal family, the triangulation
procedure itself does not guarantee that a unified basis across layers can be chosen making
α simultaneously diagonalisable, and this case is D1, depending on the “ML ⇔lim
←−
1 = 0”
decision theorem for inverse sequences of countable abelian groups. Any citation of this
item must indicate the branch grade according to the inheritance rules of Chapter 4.
(ii) (parallelism between field coefficients and integer coefficients, D0) The free vanishing
under field coefficients still holds and is fully consistent with the integer-coefficient criterion
of (i): under field coefficients one only needs bq(N) finite, whereas under integer coefficients
one must also examine the indices of α.
(iii) (computable procedure on finite chain complexes, D0) Deciding (i) can be carried
out on finite simplicial chain complexes: for each N, take the finite chain groups Cq(XN) ∼=
Zmq furnished by the triangulation, read off bq(N) and the elementary divisors of TN from
the Smith invariants of the integer boundary matrix ∂q, and then compute the Smith index
of the integer matrix of α(N, M).
(iv) (decidability boundary, D0) This theorem does not claim decidability for transition
sequences given by a general computable rule; “the index is constant from some term on”
is a condition of Π2 type and can encode the halting problem.
Preserved meaning: the sufficient direction of (i) and the field-coefficient conclusion
are D0; the reverse implication splits into D0/D1 according to whether the triangulation
admits a simultaneously diagonalising basis; the decision procedure applies only to explicit
integer matrices. / Easily misread as: the title “integer-coefficient computable criterion”
means the whole criterion is unconditionally self-contained; in fact the reverse implication
for a general tame family falls in D1, and computability covers only the finite decision
procedure, not the decidability of general computable sequences.
7.2
Proof
Item (i). By the o-minimal triangulation supply, the integer-coefficient homology of each
layer is finitely generated, so the hypotheses of the free–torsion separation theorem are
32

satisfied (each term Zbq(N) ⊕TN with TN finite).
Sufficient direction: the mixed tower structure decomposition theorem, item (iii) (D0),
yields lim
←−
1 = 0; this step uses only the fact that subgroups of bounded index are finite,
and does not depend on whether α is diagonalisable.
The reverse implication splits into two cases.
Ledger statement: the triangulation procedure outputs integer transition matrices
of the chain groups of each layer, but the triangulation itself does not automatically
guarantee that a unified basis across layers can be chosen so that the transition matrix α
is simultaneously diagonalised; this is a negative procedural property. This paper gives
no strict proof, and constructs no concrete o-minimal definable family serving as a strict
counterexample to “simultaneous diagonalisation is impossible in general”.
[Cross-reference: the ledger of open assertions is detailed in the internal ledger of
Section 8.5.2.]
Accordingly the statement of this paper is downgraded to: one cannot presume that
the output of triangulation naturally comes with a simultaneously diagonalising cross-layer
basis.
If on a concrete family the triangulation can be completed and a unified cross-layer
basis chosen making α simultaneously diagonalisable, then the reverse implication drops
to D0;
if the matrices obtained from the triangulation cannot be simultaneously diagonalised,
the existing proof chain must invoke the decision theorem for inverse sequences of countable
abelian groups, marked D1.
If the triangulation can be chosen so that α is simultaneously diagonalised — fibres of
product type, fibres of rank one, or transition matrices diagonal in a unified basis — then
the simultaneously-diagonalisable self-contained branch (D0) of item (iv) of the mixed
tower structure decomposition theorem gives lim
←−
1 = 0 ⇒the index is bounded. If the
triangulation yields only general non-diagonal integer matrices, this reverse implication
must pass through the decision theorem for inverse sequences of countable abelian groups
(D1); this paper only plugs it into the definable family and does not pass it off as an
independent proof.
[proved (D0 branch) / D1 (general non-diagonal branch)]
Preserved meaning: the integer-coefficient criterion for definable families splits into two
grades; product-type and rank-one fibres are self-contained, general non-diagonal fibres are
D1. / Easily misread as: the triangulation supply delivers simultaneous diagonalisability
of α at the same time; triangulation only guarantees that matrices exist, not that their
Smith structure is simple.
Item (ii). Under field coefficients, Z is replaced by a field F; finite dimension is finite
length, the image chain strictly descends at most bq(N) times, and is independent of the
divisibility pattern of α; under integer coefficients, Zbq has infinite length, and the length
criterion no longer covers the free component, so the index criterion must be added. Both
statements can hold simultaneously, and this is the precise meaning of “free under field
coefficients, not free under integer coefficients”. This conclusion does not depend on any
unrun numerics. [proved]
Preserved meaning: the field-coefficient and integer-coefficient conclusions hold in
parallel, the former vanishes freely while the latter requires the index. / Easily misread as:
the difficulty of the integer-coefficient criterion comes from the failure of the field-coefficient
conclusion; the two conclusions do not contradict each other, and the difficulty comes
from the infinite length of the free component.
33

Item (iii). Constructive account: the o-minimal triangulation gives finitely many open
simplices, the chain groups are free of finite rank; ∂q is an integer matrix, and its Smith
normal form gives both the rank of the kernel and the torsion factors of the cokernel, so
the free rank and torsion elementary divisors of Hq can be read off in finitely many steps;
the transition matrix is given by the integer-coefficient representation of the simplicial
approximation, and its Smith index is computed by definition.
The cost estimate must be split into three parts and must not be merged into a single
cubic statement:
First, the Smith form cost of the single-layer boundary matrix ∂q (size mq−1 × mq) is
of order O(m3
q) integer operations; from this one reads off the rank of the kernel, the rank
of the image, and the torsion factors of the cokernel, obtaining simultaneously bq(N) and
the elementary divisors of TN.
Second, the Smith form cost of the transition matrix α(N, M) (size bq(N) × bq(M))
is O(bq(N)2 · bq(M)) (by the standard integer elimination upper bound); the matrix size
depends on the ranks of two layers and is not a function of the chain-group rank of a
single layer.
Third, the integer-operation cost of the index product Q di and of comparing indices
of adjacent layers is counted separately, and its magnitude depends on the number of
digits of the indices themselves.
The total cost is the sum of the three parts, and no claim is made about any smaller
complexity; nor are the three parts merged into a single “cube of the chain-group rank”
statement. [proved (algorithmic correctness) / programmatic (the costs are asymptotic
upper bounds, not measured constants)]
Preserved meaning: the cost of the computable procedure is estimated on three
independent levels, with the single-layer Smith form, the transition Smith form, and the
index operations each having their own magnitude. / Easily misread as: the total cost
can be uniformly written as the cube of the chain-group rank; the transition matrix size
depends on the ranks of two layers and cannot be bounded by a single-layer rank.
Item (iv). “The index is constant from some term on” is a Π2-type condition and can
encode the halting problem; this paper provides a finite decision procedure only in the
case given by explicit integer matrices, and makes no decidability claim about abstractly
given towers. [proved]
Preserved meaning: the decidability claim covers only explicit integer matrices and
does not extend to general computable sequences. / Easily misread as: the theorem gives
a decidability algorithm for arbitrary computable rules.
7.3
Relation to the positive theorem of the tameness paper, and
the boundary
The tameness paper has proved that a definable family satisfies ML and lim
←−
1 = 0 under
arbitrary field coefficients, and has located the integer-coefficient obstruction in the growth
of Smith invariants. Theorem 7.1 does not depend on any unrun numerics, and its proof
uses only the triangulation supply, the free–torsion separation theorem, and the mixed
tower structure decomposition theorem. It advances the field-coefficient positive theorem
into an integer-coefficient computable criterion while preserving its decidability boundary:
the decision procedure applies to explicit integer matrices and does not extend to general
computable sequences.
The dependency grading must be stated and must be consistent with the proof of
34

Section 7.2: the sufficient direction of Theorem 7.1 (i) is given self-containedly by item (iii)
of the mixed tower structure decomposition theorem and is D0; the reverse implication
is D0 in the product-type and rank-one cases (the simultaneously-diagonalisable selfcontained branch) and D1 for a general non-diagonal o-minimal family, depending on
the decision theorem for towers of countable abelian groups. The sampling family on the
circle is the rank-one case, and its non-zero class construction is fully self-contained; the
next section gives an explicit realisation on this basis.
The triangulation procedure does not guarantee a unified cross-layer basis making α
simultaneously diagonalisable, so this necessary-and-sufficient criterion is D1 for a general
tame family; it is D0 only when the triangulation can be chosen so that α is simultaneously
diagonalisable (as with product-type or rank-one fibres). This grading is not altered by
the theorem title: the “computable” in the title refers to the executability of the decision
procedure on explicit integer matrices (D0), whereas the necessity-and-sufficiency of the
“criterion” is graded D0/D1 according to the triangulation structure. These are different
dimensions and cannot be substituted for each other.
Preserved meaning: the advance of Theorem 7.1 over the positive theorem of the
tameness paper is stratified by D0/D1, with product-type and rank-one fibres fully selfcontained and general non-diagonal fibres retaining the D1 mark. / Easily misread
as: the integer-coefficient computable criterion already covers all o-minimal families
unconditionally; the reverse implication for general non-diagonal families remains D1.
7.4
First Betti bound of circle sampling complexes and the
failure channel
Theorem 7.2 (First Betti bound of circle sampling complexes and the failure channel).
[proved ((ii)(iii)) / D2 (general scales t > 0 of (i)) / D0 (t = 0 and first-order scales of
(i))] Let Pn be n equidistant points on the circle, let Kn(t) be their Vietoris–Rips complex,
and let the threshold t be measured in normalised arc length. Then:
(i) (first Betti bound) At t = 0, Kn(0) consists of n isolated points, b1 = 0, this case
is trivial and is D0. Below, let t > 0. Then for every n and t > 0, b1(Kn(t)) ≤1; at
the first-order scale 1/n ≤t < 2/n it equals 1 (D0), and on the samples n = 6/8/10/12,
t = 0.45 it equals 0 (D0, sampled numerics); for general scales t ≥2/n, b1 ≤1 is supported
by the Adamaszek–Adams theorem and is D2.
(ii) (failure channel, D0) When {Kn(tn)} is formed into a tower by inclusion, if
the Smith index chain of the first free component is bounded then lim
←−
1 H1( · ; Z) = 0,
independently of the orders of the torsion components; if the index is unbounded, then in
the rank-one case lim
←−
1̸ = 0. This item is D0, but carries an applicability boundary: the
rank-one self-contained construction applies to towers whose transition is multiplication
by an integer m(N, M); the homology transition induced by the inclusion map can, when
b1 = 1, be written as multiplication by an integer after a choice of basis, hence applies; if
the basis choice is not consistent across layers, then a layer-by-layer Smith basis alignment
is required, and this paper does not claim that this alignment holds automatically — this
is the applicability boundary of this item.
(iii) (precise formulation of the problem, D0) The correct form of the sampling-tower
problem is not “does unbounded torsion occur”, but “is the Smith index of the free component
unbounded”; this theorem provides precisely this reformulation and does not claim that any
concrete sampling rule does or does not produce an unbounded index.
Preserved meaning: in (i), t = 0 and the first-order scale are D0, and the general scale
35

is D2; the failure channel of (ii) is D0 but is constrained by basis-choice consistency; (iii)
rewrites the problem from torsion to index. / Easily misread as: the bound b1 ≤1 of (i) is a
self-contained conclusion at all scales; the general scale depends on the Adamaszek–Adams
theorem (D2) and is not passed off as self-contained evidence.
7.5
Proof
Item (i) splits into three cases, and the first-order-scale reasoning must not be extrapolated
to all scales.
t = 0: the VR complex is n isolated points, H1 = 0, b1 = 0, trivial.
First-order scale 1/n ≤t < 2/n: the adjacent distance 1/n reaches the threshold while
the next-nearest distance 2/n does not, the 1-skeleton is exactly the n-cycle Cn, the edge
count is E = n, and dim ker ∂1 = E −n + 1 = 1; there are no 2-simplices at this scale, so
b1 = 1. This argument uses only graph counting and is D0.
General scale t ≥2/n: the 1-skeleton is the circulant graph Ck
n with k = ⌊nt⌋, the
edge count is E = nk, the dimension of ker ∂1 is n(k −1) + 1 and can be far greater than
one, and “the 1-skeleton is a subgraph of the n-cycle” is false here. At this point the
basis of b1 ≤1 is not a subgraph argument but the Adamaszek–Adams theorem: the VR
complex of any finite point set on the circle is homotopy equivalent to a wedge of a point,
odd-dimensional spheres, or spheres of the same even dimension, so the first Betti number
never exceeds one. This step is D2.
The machine-check (self-verification) reading R9 of this paper rechecks, with n = 7,
k = 2, that ker ∂1 = 8, confirming the applicability boundary of the subgraph argument;
R9 only rechecks the counterexample to ker ∂1 > 1 for k ≥2 and does not pass itself off
as evidence for the Adamaszek–Adams theorem. R7 applies Fraction elimination with
integer boundary matrices at n = 6/8/10/12 and two thresholds, obtaining 1/1/1/1 (tight)
and 0/0/0/0 (wide), and an independent graph-theoretic cross-check using the formula
E −V + 1 = 1 agrees in 8/8 cases, providing F-v support for the above samples. Both
readings are evidence, not theorems. [proved (t = 0 and first-order scale) / D2 (general
scale) / measured (R7, R9 numerics)]
Preserved meaning: the b1 bounds at the first-order scale and at t = 0 are self-contained,
and the general scale is supported by D2; the readings only recheck the samples and the
counterexample. / Easily misread as: R7 and R9 have proved b1 ≤1 at general scales;
they cover only finitely many samples and the counterexample for k ≥2, while the general
scale is borne by the D2 theorem.
Item (ii). b1 ≤1 means the free rank is one or zero. When the free rank is zero, each
term H1 is a finite group, of finite length termwise, ML holds and lim
←−
1 = 0 (free–torsion
separation theorem (iii), D0); when the free rank is one, by (i) and the rank-one branch
(D0) of item (iv) of the mixed tower structure decomposition theorem, the index is
bounded if and only if lim
←−
1 vanishes. The torsion components are automatically ML by
the free–torsion separation theorem (iii) and do not affect the criterion.
The applicability of the rank-one branch to sampling towers must be checked. The
rank-one self-contained construction requires the transition to be multiplication by an
integer m(N, M); the homology transition induced by the inclusion map, when b1 = 1, is,
if each layer is given a generator making the transition matrix integral, a 1 × 1 matrix,
i.e. multiplication by some integer m(N, M). Hence it applies. If the basis choice is
not consistent across layers, the transition matrix is still a 1 × 1 integer matrix, but its
representation as “multiplication by an integer” varies with the basis; a layer-by-layer
36

Smith basis alignment removes this discrepancy, and this paper does not claim that the
alignment holds automatically. This is the applicability boundary of the theorem; it does
not affect the validity of b1 ≤1 and of the index criterion, and affects only the concrete
values of the explicit non-zero classes. Whether the transition induced by the inclusion
map realises an unbounded index depends on the sampling geometry; this paper neither
constructs nor rules it out, and it is listed as residual one. [proved]
Preserved meaning: the failure channel of a rank-one sampling tower is D0, provided
the basis choice allows the transition to be written as multiplication by an integer; when
cross-layer bases are inconsistent, the alignment must be argued separately. / Easily
misread as: the rank-one branch applies unconditionally to sampling towers with arbitrary
basis choices; when bases are inconsistent, the explicit non-zero classes must be recomputed,
while the criterion itself is unaffected.
Item (iii). This is a direct corollary of (i) and (ii): the necessary channel for the failure
of a sampling tower is the growth of the free index. It does not answer “whether a concrete
sampling rule realises this channel”. [proved]
Preserved meaning: the correct form of the sampling-tower problem is whether the free
index is bounded. / Easily misread as: this theorem has constructed a sampling rule with
unbounded index; it only gives the reformulation, and neither constructs nor excludes.
7.6
Restatement of the sampling problem and its boundary
The registrations in the various papers that take “torsion of unbounded order” or “groups
of unbounded order” as the failure marker must be rewritten for circle sampling, the
simplest model. Theorem 7.2 shows that the first Betti number never exceeds one, so
torsion orders do not constitute an independent channel; what can genuinely make ML
fail is unboundedness of the index on the free component of rank one, i.e. the divisibility
pattern of the transition degrees. This restatement rewrites the problem from “does torsion
exist” into “is the index unbounded”.
For sampling families in higher dimensions or with non-constant fibres, this section
remains open, and its relation to D1 must be indicated: even if higher-dimensional families
admit no new torsion channel, their free-index criterion is likewise D1 in the non-diagonal
case r ≥2; the D0 conclusions of this paper are limited to circle sampling of rank
one. The b1 bound for higher-dimensional families is likewise not extrapolable from the
Adamaszek–Adams theorem, which covers only the circle; if the free-index criterion for
higher-dimensional families requires necessity-and-sufficiency, it must be proved separately
or cited from an external theorem.
Preserved meaning: the D0 conclusions for circle sampling families are limited to the
rank-one case, and the free-index criterion for higher-dimensional families is D1 in the
non-diagonal case. / Easily misread as: the D0 conclusions for circle sampling can be
extrapolated to arbitrary sampling families; higher-dimensional families are not covered
by D2, and their non-diagonal free-index criterion is also D1.
37

8
Theorem Five: The Disappearance–Failure
Dichotomy and Its Explicit Realisation
8.1
Statement of the Theorem
Theorem 8.1 (Dichotomy and Realisation). [Proved (parts (i), (ii), (iv) and the D0
part of (iii)) / D1 (the unbounded free-index branch of (iii), for non-diagonal cases with
r ≥2)]. Within the class of N-indexed inverse systems of finitely generated abelian groups:
(i) (Disappearance channel, D0) If the torsion component of each term is finite and the
free-component index chain is bounded for every N, then the Mittag–Leffler condition
holds and lim
←−
1 = 0. In particular, the torsion order supN |TN| may be unbounded
without altering the conclusion. This channel is realised by the Moore projection
tower AN = Z/pN, where ρ(N, M) is the projection modulo pN: the torsion order
pN is unbounded, the image chain stabilises under surjectivity, strictly descends to
zero in finitely many steps, and lim
←−
1 = 0.
(ii) (Failure channel, D0) If the free component has unbounded index and free rank equal
to 1, then the Mittag–Leffler condition fails and lim
←−
1̸ = 0; an explicit non-zero class
can be given. This channel is realised by the circle tower AN = Z, ρ(N, M) = ×dM−N
with d ≥2: the index dM−N is unbounded and the image chain strictly descends
infinitely many times. The compatible residue sequence for 1/(d + 1) yields a nonzero class in lim
←−
1; for d = 2 the residues are 11, 171, 2731. Window readings and
full-chain claims must be separated: the machine-check (self-proved) reading R3 in
this paper only covers the sample with d = 2, K = 12, locking the residue sequence
11/171/2731 and the congruences across layers; it does not support the full-chain
claim “strictly descends infinitely many times”. The full-chain claim follows from
the proof of the rank-one self-contained construction and does not rely on window
readings. Window readings for general d have not been machine-checked.
(iii) (Exhaustiveness, D0 part + D1 part) Within this model class, if lim
←−
1̸ = 0, then
the free component necessarily fails to have bounded index. This statement splits
into two levels: when the torsion component is termwise finite, it cannot produce
non-zero lim
←−
1 on its own; this is D0 and follows directly from the length criterion for
torsion components. The implication that unbounded free-component index implies
lim
←−
1̸ = 0 is D0 when r = 1 or when the operators α are simultaneously diagonalisable
(rank-one self-contained construction and diagonal branch), and D1 when r ≥2 and
α is non-diagonal (it relies on the decision theorem “Mittag–Leffler ⇐⇒lim
←−
1 = 0”
for inverse sequences of countable abelian groups, see the dependency grading table
in Chapter 4). The statement that the two channels exhaust all sources of failure is
a conditional D1 conclusion in the general non-diagonal rank case.
(iv) (Boundary, D0) If the torsion component is not termwise finite, for example the
inclusion tower piZ ⊂Z, then neither (i) nor (iii) applies, and lim
←−
1 ∼= Zp/Z̸ = 0
can arise from infinite length. This lies outside the hypotheses of the present paper
and is registered as a boundary case rather than a counterexample. This boundary
coincides with the boundary discussion of the piZ inclusion tower in the chapter on
free–torsion decomposition, and the two passages cross-reference each other.
38

mixed tower {AN, ρ(N, M)}
TN finite, free rank r
is the free index sequence {IN} bounded?
lim
←−
1 A• = 0
disappearance channel
lim
←−
1 A•̸ = 0
failure channel
termwise finite TN is automatically
Mittag–Leffler: it never enters the test
yes
no
dichotomy
Figure 2: The disappearance–failure dichotomy. Whether lim
←−
1 vanishes is decided entirely by the
free index sequence {IN}: boundedness gives the disappearance channel, unboundedness with
free rank one gives the failure channel. The torsion component never takes part in the test.
Recorded meaning: the disappearance and failure channels (i) and (ii) are both D0. The
exhaustiveness claim (iii) is unconditional only in its D0 part; the unbounded free-index
branch is graded D0 or D1 according to rank and diagonalisability. Item (iv) is a boundary
registration outside the hypotheses. Common misreading: the whole exhaustiveness
statement (iii) holds unconditionally. In fact the non-diagonal general-rank free-index
branch inherits D1, and citations must mark the branch grade.
8.2
Proof
Proof of (i). Termwise finite torsion component =⇒finite length =⇒Mittag–Leffler
=⇒lim
←−
1 T• = 0 (free–torsion decomposition theorem (iii), D0). Bounded free-component
index =⇒stabilisation of the image chain =⇒Mittag–Leffler =⇒lim
←−
1 F• = 0 (mixed
tower decomposition theorem (iii), D0). By free–torsion decomposition theorem (ii),
lim
←−
1 A• = 0. The Moore projection tower realisation satisfies the hypotheses: TN = Z/3N
is finite, FN = 0, and ρ is surjective. The machine-check (self-proved) reading R1 gives
consistent strictly descending zero results across two channels over 14 layers. This reading
is evidence, not a theorem; its two channels share the fact that the modular projection is
surjective, so it constitutes cross-validation rather than two independent chains of evidence.
Unbounded torsion order coexists with disappearance because the length criterion requires
only termwise finiteness, not uniform boundedness. [Proved]
Recorded meaning: the disappearance channel is assembled in two steps: the length
criterion for torsion components and bounded index for free components, both D0. Common misreading: R1 independently validates the entire disappearance channel. R1 only
corroborates the point that unbounded torsion order can coexist with image stabilisation,
and its two channels are not fully independent.
Proof of (ii). For free rank one and unbounded index, the rank-one self-contained
39

construction produces compatible families not lying in im dF along two branches: when
the p-adic valuation is unbounded for a single prime, assemble using p-adic truncation
and the Chinese remainder theorem; when every prime valuation is bounded but infinitely
many primes are involved, diagonalise over an enumeration of integers, choosing at each
step sN ∈{0, . . . , |dN| −1} such that sN̸ ≡k (mod |dN|). Neither branch invokes the
countable tower theorem, so the grade is D0.
The explicit non-zero class is given by ak = (d + 1)−1 (mod dk). The machine-check
(self-proved) reading R3 uses d = 2, k = 4/8/12 to obtain 11/171/2731, with three criteria
verified one by one: the layerwise congruence (d + 1)ak ≡1 (mod dk) holds; pairwise
compatibility (ak+1 ≡ak (mod dk)) holds; and as integers, (d + 1)ak −1̸ = 0 holds. This
reading is evidence, not a theorem, and only locks the sample for d = 2.
When d is composite, the compatible residue sequence for 1/(d + 1) in Zd still satisfies
(d + 1)ak ≡1 (mod dk) layerwise and cannot be realised by integers, so it still gives a
non-zero class. This is a constructive claim and has not been machine-checked. The
uncountability of the composite case and the d-adic quotient structure are given in mixed
tower decomposition theorem (v); its cardinality argument uses only the additive group
structure of Zd and does not assert ring isomorphism or compatibility for lim
←−
1.
The free–torsion decomposition theorem (ii) pushes the non-zero class from the free
component back into the mixed tower. Reading R4 on AN = Z ⊕Z/3N gives consistent
two-channel results with free strict step 11 and constant torsion image, confirming that
the non-zero class arises from the free summand. Channel B of R4 uses free–torsion
decomposition theorem (iii) for the torsion-component assessment; this is a citation, not
an independent computation, so R4 only corroborates decomposition and not the reverse
implication. [Proved (construction) / measured (numerics R3, R4)]
Recorded meaning: the failure channel is D0 at rank one, with explicit non-zero
classes given by compatible residue sequences; the sample for d = 2 is machine-checked.
Common misreading: R3 proves that the residue sequence is non-zero for general d. It
only machine-checks d = 2; the composite case is a constructive claim.
Proof of (iii). Suppose lim
←−
1 A•̸ = 0. By free–torsion decomposition theorem (ii) (D0),
lim
←−
1 F•̸ = 0. If all IN(M) are bounded, mixed tower decomposition theorem (iii) (D0)
gives lim
←−
1 F• = 0, a contradiction. Therefore the free index must be unbounded. This
step uses only the D0 isomorphism from (ii) and the D0 forward direction of (iii); the
conclusion lim
←−
1 A̸ = 0 =⇒unbounded free index is graded D0.
The reverse exhaustiveness statement splits into two levels. When the torsion component is termwise finite, lim
←−
1 T• = 0 is D0 (free–torsion decomposition theorem (iii)), so
torsion components alone cannot produce non-zero lim
←−
1. The implication that unbounded
free-component index implies lim
←−
1 F•̸ = 0 is D0 when r = 1 or α is simultaneously diagonalisable (rank-one self-contained construction and diagonal branch, see part (ii) of §8.2),
and D1 when r ≥2 and α is non-diagonal, relying on the decision theorem “Mittag–Leffler
⇐⇒
lim
←−
1 = 0” for inverse sequences of countable abelian groups. Therefore, within
the hypotheses, the D0 part of the claim “failure can only arise from unbounded free
index” is the direction lim
←−
1 A̸ = 0 =⇒unbounded index; the direction unbounded index
=⇒lim
←−
1 A̸ = 0 is D1 in the non-diagonal general-rank case. When citing (iii), branch
grades must be marked following the inheritance rules of Chapter 4; one may not simply
write “by exhaustiveness”. [Proved (D0 direction) / D1 (non-diagonal reverse)]
Recorded meaning: the D0 direction of (iii) is “failure =⇒unbounded index”; the
D1 direction is “unbounded index =⇒failure” for non-diagonal general rank. Common
40

misreading: the exhaustiveness statement as a whole is D0. In fact the two directions
carry different grades, and citations must specify the direction.
Proof of (iv). The tower piZ is a Z-module of infinite length and does not fall under the
“finite torsion component” hypothesis; its lim
←−
1 ∼= Zp/Z̸ = 0 arises from infinite length. This
paper marks such examples as boundary cases, does not fit them into the dichotomy, and
does not use them to refute the dichotomy. This boundary coincides with the discussion
of the piZ inclusion tower in the free–torsion decomposition chapter: that chapter notes
that the isomorphism (ii) fails once “TN finite” is dropped, while here we note that the
hypotheses of the dichotomy are likewise violated. [Proved]
Recorded meaning: the piZ inclusion tower lies outside the hypotheses of the dichotomy
and is registered as a boundary, not a counterexample. Common misreading: the piZ
inclusion tower is a counterexample to the dichotomy. It is an out-of-hypothesis boundary,
and the dichotomy remains valid under its stated assumptions.
8.3
Closed Form and Dependency Grading of the Main Inference
The three registered main inferences now receive a positive closure, but the closure takes
the form of a splitting rather than a direct confirmation: “unbounded growth of torsion”
and “lim
←−
1 failure” are not the same channel. Unbounded growth of torsion order belongs
to the disappearance channel and is governed by the length criterion; what causes lim
←−
1
failure is unbounded growth of the free index, governed by the Smith divisibility pattern.
The dependency grading of the closure must be stated precisely. The closure of the false
half of the main inference — “unbounded torsion =⇒failure” — is D0: its negation uses
only the disappearance channel (the torsion length criterion) and the sufficient direction
for bounded free index, both D0, with no appeal to external theorems. The other half of
the closure — “failure arises from unbounded free index” — has D0 direction “failure =⇒
unbounded index”, while “unbounded index =⇒failure” is D0 for r = 1 or simultaneous
diagonalisability and D1 for r ≥2 non-diagonal. The closure of the main inference is
therefore not an unconditional dichotomy: the D0 part closes completely, while the D1
part retains a dependency on external theorems in the non-diagonal general-rank case.
The machine-check (self-proved) reading R8 places two samples side by side: Sample
A has unbounded torsion order 312, satisfies Mittag–Leffler, and lim
←−
1 = 0; Sample B has
unbounded index 212, violates Mittag–Leffler, and lim
←−
1̸ = 0. The coexistence of both
samples constitutes a direct disproof of the original inference and an entry point for
its reformulation. R8 is a logical-combination reading, not an independent two-channel
verification; it only corroborates the dichotomy and does not corroborate the reverse
implication for r ≥2 non-diagonal. None of the nine readings independently verify that
reverse implication.
Recorded meaning: the closure of the false half of the main inference is D0; the D0
direction of the other half is “failure =⇒unbounded index”, and the D1 direction is
“unbounded index =⇒failure” for non-diagonal general rank. Common misreading: the
paired samples in R8 prove the entire dichotomy. R8 only corroborates separation and
the dichotomy; it does not raise the dependency grade of any subclaim.
8.4
Relation to Known Counterexamples
The piZ counterexample, the circle tower with minimal growth d = 2, and the cyclotomic
example each occupy their place under the dichotomy.
41

The piZ inclusion tower violates the hypothesis of termwise finite torsion components
and belongs to the boundary (item (iv) of §8.2 and the same boundary in the free–
torsion decomposition chapter). The circle tower and cyclotomic examples are geometric
realisations of the free-index channel; both are isomorphic to {dNZ ⊂Z}, with the same
non-zero class 1/(d + 1). The transition maps in both examples are multiplication by an
integer, falling within the coverage of the rank-one self-contained construction and graded
D0.
The “degeneracy” of the cyclotomic example (fixed fibre, no refinement) acquires
a clear meaning under the dichotomy: it is sufficient because failure is determined by
the arithmetic of the morphism rather than the complexity of the fibre; fixing the fibre
is precisely the clean setup that isolates the arithmetic channel. This observation is
explanatory and does not constitute a new theorem.
Recorded meaning: known counterexamples fall under the dichotomy into boundary
cases, the D0 failure channel, or explanatory observations. Common misreading: the
degeneracy of the cyclotomic example proves the dichotomy in general. It is merely a
clean sample for the rank-one D0 channel and does not cover non-diagonal general rank.
8.5
Internal Assertion Ledger: Bookkeeping for Local Defects
and Incomplete Claims
[Programmatic ledger chapter; no new mathematical theorems are produced; this section
belongs to internal evidence management of the paper. DLVP layered marking: F3
local errors at the instance level, F2 open claims at the derivation level; F3→F2 backcontamination isolation is enforced, and local defects are assumed not to propagate upward
into the proof chains of upper theorems.]
This section compiles locally bookkept entries identified across the paper in proof
chains, literature citations, and structural assertions, which do not contaminate upper
theorem chains. This material is not itself a theorem; it serves only as honest internal
bookkeeping for the paper. The mathematical conclusions of the upper main theorem
chain are not overturned by the local entries below; all listed defects are isolated to local
positions.
8.5.1
F-i Local Identity Correction: Additive Group Isomorphism Statement
for Composite Zd [DLVP level: F3 instance level; back-contamination
isolation: confirmed no F2 derivation-chain propagation]
In §6.3 of Chapter 6 and Appendix C.3, the initial draft contained the statement:
“When d is composite, Zd is isomorphic as an additive group to Q
p|d Zp.”
This equality holds only when d is square-free. For composite d with squared prime
factors the correct form is Zd ∼= Q
pa∥d Zpa.
Isolation assessment: this sentence was used only to argue uncountability of finite
products. Both Zpa and Zp are uncountable additive abelian groups, and the finite product
of uncountable groups remains uncountable. Therefore the upper uncountability conclusion
is unaffected by this error in the local isomorphism formula, and no contamination reaches
any theorem statement. A two-way F3 ledger marker pointing to this subsection has been
added locally in §6.3 of the main text; the isomorphism statement in the main body has
been corrected, and this ledger entry is retained for record.
42

8.5.2
Bookkeeping for Structural Assertions: O-minimal Triangulation and
Simultaneous Diagonalisability [DLVP level: F2 open derivation claim]
In §7.2 the initial draft used a strong formulation: “For a general o-minimal family, the
matrices α obtained via triangulation are generally not simultaneously diagonalisable.”
After internal review, the available argument only establishes that the triangulation
procedure itself does not automatically yield a uniform diagonal basis across layers. It
does not unconditionally establish the universal negative statement that no o-minimal
family can ever be simultaneously diagonalisable: a rigorous proof is absent, and no
publicly citable counterexample is available.
Bookkeeping treatment: the main text is downgraded to a conditional statement with
two branches:
If, for a given definable family, one may select a uniform cross-layer basis achieving
simultaneous diagonalisability, then the reverse implication is graded D0.
If the matrices output by the triangulation cannot be simultaneously diagonalisable,
then the proof chain must introduce an external D1 dependency.
This paper does not prove the universal claim that simultaneous diagonalisability
necessarily fails in the general case. That claim is marked as an internal open assertion
and is not incorporated into the theorem system. All D0/D1 grading criteria depend only
on the factual existence or non-existence of a cross-layer diagonalisable basis, not on the
truth value of this universal claim. A cross-reference from §7.2 points to this ledger record.
8.5.3
Pending Verification Entries for Literature Citations (reference order
unchanged, bookkeeping only)
Gray 1966, Topology 5 (3): cited here as an early source for the equivalence “Mittag–Leffler
⇐⇒lim
←−
1 = 0” for countable abelian inverse sequences. The main body of that paper
treats the classification of homotopy n-types; the original text requires manual reading to
verify whether this equivalence is explicitly and fully stated there.
Bookkeeping rule: the present writing uses Emmanouil 2015 as the primary source for
an explicit statement of the equivalence. Gray 1966 is marked as a historical pointer. If
later reading confirms that Gray does not contain the equivalence, Gray will be removed
from the direct source list for the D1 dependency, retaining Emmanouil and Jensen 1972
as primary citations; the D1 dependency grade itself remains unchanged.
Adamaszek–Adams 2017 paraphrase pending verification: this paper paraphrases the
result that the VR complex of a finite set of points on the circle is homotopy equivalent
to a point, an odd-dimensional sphere, or a wedge sum of even-dimensional spheres, from
which b1 ≤1 is deduced. The original theorem requires manual inspection to verify
the tightness of the paraphrase; the corollary b1 ≤1 is unaffected by looseness in the
paraphrase.
Remark: the two entries above are only pending checks on external textual content.
Existing D1/D2 dependency labels do not disappear as a result of verification; only the
attribution of sources may change.
8.5.4
Reference Ledger: Duplicate Registration Entry
References [16] and [1] are duplicate registrations for the same monograph by Weibel.
This is an editorial compromise made to preserve the citation numbering sequence in the
43

main text. If publication permits renumbering of citations, the two entries may be merged.
This duplication is an editorial defect and does not affect the mathematical argument.
8.5.5
Boundary Notes for Ledger Entries (restatement of DLVP
back-contamination rules)
All entries in this subsection are records at the evidence-ledger level and follow the layered
validation back-contamination constraints:
§8.5.1 is an F3 local formula error at the instance level, marked and corrected locally
in §6.3, with no contamination of the upper F2 theorem chain.
§8.5.2 is bookkeeping for downgrading an overstrong F2 assertion: the D0/D1 inheritance rules do not depend at all on the truth value of the universal claim, so the grading
system remains robust.
§8.5.3 is pending verification of external literature: it affects only citation provenance
and does not alter D1/D2 dependency grades.
§8.5.4 is an editorial formatting defect in the reference list.
Recorded meaning: all defects listed are isolated to local positions. The five main
theorems, the dependency grading table, the machine-check ledger R1–R9, and the openledger restart condition are not corrupted by these local entries. Common misreading:
these ledger entries indicate essential gaps in the main theorem chain. The logical chain of
all upper mathematical conclusions is not overturned by the local items in this subsection.
9
Conclusion, Calibration Record and Open Ledger
[Stance baseline: a conditionalised equivalence framework; this paper carries registered F3
local accounting, F2 open assertions, and pending verification entries, so the conclusion
does not use unconditional strong claims; all main conclusions inherit D0/D1 branch
constraints.]
This paper completes the split-style closure of the open inference registered three times
in the filtered geometric compactness series — that unbounded growth of the torsion
component must destabilise the image chain and force lim
←−
1 to be nonzero. Through the
free–torsion decomposition of inverse systems of finitely generated abelian groups, the
vanishing problem for lim
←−
1 of a mixed tower is reduced to the free-component tower; one
half of the original inference (“unbounded torsion growth implies failure”) is proved to
fail; what truly controls the vanishing–failure dichotomy is the divisibility pattern of the
Smith indices of the free transition matrices, not the order growth of the torsion part.
Taken together, the main results admit a conditional formulation:
For N-indexed inverse systems of finitely generated abelian groups, the termwise finite
torsion component contributes nothing to lim
←−
1 whether or not its order is unbounded;
lim
←−
1A• ∼= lim
←−
1F•, and this isomorphism is a D0 self-sufficient conclusion.
Free-component tower: finite generation of subgroups of bounded index gives the
sufficiency direction (D0); the reverse implication (lim
←−
1F• = 0 implies bounded indices)
is D0 self-sufficient under rank one or simultaneous diagonalisation; the general r ≥2
non-diagonal case is marked D1, depending on the ML–lim
←−
1 equivalence criterion for
countable inverse sequences of abelian groups.
Tame o-minimal families after triangulation yield integer-coefficient homology towers:
the vanishing property at the field-coefficient level is free; the integer-coefficient case must
44

examine the Smith indices of the free part; the criterion inherits the D0/D1 grading and
does not presume the existence of a simultaneous cross-level diagonalising basis.
Built into the paper is a meta-accounting system of “dependency grading D0/D1/D2
+ reading–strength calibration + F-i/F-v typing + three-family labels”; Section 8.5 is the
consolidated internal assertion ledger, isolating F3 local errors, F2 open assertions, and
literature pending-verification entries, following the layered anti-seepage rule so that local
defects do not contaminate the derivation chain of the main theorems.
9.1
Main Results and Their Dependency Grading
The core problem of this series in the direction of filtered geometric compactness is to
decide the vanishing of lim
←−
1 for N-indexed inverse systems of finitely generated abelian
groups and to identify the source of failure. All conclusions rest on a single tower-level
isomorphism: for each term AN ∼= FN ⊕TN (FN free, TN finite), the block upper-triangular
form and Hom(T, F) = 0 decouple the free-component equations from the torsion variables,
so lim
←−
1A ∼= lim
←−
1F and vanishing is carried entirely by the free component; unbounded
torsion order produces no lim
←−
1. The results are summarised below by dependency grading.
Theorem 9.1 (Result summary and dependency grading). proved (D0 subitems) / D1
(where marked) / D2 (where marked). The five main results of this series and their
dependency grades are as follows.
First, free–torsion separation: the tower-level isomorphism lim
←−
1A ∼= lim
←−
1F is D0;
the implication “torsion component termwise finite ⇒ML and lim
←−
1T = 0” is D0; the
failure implication of unbounded free indices is D0 when r = 1 or α is simultaneously
diagonalisable, and D1 when r ≥2 and non-diagonal.
Second, mixed-tower structure decomposition: the standard constituents, π-structure
preservation, “indices bounded ⇒lim
←−
1 = 0”, the d-adic quotients of diagonal towers and
their uncountability, and the transient splitting under uniform length bounds are all D0;
the reverse implication of the if-and-only-if criterion is D1, dropping to D0 when r = 1 or
simultaneous diagonalisation holds. The L4 level refers to the syntactic completeness of
the paradigm and is independent of the dependency grading.
Third, the computable criterion with integer coefficients for tame families: the fieldcoefficient conclusions, the computable procedure on finite chain complexes, and the
decidability negative boundary are D0; “indices bounded ⇒lim
←−
1 = 0” is D0; the reverse
implication is D0 for product-type and rank-one fibres, and D1 for general non-diagonal
o-minimal families.
Fourth, the first Betti bound of the sampling complex: t = 0 and the first scale are
D0; the bound b1 ≤1 at general scales t ≥2/n is D2; the rank-one failure channel is D0
(subject to the consistency constraint on the basis choice); the exact formulation of the
problem is D0.
Fifth, dichotomy and explicit realisation: the vanishing channel and the rank-one
failure channel are D0; the exhaustive direction “failure ⇒indices unbounded” is D0,
while the direction “indices unbounded ⇒failure” is D0 when r = 1 or simultaneously
diagonalisable and D1 when r ≥2 and non-diagonal; the infinite-length boundary is D0.
Preserved meaning: each subitem of the five results inherits its grade D0/D1/D2 item
by item, and D1 and D2 appear only at the explicitly marked reverse implications and
general-scale Betti bounds. / Easily misread as: each of the five theorems carries a single
grade; in fact the sufficiency direction and the reverse implication of one and the same
theorem often have different grades, and citations must name the subitem.
45

9.2
Implementation of Dependency Calibration and Inheritance
Rules
Calibration 1: dependencies are systematised. The two directions of the core criterion of
the whole paper, “lim
←−
1 vanishes ⇔free Smith indices bounded”, carry different grades. The
sufficiency direction (indices bounded ⇒vanishing) uses only the finiteness of subgroups
of bounded index in finitely generated free groups and is D0. The reverse implication
(vanishing ⇒indices bounded) is given by a self-sufficient construction from the rankone valuation and the Chinese remainder theorem when r = 1 or α is simultaneously
diagonalisable, hence D0; when r ≥2 and α is non-diagonal it must go through the “ML
⇔lim
←−
1 = 0” criterion theorem for inverse sequences of countable abelian groups (Gray
1966; Emmanouil), hence D1. The dependencies are concentrated in the grade table of the
dependency-grading chapter; downstream citations must state the subitem and branch
according to the inheritance rules and may not write merely “by Theorem (iv)”.
Calibration 2: downstream theorems are registered with strength according to the
inheritance rules. The if-and-only-if property of the computable criterion with integer
coefficients for tame families is D1 over general non-diagonal o-minimal families; the
exhaustiveness of the dichotomy and explicit realisation is D1 when r ≥2 and nondiagonal. Both places already state the grade and the downgrade condition explicitly
inside their statements and no longer appear under the wording “closed criterion”.
Calibration 3: the scope of self-sufficient coverage is demarcated explicitly. The
rank-one branch covers circle towers and sampling on the circle (when the basis choice is
consistent across levels and the transition can be written as multiplication by an integer
under the basis); the simultaneously-diagonalisable branch covers Moore×p type, producttype towers, and all mixed towers for which α is a diagonal matrix in a unified basis.
General r ≥2 non-diagonal o-minimal families lie outside self-sufficient coverage, and
their if-and-only-if property is a D1 conditional conclusion. The boundary of self-sufficient
coverage does not expand with machine-check readings.
Calibration 4: readings and strength are calibrated at the general-ledger level. Among
the machine-check (self-verification) readings R1–R9 of this paper, none independently
verifies the reverse implication for r ≥2 and non-diagonal. R4 and R8 support only
separation and the dichotomy, not the reverse implication; R1 and R2 are confined to the
torsion component; R3 is confined to rank-one explicit nonzero classes and the window
sample with d = 2, K = 12; R5 and R6 are confined to the counting convention and the
stabilisation timing; R7 and R9 are confined to the one-dimensional case of the sampling
complex, and the general-scale bound b1 ≤1 is supported by the D2 theorem. Readings
are uniformly F-v: evidence, not theorems.
Calibration 5: machine-check corrections are independent of dependency grading. E-1
(the first-draft correction of the strict step count of the image chain, and the rewrite of
the nonzero-class criterion as the three items layerwise congruence / integer nonzero /
pairwise compatibility), E-2 (the directed-edge filter in the first draft of R9 missed edges
crossing 0, replaced by positive generation followed by undirecting and deduplication),
and A-2 (external review counterexamples forced the addition of R9) are corrections at
the machine-check implementation level; they change no external criterion used in any
theorem’s proof chain and hence change no subitem’s dependency grade; the grade table
of the dependency-grading chapter is not altered by these corrections.
Preserved meaning: dependency grading and machine-check corrections are two dimensions that do not affect each other; the former varies with the proof chain, the latter
46

with the implementation. / Easily misread as: machine-check corrections would change
the dependency grades of theorems; corrections affect only readings, not the external
dependencies of the proof chain.
9.3
The Closed Form of the Main Inference
The closed form of the one main inference registered three times — “unbounded growth
with the level of the torsion of integer-coefficient homology destabilises the image chain
and makes lim
←−
1 nonzero” — is a split, not a verification in its original form.
The first half of the split is disproof: “unbounded torsion order ⇒failure” is false, and
its disproof is D0. The proof uses only the length criterion of the torsion component and
the sufficiency direction of bounded free indices, and depends on no external theorem.
The Moore projective tower AN = Z/pN realises torsion order pN unbounded while the
image chain is surjective-stable and lim
←−
1 = 0.
The second half of the split is reconstruction: what makes lim
←−
1 fail is unboundedness
of the Smith indices of the free component. The D0 direction of this half is “failure ⇒
indices unbounded”, using only the tower-level isomorphism and the sufficiency direction;
the D1 direction is “indices unbounded ⇒failure” when r ≥2 and non-diagonal. The
circle tower AN = Z, ρ = ×dM−N realises unbounded indices with lim
←−
1̸ = 0; the nonzero
class is given by the compatible residue sequence of 1/(d + 1); for d = 2 the machine
check of this paper (self-verification) yields 11/171/2731, the three criteria agree, and the
composite case is a constructive assertion not machine-checked.
The closure of the main inference must be stated at its true strength: the disproof
of the erroneous half (“unbounded torsion ⇒failure”) is D0, fully self-sufficient; in the
reconstruction “failure comes from unbounded free indices”, the direction “failure ⇒indices
unbounded” is D0, while the direction “indices unbounded ⇒failure” is D1 at general rank
in the non-diagonal case. The causal role of the “geometric torsion” in the original inference
has been replaced by the “divisibility pattern of the free indices”; this is a substantive
correction to the series ledger.
Preserved meaning: the closure of the main inference is graded by its two directions;
the disproof half is self-sufficient, and the reverse implication of the reconstruction half
retains the D1 mark. / Easily misread as: the main inference has been unconditionally
reconstructed as a single grade-free dichotomy; the D1 part of the reconstruction still
inherits the external theorem dependency.
9.4
Open Ledger and Restart Conditions (with dependency
prerequisites)
Open item 1 (whether the free indices are unbounded under a concrete sampling rule).
Dependency prerequisite: a D0 problem. This problem depends on no external criterion
theorem: given the sequence of integer transition matrices of the sampling family on the
first homology, compute the divisibility pattern of its Smith indices with the level and
the answer follows. If the indices are unbounded then lim
←−
1̸ = 0 follows by item (ii) of
the dichotomy and explicit realisation theorem; if bounded, lim
←−
1 = 0. This paper neither
constructs nor excludes. Restart condition: produce the matrix sequence and complete
the index computation.
Open item 2 (a structural-invariant characterisation of lim
←−
1 of mixed towers). Dependency prerequisite: unsolved under the D1 prerequisite. The if-and-only-if criterion
47

for vanishing is given by item (iv) of the mixed-tower structure decomposition theorem
(D1); for diagonalisable towers the d-adic quotient formula lim
←−
1 ∼= (Q Zdi)/Z r and the
uncountability are also given (D0); but no complete invariant is yet given for the general
non-diagonal case. This gap is independent of the D1 dependency: even accepting the
countable-tower theorem, the concrete structure of lim
←−
1 in the general non-diagonal case
remains uncharacterised. Restart condition: obtain a construction that absorbs the
level-varying Smith basis changes into a globally compatible family, or give a structural
decomposition theorem for lim
←−
1 of mixed towers.
Open item 3 (a criterion for general r ≥2 non-diagonal o-minimal families). Dependency prerequisite: a D1 conditional conclusion. The if-and-only-if criterion for this family
is D1 under the current proof chain; there are two restart paths: first, find a self-sufficient
proof not depending on the countable-tower theorem, downgrading this subitem to D0;
second, construct a counterexample showing that D1 cannot be removed, i.e., prove that
the if-and-only-if property of this family essentially requires an external theorem within
the current framework. Neither path has been pursued; this paper keeps the item open.
Open item 4 (a uniform effective bound for the Betti function bq(N) of a definable
family). Dependency prerequisite: a D0 problem. Restart condition: give a definable
function from the family complexity to the triangulation complexity together with its
uniform comparison in N, making the effective stabilisation index computable. This
problem points in the same direction as the corresponding problem in the tame paper.
Open item 5 (decidability of transition sequences produced by general computable
rules).
Dependency prerequisite: a D0 problem.
Restart condition: reduce the Π2
condition “indices constant from some term onward” to decidability within a restricted
rule class (such as finite support, periodic, monotone) and make the boundary of the rule
class explicit. This paper makes no such claim.
Preserved meaning: the five open items each state their dependency prerequisite, D0
and D1 problems are listed separately, and the restart conditions are explicit. / Easily
misread as: open items 2 and 3 cannot advance because of the D1 dependency; open
item 2 is independent of D1, and open item 3 has two restart paths, downgrade and
non-removability.
9.5
Boundary Statements
All conclusions are confined to N-indexed systems, finitely generated abelian groups, exact
integer arithmetic, and explicit integer transition matrices. The following boundaries must
be declared item by item.
First, no claim is made about the legitimacy or failure of any concrete geometric
family; no claim that tameness excludes integer-coefficient failure; no claim of general
decidability; and the infinite-length examples such as piZ are not admitted into the
dichotomy. The inclusion tower piZ exceeds the premise “torsion component termwise
finite” and is registered as a boundary, belonging to the same place as the discussion of
the same boundary in the free–torsion separation chapter.
Second, dependencies are written out rather than passed off as independent proofs.
The reverse implication of the computable criterion with integer coefficients for tame
families, the general-rank reverse implication of item (iv) of the mixed-tower structure
decomposition theorem, and the non-diagonal branch of item (iii) of the dichotomy and
explicit realisation theorem all depend on the “ML ⇔lim
←−
1 = 0” criterion theorem for
inverse sequences of countable abelian groups (Gray 1966; Emmanouil); the general-scale
48

bound b1 ≤1 of the sampling complex theorem depends on the Adamaszek–Adams
theorem. Both dependencies are written out, are not passed off as independent proofs,
and are not used beyond their respective premises.
Third, readings do not exceed the F-v grading. The nine readings are all evidence
rather than theorems; their source is registered as the machine check of this paper (selfverification), they are not passed off as external criteria, and numerical observations
are not written as theorem constants. Readings and theorems belong to F-v and F-i
respectively and are not mixed.
Fourth, structural grading and dependency grading are independent of each other.
The L4 level refers to the syntactic completeness of the paradigm, not to the reverse
implication of its if-and-only-if criterion being D0; the L3 level refers to the fundamentality
of the tool, not to all of its subitems being D0. When citing any subitem, both its level
and its dependency grade must be stated.
Preserved meaning: the scope and dependency structure of all conclusions are declared
together in the final chapter, and the two label systems D0/D1/D2 and F-i/F-v do not
substitute for each other. / Easily misread as: the final summary upgrades the D1
conclusions to unconditional ones; the summary only restates the grading and changes no
subitem’s grade.
Record of Falsification and Correction
Original conception: the criterion “lim
←−
1 vanishes ⇔the Smith indices of the free component
are bounded” is a self-sufficient if-and-only-if condition usable unconditionally throughout
the paper. →Falsification: the reverse implication of this criterion depends, in the
general-rank r ≥2 non-diagonal case, on the criterion theorem for towers of countable
abelian groups of Gray/Emmanouil; previously this dependency was scattered across
four places — Theorem 1 (iv), Theorem 2 (iv), Theorem 3 (i), Theorem 5 (iii) — yet
downstream citations still used the tone of a closed criterion, so the reader could see from
none of the four places which conclusions are conditional and which self-sufficient. →
Asset conversion: establish the chapter “Dependency Grading and Calibration of Criterion
Strength”, give the three-grade dependency table D0, D1, D2, register item by item and
state that D1 drops to D0 when r = 1 or simultaneous diagonalisation holds; accompany
it with the inheritance rules and the self-sufficient coverage statement; each chapter from
Theorem 1 to Theorem 5 explicitly inherits the dependency grade inside every relevant
statement, and the shorthand “by Theorem (iv)” no longer appears.
Original conception: the two self-sufficient routes, rank one and simultaneous diagonalisation, together cover all towers from actual geometric sources. →Falsification: for
o-minimal definable families after triangulation, the transition matrices are determined by
the integer-coefficient representation of the simplicial approximation, and the triangulation
procedure does not guarantee the existence of a cross-level unified basis simultaneously
diagonalising α, so such families fall outside the two self-sufficient routes; were the coverage
written as total, the “computable criterion with integer coefficients” of Theorem 3 would
be misread as an unconditional conclusion on the most general tame families. →Asset
conversion: give the self-sufficient coverage statement in the dependency-grading chapter,
stating explicitly that the rank-one branch covers circle towers and sampling on the circle
with basis choice consistent across levels, that the simultaneously-diagonalisable branch
covers Moore×p type and product-type towers, that general r ≥2 non-diagonal o-minimal
families lie outside the coverage, and that Theorem 3 is a D1 conditional conclusion in
49

that case; the chapter of Theorem 3 synchronously rewrites the unconditional reading as
a conditionalised formulation and restates the same boundary in the paragraph on its
relation to the tame paper.
Original conception: machine-check readings such as R4 and R8 can provide empirical
corroboration for the reverse implication. →Falsification: route B of R4 cites free–
torsion separation (iii) in judging the torsion component, which is citation rather than
independent computation, so its corroboration range is limited to separation; R8 is a
logical-combination reading, not an independent dual-path verification, so its corroboration
range is limited to the dichotomy; neither verifies the reverse implication in the r ≥2
non-diagonal case. Upgrading corroboration to evidence amounts to taking measurement
as theorem. →Asset conversion: establish the section “reading–strength calibration” in
the dependency-grading chapter, registering item by item the corroborated subitems and
the non-corroborated ranges of R1–R9, stating explicitly that none of the nine readings
independently verifies that reverse implication; R4 and R8 are labelled “corroborates
separation and the dichotomy, does not corroborate the reverse implication”; all readings
are uniformly labelled [measured], with the note that they are evidence rather than
theorems and with source registered as the machine check of this paper (self-verification).
Original conception: the “exhaustiveness” of item (iii) of Theorem 5 and the “if-andonly-if criterion” of item (iv) of Theorem 2 need not carry dependency grades in their
titles. →Falsification: both conclusions inherit the D1 dependency when r ≥2 and
non-diagonal; ungraded titles would let the L4 level be misread as self-sufficiency of the
conclusion, whereas level and dependency grade are two independent dimensions that do
not substitute for each other. →Asset conversion: in the mixed-tower chapter, retitle
item (iv) as “if-and-only-if criterion, D1; D0 when r = 1 or simultaneously diagonalisable”,
and add in the level-explanation paragraph that the L4 level does not mean the reverse
implication is D0; in the dichotomy chapter, retitle item (iii) as “exhaustiveness, D0 part
+ D1 part”, writing the grades of the two directions explicitly inside the sentence; in the
final chapter, summarise the relation between each machine-check correction and the
dependency grading, declaring that corrections change no subitem’s dependency grade.
Original conception: the nine readings of the machine-check ledger can support, without
calibration, all subitems of the five theorems. →Falsification: there is no correspondence
matrix between readings and theorem subitems, so which readings support which subitem
and which subitems enjoy no reading support at all cannot be checked; without this
matrix, “there are nine readings” would be mistaken for “every subitem of every theorem
has evidence”. →Asset conversion: the machine-check ledger chapter stays read-only
and no existing reading is rewritten; in the evidence index of the dependency-grading
chapter, supplement a “readings × theorem subitems” correspondence table, registering
item by item the corroborated ranges and the non-corroborated ranges, and registering
the subitems with no reading support (the r ≥2 non-diagonal reverse implication is
one such); when readings conflict with the ledger, the ledger prevails under the ledger
read-only clause, and the conflict itself is registered here rather than silently eliminated.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
50

References
[1] Weibel, Charles A. An Introduction to Homological Algebra. Cambridge Studies in
Advanced Mathematics 38. Cambridge: Cambridge University Press, 1994.
[2] Milnor, John. “On Axiomatic Homology Theory.” Pacific Journal of Mathematics 12,
no. 1 (1962): 337–341.
[3] Roos, Jan-Erik. “Sur les foncteurs dérivés de lim. Applications.” Comptes Rendus de
l’Académie des Sciences, Paris 252 (1961): 3702–3704.
[4] Roos, Jan-Erik. “Derived Functors of Inverse Limits Revisited.” Journal of the London
Mathematical Society 73, no. 1 (2006): 65–83.
[5] Gray, Brayton. “Spaces of the Same n-Type, for All n.” Topology 5, no. 3 (1966):
241–243.
[6] Emmanouil, Ioannis. “Mittag-Leffler Condition and the Vanishing of lim1.” Journal
of Pure and Applied Algebra 219, no. 9 (2015): 4079–4092.
[7] Adamaszek, Michał, and Henry Adams. “The Vietoris–Rips Complexes of a Circle.”
Pacific Journal of Mathematics 290, no. 1 (2017): 1–40.
[8] Hardt, Robert M. “Semi-Algebraic Local-Triviality in Semi-Algebraic Mappings.”
American Journal of Mathematics 102, no. 2 (1980): 291–302.
[9] van den Dries, Lou. Tame Topology and O-Minimal Structures. London Mathematical
Society Lecture Note Series 248. Cambridge: Cambridge University Press, 1998.
[10] Atiyah, Michael F., and Ian G. Macdonald. Introduction to Commutative Algebra.
Reading, MA: Addison–Wesley, 1969.
[11] Edelsbrunner, Herbert, and John L. Harer. Computational Topology: An Introduction.
Providence, RI: American Mathematical Society, 2010.
[12] Grothendieck, Alexander. “Sur quelques points d’algèbre homologique.” Tohoku
Mathematical Journal 9, no. 2 (1957): 119–221.
[13] Mac Lane, Saunders. Homology. Classics in Mathematics. Berlin: Springer, 1995.
[14] Spanier, Edwin H. Algebraic Topology. New York: McGraw-Hill, 1966.
[15] Hatcher, Allen. Algebraic Topology. Cambridge: Cambridge University Press, 2002.
[16] Weibel, Charles A. An Introduction to Homological Algebra. Cambridge Studies in
Advanced Mathematics 38. Cambridge: Cambridge University Press, 1994.
[17] Jensen, Christian U. Les foncteurs dérivés de la limite projective et leurs applications
en théorie des modules. Lecture Notes in Mathematics 254. Berlin: Springer, 1972.
[18] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality A: An Arithmetic Energy Fractal Uncertainty Principle on the Hopf Fibration”, Zenodo, 2026.
https://doi.org/10.5281/zenodo.24096635.
51

[19] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality B: Arithmetic
Spectral Gap Correspondence on Compact Lie Group Principal Bundles—Conditional
Channel, Discrimination Threshold, and Boundary Declarations”, Zenodo, 2026.
https://doi.org/10.5281/zenodo.24074124.
[20] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality C: Viscous
Spectrum and Viscous Dimension—Scaled Definitions, Discrimination Thresholds, and
Conditional Inequality Chains”, Zenodo, 2026. https://doi.org/10.5281/zenodo.
24094944.
[21] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality D: Encoding
of Adaptive Mesh Refinement Direction Sets, Viscous Control, and Skeleton Energy”,
Zenodo, 2026. https://doi.org/10.5281/zenodo.24096188.
[22] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality E: CrossCategorical Interfaces in the Kakeya Context”, Zenodo, 2026. https://doi.org/10.
5281/zenodo.24099285.
[23] Changzheng Zhou and Ziqing Zhou, “Filtered Geometric Compactness A: Finite
Length Forces the Vanishing of the lim1 of Mittag–Leffler—Exact Characterisation of
the Depth–Quotient Structure”, Zenodo, 2026. https://doi.org/10.5281/zenodo.
24615681.
[24] Changzheng Zhou and Ziqing Zhou, “Filtered Geometric Compactness B: Failure
of the Vanishing of the Derived Limit lim1 over Integer Coefficients—Circle Towers,
Degree Arithmetic and the Exact Window”, Zenodo, 2026. https://doi.org/10.
5281/zenodo.24615761.
[25] Changzheng Zhou and Ziqing Zhou, “Filtered Geometric Compactness C: Tame Geometry, Homological Finite Generation and the Dichotomy for lim1—Exact Boundaries
under Field and Integer Coefficients”, Zenodo, 2026. https://doi.org/10.5281/
zenodo.24615907.
Appendix A. Machine-Check Engine and Complete
Ledger
9.6
Engine and Operating Convention
The engine is chain_engine.py, with the seed fixed at 20261126 and no reruns under
randomisation; the output ledger is chain_ledger.json; the arithmetic types are integers and
Fraction rationals, with no floating-point participation in the evidence; the prerequisites
are N-indexed inverse systems, finitely generated Abelian groups, and exact integer
arithmetic; the evidence grading is that all readings are F-v and the theorem bodies are
F-i, and readings must not be written as theorems. The convention above is the sole
operating configuration of the ledger, and is not revised after the text is finalised. [proved
(registration of conventions)]
52

Preserved meaning: the ledger is produced under the fixed seed and exact arithmetic,
hence is reproducible. / Easily misread as: seed randomisation does not affect the readings;
the fixed seed is the precondition for the reproducibility of the ledger, not evidence of
robustness.
9.7
Dual-Path Structure and Independence Gaps
Path A is the object-level implementation: it enumerates sets of subgroup indices, traces
the image chain element by element, uses exact Fraction elimination to compute the ranks
of integer boundary matrices, and compares lattice chains by integer determinants. Path
B is the formula-level implementation: it uses length and Ωcounts, index-doubling counts,
Smith invariants and divisibility chains, independent recomputation of residual columns
via modular inverses, and graph-theoretic formulas. Apart from the inputs, the two paths
share no decision logic.
The independence gaps must be declared item by item, and must not be replaced
wholesale by “the two paths agree”. For R1, both paths depend on the object-level
fact that “the mod-p projection is surjective”; this is cross-validation of two isomorphic
implementations of the same object, and does not masquerade as two independent chains
of evidence. For R4, Path B’s determination of the torsion component cites the free–
torsion decomposition (iii); this is a citation rather than an independent computation,
so R4 corroborates the decomposition only, not the reverse implication. R8 is a logicalcombination reading, not an independent dual-path verification, and corroborates only the
dichotomy. For R3, Path B’s recomputation of the residual columns and Path A’s window
counting of the index chain differ at the object level; agreement of the two paths locks
only the residual-column and window readings, not the whole-chain assertion. For R9, the
two paths use elimination on the incidence matrix and graph counting respectively, and
the agreement covers only the listed samples. The independence of each remaining group
is registered group by group in the remark column of the master table in 9.9.1. [proved
(registration of independence)]
Preserved meaning: dual-path agreement holds only within the ranges registered for
each group, and the independence gaps are marked group by group. / Easily misread as:
the nine groups of readings constitute nine independent chains of evidence; R1, R4, and
R8 each have independence gaps and must not be merged into a single count.
9.8
Ledger Fields and the “Reading × Theorem Subitem”
Correspondence Matrix
The ledger fields are reading_id, object, range, path_A, path_B, agreement, key_values,
supports, evidence, and independence_note. The supports field must be filled by subitem
rather than by whole theorem, and must simultaneously register the “non-corroborated
scope”. The correspondence matrix is as follows. [measured (numerical observation:
evidence, not theorem)]
R1: corroborates the vanishing channel of the free–torsion decomposition (iii) and
of the dichotomy (i); does not corroborate the reverse implication of the free–torsion
decomposition (iv). Source: machine check of the present paper (self-verified).
R2: corroborates the length budget for finite torsion, corresponding to the boundary
side of the free–torsion decomposition (iii); does not corroborate the index criterion for
the free component. Source: machine check of the present paper (self-verified).
53

R3: corroborates the circle-tower residual columns 11/171/2731 and the layerwise
congruences, corresponding to the explicit nonzero classes of the dichotomy (ii); does not
corroborate the whole-chain assertion “strictly descends infinitely often” (that assertion is
given by the rank-one construction proof), nor the residual columns when d is composite.
Source: machine check of the present paper (self-verified).
R4: corroborates the core numerical morphology of the free–torsion decomposition and
the mixed-tower decomposition; Path B cites (iii), so it corroborates only the decomposition,
not the reverse implication in the non-diagonal case r ≥2. Source: machine check of the
present paper (self-verified).
R5: corroborates the split between the two counting conventions (the Smith-invariant
convention and the length convention are not interchangeable); does not corroborate the
sufficiency-and-necessity of either criterion. Source: machine check of the present paper
(self-verified).
R6: corroborates that the stabilisation time is not controlled by the dimension,
delimiting the boundary of the computable criterion “determines only whether stabilisation
holds”; does not corroborate index boundedness itself. Source: machine check of the
present paper (self-verified).
R7: corroborates the samples for the first-order scale b1 = 1 and the wide threshold
b1 = 0 of circle sampling; does not corroborate the general scale b1 ≤1 (that conclusion is
supported by the Adamaszek–Adams theorem and is D2). Source: machine check of the
present paper (self-verified).
R8: corroborates the juxtaposition of the two samples in the dichotomy master ledger;
does not corroborate any reverse implication. Source: machine check of the present paper
(self-verified).
R9: corroborates the counterexample to ker ∂1 > 1 when k ≥2, delimiting the scope
of applicability of the subgraph argument; does not masquerade as evidence for the
Adamaszek–Adams theorem, and does not corroborate the general scale b1 ≤1. Source:
machine check of the present paper (self-verified).
Among the nine groups of readings, none independently verifies the reverse implication
in the non-diagonal case r ≥2; this subitem is registered in the matrix as “no reading
support”. When a reading conflicts with the ledger, the read-only clause of the ledger
applies and the ledger prevails; the conflict is registered here and is not silently eliminated.
Preserved meaning: the corroborated scope and the non-corroborated scope of each
group of readings are registered item by item, and subitems without reading support are
explicitly marked. / Easily misread as: the nine groups of readings cover all subitems
of the five theorems; the matrix explicitly registers the subitems that have no reading
support.
9.9
Discipline Statement
This appendix is the sole reproducible carrier of R1–R9; the ledger is F-v corroboration,
not theorem evidence. The sources of the machine-checked numerical values are uniformly
registered as the machine check of the present paper (self-verified); they do not masquerade as external determinations, and numerical observations are not written as theorem
constants. After finalisation, no entry has been revised.
54

Appendix B. Calibration Cards for the Nine Readings
R1–R9 and the Dual-Path Comparison
9.10
Master table
R1: AN = Z/3N, projection modulo 3N, N = 0, . . . , 13; path A records the set of subgroup
indices containing the image of the element 1, path B uses the index [AN : im ρ] = 1 for
constant-multiplier counting; 14/14 agree; strictly decreasing sequence is identically zero;
supports dichotomy (i) sample; F-v; both paths share the surjectivity fact.
R2: AN = Z/3N, ρ = ×3M−N, N = 1, . . . , 12; path A tracks the image 3M−NZ/3N of
length N −(M −N), path B uses ℓ(Z/3N) = Ω(3N) = N and SN = 0; 12/12 agree; at
N = 1/3/6/10 the strict steps are 1/3/6/10; supports the free–torsion separation (iii)
boundary side; F-v.
R3: d = 2, finite window K = 12; path A uses the index chain [Z : 2tZ] = 2t to count
strict decreases within the window, path B recomputes the residue column of 1/(d + 1)
in Zd via modular inversion; agree; 12 window steps, at k = 4/8/12 giving 11, 171, 2731;
supports dichotomy (ii) and mixed tower (v); F-v; the window reading is not the full-chain
count.
R4: AN = Z/3N ⊕Z, ρ = (×2, projection), N = 0, . . . , 11; path A tracks the full group
element by element, path B uses the 1/3 three-layer residue column as the criterion for a
free nonzero class and uses “finite ⇒ML” for the torsion component; agree; free strict
step 11, torsion image stabilises, lim 1 is contributed by the free part alone; supports the
core numerics of the free–torsion separation and the mixed tower; F-v; E-1 was corrected.
R5: lattice chain I2 ⊃diag(2, 2) ⊃diag(4, 8); path A compares integer determinants to
obtain strict step 2, path B gives the upper bound ⌊log2 32⌋= 5, and separately computes
Ω(3k) = k; agree; 2 ≤5, Ωand the index logarithm split; supports the Smith-invariant
convention; F-v; interchanging Ωand the index is forbidden.
R6: constant fibre F 2, the unique non-identity step kills the second coordinate, g(0) =
0, . . . , 20; path A tracks image dimension step by step, M0(0) = g(0) + 1, path B uses
the same formula; 21/21 agree; M0(0) runs through 1, . . . , 21, dimension constantly 2;
supports the boundary of the computable criterion; F-v; no uniform stabilisation bound
exists.
R7: equally spaced points n = 6/8/10/12 on the circle, VR complex; path A computes
ranks by Fraction elimination on integer ∂1, ∂2, path B uses the connected 1-skeleton
E −V + 1 = 1; 8/8 agree; at tight threshold t = 1/n one gets b1 = 1, at wide threshold
0.45 one gets 0; supports sampling complex (i); F-v; the path B formula holds only at the
first scale.
R8: sample A (312 unbounded, ML, lim 1 = 0) and sample B (212 unbounded, ML fails,
lim 1̸ = 0); all assertions hold simultaneously; dichotomy master ledger; F-v; logicalcombination reading, not an independent dual path.
R9 (A-2): circulant graph Ck
n, each vertex connected to ±1, . . . , ±k, k = ⌊nt⌋; path
A computes the dimension of ker ∂1 by Fraction elimination on the integer incidence
matrix, path B uses the graph-theoretic formula E −V + 1 = n(k −1) + 1; 4/4 agree;
at n = 7, k = 2 one gets 8, at n = 8, k = 2 one gets 9, at n = 9, k = 3 one gets 19, at
n = 10, k = 4 one gets 31; supports the applicability boundary of path B in R7; F-v;
added under pressure from review evidence.
55

9.11
Three convention splits that must be pinned down
First, the split between the Ωbudget and the index-logarithm budget. In R5, Ω(3k) = k
counts prime-factor multiplicity, while ⌊log2 I⌋counts the number of doublings; R5 yields
2 ≤5. The two conventions count different objects; adding them or substituting one for
the other is forbidden.
Second, the split between window readings and full-chain decrease counts. In R3 the
image chain of the circle tower decreases strictly infinitely many times; 12 is only the
finite-window reading at K = 12, and must not be written as the full-chain count; the
full-chain assertion is given by the proof of the rank-one construction.
Third, the split between the first-scale subgraph argument and general scales. In
R7/R9, when k = 1, ker ∂1 = 1 and the 1-skeleton is exactly an n-cycle; when k ≥2,
ker ∂1 = n(k −1) + 1 > 1, and “the 1-skeleton is an n-cycle subgraph” is false. At general
scales, b1 ≤1 is supported by the Adamaszek–Adams theorem (D2) and is not derived
from the subgraph argument. [Measured (numerical observation; evidence, not a theorem)]
Meaning preserved: the three convention splits register separately readings that are
easily conflated. / Easily misread as: the three readings can reinforce one another into a
single unified budget; they count different objects and cannot be merged.
9.12
Cost decomposition of Smith-invariant computation and
consequences of cross-layer basis alignment
The cost of invariant computation must be estimated in three separate parts and must not
be merged into a single order of magnitude. First, the Smith form of a single-level boundary
matrix ∂q (of size mq−1 × mq) costs on the order of O(m3
q) integer operations. Second,
the Smith form of the free-component transition matrix α(N, M) (of size bq(N) × bq(M))
costs on the order of O
 bq(N)2 · bq(M)

; its size depends on the ranks at two levels and is
not a function of the rank of a single-level chain group. Third, the integer-operation cost
of the invariant product Q di and of comparing invariants across adjacent levels is counted
separately, with magnitude depending on the bit length of the invariants themselves. The
total cost is the sum of the three parts; no claim is made about any smaller complexity.
[Proved (algorithmic correctness) / Programmatic (the costs are asymptotic upper bounds,
not measured constants)]
The consequences of per-level Smith bases not aligning across layers must be stated
explicitly. In the rank-one and simultaneously diagonalisable cases, the self-contained
construction requires no cross-layer alignment: the rank-one transition is multiplication
by an integer, and the diagonal transition is coordinatewise independent in a unified
basis; in these two cases the discrepancy between per-level Smith bases does not affect the
conclusion that lim 1 is nonzero. In the general r ≥2 non-diagonal case, the cross-layer
discrepancy of per-level Smith bases cannot be absorbed, and the reverse implication
in this case must pass through the decidability theorem for towers of countable abelian
groups (D1); this paper does not claim that such alignment holds automatically. When
basis choices are inconsistent across layers, the concrete numerics of an explicit nonzero
class must be recomputed, while the criterion itself is unaffected.
Meaning preserved: the cost is estimated in three independent layers; basis alignment is
no obstacle in the rank-one and diagonal cases, and is a component of the D1 dependency
in the general non-diagonal rank case. / Easily misread as: the total cost can be written
uniformly as the cube of the chain-group rank, or basis alignment can always be completed
56

automatically.
Appendix C. Supplementary Computations and
Construction Details for the Proofs
C.1 Direct Verification Expansion for Free–Torsion Separation (ii)
Sufficiency: Assume dF is surjective. Take arbitrary cN = (cF
N, cT
N). First choose x such that
xN−α(N, N+1)(xN+1) = cF
N. Then solve yN−δ(N, N+1)(yN+1) = cT
N+γ(N, N+1)(xN+1).
The right-hand side lies in Q TN. Since T• has finite length termwise, dT is surjective
and a solution exists. Set aN = (xN, yN); then da = c. Necessity: Assume d is surjective.
Take the target (cF, 0) and solve a = (x, y). By the component form of the Milnor map,
the free-component equation contains no y, so dFx = cF and dF is surjective. Both
verifications are consistent with the long exact sequence. The map γ only affects the
connecting homomorphism on the lim layer and is cut off at the lim1 layer by lim1 T = 0.
[Proved]
Preserved reading: Both directions of the isomorphism admit direct verification, and
countability is used only in the translation of surjectivity of dF and boundedness of indices.
/ Common misreading: The direct verification gives an elementary proof of the reverse
implication; the reverse implication remains D1 for general non-diagonal rank.
C.2 Two Self-Contained Constructions for Mixed Tower (iv)
Rank-one branch: α(N, M) is multiplied by m(N, M) = Q
i<N di. Unbounded indices
mean infinitely many growth steps satisfy |di| ≥2. For unbounded valuations at a single
prime, assemble compatible families via p-adic truncation and the Chinese remainder
theorem. For bounded valuation at each prime but infinitely many participating primes,
perform diagonalisation over an enumeration of integers: at each step choose sN ∈
{0, . . . , |dN| −1} such that sN̸ ≡k (mod |dN|). The condition |dN| ≥2 guarantees such
a choice exists. Both branches produce compatible families outside im dF, so lim1 F•̸ = 0.
Simultaneously diagonalizable branch:
Fix a uniform basis so that α(N, M) =
diag
 a1(N, M), . . . , ar(N, M)

. The functor lim1 commutes with finite direct sums, hence
lim1 F• ∼= L
j lim1(Z, aj(•)). By the rank-one branch, a component is nonzero if its coordinate indices are unbounded, and vanishes under the sufficiency direction if all indices
are bounded.
Boundary statement: The two constructions above are self-contained and cover the
rank-one and simultaneously diagonalizable cases, graded D0. The reverse implication for
the general non-diagonal case with r ≥2 relies on the external theorem in Appendix D,
graded D1, and is not proved supplementarily in this appendix. [Proved (D0 branches)
/ D1 (non-diagonal)]
Preserved reading: The two self-contained constructions cover rank-one and diagonal
cases; the non-diagonal case retains the D1 marker. / Common misreading: The two
constructions together cover all cases; the general non-diagonal rank case is not covered.
57

C.3 d-adic Calculations for Diagonal Towers and Cardinality
Arguments for Composite d
For diagonal towers, lim1 commutes with finite products, reducing to the rank-1 short
exact sequence
0 →{dNZ} →{Z} →{Z/dN} →0.
Termwise computation: lim{dNZ} = T
N dNZ = 0 and lim1{dNZ} = Zd/Z; lim{Z} = Z
and lim1{Z} = 0; {Z/dN} is termwise finite so lim1{Z/dN} = 0. The long exact sequence
yields lim1{dNZ} ∼= Zd/Z.
The noncountability argument has two steps and uses only the additive group structure.
First, Zd is uncountable: regard Zd as the additive group of the d-adic completion of the
countable discrete group Z. Its elements are in bijection with d-adic expansions P akdk
with ak ∈{0, . . . , d −1}, so |Zd| = dℵ0, which is uncountable. Correction: When d has
squared prime factors, the additive-group isomorphism reads
Zd ∼=
Y
p|d
Zpap,
where d =
Y
p
pap.
The simpler form Zd ∼= Q
p|d Zp holds only when d is square-free. The present argument
requires only that each Zpa is uncountable and that the direct product of finitely many
uncountable additive groups remains uncountable. Therefore the noncountability conclusion for composite d is unaffected by this local defect in the isomorphism statement. Ring
isomorphisms are not discussed; all arguments stop at additive-group cardinality. [See
ledger entry 8.5.1]
Second, the quotient is uncountable: Zd is uncountable and Z is countable, so the
quotient is uncountable.
The residual sequence ak = (d + 1)−1 (mod dk) is compatible across levels, satisfies
(d + 1)ak ≡1 (mod dk), and cannot be realised by an integer, since (d + 1)m = 1 has no
integer solution. For composite d, the compatible residual sequence for 1/(d + 1) inside
Zd satisfies the same congruence levelwise and still cannot be realised by an integer, so it
furnishes a nonzero class. This is a constructive claim and has not been machine-checked.
R3 is machine-checked only for d = 2. [Proved (noncountability and nonzero-class
construction) / Measured (R3 numerical)]
Preserved reading: Noncountability for composite d follows from the additive product
structure, and nonzero classes are given by the same residual sequence. / Common
misreading: Composite d carries additional conclusions at the ring-structure level; the
present text uses only additive group structure, and composite cases are not machinechecked.
C.4 Levelwise Validation of the Explicit Nonzero Class for
Dichotomy (ii) (d = 2)
For k = 4, a4 = 11. Check: 3 · 11 = 33 ≡1 (mod 16), consistent with the truncation
at k = 8. For k = 8, a8 = 171. Check: 3 · 171 = 513 ≡1 (mod 256), consistent
with the truncation at k = 12. For k = 12, a12 = 2731. Check: 3 · 2731 = 8193 ≡1
(mod 4096), and as an integer 3ak −1̸ = 0. All three criteria — distinct residuals across
three levels, levelwise congruence, and nonvanishing as an integer — are satisfied. This
set of validations is [Measured]: it is evidence, not a theorem, and only locks the sample
for d = 2. [Measured (numerical observation, evidence not theorem)]
58

Preserved reading: The three criteria for the d = 2 residual sequence pass machine
checks. / Common misreading: This validation proves the residual sequence is nonzero for
general d; general d and composite cases are constructive claims without machine checks.
Appendix D. Inventory of External Dependencies and
the Citation Boundary
9.13
Inventory of External Dependencies
D1 dependency: the criterion “ML ⇔lim1 = 0” for inverse sequences of countable
Abelian groups, due to Gray 1966 and to Emmanouil’s structural paper on lim1 (the latter
states this equivalence explicitly in its introduction and points to earlier literature). This
dependency is removable only in the following situations: the free rank satisfies r ≥2 and
the α cannot be simultaneously diagonalised. When r = 1 or the α can be simultaneously
diagonalised, the same conclusion has a self-contained construction, and the grade drops
to D0. Every downstream statement citing this subitem must state explicitly, within the
statement itself, the grade and the downgrade conditions; it must not merely write “by
theorem (iv) of ...”.
D2 dependency: the theorem of Adamaszek–Adams on the homotopy type of
Vietoris–Rips complexes of finite point sets on the circle. This dependency is used only
for b1 ≤1 of the sampling complex (i) at the general scale t ≥2/n; the first-order scale
and t = 0 are D0. D2 must not be extrapolated to sampling families of higher dimension
or with non-constant fibres.
D0 self-contained and elementary: the Milnor exact sequence, Hom(T, F) = 0,
the finiteness of subgroups of finite index in finitely generated free groups, the stabilisation
of termwise finite-length descending chains, the elementary properties of Smith normal
form, and additivity of length. [proved (dependency registration)]
Meaning preserved: the applicability boundaries and downgrade conditions of D1 and
D2 are registered item by item. / Easily misread as: the conclusion of D1 is unavailable;
it holds under the premise that this external theorem is accepted, but it cannot pose as a
self-contained fact.
9.14
The General Scale of the Sampling Complexes and the
Trivial Treatment at t = 0
For Theorem 7.2 (i), the bound b1 ≤1 is trivial at t = 0: Kn(0) consists of n isolated
points, so b1 = 0, and this case is D0. Below we assume t > 0. At the first-order scale
1/n ≤t < 2/n, the equality b1 = 1 is read off directly from the n-cycle skeleton and
is D0. At the general scale t ≥2/n, the bound b1 ≤1 is supported by the theorem of
Adamaszek–Adams and is D2; the first sentence of the proof must state: “for t > 0 we cite
the theorem of Adamaszek–Adams, while t = 0 is treated separately as trivial”. [proved
(at t = 0 and at the first-order scale) / D2 (general scale)]
Meaning preserved: t = 0 and the first-order scale are self-contained; the general scale
is D2. / Easily misread as: t = 0 also requires citing the theorem of Adamaszek–Adams;
t = 0 is trivial and is treated separately.
59

9.15
The Scope of Applicability of Transfers Induced by
Inclusion Maps
The rank-one self-contained construction requires the transfer to be multiplication by an
integer m (N, M). For the homology transfer induced by an inclusion map, when b1 = 1,
if a generator is chosen at each level so that the transfer matrix is integral, then that
matrix is 1 × 1, i.e. multiplication by some integer, and the construction applies; if the
basis choices are not consistent across levels, the transfer matrix is still a 1 × 1 integral
matrix, but its representation as “multiplication by an integer” changes with the basis,
and aligning the Smith bases level by level removes this discrepancy. This paper does
not claim that such alignment holds automatically; this is the applicability boundary of
the theorem: it does not affect the validity of b1 ≤1 or of the index criterion, but only
the concrete numerical value of the explicit nonzero class. Whether the transfer induced
by an inclusion map realises unbounded indices depends on the sampling geometry; this
paper neither constructs nor excludes it. [proved (applicability boundary)]
Meaning preserved: the rank-one construction applies to sampling towers whose basis
choices allow the transfer to be written as multiplication by an integer; when the bases
are inconsistent, the explicit nonzero class must be recomputed. / Easily misread as: the
rank-one construction applies unconditionally to arbitrary basis choices; inconsistency of
bases is an applicability boundary, and the alignment requires separate argumentation.
Appendix E. Corrections, Review and Ledger-Status
Record
E-1, E-2, and A-2 are all corrections at the machine-check implementation level. E-1
records that the first draft of R4 wrote the number of strict steps of the image chain for
K points as K (the correct value being K −1); after re-running, it was locked at 11. The
nonzero-class criterion, originally written as a self-comparison that is identically false,
was changed to a three-term criterion: distinct residues across three layers, congruence
layer by layer, and integer nonzero. E-2 records that the first draft of R9 filtered directed
edges using a < b, thereby omitting edges crossing 0; the fix is to generate in the positive
direction, then undirect and deduplicate, with re-locking after 4/4 agreement. A-2 records
that an external review counterexample forced the addition of R9. All three were completed
before the first lock of the numbers or during the review stage; existing readings were not
retroactively altered, and nothing was silently deleted.
The three corrections are independent of the dependency grading: they change only
readings and implementation, and do not alter any external determination used in the
proof chains of any theorem, hence they do not change the D0/D1/D2 grade of any subitem; the dependency-grading table is not affected by these corrections. The provenance
registration of E-1, E-2, and A-2 is machine check of the present paper (self-certification),
and does not pose as an external determination.[proved]
Preserved meaning: a correction affects only readings and implementation, and does
not alter dependency grades./Easily misread as: a correction would change theorem
strength along with it; a correction would be relevant to the proof chain.
60

Appendix F. Register of Residual Questions and Restart
Conditions
Residual Question 1 (whether free indices are unbounded under the specified sampling
rule). Dependency premise: Problem D0. Restart condition: provide a sequence of
integer transition matrices on the first homology for the sampled family, and compute the
divisibility pattern of its Smith invariant with respect to tower depth; if the invariant is
unbounded, then lim
←−
1̸ = 0 follows via dichotomy (ii), and if bounded, then lim
←−
1 = 0. The
present paper neither constructs nor rules out either case.
Residual Question 2 (invariant characterisation of the structure of lim
←−
1 for mixed
towers). Dependency premise: unresolved even under the premise D1. The vanishing
criterion is already given by mixed tower (iv) (D1), and the d-adic quotient together with
uncountability for diagonal towers is also established (D0); complete invariants for the
general non-diagonal case remain absent. This gap is independent of D1: the concrete
structure remains uncharacterised even if the countable tower theorem is admitted. Restart
condition: obtain a construction that absorbs layerwise variable Smith basis changes into a
globally compatible family, or prove a structure decomposition theorem for lim
←−
1 of mixed
towers.
Residual Question 3 (criteria for general non-diagonal o-minimal families with r ≥2).
Dependency premise: conditional conclusion under D1. The triangulation procedure
itself does not guarantee the existence of a uniform cross-layer basis that simultaneously
diagonalises α, so this necessary and sufficient criterion is of type D1 for general tame
families; it reduces to D0 only when triangulation may be chosen to diagonalise α
simultaneously (product-type or rank-one fibres). Two paths form the restart condition:
find a self-contained proof independent of the countable tower theorem to downgrade this
subcase to D0; or construct a counterexample showing that D1 cannot be eliminated.
Residual Question 4 (uniform effective bounds for Betti functions of definable families).
Dependency premise: Problem D0. Restart condition: give a definable function from
family complexity to triangulation complexity together with its uniform comparison with
respect to N, such that the effective stabilisation index becomes computable.
Residual Question 5 (decidability of transition sequences generated by general computable rules). Dependency premise: Problem D0. Restart condition: reduce the Π2
condition “indices are constant from some term onward” to a decidable property within a
restricted rule class (e.g., finite support, periodic, monotone), and sharply delineate the
boundary of the rule class. No such claim is advanced in this paper.
Programmatic note (residual registration)
Meaning of preservation: each of the
five residual items is marked with its dependency premise and restart condition, with D0
and D1 problems listed separately. A common misreading: Residual Question 2 cannot
be advanced because of its D1 dependency; it is independent of D1, and D1 affects only
Residual Question 3.
61

Appendix G. Symbol Table, Stratification and
Calibration Cross-Reference
G.1 Symbol Table
AN, ρ(N, M), lim
←−, lim
←−
1, d are defined in 3; SN = T
M≥N im ρ(N, M) denotes the stable
kernel; s(N) is the number of strict descents of the image chain; ℓ(M) denotes length;
Ω(|G|) counts the multiplicities of prime factors; bq(N) is the free rank; TN is the torsion
summand; IN(M) = [Zbq(N) : im α(N, M)] is the Smith index; Zd is the d-adic completion
(used only as an additive group); dN = ℓ(SN).
Dependency grading symbols: D0 stands for self-contained elementary statements; D1
relies on the decidability theorem for countable Abelian towers and reduces to D0 when
r = 1 or α is simultaneously diagonalizable; D2 relies on the Adamaszek–Adams theorem.
Layer symbols: L3 denotes low-level tools, L4 denotes full normal-form syntax. Layers
and dependency grades are independent and cannot substitute for one another.
G.2 Length Calibration versus Index Calibration
The free summand uses only Smith index calibration, and the torsion summand uses only
length calibration. The two are linked via free–torsion decomposition and must not be
summed or interchanged. R5 gives the splitting 2 ≤5 and Ω(3k) = k, meaning the two
calibrations count distinct objects: Ωcounts prime-factor multiplicities, while ⌊log2 I⌋
counts duplication steps.
G.3 Finiteness Stratification Cross-Reference
F1: finite generation at each layer; F2: finite length at each layer; F3: image stabilisation
(Mittag–Leffler). In general, F2 ⇒F1 and F2 ⇒F3, but F1 ⇏F2 and F1 ⇏F3. Over
a field coefficient ring, F1 ⇒F2, hence F1 ⇒F3; over integer coefficients, F1 does not
upgrade. Tame geometry supplies F1 but not F2; the obstruction over integer coefficients
lies exactly in this gap. [Proved (cross-reference table)]
Preserved meaning: the symbol table completes the two stratifications D0/D1/D2 and
F1/F2/F3; the two families of labels are non-interchangeable. / Common misreading: F1
suffices to guarantee the Mittag–Leffler condition over integer coefficients; F1 ⇏F2, so
an additional bounded-index hypothesis is required over integer coefficients.
62
