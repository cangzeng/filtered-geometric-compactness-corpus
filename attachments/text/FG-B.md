<!-- text track of attachments/Filtered Geometric Compactness B; Failure of the Vanishing of the Derived Limit lim1 over Integer Coefficients --- Circle Towers, Degree Arithmetic and the Exact Window.pdf
     sha256(pdf) = 70ffd92b4567216584fa0d6b80b8425d507aabd19f346e413493cdee389c9659
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume B of the Filtered Geometric Compactness series -->

Filtered Geometric Compactness B: Failure of the
Vanishing of the Derived Limit lim1 over Integer
Coefficients — Circle Towers, Degree Arithmetic and
the Exact Window
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 28, 2026
Abstract
For a tower of finite complexes joined by transition maps, the vanishing of the
first derived limit lim1 is an arithmetic property of the morphisms of the tower itself,
not an object-level property of the terms. Over a field, finite-dimensional homology
yields modules of finite length, the image chain must stabilise, the Mittag–Leffler
condition (ML) holds automatically, and lim1 vanishes without any requirement
on the transitions. This paper studies the fate of that argument — “object-level
finiteness forces ML” — over the integers, and obtains conclusions at three levels.
First, the argument breaks: over Z the free part has no finite length, length
counting is vacuous for the rank part, and the correct replacement invariants are the
divisibility pattern of the transition degrees, the indices of the image lattice, and
the Smith invariants.
Second, the failure is realisable: the circle tower — every term isomorphic to
Z, every transition multiplication by an integer — has vanishing lim1 over Q and
nonvanishing lim1 over Z; the failure comes from no object-level instability, since
every term is a circle and the Betti numbers are identically 1.
Third, a necessary and sufficient condition for the failure: the main theorem
gives, on the circle tower, the equivalence of ML, lim1 = 0, boundedness of the image
index, and tameness of the degree arithmetic. The proof is constructive: when ML
fails a nonzero obstruction class is produced explicitly — when the valuation at some
prime is unbounded one truncates p-adic integers and assembles by the Chinese
remainder theorem, and when there are infinitely many primes with each valuation
bounded one selects the increments by a diagonal recursion so that every integer
candidate is excluded.
Two exact window theorems are stated for the two mutually exclusive cases of
finite groups and constant-rank free modules: in the finite case the number of strict
descents is bounded by the count of prime-factor multiplicities of the order, and
the bound is attained by a chain of cyclic groups; in the free case the bound is the
logarithm of the index, attained by a degree family, and this paper declares that
length counting is strictly forbidden on the free part.
On the negative side the paper gives a geometric realisation, a degree criterion,
an extremal family and a no-go result: there is no window bound function that
1

depends only on termwise data — there is a family of towers, every term of which
is isomorphic to Z, whose termwise data are constant while the stable window at
level 0 runs through all natural numbers; a further explicit example exhibits a
non-finitely-generated tower with vanishing lim1 and failing ML, which marks the
“finitely generated” hypothesis in the fourfold characterisation as irremovable.
Consequences for the axiom programme: the object-level axioms (bounded Betti
numbers, finite homotopy type) together cannot guarantee the vanishing of lim1;
what closes the programme is precisely the image-stabilisation axiom, whose content
is ML, and which cannot be derived from object-level assumptions.
Methodologically the paper enforces a three-family labelling discipline: every
statement belongs to one of [PROVED], [MEASURED] and [PROGRAMMATIC];
every machine-checked reading is labelled [MEASURED] and marked as evidence
rather than theorem, and no proof depends on any machine-checked number; every
machine-checked assertion registers its input domain, predicate, acceptance criterion
and the counterexample inputs that must be rejected, and is accompanied by a
complete algorithm-level reproducibility specification and a summary of the internal
run records, forming a reproducibility contract.
Scope statement: whether sampling towers carry unbounded torsion is left open;
the equivalence of ML and the vanishing of lim1 on higher-rank towers is left open;
and the decidability claims apply only to towers whose transitions are given by
explicit integers.
Keywords: inverse systems; derived limit; Mittag–Leffler condition; integer coefficients;
cyclic complexes; mapping degree; Smith invariants; machine-check ledger
1
Introduction
1.1
The problem
An N-indexed inverse system consists of a family of left R-modules together with transition
maps satisfying the gluing conditions, and gives rise to the left exact functor lim and its
first right derived functor lim1; for N-indexing the higher derived functors vanish, and
only these two remain. The Milnor exact sequence connects the vanishing of lim1 with
the strict limit being homotopic to the homotopy limit, and the most commonly used
sufficient condition for the vanishing of lim1 is the Mittag–Leffler condition (ML): for each
fixed stage, the chain of image subobjects is eventually constant. When every module
has finite length, ML holds automatically — the image chain is a descending chain of
submodules of finite-length modules, each strict inclusion lowers the length by at least
one, and the length is non-negative. When the coefficients are a field and the homology is
finite-dimensional stage by stage, “finite length” is read as dimension, and ML together
with the vanishing of lim1 becomes a free bonus, imposing no requirement whatsoever on
the transition maps.
The problem is: what is the domain of “finite length” in this theorem. Over Z-modules,
finite length is equivalent to “finite group”; Z itself is finitely generated of rank one, yet
has no finite length. Thus, when the field-coefficient argument is transplanted to integer
coefficients, which step breaks, what is the correct replacement invariant after the break,
and what kind of hypothesis can rescue ML, constitute the three questions of this paper.
The paper’s answer to the third question is negative: Section 4.4 proves that in full-rank
free towers there is no window function depending only on objectwise data, and that what
rescues ML is precisely a hypothesis concerning the arithmetic of the morphisms.
2

1.2
Results
Throughout this paper, “failure” means: there exists an integer-coefficient tower in which
ML fails and lim1 is non-zero; it is not asserted that lim1 fails to vanish for every integercoefficient tower. The break in the field-coefficient argument is the source of the possibility
of failure, the unbounded degree growth of circle towers is the realisable mechanism
of failure, and the fourfold equivalence gives the necessary and sufficient condition for
failure. Three logical levels are closed off in the summary section: in finitely generated
constant-rank free towers, object-level data (rank, Betti numbers, homotopy type, torsion,
number of generators) cannot delimit ML; ML is decided by the integer divisibility pattern
of the transitions; and on circle towers, the failure of ML, the non-vanishing of lim1, the
unboundedness of the image index, and the degree sequence not being eventually units
are equivalent.
The first group of results consists of two non-overlapping exact window theorems. The
finite case: if every module is a finite group, then ML holds, the number of strict descents
at stage N is at most the count of prime-factor multiplicities of the order, and this bound
is attained by a chain of cyclic groups; this counting applies only to finite groups. The
constant-rank free case: if every module is isomorphic to a free group of fixed rank and the
transitions are full rank, then the indices of the chain of image lattices form a divisibility
chain, the index is unbounded if and only if ML fails, and when the index is bounded
above by I the number of strict descents is at most the floor of the logarithm of I and
is attained by the degree family; information about the free part is carried entirely by
the rank, the index, and the Smith invariants — it is strictly forbidden to add rank and
length, and strictly forbidden to treat the free part by length counting: 4Z being genuinely
contained in 2Z manifests as the index rising from 2 to 4, not as any drop in length. The
two cases are stated and proved separately, and the counting objects differ: the former
counts prime-factor multiplicities, the latter counts doublings, and no case permits mixing
the two.
The second group of results is the main theorem: the fourfold characterisation of the
vanishing of lim1 on circle towers. ML, lim1 equal to 0, the image index being bounded,
and the tameness of the transition degree arithmetic are equivalent; on the object class of
circle towers, ML and the vanishing of lim1 are necessary and sufficient for each other,
whereas in a general module tower the latter is only a consequence of the former. The
proof proceeds in four steps: the first step uses the stage isomorphism to identify the
geometric tower with the inclusion tower, and uses the stage short exact sequence to
write lim1 as the inverse limit of quotients by integers; the second step, when the index is
unbounded, splits into two cases according to prime valuations and explicitly constructs a
non-convergent compatible family as a non-zero obstruction class; the third step takes
the constant degree family and computes that lim1 is exactly the ring of p-adic integers
quotient by the integers, the degree 2 being the smallest per-step growth that renders
lim1 non-zero, and the explicit non-zero class 1/3 with truncations 11, 171, 2731 satisfies
that three times each is congruent to 1 modulo a power of 2 and the truncations are
pairwise compatible while no integer reappears; the fourth step verifies completeness in all
directions and marks the hypothesis boundaries — the converse direction of the fourfold
equivalence depends on rank one and finite generation, and there exist explicit examples
of non-finitely-generated towers in which lim1 vanishes while ML fails, proving that this
hypothesis cannot be removed.
The third group of results consists of the negative theorem and the reverse construction.
3

Geometric realisation: there exists an N-indexed tower of finite simplicial complexes, each
term homotopy equivalent to the circle, with Betti number constantly 1, where with
Q-coefficients the transitions are isomorphisms and lim1 vanishes, while with Z-coefficients
the image chain descends strictly and lim1 is isomorphic to the ring of p-adic integers
quotient by the integers; the failure does not come from any object-level instability. The
degree criterion: the vanishing problem for circle towers is entirely a divisibility-pattern
problem, which does not ask about Betti numbers, does not ask about homotopy type,
and does not ask about the complex itself. The extremal family: the constant family at
every window attains the family. No-go: there is no window-bound function defined on
objectwise data — there exists a family of towers, every term of every member of the
family being isomorphic to Z, with rank, Betti numbers, torsion, and number of generators
constant across the entire family, while the stable index at stage 0 ranges over every
natural number; any function that reads only objectwise data gives the same output yet
must simultaneously bound every window length, a contradiction. This no-go is carried by
a diagonalisation argument, with finite enumeration serving only as window corroboration.
1.3
Methodology
The fulcrum of the methodology is the translation of the geometric problem into arithmetic
over the ring Z: chains of ideals, indices, divisibility patterns, and Smith invariants.
Every numerical assertion is equipped with a complete algorithm-level reproducibility
specification, accompanied by a summary of the author’s internal run records; every
machine-checked assertion registers its input domain, predicate, pass criterion, and the
counterexample input that must be rejected — legitimate inputs must pass the predicate,
counterexample inputs must fail it, and the script outputs a pass or reject summary for
each class of assertion. The organisation of the machine checks follows the three-family
labelling discipline: all numbered statements are divided into [proved] (with a complete
proof chain), [measured] (numerical observation, which is evidence, not theorem), and
[programmatic] (conjecture or plan, which may not be cited by downstream arguments
unless marked otherwise); every machine-check reading is registered as [measured], no
theorem proof depends on any numerical value in this section, and the computation serves
only as independent verification. The input-volume accounting convention of the scripts
is frozen by the same clause as the window constants in the main text, and constants
produced by different conventions are not interchangeable.
1.4
What is not claimed
This paper does not assert that sampling towers — Čech or Vietoris–Rips complexes
formed into towers by inclusion transitions — must contain unbounded-order torsion;
that problem remains open in the form of a conjecture. This paper takes no position on
any metric or volume problem. The fourfold equivalence holds only on rank-one, finitely
generated circle towers; for general finitely generated abelian group towers, the equivalence
of ML and the vanishing of lim1 is open when the rank is at least two, and in the proof
used here both the Chinese remainder theorem assembly and the diagonalisation depend
on the ideal lattice structure of rank one. Decidability statements apply only to towers
whose transitions are given by explicit integers: the condition “the degree sequence is all
units from some term on” is a high-level condition for a general sequence produced by a
computable rule, the halting problem can be encoded in it, and this paper does not claim
4

general decidability; for abstractly given towers, no decidability claim is made. Finally,
this paper registers every conjecture refuted during construction as a three-column record
of “original conjecture, refutation method, assetisation destination”; every closure failure is
not concealed but the failure mode is proved as a no-go theorem, carried by the argument
itself.
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek.
2
Preliminaries
2.1
Inverse systems and derived limits
N carries its usual ordering. An inverse system {AN, ρ(N, M)} (N ≤M, satisfying
the coherence condition ρ(N, M) ◦ρ(M, K) = ρ(N, K)) consists of left R-modules and
transition maps. For such a system one defines the shift map σ −id: Q AN →Q AN,
where σ((xN)) = (ρ(N, N + 1)(xN+1)). The first limit lim
←−AN is exactly the kernel of
σ −id, i.e. the totality of compatible families (xN) (satisfying ρ(N, N + 1)(xN+1) = xN);
the first derived limit lim
←−
1AN is exactly the cokernel of σ −id. For N-indexed systems the
higher derived functors lim
←−
i (i ≥2) vanish identically (Roos 1961; Weibel 1994, Section
3.5), so any N-indexed system has only the two objects lim
←−and lim
←−
1. Layerwise exactness
of kernels and cokernels yields at once the Milnor exact sequence
0 →lim
←−AN →
Y
AN
σ−id
−−−→
Y
AN →lim
←−
1 AN →0
(Milnor 1962). A short exact sequence of systems 0 →{AN} →{BN} →{CN} →0
induces a short exact sequence at the level of products; applying the snake lemma to
σ −id gives the six-term sequence
0 →lim
←−AN →lim
←−BN →lim
←−CN →lim
←−
1 AN →lim
←−
1 BN →lim
←−
1 CN →0.
Proposition 2.1 (Shift characterisation and the Milnor sequence). The kernel–cokernel
characterisation above, the Milnor exact sequence, and the six-term sequence hold for every
N-indexed tower of modules. [proved]
What is preserved: the cokernel characterisation of lim
←−
1 is the computational entry
point for all derivations in this paper, and the six-term sequence is the only channel that
converts a short exact sequence of systems into lim
←−/ lim
←−
1 information. / Easily misread
as: lim
←−
1 depends on the geometric construction of a complex or a space; in fact it depends
only on the morphism arithmetic of the transition maps.
The Mittag–Leffler condition (ML) is defined as: for each N there exists M0 ≥N
such that for all M ′ ≥M0 one has im ρ(N, M ′) = im ρ(N, M0), i.e. the chain of image
subobjects {im ρ(N, M)}M≥N is eventually constant.
Proposition 2.2 (Standard theorem). ML implies lim
←−
1AN = 0 (Milnor 1962; Roos 1961;
Weibel 1994, Section 3.5). [proved]
Proof sketch: given any (cN) ∈Q AN, construct inductively an approximating sequence
y(n) ∈Q AN such that d(y(n)) = (σ −id)(y(n)) agrees with (cN) in the first n coordinates,
and y(n+1) agrees with y(n) in the first n coordinates. The constructive force of the induction
5

step comes from the eventual constancy of the image chain: once an error appears at
level N, ML guarantees that after finitely many steps it falls into the stable image, and
can therefore be absorbed by a higher level without affecting the already matched initial
segment of coordinates. The coordinatewise stable limit y satisfies (σ −id)(y) = (cN), i.e.
σ −id is surjective and lim
←−
1 = 0. The full construction is Weibel 1994, Theorem 3.5.8.
What is preserved: ML is a sufficient condition for the vanishing of lim
←−
1, valid for every
N-indexed tower of modules, independently of whether the terms are finitely generated. /
Easily misread as: ML is also a necessary condition for the vanishing of lim
←−
1. This fails in
general; the converse holds only under additional hypotheses, and its boundary is pinned
down by the next proposition.
Proposition 2.3 (Boundary location of the converse). The converse direction of “ML
⇔lim
←−
1 = 0” fails in general: Section 4.4 gives an explicit counterexample with lim
←−
1 = 0
while ML fails, whose terms are TN = Q
k≥N Z/2 with zero-padding transition maps, hence
not finitely generated. Section 3.3 will prove that the converse holds on rank-one, finitely
generated circle towers. The two are not in conflict: the counterexample of 4.4 marks
exactly the non-removability of the hypothesis “finite generation” in the fourfold equivalence.
[proved]
Proof: the three properties of this counterexample — ρ(N, M) is injective and the image
chain decreases strictly inside TN; lim
←−TN = 0; lim
←−
1 TN = 0 — are verified coordinatewise
in Section 4.4 (injectivity and the description of the images are read off directly from the
definition of the zero-padding maps; lim
←−= 0 from the vanishing of compatible families on
all truncations; lim
←−
1 = 0 from the finite recursion readable coordinatewise in the Milnor
equation). The converse of Section 3.3 holds under the hypothesis “rank one and finitely
generated” by a constructive proof. Therefore deleting “finite generation” kills the converse,
while retaining it makes the converse hold; the two kinds of results coexist within their
respective hypothesis domains, and the counterexample of 4.4 is not a counterexample to
Section 3.3 but a proof that its hypothesis cannot be removed.
What is preserved: “finite generation” is one of the necessary hypotheses for the
converse, and its non-removability has an explicit witness. / Easily misread as: the
counterexample of 4.4 contradicts the main theorem of Section 3.3; or the converse holds
on arbitrary towers of modules.
2.2
Length and its domain of definition
The length ℓ(M) of a module M is the supremum of the lengths of strictly descending
chains of submodules with simple quotient factors (Atiyah–Macdonald 1969, Chapter 6).
Equivalently, ℓ(M) is finite if and only if M has a finite composition series, and in that
case all composition series have the same length, and the simple factors are unique up to
isomorphism and multiplicity by Jordan–Hölder.
Proposition 2.4 (Domain of definition of length). A Z-module M has finite length if
and only if M is a finite group; and for finite abelian groups one has ℓ(M) = Ω(|M|), the
total number of prime factors of the order counted with multiplicity. [proved]
Proof: the two directions are verified separately. If M has finite length, then M has a
finite composition series, each of whose simple factors is a simple Z-module; a Z-module
is simple if and only if it is isomorphic to a cyclic group Z/p of prime order (an abelian
group whose only proper submodule is 0 must be cyclic of prime order). M is an iterated
6

