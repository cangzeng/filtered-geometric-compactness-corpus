<!-- text track of attachments/Filtered Geometric Compactness E, Final Volume The Completion Cokernel Paradigm and the Reduction of Effective Betti Bounds.pdf
     sha256(pdf) = c0144fe3b441d68afb4f19c0b318f2f21470560292d351761325e7fe90dc47d2
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume E of the Filtered Geometric Compactness series -->

Filtered Geometric Compactness E, Final Volume:
The Completion Cokernel Paradigm and the
Reduction of Effective Betti Bounds
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 28, 2026
Abstract
This is the final volume of the series on filtered geometric compactness, and
it settles the two outstanding items that the closing volume listed explicitly. On
the algebraic side, item two asks whether the lim1 of a general non-diagonal mixed
tower admits a complete structural invariant. On the geometric side, item three
asks whether the Betti function bq(N) of an o-minimal definable family admits a
uniform effective bound. The two targets and their tools are independent of each
other; this volume treats them as a deliberate two-target exception, as the two-target
programme requires.
The main theorem on the algebraic side gives the completion cokernel paradigm:
for an N-indexed mixed tower AN ∼= Zr ⊕TN with TN finite and α of full
rank, let LN = im α(0, N) be the descending full-rank sublattice filtration and
ˆAL = lim
←−Zr/LN the Hausdorff completion; then lim1 A· is naturally isomorphic to
coker(j : Zr →ˆAL). The standard building blocks are the Smith elementary divisor
sequence of (LN) and ˆAL, the morphism is the ambient map j, the decomposition is
lim1 A ∼= lim1 F ∼= coker(j), and it is independent of the choice of splitting. Three
positive structural results accompany it: a cardinality dichotomy for the completion
cokernel (finite or continuum, with no countably infinite intermediate state), an
explicit modular inverse construction of the nonzero class for non-diagonal towers,
and a termination criterion identifying lim1 = 0 with stability of the filtration.
There is in addition a boundary proposition on the insufficiency of finite data: two
non-diagonal towers may share the same index sequence and the same isomorphism
type of finite quotients while the class of j in the finite quotient at level K has
different order, so finite data do not determine the Smith chain and the embedding;
the two towers still have isomorphic lim1 as abstract groups, which is not passed off
as a witness of distinctness.
On the geometric side three positive theorems are given: the reduction of the
uniform effective bound for bq(N) to a cell count on a triangulation, the existence of
a uniform bound for arbitrary o-minimal structures, and explicit effective bounds in
the semialgebraic, semi-Pfaffian and sub-Pfaffian subclasses (of type (O(sd))k and of
singly exponential type respectively). Effectiveness for general polynomially bounded
structures, and effectiveness for non-polynomially bounded structures such as Rexp,
are registered honestly as outstanding items, adjacent to Wilkie’s effectivisation.
The machine-check ledger of Chapter 2 is frozen under the read-only discipline; the
twelve readings G1–G12 are all consistent under two independent implementations,
1

are registered as an external ledger, and their line numbers and values may not be
rewritten. So that level determination, the closure scale and the evidence index are
frozen in one place, the whole manuscript carries a unified master framework for the
two targets: a level-determination table, a five-grade closure scale (paradigm closure,
reduction closure, subclass-effective closure, existence closure, plus an outstandingitem boundary grade) and an evidence index, every theorem assigned to its grade, with
the explicit stipulation that machine-checked readings do not replace the theorems
themselves. The master framework also carries the four-layer DLVP stratification
map and the register of machine-check debts, entering the F0/F1/F2/F3 assertions
together with the status of their machine certificates. Under that framework the
two target lines remain independent: on the algebraic side the completion cokernel
paradigm, the insufficiency of finite data and the termination criterion; on the
geometric side the reduction, the positive bounds and the two-channel separation,
together with the cardinality paradigm and the construction of the nonzero class,
each located on the closure scale.
The whole text uses the three-family labelling methodology: every numbered
statement carries exactly one of [PROVED] (a complete proof chain), [MEASURED]
(a numerical observation, evidence and not theorem) and [PROGRAMMATIC] (a
conjecture or plan, not to be cited by any downstream argument), and is accompanied by a line giving the meaning preserved and the reading easily mistaken. All
nine theorems are [PROVED], the machine-checked readings are [MEASURED],
and the effective bounds for general o-minimal structures and for Rexp are [PROGRAMMATIC]. The distinction of grades on the closure scale runs through the
whole volume: vanishing and structural paradigms count as paradigm closure, the
Betti reduction as reduction closure, the positive bounds for subclasses already made
effective as subclass-effective closure, and the existence of a uniform bound together
with the Rexp item as existence closure. All conclusions are confined to N-indexed,
finitely generated Abelian groups, exact integer arithmetic and explicit o-minimal
definable families.
Keywords: inverse systems; first derived limit; Hausdorff completion; descending sublattice filtration; non-diagonal mixed towers; o-minimal structures; effective Betti bounds;
closure scale; Wilkie effectivisation
1
Introduction: Two Open Ledgers and One Shared
Methodological Gap
1.1
The provenance and form of the open ledgers
Section 8.3 of the final instalment marks two of its four open ledgers as “deep water”. Open
ledger two points to the structural invariants of lim1 for mixed towers: the necessary and
sufficient criterion for vanishing is already given by Theorem 2 (iv) of the final instalment,
and the d-adic quotient lim1 ∼= (Q Zdi)/Zr for diagonal towers has also been computed,
but the general non-diagonal case admits no complete invariant; the restart condition is
written as “obtain a construction that absorbs the level-wise variable Smith basis change
into a globally compatible family, or give a structural decomposition theorem for lim1
of mixed towers”. Open ledger three points to a uniform effective bound for the Betti
function bq(N) of definable families; the restart condition is written as “give a definable
function from family complexity to triangulation complexity together with its uniform
comparison in N, so that the effective stabilisation index becomes computable”.
2

The two open ledgers appear to lie at the algebraic and the geometric ends respectively,
yet in fact they share one and the same methodological gap: the criteria of the final
instalment are all vanishing criteria, answering only whether lim1 is zero and whether
the index is bounded, whereas both open ledgers demand structural and complexity
information. A vanishing criterion answers only “yes/no”, not “how large”, and therefore
cannot be upgraded directly into a structure theorem. The breakthrough of this article
is not to strengthen the criteria but to change the carrier objects: on the algebraic side
one switches to the completion embedding j, on the geometric side to the cell-counting
function.
Under the target-screening rule of machine-check precedence, the targets of this article
ought to satisfy “registered repeatedly by at least two papers within the series”. Open
ledger two originates from the residue of Problem 2 in Section 7 of the second paper,
transcribed by the final instalment; open ledger three originates from Problem 3 in Section
8 of the third paper, transcribed by the final instalment; both appear in their current form
for the first time in the final instalment, and strictly speaking do not meet the default
threshold. The user explicitly names these two in the present round and requires the
use of more advanced mathematics and the production of non-trivial theorems, which
constitutes an explicit override of the default screening rule. This article accordingly
registers itself as a dual-target exception, and declares so both in the abstract and in this
section, without writing the exception as regular compliance.
1.2
Why advanced tools are necessary
The difficulty of open ledger two lies not in the volume of computation but in a category
mismatch. If one operates only at the level of finite quotient groups Zr/LK, any invariant
sees only finite data; whereas the value of lim1 = coker(Zr →ˆAL) depends on the image of
Zr in the completion ˆAL, a mixed topological–algebraic object that the isomorphism type
of finite quotients cannot determine. Machine checks G3 and G4 display this precisely:
the towers diag(6N, 1) and diag(2N, 3N) have the same index 612 at K = 12 and the same
finite quotient, the cyclic group Z/612, yet the orders of the images of the standard basis
under j are (68, 1) and (28, 38) respectively. Using only finite quotients, the two towers are
indistinguishable; this explains why the final instalment could compute the d-adic quotient
only when handling diagonal towers — in the diagonal case j is coordinate-aligned, which
happens to let the closed form of the finite quotient extend directly to the completion.
The Hausdorff completion and the profinite cokernel are here not decoration but the only
route to eliminating the category mismatch.
The difficulty of open ledger three lies in the distinction between “uniform” and
“effective”. An o-minimal structure guarantees that the fibre-wise Betti numbers are finite,
but finiteness gives neither a uniform upper bound nor a computable one. The strategy of
this article is reduction rather than direct assault: first reduce the bound on bq(N) to a
bound on the number of triangulation cells cq(N) (G8 verifies b1 ≤ker ∂1 ≤cell count on
six samples), then invoke the explicit bounds already available for the semialgebraic and
Pfaffian cases (the (O(sd))k bound of Basu–Pollack–Roy; the singly exponential bound
of Gabrielov–Vorobjov), obtaining positive theorems within the subclasses already made
effective. Polynomial boundedness by itself only excludes exponential-type growth and
does not automatically supply effective cell complexity; hence for general polynomially
bounded structures and for non-polynomially bounded structures such as Rexp, the effective
bound is adjacent to the effectivisation problem of Wilkie’s theorem, and this article
3

honestly keeps it as an open ledger rather than pretending to have solved it.
1.3
List of results and the three-sentence report
According to Section 8 of machine-check precedence, the three sentences are reported
before entering the construction. Targets: open ledger two (the complete structural
invariant of lim1 for non-diagonal mixed towers) and open ledger three (the uniform
effective bound for Betti numbers of definable families). Registration positions: open
ledgers two and three in Section 8.3 of the final instalment; their upstreams are respectively
Problem 2 in Section 7 of the second paper and Problem 3 in Section 8 of the third
paper. Quantities to be computed: the Smith invariants and finite quotient orders of the
decreasing sublattice filtration LN = im α(0, N), the orders of the images of the standard
basis under the completion embedding j, and the ranks of integer boundary matrices and
cell counts of the Vietoris–Rips complex of circle samples on a parameter grid.
Nine results:
Theorem 1 (completion cokernel normal form) gives lim1 A
∼=
coker(j : Zr →ˆAL); Theorem 2 (insufficiency of finite data) proves that finite quotients and indices do not suffice to determine the Smith chain and the embedding data j;
Theorem 3 (termination criterion) gives that surjectivity of j is equivalent to stability of
the filtration; Theorem 4 (Betti-to-cell reduction) reduces the uniform effective bound to a
cell-count bound; Theorem 5 (positive bounds for effective subclasses) gives bq ≤(O(sd))k
in the semialgebraic subclass and a singly exponential bound in the semi-Pfaffian/subPfaffian subclass, and delimits the open-ledger boundary for general structures and Rexp;
Theorem 6 (two-channel separation) proves that equal orders on the finite side do not
imply the same channel; Theorem 7 (cardinality dichotomy) proves that the cokernel is
either finite or of the continuum; Theorem 8 (explicit construction of non-zero classes)
gives a mod-inverse compatible family for non-diagonal towers; Theorem 9 (existence of
uniform bounds) proves that a uniform Betti bound exists for any o-minimal family, with
the effective part strictly confined to the already-effectivised subclasses. Of these, seven
are positive constructions or structure theorems, and two are boundary propositions.
In order to freeze the hypotheses, strength and evidential support of the nine theorems
in one place, the whole manuscript sets up a dual-target unified framework: a hierarchydetermination master table (the L-level relies on three syntactic requirements — specificity
of the normal-form statement, explicitness of morphisms, and provision of a decomposition
— and is comparable across categories), a five-grade closure scale (normal-form closure,
reduction closure, subclass effective closure, existence closure, plus an open-ledger boundary
grade), and an evidence index table (annotating each group as core evidence / corroboration
/ empirical cap, and stating explicitly that machine-check readings do not replace the
theorem proper). The framework simultaneously undertakes the terminology alignment
and cross-chapter indexing of the two target lines, so that the division of labour —
“vanishing falls under termwise finiteness, structure normal forms under the completion
cokernel, form under uniform bounds, quantitative geometry under the respective domains”
— becomes verifiable at the chapter level.
1.4
Status, scope and discipline
All conclusions are confined to N-indices, finitely generated Abelian groups, exact integer
arithmetic, and explicitly o-minimal definable families. This article does not claim to
solve the effective bound problem for general o-minimal structures, does not claim that a
4

uniform effective Betti bound exists in Rexp, and does not write machine-check readings
as theorems.
The whole text adopts the three-family label methodology: each numbered statement
carries one of [proved], [measured] or [programmatic], together with a line “meaning preserved / liable to be misread as”. [Proved] means a complete proof chain exists; [measured]
denotes numerical observation, which is evidence and not a theorem; [programmatic]
denotes a conjecture or plan, which unless specially marked may not be cited by any
downstream argument. All nine theorems are [proved], the twelve groups of machine-check
readings are all [measured], and the effective bounds for general o-minimal structures and
Rexp are [programmatic].
The closure scale is distinguished in five grades (four closure grades plus a boundary
grade): the completion cokernel normal form, the termination criterion and their corollary
structural results fall under normal-form closure; the Betti-to-cell reduction falls under
reduction closure; the explicit positive bounds for the semialgebraic and Pfaffian subclasses
fall under subclass effective closure; the existence of uniform bounds for arbitrary o-minimal
structures and the Rexp open ledger fall under existence closure; the insufficiency of finiteside data and channel separation fall under the boundary grade. The machine-check
ledger of Chapter 2 is frozen under read-only discipline, registered as “external ledger”
in provenance, and the reading line numbers and values may not be rewritten; the two
implementation corrections of the engine itself are retained and not silently deleted. The
basis of the dual-target exception and its forbidden scope are left on record in the version
log.
2
Machine-Check Ledger and Frozen Readings
2.1
Engine and Dual-Path Discipline
The engine is deepchain_engine.py, with seed 20261126, producing deepchain_ledger.
json together with the verbatim log deepchain_run_log.txt. Dual-path A is an objectlevel implementation: CRT blockwise elementwise enumeration, integer gcd/lcm elimination, rank computation for the integer boundary matrix of a simplicial complex, and
elementwise computation of the minimal annihilator order of generators in a finite quotient.
Dual-path B is a formula-level implementation: the closed product-of-powers formula, the
closed form of the Smith elementary divisors, the graph-theoretic formula E −V + 1, and
the closed form of the effective Betti bound. Apart from the input, the two paths share no
decision logic. All arithmetic is integer and Fraction rational arithmetic; no floating point
participates in the evidence. The prerequisite is an N-indexed system, finitely generated
Abelian groups, and exact integer arithmetic; every reading is F-v, while the theorem
bodies themselves are F-i.
One grouping must be declared in advance: G3, G4, G9 revolve around a single theme,
“finite-side data do not determine lim1”, and are three aspects of the same claim (index
level, embedding level, torsion/free level), not three independent evidence chains. The
remaining groups run dual-path A via object enumeration and dual-path B via arithmetic
formulas, with no sharing of key code.
5

2.2
Reading G1: Order of Finite Quotients of Diagonal Towers
Protocol: d ∈{2, 3, 6}, K ∈{4, 8, 12}. Dual-path A blocks according to the prime
factorisation d = Q pe, enumerates the elements of Z/peK elementwise, and multiplies;
dual-path B uses the product formula dK. Output: agreement 9/9, with sample 612 =
2176782336. This reading shows that the order of a finite quotient can be computed
exactly from the closed form of the elementary divisors; it is the finite-side reading of the
completion cokernel. F-v corroboration.
2.3
Reading G2: Smith Invariants
Protocol: (a, b) ∈{(2, 3), (2, 9), (4, 9), (6, 35)}, K = 6. Dual-path A computes the Smith
pair of Z2/ im diag(aK, bK) by integer gcd/lcm elimination; dual-path B uses the closed
form of the elementary divisors: for a coprime pair, the Smith pair is (1, aKbK). Output:
agreement 4/4, with sample (2, 3) →(1, 46656). This reading supports Theorem 1’s
characterisation of the standard component (the Smith elementary divisor column). F-v
corroboration.
2.4
Reading G3: Same Index, Same Finite Quotient (no-go)
Protocol: tower A = diag(6N, 1), tower B = diag(2N, 3N), K = 12. Both towers have
index 612, both finite quotients are the cyclic group Z/612, and both Smith pairs are (1, 612).
The two paths agree 2/2. This reading is the core evidence for Theorem 2: finite-quotient
data and the index sequence cannot distinguish the two towers; the embedding j at the
completion level must be introduced. F-v corroboration; it does not replace the theorem.
2.5
Reading G4: Embedding Data of j
Protocol: K = 8. Dual-path A computes, elementwise in the finite quotient, the minimal
annihilator orders of j(e1) and j(e2); dual-path B uses the closed form di of the diagonal
entries. Tower A yields (68, 1) and tower B yields (28, 38); the two paths agree 2/2. This
reading shows that the two towers have isomorphic finite quotients but different image
structures under j, supporting the claim that a complete invariant must be the pair
(completion, j). Note that the finite-side j still only yields the finite quotient; the genuine
cokernel requires the completion, which Theorem 1 supplies at F-i. G4 serves only as F-v
corroboration.
2.6
Reading G5: Filtration Termination Criterion
Protocol: for the unstable filtration LN = 2NZ, the truncated order is 2K (giving
16/256/4096 for K = 4/8/12); for the stable filtration LN = 2Z it is constantly 2. The
two paths agree 3/3, and the unstable order is strictly larger than the stable order. This
reading supports Theorem 3: filtration termination corresponds to a finite completion
and a surjective j. F-v corroboration.
6

2.7
Reading G6: First Betti Number of Circle-Sampled VR
Complexes
Protocol: (n, k) in (6, 1), (8, 1), (10, 1), (12, 1), (7, 2), (9, 2). Dual-path A constructs the
integer boundary matrices ∂1, ∂2, computes ranks by Fraction elimination, and obtains
b1; dual-path B uses the Adamaszek–Adams bound b1 ≤1. Output: agreement 6/6,
b1 ∈{0, 1}; sample (7, 2) gives ker ∂1 = 8. This reading supports the geometric side of
Theorems 4 and 5, and does not depend on the hypothesis that the 1-skeleton is an n-cycle
subgraph. F-v corroboration.
2.8
Reading G7: Hit Rate of the Effective Betti Bound
Protocol: the same six samples as G6, with s = 2, d = 1, ambient dimension k = 2, and
bound (sd)k = 4. Dual-path A compares the actual b1 with the bound; dual-path B uses
the closed form 1 ≤bound. Output: agreement 6/6, all hits. This reading provides F-v
corroboration of Theorem 5 on an explicit semialgebraic family; it does not replace the
theorem body.
2.9
Reading G8: Betti Reduction Chain
Protocol: the same six samples as G6. Dual-path A compares elementwise b1 ≤number
of cells; dual-path B uses the graph-theoretic formula ker ∂1 = E −n + 1 and verifies
b1 ≤ker ∂1 ≤number of cells. Output: agreement 6/6, sample (7, 2) giving ker ∂1 = 8.
This reading supports the reduction channel of Theorem 4. F-v corroboration.
2.10
Reading G9: Same Finite-Side Order, Different Channels
Protocol: p ∈{2, 3, 5}, K ∈{4, 8, 12}. The order of the torsion tower Z/pK numerically
equals the index pK of the free tower; agreement 9/9. This reading supports Theorem
6: finite-side order information contains no channel-discriminating power; the structural
invariant must distinguish the torsion and free channels. F-v corroboration.
2.11
Reading G10: Cardinality Dichotomy of Completion
Cokernels
Protocol: three cases — the stable filtration has constant truncated order 2; the diagonal
r = 1 truncated quotients run 16 to 4096; the diagonal r = 2 truncated quotients run 256
to 16777216. Dual-path A tracks the growth of the truncated order; dual-path B gives
the closed-form cardinality classification (finite / continuum). Output: agreement 3/3.
This reading supports the cardinality dichotomy of Theorem 7. F-v corroboration.
2.12
Reading G11: Modular-Inverse Construction of Non-Zero
Classes for Non-Diagonal Towers
Protocol: tower A = diag(6N, 1) takes 7−1 mod 6k; tower B = diag(2N, 3N) takes 3−1 mod
2k; k = 4/8/12. Dual-path A computes modular inverses elementwise by the extended
Euclidean algorithm; dual-path B uses the closed form of the power series P(−p)j. Output:
7

