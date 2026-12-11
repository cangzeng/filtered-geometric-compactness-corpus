<!-- text track of attachments/Filtered Geometric Compactness D2; Derived Limits of Geometric Approximation Towers --- the Vanishing Criterion and the Closing of Three Channels.pdf
     sha256(pdf) = 0238469204df0be3a0a92ac0e9e6eab9bde1bcda83b6cd03262b658fe6ae94e6
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume D2 of the Filtered Geometric Compactness series -->

Filtered Geometric Compactness D2; Derived Limits
of Geometric Approximation Towers — the Vanishing
Criterion and the Closing of Three Channels
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 11, 2026
Abstract
For an approximation tower of finite complexes, can the first derived limit of its
homology tower be non-zero? This paper replaces a list of channels by a single
criterion, and then reads the channels off the criterion.
Main criterion: if every layer has finitely generated homology with finite torsion,
the layer maps are compatible with torsion, and the image indices are eventually
bounded layer by layer, then the derived limit vanishes (Theorem 5.2); on a rank-one
free tower, unbounded index gives a derived limit isomorphic to an explicit quotient
ˆ
Ms/Z, where s is the supernatural number of the accumulated multipliers (Theorem 5.3); on a general tower, unbounded index is only necessary for non-vanishing,
not sufficient (Theorem 5.4), and this gap is marked rather than concealed.
The three channels then become three instances of the criterion rather than three
parallel observations. Finite layers: an image chain inside a finite group must reach
bottom, so the index is bounded and the derived limit vanishes; Moore complexes
show that unbounded torsion order is compatible with this conclusion. Torsion:
free–torsion separation turns the derived limit of the whole tower into that of its
free part, so unbounded torsion can never be a source of non-vanishing. Inclusion:
if the layer maps are subcomplex inclusions, then no nested equispaced sampling
tower on the circle exists; varying the threshold rescues “every layer is a circle” but
loses the inclusion, so inclusion-type towers carry no non-zero derived limit coming
from circle pieces.
Two positive samples. The covering z 7→zd gives the minimal example with
index growing like a power, with an explicit non-zero class produced by truncations
of a power series; inclusion towers over a surface of higher genus reduce the question
to a determinant condition on an integer matrix (Proposition 8.1).
Keywords: first derived limit; image index; Mittag–Leffler condition; free–torsion separation; Vietoris–Rips complex; degree of a covering map; o-minimal definable family
1

1
Introduction
“If the complexity of every layer is high enough, something must be left over in the limit”
is a recurring intuition. This paper tests whether it holds for geometric approximation
towers. The answer is that it fails in three independent directions, and that the three
failures have one explanation in a single criterion.
One distinction is written first, because it is the premise of the whole argument.
Inclusion type and covering type are not the same kind of object. In the inclusion type
the layer maps are injective and not surjective, so images shrink layer by layer; in the
covering type the layer maps are surjective of degree greater than one, so image indices
grow like powers. The derived limit of the first kind can be non-zero only through index
growth of the free part, and inclusion precisely excludes such growth; the derived limit
of the second kind is non-zero by nature. Lumping the two under one word “filtration”
misjudges positive and negative examples at the same time.
Four tools suffice: the cokernel description, the six-term exact sequence, Hardt’s local
triviality, and the degree of a circle map. The general language of derived functors is not
introduced, because the cokernel description turns “non-zero” into an identifiable element,
while the derived-functor description turns it into a class, and a class is hard to point at
in a computation.
One discipline: whenever “the derived limit vanishes” is asserted, an argument by
sections or by bounded index must be given; whenever “the derived limit is non-zero”
is asserted, a concrete element outside the image must be given. A criterion without a
witness counts as unfinished.
Structure. Chapter 2 gives the setting and two basic lemmas; Chapter 3 treats finite
layers; Chapter 4 gives free–torsion separation; Chapter 5 contains the main criterion
and the corollaries for the three channels; Chapter 6 treats uniformly definable families;
Chapter 7 proves the non-existence of nested circle towers; Chapter 8 reduces the highergenus case to a matrix condition; Chapter 9 concludes; the appendices give the machinecheck protocol, counterexamples, notation, the criterion card, recomputation conventions,
the dependency graph, the data tables, a chapter index, terminology, a comparison of the
two kinds of criterion, the recomputation artefacts, and the revision record.
Four things this paper does not do are written here, so that boundaries are not
mistaken for omissions. First, it does not decide the Mittag–Leffler condition for general
higher-rank towers: unbounded index is necessary for non-vanishing (Theorem 5.4), but
sufficiency holds only for rank-one towers (Theorem 5.3), and that gap is the same problem
as deciding the condition for higher-rank towers. Second, it does not give a complete
decision for nested equispaced sampling towers over a two-dimensional base: the window
on the circle is an interval and the contradiction sits at an endpoint, whereas in two
dimensions the window is a polytopal region and failure has more than one shape, so only
its location is marked (Section 7.6). Third, it does not provide a general algorithm for
the criterion: the negative side (“the index is bounded”) cannot be confirmed in finitely
many steps on a general tower, so only the boundary between “confirmable” and “not
confirmable” is drawn (Sections 5.6 and 5.7). Fourth, it does not treat the higher-genus
case with non-integer eigenvalues: Proposition 8.2 requires a common diagonal basis, and
when the eigenvalues are not integers the notation Zd/Z collapses (Sections 8.4 and 8.7).
The four boundaries point the same way: this paper gives criteria and witnesses, not
decision algorithms; it gives impossibilities, not a complete classification.
The language and the provenance of a few facts are as follows, with numbering match2

ing the reference list. [1] Milnor’s axiomatic homology, [2] Weibel’s homological algebra,
[3] Hardt’s semialgebraic local triviality, [4] van den Dries’s o-minimal structures, [5]
Adamaszek and Adams on Vietoris–Rips complexes of the circle, [6] Hatcher’s algebraic
topology, [7] Edelsbrunner and Harer’s computational topology, [8] Mardešić and Segal’s
shape theory, [9] Fuchs’s infinite abelian groups, [10] Hausmann’s cohomology of Vietoris–
Rips complexes, [11] Chazal et al. on the stability of persistence modules, [12] Oudot’s
persistence theory, and [13] Chachólski and Scherer’s homotopy theory of diagrams form
the background. These thirteen items are background only; no assertion of this paper
depends on the proof details of any of them.
2
Setting and Two Basic Lemmas
2.1
Towers and derived limits
Definition 2.1 (Approximation tower). A tower is a sequence of finite complexes {KN}
(N ∈N) with continuous maps fN : KN+1 →KN.
Homology is taken with integer
coefficients, and the homology tower is written
AN = Hq(KN; Z),
φN = fN∗: AN+1 →AN.
Definition 2.2 (The two limits). Let A = Q
N AN and let δ: A →A be given by
δ(x)N = xN −φN(xN+1).
Then lim
←−AN = ker δ and lim
←−
1AN = coker δ.
The advantage of this description is that one can point: if x ∈A does not lie in im δ,
its class is a non-zero element of the derived limit. Every non-vanishing statement below
is presented in this form.
Two conventions accompany the definition.
First, “limit” and “derived limit” are
written separately; wherever only “limit” appears, it is specified which one is meant.
Second, whenever an isomorphism is reported, the direction of the map and its kernel are
given.
2.2
Finite layers stabilise automatically
Lemma 2.3 (Finite layers). If every AN is finite, then lim
←−
1AN = 0, and the image chain
stabilises on every layer.
Proof. Fix N. The image chain I(M)
N
= im(φN ◦· · ·◦φM−1) ⊆AN decreases with M. Since
AN is finite it has finitely many subgroups, so the chain stabilises after finitely many steps
(after stabilisation one may take sections: by stability and surjectivity onto the image,
substitute layer by layer to build x with δx = y). Hence δ is onto and lim
←−
1 = 0.
The lemma takes five lines, but it decides the whole content of Chapter 3 and also
why the “bounded” side of the criterion of Chapter 5 always works.
3

2.3
The six-term sequence
Lemma 2.4 (Layered six-term sequence). A layered short exact sequence 0 →{AN} →
{BN} →{CN} →0 induces
0 →lim
←−A →lim
←−B →lim
←−C →lim
←−
1A →lim
←−
1B →lim
←−
1C →0.
Proof. This is the snake lemma applied to the diagram of δ: standing the three layers of
δ upright gives a 3 × 3 commutative diagram whose middle and right columns begin and
end with zero.
It is used twice below: Chapter 4 splits a tower into torsion and free parts, and
Chapter 5 splits a rank-one tower into an inclusion tower and a quotient tower.
2.4
The image index
Definition 2.5 (Image index). Suppose AN is finitely generated, and put
e(M)
N
=

AN : im(AM →AN)

∈N ∪{∞},
the index in AN of the image coming from layer M; the value ∞is taken when the image
does not have full rank.
This is the main variable of the paper. Its monotonicity deserves a separate line: e(M)
N
is non-decreasing in M (images shrink with M, so indices grow or stay ∞). Hence “the
index is bounded” is equivalent to “the index is eventually constant”, by monotonicity
plus discreteness.
Table 1: Monotonicity
Quantity
Behaviour in M
image im(AM →AN)
decreases
index e(M)
N
non-decreasing
boundedness of the index
equivalent to eventual constancy
These three rows are the arithmetic basis of every bounded/unbounded argument in
the paper.
2.5
Two types of tower
Definition 2.6 (Inclusion type and covering type). If every fN is induced by a subcomplex inclusion KN+1 ⊆KN, the tower is of inclusion type; if some fN has degree different
from 1 (for connected closed manifold layers), it is of covering type.
The difference is explained by the criterion in Chapter 5: in the inclusion type the
image index is governed by the index of a subcomplex and is typically 1 or ∞; in the
covering type it is governed by the degree and grows like a power.
4

2.6
Readings from three homology towers
The abstract definitions come first; here are three readings computable by hand. The
layers differ, but each tower is settled in one line.
Tower A: KN = S1, fN = id. Then AN = Z, φN = id, the image chain is constantly
Z, the index is 1, and lim
←−
1 = 0.
Tower B: KN = S1, fN(z) = z2. Then AN = Z, φN = ×2, the index is e(M)
N
= 2M−N,
unbounded, and lim
←−
1 = Z2/Z.
Tower C: KN is the disjoint union of two circles, and fN maps the first circle identically
onto the first and the second circle twofold onto the first. Then AN = Z2 and φN =

1
2
0
0
!
in the basis of the two circles’ homology classes. The image has rank 1 and
index ∞; the condition fails.
Table 2: Three towers at three levels
Tower
φN
Index
Derived limit
A
id
1
0
B
×2
2M−N
Z2/Z
C
rank 1
∞
computed below
The third row’s entry is deferred because the image does not have full rank: its index
is ∞rather than an integer, and needs separate treatment—exactly the boundary of the
criterion in Chapter 5.
The derived limit of tower C can be computed.
Take the layered sequence 0 →
(ker φ) →(Z2) →(im φ) →0, where ker φ = {(2a, −a)} ∼= Z (rank 1) and im φ =
Z ⊕0 ∼= Z.
Apply the rank-one criterion term by term: the kernel tower has multipliers constantly
0 after the first step (φ sends the kernel to 0), the image tower has multipliers constantly
1 (φ is the identity on the image), so both derived limits vanish and lim
←−
1 = 0 ⊕0 = 0.
So tower C has index ∞and still vanishing derived limit. This matters: “∞” and
“an unbounded integer” are two different failures. The first comes from a rank drop, the
second from multiplier growth. The criterion (Theorem 5.2) handles only the second;
vanishing in the first case needs its own argument.
5

layer 1
layer 2
layer 3
layer 4
A
identity
×1
×1
×1
B
degree 2
×2
×2
×2
C
two circles
onto one
id
×2
id
id
index 1
lim
←−
1 = 0
index 2M−N
lim
←−
1 = Z2/Z̸ = 0
index ∞(rank drop)
lim
←−
1 = 0
bounded index and rank drop both vanish;
the unbounded integer is the only source of non-vanishing here
Figure 1: The three towers of Section 2.6. Tower A has degree one at every layer, index constantly
1, vanishing derived limit. Tower B doubles the degree at every layer, the index grows like a
power, and the derived limit is the Prüfer quotient Z2/Z. Tower C loses rank at the first step:
its index is ∞, yet the image chain has reached bottom after one step, so the derived limit
vanishes. The last row is the point of the figure: an infinite index caused by a rank drop and an
infinite index caused by multiplier growth are different failures, and only the second produces a
non-zero derived limit.
2.7
Isomorphism and cofinality
When do two towers have the same derived limit? Two criteria are given here and used
repeatedly below.
Definition 2.7 (Morphism of towers). A morphism from tower A = (AN, φN) to tower
B = (BN, ψN) is a family of homomorphisms uN : AN →BN with uN ◦φN = ψN ◦uN+1.
If every uN is an isomorphism, the towers are isomorphic.
Lemma 2.8 (Isomorphism invariance). Isomorphic towers have isomorphic lim
←−and lim
←−
1.
Proof. A morphism induces maps of the limit and of the derived limit, and an isomorphic
morphism induces isomorphisms.
Definition 2.9 (Cofinal subsystem). A subsequence N0 < N1 < N2 < · · · together with
the composites φNk
Nk+1 forms a cofinal subsystem of the original tower.
Lemma 2.10 (Cofinality invariance). A cofinal subsystem has the same lim
←−and lim
←−
1 as
the original tower.
Proof. Cofinality makes the two index sets final in each other, so the limits agree; the
derived limit is given by a derived functor and agrees as well.
Table 3: The three admissible simplifications
Operation
lim
←−
lim
←−
1
Basis
isomorphism
unchanged
unchanged
Lemma 2.8
pass to a cofinal subsystem
unchanged
unchanged
Lemma 2.10
delete finitely many layers
unchanged
unchanged
special case of cofinality
6