extension of finitely many cyclic groups of prime order, and its order is the product of the
orders of the simple factors; hence M is finite, and the length of the composition series
is exactly the total prime multiplicity Ω(|M|). Conversely, if M is finite, a finite group
necessarily has a composition series, so ℓ(M) is finite; by Jordan–Hölder, ℓ(M) equals the
number of composition factors, each of which is some Z/p, hence ℓ(M) = Ω(|M|).
What is preserved: on Z-modules, “finite length” is a purely torsion concept, completely
decoupled from rank and from finite generation. / Easily misread as: finite generation
implies finite length. The counterexample is Z itself: finitely generated, rank one, of
infinite length.
The following convention is in force throughout this paper: ℓis used only for finitelength modules, i.e. among Z-modules only for finite groups. For a finitely generated
Z-module A ∼= Zr ⊕T (T finite), the information of the free part is carried entirely by the
rank r, the indices of sublattices, and the Smith invariants; it is forbidden to add rank
and length together, and forbidden to treat the free part by the rule “each strict descent
lowers length by at least one”. A key reading example: every inclusion step of the chain
4Z ⊊2Z ⊊Z is strict, yet no length-type count has any power over this chain, because
Z has no finite length; the correct reading of this chain is the indices 4 > 2 > 1, i.e. at
each step the index strictly divides the next one and multiplies by at least 2. When an
argument over field coefficients is transported to integer coefficients, “finite-dimensional”
must be read as “finite length”, while finite generation does not provide finite length —
the fracture occurs at the domain of definition of the invariant, and this step is made
precise in Section 2.4.
Since the two counting lemmas below (Section 2.3) work respectively on the two
mutually exclusive domains above, we first give a unified table of notation here, by means
of which the reader can check at any step which budget the count in question is using:
Table 1: The two disjoint counting domains and their budgets
Applicable case
Carried invariant
Upper bound on the
number of strict
inclusions
Tower family attaining the
bound
Each AN is a finite
group
Ω(|AN|), total multiplicity of the prime
factors of the order
Ω(|AN|)
Cyclic-group tower Z/pk
with the mod-p quotient
map
Each AN ∼
= Zr,
transition maps of full
rank
Index I = supM [Zr : im ρ(N, M)]
⌊log2 I⌋
Degree sequence
(2, . . . , 2, 1, 1, . . . ) (the first
K terms equal to 2)
Table note: the two rows must not be mixed. The first row counts prime-factor
multiplicities, with total budget Ω(|AN|), each strict inclusion consuming at least one unit
of budget; the second row counts doublings, with total budget log2 I, each strict inclusion
at least doubling the index. Applying the length count of the first row to the free part,
or the doubling count of the second row to a finite group, is a misuse of the domain of
definition.
2.3
Index and Smith invariants of constant-rank towers
Suppose AN ∼= Zr and each ρ(N, M) has full rank (nonzero determinant). The image
LM = im ρ(N, M) is a sublattice of Zr. The Smith invariants d1 | d2 | · · · | dr of a full-rank
integer matrix satisfy | det | = Q di = [Zr : im]. The chain {LM} satisfies LM′ ⊆LM
7

(M ′ ≥M), and the relative index [LM : LM′] = [Zr : LM′]/[Zr : LM] is an integer, so the
index sequence forms a divisibility chain; a strict inclusion LM′ ⊊LM is equivalent to the
relative index being no smaller than 2, i.e. the index strictly multiplying by an integer
no smaller than 2; an inclusion of sublattices of equal index must be an equality. The
group-theoretic version of the same fact: if A is finite, the relative indices of the image
chain likewise form an integer divisibility chain, and strict inclusion is equivalent to the
relative index being an integer greater than 1.
The two counting lemmas below belong to different domains: Lemma A is used for the
finite-group towers of Section 3.1, Lemma B for the constant-rank free towers of Section
3.2. The prohibition of Section 2.2 is instantiated here as two mutually exclusive counting
rules: Lemma A counts prime-factor multiplicities, Lemma B counts doublings, and no
step of any argument may draw material across the rules.
Lemma 2.5 (Counting lemma, finite-group version). When A is a finite group, the number
of strict inclusions in the image chain {im ρ(N, M)}M≥N is at most Ω(|A|). [proved]
Proof: fix N and write LM = im ρ(N, M). As above, the relative indices form a
divisibility chain, and at a strict-inclusion step the relative index is an integer greater than
1, whose prime-factor multiplicity is at least one. For positive integers, Ω(ab) = Ω(a)+Ω(b)
(prime-factor multiplicity is additive over products); hence the prime-factor multiplicity of
the product of the relative indices of the steps equals the sum of the multiplicities of the
steps, while this product equals [A : LM], which divides |A|, whose multiplicity is at most
Ω(|A|). The number of strict steps is therefore at most Ω(|A|), and the chain is eventually
constant.
What is preserved: on finite-group towers ML holds automatically, and the mechanism
of this automatic holding is the finite budget of total prime-factor multiplicity. / Easily
misread as: this count can be applied to the free part.
The free part of Z has no
prime-factor-multiplicity budget, and Ωis not defined on it.
Lemma 2.6 (Counting lemma, free full-rank version). In a full-rank image chain in Zr,
if the index bound I = supM [Zr : LM] is finite, then the number of strict inclusions is
at most ⌊log2 I⌋; if I = ∞, then the number of strict inclusions is infinite and the chain
never stabilises. [proved]
Proof: the index sequence I(M) = [Zr : LM] is a divisibility chain, I(M) | I(M + 1).
If LM+1 ⊊LM, then [LM : LM+1] ≥2, hence I(M + 1) ≥2 · I(M); conversely, if
I(M + 1) = I(M) and LM+1 ⊆LM, then [LM : LM+1] = I(M + 1)/I(M) = 1, and the
inclusion must be an equality. Thus the strict-inclusion steps are exactly the steps of the
index chain that multiply by an integer no smaller than 2. When I is finite, starting from
the initial index 1 each step at least doubles, so the number of steps is at most ⌊log2 I⌋;
when I is infinite there are infinitely many doubling steps, the chain descends strictly all
the way down and is not eventually constant.
What is preserved: on full-rank free towers, the success or failure of ML is decided
entirely by the boundedness of the index sequence, and when bounded, the stabilisation window is controlled by log2 I. / Easily misread as: a strict descent appearing
within the window is judged as never stabilising. The image chain of the degree family
(2, . . . , 2, 1, 1, . . . ) descends strictly for the first K steps and is then constant, ML holds,
which shows that the correct criterion is the boundedness of the index rather than local
behaviour within the window.
8

2.4
The precise meaning of failure and three logical levels
Over field coefficients there is a standard chain of inference: levelwise homology finitedimensional ⇒the homology at each level is a finite-length module (dimension is length)
⇒a strictly descending image chain makes the length descend step by step ⇒ML holds
automatically ⇒lim
←−
1 vanishes; the whole chain imposes no additional constraint on
the transition maps. Transported to towers of modules over the integers, this chain of
inference fractures in the domain of definition at the free part: by Proposition 2.4, finite
length of a Z-module is equivalent to being a finite group, the free part Zr has no finite
length, and the length-counting tool is undefined on this part.
To prevent the three terms “fracture of the argument”, “failure”, and “necessary and
sufficient condition” from being used interchangeably in this paper, this section gives a
meta-level delimitation of the logical levels of the conclusions below. Note: this section is
a forward-looking location and a terminological convention for the theorems below; the
meta-statements internal to this section do not independently count as object-level proved
theorems; the corresponding object-level proofs are given in Chapters 3 and 4 respectively.
Level one: fracture of the argument. The sufficient condition over field coefficients
that relies on finite length no longer applies automatically to the free part of towers over
the integers. The fracture only records that a certain sufficient condition is no longer
universal; it does not assert that any class of towers must satisfy or must violate the
Mittag–Leffler condition. The root of the fracture is the boundary of the domain of
definition of the invariant: ℓand Ωhandle only the torsion part; rank, sublattice index,
and Smith invariants handle the free part; and the two toolkits must not be mixed.
Level two: failure is realisable. There exists a circle tower built from finite simplicial
complexes (construction in Section 4.1): each term is homotopy equivalent to the circle, the
Betti numbers are constantly β0 = β1 = 1, the integer-coefficient H1 ∼= Z; the transition
maps are degree powers d t−s (d ≥2), so that the image chain descends strictly and never
stabilises, the Mittag–Leffler condition fails, and lim
←−
1 ∼= Zd/Z̸ = 0. The same tower over
rational coefficients has transitions that are isomorphisms, and lim
←−
1 vanishes. Hence
failure is a phenomenon of morphism arithmetic brought about by the image contraction of
the transition maps on the ring of integers, not a necessary consequence of the coefficient
ring taken literally.
Level three: necessary and sufficient characterisation of failure. On the object class of
rank-one finitely generated circle towers, one can prove the equivalence of four conditions:
the Mittag–Leffler condition holds; lim
←−
1 = 0; the image-index sequence is bounded; the
degree-sequence arithmetic is tame (from some term on, di = 0 or |di| = 1). On this class,
failure of ML has a complete arithmetic characterisation; the two window theorems give
upper bounds on the number of strict steps for finite-group towers and for constant-rank
free towers respectively.
Terminology discipline: throughout this paper, “failure of the vanishing of lim
←−
1”
uniformly and exclusively refers to the level-two meaning: there exists a tower over the
integers with ML failing and lim
←−
1̸ = 0. This paper does not use, nor does it assert, the
blanket reading “all towers over the integers necessarily have lim
←−
1̸ = 0”. Finite-group
towers and full-rank free towers of bounded index remain towers over the integers that
satisfy ML and have lim
←−
1 = 0.
Meta-level dependency note: the object-level proved results of Sections 2.1–2.3 of this
chapter include only the Milnor exact sequence, the six-term sequence, the domain of
definition of length, Lemma A, and Lemma B. Level one above is a direct corollary; levels
9

two and three depend on the constructions and theorems of Chapters 3 and 4. Hence
the object-level proved conclusions internal to this chapter are strictly limited to the
derivations internal to Sections 2.1–2.3; levels two and three belong to forward-looking
location and are not included in the [proved] entries of this chapter. When the three-level
delimitation here is cited later, the corresponding object-level proofs are still traced back
to Chapters 3 and 4.
Ground-level self-consistency reminder: all meta-statements of this subsection (terminological conventions, dependency bookkeeping, and risk and limitation notes) are
not object-level mathematical propositions and do not participate in the deduction of
the chain of theorem equivalences; if this subsection is cited later, only the object-level
corollaries marked [proved] in Proposition 2.7 are cited, and the meta text serves only as
a reading aid.
Theorem 2.7 (Three-level delimitation of failure and terminology discipline). By “failure
of the vanishing of lim
←−
1” this paper uniformly means only: there exists a tower over the
integers for which ML fails and lim
←−
1̸ = 0; the paper neither asserts nor uses the reading “for
every tower over the integers, lim
←−
1 fails to vanish”. At the object level, finite-group towers
(the direction of Section 3.1) and full-rank free towers of bounded index (the direction of
Section 3.2) are both towers over the integers satisfying ML and hence lim
←−
1 = 0, which
coexists with the scope delimitation of the term “failure” above. [proved]
The [proved] tag is restricted to object-level mathematical facts: the level-one fracture
of the argument follows directly from Proposition 2.4; the level-two object-level proof that
failure is realisable comes from the circle-tower construction of Section 4.1; the level-three
object-level proof of the necessary and sufficient characterisation comes from the main
theorem, Theorem 3.5. The term “failure” throughout this paper strictly observes the
terminology discipline above.
Proof: Level one: Proposition 2.4 gives that finite length corresponds only to finite
groups, and the free part has no finite length; hence the finite-length argument over field
coefficients cannot be transported directly to the free part. Level two: see the circle-tower
construction of Section 4.1; the object data of the geometric tower are constant, and the
failure of ML comes from the arithmetic of the transition maps. Level three: see Theorem
3.5, the fourfold equivalence for rank-one finitely generated circle towers; meanwhile, the
non-finitely-generated counterexample of Section 4.4 marks the non-removability of the
two hypotheses “finite generation” and “rank one”.
What is preserved: the argument of this paper is organised as a chain of implications:
fracture of the domain of definition (2.2) ⇒failure realisable (4.1) ⇒necessary and
sufficient characterisation (3.5); the object-level proofs of the levels belong to different
chapters and do not circularly cite one another.
/ Easily misread as: “the integer
coefficients themselves cause the failure of lim
←−
1”; the correction: the coefficient ring only
determines which counting invariants are available, failure is driven by morphism patterns
of unbounded degree growth, and the comparison of the same circle tower over Q and
over Z is precisely the evidence.
Risk and limitation note: 2.5 cites 3.3, 4.1, and 4.4 in a forward-looking manner; the
internal object-level theorems of this chapter do not depend on these later chapters. The
fourfold equivalence depends strictly on rank one plus finite generation; the boundary
of the hypotheses is marked explicitly by the counterexample of 4.4 and may not be
generalised outward away from the hypotheses. All meta text of this section is not an
10

object-level proposition; formal citation should trace back to the parts marked [proved] in
Proposition 2.7.
3
The Positive Theorem
3.0
The Main Thesis and Precise Meaning of Failure
Before proceeding to the specific theorems, we fix the logical hierarchy of the conclusions
of the whole paper into three layers and stipulate that the term “failure” is used exclusively
in the sense of the second layer. These three layers were defined in Section 2.4; they are
consolidated here into the positive main thesis, which serves as the pivot of the chapter.
First layer: breakdown of the argument. The reasoning chain for field coefficients
homologically finite-dimensional at each level
⇒each level is a module of finite length
⇒strictly decreasing image chain forces length to drop
⇒Mittag–Leffler automatically holds
⇒
1
lim vanishes
breaks at the first ring on the free part for integer coefficients. The breakdown point
lies at the boundary of the domain of definition of the length invariant (Statement 2.4
and the conventions of Preliminary Chapter 2.2). The breakdown only says that the free
sufficient condition for field coefficients no longer applies automatically; it does not assert
that every tower necessarily violates the Mittag–Leffler condition.
Second layer: failure is realisable. There exists an N-indexed tower of finite simplicial
complexes — the circle tower (construction and verification in Section 4.1, proved)
— each term homotopy equivalent to S1, with constant Betti numbers β0 = β1 = 1,
integral H1 ∼= Z for all terms, and transition degree dt−s (d ≥2). This tower has a
strictly decreasing image chain that never stabilises, the Mittag–Leffler condition fails, and
Theorem 3.5 of this chapter gives lim1 ∼= Zd/Z̸ = 0. The same tower induces isomorphisms
under Q coefficients and satisfies lim1 = 0. Therefore the driving factor of failure is the
morphism-theoretic arithmetic fact that the image of the transition map strictly shrinks
over Z, not the literal reading “integer coefficients”. All occurrences of “failure of vanishing
of lim1” in this manuscript refer solely to this layer; the manuscript does not claim nor
adopt the reading “lim1 does not vanish for all integer-coefficient towers”. Towers of
finite groups (the direction of Theorem 3.2) and full-rank free towers with bounded index
(the direction of Theorem 3.3) are integer-coefficient towers satisfying the Mittag–Leffler
condition and hence lim1 = 0.
Third layer: necessary and sufficient conditions for failure. Theorem 3.5 proves the
equivalence of four conditions on rank-one, finitely generated circle towers: the Mittag–
Leffler condition; lim1 = 0; the index sequence of images is bounded for every N; the degree
sequence is arithmetically tame (all terms are 0 or units from some point onward). On
this class of objects, failure of Mittag–Leffler admits an exact arithmetic characterisation,
and the failure mechanism is fully arithmetised.
This yields the main thesis of the manuscript, which consolidates the three positive
theorems of this chapter and the no-go results of the negative-theorem chapter into a
single statement.
11

Statement 1 (Main Thesis). In finitely generated constant-rank free towers, object-level
data — rank, Betti numbers, homotopy type, torsion, number of generators — cannot
bound the Mittag–Leffler condition; the Mittag–Leffler condition is determined by the
integer divisibility pattern of the transition maps. Precisely, on circle towers:
Mittag–Leffler failure ⇐⇒
1
lim̸ = 0
⇐⇒the index sequence of images is unbounded
⇐⇒the degree sequence is not eventually all units.
Moreover, there exists no window function defined on termwise object data that can
uniformly bound the stable index of each level (the no-go part is proved in Section 4.4).
Proved.
Proof. The positive part is jointly supported by Theorem 3.2, Theorem 3.3 and Theorem
3.5: the first two supply exact windows on two domains, and the third gives the four-way
equivalence on circle towers. The no-go part is furnished by the tower family T(K) in
Section 4.4, for which all termwise data are constant across the family while the level-0
stable index ranges over all natural numbers; no function reading only termwise object
data can bound it uniformly. The conjunction of the two parts yields the main thesis.
Preserved meaning: the conclusions of the manuscript are organised into a closed
structure of one positive and one negative direction. The positive side gives an arithmetic
decision rule for Mittag–Leffler and the necessary and sufficient characterisation on
circle towers; the negative side gives a general obstruction that object-level data cannot
bound a window, thereby fixing the hypothesis boundary. Common misreading: “integer
coefficients themselves cause failure of vanishing of lim1”. Correction: the coefficient ring
only determines which invariants are available for counting; failure is driven by unbounded
growth of the divisibility pattern of transition degrees. The direct comparison of the circle
tower over Q and over Z is the immediate evidence.
3.1
Exact Window for Finite Length
Theorem 3.1 (Exact Window for Finite Length). Let {AN} be an N-indexed inverse
system where each AN is a finite group. Then the system satisfies the Mittag–Leffler
condition and lim1 AN = 0. For every N, the number of strict inclusions in the image
chain {im ρ(N, M)}M≥N is at most Ω(|AN|), where Ω(|AN|) denotes the total number of
prime factors of |AN| counted with multiplicity. Its first stabilisation index M0(N), the
minimal M such that the image chain is constant from M onward, satisfies
M0(N) ≤N + Ω(|AN|).
This bound is sharp for the first stabilisation index. Proved.
Proof. Fix N. By Lemma A of the preliminary chapter, the number of strict inclusions
in the image chain is at most Ω(|AN|), so the image chain eventually stabilises, the
Mittag–Leffler condition holds, and lim1 = 0 follows from Statement 2.2. Write the
number of strict steps as K ≤Ω(|AN|). The last strict inclusion occurs no later than the
transition M →M + 1 with M ≤N + K −1, so the first stabilisation index satisfies
M0(N) ≤N + K ≤N + Ω(|AN|).
12