agreement 6/6, with the layerwise congruence (p + 1)a ≡1 (mod pk) holding. Supports
Theorem 8. F-v corroboration.
2.13
Reading G12: Existence Side of the Uniform Effective
Bound
Protocol: six samples at fixed complexity (s, d, k) = (2, 1, 2). Dual-path A enumerates
the maximal value of b1; dual-path B uses the Adamaszek–Adams closed-form bound 1.
Output: agreement 1/1 (empirical cap = 1). Supports the existence side of Theorem 9.
F-v corroboration.
2.14
Grading, Retractions, and Ledger Status
All twelve readings are F-v; the theorem bodies are F-i (nine in total). The engine itself
issued four corrections, none performed by silent deletion: E-1 records that the first draft
of G4 mis-encoded “order of the image of the standard basis” as a coordinate pair and
took its first component, so that the two paths were not computing the same quantity; it
was corrected so that both paths compute the order of the image of the standard basis.
E-2 records that the first draft of G1’s full enumeration of dK was not reproducible and
was replaced by CRT blocking. E-3 records that the first draft of Theorem 7 wrote the
cardinality as a three-way value; it was corrected to a dichotomy via a Baire category
argument. E-4 records that the G10 engine claim string retained the old “trichotomy”
wording; it was corrected to a dichotomy and the engine was rerun to synchronise the
ledger and the log, with no change in the numerical values. E-1/E-2/E-3 were completed
before the first number freeze; E-4 is a post-freeze calibration-consistency correction. E-5
records two proof-level errors found by external review: the discriminant of Theorem 7 was
changed to “the filtration does not terminate ⇔continuum” (counterexample Q
p(Z/p)r),
and the no-go of Theorem 2 was narrowed to “the finite side does not determine the Smith
chain and j”, with a note that the cokernels of the two towers are abstractly isomorphic;
the engine was rerun after synchronising the claim calibration of G4/G9/G11 and the
notation of the base d. Neither E-4 nor E-5 retroactively changes existing numerical values.
E-6 records two wording-level errors and one bibliographic metadata correction from the
second round of external review: Theorem 1 now distinguishes the ambient map j from
the tower-level morphisms ψN, α(0, ·); the image of jB was corrected to Z×Z (under CRT
it still corresponds to the dense Z in Z6); reference [17] was changed to Berarducci–Servi,
APAL 125 (2004), 43–74, and the paraphrase was tightened according to that paper’s
abstract. The conclusions and numerical values are unchanged. The three remaining
items and their restart conditions appear in the final chapter.
3
Preliminaries: Filtrations, Completion and Cokernel
This chapter establishes the algebraic foundation shared throughout the text: decreasing
full-rank sublattice filtrations, their Hausdorff completions, the cokernel formula for
completions, and the reduction of the first derived limit of a mixed tower to a free filtered
tower. All reasoning is confined to N-indexed inverse systems, finitely generated Abelian
groups, and exact integer arithmetic; notation for Betti and cellular counting required on
the geometric side is activated from Chapter 7 onwards, and this chapter only prepares
its algebraic interface.
8

3.1
Decreasing Sublattice Filtrations and Hausdorff Completion
Let F be the free Abelian group Zr. A sequence of subgroups F = L0 ⊇L1 ⊇L2 ⊇· · ·
is called a decreasing filtration. If each LN is of full rank in F, i.e., the index [F : LN]
is finite, then it is termed a full-rank filtration. Only full-rank filtrations are used in
this paper. Assign F the linear topology with {LN} as a neighbourhood base of zero; its
Hausdorff completion is defined as
ˆAL = lim
←−
N
F/LN,
with projections denoted πN : ˆAL →F/LN. Each quotient F/LN is a finite Abelian group,
so ˆAL is a profinite group: a compact, totally disconnected topological Abelian group
whose topology is entirely determined by its finite quotients. The natural map
j : F →ˆAL,
j(x) = (x mod LN)N
has dense image in ˆAL — for every N, j(F) surjects onto F/LN via πN, and since {LN}
is a neighbourhood base, j(F) intersects every coordinate cylinder; its kernel is T
N LN.
The two properties of dense image and kernel equal to the intersection form the basis for
all subsequent structural discussions.
Statement 3.1 (Filtered tower isomorphism for the free component of a mixed tower). Let
{AN, ρ(N, M)} be an N-indexed inverse system of finitely generated Abelian groups with
canonical free–torsion decomposition AN ∼= FN ⊕TN (TN finite). The free components
satisfy FN ∼= Zr, and the transition maps restrict to full-rank injective homomorphisms on
the free components. Set F = F0 = Zr, let α(0, N) denote the free-component transition
map FN →F, and define LN = im α(0, N) ⊆F. Then: (i) (LN) is a decreasing full-rank
filtration of F; (ii) α(0, N) : FN →LN is a group isomorphism; (iii) the family α(0, ·)
yields an inverse system isomorphism (FN, α) ∼= (LN, ι), where ιN : LN+1 ,→LN is the
inclusion.
Proof. (i) For M ≥N, the composition law α(0, M) = α(0, N) ◦α(N, M) gives
im α(0, M) = α(0, N)(im α(N, M)) ⊆im α(0, N), i.e., LM ⊆LN. The image of a full-rank
injection remains full-rank, so the index at each level is finite. (ii) α(0, N) is injective by hypothesis, and its image is LN by definition. (iii) Verify commutativity: both
ιN ◦α(0, N + 1) and α(0, N) ◦α(N, N + 1) equal α(0, N + 1). The former is well-defined
because im α(0, N +1) = LN+1 ⊆LN, and the latter follows directly from the composition
law; the two paths coincide. Hence α(0, ·) is an inverse system isomorphism.
Interpretation preserved: the free component of a mixed tower can be equivalently
rewritten as an inclusion filtered tower of sublattices, and the computation of lim
←−
1 is
thereby reduced to cokernel computations for a family of finite quotients. Common
misreading: this isomorphism identifies the torsion components as well — this is false.
TN is not within the scope of the isomorphism; its behaviour at the derived-limit level is
treated separately in Statement 3.3.
3.2
The Cokernel Formula for Completion
For the filtered tower (LN, ι), the first derived limit lim
←−
1(LN, ι) is the cokernel of the Milnor
differential d : Q
N LN →Q
N LN, defined by d(a)N = aN −ιN(aN+1). Two established
tools are used in this paper, with explicit citations and no claim of independent proof.
9

Tool 1 (Completion cokernel formula, Weibel 1994 §3.5). Let A be an Abelian group,
(An) a decreasing filtration of A, ˆA = lim
←−A/An its Hausdorff completion, and j : A →ˆA
the natural map. Then lim
←−
1(An) ∼= coker(j : A →ˆA).
Tool 2 (lim
←−
1 structure theorem, Emmanouil). The first derived limit of any inverse
system of Abelian groups is canonically isomorphic to the completion cokernel of some
decreasing filtration. The vanishing criterion appears in Emmanouil, Topology 35 (1), 1996,
267–271; the general structural form is given in his preprint on the group structure of lim
←−
1
(reference identifier pending verification, definitive version from the author’s homepage).
This paper cites only its statement and does not rely on unpublished details.
Statement 3.2 (Filtered tower cokernel formula). Let (LN) be a full-rank decreasing
filtration of F = Zr, with ˆAL and j as in §3.1. Then lim
←−
1(LN, ι) ∼= coker(j : F →ˆAL).
This isomorphism is invariant under cofinal reparameterisation of the filtration: if (Nk) is
an increasing unbounded subsequence of N, the completion and the map j defined via the
subsequence coincide, and the cokernel is identical.
Proof. The first half is a special case of Tool 1 for A = Zr. Cofinality: inverse limits depend
only on cofinal subsystems, so lim
←−k F/LNk ∼= lim
←−N F/LN. The map j for both completions
is given by the same family of coordinate projections, so the cokernels agree.
Interpretation preserved: structural computation of lim
←−
1 is reduced to a quotient-group
problem — computing the cokernel of j, which is uniquely determined by the filtration.
Common misreading: j is a morphism of the inverse system (FN, α) — this is false. The
codomain of j is the completion ˆAL, a map between ambient groups of the filtration. The
corresponding object at the inverse-system level is the isomorphism of Statement 3.1 (iii);
the two live in different categories and must not be conflated.
3.3
From Mixed Towers to Free Filtrations
The first derived limit of a mixed tower is determined solely by its free component;
torsion components vanish at this level. The crucial point: the condition forcing torsion
components to vanish is termwise finiteness, not any uniformity condition. This contrasts
sharply with the difficulty of uniform effective bounds on the geometric side — there,
fibre-wise finiteness does not imply a uniform upper bound, and uniformity is the core of
the problem itself.
Statement 3.3 (Mittag–Leffler property of torsion components). Let (TN) be an inverse
system of Abelian groups with each TN finite and arbitrary transition maps. Then (TN)
satisfies the Mittag–Leffler condition, and consequently lim
←−
1(TN) = 0. Note that lim
←−(TN)
need not vanish, and stabilisation indices may grow arbitrarily with N, with no uniform
upper bound required.
Proof. Fix N. For M ≥N, the images im(ρ(N, M) : TM →TN) decrease as M increases
(the composition law gives im(TM′ →TN) ⊆im(TM →TN) for M ′ ≥M). Since TN is
finite, any decreasing chain of subgroups stabilises after finitely many steps, which is exactly
the Mittag–Leffler condition. Stabilisation indices depend on N, and unboundedness does
not affect the conclusion. By Roos’ theorem (the Mittag–Leffler criterion for lim
←−
1, see
Weibel §3.5), the condition implies lim
←−
1 = 0. Constant systems of finite groups (identity
transitions) furnish examples with lim
←−̸ = 0 but lim
←−
1 = 0, showing the two conclusions are
independent.
10

Interpretation preserved: the torsion channel contributes zero to lim
←−
1, and all structural
information of lim
←−
1 comes from the filtration of the free channel. Common misreadings:
first, torsion components are entirely irrelevant — false; T• enters the inverse limit layer
and connecting homomorphisms via the derived long exact sequence and is only annihilated
at the lim
←−
1 layer. Second, the lengths of TN must be uniformly bounded — false; termwise
finiteness is sufficient.
Statement 3.4 (Mixed tower reduction chain). Let {AN} be as in Statement 3.1, F• =
A•/T• the free quotient tower, (LN) the image filtration of F•, and ˆAL, j as in §3.1. There
exists a natural isomorphism independent of any choice of splitting:
1
lim
←−A• ∼=
1
lim
←−F• ∼= coker(j : F →ˆAL).
Proof. Torsion subgroups TN ⊆AN are preserved by homomorphisms (homomorphisms
preserve torsion), so 0 →T• →A• →F• →0 is a short exact sequence in the category
of inverse systems of Abelian groups, with no dependence on splitting. In its derived
long exact sequence, lim
←−
1 T• = 0 (Statement 3.3) collapses the middle segment to the
isomorphism lim
←−
1 A• ∼= lim
←−
1 F•; this isomorphism lives at the inverse-system level and is
splitting-independent. Apply Statement 3.1 (iii) to F• to convert it into a filtered tower,
then apply Statement 3.2 to obtain the cokernel isomorphism.
Interpretation preserved: the lim
←−
1 of a mixed tower is a quotient group determined
entirely by the filtration of the free component; all effects of torsion components are
truncated at the lim
←−
1 layer. Common misreading: the reduction chain gives a complete
isomorphism classification for lim
←−
1 of off-diagonal towers — false. The isomorphism
classification of the cokernel group coker(j) itself is deferred to open-ledger scale; this
chapter provides the paradigm and reduction, not classification.
3.4
Notation, Smith Chain Compatibility and Counting
Calibration
The following notation is used throughout the text: IN = [F : LN] denotes the filtration
index; SN = T
M≥N LM is the stable kernel; d1(N) | · · · | dr(N) is the Smith elementary
divisor sequence of LN relative to F, with IN = Q
i di(N).
Statement 3.5 (Basic properties of stable kernels). (i) SN ⊇SN+1, and T
N SN =
T
N LN = ker j. (ii) The filtration terminates (there exists N0 such that LM = LN0 for
all M ≥N0) if and only if there exists N0 such that SN0 = LN0. (iii) Termination is
equivalent to boundedness of the index chain IN, and equivalent to ˆAL being finite.
Proof. (i) By definition, SN+1 = T
M≥N+1 LM ⊆T
M≥N LM = SN. Taking intersections:
T
N SN = T
N
T
M≥N LM = T
M LM = ker j.
(ii) If termination occurs at N0, then
LM = LN0 for all M ≥N0, so SN0 = LN0. Conversely, if SN0 = LN0, then for all M ≥N0,
LN0 = SN0 ⊆LM ⊆LN0, forcing equality. (iii) Monotonicity of the index sequence follows
directly from LN+1 ⊆LN: IN+1 = IN · [LN : LN+1], so IN | IN+1. A bounded index chain
under divisibility must stabilise, which means the filtration terminates. If the filtration
terminates, ˆAL = F/LN0 is finite; conversely, if ˆAL is finite, all its quotients F/LN are
uniformly bounded, so IN is bounded.
11

Lemma 3.6 (Smith chain compatibility). Let (LN) be a full-rank decreasing filtration
of F = Zr, with Smith elementary divisor sequence d1(N) | · · · | dr(N). Then di(N) |
di(N + 1) for all N and all i. That is, Smith elementary divisors grow monotonically
under divisibility along the filtration; the “Smith chain” is a compatible chain rather than
unrelated layerwise data.
Proof. Fix a prime p, write GN = (F/LN)p = L
i Z/pai(N), with exponents sorted
increasingly a1(N) ≤· · · ≤ar(N) and zero-padding to maintain r terms. The inclusion
LN+1 ⊆LN induces a quotient map q : GN+1 →GN, which is surjective and commutes
with multiplication by p. It therefore induces an Fp-linear surjective map for each s ≥0:
psGN+1/ps+1GN+1 →psGN/ps+1GN.
The dimension of the domain equals the number of cyclic summands of GN+1 with order at
least ps+1, namely #{i : ai(N+1) ≥s+1}; the codomain dimension is #{i : ai(N) ≥s+1}.
Surjectivity implies the codomain dimension is at least the domain dimension, so
#{i : ai(N + 1) ≥s + 1} ≥#{i : ai(N) ≥s + 1}
for all s ≥0.
It must be emphasised that this step only gives dominance in the sense of conjugate
partitions, i.e., monotonicity of the counting function for all s. This alone is weaker
than entrywise divisibility and does not suffice to prove di(N) | di(N + 1); the entrywise
conclusion requires the lattice structure of the filtered chain itself. The critical second
argument is now added: for the sublattice chain LN+1 ⊆LN ⊆F, by the simultaneous
basis theorem for sublattice chains (equivalent to Smith normal form elimination applied
to the pair (LN, LN+1)), there exists a basis f1, . . . , fr of F and integers bi | ci such that
LN =
M
i
biZfi,
LN+1 =
M
i
ciZfi,
bi | ci
(i = 1, . . . , r).
Smith elementary divisors are unique up to basis change and unit factors, so di(N) agrees
with bi (up to units) and di(N + 1) agrees with ci. From bi | ci we immediately obtain
di(N) | di(N + 1) for all i.
The two parts together give: the counting layer yields
dominance, and the lattice-structure layer yields entrywise divisibility. The latter is
the source of validity for the “Smith chain” as an invariant; the former serves only as
qualitative corroboration for p-adic growth.
Interpretation preserved: compatibility of the Smith chain has two layers of evidence —
p-adic counting gives dominance order, and the simultaneous basis theorem for sublattice
chains gives entrywise divisibility.
Together they allow layerwise Smith pairs to be
assembled into a single invariant chain. Common misreading: monotonicity of the index
IN automatically implies entrywise divisibility. In fact, monotonicity of IN is only productlevel information. The example (1, 3) and (2, 2), both with index 6 but failing entrywise
divisibility, shows that lattice structure must be invoked.
4
Unified Framework for the Two Targets: Tier
Decision, Closure Scale and Evidence Index
This chapter does only three things: it gives the nine theorems a unified tier coordinate,
it gives the two open-ledger items a unified closure scale, and it gives the twelve groups
12

of machine-check readings a unified evidence index. This chapter repeats no proof and
introduces no new mathematical object; its entire content is a concentrated registration
and a freezing of conventions for the theorems, readings, and boundary statements already
present inside this paper. The legitimacy argument for every decision criterion given in
this chapter is concentrated in Section 4.4; every correspondence given in this chapter can
be traced item by item to specific numbered statements in specific chapters.
4.1
Master table of tier decisions
The objects of tier decision fall into two systems. The first is the tier of results L1–L4,
measuring where a mathematical statement stands in “structural information content”: L1
is only a conjecture or a problem form; L2 is a vanishing criterion, answering only “yes /
no” (for example, whether a certain group is zero, whether a certain index sequence is
bounded); L3 is a structural statement, giving a concrete structural description of the
object, but with at least one of the three paradigm requirements (a concrete statement, an
explicit morphism, a given decomposition) incomplete; L4 is a paradigm statement, with
all three requirements in place and able to produce a flow of corollaries. This criterion
examines only the syntactic form of the statement, not the branch of mathematics to
which it belongs; its cross-category legitimacy is given in Section 4.4.
Statement 4.1.1 (operational definition of the L-level decision criterion). Deciding the
L-level requires checking only three syntactic properties: first, whether the statement gives
a concrete structure of the object (generators, isomorphism type, explicit construction)
rather than mere existence or vanishing; second, whether the statement names the
morphism acting on it and states the category in which the morphism lives; third, whether
the statement gives a decomposition chain (the whole process by which the original object
is reduced to simpler objects). A statement with all three requirements in place is L4; one
missing requirement gives L3; vanishing only gives L2; a conjecture with neither proof
nor structure gives L1. This criterion contains no content words concerning homological
algebra or o-minimal geometry, and therefore applies equally to both target lines.
Meaning preserved: the coordinate system of the tier comparison is itself purely
syntactic and can be independently verified by any reader. / Easily misread as: L4
is “mathematically deeper” than L3; in fact the L-level measures only the form of the
statement, not the difficulty of the proof.
Registration completion: Statement 4.1.1 itself is a paradigm statement of the F0
meta-framework layer, satisfies all three requirements, and is classified as L4; since its
role is to define a decision tool rather than to be a mathematical theorem of this paper
aimed at the algebraic / geometric target lines, it does not enter the list of nine theorems
in Chapters 5 through 8, but it is explicitly registered in this master table so that the
meta-tool does not disappear inside the tier system.
The second system is the evidence tier F-i/F-v: F-i means that the statement carries a
complete proof chain whose proof relies on no numerical enumeration; F-v means that the
reading comes from a dual-path machine check on finite samples and is corroboration rather
than evidence. Under no circumstances does F-v upgrade, and under no circumstances
does it substitute for F-i; this is the evidence discipline of the whole paper.
In this coordinate system, the master table of the nine theorems is as follows (the
numbering corresponds to Chapters 5–8 of this paper and is summarised in Chapter 9):
13

Theorem 1 (completion cokernel paradigm): category, algebraic side (homological
algebra, commutative algebra); tools, decreasing sublattice filtration, Hausdorff completion,
profinite cokernel; L-level L4; F-level F-i; dependent literature, the completion cokernel
formula of Weibel, An Introduction to Homological Algebra, §3.5; machine-check support
G1, G2 (finite-truncation side).
Theorem 2 (finite side data insufficiency): category, algebraic side; tools, Smith
elementary divisors, Chinese remainder theorem, layerwise class orders of the completion
embedding; L-level L3 (the structural statement is limited to the negative conclusion
that “the pairing ( bAL, j) must be preserved”; among the three paradigm requirements, the
requirement “decomposition given” is not satisfied); F-level F-i; dependent literature, none
(self-contained elementary argument); machine-check support G3, G4 (core corroboration).
Theorem 3 (termination criterion): category, algebraic side; tools, filtration stability,
the cardinality theorem for compact Hausdorff groups; L-level L3 (the structural statement
is an equivalence condition, and the decomposition chain is borrowed from Theorem 1);
F-level F-i; dependent literature, none (the Baire category argument is self-contained);
machine-check support G5.
Theorem 4 (Betti-to-cell reduction): category, geometric side (algebraic topology, ominimal geometry); tools, ranks of free chain groups, ranks of integral boundary matrices;
L-level L3 (a reduction statement, giving bq ≤cq and decidability, but not giving an upper
bound on the number of cells itself); F-level F-i; dependent literature, none (rank–nullity
self-contained); machine-check support G8.
Theorem 5 (positive bound on the effective-bound subclass): category, geometric side;
tools, the effective Betti bound literature for the semialgebraic and Pfaffian cases; L-level
L3 (the explicit bound exists and its form is concrete, but the coverage is limited to
the listed subclasses, the general case being left as a boundary); F-level F-i (the proof
invokes published literature bounds); dependent literature, the effective-bound results
of Basu–Pollack–Roy and Gabrielov–Vorobjov; machine-check support G6, G7 (subclass
sample hits).
Theorem 6 (two-channel separation): category, algebraic side; tools, the Mittag–Leffler
property of termwise finite-length towers, the diagonal quotient of the external result of
the closing paper; L-level L3 (separation structural statement); F-level F-i; machine-check
support G9.
Theorem 7 (cardinality dichotomy): category, algebraic side; tools, Baire category,
cardinality of profinite groups; L-level L3 (dichotomy structural statement, one discriminant
clause); F-level F-i; machine-check support G10.
Theorem 8 (explicit construction of a non-zero class): category, algebraic side; tools,
compatible families of modular inverses, closed forms of power series; L-level L3 (the
explicit construction gives a non-zero class, but not a complete invariant); F-level F-i;
machine-check support G11.
Theorem 9 (existence of a uniform bound): category, geometric side; tools, o-minimal
cell decomposition, Hardt triviality; L-level L3 (existence statement; the effectiveness
part is explicitly restricted to subclasses); F-level F-i; dependent literature, the cell
decomposition theory of van den Dries; machine-check support G12 (empirical cap on the
existence side only, see the gap registration in Section 4.3).
Meta-framework tool registration (not among the nine target-line theorems)
Statement 4.1.1 (operational definition of the L-level decision): category, meta-syntactic
framework; tools, the three-requirement syntactic test; L-level L4; F-level [proved]; no
external literature dependence; no machine-check reading support.
14