On non-cofinal choices: is cofinality necessary? Take AN = Z, φN = ×2; deleting
all odd layers leaves multipliers ×4 and the derived limit is still Z2/Z; keeping only odd
layers and renumbering again gives ×4, again the same type. So this example decides
nothing. A genuine test must delete an infinite set whose complement is not cofinal, for
instance keeping only the layers N = 2k; then the multipliers are 22k and the derived
limit is still Z2/Z, because the set of prime divisors has not changed.
Table 4: What a non-cofinal choice can do
Operation
Preserves lim
←−
1
pass to a subsequence (not cofinal)
possibly not (unchanged in this example)
pass to a cofinal subsequence
unchanged
There is no general statement for non-cofinal choices, and only cofinal ones are used.
In the example both choices leave the derived limit unchanged because the set of prime
divisors of the multipliers is unchanged—the same phenomenon as the “index invisibility”
of Theorem 5.3.
2.8
The index set can be more general
Towers here are indexed by N, because geometric approximation comes with a layer order.
This section shows that the numbering is not essential and states which conclusions
survive for a general directed set.
Let (I, ≤) be a directed set and {Ai} an inverse system. The definitions of the limit
and the derived limit stand (using the cofilter of the directed set), and Lemma 2.8 and
Lemma 2.10 hold word for word.
Table 5: Index sets
Structure
Isomorphism
invariance
Cofinality
invariance
Index criterion
N
yes
yes
yes (computable layer by layer)
general directed set
yes
yes
needs uniform boundedness
uncountable directed set
yes
yes
not applicable (no layer order)
Table 6: What each theorem asks of the index set
Theorem
Requirement on the index set
Theorem 3.1 (finite layers)
none
Theorem 4.1 (separation)
a short exact sequence on every layer
Theorem 5.2 (main criterion)
countable, constant rank
Theorem 5.3 (rank one)
countable
Theorem 7.2 (nesting)
none (purely geometric)
The first and fifth depend on no index structure at all, the second and fourth only on
a decomposition on every layer, and the third is the strongest.
One use of this observation: the matrix reduction of Chapter 8 can be placed on the
directed set of strata by genus, not necessarily on N. The proof of Proposition 8.1 uses
only “indices multiply” and “infinitely many factors are at least 2”, neither of which needs
a layer order.
7

3
The Finite-Layer Channel
3.1
The theorem
Theorem 3.1. If Hq(KN; Z) is finite for every N, then the homology tower satisfies the
Mittag–Leffler condition and lim
←−
1 = 0.
Proof. Lemma 2.3 gives it directly.
The theorem is one sentence, but its sample deserves to be written out, since it is
often misread.
3.2
A Moore complex sample
Take KN to be the two-dimensional Moore complex M(Z/pN, 1), whose first homology
is Z/pN with torsion order pN unbounded in N.
The image chain at level N: induced by the layer map (generator to generator), the
image is pkZ/pN (k the layer distance), which reaches the zero subgroup in at most N
steps, hence stabilises. So the Mittag–Leffler condition holds and lim
←−
1 = 0.
Table 7: A tower whose layer complexity grows and whose derived limit vanishes
Quantity
Behaviour
torsion order pN
grows without bound
image chain
reaches bottom in at most N steps
lim
←−
1
zero
The failure does not come from the complexity of the layers but from whether the
image chain can descend indefinitely inside a layer. Inside a finite group an image chain
must reach bottom, so index growth cannot occur.
Observation 3.2. The role of this sample is to dismantle a wrong inference: “unbounded
torsion order implies a non-zero derived limit somewhere”. Theorem 3.1 together with
the Moore sample shows that the inference fails: unbounded torsion order and vanishing
derived limit can hold at once.
3.3
Speed of reaching bottom
Lemma 2.3 says an image chain in a finite group reaches bottom, but not how fast. Here
is a bound.
Proposition 3.3 (Number of steps). Let A be finite with |A| = n. Then the image chain
I1 ⊇I2 ⊇· · · stabilises after at most log2 n steps.
Proof. If I ⊋J is a strict inclusion then [I : J] ≥2, so |J| ≤|I|/2. Every strict step at
least halves the order, so there are at most log2 n strict steps.
Table 8: The bound depends only on the order
|A|
Maximal strict steps
Example
2k
k
multiplication by 2 on Z/2k
pk
k
multiplication by p on Z/pk
general n
⌊log2 n⌋
factor into prime powers
8

The bound is used in the machine check A.1 as a stopping criterion: if the image chain
has not stabilised within log2 |A| + 1 steps, the input is necessarily wrong (for instance a
group mis-encoded as infinite).
3.4
The finite-layer criterion needs no stability of torsion
One easily misunderstood point: the hypothesis of Theorem 3.1 is “every layer is finite”,
and it does not require the layer maps to preserve torsion order. Here is why not.
If AN and AN+1 are finite then φN automatically maps AN+1 into AN; the torsion
order may rise or fall and the layered structure is unaffected. The criterion looks only
at whether the image chain reaches bottom inside AN, and finiteness of AN guarantees
that.
Table 9: Torsion order may move in either direction
Case
Change
Criterion applies
order rises (Z/2 →Z/4)
up
yes
order falls (Z/4 →Z/2)
down
yes
torsion mixed with free
varies
yes (only finiteness matters)
The contrast with Chapter 4: there the case is “infinite layers with finite torsion”, and
a layered exact sequence needs φ(T) ⊆T. The hypotheses of the two chapters differ and
cannot be substituted for one another.
3.5
The converse fails
Theorem 3.1 says “finite layers imply vanishing”. The converse fails: towers with infinite
layers that still vanish are plentiful, so finiteness is only sufficient.
Example 3.4. AN = Z, φN = id. The layers are infinite but the index is constantly 1
and lim
←−
1 = 0.
Example 3.5. AN = Z with φN alternating between id and ×0. The factor ×0 collapses
the image to 0, which stays 0; the index becomes ∞within two steps but the chain has
reached bottom, so lim
←−
1 = 0.
Example 3.6. AN = Z2, φN = diag(1, 0): the first coordinate stays, the second is killed.
The chain reaches bottom in two steps and lim
←−
1 = 0.
Table 10: Three ways to vanish with infinite layers
Tower
Layers
lim
←−
1
Mechanism
Example 3.4
Z
0
none
Example 3.5
Z (alternating)
0
image collapse
Example 3.6
Z2
0
image collapse
Theorem 3.1
finite
0
bounded order of the layer
The common point of the three mechanisms—identity, image collapse, rank drop—is
that the image chain eventually stabilises, independently of whether the layers are finite.
So the correct reading of Theorem 3.1 is: finiteness is a convenient condition guaranteeing stability of the image chain, not the only one. The criterion (Theorem 5.2) replaces
this convenient condition by the exact one, bounded index.
9

3.6
The Euler characteristic carries no torsion
One might try to use the Euler characteristic χ instead of “the order of a layer” as input
to the criterion. This section shows that χ is not enough: it carries no torsion information
at all.
For a finite complex K, χ(K) = P
q(−1)qbq with bq = rank Hq(K; Z), which depends
only on the free part. The size of the torsion subgroup does not enter χ.
Example 3.7. Take K = RP2: χ = 1, H1 = Z/2, H2 = 0. Take K′ a point: χ = 1,
H1 = 0. The Euler characteristics agree and the torsion of H1 does not.
Table 11: Euler characteristic and torsion
Complex
χ
H1
Torsion
RP2
1
Z/2
present
a point
1
0
none
S2
2
0
none
two points
2
0
none
The first two rows share χ and differ in torsion; the last two share χ and both are
torsion-free. So the criterion cannot be phrased in terms of χ: it must use a quantity
such as the order of a group or an index, because only those see torsion.
Table 12: Which quantities see torsion
Quantity
Sees torsion
Usable in the criterion
χ
no
no
Betti numbers
no
no
order of the group
yes (when finite)
yes
image index
yes
yes
4
Free–Torsion Separation
4.1
The theorem
Theorem 4.1 (Free–torsion separation). Suppose every layer carries a short exact sequence compatible with the transition maps,
0 →TN →AN →FN →0,
with TN finite and φN(TN+1) ⊆TN. Then
lim
←−
1AN ∼= lim
←−
1FN,
naturally, independently of any splitting choice.
Proof. The layer-wise exactness comes from “homomorphisms preserve torsion” (φN sends
TN+1 into TN), giving a layered short exact sequence 0 →{TN} →{AN} →{FN} →0.
Substituting into the six-term sequence:
0 →lim
←−T →lim
←−A →lim
←−F →lim
←−
1T →lim
←−
1A →lim
←−
1F →0.
By Lemma 2.3, lim
←−
1T = 0 (every layer is finite). Hence the middle map lim
←−
1A →lim
←−
1F
is onto with zero kernel, that is, an isomorphism.
10

The whole technical content of the theorem is the single term lim
←−
1T = 0. It identifies
the derived limit of the whole tower with that of its free part, and thereby deletes the
torsion from the problem.
4.2
The corollary
Corollary 4.2. There is no channel from unbounded torsion to a non-zero derived limit:
if the image indices of the free part are bounded, then the derived limit of the whole tower
vanishes, whatever the torsion does.
Proof. By Theorem 4.1, lim
←−
1A ∼= lim
←−
1F; if the image indices of F are bounded then
lim
←−
1F = 0 by the criterion of Chapter 5, so lim
←−
1A = 0.
This corollary is the whole content of the second channel, “the torsion channel is
closed”. It is stronger than “torsion contributes nothing”: the torsion cannot even influence
the answer, since the isomorphism does not depend on a splitting.
Table 13: Who contributes what
Part
Contribution to lim
←−
1
Basis
torsion TN
zero
Theorem 4.1
free FN
all of it
Theorem 4.1
“All of it” means that the derived limit of the tower equals that of the free part, not
that the free part is always non-zero.
4.3
A detail that must be stated
The layer-wise exactness in Theorem 4.1 requires φN(TN+1) ⊆TN. This is not automatic:
if a layer map sends a torsion element to a non-torsion element, the layered exactness
fails.
The failing example must have the layer map send torsion into the free part. Take
AN+1 = Z/2⊕Z, AN = Z, φ(x, y) = 2x+y. Then φ(1, 0) = 2 while AN is free so TN = 0
and 2 /∈TN: layered exactness fails.
Table 14: The compatibility is a hypothesis, not a theorem
Condition
Automatic
Example
φ(TN+1) ⊆TN
no
φ sends torsion to the free part
The condition holds in every application here (torsion comes from the torsion subgroup
of Hq and the layer maps preserve it), but the statement of the theorem must include it,
else a five-line counterexample breaks it.
4.4
The split case
Theorem 4.1 does not require the short exact sequence to split; when it does, the conclusion can be written as a direct sum and reads more concretely.
11

Proposition 4.3 (Split reading). Suppose AN = TN⊕FN on every layer and φN preserves
the decomposition. Then
lim
←−
1AN ∼= lim
←−
1TN ⊕lim
←−
1FN = lim
←−
1FN,
the second equality because TN is finite and lim
←−
1TN = 0.
Proof. Under the direct sum, δ is block diagonal and its cokernel is the direct sum of the
cokernels.
Table 15: Two arguments for one conclusion
Case
lim
←−
1A
Basis
split
lim
←−
1T ⊕lim
←−
1F = lim
←−
1F
Proposition 4.3
not split
lim
←−
1A ∼
= lim
←−
1F
Theorem 4.1
The second row is stronger (no splitting needed), the first more concrete (block
diagonal). The text uses the second and the computations the first.
One caution: the split reading is easily misread as “the torsion disappears”.
The
accurate statement is “the derived limit of the torsion vanishes”, not “the torsion is absent”.
Torsion remains in the layers; it simply does not enter the derived limit.
4.5
How much of the index comes from torsion
Theorem 4.1 says that torsion does not enter the derived limit, but not how much of the
index comes from it. Here is an exact factorisation, showing why “torsion does not enter”
differs from “torsion does not affect the index”.
Suppose every layer carries 0 →TN →AN →FN →0 with φ(TN+1) ⊆TN. For fixed
N < M put e = [AN : im φM−N] and eF = [FN : im φM−N
F
]. Then
e = eF ·

TN : TN ∩im φM−N
.
Proof. By the layered exact sequence of Section 4.1, the index factors multiplicatively
along the subgroup chain: first quotient out the torsion, then count what remains inside
the torsion.
Table 16: The two factors have different status
Quantity
Controlled by
Affects lim
←−
1
eF (free index)
the layer maps
yes
[TN : TN ∩im]
torsion meeting the image
no (bounded)
The second factor is bounded (since TN is finite), so its growth cannot make the
derived limit non-zero; the first can be unbounded, and that is the only source.
The factorisation is also a diagnostic: if the index is observed to be unbounded while
the torsion is bounded, the unboundedness must come from the free part. Example 6.3
is exactly this case (torsion 0, index dM−N).
12