Sharpness is achieved by towers of cyclic groups: take AN = Z/pk and transitions
given by mod-p quotient maps. The level-N image chain is exactly piZ/pk for i = 0, . . . , k,
with exactly k = Ω(|AN|) strict inclusions, and the first stabilisation index is exactly
N + k. Both upper bounds are attained simultaneously: each quotient map multiplies the
index by p, consuming one unit of prime-factor multiplicity budget per step.
Preserved meaning: on finite-group towers, the Mittag–Leffler condition and vanishing
of lim1 are free gifts, and the quality of this gift can be quantified precisely by the total
prime multiplicity, with an achieving family for the window upper bound. Common
misreading: the Ωcounting can be applied to the free part. The free part of Z has no
prime-factor multiplicity budget, so this counting is undefined there.
3.2
Exact Window for the Constant-Rank Free Case
Theorem 3.2 (Exact Window for the Constant-Rank Free Case). Let {AN} be an Nindexed inverse system such that each AN ∼= Zr and each ρ(N, M) has full rank. Fix
N, write LM = im ρ(N, M), I(M) = [Zr : LM] (which forms a divisibility chain), and
I = supM I(M). Exactly one of the two mutually exclusive cases holds:
(i) I = ∞: the image chain never stabilises, and the Mittag–Leffler condition fails at
level N.
(ii) I < ∞: the image chain eventually stabilises; the number of strict inclusions is at
most ⌊log2 I⌋, and the first stabilisation index satisfies
M0(N) ≤N + ⌊log2 I⌋.
Important correction: the above inequality is a tight upper bound. The achieving family
realises the first stabilisation index exactly as N + ⌊log2 I⌋. The form M0(N) ≤N +
⌊log2 I⌋+ 1, common in the literature and the initial draft, is a legitimate loose upper
bound obtained by relaxing one extra step outward. No example attains this +1 margin, so
it may no longer be called an “exact bound”. The original statement “this bound is exact”
must be re-registered by distinguishing tight and loose versions. Proved.
Sharpness is explained by rank: for r = 1, take a degree sequence whose first K entries
are 2 and all subsequent entries are 1. The index chain is 1, 2, 4, . . . , 2K, 2K, . . . , with
exactly K = log2 I strict inclusions and first stabilisation index N + K, attaining the tight
upper bound N + ⌊log2 I⌋, one unit smaller than the loose bound. For r > 1, take powers
of the transition diag(2, 1, . . . , 1); the index multiplies by exactly 2 each time, I = 2K
after K steps, and the number of strict steps is K = ⌊log2 I⌋, again attaining the tight
version.
Proof. By Lemma B, a proper inclusion in the divisibility chain I(M) occurs precisely at
steps where the index at least doubles. If I < ∞, the number of strict steps is bounded by
⌊log2 I⌋and the chain eventually stabilises; if I = ∞, the number of steps is infinite and
the chain never stabilises. The two cases are mutually exclusive and exhaustive. In case (ii),
write the number of strict steps as K ≤⌊log2 I⌋. The last strict inclusion occurs no later
than the transition M →M +1 with M ≤N +K −1, so M0(N) ≤N +K ≤N +⌊log2 I⌋.
When the Mittag–Leffler condition holds, lim1 = 0 follows from Statement 2.2.
13

Remark: the native upper bound produced by the proof derivation is N + ⌊log2 I⌋.
Writing N + ⌊log2 I⌋+ 1 is a weaker inequality obtained by additional outward relaxation;
it is true, but no example attains this relaxed bound. Sharpness statement: the achieving
family attains the tight upper bound N + ⌊log2 I⌋; the version with +1 is merely a valid
loose bound and cannot be called exact. Achieving constructions exist for both r = 1 and
r > 1.
Preserved meaning: success or failure of the Mittag–Leffler condition for full-rank free
towers is determined entirely by boundedness of the index sequence; the tight window
is controlled by ⌊log2 I⌋; the loose version holds but has no achieving family. Common
misreading: treating the +1 in the loose upper bound as an attainable tight boundary,
and confusing “the inequality holds” with “the bound is exactly attainable”.
Note on the CRG sufficiency gap: this is a downgrade of a strong claim without
altering the internal algebraic derivation of the proof; only the strength of the external
assertion is corrected. No auxiliary lemmas or transitional patches are added, avoiding
the risk of patch inflation.
Remark 3.3 (Correct Form of the Stability Criterion). A degree sequence (2, . . . , 2, 1, 1, . . . )
has an image chain that strictly decreases for K steps then becomes constant; the Mittag–
Leffler condition holds and lim1 = 0. Therefore any criterion that declares permanent
instability as soon as a strict decrease appears within the window is false. The correct
criterion is the index boundedness of Theorem 3.3, a global property rather than local
behaviour within a window. Proved.
Proof. The index chain 1, 2, . . . , 2K, 2K, . . . for this degree sequence has upper bound
I = 2K. By case (ii) of Theorem 3.3, the image chain stabilises. The first K steps of the
level-0 image chain are strictly decreasing, which shows that “having undergone strict
decrease” is compatible with “permanent stabilisation”. Any criterion based on local
decrease will misclassify this family.
Preserved meaning: the window theorem gives a global boundedness criterion; local
decrease is not evidence of failure. Common misreading: the appearance of a strict
decrease step foreshadows Mittag–Leffler failure. This family, with K strict decreasing
steps followed by constancy, is a direct counterexample.
3.3
Main Theorem: Four-Way Characterisation of Vanishing for
Rank-One Circle Towers
Theorem 3.4 (Main Theorem). Let {AN} satisfy AN = Z and let ρ(N, M) be multiplication by
m(N, M) =
Y
N≤i<M
di,
di ∈Z.
The following four conditions are equivalent:
(i) (Mittag–Leffler) For every N, the image chain {im ρ(N, M)}M≥N eventually stabilises.
(ii) lim1 AN = 0.
(iii) (Index boundedness) For every N, supM[Z : im ρ(N, M)] < ∞. In this case the image
chain stabilises and the relative index [im ρ(N, M) : im ρ(N, M + 1)] is eventually
14

identically 1. If some di = 0, the image chain is identically 0 from level i + 1 onward
and is read as a stabilised chain.
(iv) (Arithmetic tameness) There exists N0 such that for every i ≥N0, either di = 0 or
|di| = 1.
The proof proceeds in four stages: construction, obstruction, extremality, and completeness. Proved.
(i) Mittag–Leffler
(ii) lim
←−
1 = 0
(iv) degree arithmetic tame
(iii) index bounded
unbounded valuation at some prime: truncate p-adics, assemble by CRT
infinitely many primes, each valuation bounded: diagonal recursion
navy = the four equivalent conditions
amber = the constructive route
Figure 1: The four-way characterisation of Theorem 3.5 on rank-one circle towers. Mittag–Leffler,
vanishing of lim
←−
1, boundedness of the image index and eventual tameness of the degree sequence
stand or fall together. The amber box records what the proof does when they fail: the obstruction
class is not merely asserted to exist but constructed, by truncating p-adic integers and assembling
with the Chinese remainder theorem in the unbounded-valuation case, and by a diagonal recursion
in the bounded-valuation case.
First stage (construction). First handle degenerate factors: if some di = 0, then
ρ(N, M) = 0 for all M > i, the image chain is identically zero, and (i), (ii), (iv) hold
directly. Condition (iii) also holds under the reading “the zero chain is regarded as
stabilised with relative index identically 1”. From now on assume all di̸ = 0, and replace
di by |di|: the image m(N, M)Z = |m(N, M)|Z depends only on the absolute value.
Write MN = Q
i<N di (M0 = 1). The levelwise map u 7→MN · u gives an isomorphism
between the system {AN} and the inclusion tower {MNZ ⊆Z}: the coherence condition
m(N, M) · MN = MM holds exactly. The levelwise short exact sequence
0 →{MNZ} →{Z} →{Z/MN} →0
has {Z} with identity transitions, constant image chain, Mittag–Leffler condition satisfied
and lim1 = 0. The system {Z/MN} consists of surjective maps between finite groups; by
Theorem 3.2 it satisfies the Mittag–Leffler condition and lim1 = 0. The six-term sequence
(Statement 2.1) yields
0 →lim MNZ →Z →lim Z/MN →
1
lim AN →0,
and lim MNZ = T
N MNZ. When the index is unbounded, MN →∞. For any nonzero
integer x, eventually |MN| > |x|, so x /∈MNZ and T
N MNZ = 0. The six-term sequence
then gives
1
lim AN ∼= (lim Z/MN)/Z,
15

where the quotient is lim Z/MN modulo the image of lim Z = Z, i.e. modulo the integer
diagonal, not modulo a fixed integer. Conversely, if the di are eventually all ±1, then MN
is eventually constant, T
N MNZ = MNZ̸ = 0, the quotient vanishes, and lim1 AN = 0,
consistent with condition (iv).
Second stage (obstruction). Prove that (ii) implies (iii) by contrapositive: unbounded
index implies lim1̸ = 0. Two equivalent formulations are clarified first. First, the index
sequence supM[Z : im ρ(N, M)] is unbounded if and only if the sequence {|di|} contains
infinitely many terms at least 2: if only finitely many |di| ≥2, then MN is constant
from some point onward (multiplication by a unit does not change the image), so the
index is bounded; the converse is obvious. Call a step N with |dN| ≥2 a growth step.
Unboundedness of the index is equivalent to infinitely many growth steps. Second, the
case di = 0 was already placed into the trivial branch in the first stage, and di has been
replaced by |di|, so all di below are nonzero. The modulus used to kill a candidate integer
(the killing modulus) is always |dN|. Under this premise, two cases are treated.
Case A: there exists a prime p such that the valuation vp(MN) is unbounded above.
Write MN = peNnN with p ∤nN and eN increasing without bound. Take α = P εkpk ∈Zp,
with digits εk not all zero and not eventually zero (for example, εk = 1 for even k, εk = 0
for odd k), so α /∈Z. Let bN = P
k<eN εkpk. Define aN ∈Z by the Chinese remainder
theorem: aN ≡bN (mod peN) and aN ≡0 (mod nN). Then MN divides aN+1 −aN:
modulo peN, both sides are congruent to bN (since eN+1 ≥eN and bN+1 only adds higher
digits); modulo nN, nN | MN | MN+1 and aN+1 ≡0 ≡aN. Thus (aN) is a compatible
family. If it came from an integer c, then c ≡bN (mod peN) for all N, so the p-adic
expansion of c agrees with α, forcing c = α ∈Z, a contradiction. This case yields a
nonzero obstruction class.
Case B: every prime valuation is bounded, yet infinitely many primes divide MN.
Growth steps remain infinite (first formulation). Enumerate the integers as c1, c2, . . . and
assign cj to the j-th growth step in increasing order of N; infinitely many growth steps
guarantee every cj receives an assigned step. On a growth step N assigned to cj, choose
the increment sN by the following rule: set t = cj −aN where j is the index of the integer
assigned to this step. If MN ∤t, take sN = 0. If MN | t, write k = t/MN ∈Z and choose
sN ∈{0, 1, . . . , |dN| −1} such that sN̸ ≡k (mod |dN|). Since |dN| ≥2, there are at least
two residue classes, so such an sN always exists. Then set aN+1 = aN + MN · sN. On
non-growth steps take sN = 0 (here MN+1 = MN, the index does not change, and there is
no killing capacity or killing requirement). Three properties are verified pointwise.
1. Compatibility is preserved: aN+1 −aN = MN · sN is a multiple of MN regardless
of sN, so aN+1 ≡aN (mod MN) always holds and (aN) is a compatible family for
{Z/MN}.
2. The assigned integer is killed at this step: if MN ∤cj −aN, then after setting
sN = 0 we still have MN ∤cj −aN+1, and hence MN+1 ∤cj −aN+1. If MN | cj −aN,
then cj −aN+1 = MN(k −sN). By choice, k −sN is not divisible by |dN|, and
|MN+1| = MN|dN|, so MN+1 ∤cj −aN+1. Both branches give killing at this step.
3. Once killed, an integer remains killed: suppose some integer c satisfies MN ∤c −aN
at step N. For all N ′ > N, the increment aN′ −aN is a sum of multiples of MN
(MN | Mi for i ≥N), so c −aN′ ≡c −aN̸ ≡0 (mod MN). Since MN | MN′, we
have MN′ ∤c −aN′. Non-divisibility propagates along the chain; once killed, c stays
killed.
16

By (ii) and (iii), every integer cj is killed after its assigned step, so no integer c satisfies
MN | c −aN for all N, and (aN) defines a nonzero class in lim1. The two cases together
show: Mittag–Leffler failure =⇒lim1̸ = 0, i.e. (ii) =⇒(iii). This construction does not
rely on the Chinese remainder theorem and uses only coordinatewise residue selection, so
it works for the case where infinitely many primes divide MN, complementing the CRT
assembly of Case A.
Third stage (extremality). Take the constant sequence di = d ≥2. Then MN = dN,
the index function attains the exact value [Z : im ρ(s, t)] = dt−s, the growth exponent is
exactly t −s, and d = 2 is the minimal per-step growth for which lim1 is nonzero. By
the computation in the first stage, lim1 ∼= Zd/Z, where Zd is the d-part of the profinite
completion, i.e. Zd ∼= Q
p|d Zp (for prime d, the usual ring of p-adic integers; Serre 1973).
An explicit element: 1/(d + 1) ∈Zd \ Z. Since d + 1 is coprime to every prime p | d, it is
invertible in each Zp, yet the equation (d + 1)m = 1 has no integer solution. For d = 2
this is 1/3; its truncations modulo 2k are a4 = 11, a8 = 171, a12 = 2731 for k = 4, 8, 12,
pairwise compatible with no integer having these residues. This numerical record matches
the machine-check result of Assertion C4 in the machine-check chapter. The numerical
source of that assertion is registered as self-verified by this manuscript; it is evidence, not
a theorem constant, and the proof of this theorem does not depend on any numerical
validation.
Fourth stage (completeness). The directional completeness is listed itemwise. (i) =⇒
(ii) is the standard theorem from Statement 2.2. (i) ⇐⇒(iii) follows from the equivalence
on index chains: a proper inclusion occurs exactly when the index at least doubles (see the
proof of Lemma B in the preliminary chapter) and boundedness of the divisibility chain.
When di = 0, condition (iii) is read as the zero chain being stabilised by the convention
of the first stage. (iii) ⇐⇒(iv): a divisibility chain of nonzero integers is bounded if
and only if its terms are eventually 1; in the trivial branch with di = 0, (iii) reads as
stabilised zero chain under the first-stage convention, and di = 0 is an admissible entry
in (iv) under “eventually zero or unit”. Finally, the hypothesis boundary is marked: the
proof of (ii) =⇒(i) uses rank one. Section 4.4 gives an explicit example of a non-finitely
generated tower with lim1 = 0 but Mittag–Leffler failure (proved, see that section for
proof). It is not a counterexample to this theorem: the proof of the converse direction
uses rank one and finite generation, and the role of the example is to show that these
hypotheses cannot be removed. The same section contains the no-go family showing that
object-level data cannot bound a window, forming a negative counterpart to the positive
part of Statement 3.1 and closing the hypothesis boundary.
Preserved meaning: for circle towers, Mittag–Leffler, vanishing of lim1, index boundedness, and arithmetic tameness of degrees are equivalent. When Mittag–Leffler fails, the
proof explicitly produces a nonzero obstruction class, and the failure mechanism is fully
arithmetised as the divisibility pattern of the degree sequence. Common misreading: the
four-way equivalence holds for general module towers, or “Mittag–Leffler ⇐⇒lim1 = 0”
holds unconditionally. This equivalence holds only for rank-one, finitely generated circle
towers. Equivalence for general finitely generated abelian group towers of rank at least
two is an open problem (see the open-problem chapter), and the converse direction has
explicit counterexamples on non-finitely generated towers.
Risk and limitation summary:
1. The converse direction (ii) =⇒(i) of Theorem 3.5 depends on both rank one and finite
generation. Rank one is used throughout the CRT assembly and diagonalisation,
both relying on the ideal lattice structure of Z; non-removability of finite generation
17