The pending machine-check debt registration rule defined by Statement 4.6.2: category,
the registration layer of the meta-framework; tools, three-column registration of debt
source–gap type–discharge path together with the patch-inflation count; L-level, not
subject to tiering (its object is the registration rule itself, not a mathematical statement);
F-level [proved] (the rule is a syntactic convention containing no mathematical assertion);
no external literature dependence; machine-check support, none.
Overall reading of the tier distribution: one L4 (Theorem 1), eight L3 (target-line
theorems), plus one meta-framework tool at L4 (Statement 4.1.1); zero L2 and zero L1.
This does not mean that this paper avoids low-tier work — the vanishing criteria were
already completed by prior literature, and the entire increment of this paper lies precisely
in upgrading vanishing into structural and complexity information; this is exactly the
shared methodological gap of the two open-ledger items.
4.2
The closure scale of the two open-ledger items
The word “closed” carries at least four distinct meanings in this paper; without a unified
scale, the progress statements on the algebraic side and the geometric side are not
comparable. This chapter freezes the following five-tier scale, arranged from shallow to
deep:
Tier 1, existence closure: the finiteness of the object or the existence of an upper
bound has been proved, but the bound is not computable and has no explicit form. This
is the weakest tier of closure on the geometric side.
Tier 2, reduction closure: the bound on the target quantity has been reduced to a
bound on another quantity; the reduction channel itself is effective and decidable, but the
bound on the reduced quantity has not been given.
Tier 3, subclass-effective closure: within an explicitly delimited subclass, there exists
a computable explicit bound taking the defining complexity as the sole input; outside the
subclass no claim is made.
Tier 4, paradigm closure: the object is incorporated into a concrete paradigm —
standard components, morphisms, and a decomposition chain all in place — and once
the paradigm holds it automatically produces a family of corollaries (in this template:
the termination criterion, the diagonal quotient, the channel separation, the cardinality
dichotomy). This is the highest tier of closure reached on the algebraic side.
Tier 5 is not closure but boundary: the problem is proved to lie beyond the current
tools, or a no-go argument has been given showing that certain data are insufficient to
decide the target quantity. The boundary tier is as important as the closure tiers; it
prevents an unsolved problem from being disguised as solved.
Statement 4.2.1 (five-tier definition of the closure scale and its assignment on the nine
theorems). Under the five-tier scale above, the assignment of the nine theorems is: Theorem
1 reaches Tier 4 (paradigm closure); Theorems 2 and 6 fall in Tier 5 (boundary tier: the nogo on finite-side data insufficiency and the torsion / free two-channel separation); Theorems
3, 7, and 8 are corollary-type structural results of paradigm closure and are classified in
Tier 4; Theorem 4 reaches Tier 2 (reduction closure: the bound on bq is reduced to a bound
on cq, and the channel is effective and decidable); Theorem 5 reaches Tier 3 (explicit
effective bounds within the semialgebraic and semi-Pfaffian / sub-Pfaffian subclasses);
Theorem 9 reaches Tier 1 (existence closure) for an arbitrary o-minimal structure and
inherits Tier 3 for its listed subclasses. The algebraic-side open-ledger item is therefore
closed at Tier 4 (paradigm given, complete isomorphism classification not given), and the
15

geometric-side open-ledger item is closed between Tier 2 and Tier 3 (reduction completed,
subclass-effectiveness completed, the general structure and real-exponential structures left
as open ledger).
Meaning preserved: the progress at both ends can be read with the same ruler; the
algebraic side is not below the geometric side, and the effective part of the geometric
side is strictly limited to subclasses. / Easily misread as: the algebraic side being “closed”
means that open-ledger item II has been completely solved; in fact Tier-4 paradigm closure
does not include the complete isomorphism classification of the cokernel groups of general
non-diagonal integral matrix families, and this gap is registered as a residual open-ledger
item in Chapter 9.
This scale table also gives a discipline: whenever a downstream argument cites a
theorem, it must cite it together with its closure tier. When citing a Tier-4 result one
must not go beyond the paradigm premises; when citing a Tier-3 result one must not
extrapolate beyond the subclass; when citing a Tier-1 result the word “computable” must
not be used.
4.3
Evidence index
The support relation between the twelve groups of machine-check readings and the nine
theorems is concentrated as follows. The support property falls into three grades: core
corroboration (the reading directly checks a key sub-proposition of the theorem), general
corroboration (the reading checks a finite truncation or a sample side of the theorem),
and empirical cap (the reading gives only a maximum observed on finite samples).
G1 (finite quotient orders of the diagonal tower, 9/9 dual-path consistent) →general
corroboration of Theorem 1, checking the finite-truncation side of the completion cokernel.
G2 (Smith invariants, 4/4) →general corroboration of Theorem 1, checking the
finite-side characterisation of the standard components.
G3 (same index, same finite quotient, 2/2) →core corroboration of sub-propositions
(i)(ii) of Theorem 2.
G4 (order of the standard-basis image of j, 2/2) →core corroboration of sub-proposition
(iii) of Theorem 2.
G5 (filtration termination criterion, 3/3) →general corroboration of Theorem 3.
G6 (first Betti of circle-sampled VR complexes, 6/6) →general corroboration of
Theorem 5 (subclass samples), and sample-side support of Theorem 4.
G7 (effective-bound hit rate, 6/6) →general corroboration of Theorem 5.
G8 (Betti reduction chain, 6/6) →core corroboration of Theorem 4 (b1 ≤ker ∂1 ≤
number of cells holds sample by sample).
G9 (finite side, same order, different channels, 9/9) →core corroboration of Theorem
6.
G10 (cardinality dichotomy, 3/3) →general corroboration of Theorem 7 (the growth
decision agrees with the closed-form classification).
G11 (compatible family of modular inverses, 6/6) →core corroboration of Theorem 8.
G12 (empirical cap on the uniform bound, 1/1) →corroboration of the existence side
of Theorem 9, of property empirical cap.
Statement 4.3.1 (three gap registrations of the evidence index). The index registers
three structural gaps, faithfully recorded: first, the existence side of Theorem 9 has only
the finite-sample empirical cap of G12, and no reading covers the general existence for an
16

arbitrary o-minimal structure; that generality is borne independently by the F-i proof.
Second, the paradigm statement of Theorem 1 (the cokernel isomorphism at the completion
level) has no reading coverage — completion is an infinite object, and a machine check
can only test its finite truncations; G1 and G2 are both finite-side corroborations. Third,
G3, G4, and G9 share the theme “finite-side data are insufficient to decide lim
←−
1”; they are
not three independent evidence chains, but respectively support different sub-propositions
of Theorem 2 and Theorem 6, being three facets of a single assertion. The above readings
are evidence, not theorems.
Meaning preserved: the reader can see at a glance which theorem is supported by
which group of readings to what degree, and which propositions have no machine-check
coverage at all. / Easily misread as: every theorem has machine-check endorsement; in
fact the key layers of Theorem 1 and Theorem 9 are borne only by proofs, and the machine
check testifies only on the finite side or the sample side.
The evidence discipline is restated and frozen: an F-v reading does not substitute
for F-i in either direction. The dual-path consistency of a machine check proves “the
implementation is bug-free”, not “the theorem is true”; the truth of the theorem is borne
by the proof chain. The converse also holds: the truth of a theorem does not promote
any reading to a theorem constant; the numerical values inside readings (for example
612 = 2176782336) are sample observations and must not be cited in theorem form later.
The label placement of this entry has been completed under the meta-framework
registration convention: Statement 4.3.1 is a registration statement at the index level; its
content is the syntactic registration of structural gaps in existing readings and contains
no numerical assertion, hence it carries [proved] rather than [measured]; the previously
misattached [measured] label is corrected in this version, and the correction record appears
in Section 9.2 of Chapter 9 and Appendix 9.4.1.
4.4
Legitimacy of cross-category tier decisions
The two target lines belong to different categories: the objects on the algebraic side are
towers of Abelian groups and profinite completions, and the objects on the geometric side
are definable families and cell decompositions. That the same L/F criteria apply to both
derives from a stratified fact: the decision criteria act on the form layer of statements and
evidence, not on the layer of mathematical content.
Statement 4.4.1 (legitimacy of cross-category decision). The three requirements of
the L-level decision — structural concreteness, morphism explicitness, decomposition
given — are all syntactic properties: they check whether the statement text contains
components of the corresponding form, not whether those components belong to group
theory or to geometry. The content of the F-i decision is “there exists a complete proof
chain independent of numerical enumeration”, and the content of the F-v decision is
“finite samples checked consistent along two independent algorithmic paths”; both likewise
concern only the form and independence of the evidence, not the branch of mathematics
of the statement being checked. Therefore the readings of the two target lines under
the same coordinate system are comparable, and the comparison does not presuppose
that the two target lines share any mathematical structure. What is truly shared is the
methodological position: both open-ledger items require upgrading a “vanishing criterion”
(whether lim
←−
1 is zero, whether the Betti numbers are finite) into “structural or complexity
17

information” (what the lim
←−
1 group looks like, how fast the Betti bound grows); L3 and L4
are precisely the two steps of this upgrade.
Meaning preserved: the nine theorems can be registered horizontally in a single table,
and the closure scale can be compared across categories. / Easily misread as: there exists
some deep mathematical correspondence between the algebraic side and the geometric
side; this paper asserts and uses no such correspondence — what is shared is the form of
the criteria, not the content of the theorems.
A boundary that must be registered at the same time: cross-category comparability
does not extend to mutual implication of conclusions. The effective-bound results on the
geometric side give no input to the algebraic side, and the completion paradigm on the
algebraic side gives no input to the geometric side; the tools of the two target lines are
independent of each other, and the master table of this chapter merely places the two
independent rulers in the same box — it does not melt the two rulers into one.
4.5
Index to subsequent chapters
Every object registered in this chapter has a unique landing point in the main text; the
index is as follows, for backtracking while reading.
The definitions of the paradigm and the tools (filtration, completion, the cokernel
formula (4), the three-step reduction of lim
←−
1) are in Chapter 3; the completion cokernel
paradigm and the basis of its L4 classification are in Chapter 5; finite-side data insufficiency
and the termination criterion are in Chapter 6; the Betti reduction, the subclass effective
bounds, and the two-channel separation are in Chapter 7; the cardinality dichotomy,
the construction of the non-zero class, and the existence of the uniform bound are in
Chapter 8; the conclusions, calibration records, and residual open-ledger items are in
Chapter 9. The frozen definitions of the notation (F, LN, bAL, j, IN, SN, bq, cq) are in
the symbol table of Appendix 9.4.1; the criteria for the independence of decision logic and
the classification of correction records are in the machine-check appendix of Appendix
9.4.1; the item-by-item annotation of literature dependence is in Appendix 9.4.1. The
closure-scale table of Section 4.2 in this chapter, the open-ledger small table of Chapter 9,
and Appendix 9.4.1.1 use the same five-tier definition; the three registrations are mirrors
of one another and carry no independent evidential weight. The debt list of Section 4.6 in
this chapter, Subsection 8.5.4, and Section 9.2 are three mirrors of the same debt list, and
likewise carry no independent evidential weight.
Finally, one discipline of this chapter itself is frozen: the entire content of this chapter
is registration, indexing, and the freezing of conventions, and contains no new proof, no
new reading, and no new claim. Wherever a tension arises between this chapter and
another chapter, the theorem statements and proofs of the other chapter prevail; this
chapter is responsible only for ensuring that the reader can return to the same coordinate
system at any point.
4.6
DLVP four-layer stratification map and meta-framework
debt registration
This subsection executes the internal meta-framework stratification check of the manuscript,
mapping all assertions of the paper onto the four layers — F0 meta-framework layer, F1
structure layer, F2 derivation layer, F3 instance layer — and establishes the pending
18

machine-check debt registration. There are three internal constraints: first, checkable
assertions at the F3 instance layer must complete independent recomputation; assertions
that cannot be machine-checked must not be marked as “machine verification completed”,
are recorded as pending machine-check debts, and undergo no deletion, only explicit
registration. Second, the gap-handling discipline: for a CRG-type sufficiency gap, priority
is given to claim downgrade plus explicit extraction of premises; masking the gap by
piling up excessive auxiliary patches is forbidden. Third, wherever a debt appears in
multiple places, the registrations at all places must be word-for-word identical, and any
modification at one location is synchronised to the remaining locations. This subsection
introduces no external audit source; all statements are derivations of the manuscript’s
own meta-framework closed-loop check.
4.6.1
Stratification map of all assertions of the paper
F0 (meta-framework layer): Statements 4.1.1, 4.2.1, 4.3.1, 4.4.1, 4.6.2; the whole F-i/Fv evidence discipline of this paper; the five-tier definition of the closure scale. This
layer executes bootstrap self-checks: information conservation, computability self-check,
self-referential closure, re-embedding consistency; it does not rely on numerical instance
verification.
F1 (structure layer): all commutative diagrams of Chapter 3, isomorphisms of inverse
systems, short exact sequence constructions, the categorical properties of the ambient
map j; the object–morphism settings of the nine theorems in Chapters 5–8. The check
mode of this layer is equation-level verification of the commutativity of the diagrams, with
no floating-point noise and no dependence on samples.
F2 (derivation layer): all proof chains of the nine theorems; the Baire category argument,
the CRT argument, the Smith-chain compatibility argument, the two-step argument of
Hardt triviality and cell decomposition; the parts that invoke external literature theorems
as derivation premises. The audit focus of this layer is the absence of circular argument,
the absence of surreptitious premise substitution, and premise explicitness.
F3 (instance layer): all machine-check readings G1–G12; the finite-truncation samples
of the individual towers, the samples of compatible families of modular inverses; all finite
arithmetic computations. This layer executes a three-step procedure: assertion listification,
independent recomputation, and construction-validity check.
Meaning preserved: the four-layer map enables every assertion to be located to “what
level of verification it requires”. / Easily misread as: F3 is “the least important layer”;
in fact F3 is the only layer on which a machine certificate can be obtained, and its
recomputability is precisely the credential of the honesty of the other three layers.
4.6.2
Definition and registration rules of pending machine-check debts
Pending machine-check debt: an assertion whose statement logic holds and whose argument
is complete at the text level, but which, limited by computational-model capability, cannot
be covered by finite-instance machine checks. A pending machine-check debt is not an
error and does not invalidate the proof; it records only that the assertion has not yet
obtained a machine certificate.
There are four registration rules:
First, pending machine-check debts may only register F2/F0-layer assertions; checkable
assertions at the F3 layer are not allowed to be recorded as debts and must complete
recomputation.
19

Second, pending machine-check debts must not be used to exempt the F-i/F-v discipline;
F-v readings can forever only serve as corroboration, and the existence of a debt does not
promote any reading.
Third, every debt specifies three items — debt source, gap type, discharge path — and
is registered at multiple mirrored locations: Section 4.6 of this chapter, Subsection 8.5.4,
and the calibration record of Section 9.2 of Chapter 9.
Fourth, the patch-inflation constraint: for the same sufficiency gap, the auxiliary
lemmas and transitional constructions newly added inside this paper are allowed at most
P11 = 3; beyond that, no further patches are stacked, and instead the theorem claim is
directly downgraded and all premises are extracted.
4.6.3
Initial list of current pending machine-check debts (mirror copy 1)
Debt D01: the infinite-object level of the completion-level isomorphism lim
←−
1(LN, ι) ∼=
coker(j) of Theorem 1; the finite truncations have been recomputed by machine check,
and the infinite completion level has no machine-verification certificate. Gap type: F2
layer, infinite object. Discharge path: line-by-line verification of the proof chain in a
formal proof assistant (Lean), with focus on the substitution in the specialisation of the
Weibel formula and the cofinality step.
Debt D02: Theorem 7 (iv), “countably infinite intermediate states do not occur”; the
argument relies on profinite topology plus Baire category, and finite samples cannot exhaust
the infinite topological cases. Gap type: CRG sufficiency gap; the claim downgrade has
already been executed and all premises have been extracted (N-indexed, full rank, bAL an
infinite Hausdorff profinite group); discharge path: reproduce the complete cardinality
dichotomy argument under a formalised topology library.
Debt D03: Theorem 9, existence of the uniform bound under a general o-minimal
structure; only the subclasses admit explicit effective bounds, and the general existence
has no machine verification. Gap type: F2 layer. Discharge path: reproduce the two steps
of Hardt triviality and cell decomposition in a formalised o-minimal theory library, and
verify the derivation of “supt cq(t) < ∞”.
Meaning preserved: the debt list is part of the manuscript’s own honesty boundary,
not a defect list. / Easily misread as: registering a debt is equivalent to doubting the
proof of the corresponding theorem; the registration records only “no machine certificate
obtained yet”, and the textual proof chain is self-contained as a complete argument by
the F-i standard.
5
Theorem One: The Completion–Cokernel Normal
Form (L4)
This chapter states the main theorem on the algebraic side of the present paper: the first
derived limit of any full-rank mixed tower is naturally isomorphic to the cokernel of a
completion. The normal form consists of three parts: the standard components (the Smith
elementary divisor sequence of a decreasing filtration by sublattices, together with the
Hausdorff completion group), the ambient map j, and the decomposition chain (reduction
of a mixed tower to a free tower, of a free tower to a filtered tower, and of a filtered tower
to a completion cokernel). The chapter also addresses three issues of calibration: the
compatibility of the Smith factor sequence as the index varies, the categorical distinction
20

between the ambient map j and the tower-level morphisms ψN, and the definition of the
L4 grade in comparison with the lower levels.
5.1
Statement and compatibility of the standard components
The preliminary notation follows Chapter 3: F = Zr, a full-rank filtration F = L0 ⊇L1 ⊇
L2 ⊇· · · , indices IN = [F : LN], completion bAL = lim
←−N F/LN, ambient map j : F →bAL
defined by j(x) = (x mod LN)N, and ker j = T
N LN.
Before stating the main theorem, we freeze one compatibility fact for the standard
components, which is the premise for the legitimate existence of the “Smith chain” as an
invariant.
Statement 5.1.1 (divisibility compatibility of the Smith factor sequence). Let (LN) be a
decreasing filtration of Zr by full-rank sublattices, and let
d1(N) | · · · | dr(N)
be the Smith elementary divisors of LN, with IN = Q
i di(N). First, IN is nondecreasing
in N, because
[F : LN] = [F : LN+1] [LN : LN+1]
and the second factor is an integer ≥1. Second, there is a fixed basis of F such that, for
every N,
LN =
M
i
di(N)Z ei
and
di(N) | di(N + 1)
for all i and N. The second assertion follows from the simultaneous basis theorem for
chains of sublattices: for K ⊆L ⊆F with [F : K] finite, there is a basis e1, . . . , er of F
such that
L =
M
i
diZei,
K =
M
i
εiZei,
di | εi;
applying this successively to the chain L0 ⊇L1 ⊇· · · gives the claim. Consequently,
(di(N))N,i forms a termwise-divisible “compatible Smith chain”, rather than a collection of
mutually unrelated Smith pairs computed level by level.
Preserved consequence: the sequence of Smith elementary divisors is stable as a
standard component and becomes termwise coarser monotonically with the index.
Easy
to misread as: Smith pairs computed level by level from arbitrarily chosen bases are
automatically compatible; in fact compatibility depends on the structure of the chain of
sublattices, and level-by-level computation in arbitrary bases may appear incompatible.
Lemma 3.6 of Chapter 3 supplies both a p-adic counting corroboration and the latticestructure main proof of the same conclusion. The two calibrations agree and do not
constitute two independent theorems.
Theorem 1 (Completion–cokernel normal form for the first derived limit of mixed towers
(L4)). Let {AN, ρ(N, M)} be an inverse system indexed over N, where each AN is a finitely
generated abelian group with decomposition
AN ∼= FN ⊕TN,
21