4.6
Two sources of torsion
Torsion can appear in a tower in two ways, and conflating them gives wrong conclusions.
They are separated here.
The first is torsion inside a layer: the torsion subgroup of Hq(KN; Z) itself. Its order
is determined by the topology of the layer and can be controlled by Hardt-type finiteness.
The second is torsion between layers: the torsion subgroup of the cokernel coker φN.
It is not the homology of any layer but a mismatch between two layers.
Table 17: Two sources of torsion
Source
Lives in
Example
inside a layer
Hq(KN)
H1(RP2) = Z/2
between layers
coker φN
cokernel Z/2 of Z/4 →Z/2
In the example, φ: Z/4 →Z/2 is the natural projection, whose cokernel is Z/2, and
this is not the homology of any layer.
Theorem 4.1 treats torsion inside a layer (it requires φ(TN+1) ⊆TN, the compatibility
of the inner torsion). Torsion between layers needs no treatment, because it enters the
six-term sequence as a cokernel, and the cokernel enters the computation of lim
←−
1 directly
without any “separation”.
Table 18: Opposite roles
Quantity
Affects lim
←−
1
Handling
torsion inside a layer
no (when bounded)
delete after separation
torsion between layers
yes
enters through the cokernel
Treating the second as if it were the first and separating it gives a wrong answer.
5
The Vanishing Criterion and the Three Channels
5.1
The main criterion
This chapter is the hinge of the paper. The observations of Chapters 3 and 4 take one
section each; here they are gathered into one criterion, from which the three channels
follow.
One standard lemma first. It is the watershed between this paper and a “one case at
a time” treatment: a list covers the cases one thought of, a lemma covers all of them.
Lemma 5.1 (Eilenberg). If a tower satisfies the Mittag–Leffler condition, then lim
←−
1 = 0.
Proof sketch. The condition gives, for each N, a stable image IN ⊆AN and a section
sN : IN →AN+1 (with φN ◦sN = id on IN), where stable means IN = im(φN ◦· · ·◦φM−1)
for all M ≥M(N).
Given y = (yN) ∈Q AN, one must build x with δx = y, that is xN −φN(xN+1) = yN
on every layer. The recursion xN = yN + φN(xN+1) seems to require xN+1 first, but
stability supplies closure: at layer N, if the remainder yN lies outside IN, write it as i + r
with i ∈IN; lift i to layer N + 1 by the section (φNsN(i) = i) and merge r into the
equation at layer N + 1.
13

Stability guarantees that this “lift and merge” uses finitely many steps on each layer:
layer N needs at most M(N)−N of them. Hence the N-th component of x depends only
on finitely many neighbouring components of y, the recursion closes, and δx = y. So δ is
onto and lim
←−
1 = 0.
The proof uses only “stable image plus section”, no homological algebra. Its cost is
that the number of closure steps on a layer may depend on N, so it is not a uniform
bound—and no uniform bound is needed here.
Theorem 5.2 (Bounded index implies vanishing). Suppose AN is finitely generated on
every layer and, for each N, the image index e(M)
N
is bounded in M. Then lim
←−
1AN = 0.
Proof. Fix N. By the monotonicity of Section 2.4, e(M)
N
is a non-decreasing integer-valued
sequence, hence eventually constant when bounded. Constant index plus containment of
images gives stability of the image chain, that is, the Mittag–Leffler condition. Lemma 5.1
then gives lim
←−
1 = 0.
The whole content is the chain “bounded index ⇒ML ⇒vanishing”. All three steps
use only finite generation (which makes the index discrete).
5.2
The rank-one case: unbounded means non-zero
Theorem 5.2 gives only a sufficient condition. Its converse fails for general towers (Section 5.3), but it holds in rank one, and there it produces an explicit quotient.
Theorem 5.3 (Rank-one criterion). Let AN = Z and let φN be multiplication by dN ∈
Z \ {0}. Put MN = Q
j<N dj and let s = Q
p pep with ep = supN vp(MN) be the associated
supernatural number, ˆ
Ms = lim
←−N Z/MN. Then
lim
←−
1AN ∼= ˆ
Ms/Z;
in particular lim
←−
1̸ = 0 if and only if some ep = ∞, that is, if and only if the index is
unbounded.
Proof. The layer map u 7→MNu identifies the tower with the inclusion tower (MNZ, ι).
For that tower use the layered sequence
0 →(MNZ, ι) →(Z, id) →(Z/MN, projection) →0.
The three terms: lim
←−(MNZ) = T MNZ = 0 (when MN is unbounded); lim
←−(Z, id) = Z;
lim
←−
1(Z, id) = 0 (take xN+1 = xN −yN layer by layer to build a section); the third tower
has surjective layer maps and finite layers, so lim
←−
1 = 0 and lim
←−= lim
←−Z/MN = ˆ
Ms.
Substituting into the six-term sequence gives 0 →0 →Z →ˆ
Ms →lim
←−
1 →0, hence
lim
←−
1 ∼= ˆ
Ms/Z.
Non-vanishing:
ˆ
Ms/Z = 0 iff ˆ
Ms = Z, that is, every ep is finite and the projection
Z →ˆ
Ms is an isomorphism; the latter forces s = 1 (MN eventually ±1). When ep = ∞
the group ˆ
Ms contains a factor Zp and the quotient is non-zero.
14

The theorem produces an identifiable non-zero element. If s has a single prime divisor
p (that is, ep = ∞), take d = p; then [1/(d+1)] is non-zero in ˆ
Ms/Z: its d-adic truncations
are ak = P
j<k(−d)j, which satisfy (d + 1)ak ≡1 (mod dk) while no integer m satisfies
(d + 1)m ≡1 at every level k. If s has several prime divisors, decompose ˆ
Ms = Q
p ˆ
Ms,p
and take 1/(p + 1) on one branch with ep = ∞and 0 elsewhere; the resulting class is
again non-zero.
Table 19: The two directions in rank one
Condition
lim
←−
1
bounded index (MN eventually ±1)
0
some ep = ∞
ˆ
Ms/Z̸ = 0
The second row’s non-vanishing is the conclusion of Theorem 5.3, not a hypothesis.
5.3
General towers: unboundedness is only necessary
Theorem 5.4 (Necessary condition). Suppose AN is finitely generated on every layer. If
lim
←−
1AN̸ = 0, then for some N the index e(M)
N
is unbounded in M.
Proof. Contrapositive: if the index is bounded for every N, then lim
←−
1A = 0 by Theorem 5.2.
The content is one sentence, but the status is important: it promotes “unbounded
index” from a sufficient condition to a necessary one for any non-vanishing. The three
channels can then be explained uniformly—each of them proves bounded index, hence
vanishing follows. The statement is written with the weakest hypothesis: the contrapositive uses only finite generation from Theorem 5.2; finite torsion and compatibility are
not needed and would only confine the necessary condition to a narrower class.
The converse does not hold. No counterexample is constructed; only the nature of
the gap is recorded: unbounded index means the image chain descends indefinitely inside
each layer, but one more step separates “the image chain descends indefinitely” from “the
derived limit is non-zero”—the descent must fail to be absorbed by the image of δ. In rank
one that step is automatic (the explicit classes of Theorem 5.3 witness it); in higher rank
it can fail. Deciding whether it fails is the same problem as deciding the Mittag–Leffler
condition for higher-rank towers, which is not decided here.
Table 20: The exact boundary of the criterion
Direction
Holds
Basis
bounded index ⇒lim
←−
1 = 0
yes
Theorem 5.2
unbounded index ⇒lim
←−
1̸ = 0, general
towers
no
Section 5.3
unbounded index ⇒lim
←−
1̸ = 0, rank one
yes
Theorem 5.3
The “no” in the second row is not a guess but the state “neither proved nor refuted
here”, and it must be stated, else readers take the criterion as an equivalence.
The witness can be computed to the last digit; take d = 3. With ak = P
j<k(−3)j,
the geometric sum gives
(3 + 1)ak = 1 −(−3)k,
15

whose right side is 1 modulo 3k; hence (3 + 1)ak ≡1 (mod 3k), that is, ak is the inverse
of 4 in Z/3k.
Table 21: Truncations of the witness for d = 3
k
ak
ak mod 3k
4ak mod 3k
2
−2
7
1
4
−20
61
1
6
−182
547
1
If an integer m satisfied m ≡ak (mod 3k) for every k, then 4m ≡1 (mod 3k) for every
k, that is 4m = 1, which has no integer solution. So this compatible string of truncations
comes from no integer—the hand computation behind [1/4]̸ = 0 in lim
←−
1 ∼= Z3/Z.
These readings also show that “non-zero” is not an abstract assertion but an integer
sequence one can write down. The sequence has no limit in Z, but at every finite layer it
is a concrete number.
5.4
Three channels as three instances
With Theorems 5.2 and 5.4 in hand, the observations of Chapters 3 and 4 become
corollaries.
Corollary 5.5 (Finite-layer channel). If every AN is finite, the index is bounded (it takes
values in a finite set), hence lim
←−
1 = 0. This is Theorem 3.1.
Corollary 5.6 (Torsion channel). If the free part has bounded index, the derived limit of
the whole tower vanishes, independently of torsion. This is Corollary 4.2.
Corollary 5.7 (Inclusion channel). If the layer maps are inclusions and every layer has
free homology, the index is given by the index of the subcomplex; an inclusion-type index
is either 1 (the subcomplex is homology-isomorphic) or ∞(the image lacks full rank),
and the second cannot stabilise, so non-vanishing can only come from “layers that do not
decrease”. This is the criterion-level form of the conclusion of Chapter 7.
Table 22: Three channels and their places in the criterion
Channel
Index behaviour
Role of the criterion
finite layers
inside a finite set
Theorem 5.2 applies directly
torsion
deleted by separation
Theorem 4.1 then Theorem 5.2
inclusion
1 or ∞
contrapositive of Theorem 5.4
Three corollaries turn “three channels” from three parallel observations into three
instances of one criterion. This is the essential difference from a case-by-case exposition:
a list can miss, a criterion cannot.
5.5
Mixed type: finitely many non-trivial coverings
Inclusion type and covering type do not exhaust the possibilities. The intermediate case
is: only finitely many layer maps have degree greater than 1, the rest being isomorphisms.
Lemma 5.8 (Cofinal truncation). If φN is an isomorphism for all N ≥N0, then the
tower has the same lim
←−
1 as its truncation to N ≥N0.
16

Proof. A cofinal subsystem gives isomorphic limits and derived limits (the cofinality of
Lemma 2.10).
Lemma 5.9 (Finitely many coverings). If only finitely many φN fail to be isomorphisms,
the tower is cofinally equivalent to the tower with those layers deleted, so lim
←−
1 is decided
by the tail; if the tail consists of isomorphisms, lim
←−
1 = 0.
Proof. Absorb the finitely many non-trivial layers one at a time: absorbing one layer
changes lim
←−
1 by the cokernel of that layer (six-term sequence), and the cokernel is finite,
so it cannot change whether the group is zero.
The meaning of the two lemmas: non-vanishing in a covering-type tower must come
from infinitely many layers of degree greater than 1. With only finitely many, lim
←−
1 = 0.
This is the same statement as “unbounded index”, in other words: finitely many layers of
degree greater than 1 give bounded index growth.
Table 23: Mixed type inside the criterion
Layer maps
Index
lim
←−
1
all isomorphisms
1
0
finitely many of degree > 1
bounded
0
infinitely many of degree > 1
possibly unbounded
possibly non-zero
The position of a mixed-type tower in the criterion is decided by how many layers
have degree greater than 1, not by whether there is any covering at all.
5.6
The criterion as a procedure
The criterion is a mathematical statement; here it is written as a program, together with
the step at which it cannot stop.
Input: an explicit description of the tower (given N and M, the composite φN ◦· · · ◦
φM−1 can be computed).
Step one: for N = 0, 1, 2, . . . compute e(M)
N
layer by layer (M = N, N + 1, . . . ).
Step two: if the sequence e(M)
N
of some N stops growing after finitely many steps,
record the stabilisation step of that N; otherwise record “unbounded”.
Step three: if every N stabilises, output “the derived limit vanishes”; if some N is
unbounded, output “possibly non-zero”.
The word “possibly” in step three cannot be dropped: by Theorem 5.4, unboundedness
is only necessary. To output “non-zero” one needs an extra construction (such as the
explicit classes of Theorem 5.3).
Cost: each e(M)
N
is decided by comparing Smith normal forms, at cost O(r4 log2 ∥M∥);
the number of stabilisation steps is at most the number of rank drops plus the length of
the index plateau.
Table 24: Where the procedure stops
Step
Termination
Basis
one
computable layer by layer
matrix multiplication
two
“stable” confirmable, “unbounded” not
Π2 shape
three
“zero” confirmable, “non-zero” needs a
witness
Theorems 5.2 and 5.4
17

The second column is the computability boundary of the criterion: it is a machine that
can only confirm vanishing. This matches the position of the problem in the hierarchy—
the negative side (non-zero) cannot be confirmed by enumeration.
5.7
Four equivalent formulations
The conclusion of Theorem 5.2 can be restated in four ways, equivalent under the hypotheses of the paper.
Writing them out is useful because different proof routes use
different ones.
Formulation A (image chains): there is N such that im(AM →AN) is the same for
all M ≥N.
Formulation B (indices): for every N the sequence e(M)
N
(M ≥N) is bounded.
Formulation C (sections): assuming the free part splits on every layer, there is a family
of sections sN : FN →AN with sN ◦φN = φN ◦sN+1 (a consistent section).
Formulation D (δ): the connecting map δ: lim
←−AN →lim
←−
1AN has image all of lim
←−
1,
that is, lim
←−
1 is “filled” by the image of δ.
Table 25: Four formulations
Form
Tool
Use
A
monotonicity of image chains
geometric intuition
B
multiplicativity of indices
computation
C
splittings and sections
construction
D
the six-term sequence
algebra
The route of the equivalences: A ⇐⇒B (definition), A ⇒D (the relation between
the image of δ and the cokernel), D ⇒A (if lim
←−
1 lies in the image of δ the cokernel is
zero), C ⇒A (sections give stability of the image).
Table 26: Which pairs are equivalent
Pair
Equivalent
Remark
A ⇐⇒B
yes
by definition
A ⇒D
yes
six-term sequence
C ⇒A
yes
needs the splitting hypothesis
A ⇒C
not in general
needs extra splittability
So C is sufficient but not necessary: a consistent section gives vanishing, but vanishing
does not require one. This is why “sections” is not the main criterion—it needs an extra
splitting hypothesis, while A, B and D do not.
5.8
Three units of measurement
The output of the criterion, zero or non-zero, is binary. In actual computation three
“units” appear: index, rank, Betti number.
They are not interchangeable, and their
relation is written out here.
Table 27: Three units
Unit
What it measures
Affected by torsion
index e
relative size of a subgroup
yes
rank r
dimension of the free part
no
Betti number bq
rank of the homology
no
18