is demonstrated by the counterexample in Section 4.4. All positive conclusions of
this chapter (Theorem 3.2, Theorem 3.3, and (i) =⇒(ii) of the main theorem) hold
without rank restrictions.
2. The window constant ⌊log2 I⌋in Theorem 3.3 requires full-rank transitions; degenerate transitions with zero determinant are outside the scope of that theorem. The
constant is a tight upper bound; the form with +1 is only a loose bound and is
registered separately in Section 3.2 and Registration 4.4.
3. The identification lim1 AN ∼= (lim Z/MN)/Z in the first stage requires unbounded
index to guarantee T MNZ = 0. The degenerate case where di is eventually ±1 is
read separately to give lim1 = 0. The two cases are exhaustive and disjoint.
4. Every step of the proof of the main theorem relies only on the six-term sequence
and two counting lemmas from the preliminary chapter; there is no cross-layer cyclic
dependency.
4
The Negative Theorem and the Extremal Case
4.1
Geometric Realisation: Circle Towers
For n ≥3, let Cn denote the simplicial circle with vertex set Z/n and oriented edges
ei = (i, i + 1). We have H1(Cn; Z) = Z, generated by the fundamental cycle z = P ei.
Fix d ≥2 and set Kt = C3dt. The transition maps are induced by the vertex map
j 7→j mod 3ds for s ≤t. This vertex map is simplicial and orientation-preserving: each
residue class modulo 3ds has exactly dt−s representatives in 0, . . . , 3dt −1. It therefore
sends the fundamental cycle on H1 to dt−s · z′, inducing multiplication by dt−s. The
compatibility φ(r, s) ◦φ(s, t) = φ(r, t) follows directly from transitivity of the modulo
operation. Thus {(Kt)} is a tower of finite simplicial complexes indexed by N, each term
homotopy equivalent to S1, with constant Betti numbers β0 = β1 = 1; the entire tower has
a single homotopy type. The homological identification of the tower — rank and generator
of the cyclic H1, degree of the induced multiplier, multiplicativity of composite degrees —
has been verified line by line by machine-check assertions C1, C2, C3 in the machine-check
chapter. Its numerical sources are registered as self-certified machine checks for this paper;
these are evidence rather than fixed theorem constants, and the proof of the theorem
below does not depend on these numerical values.
Theorem 4.1 (Realisation of Mittag–Leffler failure and nonvanishing lim
←−
1 on integer-coefficient circle towers). The circle tower above satisfies:
over Q, the transitions are isomorphisms, the Mittag–Leffler condition holds, and lim
←−
1 H1(·; Q) = 0;
over Z, im ρ(s, t) = dt−sZ ⊊Z, the image chain decreases strictly and never stabilises, the Mittag–Leffler condition fails, and by Theorem 3.5 (Main Theorem, proved),
lim
←−
1 H1(·; Z) ∼= Zd/Z̸ = 0.
Proof. Over Q, multiplication by the nonzero rational dt−s is an automorphism, the images
are surjective, Mittag–Leffler holds levelwise, and lim
←−
1 = 0 follows from Statement 2.2.
Over Z, the images shrink strictly: dt−sZ is a proper ideal of Z and decreases strictly as
t −s increases. Hence the image chain {dt−sZ}t≥s at level s decreases strictly and never
stabilises, so Mittag–Leffler fails. The computation of lim
←−
1 is given in the third step of
the Main Theorem: the levelwise isomorphism u 7→dt · u identifies the geometric tower
18

with the inclusion tower {dtZ ⊆Z}. The six-term sequence from the levelwise short exact
sequence 0 →{dtZ} →{Z} →{Z/dt} →0 (Statement 2.1) agrees with the reading of
the Main Theorem, yielding lim
←−
1 ∼= Zd/Z̸ = 0.
The failure does not arise from any object-level instability: all terms are circles. Over
Q, the transition u 7→dt−su is an isomorphism; over Z, it is multiplication by dt−s, whose
image dt−sZ shrinks strictly. The full family of object-level data is constant.
Corollary 4.2. The conclusion that Mittag–Leffler holds automatically and lim
←−
1 vanishes
automatically over Q can fail over Z, and such failure can be realised by a tower that is
completely tame at the object level: constant Betti numbers, a single homotopy type, and
levelwise free homology of rank one. For this family of circle towers, and for the class
of functions considered in Theorem 4.5 that only read termwise object data, geometric
hypotheses constrained only to the object level cannot exclude this failure phenomenon. No
unrestricted universal claim is made in this paper.
Proof. The tower of Theorem 4.1 satisfies all stated object-level conditions while lim
←−
1̸ = 0,
furnishing the required realisation of failure. Since every term and every level of homology
of the failing tower is levelwise isomorphic to the corresponding term of the identity tower,
any hypothesis that only reads object-level data evaluates identically on both towers and
cannot distinguish them.
Reading for preservation: there exist geometric towers that are completely tame at
the object level for which Mittag–Leffler fails and lim
←−
1̸ = 0, so object-level finiteness does
not guarantee Mittag–Leffler. / Commonly misread as: “lim
←−
1 generally fails over Z.” This
corollary asserts only existence, not that all integer-coefficient towers behave this way;
Theorems 3.2 and 3.3 point in the opposite direction.
4.2
Number-theoretic Criterion via Degrees
Proposition 4.3 (Degree criterion for circle towers). Let a tower of finite complexes each
homotopy equivalent to S1 have integer-coefficient H1 transition degrees m(N, M) ∈Z.
The image chain at level N is the ideal chain (m(N, M)) ⊆Z, and:
1. Mittag–Leffler holds at level N if and only if the ideal chain is eventually constant;
2. unboundedness of |m(N, M)| in M is a sufficient condition for Mittag–Leffler failure;
3. if m(N, M) = 0, then the image chain becomes identically the minimal element 0
from that point onward.
Proof. The transition on H1 is multiplication by m(N, M), with image m(N, M)Z =
(m(N, M)). In a principal ideal domain, (m) ⊇(m′) if and only if m divides m′; strict
inclusion corresponds to strictly increasing absolute value in the nonzero case. Therefore
the image chain stabilises if and only if the absolute value is eventually constant, proving
(i). If |m(N, M)| is unbounded, the absolute value is never eventually constant and the
chain does not stabilise, giving (ii). When m(N, M) = 0, the transition is the zero map,
so im ρ(N, M ′) = 0 for all M ′ ≥M, and the chain is identically 0 from that point, giving
(iii).
19

For circle towers, by Theorem 3.5 (Main Theorem, proved), unboundedness of
|m(N, M)| is not merely sufficient for Mittag–Leffler failure but equivalent to lim
←−
1̸ = 0.
Clause (ii) of this proposition is a direct reading of condition (iii) of the Main Theorem
on the ideal chain (m(N, M)).
Reading for preservation: the vanishing problem for circle towers is purely a problem
of divisibility patterns — Betti numbers are irrelevant (all equal to 1), homotopy type
is irrelevant (all equal to S1), and the complex itself is irrelevant; only the divisibility
behaviour of the degree sequence matters. / Commonly misread as: object-level geometric
hypotheses can constrain divisibility patterns. They cannot: divisibility patterns attach
to morphisms, and the Main Theorem together with the no-go theorem (Theorem 4.5)
show that object-level data are completely blind to them.
4.3
Extremal Families and Exact Constants
This section collects the exact constants of the paper together with their achieving families
as a consolidated registration for cross-section citation.
Registration 4.4 (Master ledger of extremal constants).
1. Window constant for the finite case: the upper bound on the number of strict inclusions is Ω(|AN|), achieved
by the tower Z/pk with modulo-p quotient maps; the bound on the first stabilisation
index N + Ω(|AN|) is also achieved (Theorem 3.2).
2. Window constant for the free case: tight upper bounds are the number of strict
inclusions ⌊log2 I⌋and the first stabilisation index N + ⌊log2 I⌋, where I is the index
bound. For r = 1, this is achieved by the degree sequence (2, . . . , 2, 1, 1, . . . ); for
r > 1, by powers of the transition diag(2, 1, . . . , 1) (Theorem 3.3). The form with
+1, M0(N) ≤N + ⌊log2 I⌋+ 1, is registered only as a valid loose upper bound,
carries no “exact” label, and has no associated achieving family.
3. Minimal growth for nonvanishing: in circle towers with lim
←−
1̸ = 0, every growth
step satisfies |di| ≥2, so the index at least doubles on that step. A step with
di = ±1 leaves the index unchanged and does not count toward growth. The family
with constant degree 2 gives lim
←−
1 = Z2/Z and exactly doubles the index on every
growth step, attaining minimal growth. Explicit nonzero classes are 1/3 (d = 2) and
1/(d + 1) for general d.
4. Rigidity: nonvanishing of lim
←−
1 is uniquely determined by the prime-divisibility
pattern of the transition degrees (the supernatural number), independent of combinatorial details of the complex. Subdivision does not change degrees, and cofinal
subsystems preserve Mittag–Leffler and lim
←−
1 (Weibel 1994, §3.5). This rigidity is
therefore invariant under all common refinements and reindexings.
Proof. The four items are supported respectively by Theorem 3.2, Theorem 3.3, the third
step of the Main Theorem, and the second step of the Main Theorem; the achieving families
are verified in the proofs of the corresponding theorems. The distinction between tight and
loose bounds in item (2) comes directly from the derivation in §3.2: the native derivation
terminates at N + ⌊log2 I⌋, and the extra +1 is a relaxation outward. Justification for
the final sentence on rigidity: transitions induced by subdivision are isomorphisms on
H1 (degree ±1), and cofinal reindexing is a categorical equivalence preserving lim
←−and
lim
←−
1.
20

Reading for preservation: all tight window constants and minimal-growth constants
in the paper have achieving families; there are no vacuous upper bounds. The rigidity
clause states invariance under geometric details. Loose upper bounds are listed separately
to avoid being conflated with tight bounds. / Commonly misread as: “the index at least
doubles on every step.” The correct reading is “the index at least doubles on every growth
step”: steps with di = ±1 consume no growth budget. A second common misreading: the
form with +1 qualifies as an exact bound — it has no achieving family.
4.4
Reverse Construction: Nonexistence of a Window Function
(no-go)
Theorem 4.5 (no-go). There does not exist a function F defined on termwise object data
(rank, Betti numbers, torsion, number of generators; plus homotopy type for geometric
towers) such that the bound “the first stabilisation index at level N, M0(N) ≤N +
F(the above data at level N)” holds for all full-rank Zr towers.
Proof. Consider the family of towers {T(K)}, K ≥1: AN = Z with degree sequence
(2, . . . , 2, 1, 1, . . . ), where the first K entries equal 2. All terms of the family are isomorphic
to Z, with constant termwise object data: rank 1, no torsion, a single generator. Under
the geometric realisation as circle towers C3·2N, β0 = β1 = 1 and the homotopy type is
constantly S1. The index chain at level 0 is 1, 2, 4, . . . , 2K, 2K, . . . . By the counting in
Theorem 3.3, the first stabilisation index is exactly K. As K ranges over all natural
numbers, any F that only reads termwise object data at level N returns the same value
on every T(K) yet would be required to bound every K, which is a contradiction.
family index K
stabilisation index M0(0)
T(1)
1
T(2)
2
T(3)
3
T(4)
4
T(5)
5
T(6)
6
any bound read off termwise data
unbounded in K
every term of every T(K) is Z: rank 1, no torsion, one generator
amber = the stabilisation index M0(0) = K
grey = a bound read off termwise data
Figure 2: The no-go family of § 4.4. Each member T(K) has the degree sequence whose first K
entries equal 2 and whose later entries equal 1, so every term of every member is Z and every
termwise invariant — rank, Betti numbers, torsion, number of generators, homotopy type — is
constant in K. The stabilisation index at level 0 is exactly K, hence unbounded: no function of
termwise data can bound it, which is the contradiction of Theorem 4.5.
Reading for preservation: termwise hypotheses, no matter how strong — even “all terms
isomorphic to Z” — cannot upgrade levelwise conclusions to uniform window conclusions.
21

Window bounds can only come from hypotheses on morphism arithmetic (Mittag–Leffler or
its index formulation). / Commonly misread as: some stronger combination of object-level
data can salvage a window bound. The object-level data of this counterexample family
is already among the strongest possible forms (constant across the whole family); no
stronger data of the same type exists.
Theorem 4.6 (Second reverse construction: boundary of the finite-generation hypothesis).
Let TN = Q
k≥N Z/2 (direct product). For N ≤M, define ρ(N, M) : TM →TN by
(xk)k≥M 7→(0, . . . , 0, xM, xM+1, . . . ), padding zeros in coordinates k ∈[N, M) and copying
the remaining coordinates. This system satisfies:
1. ρ(N, M) is an injective group homomorphism, and ρ(N, M) ◦ρ(M, K) = ρ(N, K);
2. the image chain at level N decreases strictly with M, so Mittag–Leffler fails at level
N;
3. lim
←−TN = 0;
4. lim
←−
1 TN = 0.
Proof. Verify clause by clause. (a) Zero-padding discards no information, so the map
is injective; addition holds coordinatewise, so it is a group homomorphism. Padding
first on [M, K) then on [N, M) is equivalent to padding on [N, K), so the coherence
condition holds.
(b) im ρ(N, M) = {x ∈TN : x|[N,M) = 0}.
Increasing M by one
imposes an additional zero coordinate. The element whose M-th coordinate is 1 and
all others are zero belongs to im ρ(N, M) but not to im ρ(N, M + 1), so the image chain
decreases strictly and Mittag–Leffler fails at level N. (c) A compatible family requires
xN = ρ(N, M)(xM) for all M ≥N, so xN vanishes on [N, M) for all M, forcing xN ≡0
and lim
←−TN = 0. (d) Solve the Milnor equation d(t)N = tN −ρ(N, N + 1)(tN+1) = cN
coordinatewise: the N-th coordinate gives tN(N) = cN(N); for k ≥N + 1, the k-th
coordinate gives tN(k) = cN(k) + tN+1(k). Care is required with coordinate domains: the
k-th coordinate of Tj exists only when k ≥j. Therefore for k ≥N, the recursion for
tN(k) involves only finitely many cj(k) with N ≤j ≤k and terminates in finitely many
steps. Coordinates k < N lie outside the domain of TN and require no assignment, so
the recursion is restricted strictly to k ≥N and does not break the construction. The
expression tN(k) = Pk
j=N cj(k) is well-defined, d is surjective, and lim
←−
1 TN = 0.
Remark 4.7. The terms of this counterexample are not finitely generated, so it is not
a counterexample to the Main Theorem (Theorem 3.5). The proof of the converse of
the Main Theorem uses rank one and finite generation. The role of this theorem is to
demonstrate that the hypothesis cannot be dropped: once non-finitely generated terms
are permitted, “lim
←−
1 = 0
=⇒
Mittag–Leffler” fails. Together with Theorem 4.5, it
marks the exact hypothesis boundary of the Main Theorem: the former shows object-level
data cannot rescue window bounds, while this theorem shows finite generation cannot be
removed from the Main Theorem.
Reading for preservation: “finite generation” is an indispensable hypothesis in the
four-way equivalence of the Main Theorem, with an explicit witness: lim
←−
1 = 0 and Mittag–
Leffler failure coexist on the same non-finitely generated tower. / Commonly misread as:
this counterexample contradicts the Main Theorem. Their hypothesis domains differ: the
Main Theorem requires rank one and finite generation, while this tower is not finitely
generated; it is precisely a witness at the boundary.
22

Remarks on risks and limitations: First, the geometric realisation of Theorem 4.1
relies on the construction with 3dt vertices per level and degree exactly dt−s. More general
covering maps with arbitrary divisibility chains of degrees yield the same conclusion;
whenever the degree sequence is not eventually all units, the Main Theorem rules Mittag–
Leffler failure and nonvanishing lim
←−
1. Second, the no-go result of Theorem 4.5 applies
to function classes that only read termwise object data. Functions permitted to read
morphism data (such as initial segments of the degree sequence) are not covered by the
negation; indeed, boundedness of indices is itself such a morphism-level criterion (Theorem
3.3). Third, the terms of the counterexample in Theorem 4.6 are infinite direct products
and form a tower of non-finitely generated modules. Whether there exist towers of finitely
generated abelian groups of rank greater than one with lim
←−
1 = 0 and Mittag–Leffler
failure is an open extension of the Main Theorem boundary toward higher rank (see the
open-problems chapter); no claim is made in this paper. Fourth, the rigidity clause in
Registration 4.4 relies on the standard fact that cofinal subsystems preserve lim
←−/ lim
←−
1,
which holds for N-indexed towers of modules and requires separate verification for more
general index categories.
5
Consequences for the Axiom Programme
This chapter considers an object–morphism axiom programme for filtered geometric
systems from the literature, comprising three axioms: BB (uniform boundedness of Betti
numbers), FHT (finite homotopy type), and ISP (eventual constancy of the image chain,
i.e. the Mittag–Leffler condition); below we examine the logical weight of the three under
field coefficients and under integer coefficients. This paper does not re-establish this
external axiom framework; it only carries out a verification of logical consequences for that
existing programme, and the witnessing tower comes from the circle tower construction of
Section 4.1 of this paper. We first declare the terminological discipline of this chapter: the
assertion “BB and FHT together cannot guarantee the vanishing of lim1” means precisely
that there exists an integer-coefficient circle tower satisfying BB and FHT for which
lim1̸ = 0; it does not mean that every tower satisfying BB and FHT is of this kind. The
latter is a false proposition; the former is what this paper proves.
The three axioms of the programme are stated in terms of object-level data. BB
(uniform boundedness of Betti numbers): there exists a constant C such that the Betti
numbers of every sheaf in every dimension do not exceed C. FHT (finite homotopy type):
all sheaves take only finitely many homotopy types. ISP (image stabilisation): for each
sheaf N, the image chain {im ρ(N, M)}M≥N is eventually constant — this is the only one
of the three axioms that touches morphisms, and its content is by definition ML. Below
we derive these item by item according to the coefficient ring.
Statement 5.1 (Logical weight of the three axioms under field coefficients). When the
coefficients are a field, BB implies that the homology of each sheaf is a finite-dimensional
vector space, i.e. a module of finite length; by the counting mechanism in the direction of
Theorem 3.2, strict descent of the image chain forces the length to decrease at each step,
so ML holds automatically and the vanishing of lim1 holds automatically. In this case
ISP carries no substantive content (it is a restatement of a free gift), and FHT is even
less in question; the single axiom BB closes the entire programme. [Proved]
Proof: Under BB the homology groups of each sheaf are finite-dimensional, and a finitedimensional vector space is a module of finite length, the length being the dimension. For
23