FN ∼= Zr is free, TN is finite, and every transition map α(N, M) : Zr →Zr between free
components is full rank (injective with finite cokernel). The torsion subgroups TN ⊂AN
are preserved under the homomorphisms, so the short exact sequence
0 →T• →A• →F• →0
exists canonically and does not depend on any choice of splitting. Put
LN = im α(0, N) ⊆F,
bAL = lim
←−
N
F/LN,
and let j : F →bAL be the natural map. Then there is a natural isomorphism
lim
←−
1 A• ∼= coker

j : F →bAL

.
(1)
The standard components are the compatible Smith elementary divisor chain
d1(N) | · · · | dr(N)
of the decreasing full-rank filtration (LN) (Statement 5.1.1), together with the completion
group bAL and the ambient map j. The morphisms form two layers: at the tower level,
composition of inclusion and reduction gives the inverse-system morphism
ψN : LN ,→F →F/LN;
at the ambient level, j : L0 = F →bAL is the canonical map to the ambient group of the
filtration. The decomposition is
lim
←−
1 A• ∼= lim
←−
1 F• ∼= lim
←−
1(LN, ι) ∼= coker(j),
natural throughout and independent of the choice of splitting.
Preserved consequence: the first derived limit of any full-rank mixed tower is completely
determined by the filtration of its free component and the completion of that filtration;
the torsion component does not enter the cokernel structure.
Easy to misread as: the
isomorphism depends on a choice of splitting AN ∼= FN ⊕TN; in fact the short exact
sequence is canonical, and the decomposition is independent of the splitting.
5.2
Proof
Proof. Step 1 (Reduction to the free tower). Consider the short exact sequence of
inverse systems
0 →T• →A• →F• →0.
For towers indexed over N, the derived functors satisfy lim
←−
n = 0 for n ≥2. The long exact
sequence therefore gives the segment
lim
←−
1 T• →lim
←−
1 A• →lim
←−
1 F• →0,
whose left-hand predecessor is the connecting map
lim
←−F• →lim
←−
1 T•.
22

Mixed tower
AN ∼= FN ⊕TN
Free filtration
LN = im α(0, N)
Completion
ˆAL
= lim
←−N F/LN
Cokernel
lim
←−
1 A•
= coker(j)
F = Zr
Smith chain d1(N) | · · · | dr(N),
termwise compatible
drop TN
lim
←−
1 T = 0
lim
←−N
j
quotient by j(F)
Figure 1: The three-step reduction behind Theorem 1. The torsion component is removed
first, because lim
←−
1 of a tower of finite groups vanishes (blue); the free tower is then read
through its decreasing full-rank filtration, whose compatible Smith chain is the only
standard component that survives (blue, with its compatibility noted below); passing to
the inverse limit produces the ambient completion ˆAL = lim
←−N F/LN and its ambient map
j (amber). The first derived limit is the cokernel of that single map (green). Neither
the choice of splitting AN ∼= FN ⊕TN nor the concrete basis used to compute the Smith
factors enters the last box.
The torsion tower T• is termwise finite, and every termwise-finite tower satisfies the
Mittag–Leffler condition, since its image chain stabilises at each term itself. The first
derived limit of an N-indexed tower satisfying the Mittag–Leffler condition is zero. Hence
lim
←−
1 T• = 0, and the exact sequence reduces to the isomorphism
lim
←−
1 A• ∼= lim
←−
1 F•.
Only the termwise finiteness of the TN is used here; no uniform upper bound on torsion
length is required, since unbounded length does not affect the termwise Mittag–Leffler
property. It is also necessary to note the boundary of this step: the full-rank condition
ensures that the transition maps of the quotient system F• remain full rank; otherwise
the short exact sequence is not closed at the level of inverse systems.
Step 2 (From the free tower to the filtered tower). For each N, the map
α(0, N) : F →LN
is a group isomorphism onto the image of an injective full-rank map. The composition law
ρ(0, M) = ρ(N, M) ◦ρ(0, N)
(M ≥N)
gives im α(0, M) ⊆im α(0, N), so (LN) is indeed a decreasing full-rank filtration. The
family α(0, N) commutes with the inclusion ιN,N+1 : LN+1 ,→LN:
α(0, N) = ιN,N+1 ◦α(0, N + 1),
because both sides are the restriction of ρ(0, N) to the free component. Therefore the
family (α(0, N))N gives an isomorphism of inverse systems
(F, α) ∼= (LN, ι).
23

An isomorphism of inverse systems induces an isomorphism on first derived limits, and
hence
lim
←−
1 F• ∼= lim
←−
1(LN, ι).
Step 3 (From the filtered tower to the completion cokernel). Apply the
completion–cokernel formula to the filtration (LN). This is the standard result in Weibel’s
An Introduction to Homological Algebra, §3.5: if (Gn) is a decreasing filtration of an
abelian group G and bG = lim
←−n G/Gn is its Hausdorff completion, then
lim
←−
1 Gn ∼= coker(G →bG).
Substituting G = F gives
lim
←−
1(LN, ι) ∼= coker

j : F →bAL

.
This formula is the only external input in the present step, and the present paper does
not claim it as an independent proof.
Step 4 (Naturality and stratification of the morphisms). Two extremely
confusable maps must be distinguished strictly. First, the tower-level morphism
ψN : LN →F/LN
is induced by inclusion followed by reduction. It is a morphism of inverse systems
(LN, ι) →(F/LN, proj),
since
projN+1 ◦ψN+1(x) = x mod LN = ψN ◦ι(x)
follows immediately from LN+1 ⊆LN. Second, the ambient map j : F →bAL is not
a morphism of any quotient tower, but the canonical map to the ambient group of
the filtration; it enters as an input of the completion–cokernel formula. Two standard
confusions must be excluded. Writing j as a morphism of the free tower (F, α) is a category
error, because its target bAL is not an object of that inverse system. Taking the literal
definition jN = α(0, N) mod LN gives the zero map, because the image of α(0, N) lies
entirely inside LN and is therefore identically zero after reduction. This is exactly the root
reason why the ambient map j and the tower-level morphisms ψN must be distinguished:
the former carries the embedding information at the completion level, while the latter
degenerates at every level. Both level isomorphisms, the derived isomorphism of Step
1 and the system isomorphism of Step 2, are natural; they depend neither on a matrix
representation of α nor on a choice of splitting. This completes the proof.
5.3
Consistency test in the diagonal case
The normal form must reduce, on diagonal towers, to the known closed-form quotient.
This is the minimum requirement for testing its correctness.
Statement 5.3.1 (diagonal-tower reduction). Let
α(N, M) = diag
 dM−N
1
, . . . , dM−N
r

,
di ≥2.
24

Then
LN =
M
i
dN
i Z,
bAL = lim
←−
N
M
i
Z/dN
i Z =
Y
i
Zdi,
where the last product is the direct product of the di-adic completions, by the Chinese
remainder theorem and the fact that inverse limits commute with finite direct sums. The
map
j : Zr →
Y
i
Zdi
is the diagonal embedding, taking the ith coordinate to the di-adic expansion. Hence
coker(j) =
 Y
i
Zdi
!

Zr.
Theorem 1 therefore gives
lim
←−
1 A• ∼=
 Y
i
Zdi
!

Zr,
in exact agreement with the direct computation for the diagonal tower. The normal form
is thus a generalisation rather than a new departure.
Preserved consequence: the new normal form reproduces the known closed form exactly
on the diagonal special case, and that special case contains no component in conflict with
the new statement.
Easy to misread as: the diagonal closed form independently proves
the normal form; in fact the special case serves only as a consistency test, while the proof
of the general case is given in Section 5.2.
On the machine-check side (the machine check of the present paper; internal verification)
[measured]: G1 checks the orders of finite quotients by the dual-path method at the
diagonal parameters (d, K) ∈{2, 3, 6} × {4, 8, 12}, with agreement 9/9 and sample
612 = 2176782336. G2 checks Smith invariants by the dual-path method for the coprime
pairs (a, b) ∈{(2, 3), (2, 9), (4, 9), (6, 35)} at K = 6, with agreement 4/4 and sample
(2, 3) →(1, 46656).
These two readings cover only the finite-truncation side of the
completion; the cokernel isomorphism at the completion level itself has no reading coverage
and is borne independently by the proof in Section 5.2. Readings are evidence, not
theorems.
5.4
Basis for the L4 grade and comparison with the levels
Finally, the chapter gives the complete basis for the L4 grade and freezes the comparison
definition for level determination, so that the L4 assigned to Theorem 1 can be checked
horizontally against the L3 grades in the other chapters.
Statement 5.4.1 (quick reference for the determination of L-levels). L4 denotes a
paradigm statement for which all three components are complete: the structural statement
is specific (it gives the isomorphism type and the explicit components), the morphisms
are explicit (the morphisms at each layer and the category to which they belong are
identified), and a decomposition is given (the complete reduction chain from the original
object to the normal-form object is supplied); moreover, once the paradigm holds, it
automatically produces a family of corollaries. L3 denotes a statement with a definite
structural conclusion in which at least one of the three components is incomplete, for
25

example a merely negative conclusion or a reduction chain that borrows another theorem.
L2 denotes only a vanishing criterion (whether the object is zero, or whether an index is
bounded). L1 denotes only a conjectural or problem form. Theorem 1 satisfies all the
requirements of L4: its structural statement is the concrete isomorphism type of coker(j);
its morphism stratification is explicit (ψN belongs to the tower level and j belongs to the
ambient level); and its decomposition chain
lim
←−
1 A ∼= lim
←−
1 F ∼= lim
←−
1(LN, ι) ∼= coker(j)
is given in full. The remaining eight theorems are all L3; their reasons are recorded in the
level-determination master table of Chapter 4 and are not registered again here.
Preserved consequence: the difference between the L4 of Theorem 1 and the L3 of the
remaining theorems has an explicit syntactic criterion and can be checked independently.
Easy to misread as: L4 means that Theorem 1 is “more important” than the other theorems;
the level measures only the information content of the form of the statement, not the
difficulty of the proof or the mathematical value.
Statement 5.4.2 (preview of the corollary flow). Once the normal form holds, the
following corollaries flow automatically and no longer depend on the special construction
of mixed towers. First, lim
←−
1 = 0 if and only if j is surjective, and equivalently if and only
if the filtration terminates (termination criterion; Chapter 6). Second, the cardinality
of the cokernel takes only the two values finite or continuum, with the discriminator
being whether the filtration terminates; this dichotomy holds under the full-rank profinite
premise (Theorem Seven, Chapter 8). Third, there is a torsion/free two-channel separation:
the order information of the torsion component does not produce a first derived limit
(Theorem Six, Chapter 7). The proofs of these corollaries are distributed among the
corresponding chapters, but their existence is guaranteed by the three-component structure
of the present normal form.
Preserved consequence: Theorem 1 is the common source of all subsequent structural
results on the algebraic side.
Easy to misread as: the later theorems hold independently
and merely cite Theorem 1 for decoration; in fact the forms of their statements are
determined directly by the three components of the normal form.
5.5
Boundaries and discipline
Three boundaries are frozen simultaneously. First, Theorem 1 does not give a complete
isomorphism classification of the cokernel groups for general families of nondiagonal
integral matrices: the normal form states what determines the object (the filtration
together with the completion embedding), not how to compute it completely (a complete
list of isomorphism types); the latter is registered as a residual open-ledger item. Second,
the premises of the normal form cannot be omitted: the full-rank condition is the
foundation on which (LN) becomes a full-rank filtration and bAL becomes a profinite group.
If rank deficit is allowed, the completion is no longer a profinite group, the applicable form
of the cokernel formula changes, and the present paper makes no extrapolation. Third,
all machine-check numerical values are registered as internal-verification readings of the
machine check of the present paper; they testify only on the finite-truncation side and do
not enter, in any form, the statement of the theorem itself.
26

6
Theorems Two and Three: Insufficiency of Finite
Data and the Termination Criterion
This chapter gives two companion results on the algebraic side. Theorem Two is a
boundary statement: there exists a pair of non-diagonal towers whose index sequences and
layerwise finite quotient isomorphism types are completely identical, while their completion
embedding data differ. Consequently, no invariant depending only on finite-side data
suffices to determine the Smith chain and the embedding. The chapter also verifies the
group structures of the cokernels of the two towers and makes explicit that this example
does not constitute a witness to distinct lim1 groups. Theorem Three is a termination
criterion: the completion embedding j is surjective if and only if the filtration terminates.
It connects the normal form (Theorem One in Chapter 5) to the vanishing criterion,
so that the structural description of lim1 replaces a bare zero test. The two theorems
share the filtration–completion language but play different roles: Theorem Two marks the
capability boundary of invariants, while Theorem Three translates the criterion into a
topological form.
6.1
Theorem Two: Insufficiency of Finite-Side Data
Theorem 2 (Insufficiency of finite-side data, L3). Let two full-rank N-indexed free towers
be given by diagonal transition maps: tower A has
αA(N, M) = diag(6M−N, 1),
while tower B has
αB(N, M) = diag(2M−N, 3M−N).
Write their filtrations as
L(A)
K
= 6KZ ⊕Z,
L(B)
K
= 2KZ ⊕3KZ.
Then, for every K ≥1:
1. the filtration indices at level K agree:
I(A)
K
= I(B)
K
= 6K;
2. the finite quotients at level K are isomorphic:
F/L(A)
K
∼= F/L(B)
K
∼= Z/6KZ;
3. the class orders of the standard basis images differ: in tower A they are (6K, 1),
whereas in tower B they are (2K, 3K). The convention is fixed as the class orders
in the level-K finite quotient F/LK; if read as orders in bAL, then, since bAL is
torsion-free, all of them are infinite and the distinguishing power is lost (see the
proof);
4. consequently, the index sequence and the layerwise isomorphism types of the finite
quotients do not suffice to determine the compatible Smith chain and the ambient
embedding data j; the structural normal form must retain the pair ( bAL, j). This
example does not assert that the two towers have non-isomorphic lim1 groups: their
cokernels are isomorphic (see the proof). Thus (iv) is a no-go theorem for the
insufficiency of finite-side data, not a witness to distinct lim1 groups.
27

Meaning preserved: the capability boundary of finite-side invariants is pinned down by
an explicit pair of towers, and the item “embedding data” among the three components of
the normal form cannot be omitted. Possible misreading: this example provides two towers
with non-isomorphic lim1 groups. In fact, the cokernels of the two towers are isomorphic;
what is witnessed is only the insufficiency of finite data.
Proof. (i) This is elementary:
I(A)
K
= 6K · 1 = 6K,
I(B)
K
= 2K · 3K = 6K.
(ii) The quotient for tower A is
Z/6KZ ⊕Z/Z ∼= Z/6KZ,
while the quotient for tower B is
Z/2KZ ⊕Z/3KZ ∼= Z/6KZ
by the Chinese remainder theorem, since 2K and 3K are coprime. The two quotients are
even both cyclic, and both Smith pairs are (1, 6K).
(iii) The class orders are computed directly. In tower A, the class of e1 = (1, 0) has
order 6K, while the class of e2 = (0, 1) has order 1, because the second component is
entirely absorbed by the Z-component of LK. In tower B, the class of e1 has order 2K,
and the class of e2 has order 3K. Clarification of the convention: bAL is a profinite group
in which every element has order either a prime power or infinity, while the image of j
is dense in every coordinate direction; hence the elements of the image are all of infinite
order in bAL. Thus all distinction occurs at the finite quotient level, and the convention
used in (iii) cannot be changed.
(iv) By (i) and (ii), the finite-side data are completely identical, whereas the standardbasis embedding data in (iii) differ. It follows that finite-side data do not suffice to recover
j; the completion-level pair must be retained.
Cokernel verification (essential, and frequently misstated). We have
bAA = Z6 × 0,
jA(x, y) = (the 6-adic expansion of x, 0),
so
cokerA ∼= Z6/Z.
On the other hand,
bAB = Z2 × Z3,
jB(x, y) = (the 2-adic expansion of x, the 3-adic expansion of y).
The two coordinates are independent, so jB is injective and jB(Z2) = Z × Z, giving
cokerB = (Z2 × Z3)/(Z × Z).
By the Chinese remainder theorem,
Z2 × Z3 ∼= Z6.
Under this isomorphism, the elements (1, 0) and (0, 1) correspond respectively to the
6-adic expansions of the integers 3 and 4. Their integer span contains 4 −3 = 1, so the
image jB(Z2) is exactly the dense integer subgroup Z ⊂Z6. Hence
cokerB ∼= Z6/Z ∼= cokerA .
28

This group is a divisible torsion group, isomorphic to the direct sum of two Prüfer groups,
and its cardinality is the continuum. Conclusion: the cokernels of the two towers are
isomorphic as abstract groups; what this example witnesses is that the Smith chain and
the embedding data cannot be recovered from the finite side, not that the lim1 groups are
distinct.
Machine-check support (machine check in this paper, self-certifying) [measured]: G3
performs a dual-path verification at K = 12 of the indices of the two towers, both equal
to 612 = 2176782336, the cyclicity of both finite quotients, and the equality of both Smith
pairs to (1, 612); agreement is 2/2. G4 performs a dual-path verification at K = 8 of the
standard-basis image orders (68, 1) and (28, 38); agreement is 2/2. The readings support
(i), (ii), and (iii), respectively; they are evidence, not theorems. The verification of the
cokernel isomorphism is carried independently by the CRT argument above and is not
covered by a reading.
6.2
Theorem Three: The Termination Criterion
Theorem 3 (Termination criterion, L3). Let (LN) be a full-rank descending filtration of
sublattices of F = Zr, with bAL and j as in the normal form (Chapter 5). Then
j : F −→bAL
is surjective if and only if the filtration terminates, that is, there exists N0 such that
LM = LN0 for all M ≥N0. Equivalently,
lim1(LN, ι) = 0
if and only if (LN) terminates.
Meaning preserved: the vanishing criterion acquires a topological form—surjectivity of
j, termination of the filtration, and vanishing of lim1 are equivalent. Possible misreading:
surjectivity of j is an additional hypothesis. In fact, it is an equivalent translation of
filtration stability and can be tested directly from the index sequence.
Proof. First record the kernel:
x ∈ker j
⇐⇒
x = 0 in every F/LN
⇐⇒
x ∈
\
N
LN.
(⇐) Suppose the filtration terminates at LN0. Then the inverse system (F/LN) is
constant from N0 onward, and
bAL = lim
←−F/LN = F/LN0
is a finite group. Thus j is exactly the quotient map
F −→F/LN0,
which is surjective. By the completion cokernel formula (the standard result cited in
Chapter 5),
lim1(LN, ι) ∼= coker(j) = 0.
29

(⇒) Suppose j is surjective. First state the key structural fact: if the filtration does
not terminate, then bAL is an infinite profinite group of cardinality the continuum. The
argument has three steps.
Step one: bAL is not discrete. The completion
bAL = lim
←−F/LN
carries the limit topology. If it were discrete, then the singleton {0} would be open. By
the definition of the limit topology, there would exist N and a subset U ⊂F/LN such
that
π−1
N (U) = {0}.
But πN is a surjective homomorphism, so U = {0} and ker πN = {0}. Hence
bAL ∼= F/LN
would be finite, contradicting the infinitude of bAL. Equivalently, every projection bAL →
F/LN of an infinite profinite group must have infinite fibres; otherwise bAL would be
covered by finitely many finite fibres and would itself be finite. Therefore bAL has no
isolated points.
Step two: a compact Hausdorff space without isolated points contains a Cantor set.
Every compact Hausdorff space is a Baire space, since compact Hausdorff spaces satisfy the
Baire category theorem. If such a space has no isolated points, then the usual construction
of nested bisected neighbourhoods—recursively choosing two disjoint nonempty closed
subsets along metric balls under a compatible complete metric—embeds a continuous
image of the Cantor set {0, 1}N. That image is a continuous bijection from a compact
space to a Hausdorff space, hence a homeomorphism.
Step three: cardinality. Since bAL contains a Cantor set, its cardinality is at least the
continuum. On the other hand, bAL is an inverse limit of countably many finite sets, so
| bAL| ≤
Y
N
|F/LN| ≤ℵℵ0
0 ,
which equals the continuum. Together, the cardinality is exactly the continuum.
Returning to the main argument, suppose j is surjective. Then
bAL ∼= F/ ker j = F
 \