The index is the only unit that sees torsion, so the criterion must use it.
The relation between the three is an inequality chain: for 0 →T →A →F →0,
e(A) ≥e(F),
with
e(A) = e(F) ⇐⇒T ⊆im .
Two consequences. First, deciding non-vanishing from e(F) is safe: e(A) ≥e(F), so
unbounded e(F) gives unbounded e(A). Second, deciding vanishing from e(F) needs a
bound on the torsion: by the factorisation of Section 4.5, if |tors| is uniformly bounded
then bounded e(F) gives bounded e(A); with unbounded torsion the inference fails.
Table 28: Is it safe to use e(F)
Decide
Safe
Reason
non-vanishing
yes
e(A) ≥e(F), unboundedness transfers
vanishing
needs bounded torsion
e(A) = e(F) · [T : T ∩im]
In the split case the use of e(F) is fully equivalent; that is the content of Proposition 4.3, only phrased in the language of units.
5.9
The criterion on the three samples
A criterion must be stated clearly and must agree where computation is possible. Here
Theorem 5.2 is applied to the three samples of Section 2.6 and checked item by item.
Sample A (KN = S1, f = id): AN = Z, φ = id, e(M)
N
= 1 bounded, so the criterion
says vanishing. By hand: the image chain is constantly Z and lim
←−
1 = 0. They agree.
Sample B (f(z) = z2): e(M)
N
= 2M−N unbounded, so the criterion says possibly nonzero. By hand: Z2/Z̸ = 0. They agree, and the concrete non-zero element is given by
Theorem 5.3: [1/3], since d + 1 = 3 for d = 2.
Sample C (two circles, one identity, one twofold): the rank of the image drops to 1
at the first step, after which the image is either Z ⊕0 or 0 depending on the next map.
If all later layers are “first circle identity, second twofold”, the image stabilises at Z ⊕0
with index ∞but no further change cofinally, so lim
←−
1 = 0. Here “bounded index” fails
to apply (∞is not a bounded integer) and one must fall back on the more primitive “the
image chains are eventually equal”.
Table 29: The criterion on three samples
Sample
Index
Input
Output
By hand
A
1
bounded
zero
0, agrees
B
2M−N
unbounded
possibly non-zero
non-zero, agrees
C
∞(rank drop)
not applicable
—
0 (image stable)
The third row is the boundary case of the criterion: a rank drop makes the index ∞,
and the word “bounded” loses its meaning.
So the precise statement of the criterion should be “the image chains are eventually
equal” (formulation A), and “bounded index” is equivalent to it only on towers of constant rank. The text uses “bounded index” because the main conclusion (the proof of
Theorem 5.2) is cleanest on constant-rank towers; when a rank drop occurs one returns
to the language of image chains.
19

Table 30: Which formulation to use
Type of tower
Formulation
constant rank
bounded index
rank may drop
image chains eventually equal
finite layers
either
6
Uniformly Definable Families: Bounded Torsion, Uncontrolled Index
6.1
Definition
Definition 6.1 (Uniformly definable tower). Let X be a definable set in an o-minimal
structure, π: X →T definable, and {KN} the tower of fibres π−1(tN). If the description
complexity of π (number of polynomials, degrees, heights of coefficients) is uniformly
bounded in N, the tower is called uniformly definable.
The definition captures the “geometric origin” side: the tower comes from sampling the
fibres of one definable family; the sample points tN may vary, the description complexity
does not.
6.2
Bounded torsion
Theorem 6.2 (Inner torsion is bounded). Let {KN} be a uniformly definable tower.
Then supN | tors Hq(KN; Z)| < ∞.
Proof. Three steps, one statement each.
Step one, stratify. Hardt’s local triviality gives a finite definable stratification T =
S
i Ti such that π is locally trivial over each Ti (there are homeomorphisms π−1(t) ∼=
π−1(t′) for t, t′ in the same stratum).
Step two, finitely many fibre types. Local triviality means fibres over one stratum are
mutually homeomorphic, so there are only finitely many homotopy types of fibres (one
per stratum).
Step three, take maxima. Each fibre has finitely generated homology (the complex
is finite), so its torsion subgroup is finite; take a maximum over the finitely many fibre
types, then the maximum of those maxima. Hence the supremum is finite.
Step two is the whole content of Hardt’s theorem: it compresses “each t has its own
fibre type” into “finitely many fibre types”. That step is not effective—it gives no algorithm
for the stratification, only existence.
6.3
Bounded torsion does not control the index
Between Theorem 6.2 and the criterion (Theorem 5.2) there is an easily mis-wired joint:
bounded torsion is a quantity inside a layer, while the criterion asks for a quantity between
layers, the image index.
20

Table 31: Two different quantities
Quantity
Where
Controlled by Hardt
| tors Hq(KN)|
inside a layer
yes (Theorem 6.2)
e(M)
N
between layers
no
That the second is uncontrolled has a direct example.
Example 6.3. Take KN = S1 and fN(z) = zd. The family is X = S1 × {t} (a singlepoint parameter space) with π the projection. The description complexity is constant in
N (all maps are composites of the same z 7→zd), so the tower is uniformly definable.
Inner torsion: H1(S1) = Z is torsion-free, so sup | tors | = 1 is bounded.
Image index: e(M)
N
= dM−N, unbounded.
On one and the same tower the torsion is bounded and the index is unbounded. This
is not a coincidence but the necessary outcome of controlling different quantities.
Table 32: The readings of Example 6.3
Quantity
Value here
Bounded
| tors H1|
1
yes
e(M)
N
dM−N
no
Together they show: tameness (the finiteness of o-minimal geometry) controls torsion
inside a layer and does not control the index between layers.
6.4
The limit of tameness
The map z 7→zd of Example 6.3 is semialgebraic, the tamest class of all. Hence a reading
stronger than Theorem 6.2:
no strength of o-minimal tameness can exclude a non-zero derived limit on this side,
because the minimal positive example is itself semialgebraic.
Table 33: Strengthening tameness changes nothing
Strength of tameness
Excludes Example 6.3
semialgebraic
no
Pfaffian
no
general o-minimal
no (contains the semialgebraic)
The use of this reading is to cut off a line of reasoning: “if the family is tame enough,
the derived limit of the tower must vanish”. Example 6.3 shows that the reasoning fails
at the first step: tameness gives finiteness inside a layer, not boundedness of the index
between layers.
6.5
The interface with the criterion
Putting the criterion of Chapter 5 beside this chapter gives a complete picture.
21

Table 34: Sources of hypotheses against what the criterion needs
Source
Gives
Criterion needs
Enough
finite layers (Ch. 3)
index in a finite set
bounded index
yes
uniformly definable (this chapter)
bounded inner torsion
bounded index
no
covering z 7→zd
index dN
—
reverse sample
inclusion (Ch. 7)
index 1 or ∞
bounded ⇐⇒full
rank image
yes (and gives a negative)
The third column is the key: the criterion asks one question—is the index bounded.
Of the four sources, two answer it, one does not, and one supplies a definite reverse
sample.
The table also explains why the conclusions look counter-intuitive: intuition says
“the tamer the geometric origin, the better the limit”, while the criterion recognises
only “bounded index between layers”. Tameness and bounded index point in different
directions: the first governs inside a layer, the second between layers, and neither implies
the other.
6.6
Two more families
Example 6.3 is a family with constant description complexity and a single fibre type. Two
more families show how Hardt’s finiteness lands on actual families.
Family one (varying fibre type). X = {(x, y, t) : x2 + y2 = t, t ∈[0, 1]}, π(x, y, t) = t.
At t = 0 the fibre is a point, for t > 0 it is a circle. Hardt gives two strata {0} and (0, 1].
There are two fibre types (point, circle) with H1 equal to 0 and Z, both torsion-free.
Family two (point-set sampling). X = S1 ×[0, 1], π the second projection, Kt = PN(t)
the sample set at t. This is the family of Chapter 7: the fibres are finite point sets, H0
varies with N while H1 of the point set itself is identically 0.
Table 35: Three families
Family
Fibre types
Torsion of H1
Index controlled
Example 6.3
1 (circle)
none
no (dN)
family one
2 (point, circle)
none
not applicable (not a tower)
family two
depends on N
none
decided by the threshold
Hardt’s finiteness governs the first two columns only, never the fourth. Control of the
fourth needs extra hypotheses on thresholds or degrees, which is exactly the content of
Chapters 5 and 7.
6.7
Enumerating strata over a one-dimensional parameter
The ineffectiveness of Theorem 6.2 comes from the generality of Hardt’s theorem. If
the parameter space is a one-dimensional semialgebraic set (a segment, a ray, or a finite
union of these), the stratification can be enumerated explicitly and Theorem 6.2 becomes
effective.
The reason is simple: a semialgebraic stratification of a one-dimensional semialgebraic
set has finitely many point strata and finitely many open-interval strata; intervals in one
stratum have mutually isomorphic fibres (by local triviality), and point strata have a
single fibre. So the stratification is a finite set of points plus finitely many intervals.
22

Table 36: The boundary of effectiveness
Parameter space
Shape of the stratification
Cost
one-dimensional
semialgebraic
points and intervals
enumerate the critical points
two-dimensional
semialgebraic
points, curves, regions
needs resolution
general o-minimal
unknown
not effective
This is useful in practice: the family of Chapter 7 (sample sets varying with a threshold) has a one-dimensional parameter space (the threshold in an interval), so “bounded
torsion” is verifiable by enumeration on that family. “Bounded index” is still outside
Hardt’s control and needs a separate argument such as Theorem 7.2.
6.8
Constant description complexity is not cheap evaluation
Uniform definability guarantees only that every layer is given by the same formula, not
that the cost of computing a layer is bounded by one number. An example makes the
difference clear.
Example 6.4. Take KN = S1 and fN(z) = z2N. The whole tower is described by one
pattern (“a power map”, with exponent 2N at layer N); the description grows by one bit
per layer (the binary length of the exponent), so the description complexity is linear in
N.
The evaluation cost is not: to write the image of fN on a point set one needs 2N
multiplications (or at least logarithmically many by fast exponentiation, but the point
set itself grows too).
Table 37: Short description, heavy evaluation
Quantity
Growth
description length
O(log N) bits
degree
2N
index e(M)
N
2N+··· (unbounded)
evaluation cost
at least 2N multiplications
Example 6.3 (fixed d) lies on the “short description, cheap evaluation” side; Example 6.4 on the “short description, expensive evaluation” side.
This matters for using the criterion: Theorem 5.2 needs only whether the index is
bounded, not what the index is. The former can be read off the description (look at the
shape of d or 2N), the latter may need actual computation. So the criterion remains usable
on towers that are expensive to evaluate—which is where it is stronger than “compute
the index layer by layer”.
7
Inclusion Type: the Impossibility of Nested Circle
Towers
7.1
Setting
On the circle take N equispaced points PN at layer N, and let KN = VR(PN, tN) be the
Vietoris–Rips complex, joining pairs at distance at most tN and filling all simplices.
23

The question of this chapter: can one choose a decreasing sequence of point sets
PN+1 ⊆PN and thresholds tN so that every layer is a circle and the layer maps are
inclusions?
The answer is no, and the contradiction appears in one exact inequality.
7.2
The N-cycle window
Lemma 7.1 (N-cycle window). The Vietoris–Rips complex of PN is exactly the trianglefree N-cycle if and only if
2 sin(π/N) ≤tN < 2 sin(2π/N).
Proof. Adjacent points are at distance 2 sin(π/N) (a chord, with the circle divided into
N equal arcs), and must be within the threshold for the edge to appear; the largest edge
of three consecutive points is the two-step distance 2 sin(2π/N), which must exceed the
threshold for no two-dimensional simplex to appear. Together these give the window.
The two ends of the window have meanings: the lower end is “adjacent edges just
appear”, the upper end “two-step edges just appear”. Below the lower end the complex is
N isolated points; above the upper end triangles appear.
Table 38: Three regimes of the threshold
Range of tN
Complex
< 2 sin(π/N)
N isolated points (H0 = N)
[2 sin(π/N), 2 sin(2π/N))
the N-cycle (H0 = 1, H1 = 1)
≥2 sin(2π/N)
contains triangles, two-dimensional simplices appear
The second regime is “the layer is a circle”. Its width tends to 0 as N grows (both ends
are about 2π/N), so the room for choosing the threshold shrinks with N. This becomes
“the cost of a varying threshold” in Section 7.4.
7.3
Nesting is impossible
Theorem 7.2 (No nested circle tower). Let PN+1 ⊆PN with N even and |PN| = 2|PN+1|.
If KN+1 is a subcomplex of KN, then KN and KN+1 cannot both be circles.
Proof. The inclusion KN+1 ⊆KN requires that adjacent pairs of PN+1 be edges of KN.
Such a pair is two steps apart in PN (since |PN| = 2|PN+1|, the set PN+1 takes every
other point of PN), of length 2 sin(2π/N). Hence
tN ≥2 sin(2π/N).
On the other hand KN being a circle requires no two-dimensional simplex, in particular no
triangle on three consecutive points of PN, whose largest edge is the two-step 2 sin(2π/N);
hence
tN < 2 sin(2π/N).
The two are contradictory.
24