any sheaf N, the image chain is a descending chain of submodules of a finite-length module;
each strict inclusion lowers the length by at least one, and the length is non-negative, so
the chain length does not exceed the initial dimension and the chain is eventually constant,
whence ML holds; lim1 = 0 follows from Statement 2.2. No requirement whatsoever is
imposed on the transition maps throughout, so the content of ISP is already implied by
BB, and the homotopy-type information constrained by FHT contributes nothing to the
conclusion.
What is preserved: under field coefficients, object-level finiteness (BB) and the
morphism-level condition (ISP) coincide, and the entire weight of the programme’s
closure is borne by the per-object data. / What is easily misread: that BB can replace
ISP under an arbitrary coefficient ring. Under integer coefficients BB yields only finite
rank; Z has rank one but infinite length, the finite-length count is undefined for the free
part, and the bearing relation breaks at the second ring.
Statement 5.2 (Logical weight of the three axioms under integer coefficients). When
the coefficients are Z, BB yields only finite rank and bounded torsion for the homology of
each sheaf; Z has rank one but infinite length, and the counting argument of Theorem
3.2 is invalid for the free part. BB and FHT together cannot guarantee the vanishing
of lim1: there exists a circle tower satisfying BB (β1 ≡1) and FHT (a single homotopy
type) with lim1 ∼= Zd/Z̸ = 0 (Theorem 4.1, [Proved]). The hypothesis that closes the
programme is precisely ISP, whose content is ML, i.e. the arithmetic tameness of the
transition degrees (condition (iv) of Theorem 3.5, [Proved]); and it cannot be deduced
from any object-level hypothesis — the no-go of Theorem 4.5 shows that no window
function defined on per-object data exists, and Corollary 4.2 shows that a tower that is
completely tame at the object level still fails ML. [Proved]
Proof: In three layers. First layer, the reading of BB under integer coefficients: the
homology of each sheaf is a finitely generated abelian group, its free part of rank controlled
by BB and its torsion of total multiplicity controlled by BB, but the free part Zr has no
finite length (Statement 2.4), so the prime-multiplicity budget of Theorem 3.2 does not
exist for the free part, and ML is no longer automatic. Second layer, existence: each term of
the circle tower of Theorem 4.1 is homotopy equivalent to S1, β0 = β1 = 1 is constant over
the whole tower, so BB and FHT hold, while by Theorem 3.5, lim1 H1(·; Z) ∼= Zd/Z̸ = 0.
Third layer, closure and non-derivability: ISP is by definition ML; on the circle tower, ML
holds if and only if the degree sequence is arithmetically tame (condition (iv) of Theorem
3.5), which is an arithmetic property of the transition maps; Theorem 4.5 proves that
no function reading only per-object data can uniformly bound the stabilisation index of
each sheaf, so the content of ISP cannot in principle be deduced from BB, FHT, or any
object-level combination thereof. The conjunction of the three layers yields the statement.
What is preserved: under integer coefficients the entire weight of the programme’s
closure shifts from object-level data to morphism arithmetic — ISP is the only substantive
axiom among the three, and its substantive content is the divisibility pattern of the
degrees. / What is easily misread: “BB + FHT cannot yield the vanishing of lim1” means
that for every tower satisfying BB and FHT, lim1 fails to vanish. On the contrary: a
full-rank free tower with bounded index satisfies BB and has vanishing lim1 (the direction
of Theorem 3.3); failure is a property of individual towers, driven by non-tameness of the
degree sequence.
From this we obtain the overall ledger at the level of the programme: under field
coefficients BB =⇒ISP, and the object-level axioms are self-sufficient; under integer
coefficients BB ∧FHT ⇏ISP, the object-level axioms are not self-sufficient, and the
24

programme is closed if and only if ISP (ML, arithmetic tameness) is taken as an axiom.
This corroborates, one positively and one negatively, the general thesis of Declaration 3.1:
the positive side gives the arithmetic verdict on ML, and here we give the load-bearing
position of that verdict within the axiom programme.
Statement 5.3 (Decidability boundary). The decidability claim falls into three tiers
according to the form of the input, with the following boundaries. First tier: towers
whose transitions are given by explicit integers — the circle tower as a degree sequence,
the constant-rank free tower as an integer matrix — where decidability of ML reduces
to checking the limiting behaviour of the corresponding arithmetic object (whether the
degree sequence is eventually all units, whether the Smith invariant sequence is eventually
constant), and among these only degree sequences of finite support (where all units from
some point on can be read off directly) are decidable. Second tier: degree sequences given
by a general computable rule, where “all units from some point on” is a Σ2-type arithmetic
condition (there exists N0 such that di = ±1 for all i ≥N0); one of its strictly weaker
consequences is the Π2-type condition “units occur infinitely often” (for every N there
exists M > N with dM = ±1), i.e. of the form ∀N∃M > N, the two are not equivalent,
and the direction of strength is Σ2 =⇒Π2. The halting problem can be encoded into the
strong condition — set di = 2 if the machine has not halted at step i, and di = 1 after
it halts, then ML holds if and only if the machine halts — so this paper does not claim
general decidability. Third tier: towers given abstractly, for which no decidability claim is
made. [Proved]
Proof: The reduction of the first tier is given directly by Theorem 3.5 and Theorem
3.3: on the circle tower, ML is equivalent to the degree sequence being eventually all units
or all 0, and in the finite-support case this property can be decided directly upon reading
out the sequence. Verification of the encoding in the second tier: in the degree sequence
produced by the given rule, if the machine halts, then di is constantly 1 from the halting
step on, the degree sequence is eventually all units, and ML holds; if the machine does
not halt, then di is constantly 2, the index is unbounded, and ML fails. Hence deciding
ML would decide halting. Three points of logical position must be clarified: first, the
quantifier structure of “eventually all units” is ∃N0∀i ≥N0 (di = ±1), a Σ2-type condition,
while the quantifier structure of “units occur infinitely often” is ∀N∃M > N (dM = ±1), a
Π2-type condition; the former implies the latter and the latter does not imply the former,
and the two are not interchangeable; second, the above halting encoding is one subclass,
which shows that a general decision procedure does not exist, but does not constitute an
argument for Π2-completeness — this paper claims only the two quantifier levels, strong
and weak, and does not claim Π2-completeness; third, the third tier has no input form
available for reduction, and where there is no claim there is no burden of proof.
What is preserved: decidability is strictly stratified — finite support is decidable,
general computable sequences are undecidable (with an explicit reduction), and no claim
is made for abstract towers; moreover the quantifier levels of the strong condition and the
weak consequence each hold and do not replace one another. / What is easily misread:
that ML is decidable for every explicit integer tower. Only degree sequences of finite
support are decidable; among computable sequences of infinite support, “eventually all
units” is not a decidable property. Another common misreading: that units occurring
infinitely often is equivalent to being eventually all units — the two are distinct levels, Π2
and Σ2.
Remarks on risks and limitations: first, all derivations in this chapter depend on the
proved results of Chapters 3 and 4 and introduce no new mechanism independent of the
25

main theorems; the statement forms of the three axioms (BB, FHT, ISP) are taken from
the object–morphism axiom programme already existing in the external literature, and
this chapter only examines their logical weight, takes no position on the reasonableness of
the framework itself, and does not redefine that framework within this paper. Second,
“BB ∧FHT ⇏ISP” in Statement 5.2 is an existence assertion, and its witness (the circle
tower) satisfies the strongest object-level tameness conditions (constant Betti numbers, a
single homotopy type, no torsion); replacing BB by a stronger object-level combination
(for example, adding bounded torsion or bounded number of generators) likewise cannot
yield ISP, because the no-go of Theorem 4.5 holds for all per-object data functions, and
this robustness is covered by the generality of the no-go. Third, in the three-tier division
of decidability, the reduction of the second tier shows only general undecidability and does
not exclude decidable subclasses over particular classes of infinite-support sequences (such
as periodic sequences or sequences given by rational generating functions); this paper
makes no classification claim in this regard. Fourth, the automaticity of Statement 5.1
holds for the index set N; for more general directed index sets, higher derived limits may
survive, and although the finite-length argument of BB still yields ML, objects beyond
lim1 require separate analysis; the scope of this paper is limited to the index set N.
5.1
Quantifier Levels and Clarification of Reference to the
External Axiom Framework
This subsection deals with the self-consistency of two textual references and of the metrological characterisation, without altering the core mathematical argument. Underlying
self-consistent logic: this subsection belongs to the labelling and reference repair at the
instance level, correcting only metrological labels and dangling textual references; the
object-level reductions and existence proofs remain as they are.
5.1.1
Distinguishing the quantifier level of “eventually all units”
The condition discussed in Statement 5.3 is “the degree sequence takes the unit ±1 from
some point on”. The standard arithmetic level of this condition is Σ2:
∃N0 ∀i ≥N0 (di = ±1).
The original text once wrote in parentheses ∀N∃M > N (dM = ±1); that formula
expresses that units occur infinitely often, and is a strictly weaker consequence of the
original condition. The relation of strength is:
∃N0 ∀i ≥N0 (Σ2, strong condition: eventually constantly units)
=⇒∀N∃M > N (Π2, weak condition: units occur infinitely often);
the converse does not hold.
Construction of a counterexample: take a sequence whose block lengths increase step
by step, with a large number of 2’s inside each block and a single ±1 inserted at the end
of the block. This sequence has infinitely many ±1’s, but can never achieve “all ±1 from
some point on”. It satisfies the weak Π2 condition, yet does not satisfy the strong Σ2
condition “all units from some point on”.
Accordingly, the corresponding wording of Statement 5.3 is: “For degree sequences
given by a general computable rule, ‘all units from some point on’ is a Σ2-type arithmetic
26

condition; one of its strictly weaker consequences is Π2 (units occur infinitely often, of the
form ∀N∃M > N). The halting problem can be encoded into the strong condition Σ2, so
this paper does not claim decidability in the general case.”
Note: the halting reduction argument relies only on the strong condition Σ2, and the
counterexample serves only to distinguish the two quantifier forms, strong and weak; the
reduction argument itself is unaffected by this slip, the problem in the original draft being
only that the quantifier formula in parentheses was written in the weak form, causing a
misalignment of the metrological label.
5.1.2
On the treatment of reference to the external axiom programme
BB/FHT/ISP
The three axioms BB, FHT, ISP examined in Chapter 5 are an object-level axiom
programme for a class of filtered geometric systems in the literature. The original draft
wrote “the statement forms of the three axioms of the programme are taken from the
framework established in the introduction”, but Sections 1.1–1.4 of the introduction do
not give a formal definition of this axiom system, causing a dangling reference. This paper
handles it with the following wording, eliminating the dangling reference without altering
the existence assertion “BB ∧FHT cannot yield ISP”:
“Consider an object–morphism axiom programme for filtered geometric systems from
the literature, comprising three axioms: BB (uniform boundedness of Betti numbers),
FHT (finite homotopy type), and ISP (eventual constancy of the image chain, i.e. the
Mittag–Leffler condition). Below we examine the logical weight of the three under field
coefficients and under integer coefficients.”
Note: this paper does not re-establish this external axiom framework; it only carries
out a verification of logical consequences for that existing programme; the witnessing tower
comes from the circle tower construction of Section 4.1 of this paper. Hence expressions
such as “taken from the framework established in the introduction” no longer appear. All
existence witnesses in this chapter still come from the circle tower of Chapter 4, and the
mathematical argument is unchanged.
What is preserved: the distinction of quantifier strength is clear; the external axiom
programme is redirected to an existing concept in the literature, eliminating the internal
reference gap; both changes belong to the level of presentation and do not modify the
core existence proofs or the reduction arguments. / What is easily misread: taking “units
occur infinitely often” to be equivalent to “eventually all units”; or supposing that this
paper defines the external axioms BB/FHT within the introduction.
6
Exact Computations and the Reproducibility
Contract
This chapter carries out all numerical work in the paper. Its responsibility boundary
is stated first: every machine-check assertion in this chapter is an independent verification, and every numerical source is registered as the machine check of this paper
(self-certification); it is evidence, not a theorem. The proof chains of all theorems in
Chapters 3, 4, and 5 do not depend on any numerical value in this chapter. The predicates
and algorithms of this chapter use only exact integer and rational arithmetic, with no
floating-point participation, no external data sources, and no external code libraries.
27

6.1
Machine-Checked Assertion List
Each assertion specifies its input domain, predicate, acceptance criterion, and two counterexample inputs that must be rejected; all assertions have in fact been run and passed.
Registration 6.1 (Assertion C1: homology of a cyclic complex).
Input domain:
finite simplicial complexes specified by a vertex-edge list. Predicate: every vertex of the
complex has degree 2, the graph is connected, the Q-rank of ∂1 is n−1, and dim ker ∂1 = 1.
Acceptance criterion: for n ∈{3, 24, 192, 243, 1875}, all degrees equal 2, the graph is
connected, rank ∂1 = n −1, and the kernel dimension is 1. Counterexample inputs to be
rejected: C4 with one chord (a vertex of degree 3 appears, and the rank of H1 is 2); the
complete graph K4 (degree 3, with the rank of H1 equal to 3); a triangle with one pendant
edge (4 vertices and 4 edges, kernel dimension 1, but not C4). [measured] (evidence, not
a theorem; source: machine check of this paper (self-certification)).
The reliability of the predicate is supported by an explicit graph-theoretic fact, not by
an empirical approximation: a finite connected graph in which every vertex has degree
exactly 2 must be a single cycle. Starting from any vertex and walking along edges, degree
2 forces the continuation at each step to be unique; any return to a vertex can occur
only by closing, and connectivity forces the cycle to pass through all n vertices. Hence
the graph is isomorphic to Cn. The three counterexamples have distinct roles: the first
two are rejected by both the degree check and the kernel-dimension check; the third is
the load-bearing counterexample—it satisfies “the number of edges equals the number of
vertices and the kernel dimension is 1”, yet is obviously not isomorphic to C4, and only
the condition that all degrees equal 2 excludes it. This determines the indispensability of
the degree check in the predicate: it is the gate that excludes false positives.
What is recorded. The homology type of the cyclic complex Cn is verified point
by point at the numerical level, and the combinatorial certificate used in the verification
(degree plus connectedness) is complete up to isomorphism. Easily misread as. The
machine check is a proof step of the theorem supported by this assertion. The actual order
is the opposite: H1(Cn) ∼= Z is a textbook fact, and the machine check only performs an
independent recheck.
Registration 6.2 (Assertion C2: induced multiplier).
Input domain: integer pairs
(n, n′) with n′ dividing n and n/n′ ≥2. Predicate: the simplicial pushforward of the
vertex map j 7→j mod n′ sends the fundamental cycle to (n/n′) · z′. Acceptance criterion:
for (n, n′) = (24, 12), (192, 24), (243, 81), (1875, 375), after pushforward the coefficient
of every target edge is equal to n/n′. Counterexample inputs to be rejected: (24, 12)
together with the claim that “the coefficient is constantly 3” (the true value is 2); the
orientation-reversing map j 7→−j mod 12 (coefficient −2). [measured] (evidence, not a
theorem; source: machine check of this paper (self-certification)).
What is recorded. At each test point, the degree of the circle-tower transfer is
verified edge by edge to be the covering multiplicity n/n′. Easily misread as. Coefficient
equality holds for an arbitrary map. If the pushforward map is not a covering map (there
is a jump in some step length), the algorithm directly declares failure and does not enter
the predicate.
Registration 6.3 (Assertion C3: composite degree).
Input domain: tower depths
k ≤5 for d = 2, and k ≤4 for d = 3, 5. Predicate: the induced degree of C3dk →C3 is dk.
28