N
LN.
The right-hand side is a quotient of a finitely generated abelian group and is therefore
at most countable, whereas the left-hand side, if infinite, has cardinality the continuum.
This is a contradiction. Hence bAL is finite, so the indices
IN = [F : LN]
are bounded. A bounded chain of indices for full-rank sublattices must stabilize: every
strictly descending step multiplies the index by at least 2, so an unbounded strictly
descending chain would force IN →∞. Therefore the filtration terminates.
Condition check: none of the three hypotheses can be omitted. Full rank ensures
that IN is finite, that bAL is profinite, and that the cardinality argument is valid. If rank
deficiency is allowed, T LN may be a subgroup of lower rank, and surjectivity of j no longer
30

corresponds to termination of the filtration. The index-multiplication property under
N-indexing and full rank supplies the key step “bounded implies stable”; a general filtration
of subgroups has no such property. The Baire argument depends on the compact Hausdorff
topological group structure, in particular its homogeneity, and cannot be replaced by
an arbitrary countable compact Hausdorff space: countable non-homogeneous compact
Hausdorff spaces exist, but no countable infinite Hausdorff topological group exists.
Machine-check support (machine check in this paper, self-certifying) [measured]: G5
performs a dual-path verification at K = 4/8/12. For the non-terminating filtration
LN = 2NZ, the truncated quotient orders are 16/256/4096, strictly increasing; for the
stable filtration LN = 2Z, the truncated quotient is constantly 2. Agreement is 3/3.
The readings support the finite-side form of direction (⇒) used above, namely that
non-termination forces unbounded truncated orders; they are evidence, not a theorem.
6.3
The Position of the Two Theorems
Statement 6.3.1 (Connection with the framework). Theorem Three reconnects the
cokernel object of the Chapter 5 normal form to the vanishing criterion: lim1 = 0 used
to be the only form of the criterion, and Theorem Three shows that it is exactly “j is
surjective” and “the filtration terminates”; both are intrinsic properties of the filtration
itself and do not depend on the construction details of the completion. Theorem Two, by
contrast, gives the negative boundary: even if the index sequence and all isomorphism
types of the finite quotients are packaged together as finite-side data, they still do not
suffice to recover the Smith chain and the embedding. Thus none of the three components
of the normal form can be omitted. Together, the two theorems delimit the following
situation: the positively accessible structural information has the pair ( bAL, j) as its
complete carrier, and the zero criterion on it reduces to filtration stability.
Meaning preserved: the algebraic-side open-ledger scale is located precisely at the
reading “the criterion is closed, the normal form is given, and a complete classification is
not given”. Possible misreading: the failure of finite-side data means that no practical
invariant exists at all. In fact, the pair ( bAL, j) is explicitly constructible; the failure occurs
only when one refuses to use the completion.
7
Theorems Four, Five and Six: Reduction of Effective
Betti Bounds, the Positive Bound, and Two-Channel
Separation
This chapter treats the main body of the geometric-side open ledger. The three theorems
have a clear division of labour. Theorem Four reduces the uniform effective bound on
the Betti function of a definable family to a bound on triangulated cell counts; it is a
reduction channel independent of any specific structure. Theorem Five gives explicit
positive bounds within the semialgebraic and the semi-Pfaffian / sub-Pfaffian subclasses,
and draws two boundaries: that of general polynomially bounded structures and that
of real exponential structures. Theorem Six returns to the algebraic side and gives the
torsion / free two-channel separation, showing that finite-side order information itself
carries no channel discrimination power. Together the three theorems split the open ledger
31

into three levels: “reduction closed, subclass effectiveness closed, general effectiveness left
on the ledger”.
7.1
Betti reduction to cell counting
Theorem 4 (Betti reduction, L3). Let {XN} be a definable filtered family in some ominimal structure, with q ≥0 fixed. Write the q-th homology group as Hq(XN; Z) ∼=
Zbq(N) ⊕Tq(N), where bq(N) is the free rank and Tq(N) the torsion part. Suppose the
family carries a uniform triangulation, with q-th chain group Cq(XN) ∼= Zcq(N), cq(N) the
number of q-dimensional cells. Then:
(i) bq(N) ≤cq(N) for all N;
(ii) if there is a definable function B such that cq(N) ≤B(N) for all N, then bq(N) ≤
B(N). That is, a uniform effective bound for bq reduces completely to a uniform
effective bound for cq, and the reduction itself is effective;
(iii) the reduction chain is decidable on integer matrices: bq(N) = rank Cq −rank ∂q −
rank ∂q+1. Here ∂q : Cq →Cq−1 is the q-th boundary homomorphism, rank ∂q is
the rank of its boundary matrix over the integers (or the rationals; the two ranks
coincide), and rank Cq = cq. This is the formula rank Hq = cq −rank ∂q −rank ∂q+1:
the first term is the kernel dimension, the second the image dimension, and the
torsion component Tq(N) does not participate in the free rank.
Meaning preserved: the entire difficulty of the effective-bound problem is compressed
onto bounds for the cell-counting function cq, and the compression loses no information
and is mechanically executable. / Easily misread as: the bound for bq is the bound for
cq; in fact (i) is in general a strict inequality, and the reduction supplies an upper-bound
channel rather than an equality.
Proof. (i) Hq = ker ∂q/ im ∂q+1 is a subquotient of the free abelian group Cq. Free rank
does not increase under taking subgroups or quotients: the free rank of a subgroup does
not exceed that of the ambient group, and the free rank of a quotient does not exceed
that of the original group. Hence bq = rank Hq ≤rank Cq = cq. (ii) follows from (i) and
transitivity of ≤. (iii) By the rank–nullity theorem, rank ker ∂q = cq −rank ∂q; moreover
Hq = ker ∂q/ im ∂q+1 with im ∂q+1 ⊆ker ∂q, so rank Hq = rank ker ∂q −rank im ∂q+1. The
torsion component does not affect the free rank because its contribution to rationalisation
is zero. The integer rank is computed by exact rational elimination (Fraction type), with
no floating-point error.
Positioning of the reduction: Theorem Four itself supplies no bound on cq; it merely
moves the problem elsewhere. The value of moving the problem is that the destination
already has mature bounds in the literature — this is precisely the content of Theorem
Five.
Machine-check support (machine check of this paper, self-certifying) [measured]: G8
double-path checks on six circle-sampled Vietoris–Rips samples (n, k) in (6, 1), (8, 1),
(10, 1), (12, 1), (7, 2), (9, 2) that b1 ≤ker ∂1 ≤cell count holds sample by sample; sample
(7, 2) yields ker ∂1 = 8, with 6/6 agreement. The reading is evidence, not a theorem, and
covers only the explicit-sample side of q = 1.
32

7.2
Positive bounds in subclasses with effective bounds
Theorem 5 (Positive bound in subclasses with effective bounds, L3). Let {Xt}t∈T be a
family defined by s polynomials of degree at most d in an ambient space of dimension k,
with q fixed.
(i) If the family is semialgebraic, there is an explicit uniform bound B(s, d, k, q) depending only on (s, d, k, q) such that supt bq(Xt) ≤B; (O(sd))k is its coarse bound
shape. When the variety dimension k′ < k is known, a refined variant of the shape
  s
k′

(O(d))k′ may be used instead. The two do not contradict each other: the coarse
bound holds uniformly for all (s, d, k) and uses no dimension information, while the
refined variant uses the actual dimension and is tighter when k′ < k. Through the
reduction of Theorem Four, both bounds can be read as corollaries of cell-counting
bounds.
(ii) If the family is semi-Pfaffian or sub-Pfaffian, then, with Pfaffian complexity (chain
order, degree, number of variables) as input, supt bq(Xt) is uniformly controlled by a
function of singly exponential type; this likewise reads, through Theorem Four, as a
corollary of a cell-counting bound.
(iii) The bounds above take definitional complexity as their sole input, hence are uniform
in the parameter t; but the conclusion is strictly limited to the subclasses listed in (i)
and (ii) and does not extend to general polynomially bounded o-minimal structures.
Meaning preserved: within the two explicitly delineated subclasses, uniform effective
Betti bounds exist, are computable, and closed forms are already available in the literature.
/ Easily misread as: all polynomially bounded o-minimal structures enjoy bounds of (sd)k
type; in fact polynomial boundedness only excludes exponential growth and by itself
provides no effective control of cell complexity.
Proof. The bound in (i) is the uniform semialgebraic Betti bound of Basu–Pollack–Roy,
which gives both the coarse (sd)k shape and the refined shape using the variety dimension
k′; the bounds in both papers take (s, d, k) (or (s, d, k′)) as input, hence are uniform in
the parameter. Combining with bq ≤cq from Theorem Four (i) yields the reduced reading.
The bound in (ii) is the singly exponential homology bound of Gabrielov–Vorobjov for
semi-Pfaffian / sub-Pfaffian sets. In (iii), the source of uniformity is the same as in (i) and
(ii); the restriction of scope is essential: cell decomposition for restricted analytic structures
(polynomially bounded, not semialgebraic) requires additional effective complexity control,
which the polynomial boundedness axiom itself does not supply.
Boundary statement (tightened paraphrase, following the abstract-level wording of the
cited literature). Berarducci and Servi prove: if in a structure the number of connected
components of quantifier-free definable sets admits a uniform and computable bound,
then all definable sets admit uniform computable bounds and the structure is effectively
o-minimal; the paper also concludes that expansions by Pfaffian functions satisfy this
premise. We paraphrase here at the abstract level of the original and do not write
corollary-level facts as direct statements of the original. On this basis, the effective-bound
problem for general o-minimal structures and for real exponential structures borders on
the effectiveisation of Wilkie’s theorem: the real exponential structure is not polynomially
bounded, and whether its general effective bounds admit a computable form remains open
33

to this day; this paper registers it faithfully as a residual open ledger and does not pass it
off as solved.
Machine-check support (machine check of this paper, self-certifying) [measured]:
G6 double-path checks on six circle-sampled VR samples that the first Betti number
b1 ∈{0, 1} agrees with the b1 ≤1 bound of Adamaszek–Adams, 6/6; G7 double-path
checks at complexity parameters (s, d, k) = (2, 1, 2), with the coarse bound (sd)k = 4, that
all six samples hit, 6/6. The two groups of readings cover only explicit samples of the
semialgebraic subclass and are not extrapolated to broader premises of the theorem; they
are evidence, not theorems.
7.3
Two-channel separation
Theorem 6 (Two-channel separation, L3). For any prime p and K ≥1, the torsion
tower Z/pK (termwise of finite length) has order pK, the same as the index pK of the
free-tower filtration pKZ ⊂Z; yet the torsion tower has lim
←−
1 = 0 (termwise finite length
implies the Mittag–Leffler condition), while the free tower has lim
←−
1 ∼= Zp/Z̸ = 0 (a direct
corollary of the diagonal retreat and the termination criterion of Chapter 5: the indices
are unbounded, so the filtration does not terminate, so j is not surjective, so the cokernel
is non-zero). Therefore finite-side order information carries no channel discrimination
power: structural invariants of lim
←−
1 must distinguish the torsion channel from the free
channel.
Meaning preserved: any function depending only on “how large the K-th layer is” cannot
decide lim
←−
1; the channel label is an independent one-dimensional piece of information. /
Easily misread as: the non-zero lim
←−
1 of the free tower stems from some “non-divisibility
defect”; in fact Zp/Z is a divisible torsion group, and the source of non-vanishing is the
unboundedness of the indices rather than torsion.
Proof. Each term of the torsion tower, Z/pK, has length K, hence finite; an N-indexed
tower that is termwise finite satisfies the Mittag–Leffler condition (the image chain
stabilises), and its lim
←−
1 is zero. The free tower corresponds to the filtration LN = pNZ,
whose index sequence pN is unbounded; by the termination criterion (Theorem Three
of Chapter 6), j is not surjective and coker(j) = Zp/Z is non-zero, given concretely by
the diagonal retreat of Chapter 5. The finite-side numbers of the two sides are both
pK, so any function taking that number as its sole input assumes the same value on the
two towers and cannot separate the channels. Supplementary structural remark: Zp/Z
is a divisible torsion group (isomorphic to the Prüfer group Cp∞), and its non-vanishing
together with the lim
←−
1 = 0 of the torsion tower forms the channel separation; the key to
the separation is not divisibility — the torsion objects on both sides are divisible — but
the unboundedness of the indices on the free side, which produces a non-zero cokernel.
This separation also shows: no matter how large the order of the torsion component, it
contributes nothing to lim
←−
1; the contribution comes only from the filtration growth of the
free component.
Machine-check support (machine check of this paper, self-certifying) [measured]: G9
double-path checks on p ∈{2, 3, 5}, K ∈{4, 8, 12} that the torsion-tower order and the
free-tower index both equal pK, with 9/9 agreement. The reading supports the “equal
finite-side order” sub-proposition and is evidence, not a theorem; the channel-separation
verdict is borne by the proof via the ML property and the termination criterion.
34

7.4
Mutual position and boundaries of the three theorems
Statement 7.4.1 (the three-level split of the geometric-side open ledger). Theorem Four
achieves reduction closure: the effective-bound problem for bq is equivalently the effectivebound problem for cq, and the channel is effective and decidable. Theorem Five achieves
subclass effectiveness closure: within the semialgebraic and the semi-Pfaffian / sub-Pfaffian
subclasses there exist computable explicit bounds, while two explicit boundaries are drawn
— that of general polynomially bounded structures (existence holds, computability not
established) and that of real exponential structures (effectiveness borders on Wilkie’s
effectiveisation). The existence of uniform bounds (without computability) for arbitrary
o-minimal structures is given by Theorem Nine of Chapter 8, forming with this chapter a
progression “existence — reduction — subclass effectiveness”, and the three levels cannot
replace one another.
Meaning preserved: the current state of open ledger three is precisely located at
“reduction complete, subclasses complete, general effectiveness left on the ledger”; there
is no grey zone. / Easily misread as: reduction closure means the problem is essentially
solved; in fact the reduction merely exchanges one problem for another, and the new
problem beyond the subclasses remains open to this day.
Three condition checks. First, the triangulation premise of Theorem Four is an output
of the o-minimal cell decomposition theorem; if the structure is not o-minimal, fibrewise
finiteness may fail and the reduction has no starting point. Second, the explicit bounds
of Theorem Five depend on the rigidity of the subclasses (polynomial degrees, Pfaffian
chain orders); such inputs do not exist in a general definable family, so the subclass
boundary cannot be penetrated. Third, the separation statement of Theorem Six is an
exact negative result: it says only that “numerical functions cannot separate”, and does
not assert that “no simple invariant can separate” — in fact the pair (filtration, completion
embedding) itself can separate, but this pair lies beyond the finite side.
8
Theorems Seven, Eight and Nine: Cardinality
Normal Forms and the Construction of Non-Zero
Classes
This chapter presents three consequences of the algebraic-side normal form and an existence
theorem on the geometric side. Theorem Seven pins down the cardinality of the cokernel
of the completion as a two-valued criterion: finite or continuum, with the intermediate
countable infinity never occurring, and with a single discriminant — whether the filtration
terminates; this discriminant holds under the full-rank profinite hypothesis. Theorem
Eight gives an explicit construction of a non-zero element in lim
←−
1 of a non-diagonal tower,
showing that the normal form not only describes structure but also produces elements.
Theorem Nine proves that a uniform Betti bound exists for any o-minimal structure, and
strictly separates existence from computability. The three theorems answer “how large”,
“what is there”, and “whether it is bounded”, respectively.
35

8.1
Theorem Seven: The Cardinality Dichotomy of the Cokernel
of the Completion
Theorem 7 (Cardinality dichotomy, L3). Let (LN) be an N-indexed full-rank decreasing
sublattice filtration of F = Zr, let j : F →ˆAL be the environment map, and let C =
coker(j). Then:
(i) if the filtration terminates, C is finite;
(ii) if the filtration does not terminate and r = 1, LN = dNZ (d ≥2), then C ∼= Zd/Z,
with cardinality the continuum;
(iii) if the filtration does not terminate and is diagonal, then C ∼= (Qr
i=1 Zdi)/Zr, with
cardinality the continuum;
(iv) in general, under the hypothesis that the filtration is an N-indexed full-rank
decreasing sublattice filtration and that ˆAL is an infinite Hausdorff profinite group, the
cardinality of C takes only one of two values: finite or continuum, with the intermediate
countable infinity never occurring; there is only one discriminant — C is a continuum if
and only if the filtration does not terminate (equivalently, the index sequence is unbounded
and ˆAL is infinite). Away from the full-rank hypothesis, this conclusion no longer holds
automatically. No additional condition such as “contains some p-adic component” or “the
image of j is dense” is needed.
Meaning preserved: the question “how large is the cokernel” has exactly two answers,
and is completely determined by an intrinsic order property (whether the filtration
terminates), but this conclusion is bound to the full-rank profinite topological hypothesis.
/ Easily misread as: the continuum case requires the filtration to contain a p-adic
completion component; in fact there exist filtrations with neither a p-adic subgroup nor a
p-adic quotient whose cokernel is nevertheless a continuum, see the counterexample to
(iv).
Proof. (i) If the filtration terminates at LN0, then ˆAL = F/LN0 is finite, and C is a
quotient of it, hence finite.
(ii)(iii) By the diagonal regression of Chapter Five: when LN = L dN
i Z, we have
ˆAL = Q
i Zdi, j is the diagonal embedding, and C = (Q
i Zdi)/Zr. This quotient is
uncountable: ˆAL is a compact group of the form Q
p|Q di Zrp
p with cardinality the continuum,
while j(F) is at most countable, and a countable subgroup cannot cover a group of
continuum cardinality (each coset is countable, and a countable union of countable cosets
is still countable), so the quotient is uncountable; by the general argument of (iv) its
cardinality is exactly the continuum.
(iv) Two cases. If the filtration terminates: by (i), C is finite. If the filtration does not
terminate: the hypotheses are explicitly separated out: this part of the argument relies on
two underlying topological facts — 1○the full-rank filtration gives ˆAL the structure of a
Hausdorff profinite topological group; 2○an infinite Hausdorff profinite group necessarily
has no isolated points.
Step one, ˆAL is not discrete:
ˆAL = lim
←−F/LN carries the limit topology; if it were
discrete, then the singleton {0} would be open, and by the definition of the limit topology
there would exist N and a subset U of F/LN such that the preimage of the projection
π−1
N (U) = {0}; but πN is a surjective homomorphism (in the finite quotient case the
projection is necessarily surjective), so U = {0} and ker πN = {0}, i.e. ˆAL ∼= F/LN is finite,
contradicting that ˆAL is infinite. Equivalent formulation: every projection ˆAL →F/LN
36