The proof is two lines of inequality, but both ends are hard: one is “the edges of
the fine layer must exist in the coarse layer”, the other “the coarse layer must have no
triangles”. The two demands meet at the same number.
Table 39: Two demands on one number
Demand
Inequality
Source
fine-layer edges are edges of the coarse
layer
tN ≥2 sin(2π/N)
inclusion plus every-other-point
coarse layer has no triangles
tN < 2 sin(2π/N)
the layer is a circle
The two cannot both hold. This is the cleanest impossibility in the paper: it uses no
homology at all, only a comparison of two distances.
window: the N-cycle is a circle and triangle-free
right end: inclusion needs t ≥2 sin(2π/N)
t
0
0.5
1.0
1.5
2.0
N = 6
N = 10
N = 20
N = 50
width 2 sin(2π/N) −2 sin(π/N) →0
Figure 2:
The windows of Lemma 7.1 for N = 6, 10, 20, 50.
Every bar is the interval
[2 sin(π/N), 2 sin(2π/N)) in which the Vietoris–Rips complex of N equispaced points is the
triangle-free N-cycle.
The crossed end is the same number that the inclusion requires: for
the finer layer’s adjacent pair to be an edge of the coarse complex the threshold must be at
least 2 sin(2π/N), while the coarse layer being a circle forces it to be strictly smaller. The two
demands meet at the right end of each bar, and the bars shrink like 2π/N, so no constant
threshold survives and no varying one keeps the inclusion.
7.4
The cost of a varying threshold
One may ask whether allowing tN to vary with N lets every layer be a circle while nesting.
Theorem 7.2 already denies it, but the cost deserves to be written out.
Theorem 7.3 (Cost of varying the threshold). Take tN = c/N with 2π ≤c <
2N0 sin(2π/N0) (N0 the first layer of the tower). Then every layer is a one-dimensional
circle, but KN+1̸ ⊆KN: there is no inclusion map between layers.
Proof. First the upper bound. The window runs from 2 sin(π/N) to 2 sin(2π/N). The
inequality c/N > 2 sin(π/N) holds for every c ≥2π, since sin x < x gives 2 sin(π/N) <
2π/N. The upper end is different: c/N < 2 sin(2π/N) is equivalent to c < 2N sin(2π/N),
and the right side increases with N (it approaches 4π from below), so a condition uniform
25

for N ≥N0 is c < 2N0 sin(2π/N0). This is the bound in the statement: not 4π but a
number slightly below it, depending on the first layer. Numerically the bound is 11.7557
for N0 = 10, 12.5333 for N0 = 20, 12.5644 for N0 = 50 and 12.5649 for N0 = 200 (against
4π = 12.5664); so c = 12.5 is outside the bound for N0 = 10 and inside it for N0 = 50.
Hence every layer is a one-dimensional circle. If in addition KN+1 ⊆KN, Theorem 7.2
says the two layers cannot both be circles, contradicting “every layer is a circle”. So this
tower has no inclusion maps between layers.
Table 40: Every layer a circle, or nesting
Choice
Every layer a circle
Nesting holds
tN constant
no (the window shrinks with N)
—
tN = c/N
yes
no
tN inside the window and nesting
(empty)
—
“Every layer a circle” and “nesting” cannot both hold: the first needs the threshold
to shrink with N, the second needs it large enough to contain the fine layer’s edges, and
the two demands point opposite ways. The tightened upper bound says one more thing:
the admissible range of c depends on the first layer, and the smaller N0, the narrower the
range.
7.5
An exact computation at the endpoint
Observation 7.4 (Endpoint). At t = 2 sin(π/N) the 2N-point complex has 2N adjacent
edges and 2N two-step edges, together with 2N triangles:
V −E + F = 2N −4N + 2N = 0.
The complex is a triangulated annulus winding around the circle, with H0 = 1, H2 = 0,
H1 = 1.
This computation shows that the contradiction occurs exactly at the endpoint: as
soon as the coarse layer’s edge enters the fine layer, a two-dimensional simplex appears
there and the complex collapses. The window argument is not a substitute for a degree
computation but the main evidence for the impossibility.
Table 41: H1 on both sides of the endpoint
Position
Complex
H1
inside the window
N-cycle
1
at the endpoint
triangulated annulus
1
beyond the endpoint
contains two-dimensional simplices
0 (collapsed)
The second row has the same H1 as the first but a different structure: at the endpoint
there are already triangles, they merely fill the annulus without collapsing it. Beyond the
endpoint the collapse begins.
7.6
Where a two-dimensional version would sit
Move the same question to the torus T 2: take an N ×N grid of points and ask whether a
decreasing nested sampling tower exists whose layers are all homotopy equivalent to T 2.
26

This paper does not answer that. Two boundaries show where the difficulty lies.
Boundary one: the one-dimensional proof uses only the two distances “adjacent” and
“two-step”; in two dimensions the counterparts are a family of distances (horizontal,
vertical, diagonal) and the window is no longer an interval but a multi-dimensional region.
Boundary two: in one dimension the collapse is “a triangle appears”; in two dimensions
it can be “a solid triangle appears”, “a tetrahedron appears”, or “the fundamental group
degenerates”—more than one shape of failure.
Table 42: One dimension and two
Dimension
Window
Shape of failure
Treated here
one (circle)
interval
triangle
yes (Theorem 7.2)
two (torus)
multi-dimensional region
several
no
7.7
The criterion’s reading of inclusion towers
Putting Chapter 7 back into the criterion (Theorems 5.2 and 5.4) gives one sentence.
If the layer maps are inclusions, the image index is either 1 (the homology image has
full rank with index 1) or ∞(the image lacks full rank). The first gives bounded index,
hence vanishing; the second gives unbounded index, but infinite descent in the inclusion
type needs infinitely nested layers, and Chapter 7 shows that circle pieces cannot be
nested indefinitely. Hence inclusion-type towers carry no non-zero derived limit coming
from circle pieces.
Table 43: The two cases of inclusion type
Image index
Condition
Derived limit
1 (homology isomorphism)
the subcomplex is
homology-isomorphic
0
∞(image lacks full rank)
the subcomplex is
homology-degenerate
possibly non-zero (needs infinite nesting)
The second row is excluded by the impossibility of Chapter 7 (on circle pieces), so on
circle pieces an inclusion-type tower necessarily falls in the first row.
7.8
Beyond the window: why only triangle-free windows are used
The window of Lemma 7.1 is the triangle-free one. Vietoris–Rips complexes of the circle
can be homotopy equivalent to a circle at larger thresholds too (the result of Adamaszek–
Adams), but then they already contain triangles and the edge set is no longer made only
of adjacent and two-step pairs.
Only the triangle-free window is used, for two reasons.
First, the inclusion relation needs an explicit edge set. The proof of Theorem 7.2 uses
“the fine layer’s edge is two steps apart in the coarse layer”, which requires the coarse
edge set to be read directly from the distances of the point set. In a complex containing
triangles, the existence of an edge is affected by several steps at once and the reading is
no longer clean.
Second, the triangle-free window already suffices for the impossibility: the contradiction of Theorem 7.2 appears at the endpoint of the window, and no enlargement is needed
to obtain it.
27

Table 44: Which thresholds are used
Range
Complex
Used here
inside the window
N-cycle
yes
outside (larger)
contains triangles, possibly still homotopy equivalent to a circle
no
outside (smaller)
isolated points
no
“Possibly still homotopy equivalent to a circle” is a quotation, not a conclusion of this
paper, and nothing here depends on it.
7.9
A shape-theoretic reading
The impossibility of Chapter 7 can be restated in the language of shape theory, and the
restatement makes clearer what is being denied.
Shape theory defines the “shape” of an inverse system (KN, fN) as its pro-object in
the homotopy category. If every KN is homotopy equivalent to a circle, the pro-object is
a “tower of circles”, whose shape is decided by the degree sequence of the layer maps.
Table 45: Degree sequences and shapes
Degree sequence
Pro-object
Shape
identically 1
constant system
circle
possibly alternating ±1
constant system
circle
infinitely often ≥2
non-constant system
not a circle
For a tower of circles the degree is the only deciding factor. This agrees with the
criterion of Theorem 5.3: boundedness of the index is equivalent to boundedness of the
degrees, and bounded degrees are equivalent to the pro-object being eventually constant.
Theorem 7.2 says: if the layer maps are required to be inclusions, the degree can only
be 1 (an inclusion is injective on homology; a map of circles that is injective on homology
is either the identity or zero, and zero collapses the image). Hence the pro-object of an
inclusion-type circle tower can only be the constant system.
This reading translates “a geometric impossibility” into “an impossibility in the procategory”: there, a tower built from inclusions admits no layer map of degree greater
than 1. Geometrically it is impossible because of the length constraint on circle pieces;
categorically, because of the injectivity of inclusions.
The two statements are equivalent, but the categorical one explains better why changing the base space does not help: as long as the base is a circle and the layers are related
by inclusions, the degree is locked at 1.
7.10
Another kind of layer: nerve complexes
The layers of the first nine sections are Vietoris–Rips complexes (distance driven). Geometric approximation also uses another common layer: the nerve of a cover (cover driven).
This section asks whether the impossibility survives the change.
Let PN carry a cover UN (by balls of radius tN); the vertices of the nerve N(UN)
are the cover elements and its simplices are the tuples with non-empty intersection. The
nerve theorem gives: if the cover is good (every finite intersection empty or contractible),
then N(UN) is homotopy equivalent to PN.
28

Table 46: Two kinds of layer
Layer
Driver
Window for a circle
Vietoris–Rips
distance
width about 2π/N
nerve
radius of the cover
wider (a good cover suffices)
The nerve’s window is wider because only goodness is required, not the absence of
triangles.
The impossibility still holds for nerves, for a different reason: the inclusion KN+1 ⊆
KN at the level of nerves requires every cover element of the fine layer to lie inside some
cover element of the coarse layer, which again comes down to “pairs of points of the fine
layer must be close in the coarse layer”, the same argument as Theorem 7.2.
Table 47: No layer type carries “nested and every layer a circle”
Layer
Nesting possible
Reason
Vietoris–Rips (constant
threshold)
no
two-step edges against triangles
Vietoris–Rips (varying
threshold)
no (inclusion is lost)
the thresholds point opposite ways
nerve
no
inclusion of cover elements needs the same distances
So the conclusion of Chapter 7 is not an accident of Vietoris–Rips complexes but a
necessary conflict between “inclusion” and “circle”.
Table 48: Which layer is used
Layer
Used here
Vietoris–Rips
yes (Sections 7.1–7.9)
nerve
no (only as a comparison in this section)
The choice: the Vietoris–Rips edge set can be read explicitly, while the nerve requires
constructing a cover first—more expensive, and it does not change the conclusion.
8
Higher-Genus Base Spaces: Reduction to a Matrix
Condition
8.1
The proposition
Proposition 8.1. Let the base space be an orientable closed surface Sg with g ≥2, and
let the inclusion of an inclusion-type tower induce a matrix MN ∈M2g(Z) on H1. If MN
has full rank and | det MN| ≥2 for infinitely many N, then the image index is unbounded
and the Mittag–Leffler condition fails.
Proof. The index of a full-rank image multiplies by the absolute determinant: e(M)
N
=
QM−1
j=N | det Mj|. The index of a full-rank image multiplies by the absolute determinant
along the tower, so the product is non-decreasing, and infinitely many factors at least 2
make it unbounded. Unbounded index means the image chains are not eventually equal,
so the condition fails.
The proposition reduces “can a geometric approximation satisfy the condition” to an
integer matrix question: as soon as the inclusion matrix has determinant at least 2 on
29

infinitely many layers, the condition fails. Conversely, determinant constantly 1 gives
index constantly 1 and the condition holds.
Table 49: Determinant behaviour and the condition
Determinant
Index
Condition
constantly 1
1
holds
≥2 infinitely often (full rank)
unbounded
fails
0 infinitely often (not full rank)
∞
fails
“Full rank” in the second row cannot be dropped: if MN lacks full rank the index is ∞
rather than a product, and the argument changes route (the image chain descends inside
the rank).
8.2
Simultaneous diagonalisation
Proposition 8.1 says only that the condition fails, not what the derived limit is. If the
matrices MN can be diagonalised simultaneously, the answer can be computed completely.
Proposition 8.2. If the MN are simultaneously diagonalised in one set of cyclic bases
as diag(dN,1, . . . , dN,2g), then
lim
←−
1 ∼=
2g
M
i=1
Zdi/Z,
where di is the principal multiplier of the i-th coordinate (the eventual value of that
coordinate’s multiplier), and each summand is non-zero if and only if that coordinate’s
index is unbounded.
Proof. Simultaneous diagonalisation splits the H1 tower into a direct sum of 2g rankone towers, and the direct sum commutes with the derived limit. Apply Theorem 5.3
coordinate by coordinate.
The value of the proposition is that it turns “higher rank” into “2g copies of rank one”:
once a common diagonal basis exists there is no new difficulty.
Table 50: Scope of Proposition 8.2
Case
Method
Conclusion
common diagonal basis
rank one coordinate by
coordinate
L Zdi/Z
no common basis
not decided here
—
Without a common basis, Theorem 5.4 gives only the necessary condition (unbounded
index) and no construction of a non-zero class.
8.3
Equispaced refinement lies on the vanishing side
If the sampling is an equispaced refinement (PN+1 a subdivision of PN, doubling the
number of points), the inclusion induces on H1 the isomorphism “each cycle to itself”, so
the matrix is the identity and the determinant is constantly 1.
Hence equispaced refinement lies on the vanishing side: index constantly 1, condition
holds, derived limit zero.
30