Acceptance criterion: equality holds for every k. Counterexample inputs to be rejected:
the claim dk + 1; an incompatible composition (the case in which the composition of
first reducing modulo 3d and then modulo 3 has degree inconsistent with the direct map
modulo 3). [measured] (evidence, not a theorem; source: machine check of this paper
(self-certification)).
What is recorded. The composite degree of a multi-layer transfer satisfies multiplicativity, dr · ds = dr+s, and is compatible with the coherence condition. Easily misread as.
Multiplicativity requires the machine check in order to hold. Multiplicativity is guaranteed
by the general property of composition of homomorphisms; the machine check only gives
sampled confirmation.
Registration 6.4 (Assertion C4: nonzero obstruction class 1/3).
Input domain:
k ∈{4, 8, 12}. The predicate contains three checks with distinct logical roles: first,
layerwise membership 3ak ≡1 (mod 2k); second, cross-layer compatibility, namely ak ≡
ak′ (mod 2k) when k < k′; third, the growth lower bound |ak| ≥⌊2k/3⌋for minimal
representatives, with representatives at different layers pairwise distinct. Acceptance
criterion: a4 = 11, a8 = 171, a12 = 2731, and all three checks pass. Counterexample
inputs to be rejected: the forged residue a = 1 (3 · 1̸ ≡1 (mod 16)); a cross-layer forged
residue (a4 = 11, a8 = 267: 267 −11 = 256 satisfies compatibility, but 3 · 267 ≡33̸ ≡1
(mod 256)). [measured] (evidence, not a theorem; source: machine check of this paper
(self-certification)).
The division of labour among the three checks is worth stating explicitly. The logical
fact that no integer realises this family is not carried by the growth lower bound alone:
if an integer c satisfies c ≡ak (mod 2k) for every k, then 3c ≡1 (mod 2k) for every k,
that is, 3c = 1 in Z2, contradicting 1/3 /∈Z. This is a strict non-integrality argument and
belongs to the proof of the third step of the main theorem. The growth lower bound is an
independent numerical cross-check: the solution of 3a ≡1 (mod 2k) is unique modulo 2k,
and the magnitude of its least positive representative is exactly 2k/3; the lower-bound
check confirms that the recorded representatives exhibit this growth. The second and third
counterexamples attack the membership layer and the compatibility layer respectively: the
former fails already at k = 4, while the latter passes compatibility but fails membership.
This shows that the three checks each perform their own role, and that omitting any one
of them produces a forgeable pseudo-family.
What is recorded. The truncations 11, 171, and 2731 of the explicit nonzero class 1/3
numerically satisfy membership, compatibility, and the growth expectation simultaneously,
in agreement with the explicit construction in the third step of the main theorem. Easily
misread as. The growth lower bound is the proof of non-integrality. Non-integrality
is carried by the Z2 argument for infinite compatibility, while the growth lower bound
is only an independent numerical corroboration; treating numerical corroboration as a
theorem constant violates the source-registration discipline of this chapter.
Registration 6.5 (Assertion C5: Smith window criterion).
Input domain: a finite
chain of full-rank 2 × 2 integer matrices, where adjacent products give an inclusion tower.
Predicate: the number of strict steps in the image chain Z2 ⊇im(A) ⊇im(AB) does
not exceed ⌊log2(terminal index)⌋. Acceptance criterion: take A = diag(2, 2) and B =
diag(2, 4); the cumulative matrix is AB = diag(4, 8), the terminal index is | det(AB)| = 32,
and the number of strict steps is 2 ≤⌊log2 32⌋= 5. Counterexample inputs to be
rejected: a degenerate chain with zero determinant; a pair of lattices not in inclusion
29

(L1̸ ⊆L0). [measured] (evidence, not a theorem; source: machine check of this paper
(self-certification)).
The algorithmic essentials of the lattice-chain determination are as follows. Sublattice
inclusion L1 ⊆L0 is tested by columnwise rational solvability: for every column v of L1,
exactly solve the rational linear system whose coefficient matrix consists of the columns of
L0; if all solutions are integers, then v ∈L0 is judged. Strictness is confirmed by failure of
the reverse test. The terminal index is given by the absolute determinant obtained through
exact fraction elimination. There is no floating point at any stage; both “integrality” and
“inclusion” are exact propositions, not tolerance propositions.
What is recorded. The window count in the free case (Theorem 3.3) is verified
lattice by lattice on a two-dimensional test chain, and the verification path is independent
of the counting used in the proof of that theorem (the doubling budget). Easily misread
as. The slack 2 ≤5 shows that the window is crude. The purpose of this test chain is to
verify the decision mechanism, not to approximate the upper bound; the family attaining
the upper bound is already given by the diag(2, 1, . . . , 1) construction in Theorem 3.3.
Registration 6.6 (Assertion C6: diagonal construction for Case B).
Input
domain: a diagonalization script enumerating the first 4000 integers. Predicate: for
the compatible family (aN) produced by it, for every enumerated integer c there exists
an N such that the cumulative modulus MN = Q
i<N di does not divide c −aN (the
degrees alternate between 2 and 3). Acceptance criterion: all 4000 candidates are killed.
Counterexample inputs to be rejected: the naive partial-sum family aN = 2N −1—it
is satisfied by c = −1 (since c −aN = −2N is always divisible by MN = 2N), and
therefore should not pass the “non-convergence” predicate as a compatible-family input;
the zero-increment constant family (with sN always 0)—it is satisfied by every integer
and likewise should not pass. [measured] (evidence, not a theorem; source: machine
check of this paper (self-certification)).
What is recorded. The diagonalization mechanism for Case B in the second step of
the main theorem is executable and reproducible on a finite truncation, and its killing
ability is correctly contrasted with two naive alternative families.
Easily misread
as. Killing 4000 candidates proves that “all integers are killed”. The diagonalization
construction can logically kill every integer (as proved in the second step of the main
theorem); the machine check only covers the truncation to the first 4000 cases, and is
sampled confirmation rather than complete verification.
6.2
Key Algorithm Descriptions (Technical Substitute for Code
Implementation)
Underlying self-consistency logic.
The abstract and Section 1.3 once stated “with
exact-integer scripts and run logs”, whereas the main chapters provide only prose descriptions of algorithms and no directly executable scripts. One cannot promise delivery of
scripts while delivering only algorithm descriptions. Here the algorithm descriptions are
retained, and the wording of the abstract, Section 1.3, and Registration 6.7 is revised to
distinguish two levels of commitment: an “algorithm-level reproducibility specification”
and “ready-to-run scripts included”.
This section gives complete prose descriptions of the algorithmic flows supporting
Assertions C1–C6, constituting an algorithm-level reproducibility specification: readers
with basic integer-programming ability can independently reproduce all tests from the
30

algorithms given here. This manuscript does not attach finished script files that can
be copied and run directly. Every machine-check assertion registers its input domain,
predicate, acceptance criterion, and positive and negative sample inputs. Script conventions
and window-constant conventions are frozen uniformly in Appendix 7.4.3; constants under
different conventions are not interchangeable.
The organisation of machine checks continues to obey the three-label discipline:
[proved], [measured], and [programmatic]; every numerical reading is marked [measured]; and theorem proof chains do not depend on measured readings. The hierarchicalisolation constraint is as follows: machine-check results of type [measured] belong to
instance-level evidence and serve only as external rechecking; they are prohibited from
back-seeping upward into the theorem-proof chains of the derivation layer.
Algorithm A1 (exact rational rank and kernel dimension).
Perform Gaussian
elimination on the integer matrix of ∂1, with all operations carried out in exact rational
arithmetic (represented as integer pairs): pivot selection, row exchanges, and row additions
and subtractions. After pivot normalisation, counting the nonzero rows gives the Q-rank.
The kernel dimension is the number of edges minus the rank. No floating-point rounding
is introduced during elimination, and the rank determination is an exact proposition.
Algorithm A2 (degree and connectedness certificate).
Make two passes over the
vertex-edge list. In the first pass, count the incident edges at each vertex, and reject
immediately if any vertex count is not 2. In the second pass, verify that all vertices lie
in the same connected component using a union-find structure (or a breadth-first search
from any vertex). If both passes succeed, output the combinatorial certificate “isomorphic
to Cn”; its completeness rests on the graph-theoretic fact stated in Registration 6.1.
Algorithm A3 (signed pushforward).
For every oriented edge (i, i + 1) of the source
complex, compute its image endpoints a = f(i) and b = f(i + 1). If b ≡a + 1 (mod n′),
increment the forward counter plus[a] by one; if a ≡b + 1, increment the reverse counter
minus[b] by one; if neither holds, declare the map to be a non-covering map and the whole
run a failure. The coefficient of the target edge j is plus[j] −minus[j]. The test passes if
all coefficients are equal and equal to n/n′.
Algorithm A4 (degree by preimage counting).
For every target vertex of the map,
count the number of its preimages. If all counts are equal to n/n′, determine the degree
to be n/n′. This is an independent cross-check path alongside Algorithm A3.
Algorithm A5 (three-layer verification of a compatible family).
For a given
table of (k, ak): verify layer by layer that 3ak mod 2k = 1; for sorted adjacent layers, verify
that (ak′ −ak) mod 2k = 0; and verify layer by layer that |ak| ≥⌊2k/3⌋and that the
representatives are pairwise distinct. Failure at any layer rejects the whole input.
Algorithm A6 (lattice-chain inclusion and index).
For candidate lattice bases B0
and B1: use the columns of B0 as the coefficient matrix and exactly solve the rational
equation system for every column of B1; if all solutions are integers, judge inclusion.
Failure of the reverse test determines strict inclusion. The terminal index is obtained as
31

| det | by exact fraction elimination. Rank deficiency (some pivot absent) is rejected and
corresponds to the degenerate-chain counterexample.
Algorithm A7 (diagonalization kill-family construction).
Maintain the state
(a, M). For each growth step: take the candidate integer c assigned to this step and
compute t = c −a; if M does not divide t, take the increment to be 0; if M divides
t, set k = t/M and choose sN ∈{0, . . . , |d| −1} satisfying sN̸ ≡k (mod |d|); update
a ←a + M · sN and M ←M · |dN|. For a non-growth step, take the increment to be
0 and leave M unchanged. After termination, verify that for every candidate c there
exists a stage at which M does not divide c −a. Alternating the degrees 2 and 3 makes
M multiplied by 6 over two growth steps, guaranteeing unboundedness when there are
infinitely many growth steps.
6.3
The Reproducibility Contract
Registration 6.7 (machine-check environment and run log).
The machine checks
in this chapter satisfy the following environmental facts: a complete algorithm-level
reproducibility specification is provided; the author’s internal run environment is recorded
as follows—all scripts use only the Python standard library, all arithmetic is exact integer
and rational arithmetic with no floating-point participation; every assertion receives both
valid inputs and the corresponding counterexample inputs, valid inputs must pass the
predicate, counterexample inputs must be rejected, and the script outputs a pass/reject
summary for each class of assertions; all predicates C1 through C6 output True, the
process exit code is 0, and the total elapsed time is about 6.6 seconds (including interpreter
startup). The main text of this manuscript does not attach external script files; readers
can independently implement the algorithms of Section 6.2. [measured] (evidence, not a
theorem; source: machine check of this paper (self-certification)).
What is recorded. The reproducibility contract distinguishes two levels. At the first
level, the algorithms are fully public: inputs, predicates, positive and negative examples,
and decision flows are all disclosed and suffice for independent reproduction. At the second
level, ready-to-run scripts are included. This paper completes the first level and does
not promise delivery of second-level finished scripts. At the same time, reproducibility is
doubly locked by the environment record and the dual-input strategy: exact arithmetic
excludes rounding artefacts, and the dual-input strategy excludes selective verification that
“only accepts valid inputs”. Easily misread as. “An algorithm description is equivalent
to delivery of a script”—an algorithm is a specification, while a script is an implementation
of the specification, and the two are not equivalent. It is also easily misread as though
the exit code 0 and the elapsed-time record belong to theorem content; they are only
registered facts of the run environment and do not enter any proof chain.
Registration 6.8 (independence of theorems from machine checks).
The proof
chains of all numbered theorems in Chapters 3, 4, and 5 contain no reference to any
numerical value in this chapter; the numerical values in this chapter are only independent
verifications, and machine-check numerical values must not be cited as theorem constants
by any downstream argument. [proved]
Proof. Trace the ingredients of the proof chains chapter by chapter. The three theorems
of Chapter 3 depend only on the six-term sequence of the preparatory chapter (Statement
32

2.1), counting Lemmas A and B, and the first- through fourth-step constructions internal
to the main theorem; all ingredients are pure algebraic derivations. The circle-tower
construction, degree criterion, no-go result, and second reverse construction of Chapter 4
are all explicit-complex or explicit-coordinate verifications. Chapter 5 is a logical reduction
of the preceding theorems. None of the three chains contains any numerical value from
Chapter 6, so independence holds.
What is recorded. The dual-track structure of theory and machine check is fixed:
deleting this chapter would not harm a single theorem in the paper; retaining it gives
the theory independent numerical corroboration. Easily misread as. The machine
check provides a “second proof” of the theorem. What the machine check provides is an
independent verification of evidential strength; the unique source of proof remains the
proof chain of each theorem.
Statement of risks and limitations.
First, the coverage of machine checks is the
union of finitely many test points—C1 covers five orders, and C6 kills only the first 4000
candidates. For every conclusion involving a universal quantifier, a machine check is
uniformly only sampled confirmation; the unique source of universality is the proof of the
corresponding theorem. Second, the combinatorial certificate of C1 (all degrees equal to 2
and connectedness implies isomorphism to Cn) depends on the premise that the input is a
finite simple graph; inputs with loops or multiple edges lie outside the definition domain
of the predicate, and behaviour outside the definition domain is not declared. Third, the
termination verification of Algorithm A7 is quadratic (number of candidates times number
of stages); on larger truncations this is purely a matter of computing power, not a logical
issue, and it has no effect on any theoretical conclusion. Fourth, the exact arithmetic
of this chapter is implemented with fraction pairs, whose numerators and denominators
grow with the number of elimination steps; on inputs far exceeding the test scale, this
may hit a practical time limit. That boundary is an engineering fact and does not change
the exactness of any predicate.
7
Hypothesis Boundaries, Scope and Open Problems
This chapter serves three functions: it first consolidates the hypothesis boundaries of
the object-level theorems of the paper together with the strong claims at the meta level,
then registers in the record what is not claimed, and finally poses three open problems
in programmatic form. All open problems carry the tag [programmatic]; apart from the
registration in this section, none of them is cited by any downstream argument. Statements
from other chapters quoted in this chapter are tagged with their family affiliation in the
text.
7.0
Hypothesis boundaries and consolidation of strong claims
This section consolidates the hypothesis boundaries of the object-level theorems of the
paper and the strong claims at the meta level, so that the reader can quickly locate which
conclusions carry restrictive premises, which belong to meta-logical observation, and which
belong to open programme. This section adds no new object-level mathematical theorems;
it merely aggregates and clarifies results already obtained in the paper. Underlying
self-consistency logic: this section completes the central archiving at the meta-framework
level, summarising the treatment of sufficiency gaps across the paper; all corrections are
33

downgrades of claims or the addition of premises, with no change to the core mathematical
constructions and derivations. Patch-inflation self-check: none of the modifications made
here introduced additional lemmas or transitional constructions to bridge a gap.
7.0.1
Summary of theorem premise boundaries
Theorem 3.5 (main theorem, fourfold equivalence) depends strictly on two premises: (a)
each term satisfies AN ∼= Z (rank one); (b) the system is finitely generated. Removing
finite generation: Theorem 4.6 gives a counterexample with lim1 = 0 but ML failing,
so (ii)⇒(i) no longer holds. Removing rank one: the equivalence for towers of full-rank
abelian groups of higher rank is the open programme 7.4. Within the class of circle towers
satisfying the premises, the equivalence of the four conditions holds in full.
The window theorem distinguishes tight upper bounds from slack upper bounds: for
the finite group tower Theorem 3.2, M0(N) ≤N + Ω(|AN|) is an attained family, hence a
tight exact bound. For the constant-rank free tower Theorem 3.3: the tight upper bound
M0(N) ≤N + ⌊log2 I⌋has an attained family; the inequality M0(N) ≤N + ⌊log2 I⌋+ 1
is a legitimate slack upper bound for which no example attaining the +1 margin exists,
and it cannot be called an exact bound.
No-go Theorem 4.5: the object of the negative result is a window function that reads
only per-object data (rank, Betti numbers, torsion, homotopy type); criteria allowed
to read morphism data (indices, degree sequences) fall outside the scope of the no-go
negation.
All conclusions of the axiom programme in Chapter 5: that BB+FHT does not
imply ISP is an existential assertion — there exist towers satisfying BB and FHT with
lim1̸ = 0; it does not assert that every tower satisfying BB+FHT necessarily has lim1̸ = 0;
index-bounded free towers still satisfy BB+FHT+ISP.
7.0.2
Two clarifications at the meta-logical and quantifier level
(corresponding to Section 5.1)
First clarification: “eventually all units” is a Σ2 condition, ∃N0 ∀i ≥N0 (di = ±1); its
weak consequence “units occur infinitely often” has Π2 form, ∀N ∃M > N (dM = ±1);
the two are not equivalent, and a counterexample exists. The halting-problem reduction
targets the strong Σ2 condition; the reduction argument is unaffected by this distinction.
Second clarification: the BB/FHT/ISP axioms reviewed in Chapter 5 belong to an
axiom programme in the external literature; the paper does not redefine this axiom system
inside the introduction, but only verifies its logical consequences; the witness towers come
from the circle tower constructions of this paper.
7.0.3
Restatement of the meta-rule of the three-family tagging discipline
[proved]: an object-level mathematical proposition with a complete proof chain; the
dependency structure of proofs must remain consistent with the meta-statements of the
chapter; prospective positioning at the meta level does not belong to object-level proved
status.
[measured]: numerical readings, machine-check outputs; they serve only as independent
corroboration and are not permitted to serve as premises of theorem proofs.
[programmatic]: open conjectures, future research directions; except where specially
marked, they are forbidden as premises of downstream arguments.
34