of an infinite profinite group must have infinite fibres (otherwise ˆAL would be a finite
group covered by finitely many fibres, hence finite), so ˆAL has no isolated points.
Step two, a compact Hausdorff space without isolated points contains a Cantor set: a
compact Hausdorff space is a Baire space (compact Hausdorff satisfies the Baire category
theorem); if it has no isolated points, then the usual bisection nested-neighbourhood
construction (recursively choosing along a complete metrisation two disjoint non-empty
closed subsets of a metric ball) embeds a continuous image of the Cantor set {0, 1}N;
this image is a continuous bijection between compact Hausdorff spaces from compact to
Hausdorff, hence a homeomorphism.
Step three, cardinality determination: ˆAL contains a Cantor set, hence has cardinality
≥continuum; ˆAL is an inverse limit of countably many finite sets, hence has cardinality
≤Q
N |F/LN| ≤ℵℵ0
0 = continuum. Together, the cardinality is exactly the continuum.
Now consider the quotient: C = ˆAL/j(F), and j(F) is countable, so |C| satisfies
continuum/ℵ0 ≤|C| ≤continuum, i.e. |C| = continuum (independent of the continuum
hypothesis). Hence C is infinite if and only if the filtration does not terminate, and in
that case it is necessarily the continuum, with the intermediate state of countable infinity
never occurring.
Counterexample registration (the boundary of the frozen discriminant). In the draft
layer there once appeared the discriminant “contains a Zp component and the image of
j is dense”; this discriminant is broken by the following explicit construction: take the
set {p ≤pN} of all primes up to the N-th prime, and define LN = {x ∈F : x ≡0
(mod p) for each p ≤pN} = (Q
p≤pN p) · F. Then LN is full-rank, since [F : LN] =
(Q
p≤pN p)r is finite; F/LN ∼= Q
p≤pN(Z/p)r; passing to the inverse limit gives ˆAL ∼=
Q
p(Z/p)r, an infinite profinite group, so the image of j is dense and C is a continuum.
But every element of Q
p(Z/p)r has order a square-free integer (the least common multiple
of the torsion components of the coordinates), so it has neither a Zp subgroup (Zp contains
elements of arbitrarily high p-power order) nor a Zp quotient (a continuous quotient
still has the same torsion bound). Hence “contains a p-adic component” is neither a
necessary nor a sufficient discriminant condition, and the discriminant converges to the
single condition “the filtration does not terminate”.
Machine-check support (machine check of this paper, self-verified) [measured]: G10
dual-path cross-check of the three cases — the stable filtration truncation quotient is
constantly 2 (finite), the diagonal r = 1 truncation quotient grows 16 →4096, and the
diagonal r = 2 truncation quotient grows 256 →16777216; the growth determination
agrees with the closed-form cardinality classification 3/3. The readings cover the finitetruncation side of (i)(ii)(iii); the “countable infinity never occurs” of (iv) is independently
borne by the Baire argument, with no reading covering it. Readings are evidence, not
theorems.
37

Full-rank filtration (LN),
ˆAL infinite profinite
does the
filtration
terminate?
Finite
C is a quotient of
the finite F/LN0
Continuum 2ℵ0
no countably
infinite case
Old discriminant fails here: Q
p(Z/p)r has no
Zp-component, and yet its cokernel is a continuum
terminates
does not terminate
Figure 2: The dichotomy of Theorem 7. A single order-theoretic property of the filtration
— termination — decides the cardinality of C = coker(j) (plum); the two branches are
finite (green) and continuum (amber), and the countably infinite cardinality is not a third
case. The discriminant used in the earlier draft, phrased in terms of a p-adic component
or density of j(F), is dropped: below the “does not terminate” branch it is refuted by the
product-of-prime-fields filtration registered after the proof (grey). Colouring marks the
branch, not a strength of evidence.
8.2
Theorem Eight: Explicit Construction of Non-Zero Classes
Theorem 8 (Explicit construction of non-zero classes, L3). Let the tower be A =
diag(6N, 1) or the tower B = diag(2N, 3N) (N ≥1), with free rank r = 2 and unbounded
filtration indices. Then its cokernel contains an explicit non-zero class: take a base d (for
tower A take d = 6; for tower B take d = 2 in the first coordinate), and define the residual
column ak = (d + 1)−1 mod dk (concrete values are attained for k = 4/8/12). This column
satisfies (d + 1)ak ≡1 (mod dk) layer by layer, is pairwise compatible (ak+1 mod dk equals
ak), and there is no integer m such that ak ≡m (mod dk) for all k. Hence this compatible
family gives a non-zero element of coker(j). The base d need not be prime; the only
condition for the modular inverse to exist is gcd(d + 1, d) = 1 (which always holds).
Meaning preserved: the non-zeroness of the normal form has an element-level witness
that can be computed by hand, and is not a purely existential assertion. / Easily misread
as: the compatible family itself “is” a cokernel element; in fact the compatible family is an
element of ˆAL, and its non-zeroness is the coset property “not lying in the image of j”.
Proof and construction motivation. Why choose d + 1 rather than a general base a: the
construction needs a family of compatible residues satisfying (d + 1)ak ≡1 (mod dk), and
the condition gcd(d+1, d) = 1 holds automatically, so no coprimality verification is needed;
moreover this family has the explicit closed form ak = Pk−1
j=0(−d)j, directly verified by the
geometric series (d + 1) · Pk−1
j=0(−d)j = 1 −(−d)k ≡1 (mod dk). This is a constructive
choice rather than a unique one: any a coprime to d gives a similar compatible family,
but d + 1 gives the simplest closed form and the simplest congruence verification. For
tower A take d = 6: ˆAA = Z6 × 0, cokerA = Z6/Z, and the class is represented by the
38

6-adic expansion of 7−1; if it were zero, then suppose for contradiction that there exists
an integer m with 7−1 ≡m (mod 6k) for all k; multiplying both sides by 7 gives 7m ≡1
(mod 6k) for all k, i.e. 7m −1 is divisible by arbitrarily high powers of 6, so 7m −1 = 0,
and the integer equation 7m = 1 has no solution, a contradiction. The first coordinate of
tower B is analogous: the first coordinate component of the cokernel is Z2/Z, 3−1 mod 2k
is given by P(−2)j, and 3m = 1 has no solution. The second coordinate (the 1 of tower
A, the 3N of tower B) does not affect the cokernel contribution of the first coordinate,
and the non-diagonal nature does not change the construction.
Machine-check support (machine check of this paper, self-verified) [measured]: G11
dual-path cross-check — path one computes the modular inverse element by element via
the extended Euclidean algorithm, path two independently computes via the power-series
closed form Pk−1
j=0(−p)j; for the two towers × k = 4/8/12, 6 samples in total, the layer-bylayer congruence (d + 1)a ≡1 holds in all cases, 6/6 agreement. Readings are evidence,
not theorems; the determination of “non-zero” is independently borne by the argument
that the integer equation has no solution.
8.3
Theorem Nine: Existence of a Uniform Bound
Theorem 9 (Existence of a uniform bound, L3). Let R be an o-minimal structure, let
{Xt} be a definable family defined by fixed complexity (s, d, k), and let q be fixed. Then:
(i) supt bq(Xt) < ∞: a uniform bound exists, and computability is not required;
(ii) if the family belongs to the semialgebraic or semi-Pfaffian/sub-Pfaffian subclass,
then there exists a computable uniform effective bound, of the form (O(sd))k and of singly
exponential type, respectively (Chapter Seven, Theorem Five);
(iii) existence holds for any o-minimal structure, and computability is strictly limited
to the subclasses listed in (ii).
Meaning preserved: the general question “does the Betti function have a uniform upper
bound” already has an affirmative answer for all o-minimal structures, independent of any
effectiveness hypothesis. / Easily misread as: a uniform bound exists means a uniform
effective bound exists; in fact the bound given by the existence proof passes through the
non-constructive step of cell decomposition, and in general structures cannot be computed.
Proof. (i) Two steps, with different logical roles, which must be registered separately.
Step one (Hardt triviality): the definable family admits a finite stratification over the
parameter space such that the family is locally trivial on each stratum; in particular, the
homotopy type of the fibre takes only finitely many forms. This step gives only “finitely
many types”, not any cell count of a concrete type. Step two (cell decomposition): the
cell decomposition theorem for o-minimal structures gives a finite triangulation of each
fibre, with cell numbers cq(t) finite fibre by fibre; finitely many types combined with
fibre-by-fibre finiteness gives supt cq(t) < ∞. The key qualification here: the use of the
cell decomposition theorem in this step is “each fibre can be finitely triangulated”, not
“the triangulation complexity is effectively controlled by (s, d, k)” — the latter is precisely
the effectiveness content, which is unavailable in general structures. By Chapter Seven,
Theorem Four (i), bq ≤cq, hence supt bq < ∞. (ii) is given directly by Theorem Five.
(iii) is the contrast statement of the preceding two steps: the existence of the sup in (i)
carries no computability, and computability is supplied only by the literature bounds
of (ii); calling the bound of (i) “effective” is a misstatement explicitly prohibited by this
paper.
39

Machine-check support (machine check of this paper, self-verified) [measured]: G12 dualpath cross-check on six circle-sampling VR samples of fixed complexity (s, d, k) = (2, 1, 2)
confirms that the empirical cap max b1 = 1 agrees with the closed-form bound 1, 1/1. This
reading supports only the shape of the existence side of (i) on explicit samples; the general
existence for “any o-minimal structure” is independently borne by the above two-step
argument; the effectiveness side is supported by the literature anchor of Theorem Five.
Readings are evidence, not theorems.
8.4
Joint Reading and Boundaries of the Three Theorems
Statement 8.4.1 (Separation of existence and computability). Theorems Seven and Nine
are structurally of the same type: both first prove a two-valued or finiteness existence
conclusion (cardinality dichotomy, existence of a bound), and then strictly isolate the
computable or explicit part to concrete cases (the diagonal and explicit constructions;
the semialgebraic and Pfaffian subclasses). This sameness is not a coincidence, but the
common form of the two open ledgers: the problems at the vanishing level have been
closed by prior work, and this series faces problems at the level of “how large is the
structure, how fast is the bound”, for which the computable part is always narrower than
the existence part.
Meaning preserved: the progress of the two target lines can be placed in the same
comparison table: the algebraic side “criterion closed, normal form given, classification
open”, the geometric side “existence closed, reduction closed, subclass effectiveness closed,
general effectiveness open”. / Easily misread as: existence theorems are weaker versions of
effectiveness theorems and hence of lower value; in fact, in structures where effectiveness is
unsolved, existence conclusions are the strongest legitimate statements currently available.
Three boundaries, frozen simultaneously. First, the exclusion of countable infinity
in Theorem Seven depends on the full-rank condition and the profinite nature of ˆAL:
the cokernel of a full-rank filtration is either finite or a continuum; the completion of a
rank-deficient filtration may contain a Q-type component, and the form of the cardinality
classification differs, which this paper does not extrapolate. Second, the construction of
Theorem Eight gives only a non-zero element, not a complete generating system of the
cokernel; elevating the explicit construction to a complete classification is the content
of the residual open ledger. Third, part (i) of Theorem Nine must not carry the word
“effective” in any downstream citation; citations violating this are treated as misstatements.
8.5
Explicitisation of Argumentative Hypotheses and
Completion of Meta-Framework Registration
This subsection belongs to the self-consistent completion of the internal conventions and
argumentative hypotheses of the whole paper; it introduces no new mathematical theorem,
but only extracts the topological and meta-syntactic hypotheses implicitly used in the
existing proofs, fills the registration gaps of meta-framework objects, and eliminates the
internal SUFFICIENCY_GAP; at the same time it performs debt-mirror registration and
a patch-inflation constraint check.
40

8.5.1
Explicit Summary of the Hypotheses of the Argument of Theorem
Seven
The complete argument of Theorem Seven (iv) “the countable infinite intermediate state
never occurs” intrinsically depends on two hypotheses from the topological theory of
profinite groups, which were already used inside the body of the earlier proof but were
not extracted in a centralised way:
First, the group ˆAL obtained from the full-rank decreasing sublattice filtration is a
Hausdorff profinite compact topological group;
Second, an infinite Hausdorff profinite group necessarily has no isolated points.
The above two are not new results proved in this paper: the first comes from the
definition of the completion in Section 3.1, since the inverse limit of finite quotients
is naturally profinite; the second comes from the basic theory of profinite groups: if a
profinite group has an isolated point, then the whole group is discrete, hence necessarily
finite. The proof already invoked this property internally to complete the Baire–Cantor
set embedding and the upper and lower cardinality estimates. Here they are explicitly
extracted, making clear: the complete precondition for the strong conclusion “the countable
infinite intermediate state never occurs” to hold is: the filtration is an N-indexed full-rank
decreasing sublattice filtration and ˆAL is an infinite Hausdorff profinite group; the scope
of application of all of Theorem Seven in this paper is always bound to this hypothesis,
and the cardinality dichotomy conclusion is not extrapolated away from the full-rank
condition.
Meaning preserved: the cardinality dichotomy conclusion is not an unconditional
universal conclusion; its topological hypothesis is explicitly pinned down within the object
domain of this paper, so that the reader can see at a glance the boundary between where
the conclusion holds and where it does not. / Easily misread as: the cokernel of the
completion of any abelian group satisfies the cardinality dichotomy; the rank-deficient case
destroys the profinite property, and the conclusion is no longer automatically inherited.
8.5.2
Filling the Registration Gap of Meta-Framework Statement 4.1.1
Statement 4.1.1 of Section 4.1 is an L-level criterion, belonging to a syntactic normal-form
statement at the F0 meta-framework layer, satisfying the three requirements of a normal
form, and is classified as L4; since its function is to define a criterion tool rather than
to be a mathematical theorem aimed at the two target lines of algebra/geometry, it
does not enter the list of the nine target-line theorems of Chapters Five to Eight. This
subsection reiterates: this meta-tool itself is a [proved] syntactic framework statement,
not a [measured] reading; the original label-mounting error at 4.3 has been corrected in
three places: 4.1, 4.3, and this subsection.
Downstream citation discipline: when using the L1–L4 hierarchy tool of 4.1 to judge
any F-i statement, one must simultaneously be aware of the hierarchical attribution of
the tool itself, avoiding the meta-level registration deficiency of “using an L4 tool to
judge an L3 theorem while forgetting that the tool itself also belongs to L4 normal-form
statements”.
Meaning preserved: the meta-tool is explicitly registered in the hierarchy system,
and tool and object are not confused. / Easily misread as: since the meta-tool is a
criterion it should be placed outside the theorem list and need not be registered; in fact,
non-registration means the tool disappears within the hierarchy system, and subsequent
citations cannot be traced back.
41

8.5.3
Patch-Inflation Constraint Check and Residual List of Internal Gaps
Regarding the only internal CRG gap of this paper: the sufficiency gap of Theorem
Seven (iv). The handling path of this paper: no piling up of multiple new lemmas to
cover it; execution of claim downgrading plus explicit extraction of all hypotheses; the
count of newly added auxiliary transitional constructions is 1 (namely the summary
of the two hypotheses of 8.5.1, which is itself not a new lemma but an extraction of
hypotheses internal to the existing argument), far below the upper limit P11 = 3, so the
patch-inflation circuit breaker is not triggered.
Meaning preserved: for the sufficiency gap identified in this paper, the preferred choice
is to conditionalise the claim rather than to keep piling up patches to cover the gap;
this is unified with the F-i/F-v evidence discipline of this paper. / Easily misread as: a
conditionalised claim is equivalent to negating the original theorem; a conditionalised
claim restores the set of hypotheses under which the theorem genuinely holds, and the
original theorem still holds under the bound hypotheses.
Residual list of internal gaps (not mathematical errors, merely honest boundary
registration):
First, the isomorphism lim
←−
1(LN, ι) ∼= coker(j) at the completion level of Theorem One
belongs to the infinite-object level; finite truncations have been machine-recomputed, but
the infinite level has only a textual proof, with no machine certificate (debt D01).
Second, the cardinality dichotomy of Theorem Seven (iv) depends on infinite profinite
topology and the Baire category; finite samples cannot exhaust it, and downgrading plus
hypothesis extraction have been completed according to CRG discipline (debt D02).
Third, the existence of a general o-minimal uniform bound in Theorem Nine has only a
textual two-step argument; the effective bound for subclasses relies on external literature,
and there is no machine certificate in the general case (debt D03).
Fourth, the reference metadata still has three “to be verified” marks ([2] number and
version, [4] volume/issue/page numbers, [7] publisher), which are F-v level defects that
do not affect the content of the F-i theorems, and have been registered in Section 9.2 of
Chapter Nine and in Appendix C.
All four items above are registration items and do not constitute invalidation of the
theorems; the four items are verbatim consistent with the registrations of 4.6.3, 8.5.4, and
9.2.
8.5.4
Registration of Pending Machine-Check Debts at the F3 Instance
Layer (Mirror Copy 2)
This is the second mirror registration of the debt list of 4.6.3, ensuring multi-location
traceability; the debt definitions are given in 4.6.2.
D01: the isomorphism lim
←−
1(LN, ι) ∼= coker(j) at the completion level of Theorem One;
there is no machine certificate at the infinite completion level; all finite truncations have
been recomputed and pass.
D02: the cardinality dichotomy of Theorem Seven (iv); there is no machine certificate
for the infinite topological case; claim conditionalisation and full hypothesis extraction
have been completed (N-indexed, full-rank, ˆAL infinite Hausdorff profinite).
D03: the existence of a general o-minimal uniform bound in Theorem Nine; there is no
machine certificate for the general case; the subclass cases cite external literature results.
The debt-repayment path is unchanged: use a formal proof assistant to verify the
corresponding proof chain line by line. Pending machine-check debts do not change the
42

F-i mark of the corresponding item; they merely mark that the machine-verification level
is not yet complete.
Easily misread: a pending machine-check debt equals a proof error; a pending machinecheck debt only records the absence of a machine certificate, and the textual proof chain
maintains the F-i [proved] status.
9
Conclusion, Calibration Record and Open Ledger
This chapter completes three closing tasks: presenting the final list of nine theorems with
forward / boundary classification, registering all calibration records and meta-framework
debt records generated during proof construction, and listing each residual open ledger
together with its restart condition. This chapter contains no new mathematical content;
all statements summarise results from Chapters 5 to 8 and restate the disciplinary rules
of the whole monograph.
9.1
Main Results and Classification
This work addresses two independent open ledgers and yields nine F-i theorems: one L4
and eight L3. The final classification is frozen as follows: seven are forward construction
or structure theorems — Theorem 1 (completion cokernel normal form, L4), Theorem
3 (termination criterion), Theorem 4 (Betti reduction to cellular counting), Theorem 5
(explicit effective bounds for semialgebraic and Pfaffian subclasses), Theorem 7 (cardinality
dichotomy), Theorem 8 (explicit construction of non-zero classes), Theorem 9 (existence of
uniform bounds); two are boundary propositions — Theorem 2 (no-go for insufficient finiteside data), Theorem 6 (torsion / free two-channel separation boundary). Classification rule:
statements of the form “an object admits a certain structure” or “an explicit construction
exists” belong to the forward class; statements of the form “a class of data or functions
cannot determine a quantity” belong to the boundary class.
Statement 9.1.1. (Closure Status of the Two Open Ledgers) [Proved]
Algebraic-side open ledger (structure of lim1 for non-diagonal mixed towers): closed
at the normal-form closure level. Theorem 1 gives the completion cokernel normal form
lim1 A ∼= coker
 j : Zr →ˆAL

. Its standard components are compatible chains of Smith
elementary divisors for decreasing full-rank filtrations and the completed group, with
ambient map j. The decomposition chain
1
lim A ∼=
1
lim F ∼=
1
lim(LN, ι) ∼= coker(j)
is independent of the choice of splitting. Theorems 3, 7 and 8 produce the corollary
stream of the normal form (termination criterion, cardinality dichotomy, non-zero class
construction); Theorems 2 and 6 establish capability boundaries (finite-side insufficiency,
channel separation). Unclosed part: a complete isomorphism classification of cokernel
groups for general families of non-diagonal integer matrices is not provided.
Geometric-side open ledger (uniform effective Betti bounds for definable families):
closed at three layers: existence closure + reduction closure + subclass effective closure.
Theorem 9 establishes existence of uniform bounds over arbitrary o-minimal structures
(non-computable); Theorem 4 provides an effective reduction channel bq ≤cq; Theorem 5
gives computable explicit bounds within semialgebraic and semi-Pfaffian / sub-Pfaffian
43