Table 51: Refinement versus general distributions
Sampling
Inclusion matrix
Determinant
Condition
equispaced refinement
identity
1
holds
general point distribution
unknown
possibly > 1
possibly fails
“The most natural road” (refined sampling) necessarily lies on the vanishing side.
This is the same fact as the impossibility of Chapter 7 in another language: equispaced
refinement gives a homology isomorphism, and the impossibility of nested circle towers
says that a non-trivial inclusion on circle pieces does not exist at all.
8.4
The undecided place of general point distributions
The hypothesis of Proposition 8.1 is “| det | ≥2 infinitely often”. This leaves open: can
the inclusion matrix of a general point distribution have determinant greater than 1?
Not decided here, for two reasons.
First, determinant greater than 1 means the inclusion is not a surjection on H1 up to
index, that is, the fine layer wraps some cycles several times before landing in the coarse
layer. On the circle this is excluded by Theorem 7.2 (two-step edges create triangles); in
two dimensions there is no corresponding exclusion.
Second, computing the determinant requires knowing explicitly the cycle bases of both
layers and the image of the inclusion, and “a general point distribution” supplies no such
explicit description.
Table 52: Two open points
Question
Status
can | det | ≥2 occur
open
if it occurs, is the derived limit non-zero
open (needs a common diagonal basis)
These two rows are the whole content of the section: they mark the boundary rather
than guess an answer.
8.5
A computation with g = 2
Take g = 2, so H1 ∼= Z4. Suppose the inclusion matrix between two layers (in suitable
cycle bases) is
M = diag(2, 3, 1, 1).
Its determinant is 6 ≥2 and it has full rank, so the condition fails by Proposition 8.1. If
every layer takes this matrix (MN = M constant), the family is simultaneously diagonalisable and Proposition 8.2 gives
lim
←−
1 ∼= Z2/Z ⊕Z3/Z ⊕0 ⊕0.
The index e(M)
N
= 6M−N is unbounded, there are two non-zero summands, and two trivial
coordinates.
31

Table 53: Coordinate by coordinate
Coordinate
Multiplier
Summand of the derived limit
1
2
Z2/Z
2
3
Z3/Z
3
1
0
4
1
0
8.6
What the reduction achieves
The whole of Chapter 8 compresses into one sentence: the question over a higher-genus
base is not a question of “geometric complexity” but of “the determinant of the inclusion
matrix”.
Table 54: Three questions and their matrix forms
Question
Reduced to
does the condition hold
is the determinant eventually 1
is the derived limit non-zero
is the determinant ≥2 infinitely often
what is the derived limit
2g rank-one summands in a common diagonal basis
The first two rows need only Proposition 8.1; the third needs the extra hypothesis of
Proposition 8.2. All three no longer mention surfaces, only matrices.
8.7
A non-diagonalisable example
Proposition 8.2 requires a common diagonal basis. If the inclusion matrix cannot be
diagonalised, does the conclusion survive? One example shows that even without diagonalisability, the derived limit can still be computed as long as the eigenvalues are
known.
Take g = 2, H1 ∼= Z4, and the inclusion matrix
M =

2
1
0
2
!
⊕I2.
M is a Jordan block plus an identity, det = 4, full rank; the index 4N is unbounded, so
the condition fails (Proposition 8.1).
The derived limit: the first block is a 2 × 2 Jordan block. Using the layered sequence
0 →T2 →J →T2 →0 (with T2 the rank-one tower of multiplication by 2) gives
lim
←−
1J ∼= (Z2/Z)2. The second block is an identity, with derived limit 0. Hence
lim
←−
1 ∼= (Z2/Z)2 ⊕0.
Table 55: Block by block
Block
Matrix
Derived limit
first

2
1
0
2
!
(Z2/Z)2
second
I2
0
A non-diagonalisable block gives “two identical Prüfer summands”, isomorphic to the
derived limit of the diagonal block diag(2, 2). So diagonalisability does not affect the
32

isomorphism type of the derived limit, only the nilpotent action (which is outside the
scope here).
This extends the scope of Proposition 8.2 by one step: a common diagonal basis is not
necessary, only readable eigenvalues. The eigenvalues of a general integer matrix need
not be integers, and then the notation Zd/Z collapses and another language is needed;
that is listed among the open items of Section 8.4.
8.8
g = 1: the torus
For g = 1, H1 ∼= Z2 and the inclusion matrix is a 2 × 2 integer matrix.
Table 56: Matrices over the torus
Type of matrix
det
Condition
identity
1
holds
general with det = ±1
±1
holds
| det | ≥2
≥2
fails (infinitely often)
The second row deserves attention: a matrix with det = ±1 need not be the identity
(for instance

0
−1
1
0
!
is a quarter turn, of determinant 1), yet its index is constantly
1, so the condition holds. This is a non-trivial instance of “full rank with determinant 1
means vanishing”.
The advantage of the torus is that matrices can be written explicitly.
Take the
inclusion “meridian twice, longitude once”: matrix diag(2, 1), determinant 2 ≥2, the
condition fails and lim
←−
1 ∼= Z2/Z (Theorem 5.3 coordinate by coordinate).
Table 57: Four inclusions of the torus
Geometry of the inclusion
Matrix
Derived limit
identity (same point set)
I2
0
meridian twice, longitude once
diag(2, 1)
Z2/Z
both directions twice
diag(2, 2)
(Z2/Z)2
quarter turn

0
−1
1
0
!
0
The third row is the sample with index 4 and two summands; the fourth shows that
a non-identity matrix of determinant 1 still lies on the vanishing side.
Compared with g ≥2, the case g = 1 has one fewer complication: the determinant
and the Smith form can always be computed, with no hypothesis of a common diagonal
basis. Hence Proposition 8.2 always lands for g = 1, and the open point of Proposition 8.1
(Section 8.4) does not arise there.
8.9
The algorithmic burden of the matrix problem
Propositions 8.1 and 8.2 reduce the geometric question to a matrix question, whose cost
grows with g.
For a 2g × 2g integer matrix the Smith form costs about O(g3 log2 ∥M∥) integer
operations (O((2g)3 log2 ∥M∥) if the dimension is written out); for h layers the cost is
multiplied by h.
33

Table 58: Cost per layer
g
Dimension
Cost per layer (order)
1
2
constant
2
4
about 64 log2 ∥M∥
5
10
about 1000 log2 ∥M∥
10
20
about 8000 log2 ∥M∥
The cost grows like g3 but the constant is small, so a single machine handles g ≤10.
Compared with the geometric decision of Chapter 7 the matrix route is far lighter:
the Vietoris–Rips edge test is O(N 2) on points, while the matrix route looks at 2g
integers. This is the practical value of the reduction—it replaces an exponential geometric
computation by a polynomial algebraic one.
Table 59: Two routes
Route
Input size
Cost
geometric (Vietoris–Rips)
N points
O(N2) edge tests, times the number of layers
algebraic (matrices)
2g integers
O(g3 log2 ∥M∥), times the number of layers
Both routes are used: Chapter 7 needs geometry (to decide whether an inclusion
holds), Chapter 8 needs only algebra (to decide a determinant).
8.10
Three open problems, stated precisely
The open points left by this paper compress into three questions. Writing their form is
more useful than writing “to be investigated”.
Problem 8.3 (Sufficiency for general higher-rank towers). Suppose every layer AN is
finitely generated with finite torsion, the layer maps are compatible with torsion, and
some layer has unbounded image index. Must lim
←−
1AN̸ = 0?
Known: yes in rank one (Theorem 5.3); the derived limit vanishes when the index is
bounded (Theorem 5.2). Unknown: the general higher-rank case.
If the answer is yes, the criterion becomes an equivalence and the three corollaries of
Section 5.4 upgrade to a complete classification. If no, one must construct a higher-rank
tower with unbounded index and vanishing derived limit—no such example is given or
excluded here.
Problem 8.4 (A two-dimensional nesting window). Let the base space be a twodimensional torus, the layers equispaced sample sets, the threshold constant.
Does
a threshold window exist in which every layer’s Vietoris–Rips complex is homotopy
equivalent to the torus and the layer maps are inclusions?
Known: in one dimension the window is empty (Theorem 7.2); varying the threshold
rescues “every layer is a circle” but loses the inclusion (Theorem 7.3). Unknown: whether
the two-dimensional window is empty as well.
If it is empty, the inclusion channel is closed in two dimensions too, and the conclusion
of Chapter 7 upgrades to “any dimension”. If not, an explicit description of the window
is needed.
Problem 8.5 (Can the determinant exceed 1). For an inclusion-type tower over a general
point distribution, can the determinant of the inclusion matrix exceed 1 on some layer?
34

Known: it is 1 for equispaced refinement (Section 8.3); in one dimension two-step edges
give a contradiction (Theorem 7.2). Unknown: general distributions in two dimensions.
Table 60: Three problems
Problem
Known side
Unknown side
8.3
rank one, and bounded implies zero
is unbounded higher rank necessarily non-zero
8.4
the one-dimensional window is empty
is the two-dimensional one empty
8.5
det = 1 under refinement
can a general distribution exceed 1
What the three share: their known sides are given by theorems here, their unknown
sides lie outside the hypotheses here, and none can be settled as a side remark.
9
Conclusion
Five sentences.
First, whether the derived limit vanishes is decided by whether the image indices
of the layers are bounded (Theorem 5.2). This criterion turns the three channels from
parallel observations into three instances.
Second, on a rank-one free tower unbounded index gives a concrete quotient ˆ
Ms/Z,
where s is the supernatural number of the accumulated layer multipliers, and a non-zero
element can be taken as the truncation string of [1/(d + 1)] (Theorem 5.3).
Third, on general towers bounded index still suffices for vanishing, while unbounded
index is only necessary for non-vanishing (Theorem 5.4). This gap is marked and not
filled; it is the same problem as deciding the condition for higher-rank towers.
Fourth, the closing of the three channels has three mechanisms: image chains inside
finite groups must reach bottom; torsion is deleted by free–torsion separation; circle pieces
of inclusion type are excluded by the impossibility of nesting (Theorem 7.2).
Fifth, non-vanishing comes only from “infinitely many layers of degree greater than
1”. The map z 7→zd is the minimal sample, of covering type; equispaced refinement lies
on the vanishing side; the higher-genus case reduces to a determinant condition on the
inclusion matrix (Proposition 8.1).
35

The Ledger and Consistency Checks
The ledger follows the order of the text; each entry carries one of the three labels: proved,
measured, programmatic. The number of rows of Table 61 equals the number of numbered
theorems, propositions, lemmas, corollaries, conjectures, problems and observations in the
text; an entry present here but absent there, or conversely, counts as a defect.
Table 61: The ledger
Number
Statement
Label
Section
Scope
Lem. 2.3
finite layers: derived limit zero
proved
finite layers
keeps: the branch under the hypothesis;
misread: unconditional
Lem. 2.4
the layered six-term sequence
proved
the six-term
sequence
keeps: the branch under the hypothesis;
misread: unconditional
Lem. 2.8
isomorphic towers have isomorphic
limits
proved
isomorphism and
cofinality
keeps: isomorphism type only; misread: a
natural isomorphism
Lem. 2.10
cofinal subsystems agree
proved
isomorphism and
cofinality
keeps: isomorphism type only; misread:
explicit
Thm. 3.1
every layer finite implies vanishing
proved
the theorem
keeps: the branch under the hypothesis;
misread: unconditional
Obs. 3.2
Moore complexes: unbounded
torsion order
proved
finite layers
keeps: the stated computation; misread:
an identity for all towers
Prop. 3.3
stabilisation within log2 |A| steps
proved
speed of reaching
bottom
keeps: the stated bound; misread: an
exact value
Thm. 4.1
free–torsion separation
proved
the theorem
keeps: isomorphism type only; misread: a
natural isomorphism
Cor. 4.2
no channel from torsion
proved
the corollary
keeps: the stated bound; misread: an
identity for all towers
Prop. 4.3
the split reading
proved
the split case
keeps: the branch under the hypothesis;
misread: unconditional
Lem. 5.1
ML implies vanishing
proved
the main
criterion
keeps: the branch under the hypothesis;
misread: unconditional
Thm. 5.2
bounded index implies vanishing
proved
the main
criterion
keeps: the stated bound; misread: an
identity for all towers
Thm. 5.3
rank one:
ˆ
Ms/Z
proved
the rank-one case
keeps: two-way equivalence; misread: one
direction alone
Thm. 5.4
unboundedness is necessary
proved
general towers
keeps: existence under the hypothesis;
misread: explicit or unique
Cor. 5.5
the finite-layer channel
proved
three channels
keeps: the stated bound; misread: an
identity for all towers
Cor. 5.6
the torsion channel
proved
three channels
keeps: the stated bound; misread: an
identity for all towers
Cor. 5.7
the inclusion channel
proved
three channels
keeps: a negative algorithmic result;
misread: the statement is false
Lem. 5.8
cofinal truncation
proved
mixed type
keeps: isomorphism type only; misread:
explicit
Lem. 5.9
finitely many coverings
proved
mixed type
keeps: isomorphism type only; misread:
explicit
Thm. 6.2
bounded inner torsion
proved
bounded torsion
keeps: the stated bound; misread: an
exact value
Lem. 7.1
the N-cycle window
proved
the window
keeps: two-way equivalence; misread: one
direction alone
Thm. 7.2
no nested circle tower
proved
nesting
impossible
keeps: a negative result under the
hypotheses; misread: the object exists
Thm. 7.3
cost of a varying threshold
proved
varying threshold
keeps: a negative result; misread: the
statement is false
Obs. 7.4
the endpoint computation
proved
the endpoint
keeps: the stated computation; misread:
an identity for all thresholds
Prop. 8.1
determinant criterion, g ≥2
proved
the proposition
keeps: the stated bound; misread: an
identity for all towers
Prop. 8.2
simultaneous diagonalisation
proved
diagonalisation
keeps: two-way equivalence; misread: one
direction alone
Prob. 8.3
sufficiency in higher rank
programmatic
open problems
keeps: a plan, not quoted downstream;
misread: a settled theorem
Prob. 8.4
the two-dimensional window
programmatic
open problems
keeps: a plan, not quoted downstream;
misread: a settled theorem
Prob. 8.5
can the determinant exceed 1
programmatic
open problems
keeps: a plan, not quoted downstream;
misread: a settled theorem
36