Risk note: the machine checks in this paper perform sampling at finitely many test
points only; the full universality of a universal-quantifier conclusion comes solely from the
proof chain, not from the machine-check samples.
7.0.4
The two-level distinction of the reproducibility contract
Level one (completed): the algorithmic description is complete — inputs, predicates,
positive and negative examples, and the decision procedure are all published, and the
reader can independently program and reproduce them.
Level two (not delivered): a ready-to-run finished script file. This paper does not
attach a finished script; internal run records serve only as the authors’ factual record of
having executed the runs and are not deliverables.
Meta-statement isolation reminder: all summary text of Section 7.0 of this chapter
is meta-archival material and does not itself participate in the proof of any object-level
theorem; when formally citing results of the paper, one should trace back to the theorem
and statement of the corresponding number, and not cite the summary text of 7.0 directly
as mathematical basis.
7.1
Scope declaration
Registration 7.1. The conclusions of this paper are to be understood within the following
boundaries; no extrapolation is made in any direction. [proved]
(i) “failure” is used only in the second-level sense of Statement 2.5: there exists an
integer-coefficient tower at which ML fails and lim1̸ = 0. The paper does not claim, and
does not use, the reading “every integer-coefficient tower has vanishing lim1”; finite group
towers (Theorem 3.2, [proved]) and full-rank free towers with bounded index (Theorem 3.3,
[proved]) both satisfy ML and hence have lim1 = 0; they are the two complete domains
within integer-coefficient towers where ML holds automatically.
(ii) The fourfold equivalence holds only for rank-one, finitely generated circle towers
(Theorem 3.5, [proved]). The equivalence in the higher-rank case is Programme 7.4 and
remains unresolved; on non-finitely-generated towers there is an explicit counterexample
with “lim1 = 0 while ML fails” (Theorem 4.6, [proved]), whose function is to mark the
non-removability of the main theorem’s hypotheses and which does not constitute a
counterexample to the main theorem.
(iii) The paper asserts of no sampling tower — Čech or Vietoris–Rips complexes
transferred into a tower by inclusion — that it necessarily contains unbounded torsion;
the problem is open as Programme 7.3. The paper takes no position on any metric or
volume question.
(iv) “Object-level data cannot bound ML” is to be understood in the precise form
of Statement 3.1 and Theorem 4.5 ([proved]): there is no window function defined on
per-object data that consistently bounds the stable indices of all levels. This does not
deny object-level data as natural coordinates for organising classes of towers — rank,
Betti numbers and torsion remain legitimate labels in the taxonomic sense — it is only
that they do not constitute a sufficient condition for ML; the two occupy different logical
positions.
(v) The decidability claim applies only to towers whose transitions are given by explicit
integers, and is to be understood according to the three-tier stratification of Statement 5.3
([proved]): finite-support degree sequences are decidable, general computable sequences
reduce to the halting problem, and no claim is made for towers given abstractly.
35

Preserved meaning: the boundaries of all claims in the paper are pinned down item
by item, and any misextrapolation in either direction can be traced back to the specific
item and rejected. Easily misread as: heading-level wording supports the reading
“integer coefficients themselves cause the failure of lim1-vanishing”. This reading directly
conflicts with (i); the contrast of circle towers under Q and Z coefficients is its refutation.
7.2
The sampling tower problem
Before entering the problem itself, we pin down one precise fact used in this paper,
which simultaneously clarifies the true relation between the two concepts often conflated:
“unbounded index” and “unbounded torsion”.
Statement 7.2 (torsion–lattice decomposition with fixed-level indices). Let
H ∼= Zb ⊕T (T finite), let K ⊆H be a full-rank subgroup (i.e., [H : K] < ∞), and let
π: H →Zb be the projection. Then
[H : K] = [Zb : π(K)] · [T : T ∩K],
and both factors are positive integers. [proved]
Proof. Take the intermediate subgroup K + T. First factor: [H : K + T] = [H/T :
(K + T)/T] = [Zb : π(K)], since T ⊆K + T makes T quotient out on both sides. Second
factor: [K + T : K] = [T : T ∩K] by the second isomorphism theorem (T is normal, and
the quotient group is as required). Both factors are positive integers and the product
formula holds. The full-rank and finite-index premises guarantee that π(K) is a full-rank
sublattice of Zb and that T ∩K is a subgroup of T, so both factors are finite.
The decomposition has three direct consequences. First, at a fixed level N, the image
chain lies inside the fixed HN with TN finite and stationary; hence the image-chain index is
unbounded if and only if the lattice-component index [ZbN : π(im ρ(N, M))] is unbounded
— unbounded index at a fixed level is a purely free-part phenomenon. Second, unbounded
torsion across levels (supN |TN| = ∞) is an independent second axis: the torsion index
[TN : TN ∩K] of level N is capped by |TN|, and looking at the image chain of any single
level cannot detect the growth of torsion across levels. Third, both axes are arithmetically
visible to the criteria of the main theorem: the free part is adjudicated by the divisibility
pattern (condition (iv) of Theorem 3.5), the torsion part by the prime-factor multiplicity
budget (Theorem 3.2); the two belong to mutually exclusive domains and their counts must
not be mixed (the notation table of Section 2.2 of the preliminary chapter, Chapter 2).
Programme 7.3 (sampling towers). Does there exist, in some fixed-dimensional
Euclidean space, a family of Čech or Vietoris–Rips complexes of point samples, transferred
into an N-indexed tower by inclusion, whose integer-coefficient homology satisfies: Betti
numbers uniformly bounded, while torsion orders unbounded? [programmatic]
Each of the two possible answers carries structural consequences. If affirmative: there
exists a geometrically sourced, object-level tame non-tame tower, distinct from the winding
construction of circle towers, which would advance the Statement 3.1 claim “object-level
finiteness does not guarantee ML” from an artificial construction to a natural example; if
negative: under BB-type assumptions, ML holds automatically for this class of sampling
towers, the axiom programme of Chapter 5 closes over that class, and the ISP axiom loses
independent content. Both outcomes are precise, and both are worth knowing.
There are two known reduction paths. The Čech case: for a good cover — one in which
every finite intersection is contractible — the nerve is homotopy equivalent to the union
36

of the cover, which is the standard content of the nerve lemma; hence unbounded torsion
can only come from the combinatorial behaviour of non-good covers or from variation in
the underlying set itself; the problem reduces to whether the nerve of a tame open cover
can carry unbounded torsion. The Vietoris–Rips case: the complex is a flag complex,
and the persistence and proliferation of torsion generators as the scale refines is a purely
combinatorial problem; the decomposition of Statement 7.2 shows that a tower with
bounded Betti but unbounded torsion must work on the cross-level torsion axis, with the
appearance and killing rates of its generators jointly controlled by the induced matrices of
the inclusion maps; this is the essential difficulty distinguishing this problem from circle
towers.
Preserved meaning: the existence question for sampling towers is stated precisely,
and each of its two answers carries structural consequences; Statement 7.2 guarantees
that the two axes of the problem are correctly separated. Easily misread as: the paper
suggests that sampling towers probably contain unbounded torsion. The paper takes no
position; under the geometric constraints (fixed dimension, Euclidean metric, inclusion
transfers), the problem has neither proof nor counterexample.
7.3
The higher-rank equivalence problem
Programme 7.4 (higher-rank equivalence). For a general finitely generated abelian
group tower — of rank r ≥2, with full-rank free-part transitions and uniformly bounded
torsion orders — are ML and vanishing of lim1 equivalent? [programmatic]
The proof of the main theorem in the direction (ii)⇒(i) uses rank one at two critical
steps: the CRT assembly relies on the ideal lattice of Z (in a principal ideal domain,
ideals are completely determined by the divisibility behaviour of a single generator), and
the diagonalisation kills per-coordinate residue-class choices dependent on the modulus
|dN| (two residue classes suffice to kill one integer candidate).
At rank r ≥2, the
image chain is a chain of sublattices, the quotient Zr/LN is a finite abelian group rather
than a cyclic group, the compatibility conditions on the obstruction classes change from
unary congruences to integer-linear relations in the lattice, killing one candidate requires
simultaneously avoiding multiple residue constraints at the level of Smith invariants, and
these constraints may be mutually entangled.
One direction of the problem already has a complete answer: bounded index ⇒ML
holds at arbitrary rank (Lemma B does not depend on rank); what is open is only the
half “lim1 = 0 ⇒bounded index”. Worth noting is the position of the hypothesis “torsion
bounded”: if unbounded torsion were allowed, the killing mechanism could be encoded
directly into the torsion axis and the equivalence problem would degenerate into a trivial
direction; the bounded-torsion hypothesis locks the problem onto the lattice arithmetic of
the free part. The non-finitely-generated counterexample of Theorem 4.6 lies outside the
hypothesis domain of this problem and cannot serve as an answer; the paper has neither
a counterexample family nor an equivalence proof at rank r ≥2.
Preserved meaning: the proof techniques of the main theorem are audited point
by point, and their rank-one dependence is marked as two named mechanisms (CRT
assembly and diagonalisation); the precise direction open at higher rank is “lim1 = 0 ⇒
bounded index”. Easily misread as: the higher-rank equivalence has been proved or has
been disproved. Neither is the case; the paper only registers the problem together with
its hypothesis boundaries.
37

7.4
The complete invariant problem
Statement 7.5 (supernatural-number determinacy of lim1 for circle towers). For
a circle tower, lim1 depends only on the prime-factor divisibility pattern of the degree
sequence. Precisely, let ep = supN vp(MN) (with ∞allowed), let s = Q
p pep be the
corresponding supernatural number, and let c
Ms = lim Z/MN be the s-adic integer ring
(taking Z/pep where pep is finite and Zp where it is infinite). When the index is unbounded,
lim1 AN ∼= c
Ms/Z; when two degree sequences give the same full family (ep), the lim1 of
their towers is isomorphic. [proved]
Proof. The first-step isomorphism lim1 AN ∼= (lim Z/MN)/Z (first step of Theorem 3.5,
[proved]) reduces the problem to c
Ms.
The inverse limit along the divisibility chain
MN | MN+1 splits by prime decomposition into a product of p-components: the pcomponent is lim Z/pvp(MN), which is Z/pep or Zp according as ep is finite or infinite; hence
c
Ms is uniquely determined by the sequence (ep). If two degree sequences have the same
full family (ep), then their chains (MN) are equivalent in the sense of cofinal interleaving,
the inverse limits are isomorphic, and lim1 is isomorphic accordingly.
Programme 7.6 (complete invariant for mixed towers). For a finitely generated
abelian group tower mixing a free part and torsion, the complete invariant of lim1 should
be a combination of the two components: the divisibility pattern acting on the Smithinvariant sequences of the free part (supernatural-number-type data), together with the
stable image structure of the torsion part; its explicit composition rule is not yet available.
[programmatic]
The proved parts give the two extreme cases. The pure rank-one free end is completely
determined by Statement 7.5 — lim1 is a function of (ep) alone, independent of the
combinatorial details of the complex (the rigidity entry of Registration 4.4, [proved]).
The pure torsion end is completely determined by Theorem 3.2 — a finite group tower
always has lim1 = 0, and the invariant degenerates to the stable image itself. The gap in
the middle territory is: in a mixed tower, the interaction between the free part and the
torsion part (for example, the squeezing of the torsion image by free-part index growth,
or the absorption of obstruction classes by the degrees of freedom of torsion killing) has
no known composition formula; the decomposition of Statement 7.2 gives the components,
but not how they multiply.
Preserved meaning: the complete invariant problem is split into two proved extremes
and one explicit composition gap; the position and nature of the gap are precise. Easily
misread as: the paper claims that the complete invariant of a mixed tower is the simple
product of the two factors of Statement 7.2. Whether a composition rule exists, and in
what form, is unknown.
Risk and limitation statement. First, the three programmes of this chapter carry
only directions for future work and do not constitute any link in the paper’s chain of
argument; the load-bearing structure proved in the paper is the one positive and one
negative result of Statement 3.1 — the positive side is the circle-tower fourfold equivalence
of Theorem 3.5, and the negative side is the hypothesis boundaries of Theorem 4.5 and
Theorem 4.6. Second, the difficulty of Programme 7.3 has not yet been formalised: the
intuition that “geometric constraints exclude persistent winding” in a fixed-dimensional
Euclidean space lacks a usable general criterion, and both reduction paths, Čech and
Vietoris–Rips, remain at the level of problem restatement. Third, Programme 7.4 has
neither a candidate counterexample family nor a candidate proof route; the paper’s
38

statement of its difficulty (the rank-one dependence of the two named mechanisms) is
an auditing observation, not a preview of a solution. Fourth, the supernatural-number
side of Programme 7.6 (Statement 7.5) is closed, the torsion side is closed, and only the
composition rule is open; if Programme 7.4 receives a negative answer, new degrees of
freedom will appear in the composition problem, and its formulation will need to be
extended accordingly.
Record of falsifications and corrections
1. The claim: the exact window of finite length can be read directly from the O(log B)magnitude derivation, with no need to distinguish input conventions. →A window
function depends on the accounting convention of the input volume (which levels are
counted, whether empty levels are included), and different conventions give different
constants; treating the magnitude as an exact window conceals convention differences. →
Fix: Chapter 3 added the overview Section 3.0 freezing the input convention; Chapter 6
registers item by item the input domain, predicate and pass criterion of each machine-check
assertion; the accounting convention of the Appendix A script is synchronised with the
main text.
2. The claim: the degree criterion of a circle tower can be checked by looking only
at each term being homotopy equivalent to S1, with no need to inspect the induced
multiplication of the transition on H1. →Per-term homotopy equivalence gives only
object-level information; the vanishing of lim1 depends on the degree arithmetic of the
transition maps; ignoring the transitions mistakes “each term identical” for “the ML
condition holds”. →Fix: Chapter 4 separates the geometric realisation from the degree
criterion, making explicit that the C1/C2/C3 assertions serve as independent verification
only and are not relied upon by the theorem proof; the fourfold characterisation in the
main theorem of Chapter 3 writes out the transition condition explicitly.
3. The claim: passing machine verification can substitute for the argument that
“BB+FHT does not imply vanishing of lim1”. →Machine checks verify only concrete towers
within finite windows and cannot prove non-derivability over general degree sequences;
treating a finite window as a full conclusion is treating a measurement as a theorem. →
Fix: Chapter 5 opens with a clarification of the precise meaning (what is meant here by
“does not imply” is that the proposition is unprovable under the given axioms, not that no
proof was found); Chapter 6 tags all machine-check assertions [measured] and notes that
they are corroboration only.
4. The claim: the no-go for the reverse construction can be derived from “the first
4000 integers enumerated are all killed”. →Finite enumeration shows at most that
those candidates are excluded; it cannot prove that no compatible family exists; treating
enumeration as a no-go proof is treating semi-decidability as decidability. →Fix: Section
4.4 of Chapter 4 replaces the no-go by an argument isomorphic to diagonalisation, with
enumeration serving as corroboration only; the C6 assertion of the appendix script is
explicitly marked “4000 candidates killed” as a window reading, without extrapolation.
5. The claim: in the constant-rank free case, the Smith invariants are automatically
compatible across levels, with no ordering convention needed. →The divisibility relations
of Smith factors depend on the ordering; cross-level monotonicity of indices requires an
explicit divisibility-chain convention, otherwise “stability of the invariant sequence” cannot
be judged. →Fix: Section 2.3 of Chapter 2 adds the cross-level ordering convention for
Smith invariants; Section 3.2 of Chapter 3 writes the compatibility condition into the exact
39

window; the corresponding assertions of the appendix script are refined in synchrony.
6. The claim: the “exact window” of the free case can be written directly as N +
⌊log2 I⌋+ 1. →The native derivation gives only N + ⌊log2 I⌋; the +1 is a slack upper
bound obtained by relaxing outward, with no attained family; calling a slack upper
bound an exact bound is a claim-strength escalation. →Fix: Section 3.2 of Chapter 3
distinguishes tight upper bounds from slack upper bounds; Registration 4.4, entry (2), of
Chapter 4 is rewritten in synchrony, retaining the attained-family note only for the tight
version; Section 7.0.1 of this chapter registers the stratification centrally.
7. The claim: “from some term on, all units” was once tagged as Π2 type with
the formula ∀N ∃M > N.
→That formula is in fact the weak consequence “units
occur infinitely often”; the strong condition should be Σ2; the two are not equivalent.
→Fix: Section 5.1.1 of Chapter 5 gives the quantifier-hierarchy comparison and the
counterexample sequence, the wording of Statement 5.3 is revised in synchrony; Section
7.0.2 of this chapter restates the point.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] Atiyah, M. F., and I. G. Macdonald. Introduction to Commutative Algebra. Reading,
MA: Addison–Wesley, 1969.
[2] Bousfield, A. K., and D. M. Kan. Homotopy Limits, Completions and Localizations.
Lecture Notes in Mathematics 304. Berlin: Springer, 1972.
[3] Jensen, Christian U. Les foncteurs dérivés de lim et leurs applications en théorie des
modules. Lecture Notes in Mathematics 254. Berlin: Springer, 1972.
[4] Mac Lane, Saunders. Categories for the Working Mathematician. 2nd ed. Graduate
Texts in Mathematics 5. New York: Springer, 1998.
[5] Milnor, John. “On Axiomatic Homology Theory.” Pacific Journal of Mathematics 12
(1962): 337–341.
[6] Roos, Jan-Erik. “Sur les foncteurs dérivés de lim. Applications.” Comptes Rendus de
l’Académie des Sciences Paris 252 (1961): 3702–3704.
[7] Roos, Jan-Erik. “Derived Functors of Inverse Limits Revisited.” Journal of the London
Mathematical Society (2) 73 (2006): 65–83.
[8] Serre, Jean-Pierre. A Course in Arithmetic. Graduate Texts in Mathematics 7. New
York: Springer, 1973.
40