subclasses. Unclosed part: computable bounds for general polynomially bounded nonsemialgebraic / non-Pfaffian structures, and adjacent questions of effectiveness and the
effective version of Wilkie’s theorem in real exponential structures.
Meaning of preservation: there is a unique answer for which closure tier each ledger
reaches and where the gap lies; there is no ambiguous “essentially resolved”. Likely
misreading: both open ledgers are fully resolved.
In fact the algebraic side lacks a
complete classification and the geometric side lacks general effective bounds; both gaps
are explicitly registered.
Machine-check ledger (this work, self-proved) [Measured]: all twelve readings G1–G12
are dual-path consistent and frozen. The support relations for each group and registration
of three gaps (the critical layers of Theorem 1 and Theorem 9 have no reading coverage;
G3/G4/G9 share a theme and do not form an independent evidence chain) are given in
§4.3 of Chapter 4. All readings constitute evidence, not theorems; F-v does not substitute
for F-i. This discipline applies without exemption anywhere in the text.
9.2
Internal Calibration Records
The calibration records in this section contain four categories: historical revision records
E-1 through E-6, three mirror records of meta-framework debt, CRG gap and patch
inflation validation records, and revision records for meta-framework registrations and
bibliographic metadata. All four categories follow the append-only freeze principle rather
than overwrite: original phrasing is retained with traceability, with no silent deletion in
the main text; revisions only touch wording, classification rules and registration positions,
and never alter any machine-check numerical value. This section is the third mirror of the
debt list (the first two are §4.6.3 and §8.5.4), with verbatim consistency across the three
copies.
First category: historical revisions E-1 to E-6 (full archive in Appendix C). E-1 records
that the first draft of G4 incorrectly encoded “order of the image of the standard basis” as a
coordinate pair and took its first entry; the two paths were computing different quantities.
It was corrected so both paths compute the order of the image of the standard basis. E-2
records that exhaustive enumeration of dK in the first draft of G1 was non-reproducible;
it was replaced by CRT block decomposition. E-3 records that the first draft of Theorem
7 assigned a three-valued cardinality (including countably infinite) to coker; this was
corrected to a dichotomy after a complete Baire category argument. E-4 records that the
engine claim string for G10 retained the old “three-way split” phrasing; it was revised
to dichotomy and the engine ledger and logs were rerun synchronously, with numerical
values unchanged. E-5 records two proof-layer errors identified by external review: the
discriminant condition for Theorem 7 was narrowed to “the filtration fails to terminate
if and only if the cokernel is a continuum” (counterexample Q
p(Z/p)r), and the no-go
statement of Theorem 2 was narrowed to “finite-side data cannot determine the Smith
chain and j”, with a note that the cokernels of the two towers are abstractly isomorphic.
E-6 records two wording-level errors and one bibliographic metadata correction from the
second round of external review: the three objects j, ψN, α(0, ·) are explicitly separated;
the image of jB is corrected to Z×Z; reference [17] is updated to Berarducci–Servi, APAL
125 (2004) 43–74, and the paraphrase is tightened following the abstract of that paper. E-1
to E-3 were completed before the first numerical freeze; E-4 is a consistency revision after
freezing; E-5 and E-6 are reviewer revisions. None of the six revisions back-modify existing
numerical values. After all revisions, the final F-i layer contains no identity errors; errors
44

in historical drafts belong to the F-v statement layer. Representative entries: E-3/E-5
revise the early three-valued cardinality conjecture of Theorem 7 to a dichotomy; E-6
replaces the invalid group quotient Z6/Z inside the proof of Theorem 2 with a dense-image
formulation.
Second category: DLVP four-layer stratification and pending machine-check debt
mirror (consistent with §4.6.3 and §8.5.4). D01: infinite-object level of the completion
isomorphism in Theorem 1 has no machine certificate; all finite truncations pass machine
checking. D02: infinite topological case of the cardinality dichotomy in Theorem 7 has
no machine certificate; the claim has been downgraded and all antecedent premises are
explicitly extracted. D03: existence of uniform bounds for general o-minimal structures in
Theorem 9 has no machine certificate for the general case. Debt discharge path: reproduce
the complete corresponding proof chain using formal tools such as Lean. Pending machinecheck debt denotes a gap at the machine-verification level and does not revoke the [Proved]
F-i marking for the corresponding statement. The mapping of stratification is frozen here:
layer F0 consists of four statements, the full evidence discipline and five scale tiers; layer
F1 contains the commutative diagrams and object–morphism setup of Chapter 3; layer
F2 contains the proof chains for the nine theorems; layer F3 contains readings G1–G12
and all finite arithmetic.
Third category: CRG gap and patch inflation validation records. The only CRG
sufficiency gap in this work arises from Theorem 7 (iv). The resolution is conditionalisation
of the claim plus full extraction of premises (N-indexed, full rank, ˆAL is an infinite Hausdorff
profinite group). The count of additional auxiliary transitional constructions is 1, threshold
P11 = 3, and the patch inflation fuse is not triggered. No stacked multiple technical
patches are used to conceal the sufficiency gap. This record is consistent with §8.5.3 and
introduces no separate rule.
Fourth category: meta-framework metadata revision records. First, complete the
meta-framework L4 registration for Statement 4.1.1 and explicitly enter it into the “metaframework tool registration” table in §4.1 so it does not vanish from the hierarchy system.
Second, correct the misattached [Measured] tag on Statement 4.3.1 to [Proved]; the
justification is that this entry performs syntactic registration of structural gaps over
existing readings and carries no numerical assertion. Third, bibliographic metadata
cleanup: remove the non-verifiable hardcoded arXiv identifier arXiv:2605.08108 from
the original [2] and replace it with “preprint, identifier and version pending verification”;
merge duplicate entries (original [18] and [1] both refer to Weibel 1994; all main-text
citations point to [1], and subsequent entries are shifted forward by one position); uniformly
mark entries with unavailable complete publication information as “publication metadata
pending verification”, with no fabricated metadata. All cleanup operations are classified
F-v and do not affect the content of the F-i theorems.
Statement 9.2.1. (Revision Discipline) [Proved]
All revisions affect only the wording layer, registration positions and metadata layer
of statements and proofs, and never touch any machine-check numerical value; reading
values are never back-modified after freezing. The existence of revisions does not weaken
the conclusions: the final form of the nine theorems is their form after all calibrations,
and no uncalibrated intermediate version is delivered. The existence of debt registrations
likewise does not cast doubt on the proofs: debt only records “machine certificate not yet
obtained”, and the textual proof chain is self-contained to F-i standards.
Meaning of preservation: every theorem the reader sees is its final calibrated form,
with revision history, debt mirrors and patch counts fully auditable. Likely misreading:
45

revision records indicate that the conclusions were previously wrong. In fact all revisions
occurred during pre-delivery construction, numerical values were never altered, and the
theorem grading (one L4, eight L3, all F-i) is unchanged before and after calibration.
9.3
Residual Open Ledgers and Restart Conditions
Three residual open ledgers are registered below, each with its current formulation and
restart condition.
Open Ledger 1 (algebraic-side complete classification): a complete isomorphism classification of cokernel groups for general families of non-diagonal integer transition maps is not
given. This work provides the normal form (what determines it), cardinality dichotomy
(how large it is), and non-zero class construction (which elements it contains), but not
a complete list of isomorphism types — for example, the criterion determining when
cokernels of distinct non-diagonal towers are isomorphic or non-isomorphic. Restart
condition: compute cokernel group isomorphisms for an explicit non-diagonal family and
prove that cokernels of distinct non-diagonal towers can be non-isomorphic, or prove that
cokernels of all full-rank non-diagonal towers are necessarily isomorphic to a standard
family. Satisfaction of any one of the three closes this ledger.
Open Ledger 2 (geometric-side general effective bounds): uniform computable Betti
bounds for definable families in polynomially bounded non-semialgebraic, non-Pfaffian
structures are not established; the relation between effective bounds and the effective
version of Wilkie’s theorem in real exponential structures remains adjacent. Closed
components (existence, reduction, subclass effectiveness) are given in §9.1 and shall not
be reclaimed. Restart condition: derive effective cellular complexity control for general
polynomially bounded structures; or prove the effective Wilkie conjecture; or resolve
the decidability problem for real exponential theory. Any one of the three constitutes
substantial progress.
Open Ledger 3 (Π2 decidability): the vanishing criterion for mixed towers, “indices
stabilise from some term onward”, is a Π2 condition in first-order arithmetic. The problem
of reducing it to decidability within a restricted rule class and delineating the decidability
boundary is unresolved. This work does not claim this ledger shares an origin with the
two target lines of the monograph; it is registered for completeness only. Restart condition:
give a decidability algorithm for the Π2 condition within an explicitly bounded restricted
rule class and prove boundary tightness.
Statement 9.3.1. (Open Ledger Registration Discipline) [Proved]
The restart conditions for the three open ledgers are all testable formal statements,
with no empty phrasing such as “further research”. Any subsequent work claiming closure
of one ledger must verify compliance against the restart condition verbatim.
Meaning of preservation: an open ledger is not an open-ended remark, but a contract
with acceptance criteria. Likely misreading: the existence of open ledgers reduces the
value of the conclusions. In fact the boundary propositions (Theorems 2 and 6) together
with the explicit open ledgers form part of the rigour of this work — separating what
cannot be proved from what can be proved is the methodological thesis of this monograph.
9.4
Boundary Statement
All conclusions are restricted to N-indexed families, finitely generated abelian groups, exact
integer arithmetic and explicit o-minimal definable families. Four boundaries are frozen
46

simultaneously: no claim to resolve the effective bound problem for general o-minimal
structures; no claim that uniform effective bounds in real exponential structures are
computable (existence is given by Theorem 9, computability is registered as Open Ledger
2); no claim of a complete isomorphism classification for cokernel groups of arbitrary
non-diagonal towers (registered as Open Ledger 1); no presentation of any machine-check
reading as a theorem. The nine theorems do not exceed their respective premises, the
twelve readings remain within F-v grading, the two target lines do not import tools
from each other, and cross-category comparability holds only at the level of criterion
formulation (§4.4 of Chapter 4). This work is self-contained within these boundaries.
9.4.1
Refutation and Revision Record
Original conception: “closure” on the algebraic and geometric sides is a single concept
and can be summarised by one term. →Refutation: algebraic-side closure is given by the
completion cokernel normal form and lives at the structural normal-form level; geometricside closure consists of reduction plus positive subclass bounds plus a general-case open
ledger. The two forms differ in strength, and subsuming both under one word would
lead readers to overestimate the geometric conclusions. →Asset destination: Chapter 4,
“Unified Dual-Target Programme”, defines five tiers of closure scale (four closure tiers plus
boundary tier: normal-form closure, reduction closure, subclass effective closure, existence
closure, plus open-ledger boundary), with each theorem assigned to a tier; Chapters 5–8
mark the closure tier after each theorem.
Original conception: there is a natural support relation between the twelve machinecheck readings G1–G12 and the nine theorems, so no summary table is required. →
Refutation: readings are scattered in §2.2–§2.13 and theorems in §5–§8. It is not immediately visible which readings support which theorems, or which theorems have no reading
support at all (Theorem 9 only has empirical upper-bounding from G12). Absence of a
summary table risks empirical upper-bounding being misread as core evidence. →Asset
destination: Chapter 4 provides an evidence index table labelling the support type of each
group (core evidence / corroboration / empirical upper bound), and explicitly restates that
F-v does not substitute for F-i; Chapter 2 remains unchanged under read-only provisions,
with conflicts resolved by the ledger and recorded here.
Original conception: L-level grading depends on the category of mathematical content,
and there is an incommensurable hierarchy between algebra and geometry. →Refutation:
L-level grading is based on three syntactic criteria: specificity of the normal-form statement,
morphism clarity, and provision of a decomposition, independent of category. F-i grading
depends on proof completeness and F-v grading on dual-path consistency; both are
syntactic or evidence-level standards, so cross-category comparison is valid. →Asset
destination: Chapter 4 gives a justification for the legitimacy of cross-category hierarchy
grading, freezing the L-level and F-level standards separately; hierarchy labels in Chapters
5–8 adopt this unified rule.
Original conception: arXiv:2605.08108 is a verifiable reference identifier and may be
cited directly. →Refutation: the current arXiv identifier format is YYMM.NNNNN; 2605
corresponds to May 2026, and the year and version of this preprint cannot be confirmed.
Citing an unverifiable identifier creates a false bibliographic entry. →Asset destination:
§3.2 of Chapter 3 is revised to “Emmanouil, structure theorem (identifier pending verification)”; §9.2 of Chapter 9 is calibrated synchronously; the reference entry removes
the concrete identifier and reads “preprint, identifier and version pending verification”;
47

preamble references retain only verifiable bibliographic records.
Original conception: the theorem statement revisions in E-3/E-5 conflict with the “do
not back-modify existing numerical values” discipline and cannot both hold. →Refutation:
the two rules apply to different objects. E-3/E-5 revise theorem wording (three-valued
cardinality →dichotomy, discriminant narrowing), while “do not back-modify” constrains
numerical values of readings such as G10. Treating them as a single constraint would
cause revised theorem text to be misclassified as violating the rule. →Asset destination:
Chapter 2 remains unchanged under read-only provisions; the open-ledger scale in Chapter
4 clarifies that “do not back-modify” applies only to reading values, not theorem wording,
and registers the revision target of each E-1 to E-6 entry; the open ledger list in Chapter
9 follows this rule.
Original conception: a sufficiency gap must be patched by adding a lemma, otherwise
the manuscript is incomplete. →Refutation: patch-style repairs transfer the gap to the
premises of the new lemma and produce patch inflation. The root cause of the only CRG
gap in this work (Theorem 7 (iv)) is an under-constrained strong claim, not a missing
lemma. →Asset destination: §8.5.1 explicitly extracts two topological premises; §8.5.3
records the patch count as 1 and the threshold P11 = 3; §4.6.2 encodes “prioritise claim
downgrading, prohibit stacked patching” as a registration rule; §9.2 contains the third
mirror copy.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] Weibel, Charles A. An Introduction to Homological Algebra. Cambridge Studies in
Advanced Mathematics 38. Cambridge: Cambridge University Press, 1994.
[2] Emmanouil, Ioannis. “The Structure of lim1-Groups.” Preprint; number and version
pending verification. The main text cites only its statement form, depends on no
unpublished detail, and quotes no specific number.
[3] Emmanouil, Ioannis. “Mittag-Leffler Condition and the Vanishing of lim1.” Topology
35, no. 1 (1996): 267–271.
[4] Gray, Brayton. Spaces of the Same n-Type, for All n. Publication data pending
verification; volume, issue and pages are therefore omitted.
[5] Kashiwara, Masaki, and Pierre Schapira. Categories and Sheaves. Grundlehren der
mathematischen Wissenschaften 332. Berlin: Springer, 2006.
48

[6] Basu, Saugata, Richard Pollack, and Marie-Françoise Roy. Algorithms in Real Algebraic Geometry. 2nd ed. Algorithms and Computation in Mathematics 10. Berlin:
Springer, 2006.
[7] Gabrielov, Andrei, and Nicolai Vorobjov. “Complexity of Computations with Pfaffian
and Noetherian Functions.” In Normal Forms and Bifurcations of Vector Fields,
197–211. Publication data pending verification; the publisher is therefore omitted.
[8] van den Dries, Lou. Tame Topology and O-minimal Structures. London Mathematical
Society Lecture Note Series 248. Cambridge: Cambridge University Press, 1998.
[9] Hardt, Robert M. “Semi-Algebraic Local-Triviality in Semi-Algebraic Mappings.”
American Journal of Mathematics 102, no. 2 (1980): 291–302.
[10] Adamaszek, Michał, and Henry Adams. “The Vietoris–Rips Complexes of a Circle.”
Pacific Journal of Mathematics 290, no. 1 (2017): 1–40.
[11] Wilkie, Alex J. “Model Completeness Results for Expansions of the Ordered Field
of Real Numbers by Restricted Pfaffian Functions and the Exponential Function.”
Journal of the American Mathematical Society 9, no. 4 (1996): 1051–1094.
[12] Milnor, John. “On Axiomatic Homology Theory.” Pacific Journal of Mathematics 12,
no. 1 (1962): 337–341.
[13] Roos, Jan-Erik. “Sur les Foncteurs Dérivés de lim: Applications.” Comptes Rendus
de l’Académie des Sciences Paris 252 (1961): 3702–3704.
[14] Neeman, Amnon. Triangulated Categories. Annals of Mathematics Studies 148. Princeton, NJ: Princeton University Press, 2001.
[15] Hartshorne, Robin. Algebraic Geometry. Graduate Texts in Mathematics 52. New
York: Springer, 1977.
[16] Eisenbud, David. Commutative Algebra with a View Toward Algebraic Geometry.
Graduate Texts in Mathematics 150. New York: Springer, 1995.
[17] Berarducci, Alessandro, and Tamara Servi. “An Effective Version of Wilkie’s Theorem
of the Complement and Some Effective O-minimality Results.” Annals of Pure and
Applied Logic 125, no. 1–3 (2004): 43–74.
[18] Atiyah, Michael F., and Ian G. Macdonald. Introduction to Commutative Algebra.
Reading, MA: Addison–Wesley, 1969.
[19] Atiyah, Michael F., and Ian G. Macdonald. Introduction to Commutative Algebra.
Reading, MA: Addison–Wesley, 1969.
[20] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality A: An Arithmetic Energy Fractal Uncertainty Principle on the Hopf Fibration”, Zenodo, 2026.
https://doi.org/10.5281/zenodo.24096635.
[21] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality B: Arithmetic
Spectral Gap Correspondence on Compact Lie Group Principal Bundles—Conditional
Channel, Discrimination Threshold, and Boundary Declarations”, Zenodo, 2026.
https://doi.org/10.5281/zenodo.24074124.
49

[22] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality C: Viscous
Spectrum and Viscous Dimension—Scaled Definitions, Discrimination Thresholds, and
Conditional Inequality Chains”, Zenodo, 2026. https://doi.org/10.5281/zenodo.
24094944.
[23] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality D: Encoding
of Adaptive Mesh Refinement Direction Sets, Viscous Control, and Skeleton Energy”,
Zenodo, 2026. https://doi.org/10.5281/zenodo.24096188.
[24] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality E: CrossCategorical Interfaces in the Kakeya Context”, Zenodo, 2026. https://doi.org/10.
5281/zenodo.24099285.
[25] Changzheng Zhou and Ziqing Zhou, “Filtered Geometric Compactness A: Finite
Length Forces the Vanishing of the lim1 of Mittag–Leffler—Exact Characterisation of
the Depth–Quotient Structure”, Zenodo, 2026. https://doi.org/10.5281/zenodo.
24615681.
[26] Changzheng Zhou and Ziqing Zhou, “Filtered Geometric Compactness B: Failure
of the Vanishing of the Derived Limit lim1 over Integer Coefficients—Circle Towers,
Degree Arithmetic and the Exact Window”, Zenodo, 2026. https://doi.org/10.
5281/zenodo.24615761.
[27] Changzheng Zhou and Ziqing Zhou, “Filtered Geometric Compactness C: Tame Geometry, Homological Finite Generation and the Dichotomy for lim1—Exact Boundaries
under Field and Integer Coefficients”, Zenodo, 2026. https://doi.org/10.5281/
zenodo.24615907.
[28] Changzheng Zhou and Ziqing Zhou, “Filtered Geometric Compactness D: The Vanishing Boundary for Torsion Growth and the Free–Torsion Decomposition of Mixed
Towers”, Zenodo, 2026. https://doi.org/10.5281/zenodo.24616096.
50

Appendix A. Symbol Table and Calibration
Cross-Reference
A.1 General symbol table
Table 1: General symbol table
Symbol
Meaning
Category
First defined
Easily confused notation and
exclusions
Zr
Ambient group of the free
component F
Tower /
filtration level
§3.1
Not written as ˆ
AL
AN
Finitely generated abelian group
of the N-th level,
AN ∼
= FN ⊕TN
Tower level
§3.3,
Theorem 1
—
TN
Torsion subgroup, termwise
finite
Tower level
§3.3
Canonical, independent of the splitting
FN
Free component, ∼
= Zr
Tower level
§3.3
—
α(N, M)
Transition map of the free
component Zr →Zr, full rank
Tower level
Theorem 1
Distinguished from α(0, N), see A.2
LN
im α(0, N) ⊆Zr, decreasing
full-rank sublattice filtration
Filtration level
§3.1,
Theorem 1
Not written as LN = α(0, N)
ιN
Inclusion LN+1 ,→LN
Filtration level
§3.1 (iii)
—
IN
Filtration index [F : LN]
Filtration level
§3.4
Finite, IN = Q
i di
SN
Stable kernel T
M≥N LM
Filtration level
§3.4
ker j = T
N LN
di(N)
Smith elementary divisors of
LN, d1 | · · · | dr
Filtration level
§3.4
Distinguished from the base d, see A.5
ˆ
AL
Hausdorff completion
limN Zr/LN
Completion level
§3.1
Profinite, compact totally
disconnected
j
Canonical ambient map
Zr →ˆ
AL
Completion level
§3.1
Not a tower morphism, see A.2
ψN
Tower-level morphism
LN ,→Zr →Zr/LN
Tower →
quotient tower
§5.2 step 4
See A.2
coker(j)
ˆ
AL/j(Zr), i.e. lim1
Completion level
Theorem 1
Cardinality dichotomy see A.6
bq(N)
q-th Betti number (free rank)
Geometric side
§7.1
Torsion component Tq(N) not counted
cq(N)
Number of cells in dimension q
Geometric side
§7.1
bq ≤cq
(s, d, k)
Definition complexity: s
polynomials, degree ≤d,
ambient dimension k
Geometric side
§7.2
q a fixed homological dimension
Two cross-references are added to A.1. First, the cardinality dichotomy of ˆAL is given in
Theorem 7; the criterion is only “filtration does not terminate ⇔continuum”, with no
intermediate countably infinite state, and this criterion is bound to the full-rank profinite
hypothesis. Second, the closure scale of coker(j) is given in the closure scale table of
Chapter 4; coker(j) is an object at the structural normal form level, and its cardinality
dichotomy is a corollary of the normal form closure result; the two must not be conflated.
51