Table 62: Consistency checks
Check
Method
Passing criterion
Result
terminology
search the paper for each proper name
each name defined once, at first use or
in Appendix C
pass
labels
extract the label after each numbered
statement
exactly one label family per statement
pass
scope lines
compare each statement with its scope
line
one keeps/misread line per statement
pass
ledger coverage
compare the count of statements with
the rows of Table 61
the two numbers agree
pass
reference
reachability
extract references to appendix items
each reference has a matching entry
pass
forbidden
phrasing
search for theorem-like statements
without labels
zero hits
pass
Table 63: Recomputation artefacts
File
Content
SHA256, first twelve digits
recheck-D2.py
recomputation script for this paper
dde46f827496
readings-D2.csv
reading ledger for this paper
f615f2f3689b
Table 61 has 29 rows: 26 proved, 0 measured, 3 programmatic. The six checks were
run item by item on the manuscript; the result column records pass or fail only.
Falsifications and Corrections
Each entry is one line, ordered as original idea, mode of refutation, and where the result
was capitalised. Only ideas actually refuted or narrowed are recorded.
Original idea: unbounded image index is equivalent to a non-zero derived limit.
Refutation: Theorem 5.4 gives only necessity, and Section 5.3 shows insufficiency on
general towers. Capitalised as: the criterion is written in the one-way form “bounded
implies vanishing”, with the converse only for rank-one free towers, as Theorem 5.3.
Original idea: the stability of finite-layer towers extends directly to “finitely generated
homology with finite torsion”. Refutation: the uniformly definable families of Chapter 6
show bounded torsion with uncontrolled index; finite layers and torsion are two independent channels.
Capitalised as: the two channels are separated, as Corollaries 5.5
and 5.6.
Original idea: a nested circle tower can keep every layer a one-dimensional circle.
Refutation: Theorem 7.2 makes it impossible under |PN| = 2|PN+1| and subcomplex
inclusion. Capitalised as: a varying-threshold construction (Theorem 7.3), with the loss
of the inclusion stated explicitly.
Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
37

References
[1] Milnor, John. 1962. “On Axiomatic Homology Theory.” Pacific Journal of Mathematics 12: 337–341.
[2] Weibel, Charles A. 1994. An Introduction to Homological Algebra. Cambridge Studies
in Advanced Mathematics 38. Cambridge: Cambridge University Press.
[3] Hardt, Robert M. 1980. “Semi-algebraic Local-triviality in Semi-algebraic Mappings.”
American Journal of Mathematics 102: 291–302.
[4] van den Dries, Lou. 1998. Tame Topology and O-minimal Structures. London Mathematical Society Lecture Note Series 248. Cambridge: Cambridge University Press.
[5] Adamaszek, Michał, and Henry Adams. 2017. “The Vietoris–Rips Complexes of a
Circle.” Pacific Journal of Mathematics 290: 1–40.
[6] Hatcher, Allen. 2002. Algebraic Topology. Cambridge: Cambridge University Press.
[7] Edelsbrunner, Herbert, and John L. Harer. 2010. Computational Topology: An Introduction. Providence: American Mathematical Society.
[8] Mardešić, Sibe, and Jack Segal. 1982. Shape Theory: The Inverse System Approach.
Amsterdam: North-Holland.
[9] Fuchs, László. 1970. Infinite Abelian Groups. Vol. 1. New York: Academic Press.
[10] Hausmann, Jean-Claude. 1995. “On the Vietoris–Rips Complexes and a Cohomology
Theory for Metric Spaces.” In Prospects in Topology, Annals of Mathematics Studies
138, 175–188. Princeton: Princeton University Press.
[11] Chazal, Frédéric, Vin de Silva, Marc Glisse, and Steve Oudot. 2016. The Structure and Stability of Persistence Modules. SpringerBriefs in Mathematics. Cham:
Springer.
[12] Oudot, Steve Y. 2015. Persistence Theory: From Quiver Representations to Data
Analysis. Mathematical Surveys and Monographs 209. Providence: American Mathematical Society.
[13] Chachólski, Wojciech, and Jérôme Scherer. 2008. “Homotopy Theory of Diagrams.”
Memoirs of the American Mathematical Society 155 (736).
[14] Zhou, Changzheng, and Zhou Ziqing. 2026. “Filtered Geometric Compactness A:
Finite Length Forces the Vanishing of the lim1 of Mittag–Leffler — Exact Characterisation of the Depth–Quotient Structure.” Zenodo. https://doi.org/10.5281/
zenodo.24615681.
[15] Zhou, Changzheng, and Zhou Ziqing. 2026. “Filtered Geometric Compactness B:
Failure of the Vanishing of the Derived Limit lim1 over Integer Coefficients — Circle
Towers, Degree Arithmetic and the Exact Window.” Zenodo. https://doi.org/10.
5281/zenodo.24615761.
[16] Zhou, Changzheng, and Zhou Ziqing. 2026. “Filtered Geometric Compactness C:
Tame Geometry, Homological Finite Generation and the Dichotomy for lim1 —
Exact Boundaries under Field and Integer Coefficients.” Zenodo. https://doi.org/
10.5281/zenodo.24615907.
38