[9] Weibel, Charles A. An Introduction to Homological Algebra. Cambridge Studies in
Advanced Mathematics 38. Cambridge: Cambridge University Press, 1994.
[10] Weibel, Charles A. An Introduction to Homological Algebra. Cambridge Studies in
Advanced Mathematics 38. Cambridge: Cambridge University Press, 1994.
[11] Jensen, Christian U. Les foncteurs dérivés de la limite projective et leurs applications
en théorie des modules. Lecture Notes in Mathematics 254. Berlin: Springer, 1972.
[12] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality A: An Arithmetic Energy Fractal Uncertainty Principle on the Hopf Fibration”, Zenodo, 2026.
https://doi.org/10.5281/zenodo.24096635.
[13] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality B: Arithmetic
Spectral Gap Correspondence on Compact Lie Group Principal Bundles—Conditional
Channel, Discrimination Threshold, and Boundary Declarations”, Zenodo, 2026.
https://doi.org/10.5281/zenodo.24074124.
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
Appendix A. Machine Checks, Algorithms and Run
Records
A.1 Registration Principles and Conventions
A.1.1 (Source registration) [Proved] The source registration for every numerical value
and Boolean determination in this section is uniformly “machine check of the present
article (self-certified)”; machine-check assertions are uniformly tagged [Measured] within
this chapter. The act of registration is itself a pure-text convention and carries no proof
burden.
41

What is preserved: numerical observations and theorem constants are forcibly separated
at the textual level, and the reader can find the source tag beside every number.
Common misreading: self-certified registration means machine-check results are untrustworthy (wrong: it only severs the “numerical →theorem” derivation channel, and
does not assess the reliability of the numbers themselves).
A.1.2 (Principle of independence) [Proved] The proofs of the theorems in the main text
of this article do not depend on any numerical result of this section; all content provided
in this section is positioned as independent verification.
What is preserved: deleting this appendix does not disturb the proof chain of any
theorem, and machine checks and arguments are structurally separable.
Common misreading: machine checks are irrelevant to the theorems and dispensable
(wrong: independent verification still bears the function of reproducibility, only not the
function of proof).
A.1.3 (Frozen conventions) [Proved] The measurement conventions for input volume—
which layers count, whether empty layers are included, complexes represented as vertex–
edge lists, indices counting prime factors with multiplicity—agree with the conventions
frozen in Section 3.0 of this article; constants given under different conventions may not
be used interchangeably.
What is preserved: the window constants of Section 3.0 and the machine-check readings
are stated in the same measurement language, and convention ambiguity is sealed off at
the textual level.
Common misreading: frozen conventions mean other conventions are wrong (wrong: it
only forbids mixing conventions within this article).
A.1.4 (Label discipline) [Proved] All numbered statements in this article fall into three
families:
[Proved]: object-level mathematical propositions with a complete proof chain.
[Measured]: numerical observations, machine-check output; these are evidence, not
theorems; they may not be used as premises in downstream arguments.
[Programmatic]: conjectures, plans, open directions; unless specifically annotated, they
may not be cited by downstream arguments.
Important meta-rule: meta-statements (concerning proof dependencies, terminology
definitions, forward-looking positioning) are not themselves object-level mathematical
propositions and may not directly reuse the [Proved] tag; if a meta-statement carries an
object-level corollary, the object-level corollary is tagged [Proved] and the meta-text is
given a distinguishing annotation. Statements in this chapter paraphrasing other chapters
are subject to the same governance.
What is preserved: the distinction between object-level mathematical assertions and
meta-level textual conventions and forward-looking positioning; avoiding mistaking metastatements for object theorems.
Common misreading: any sentence written inside a theorem chapter is by default an
object-level proved theorem; or the [Measured] tag is a denigration of machine checks
(wrong: it is a derivation-channel declaration, not a quality rating).
Underlying self-consistency constraint: [Measured] instance-level results are forbidden
to seep upward into object-level proof chains; meta-statements serve only for reading
navigation and may not participate in equivalence derivations.
42

A.2 List of Machine-Check Assertions
A.2.0 (Cycle characterisation of 2-regular connected graphs) [Proved] A finite graph G is
isomorphic to a single cyclic complex Cn if and only if G is connected and every vertex
has degree exactly 2.
Proof: Necessity is obvious. Sufficiency: let G be connected and 2-regular. Starting
from any vertex, walk a maximal path along edges; degree 2 forces the path to continue at
interior vertices and never terminate; finiteness forces some vertex to be visited repeatedly;
the first repeated vertex must be the starting point (otherwise that vertex has already
been passed three times, contradicting degree 2), so the path closes into a cycle; if the
cycle does not traverse all vertices, then there is no edge between the vertices outside the
cycle and the cycle, contradicting connectivity. Hence G is a single n-cycle.
What is preserved: the machine-check predicate “isomorphic to Cn” can be fully
expressed by connectivity and the degree condition, with no isomorphism search required.
Common misreading: any graph whose homology looks like a cycle is Cn (wrong: a
disjoint union of cycles is not connected, and graphs with homology rank greater than 1
fail the degree condition first).
C1 (Homology of cyclic complexes) [Measured] Input domain: all finite simplicial
complexes given as vertex–edge lists. Predicate: the complex satisfies—the number of
edges equals the number of vertices n, every vertex has degree exactly 2 in the edge set, and
the underlying graph is connected; by A.2.0 this predicate is equivalent to “the complex is
isomorphic to Cn”, and in this case the rational rank of the first boundary operator is n−1
and the kernel dimension is 1. Pass criterion: for n in {3, 24, 192, 243, 1875}, the predicate
passes. Counterexample inputs that should be rejected: a triangle with a pendant edge
(n equals 4, 4 edges, kernel dimension 1, but the pendant vertex has degree 1, so the
predicate rejects it by the degree condition—this input shows that “number of edges
equals number of vertices and kernel dimension equals 1” alone does not characterise cyclic
complexes); C4 with a chord (rank of H1 is 2); the complete graph K4. Status: actually
run and passed. Source registration: machine check of the present article (self-certified);
it is evidence, not a theorem.
What is preserved: the machine check measures the object-level fact “the complex is
indeed a single cycle”, not the abstract properties of its homology.
Common misreading: the predicate passing implies the isomorphism has been verified
by search (wrong: A.2.0 makes the isomorphism decision search-free).
C2 (Induced multiplier) [Measured] Input domain: integer pairs (n, n′) with n′ dividing
n and n/n′ at least 2.
Predicate: the simplicial pushforward of the vertex map j
modulo n′ sends the fundamental cycle to (n/n′) · z′, i.e. after pushforward the signed
coefficients of every target edge are equal and equal to n/n′. Pass criterion: for (n, n′) in
{(24, 12), (192, 24), (243, 81), (1875, 375)}, the predicate passes. Counterexample inputs
that should be rejected: (24, 12) with the claimed coefficient 3 (true value 2, predicate
rejects); an orientation-reversing map (coefficient −2, predicate fails). Status: actually
run and passed. Source registration: machine check of the present article (self-certified);
it is evidence, not a theorem.
What is preserved: the degree of an orientation-preserving map is measured by signed
coefficients, with sign and value verified simultaneously.
Common misreading: equality of pushforward coefficients implies the map is an
isomorphism (wrong: a coefficient n/n′ greater than 1 is precisely a strictly shrinking
image).
43

C3 (Composite degree) [Measured] Input domain: tower depth k at most 5 (d equals
2), at most 4 (d equals 3, 5). Predicate: the induced degree from C3dk to C3 is dk. Pass
criterion: equality for all listed k. Counterexample inputs that should be rejected: the
claim dk plus 1; incompatible composites (first mod 3d then mod 3, giving a degree
inconsistent with direct mod 3). Status: actually run and passed. Source registration:
machine check of the present article (self-certified); it is evidence, not a theorem.
What is preserved: the compatibility of composites of transition maps is verified layer
by layer within a finite-depth window.
Common misreading: composite verification at finite depth covers general compatibility
at arbitrary depth (wrong: general compatibility is borne by the coherence equations, see
Section 3.3; this assertion is only a window reading).
C4 (Nonzero obstruction class 1/3) [Measured] Input domain: k in {4, 8, 12}. Predicate:
there exist integers ak with 3ak congruent to 1 mod 2k, with ak ≡ak′ (mod 2k) when
k < k′, and no single integer can reproduce the family—layer by layer one requires |ak| at
least the floor of 2k divided by 3, and the values at distinct layers are pairwise distinct.
Pass criterion: a4 equals 11, a8 equals 171, a12 equals 2731; the three layers satisfy the
congruences, are pairwise compatible, and the moduli grow layer by layer. Counterexample
inputs that should be rejected: a forged residue a equal to 1 (3 · 1 mod 16 is not 1); a
cross-layer forged residue (a4 equals 11, a8 equals 267: 267 −11 equals 256 satisfies the
compatibility congruence, but 3 · 267 mod 256 is 33, not 1, so the congruence condition
rejects it). Status: actually run and passed. Source registration: machine check of the
present article (self-certified); it is evidence, not a theorem.
What is preserved: the family of cubic residue classes is pairwise compatible while not
arising from any single integer; this is three-layer truncated evidence that lim1 is nonzero.
Common misreading: the non-integrality of the three-layer truncation proves the
general lim1 is nonzero (wrong: the general conclusion is borne by the third step of the
main theorem of Section 3.3; this assertion only registers the truncated reading).
C5 (Smith window criterion) [Measured] Input domain: a finite chain of full-rank 2 × 2
integer matrices (adjacent products give the inclusion tower); all readings are taken under
the divisibility-chain ordering convention d1 | d2 of Section 2.3. Predicate: the number of
strict steps in the image chain Z2 ⊃im A ⊃im AB does not exceed ⌊log2(final index)⌋,
where the final index is the absolute value of the determinant of the last matrix. Pass
criterion: take A as diag(2, 2), B as diag(2, 4); the cumulative matrix AB is diag(4, 8),
the final index is 32, the number of strict steps is 2, not exceeding ⌊log2 32⌋equals 5.
Counterexample inputs that should be rejected: a pair not in inclusion position (the
former lattice does not contain the latter); a degenerate chain with zero determinant.
Status: actually run and passed. Source registration: machine check of the present article
(self-certified); it is evidence, not a theorem.
What is preserved: the strict step count of an integer lattice chain can be reconciled
case by case with the logarithmic window constant under the explicit ordering convention.
Common misreading: this example attains the upper bound (wrong: 2 is strictly less
than 5; this example is a legitimate reading, not an extremal one; for a family attaining
the upper bound see Section 3.2).
C6 (Case B diagonal construction) [Measured] Input domain: a diagonalisation script
enumerating the first 4000 integers, with degree sequence alternating 2, 3. Predicate: the
produced compatible family (aN) satisfies, for every enumerated integer c, that there
exists N with cumulative modulus MN equal to the product of the first N degrees and
MN not dividing c −aN. Pass criterion: all 4000 candidates are killed. Counterexample
44

inputs that should be rejected: the naive partial-sum family aN equals 2N −1 (satisfied by
c equals −1, hence as a compatible-family input it fails the “non-convergent” predicate);
the constant family with zero increment when no diagonalisation choice is made (satisfied
by every integer). Status: actually run and passed. Source registration: machine check of
the present article (self-certified); it is evidence, not a theorem. Special registration: “4000
candidates killed” is a window reading and is not extrapolated to the general conclusion “no
compatible family exists”; that non-existence is borne by the diagonalisation argument of
Section 4.4 and of Case B in Section 3.3, and the enumeration serves only as corroboration.
What is preserved: the diagonalisation construction kills every enumerated candidate
within the finite window as expected, in the same direction as its killing property at the
argumentative level.
Common misreading: 4000 candidates killed proves that no integer can reproduce the
family (wrong: finite enumeration excludes only what is enumerated, not all integers).
A.3 Description of Key Algorithms
The following five algorithms are the entire computational carriers of the assertions of
this section. All arithmetic is exact arithmetic of integers and rationals; floating point is
forbidden to participate; the correctness statements of each algorithm carry the [Proved]
tag.
A.3.1 (Rank and kernel dimension by fraction-free Gaussian elimination) [Proved]
Input: a rational matrix M. Output: the rank of M. Steps: select a pivot column by
column, normalise by the pivot row and eliminate the remaining rows; increment the rank
count for each completed column. Termination: each pivot elimination processes at least
one column, and the number of columns is finite. Correctness: elementary row operations
preserve rank; at the end of elimination the number of nonzero rows is the rank; the kernel
dimension equals the number of columns minus the rank (rank–nullity theorem over the
rational field).
What is preserved: the kernel-dimension reading of C1 is obtained by an algebraic
method free of rounding error.
Common misreading: the elimination result depends on the order of pivot selection
(wrong: the rank is an invariant of pivot selection).
A.3.2 (Symbolic pushforward and degree counting) [Proved] Input: source cycle vertex
count n, target vertex count n′, vertex map f. Output: the signed coefficient vector of
the target 1-chain, or a degeneracy report. Steps: for each source vertex i, its outgoing
edge (i, i + 1 mod n) is mapped by f; if the images of the two endpoints coincide, report
degeneracy; if the image edge is in the positive direction, add one to the positive count of
the target start point, and if the image edge is in the negative direction, add one to the
negative count of the target endpoint; the coefficient is the difference of the positive and
negative counts. Independent verification convention: count the number of preimages of
each image vertex; if uniform, the degree equals n/n′. Correctness: chain maps preserve
oriented sums, and the signed coefficient is the image of the induced map on H1 applied
to the fundamental cycle.
What is preserved: the degree readings of C2 and C3 are cross-verified by two
independent conventions of the same map.
Common misreading: one of the two conventions can be omitted (wrong: omitting
one makes sign errors and covering errors indistinguishable).
A.3.3 (Verification of compatible residue families) [Proved] Input: an assignment of
45

integers k 7→ak. Output: a Boolean decision. Steps: verify layer by layer that 3ak is
congruent to 1 mod 2k; verify pairwise that ak′ −ak is divisible by 2k when k < k′; verify
layer by layer that |ak| is at least the floor of 2k divided by 3 and that the values are
pairwise distinct. Correctness: all steps are direct congruence arithmetic, terminating in
finitely many steps.
What is preserved: the five conditions of C4 are verified independently one by one,
none derived from the others.
Common misreading: the pairwise-distinctness condition is redundant (wrong: it
excludes trivial reparametrisation and is part of the “non-integral reproduction” reading).
A.3.4 (Lattice inclusion and strict step determination) [Proved] Input: a chain of
full-rank integer square matrices B0, B1, . . . . Output: chain validity, strict step count,
final index. Steps: verify that each determinant is nonzero; for adjacent pairs, solve the
linear equations B0x equal to each column of B1; if all rational solutions are integral then
inclusion holds, and if simultaneously some column of B0 has a non-integral solution then
the inclusion is proper; count the number of proper inclusions as the strict step count; the
upper-bound verification compares the strict step count with the floor of the logarithm of
the absolute determinant of the last term. Correctness: a full-rank lattice L1 is contained
in L0 if and only if each column of B1 lies in L0; the inclusion is proper if and only if the
index is greater than 1; the doubling lemma of Section 3.2 gives the logarithmic upper
bound.
What is preserved: the reading of C5 runs at the level of integer decidability, with no
lattice-isomorphism decision required.
Common misreading: rational solutions being integral is equivalent to the two lattices
being equal (wrong: it only gives inclusion; proper inclusion requires separately verifying
that the reverse fails).
A.3.5 (Choice of diagonalisation growth steps) [Proved] Input: candidate enumeration
c1, . . . , cm and degree sequence d0, . . . , dm−1 (where the growth step satisfies |d| at least
2). Output: the stage sequence (a, M). Steps: initialise a equals 0, M equals 1; at step
j compute t equals cj −a; if M does not divide t, the increment is zero; if M divides
t, write k equals t/M, and choose an increment s in {0, . . . , |d| −1} such that s is not
congruent to k mod |d|—the number of residue classes is at least 2, so such an s necessarily
exists; update a to a + M · s and M to M · |d|. Termination is obvious. Correctness: the
increment at each step is a multiple of M, so compatibility is preserved; the construction
of the growth steps is step-by-step isomorphic to the killing argument of Case B in Section
3.3.
What is preserved: the output family of C6 agrees with its target property at the
argumentative level within the window.
Common misreading: after the candidates are exhausted the algorithm automatically
terminates with the conclusion “all killed” (wrong: it only reports the reading within the
window; the general conclusion belongs to the argumentative level).
A.3.6 (Algorithm–assertion coverage registration) [Proved] The computational carrier
of assertion C1 is A.3.1; of C2, C3 is A.3.2; of C4 is A.3.3; of C5 is A.3.4; of C6 is A.3.5.
The coverage relation is a finite enumeration, with no unregistered assertion.
What is preserved: each [Measured] assertion is traceable to a [Proved] algorithm, and
the separation of the measurement and theorem channels lands on a concrete carrier.
Common misreading: correctness of the algorithm implies the assertion is a theorem
(wrong: correctness of the algorithm only guarantees “computed correctly”; the assertion
remains a reading about specific inputs).
46

A.4 Run Records and Summary of Determinations
A.4.1 (Run log) [Measured] All assertions were actually run in a Python 3 standard-library
environment, with exit code 0, output all six items C1 through C6 True, total elapsed
time about 6.6 seconds (including interpreter startup), with no floating point involved
throughout. Source registration: machine check of the present article (self-certified); it is
evidence, not a theorem.
What is preserved: all six assertions pass under their registered input domains and
criteria, and are reproducible.
Common misreading: the sum of the six Trues constitutes theorem-level confirmation
(wrong: each item is a window reading, and none is upgraded to a theorem).
A.4.2 (Final declaration) [Proved] All machine-check numerical values in this appendix
are independent verification; the proofs of all theorems in this article do not depend on
any number in this section; wherever a numerical observation appears in this appendix,
its role is uniformly that of a corroborating reading, and its generality is uniformly borne
by the argumentative level.
What is preserved: the functions of reproducibility and of proof complete their final
separation within this appendix.
Common misreading: this declaration weakens the value of machine checks (wrong: it
only delimits the boundary of functions and does not assess evidential strength).
47