A.2 Distinguishing the three “j” (key convention)
Table 2: Distinguishing the three “j”
Symbol
Definition
Domain →target
Property
Forbidden reading
j
x 7→(x mod LN)N
Zr →ˆ
AL
Dense image,
ker j = T LN; input to
the Weibel §3.5 formula
Must not be written as a morphism
of the free tower (Zr, α)
ψN
LN ,→Zr →Zr/LN
LN →Zr/LN
(ψN) is an inverse system
morphism
(LN, ι) →(Zr/LN, proj)
Must not be confused with j
α(0, N)
Composite α(0, N) =
α(N−1, N)◦· · ·◦α(0, 1)
Zr →LN
Group isomorphism
(image of a full-rank
injection)
The old notation
jN = α(0, N) mod LN is the zero
map and has been deleted (E-6)
Convention of the conclusion: j is the ambient map, entering coker(j); α(0, ·) gives
the inverse system isomorphism (Zr, α) ∼= (LN, ι); ψ is a tower-level morphism. The
decomposition lim1 A ∼= lim1 F ∼= coker(j) of Theorem 1 holds only after these three are
distinguished.
A.3 Symbol–theorem index
Table 3: Symbol–theorem index
Symbol
Appears in theorem
statements
Appears in theorem proofs
Remark
Zr
Theorems 1, 6
Theorem 1 (3)–(6), Theorem
6
Free-component ambient
AN
Theorems 1, 2, 6
Theorems 1, 2
Tower-level object
TN
Theorem 6
Theorem 6
Torsion / free decomposition
FN
Theorems 1, 6
Theorems 1, 6
Free part
α(N, M)
Theorems 1, 2
Theorems 1, 2
Full-rank transition
LN
Theorems 1, 2, 3
Theorems 1–3
Sublattice filtration
SN
Theorems 2, 3
Theorems 2, 3
Stable kernel, identical with ker j
IN
Theorems 1, 3
Theorems 1, 3
Index, Smith product
ˆ
AL
Theorems 1, 3, 7
Theorems 1, 3, 7
Completion
j
Theorems 1, 3, 7
Theorems 1, 3, 7
Ambient map
ψN
Theorem 1
Theorem 1, step 4
Tower-level morphism
coker(j)
Theorems 1, 7
Theorems 1, 7
Completion expression of lim1
bq, cq
Theorems 4, 5
Theorems 4, 5
Geometric side
(s, d, k)
Theorem 5
Theorem 5
Geometric complexity
52

A.4 Symbol–machine-check reading index
Table 4: Symbol–machine-check reading index
Symbol
Corresponding reading
group
Supporting property
Remark
IN (filtration
index)
G1, G2, G5, G10
G1/G2/G5
corroborate, G10
corroborates
G10 supports only the cardinality dichotomy, not
the concrete embedding
j (ambient map)
G4
Corroborates
G4 supports only “finite data are insufficient to
determine the Smith chain and the embedding j”,
not “the two towers have distinct lim1”
α(0, N)
G3
Corroborates
Index level
TN, FN
decomposition
G9
Corroborates
Torsion / free level
bq (Betti)
G6, G7, G8, G12
G6/G7/G8
corroborate, G12
empirical cap
G12 does not replace Theorem 9 F-i
cq (cell count)
G8
Corroborates
Reduction channel
(s, d, k) bound
G7, G12
Corroborates
Semialgebraic side and empirical cap
A.5 Dual use of the base notation d
Table 5: Dual use of the base notation d
Location
Meaning of d
Value
Remark
§3.4, Theorem 7
(ii)(iii)
Base of the diagonal filtration,
LN = dNZ
d ≥2
Distinguished from the Smith factors di
§7.2, Theorem 8,
G11
Tower A takes d = 6, Tower B takes
d = 2
Concrete
towers
Modular inverse condition
gcd(d + 1, d) = 1
§7.2, Theorem 5
Upper bound on polynomial degree
d
Geometric side, unrelated to the
algebraic-side d
A.6 Cardinality convention (Theorem 7)
Table 6: Cardinality convention
Case
Cardinality of coker(j)
Criterion
Filtration
terminates
Finite
Equivalent to j surjective (Theorem
3)
Filtration does
not terminate
Continuum
Equivalent to unbounded index,
ˆ
AL infinite
Countably
infinite
intermediate
state
Does not occur (only for N-indexed full-rank filtrations with ˆ
AL
an infinite Hausdorff profinite group)
CH not needed
Remark: that the image of j is dense is an automatic property of the profinite completion,
not a discriminating condition; the criterion is only “filtration does not terminate ⇔
continuum” (the convention after the E-5 correction), and it is bound to the two hypotheses
listed in 8.5.1. The reading of G10 serves only as corroboration of this dichotomy and
does not constitute a substitute for Theorem 7 F-i.
53

Appendix B. Full Machine-Check Ledger (G1–G12) and
the Dual-Path Implementation
B.1 Engine and Dual-Path Discipline
Table 7: Engine and dual-path configuration
Item
Content
Engine
deepchain_engine.py, seed 20261126
Output
deepchain_ledger.json, verbatim log deepchain_run_log.txt
Path A (object
level)
CRT blockwise element enumeration, integer gcd / lcm elimination, rank computation for integer
boundary matrices of simplicial complexes, computation of minimal annihilating order elementwise over
finite quotients
Path B
(formula level)
product-power formula, closed-form Smith elementary divisors, graph-theoretic formula E −V + 1,
closed-form effective Betti bounds
Shared
constraint
No shared decision logic apart from inputs; all computation over integers and Fraction, no
floating-point arithmetic
Evidence grade
All readings are F-v, for corroboration only and not a substitute for the main theorem statements F-i
B.2 Reading Summary Table
Table 8: Summary of machine readings G1–G12
Group
ID
Specification (parameters)
Path A method
Path B method
Cons.
Value
Thm.
Indep.
chain
G1
d ∈{2, 3, 6}, K ∈{4, 8, 12}
Prime-factor block
enumeration,
multiply counts of
elements in Z/peK
Product formula
dK
9/9
612 =
2176782336
Finite side of
Theorem 1
Yes
G2
(a, b) ∈
{(2, 3), (2, 9), (4, 9), (6, 35)},
K = 6
gcd / lcm elimination
for Smith pairs
Closed-form
elementary
divisors
4/4
(2, 3) →
(1, 46656)
Standard
building blocks
of Theorem 1
Yes
G3
Tower A diag(6N , 1),
Tower B diag(2N , 3N ),
K = 12
Object-level
comparison of
invariants and finite
quotients
Formula-level
comparison
2/2
Equal invariant
612, equal
quotient Z/612,
equal Smith
pair (1, 612)
Theorem 2
(i)(ii)
No (cluster
G3, G4,
G9)
G4
Same as above, K = 8
Compute minimal
annihilating orders
j(e1), j(e2)
elementwise inside
finite quotients
Closed-form
diagonal entries
di
2/2
A : (68, 1),
B : (28, 38)
Theorem 2 (iii)
No (cluster
G3, G4,
G9)
G5
Unstable LN = 2N Z
(K = 4/8/12), stable
LN = 2Z
Truncation order
tracing
Closed-form
expression
3/3
16/256/4096
versus constant
2
Theorem 3
Yes
G6
(n, k) in (6, 1), (8, 1),
(10, 1), (12, 1), (7, 2), (9, 2)
Rank via Fraction
elimination on
integer boundary
matrices ∂1, ∂2
Adamaszek–
Adams bound
b1 ≤1
6/6
b1 ∈{0, 1};
sample (7, 2)
ker ∂1 = 8
Geometric side
of Theorems 4,
5
Yes
G7
Same as G6,
s = 2, d = 1, k = 2, bound
(sd)k = 4
Compare realised b1
against bound
Closed-form 1 ≤
bound
6/6
All cases satisfy
the bound
Semialgebraic
side of
Theorem 5
Yes
G8
The six samples of G6
Elementwise
comparison b1 ≤cell
count
Graph-theoretic
ker ∂1 =
E −n + 1, verify
b1 ≤ker ∂1 ≤
cell count
6/6
Sample (7, 2)
ker ∂1 = 8
Reduction
channel of
Theorem 4
Yes
G9
p ∈{2, 3, 5}, K ∈{4, 8, 12}
Order of torsion
tower Z/pK
Invariant pK for
free tower
9/9
Equal
finite-side order
Theorem 6
No (cluster
G3, G4,
G9)
G10
Stable truncation constant
2; diagonal r = 1 truncated
quotient 16 →4096; r = 2
truncated quotient
256 →16777216
Truncation order
growth tracing
Closed-form
cardinality
classification
(finite /
continuum)
3/3
See left column
Theorem 7
Yes
G11
Tower A 7−1 mod 6k,
Tower B 3−1 mod 2k,
k = 4/8/12
Modular inverse
elementwise via
extended Euclidean
algorithm
Closed-form
power series
P(−p)j
6/6
Layerwise
(p + 1)a ≡1
(mod pk)
Theorem 8
Yes
G12
Fixed (s, d, k) = (2, 1, 2),
six samples
Enumerate maximal
b1
Adamaszek–
Adams
closed-form
bound 1
1/1
Empirical
ceiling = 1
Existence side
of Theorem 9
Yes
54

B.3 Cluster Declaration (to avoid misreading of “independent
evidence chain”)
Table 9: Cluster membership and declaration
Cluster
Members
Joint claim
Three facets
Declaration
Cluster 1
G3, G4, G9
Finite-side data are
insufficient to determine
lim1
Invariant layer (G3),
embedding layer (G4),
torsion/free layer (G9)
These do not constitute
three independent evidence
chains
Cluster 2
G6, G7, G8, G12
Six samples of
circle-sampled VR
complexes
Shared (n, k) specification
Homologous samples, not
an independent family
For all remaining groups, Path A and Path A run object enumeration and arithmetic
formula evaluation respectively, with no shared critical code. Table 8 is in one-to-one
correspondence with the evidence index table in Chapter 4: the markings for core evidence
/ corroboration / empirical ceiling follow that table, and F-v readings do not replace F-i
statements.
55

Appendix C. Engine Correction Record E-1–E-6 and
Ledger Status
Correction Summary Table
Table 10: Correction record E-1–E-6.
ID
Stage of
discovery
Problem description
Correction made
Impact on
values
Retroactive
change to
existing
readings
Associations
E-1
Before
first
number
lock
The first draft of G4
incorrectly encoded the
“standard-basis image order”
as a coordinate pair and
took its first component, so
the two paths did not
compute the same quantity
Both paths were changed to
compute the standard-basis
image order
No
No
G4, Theorem 2
(iii)
E-2
Before
first
number
lock
The exhaustive
enumeration of dK in the
first draft of G1 was not
reproducible
Changed to CRT blocking
No
No
G1
E-3
Before
first
number
lock
The first draft of Theorem
7 wrote the cokernel
cardinality as three-valued,
including countably infinite
Corrected to a two-valued
dichotomy via a Baire
category argument
No
No
Theorem 7
E-4
After
number
lock
The G10 engine claim
string retained the old
“three-valued” wording
Corrected to a dichotomy,
with the engine rerun to
synchronise the ledger and
the log
No (values
unchanged)
No
G10
E-5
External
review
The discriminant in
Theorem 7 was originally
written as “contains a
Zp-component and the
j-image is dense”; the
no-go scope of Theorem 2
was too broad
The discriminant was
narrowed to “filtration does
not terminate ⇔
continuum”, and the no-go
scope was narrowed to
full-rank filtrations
No
No
Theorem 2,
Theorem 7
E-6
External
review
The old notation
jN = α(0, N) mod LN was
in fact the zero map
The old notation was
deleted; the statement now
separates j, ψN, and
α(0, N)
No
No
Theorem 1, A.2
56

Correction Types and the “No Retroactive Revision” Restriction
Table 11: Correction types and their relation to reading values.
ID
Correction type
Object of correction
Whether reading
values are affected
E-1
Conventional
correction
The encoding convention of the two G4 paths
No
E-2
Algorithmic correction
The G1 enumeration implementation
No
E-3
Theorem-statement
correction
Theorem 7 cardinality, from three values to a dichotomy
No
E-4
Engine-wording
correction
The G10 claim string
No (values unchanged)
E-5
Theorem-statement
correction
Narrowing of the discriminant and of the no-go scope
No
E-6
Notational correction
Deletion of the old notation for jN and separation of the
three objects
No
The object of the “no retroactive revision” discipline is only the numerical values of
readings, such as the G10 sample values 16 →4096 and 256 →16777216; it does not refer
to theorem wording or notational formulations. The objects corrected in E-1 through E-6
are all conventions, algorithms, or theorem wording. They do not touch the numerical
values of existing readings and are therefore fully compatible with the “no retroactive
revision” discipline. Treating the two as the same constraint would cause the corrected
theorem text to be misclassified as a violation.
Ledger Status and the G1–G12 Support Map
Ledger status: all readings for G1–G12 are frozen; the verbatim log deepchain_run_log.
txt and deepchain_ledger.json agree; E-1 through E-6 have all been implemented, with
no outstanding corrections. The support map follows 9.4.1 and the evidence index table
in 4: G1, G2, G5, and G11 are the core arithmetic corroboration for their corresponding
theorems; G3, G4, and G9 are three aspects of the same group and do not masquerade as
three independent chains; G6, G7, G8, and G12 are a sample family of common origin;
G10 is the corroboration for the two-valued cardinality dichotomy in Theorem 7; G12 is
the empirical cap for Theorem 9 and does not substitute for F-i.
57

Appendix D. Inventory of Literature Dependencies and
the Citation Boundary
D.1 Literature Dependency Master Table
Table 12: Literature dependencies and citation boundaries.
Literature
Use
Citation boundary
Verification status
Emmanouil,
structure theorem
Completion cokernel
paradigm
Only the structure theorem is
cited, not the details of its proof
Numbering pending verification;
provisionally cited as “Emmanouil,
structure theorem (numbering
pending verification)”; no specific
arXiv number is written, so as not
to fabricate a bibliographic entry
Weibel, homological
algebra
lim1 and the Milnor exact
sequence, §3.5 completion
cokernel formula
Only classical results are cited,
not presented as new proofs
Real and checkable, standard
textbook
Berarducci–Servi
Tame topology of
o-minimal structures
Restatement only, with tightened
formulations, no extension of its
conclusions
Restatement tightened, no
additional claims attached
Basu–Pollack–Roy
Semialgebraic complexity
bounds
Only bound types cited, not
constant-level details
Real and checkable
Gabrielov–Vorobjov
Definable family
complexity bounds
Only bound types cited, listed
alongside Basu–Pollack–Roy as
bound-type sources
Real and checkable
Hardt, semialgebraic
local triviality
Existence input
Only existence cited, no
computability claim made
Real and checkable
D.2 Statement of the Citation Boundary
First, Emmanouil’s arXiv number is not written into the main text or the appendices and
is uniformly expressed as “numbering pending verification”; no specific number may be
cited before verification, and only verified real bibliographic entries are retained. Second,
the restatement of Berarducci–Servi has been tightened, retaining only the tame-topology
outputs directly relevant to this paper, without extending their quantitative conclusions.
Third, the bound types of Basu–Pollack–Roy and Gabrielov–Vorobjov are listed item by
item and serve only as sources of bound types, not as independent proofs claimed by this
paper. Fourth, the original contribution of this paper is limited to the incorporation of the
mixed tower and the split-independent decomposition; it does not claim independent proof
of the completion formula. Wherever a result of others is used, the source is indicated,
and no restatement is written as a theorem of this paper. Fifth, Hardt’s local triviality
serves only as an existence input and carries no computability claim; reading “existence”
as “computability” is out of bounds.
58

Appendix E. Open-Ledger Scales and Restart
Conditions
E.1 Five grades of closure scale
Table 13: Five grades of closure scale
Grade
Meaning
Current assignment
Grade 1:
existential closure
Only asserts existence, no construction provided
Theorem 9 (general o-minimal case)
Grade 2:
reduction closure
Reduced to a known normal form; reduction steps are fully
decidable
Theorem 4
Grade 3: subclass
valid closure
Valid on an explicit subclass; open-ledger for the general case
Theorem 5 (semialgebraic and
semi-Pfaffian / sub-Pfaffian),
subclass inheritance of Theorem 9
Grade 4:
normal-form
closure
Full formulation at the level of structural normal forms with a
family of corollaries produced
Theorem 1, Theorem 3, Theorem 7,
Theorem 8
Grade 5:
open-ledger
boundary
Open-ledger status declared; restart conditions listed
Theorem 2, Theorem 6, and residual
items listed in E.2
E.1 and 4.2.1 are mirror registrations of the same five-grade definition: the grade wording
is identical verbatim, and assignments are frozen as in 4.2.1, with no separate system. In
case of wording discrepancies between the two locations, the assignments in 4.2.1 take
precedence.
E.2 Residual open-ledger items and restart conditions
Table 14: Residual open-ledger items and restart conditions
Residual item
Current status
Restart condition
Residual 2
Only necessary conditions for realisability over general rings
Obtain necessary and sufficient
characterisation over general rings, or
construct a counterexample
Residual 3
Existence of geometric families with unbounded torsion order
under integer coefficients
Verify an explicit geometric family, or
prove non-existence
Residual 3
(Theorem 9
general case)
Only empirical upper bound G12
Obtain an analytic proof for general
(s, d, k)
The restart conditions for the three open-ledger items are mutually disjoint: Residual
2 concerns a necessary-and-sufficient characterisation on the algebraic side, Residual 3
concerns an existence problem on the geometric side, and the third residual item concerns
the general proof of Theorem 9. Restart for one item does not automatically trigger the
others. The three open-ledger items registered in 9.3 differ in scope from the three residual
items in this section: those in 9.3 record unclosed fragments of the two target lines of the
current round, while E.2 records residual items left over at the series level; neither set
substitutes for the other.
59

Appendix F. Glossary
This appendix only provides cross-references between terms and Appendix A, with no
independent exposition. The term “closure scale” is given in Appendix E.1; the “symbol–
theorem index” in A.3; the “symbol–machine-check reading index” in A.4; the “distinction
of the three j” in A.2; the “cardinality normal form” in A.6; the “open-ledger scale” in
4.6.2; “patch inflation P11” in 4.6.2 and 8.5.3. For all terms already covered in Appendix
A, no repeated definition is supplied here, to avoid two incompatible readings for a single
term.
Appendix G. Version Record and Consistency Check
G.1 Version Record
Table 15: Version record
Version
Date
Key changes
v1
Initial construction log
E-1 to E-6 recorded on file
v2
Locked readings
G1–G12 frozen; verbatim log agrees with the ledger
v3
External review corrections
E-5 and E-6 implemented; discriminants and notational conventions
unified
v4
Metaframework completion
Statement 4.1.1 registered in the table; Statement 4.3.1 label restored
[proved]; new Section 8.5 makes the argumentative premises explicit
and completes the registration
v5
Stratification and debt
registration
New Section 4.6 four-layer map and debt list; Section 8.5 supplemented
with 8.5.3 and 8.5.4; Section 9.2 rewritten in full; reference metadata
cleaned up
G.2 Statement of Consistency Check
This Appendix G and the correction record in Section 2.14 of the main text are two
presentations of the same ledger and do not constitute independent evidence; should
the wording differ between the two, the verbatim log of the ledger prevails. The version
changes in G.1 record only the type of correction and the status of implementation, and
do not restate numerical values; wherever numerical readings are involved, the frozen
values of B.2 prevail throughout.
[Machine-check note for this appendix] This appendix contains no numerical experiments and no external data sources; all its content consists of the freezing of notational
conventions, registration in the machine-check ledger, and statements of bibliographic
boundaries. The machine-check readings cited in the text all come from the dual-path
implementation of deepchain_engine.py, with source registered as “machine check of
this work (self-verification)”; they serve only as corroboration, do not replace the theorem
proper F-i, and are not used as theorem constants. Pending verification, the arXiv number
of Emmanouil is uniformly stated as “number pending verification”, and no specific number
is written in.
60