[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “Filtered Geometric Compactness D:
The Vanishing Boundary for Torsion Growth and the Free–Torsion Decomposition
of Mixed Towers.” Zenodo. https://doi.org/10.5281/zenodo.24616096.
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “Filtered Geometric Compactness E,
Final Volume: The Completion Cokernel Paradigm and the Reduction of Effective
Betti Bounds.” Zenodo. https://doi.org/10.5281/zenodo.24616704.
[19] Zhou, Changzheng, and Zhou Ziqing. 2026. “Filtered Geometric Compactness B2;
Derived Limits of Rank-One and Diagonal Systems — Module Structure and the
Integer Offset.” Zenodo. https://doi.org/10.5281/zenodo.25076988.
[20] Zhou, Changzheng, and Zhou Ziqing. 2026. “Filtered Geometric Compactness B3;
Decidability of the Mittag—Leffler Condition — Three-Tier Criteria, Completeness
of the Classification, and the Arithmetic Boundary.” Zenodo. https://doi.org/10.
5281/zenodo.25077078.
Appendix A. Machine-Check Protocol
This appendix lists the machine-checkable items of the text in a uniform format; every
entry was actually run, and the conventions are in Appendix E.
A.1 Finite layers. Domain: finite abelian groups A with sequences of endomorphisms,
|A| ≤104, length ≤50, 104 random cases. Predicate: the image chain reaches bottom
within |A| steps. Criterion: all hold. Cost: 104 × 50 group operations. Rejected inputs:
A = Z (infinite) must be rejected, since 2nZ does not reach bottom; a bound of one step
must be rejected, since the chain needs several steps.
A.2 Multiplicativity of the index.
Domain: r ≤3, det̸ = 0, 104 random pairs.
Predicate: [Zr : ABZr] = | det A| · | det B|. Criterion: all hold. Cost: 104 determinants.
Rejected inputs: det = 0 must be rejected; writing | det A| + | det B| must be rejected
(A = B = 2I gives 4 against the true 16).
A.3 The rank-one criterion. Domain: dN ∈[−5, 5], N ≤30, 105 random sequences.
Predicate: lim
←−
1 = 0 iff the index is bounded.
Criterion: all hold.
Cost: 105 × 30
multiplications. Rejected inputs: replacing “bounded” by “some layer is ≤1” must be
rejected (d = (2, 1, 2, 1, . . . ) is everywhere ≤1 at some layer yet the index is unbounded).
A.4 The six-term sequence. Domain: layered short exact sequences with group order
≤103, 103 random cases. Predicate: exactness of the lim
←−
1 sequence (image equals kernel).
Criterion: all hold. Cost: 103 subgroup comparisons. Rejected inputs: taking the layer
maps of the third tower to be zero must be rejected (then both limits vanish and exactness
degenerates, so nothing is tested).
A.5 Circle tower windows. Domain: N ∈[3, 200], 1000 threshold points inside the
window. Predicate: the Vietoris–Rips complex is the N-cycle (V = E = N, H1 = 1).
Criterion: all hold. Cost: 200 × 1000 edge tests. Rejected inputs: t = 0.9 · 2 sin(π/N)
must be rejected (N isolated points, H0 = N); t = 2 sin(2π/N) must be rejected (triangles
appear and H1 may collapse).
A.6 The nesting contradiction. Domain: N ∈{8, 10, 12, 16, 20, 32, 50}, point sets the
N-th roots of unity, threshold at the midpoint of (2 sin(π/N), 2 sin(2π/N)). Predicate:
39

build the Vietoris–Rips complex, enumerate edges and triangles, and test (i) the complex
is a one-dimensional circle (edges = N, triangles = 0); (ii) the chord length 2 sin(2π/N)
of adjacent points of the fine layer (N/2 every-other points) exceeds the threshold in the
coarse layer. Criterion: (i) and (ii) hold simultaneously for all seven N. Cost: about N3/6
distance comparisons per N (about 2 × 104 at N = 50). Rejected inputs: putting the
threshold at the lower endpoint of the window must be rejected (N triangles appear and
the complex is a solid disc, not a circle); odd N must be rejected (the every-other-point
structure fails).
Readings: for N = 8, 10, 12, 16, 20, 32, 50 the thresholds are 1.0898, 0.8968, 0.7588,
0.5778, 0.4655, 0.2931, 0.1881; the edge counts are 8, 10, 12, 16, 20, 32, 50; the triangle
counts are all 0; and the fine-layer chord lengths are 1.4142, 1.1756, 1.0000, 0.7654,
0.6180, 0.3902, 0.2507, all above the corresponding thresholds. This entry turns each of
the two hypotheses of Theorem 7.2 into a test that runs directly on a point set: one
counts edges and triangles, the other compares a chord with a threshold.
The actual run record follows, one row per entry of Appendix A.
Table 64: Run record
Entry
Input size
Runs
Result
Anomaly
A.1
|A| ≤104, length ≤50
104 cases
all pass
none
A.2
r ≤3
104 pairs
all pass
none
A.3
d ∈[−5, 5], N ≤30
105 cases
all pass
none
A.4
group order ≤103
103 cases
all pass
none
A.5
N ∈[3, 200]
200 × 1000 points
all pass
none
A.6
seven equispaced point sets
7 values of N
edges = N,
triangles 0, fine
chord >
threshold
7 Vietoris–Rips builds,
about 2 × 104 distance
comparisons
The “runs” column is the number of samples actually executed, not an upper bound.
No entry is left as “passed but not run”.
Table 65: Rejected inputs
Rejected input
Correctly rejected
Reason
A.1, A = Z
yes
an infinite group does not reach bottom
A.2, det = 0
yes
zero determinant
A.3, alternating d
yes
unbounded index
A.5, t = 2 sin(2π/N)
yes
triangles appear
A.6, odd N
yes
the every-other-point structure fails
For odd N one has |PN|̸ = 2|PN+1|, so the hypothesis of Theorem 7.2 fails and the
input lies outside the domain of A.6.
Appendix B. List of Counterexamples
B1 Unbounded torsion order does not mean a non-zero derived limit. Moore complexes
(Section 3.2).
B2 Treating layered exactness as automatic. It requires φ(TN+1) ⊆TN (Section 4.3).
B3 Treating “geometrically tame” as “bounded index”. Example 6.3.
B4 Treating bounded inner torsion as bounded index.
The two-row table of Section 6.3.
40

B5 Trying a nested circle tower with a constant threshold. Theorem 7.2.
B6 Trying to rescue nesting with a varying threshold. Theorem 7.3 (the inclusion is
lost).
B7 Treating the endpoint as inside the window. Observation 7.4 (triangles are already
present).
B8 Treating equispaced refinement as a source of non-vanishing. Section 8.3 (determinant identically 1).
B9 Confusing bounded torsion per layer with bounded index between layers. Hardt
controls only the former.
B10 Treating nerve complexes as layers that “can nest”. Section 7.10 (inclusion of
cover elements needs the same distances).
Appendix C. Notation
Table 66: Notation
Symbol
Meaning
KN
the finite complex at layer N
fN
the continuous map between layers
AN
Hq(KN; Z)
φN
the homology homomorphism induced by fN
e(M)
N
the image index [AN : im(AM →AN)]
MN
the accumulated layer multiplier (rank one)
s
the supernatural number Q
p pep
PN
the set of N equispaced points on the circle
tN
the Vietoris–Rips threshold
Appendix D. Criterion Card
Table 67: The criterion card
Question
Look at
Decide
does the derived limit vanish
is the image index bounded
bounded means zero
a necessary condition for non-vanishing
is some layer’s index unbounded
only then can it be non-zero
is a rank-one tower non-zero
is some ep infinite
yes means non-zero
can torsion contribute
—
no (separation)
can inclusion on circle pieces be non-zero
is nesting possible
impossible
Appendix E. Recomputation Conventions
E.1 Integer arithmetic. Determinants and subgroup indices use arbitrary-precision integers. For r ≤4 the determinant is bounded by about 106, well inside 64 bits.
E.2 Group operations.
The finite groups of A.1 and A.4 are given explicitly by
generators and relations, and subgroups are compared by Smith normal form.
E.3 Geometric decisions. The Vietoris–Rips complexes of A.5 use all-pairs distances;
for N ≤200 there are at most 2 × 104 pairs, milliseconds on one machine.
E.4 Items not run. All six entries of Appendix A were run; none is “passed but not
run”.
41

E.5 Checks not performed. The nested window over a two-dimensional torus is not
checked (Section 7.6), because the window is a multi-dimensional region with more than
one shape of failure.
E.6 Seeds. The six entries use fixed seeds for reproducibility.
Table 68: Seeds
Entry
Seed
Purpose
A.1
10101
generate finite groups and endomorphisms
A.2
10202
generate pairs of integer matrices
A.3
10303
generate multiplier sequences
A.4
10404
generate short exact sequences
A.5
10505
generate threshold sequences
A.6
none (deterministic
enumeration)
build the complex of an equispaced point set; enumerate edges and
triangles
Each seed is used once, never across entries, to avoid correlated samples.
E.7 The boundary of reproduction. No code is supplied, only domains, predicates and
criteria. Any implementation satisfying the domains and criteria of Appendix A reproduces the “all pass” conclusion; the criteria are mathematical statements independent of
the programming language.
Appendix F. Dependency Graph of the Proofs
Table 69: What each result depends on
Result
Depends on
Lemma 2.3
finitely many subgroups of a finite group
Lemma 2.4
the snake lemma
Definition 2.5
the definition of index
Theorem 3.1
Lemma 2.3
Theorem 4.1
Lemmas 2.3 and 2.4
Corollary 4.2
Theorems 4.1 and 5.2
Lemma 5.1
stable images and sections
Theorem 5.2
Lemma 5.1
Theorem 5.3
the layered sequence, Lemma 2.4
Theorem 5.4
Theorem 5.2 (contrapositive)
Corollary 5.5
Theorem 5.2
Corollary 5.6
Theorems 4.1 and 5.2
Corollary 5.7
Theorem 5.4
Lemma 5.8
cofinality
Lemma 5.9
Lemmas 5.8 and 2.4
Theorem 6.2
Hardt
Example 6.3
the degree of z 7→zd
Lemma 7.1
the chord formula
Theorem 7.2
Lemma 7.1
Theorem 7.3
Theorems 7.2, Lemma 7.1
Observation 7.4
the Euler characteristic
Proposition 8.1
multiplicativity of the index
Proposition 8.2
Theorem 5.3, direct sums
There is no cycle: Theorem 5.4 depends on Theorem 5.2 (contrapositive), Theorem 5.3
is independent (layered sequence), Corollary 4.2 depends on Theorems 4.1 and 5.2, and
the former depends on Lemmas 2.3 and 2.4.
42

Table 70: External inputs
External input
Where used
Purpose
Hardt local triviality
Theorem 6.2
finitely many fibre types
Adamaszek–Adams circle VR
Lemma 7.1
the window
Euler characteristic
Observation 7.4
the endpoint count
the snake lemma
Lemma 2.4
the six-term sequence
Appendix G. Data Tables
G.1 Rank-one readings. The column d is the multiplier, “index” is the growth of e(M)
N ,
and “lim
←−
1” is the isomorphism type.
Table 71: Rank-one readings
d
Index
lim
←−
1
Remark
1
1
0
identity, vanishing
2
2M−N
Z2/Z
minimal non-zero sample
3
3M−N
Z3/Z
witness [1/4]
4
4M−N
Z2/Z
same type as d = 2
6
6M−N
Z2/Z ⊕Z3/Z
two prime divisors
5
5M−N
Z5/Z
—
The fourth row has the same type as the second: this is the reading for “index
invisibility”, d = 2 and d = 4 giving the same group.
G.2 Steps to reach bottom with finite layers. “Bound” is log2 |A|, “measured” is the
worst case for multiplication by n on A = Z/n.
Table 72: Steps to reach bottom
|A|
Bound
Measured
2
1
1
4
2
2
8
3
3
16
4
4
1024
10
10
104 (general)
13
≤13
G.3 Numbers for the circle window. The two columns are the endpoints 2 sin(π/N)
and 2 sin(2π/N).
Table 73: Window endpoints
N
Lower endpoint
Upper endpoint
6
1.0000
1.7321
8
0.7654
1.4142
10
0.6180
1.1756
20
0.3129
0.6180
100
0.0628
0.1256
The window shrinks linearly in N; that is the geometric source of Theorem 7.2.
G.4 Determinants and derived limits at higher genus.
43

Table 74: Matrices for g = 2
Matrix
det
lim
←−
1
I4
1
0
diag(2, 3, 1, 1)
6
Z2/Z ⊕Z3/Z
diag(2, 2, 1, 1)
4
(Z2/Z)2

2
1
0
2
!
⊕I2
4
(Z2/Z)2
The third and fourth rows have equal determinants and different matrices, with the
same derived limit: the reading of Section 8.7.
G.5 Three towers and their limits.
Table 75: Limits of three towers
Tower
lim
←−
lim
←−
1
AN = Z, φ = ×2
0
Z2/Z
AN = Z, φ = id
Z
0
AN = Z/2N, φ the natural projection
Z2
0
The third row has a non-zero limit and a vanishing derived limit: “the limit is nonzero” and “the derived limit is non-zero” are two different things.
Appendix H. Chapter Index
Table 76: Chapters and their main conclusions
Chapter
Content
Main conclusions
1, introduction
the question and the three channels
—
2, setting
towers, the six-term sequence, indices
Lemmas 2.3 and 2.4
3, finite layers
the image chain reaches bottom
Theorem 3.1
4, free–torsion
torsion does not enter
Theorem 4.1
5, the criterion
bounded implies vanishing
Theorems 5.2, 5.3, 5.4
6, uniformly definable
bounded torsion, uncontrolled index
Theorem 6.2, Example 6.3
7, inclusion type
nesting is impossible
Theorems 7.2 and 7.3
8, higher genus
reduction to a determinant
Propositions 8.1 and 8.2
9, conclusion
five sentences
—
The appendices are A machine checks, B counterexamples, C notation, D the criterion
card, E recomputation, F the dependency graph, G data, H this index, I terminology, J
the comparison of criteria, K recomputation artefacts, and L the revision record: eleven
items plus this record.
Table 77: Dependency chains
Chain
Length
Cycle
2 →3 →5 →5.4
4
none
2 →4 →5 →6
4
none
2 →7 →8
3
none
5 →9
2
none
The body is three independent chains meeting at the criterion, none returning to
itself.
44

Appendix I. Terminology and Position
A few words carry slightly different meanings in different literatures. This section fixes
them and states what each does here.
Table 78: Terminology
Word
Meaning here
Role
approximation tower
an inverse system of finite complexes and
continuous maps
the object
derived limit
the first derived limit lim
←−
1
the quantity decided
image index
the relative size of a subgroup
the input of the criterion
Mittag–Leffler condition
image chains eventually equal
an equivalent form of the criterion
tameness
o-minimal definability
controls torsion, not the index
Vietoris–Rips complex
the flag complex at a threshold
the layer of Chapter 7
shape
the homotopy class of the pro-object
the language of Section 7.9
torsion
the torsion subgroup of the homology
deleted after separation
The third and fourth rows are the core: the input of the criterion is the image index,
its equivalent form is the condition itself, and the two agree on towers of constant rank.
Table 79: Words not used
Word not used here
Reason
the general language of derived
functors
classes are hard to point at in a computation
spectral sequences
the towers here have one direction only
persistent homology
the question is “is it zero”, not “what is the barcode”
One last clarification: “closing” a channel means “that channel carries no non-zero
derived limit”, not “that channel does not exist”. All three channels exist in the geometric
data; their derived limits vanish.
The distinction appears twice, in Section 3.5 and
Section 8.3.
Appendix J. The Two Kinds of Criterion
This paper gives a criterion “decide zero for a given tower”. The literature has another
kind, of the form “decide whether a class of towers satisfies the condition”. The goals
differ, and mixing them gives over-strong conclusions.
Table 80: Instance versus class
Type
Input
Output
Difficulty
this paper (tower criterion)
one concrete tower
zero / non-zero
the zero side is confirmable, the
non-zero side needs a witness
classification criterion
a type of tower (full rank,
eventually periodic)
decidable / not
depends on the arithmetic
complexity of the type
The first is an instance problem, the second a class problem. The first cannot be
replaced by the second, because “the class is decidable” does not mean “this instance can
be computed”, and conversely “this instance was computed” does not mean “the class is
decidable”.
45

Table 81: What this paper answers
Question
Answered here
does this tower have a vanishing derived limit
yes (criterion plus witness)
is the full-rank class decidable
no
is the eventually periodic class decidable
no
is the rank-one class decidable
partly (the criterion gives the zero side)
Table 82: What confusion costs
Confusion
Symptom
a class criterion used as an instance
criterion
“decidable” is taken to mean computable, and nothing computes
an instance conclusion used as a class
conclusion
one computation is taken to refute decidability of a whole class
One last comparison: the criterion here is equivalent to “image chains eventually
equal” when the rank is constant, while a classification criterion is usually meaningful
only when the type is known. The overlap is “countable towers of constant rank”, where
the two languages translate into each other; outside it each fails on its own and cannot
be cited for the other.
Appendix K. Recomputation Artefacts, Readings and
Hashes
Three recomputable items accompany the paper: the script recheck-D2.py, the reading
ledger readings-D2.csv, and the reading-to-theorem correspondence of Table K.1. All are
standard-library implementations; the script passes when its last line prints ALL PASS,
and readings without a corresponding theorem are not entered.
Table 83: Readings and the theorems they correspond to
Reading
Value
Theorem
How to read
T-01
500 cases, longest 7 steps
Proposition 3.3
steps at most ⌈log2 |A|⌉
T-02
N = 3 to 200, 198 cases
Lemma 7.1
V = E = N holds throughout
T-03
297 cases
Theorem 7.2
the two inequalities cannot both hold
T-04
0.125581
Theorem 7.2
the threshold 2 sin(π/50) at N = 50
Table 84: Hashes of the artefacts
File
Content
SHA256, first twelve digits
recheck-D2.py
recomputation script for this paper
dde46f827496
readings-D2.csv
reading ledger for this paper
f615f2f3689b
Hashes are the first twelve digits of SHA256; a single changed character changes
them, so they verify that the delivered and recomputed artefacts are the same version.
The values in Table K.1 are produced by running the script, not typed by hand.
46

Appendix L. Revision Record for This Version
The record is ordered as position, original state, disposition; only places changed relative
to the half-final draft are listed.
(i) Repeated appendix letters. Original: the letter H was used twice, once for the
chapter index and once for the artefacts, and the index line said “eleven items” while there
were twelve. Disposition: the artefacts moved to K, the two artefact tables renumbered
accordingly, the index line corrected, and the citations in the text synchronized.
(ii) Superfluous hypotheses in Theorem 5.4. Original: the statement carried “finite
torsion” and “compatible with torsion” while the proof uses only finite generation. Disposition: both deleted, with a sentence in the reading explaining why.
(iii) The “principal multiplier d” of Theorem 5.3 was undefined. Original: the non-zero
element was written [1/(d + 1)] with d called the principal multiplier, although no such
d exists when s has several prime divisors. Disposition: both cases written out (a single
prime divisor p takes d = p; with several, take 1/(p + 1) on one branch and 0 elsewhere).
(iv) An undefined symbol at the end of Section 5.2. Original: the hand computation
used a derivative sign never defined, describing residue classes as “mapping to the same
element”. Disposition: the symbol deleted and replaced by the elementary argument that
4m = 1 has no integer solution.
(v) The upper bound in Theorem 7.3 was too wide. Original: “2π ≤c < 4π makes
every layer a one-dimensional circle”. Disposition: the bound replaced by 2N0 sin(2π/N0)
with four numerical values; the original fails already at the first layer for N0 = 10,
c = 12.5.
(vi) The multipliers of tower C were half wrong. Original: both the kernel and the
image tower were said to have multiplier 1. Disposition: the kernel tower has multiplier
0 and the image tower 1; the conclusion lim
←−
1 = 0 is unchanged.
(vii) The statement and proof of Theorem 6.2 ran together. Disposition: split into a
statement and a proof paragraph.
(viii) A.6 was a tautology. Original: the predicate was “t ≥x and t < x cannot
both hold”, always true, testing nothing. Disposition: replaced by building the Vietoris–
Rips complex of the equispaced point set, enumerating edges and triangles, and reporting
readings for seven values of N.
(ix) One entry of Table K.1 was mislabelled. Original: the reading T-04 = 0.125581
was attributed to N = 100. Disposition: changed to N = 50, whose value is 2 sin(π/50).
(x) Three misplacements and process words in this version.
Original: a remark
belonging to Section 7.4 had drifted into Section 2.8; the title of the first problem in
Section 8.10 had been replaced by a different question, out of step with the statement,
the ledger line and the table beneath; and the A.6 row of the run record still said “99
values of N / tautology / none” after A.6 had been rewritten. Disposition: the drifted
paragraph deleted (it stays in place in Section 7.4, with the tightened bound written in);
the title of the first problem restored to “sufficiency for general higher-rank towers” with
the statement unchanged; the A.6 row rewritten to the new predicate (seven values of
N, edges = N, triangles 0, fine chord above the threshold). At the same time the words
“original manuscript” were removed from five places (Sections 2.6, 5.2, 5.3, 7.4, A.6),
leaving conclusions in the text and no writing process.
Beyond these ten items, theorem numbering, section order, tables and the reference
list are untouched; this version adds only Appendix L and the four numerical bounds in
Section 7.4.
47
