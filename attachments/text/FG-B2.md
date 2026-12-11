<!-- text track of attachments/Filtered Geometric Compactness B2; Derived Limits of Rank-One and Diagonal Systems --- Module Structure and the Integer Offset.pdf
     sha256(pdf) = 19515165f57de78b4a676dd165840c84a277797841d7f5129db72f0337dd29d9
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume B2 of the Filtered Geometric Compactness series -->

Filtered Geometric Compactness B2; Derived Limits
of Rank-One and Diagonal Systems — Module
Structure and the Integer Offset
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
December 11, 2026
Abstract
For a tower of finitely generated abelian groups An with maps ρn let the first derived
limit be the cokernel of δ(x)n = xn −ρn(xn+1) on Q An. The paper gives the exact
structure of three classes of towers and corrects a common misreading of it.
First, the derived limit of the rank-one constant-multiplier tower Z
d←−Z
d←−· · ·
is isomorphic to the quotient Zd/Z of d-adic integers by integers; the non-zero
class is exhibited by a truncated power series satisfying a congruence checkable
independently (multiplying by d + 1 gives 1 modulo dk). Non-vanishing thus rests
on a witness computable by hand.
Second, the module structure is given in full: multiplication by d is surjective
with kernel exactly Z/d, so the group is divisible and therefore a Z[1/d]-module,
yet it is neither torsion nor torsion-free—its torsion subgroup is L
l∤d Z[1/l]/Z and
the quotient by torsion is Zd/S, a Q-vector space of continuum dimension. In one
sentence: divisible, non-torsion, non-torsion-free, not finitely generated, with limit
zero and derived limit non-zero.
Third, the derived limit of an arbitrary rank-one tower is determined by the
supernatural number built from the cumulative multipliers: equal supernatural
numbers give isomorphic groups, the discriminating data being the prime set of
the torsion part and the size of the torsion-free part.
Fourth, a diagonal tower splits over coordinates, the vanishing criterion per
coordinate being that the multiplier is eventually in {0, ±1}; the Jordan block tower
with M = ( 2 1
0 2 ) has derived limit isomorphic to (Z2/Z)2, the same as the diagonal
comparison tower, so here one off-diagonal coupling changes neither group type nor
torsion.
Fifth, two towers are exhibited whose layer indices, finite quotient types, Smith
invariants and p-adic truncations all coincide, while their derived limits differ by
exactly one Z; the difference has an explicit generator, the class of [(1, 0)], whose
coordinate difference is 1. The element (1, −1) must not be used: its difference is 2
and it generates only half of the offset.
The central judgement: the derived limit is not a coarse-graining of layer data;
it records where the integer diagonal sits inside the completion, and that positional
difference is a concrete group.
1

Keywords: first derived limit; inverse system; d-adic completion; supernatural number;
divisible group; Jordan block; Smith invariant; embedding offset
1
Introduction
The first derived limit of an inverse system measures whether layer-wise data can be
assembled into a whole. Its cokernel description makes it fully computable: vanishing
is proved by constructing a section, non-vanishing by exhibiting an element outside the
image. Neither task needs abstract homology; both need the element to be written down.
The towers treated here are of one concrete kind: every layer is a finitely generated
free abelian group, and the maps between layers are given by integer matrices. This
class is narrow enough to be exhausted by computation and wide enough to display three
distinct ways of failing—torsion, torsion-freeness, and a mixture of the two.
One point of possible confusion must be settled first. “The derived limit is non-zero”
and “the limit is non-zero” are neither the same statement nor complementary statements.
For the rank-one constant-multiplier tower the limit is zero and the derived limit is nonzero; this is the cleanest sample. Conversely, a tower may have non-zero limit and zero
derived limit (for instance Z in every layer with identity maps: the limit is Z and the
derived limit is zero). The two limits must therefore be reported separately and cannot
be summarised by a single word such as “convergence”.
The first result (Chapter 3) is the complete isomorphism type of the rank-one tower:
the derived limit is the d-adic integers modulo the integers. The result occurs in the
literature in various forms; the treatment here carries the computation to the end—
not merely an isomorphism, but an explicit representative of the non-zero class and a
congruence that anyone with a pocket calculator can verify.
The second result (Chapter 4) is the module structure. That chapter disposes of a
natural but incorrect inference: since the derived limit is divisible, every integer should act
invertibly. Divisibility gives surjectivity only; an automorphism also requires a vanishing
kernel, and the kernel is non-zero in the directions l ∤d. The chapter separates the two
statements: multiplication by d and by p with p | d are automorphisms, multiplication
by l with l ∤d is not, with kernel Z/l. Hence the derived limit is a Z[1/d]-module and
not a Q-vector space; only its torsion-free part is a Q-vector space, and its torsion part
is a Prüfer direct sum.
The third result (Chapter 5) is the boundary of the invariant.
A rank-one tower
is determined by a sequence of integer multipliers, and the cumulative products give a
supernatural number. Equal supernatural numbers imply isomorphic derived limits; the
converse fails: the derived limit determines the support and the set of primes whose
exponent is infinite, but not the values of the finite exponents. The use of this boundary
is to separate the readable from the unreadable, so that s is not mistaken for a complete
label.
The fourth result (Chapter 6) concerns diagonal towers and Jordan blocks. A diagonal
tower decomposes as a direct sum over coordinates, which is the source of the coordinate
criterion. The Jordan block tower gives a sample with off-diagonal coupling whose derived
2

limit is isomorphic to the diagonal comparison tower; the answer to “does coupling change
the group type” is then negative in this example, while “does coupling change anything
else” is a different question, and the end of Chapter 6 records a reading that changes the
splitting to keep the two apart.
The fifth result (Chapter 7) is the separation theorem. Two towers have isomorphic
completions, the same number of layers and the same number of coordinates, yet their
derived limits differ by one Z. The point of the theorem is not that the towers are nonisomorphic but by how much: exactly one Z, generated by the class [(1, 0)]. The slogan
“the derived limit cannot see the embedding” is then precisely false: it does see it, and it
computes the difference as a concrete group.
Three boundaries are stated in advance. First, all conclusions hold only for towers
whose layer maps are integer matrices; towers with general homomorphisms are outside
the scope (most arguments transfer verbatim, but no claim is made). Second, for rank
r ≥2 with layer matrices not simultaneously diagonalisable, only one Jordan block sample
and one uniform form covering λI + N are given, together with one explicitly unproved
conjecture. Third, algorithmic complexity is not discussed; “computable” means “writable
in finitely many steps”, not “polynomial time”.
The structure is as follows.
Chapter 2 gives the setting and four basic lemmas;
Chapter 3 the complete isomorphism type of the rank-one tower and an explicit witness;
Chapter 4 the module structure (divisibility, torsion, torsion-free part); Chapter 5 the
supernatural invariant; Chapter 6 diagonal towers and Jordan blocks; Chapter 7 the
separation theorem; Chapter 8 the boundaries; Chapter 9 the conclusion; Appendices A to
I give the machine-check protocol, the list of counterexamples, the notation, the criterion
card, the recomputation conventions, the master table of readings, the dependency graph,
and the revision record of this version.
The sources of the language and of several facts are recorded here, with numbering
matching the reference list at the end.
[1] Milnor’s infinite cyclic coverings give the
classical sample of a rank-one tower; [2] Mardešić and Segal’s shape theory supplies the
topological reading of inverse systems; [3] Verdier’s pro-categories give the categorical
frame for layer maps; [4] Mitchell discusses the cohomological dimension of inverse limits;
[5] Roos gives an early computation of the derived functors of lim; [6] Bousfield and Kan
treat the simplicial version of homotopy limits; [7] Mac Lane is the general convention
for categorical language; [8] Serre constructs d-adic completions; [9] Fuchs treats divisible
groups and Prüfer groups; [10] Hilton and Stammbach give the axiomatic frame for
derived functors and spectral sequences; [11] Jensen systematises the same functors in
module categories; [12] Eilenberg and Steenrod are the source of axiomatic homology;
[13] Ribes and Zalesskii treat projective limits of profinite groups. These thirteen items
serve as background only; no assertion of this paper depends on the proof details of any
of them.
2
Setting and Basic Lemmas
2.1
Towers and the two limits
Definition 2.1 (Tower). A tower in this paper is a family of finitely generated free abelian
groups An (n ∈N) together with homomorphisms ρn : An+1 →An. Write A = Q
n≥0 An.
3

Definition 2.2 (Difference map and the two limits). Define δ: A →A by
δ(x)n = xn −ρn(xn+1).
Then lim
←−An = ker δ and lim
←−
1 An = coker δ.
This is Milnor’s cokernel description, and only this description is used; the language
of derived functors is avoided. The reason is practical: the cokernel description turns
non-vanishing into a concrete element, whereas the derived-functor description turns it
into an Ext class, and the latter is hard to point at in a computation.
One discipline: whenever “the derived limit is non-zero” is asserted, an element outside
im δ must be given at the same time; whenever “the derived limit vanishes” is asserted,
a section must be constructed at the same time. A criterion without a witness counts as
unfinished.
Definition 2.3 (Layered short exact sequence). A short exact sequence of towers 0 →
{An} →{Bn} →{Cn} →0 means that every layer is short exact and the layer maps
make the squares commute.
2.2
Four basic lemmas
Lemma 2.4 (Presentation). lim
←−
1 is isomorphic to the abelian group with generators xn,a
(n ≥0, a ∈An) and relations xn,a+b = xn,a + xn,b and xn,ρn(b) = xn+1,b.
Proof. Q An is freely generated by the xn,a as an abelian group (taking a over a generating
set of An); quotienting by im δ removes exactly the second family of relations, while the
first family is the additive structure of An. The two families do not conflict, because δ is
a group homomorphism.
This lemma is the source of the words “explicit presentation”: a non-zero class is a
formal sum that fails one of these relations.
Lemma 2.5 (Layered six-term sequence). A layered short exact sequence induces
0 →lim
←−A →lim
←−B →lim
←−C →
1
lim
←−A →
1
lim
←−B →
1
lim
←−C →0.
Proof. Apply the snake lemma to the diagram of the three δ’s: stacking the three δ’s
vertically gives a 3 × 3 commutative diagram whose first and last entries in the middle
and right columns vanish.
Lemma 2.6 (Finite layers stabilise automatically). If every layer An is finite, the tower
satisfies the Mittag–Leffler condition and lim
←−
1 = 0.
Proof. Fix n. The chain of images im(ρn ◦· · ·◦ρm−1) ⊆An decreases with m. Since An is
finite it has finitely many subgroups, so the chain stabilises after finitely many steps. After
stabilisation, choose for each m a section sm of the surjection onto the stable image (no
choice axiom is needed over a finite group: enumerate), and δ becomes surjective: given
y, set xn = yn + ρn(xn+1) and substitute back layer by layer, stabilisation guaranteeing
that the substitution is consistent after finitely many steps. Hence lim
←−
1 = 0.
This lemma is the whole content of the “finite-layer channel is closed” statement later;
it occupies five lines and yet fixes one direction of the paper.
4

Lemma 2.7 (Direct sums and cofinality). lim
←−
1(An ⊕Bn) ∼= lim
←−
1 An ⊕lim
←−
1 Bn; restriction
to a cofinal subsequence induces an isomorphism of lim
←−
1.
Proof. For the first statement δ is block diagonal, so the cokernel is a direct sum. For
the second, the image of δ and the image of δ restricted to the cofinal part generate the
same subgroup: a component that is non-zero only in finitely many positions does not
affect the quotient, and the cofinal part carries all the tail information.
2.3
Notation and three disciplines
Table 1: Notation used throughout
Symbol
Meaning
Td
the rank-one tower Z
d
←−Z
d
←−· · ·
Zd
lim
←−k Z/dk, the d-adic integers
Zp
lim
←−k Z/pk, the p-adic integers
Mn
cumulative multiplier Q
j<n dj, with M0 = 1
s
supernatural number Q
p pep, ep = supn vp(Mn)
ˆ
Ms
lim
←−n Z/Mn
S
rationals whose denominators are coprime to d
T(G)
torsion subgroup of G
Three disciplines.
Discipline one: “divisible” and “automorphism” are written separately. A group is
divisible when every element is divisible by every positive integer; that is surjectivity. An
automorphism is multiplication by an integer being bijective; that is surjectivity together
with injectivity. The two differ by a kernel and must not be conflated.
Discipline two: “the limit vanishes” and “the derived limit vanishes” are written separately; any occurrence of the bare word “limit” must specify which one.
Discipline three: every reported isomorphism must come with the direction of the
map and its kernel; a bare “∼=” without a map counts as not checkable.
The three disciplines match the three places where this paper is easiest to get wrong:
taking a surjection for a bijection, conflating the two limits, and treating an isomorphism
as a conclusion rather than a construction.
3
The Complete Isomorphism Type of the Rank-One
Tower
3.1
The isomorphism itself
Theorem 3.1 (Derived limit of the rank-one tower). Let d ≥2 and Td = (Z
d←−Z
d←−· · · ).
Then lim
←−Td = 0 and
1
lim
←−Td ∼= Zd/Z,
where Zd = lim
←−k Z/dk and Z sits inside it by the diagonal embedding of integers.
Proof. Step one: replace Td by its inclusion form. Define φn : Z →Z by φn(u) = dnu.
Then
ι(φn+1(u)) = dn+1u = φn(du),
5

so φ is an isomorphism of towers carrying Td to the inclusion tower (dnZ, ι). It suffices
to compute the latter.
Step two: the layered short exact sequence
0 →(dnZ, ι) →(Z, id) →(Z/dn, projection) →0.
Compute the three limits term by term.
Left: lim
←−(dnZ) = T
n dnZ = 0, because a non-zero integer has only finitely many
factors d.
Middle: lim
←−(Z, id) = Z, because compatibility xn = xn+1 forces the sequence to be
constant.
Derived limit of the middle term: lim
←−
1(Z, id) = 0. Given y = (yn), set x0 = 0 and
xn+1 = xn −yn; then
δ(x)n = xn −xn+1 = yn
for every n, so δ is surjective.
Right: the layer maps are surjective and every layer is finite, so by Lemma 2.6
lim
←−
1(Z/dn) = 0, while lim
←−(Z/dn) = Zd.
Step three: substitute into the six-term sequence:
0 →0 →Z →Zd →
1
lim
←−(dnZ) →0 →0.
Hence 0 →Z →Zd →lim
←−
1(dnZ) →0 is exact; the kernel of the middle surjection is the
image of Z in Zd, so lim
←−
1(dnZ) ∼= Zd/Z, and through φ, lim
←−
1 Td ∼= Zd/Z.
Step four: lim
←−Td = 0. Let x ∈ker δ; then x0 = dx1 = d2x2 = · · · , so x0 is divisible by
every dn and must vanish; substituting back layer by layer gives xn = 0.
Every step of this proof can be done by hand; the only abstract ingredient is the sixterm sequence. It is not avoided here, because avoiding it costs exactness, and exactness
is the only guarantee behind the sentence “the kernel equals the image”.
3.2
An explicit non-zero class
Theorem 3.1 asserts an isomorphism and says nothing about which element is non-zero.
This section supplies the witness.
Theorem 3.2 (Truncated power series). Let ak = Pk−1
j=0(−d)j.
Then (ak)k≥1 is an
element of Zd, and
(i) (d + 1)ak ≡1 (mod dk);
(ii) ak′ ≡ak (mod dk) for all k′ > k;
(iii) no integer m satisfies m ≡ak (mod dk) for all k.
Hence the coset [a] is a non-zero element of Zd/Z, corresponding to an explicit non-zero
class of lim
←−
1 Td.
Proof. For (i), the geometric sum gives
(d + 1)
X
j<k
(−d)j = 1 −(−d)k,
6

whose right-hand side is 1 modulo dk.
For (ii), ak′ −ak = Pk′−1
j=k (−d)j, and every term carries the factor dk.
For (iii), suppose an integer m satisfies m ≡ak (mod dk) for all k. Then (d+1)m ≡1
(mod dk) for all k, so the integer (d+1)m−1 is divisible by every dk. A non-zero integer
cannot be divisible by arbitrarily high powers of d, so (d+1)m−1 = 0; but (d+1)m = 1
has no integer solution. Contradiction.
Hence a is not an integer and [a]̸ = 0.
Three points deserve separate mention.
First, non-vanishing is proved by (iii), not by “it does not look like an integer”.
Item (iii) is a purely arithmetic assertion that can be checked independently: given any
candidate integer m, take k large enough that dk > |(d + 1)m −1|, and the congruence
fails. This is a different kind of knowledge from “abstractly knowing that Zd/Z̸ = 0”.
Second, the alternating sign is necessary. The positive series P dj diverges in the
d-adic topology and is not an element of Zd at all.
Alternation makes the partial
sums converge, and that is the entire reason truncation works. Section 3.4 gives this
counterexample.
Third, the same class has a shorter expression. Since d + 1 is coprime to d, it is
invertible in Zd, so 1/(d + 1) ∈Zd and 1/(d + 1) /∈Z. Its class equals [a], because
ak ≡1/(d + 1) (mod dk) for every k. The explicit class of this paper may thus also be
written [1/(d + 1)]. The two notations serve different purposes: the truncated column
is convenient for term-by-term verification, the fraction for seeing at a glance that the
element is not integral.
3.3
Readings
Reading 3.3. Take d = 2 and compute ak together with its residue modulo dk.
Table 2: The truncated column for d = 2
k
ak
dk
ak mod dk
1
1
2
1
2
−1
4
3
3
3
8
3
4
−5
16
11
5
11
32
11
6
−21
64
43
8
−85
256
171
12
−1365
4096
2731
The eight rows check as follows: a4 = 1 −2 + 4 −8 = −5, which is 11 modulo 16;
a8 = −85, which is 171 modulo 256; a12 = −1365, which is 2731 modulo 4096. All three
are reproducible by hand.
The congruence (d + 1)ak ≡1 also checks: for k = 4, 3 × (−5) = −15 ≡1 (mod 16);
for k = 8, 3 × (−85) = −255 ≡1 (mod 256); for k = 12, 3 × (−1365) = −4095 ≡1
(mod 4096). All three hold.
Now change d to 3 and 5.
7

Table 3: The first four terms for d = 3 and d = 5
d
a1
a2
a3
a4
(d + 1)a4 mod d4
3
1
−2
7
−20
4 × (−20) = −80 ≡1 (mod 81)
5
1
−4
21
−104
6 × (−104) = −624 ≡1 (mod 625)
The two rows check as follows: 34 = 81 and −80 ≡1; 54 = 625 and −624 ≡1.
The purpose of the three groups of readings is to supply a recomputable anchor. If
someone doubts that “Zd/Z is non-zero” is more than an existence assertion, these three
groups are the answer: any argument claiming that a is an integer must produce that
integer, and item (iii) of Theorem 3.2 rules out every integer.
k = 1
1
k = 2
1
1
k = 3
0
1
1
k = 4
1
0
1
1
k = 5
0
1
0
1
1
k = 6
1
0
1
0
1
1
digits stable from the right:
1/3 = 1 + 2 + 8 + 32 + · · ·
= . . . 0101011 in Z2
each row is ak mod 2k, one digit longer
Z2
0
1
2
3
4
5
6
the integers Z
1/(d + 1) /∈Z
class

1
d+1
̸
= 0 in Zd/Z
the quotient collapses Z to a point
Figure 1: The ladder of truncations for d = 2, and the quotient in which the integers are
collapsed. Left: each row is ak mod 2k, one digit longer than the row above; the digits stabilise
from the right, which is what convergence in Z2 means, and the new digit of each row is marked
in gold. Right: the integers sit inside Z2, and the class of 1/(d + 1) is a point of Zd/Z that the
collapse of Z cannot kill.
3.4
A counterexample: why positive truncation fails
Counterexample 3.4. Let bk = P
j<k dj. Then (bk) does not converge in the d-adic
topology and therefore defines no element of Zd.
Proof. bk+1 −bk = dk, so vd(bk+1 −bk) = k, which does not tend to infinity. The Cauchy
condition fails.
This counterexample shows that alternation is not an aesthetic preference. The partial
sums of the positive series converge in the real topology to 1/(1 −d) (a negative number) and diverge in the d-adic topology; the alternating partial sums behave completely
differently in the two topologies, and the d-adic convergence is what is wanted here.
A nearby construction does work and should be kept apart from the counterexample:
take ck = (1 −dk)/(1 −d). It converges d-adically to 1/(1 −d); since 1 −d is coprime to
d, it is invertible in Zd, so 1/(1 −d) ∈Zd and is not an integer, and its class is non-zero
as well. It is a different class from [1/(d + 1)]: the difference
1
1 −d −
1
1 + d =
2d
1 −d2
8

is in general not an integer, so the classes differ. Thus Zd/Z contains at least two explicitly
hand-computable non-zero classes. This is no accident—the group has continuum many
elements, and producing two is of course easy; what is worth saying is that both can be
checked.
3.5
The prime structure of the multiplier: composite quotients
versus direct sums
Section 3.1 used only d ≥2 and never the factorisation of d. This section shows that the
factorisation is seen by the quotient.
Proposition 3.5. Let d = ab with gcd(a, b) = 1. Then Zd ∼= Za × Zb by the Chinese
remainder theorem, but
Zd/Z ≇Za/Z ⊕Zb/Z.
Proof. The Chinese remainder theorem gives Z/dn ∼= Z/an ×Z/bn layer by layer; passing
to the limit gives the first statement. One point must be recorded: the layers on the
right are Z/an × Z/bn, and their inverse limit is indeed Za × Zb, because finite products
commute with inverse limits.
For the second statement, look at the torsion part. By Proposition 4.2, the torsion
subgroup of Zd/Z is L
l∤d Z[1/l]/Z, that is, torsion occurs along the primes not dividing
ab, one copy per such prime.
On the right the torsion is distributed over the direct sum: Za/Z contributes L
l∤a
and Zb/Z contributes L
l∤b. If l ∤ab then l ∤a and l ∤b, so l occurs once in each summand
and the right-hand torsion contains two copies of Z[1/l]/Z.
The left-hand side has one copy. Two copies are not isomorphic to one (the multiplicity
in a countable direct sum of Prüfer groups is an invariant). Hence the two groups are not
isomorphic.
The value of this proposition is that it turns “multiplicity of torsion” into a countable
discriminant.
Table 4: Multiplicity at l = 5 for d = 6
Group
Multiplicity at l = 5 (d = 6)
Z6/Z
1
Z2/Z ⊕Z3/Z
2
A difference of one row already separates the groups. This also anticipates the separation theorem of Chapter 7: the offset Z there is another way of bookkeeping the
“multiplicity difference”. The one counts torsion summands, the other counts embedding
slack; they are two projections of the same fact.
A criterion for when the factorisation of d is invisible follows.
Corollary 3.6. If d has a single prime factor, d = pk, then the torsion of Zd/Z is the
single copy L
l̸=p Z[1/l]/Z and no multiplicity discriminant exists.
Proof. For d = pk, l ∤d if and only if l̸ = p, so torsion occurs along all l̸ = p, one copy
each.
9

Hence a tower with d = pk is the simplest at this level: its derived limit is controlled
by one prime p and one exponent. The two examples of Chapter 6 (both with d = 2) are
taken in the single-prime case precisely in order to avoid multiplicity interference and let
the Jordan structure show through alone.
3.6
Cofinality: truncation can refute but cannot confirm
Lemma 2.7 says that a cofinal subsystem gives an isomorphic limit. This section uses it
to draw a decidability boundary.
Proposition 3.7 (Cofinal invariance). Let (nj) be a cofinal subsequence of N and T ′ the
truncation of the tower to (nj). Then lim
←−
1 T ′ ∼= lim
←−
1 T.
Proof. T ′ is a cofinal subsystem of T; by Lemma 2.7 both limits are invariant under
passing to a cofinal subsystem.
The immediate consequence is that the readings of Section 3.3 need not start at
k = 1: any k0 gives the same class. The operation “truncate modulo 4096” is therefore
mathematically harmless—it does not change the conclusion, only the number of verifiable
digits.
But there is an asymmetry in decidability that should be written out.
Observation 3.8. For a given candidate integer m, the assertion “m ≡ak (mod dk) for
all k” can be refuted in finitely many steps: compute (d+1)m−1; if it is non-zero, choose
k with dk > |(d + 1)m −1| and the congruence fails at level k. But the assertion “no such
m exists” is universal, cannot be settled by refuting candidates one at a time, and requires
a single argument (item (iii) of Theorem 3.2).
Table 5: Two assertions and their decidability
Assertion
Form
Decidability
m is not a representative of a
there is k where it fails
decidable in finitely many steps (given m)
a is not an integer
for all m there is k
not enumerable; needs one argument
Measurement: the window of Appendix A.2 takes d ∈{2, . . . , 7} and m ∈[−2 ×
105, 2 × 105], giving 6 × 400001 = 2,400,006 pairs (d, m). The actual run gives: with
upper bound k ≤13 all 2,400,006 pairs are refuted, the largest level needed being 13 for
d = 2 and d = 3, 10 for d = 4, 9 for d = 5 and 8 for d = 6 and d = 7; whereas with
the upper bound k ≤12 some pairs survive, for instance d = 2, m = a12 = −1365. The
wholesale refutation on the window is therefore a finite reading, not a theorem: any fixed
bound K is pierced by m = aK, which is exactly why item (iii) of Theorem 3.2 cannot
be dispensed with.
The difference between the two rows is the order of quantifiers: the first row reads
“given m, there is k”, finitely many steps per m; the second reads “for every m, there is
k”, across infinitely many m, which cannot be processed one by one.
This observation explains why non-integrality is stated as a theorem rather than as
a machine-check entry: it is not the outcome of an enumeration but an arithmetic fact
holding for all m at once. The machine check of Appendix A.2 covers only m ∈[−2 ×
105, 2 × 105], a finite window; integers outside the window are covered by Theorem 3.2.
The two modes of coverage must be reported separately; “no exception in the window”
must not be reported as “proved”.
10

3.7
Summary: the five items for the rank-one part
The chapter reduces to five items, to be quoted later.
(i) lim
←−Td = 0 and lim
←−
1 Td ∼= Zd/Z (Theorem 3.1).
(ii) The explicit non-zero element is [1/(d + 1)], with truncated column ak =
P
j<k(−d)j (Theorem 3.2).
(iii) The alternating sign is necessary; positive truncation diverges (Counterexample 3.4).
(iv) The prime factorisation of d is visible in the multiplicity of torsion (Proposition 3.5).
(v) Truncation and cofinal subsequences do not change the conclusion, but decidability
has an asymmetry caused by the order of quantifiers (Proposition 3.7, Observation 3.8).
The first three of the five are load-bearing, the last two are boundary. Chapter 4
needs only the first: the group Zd/Z is in hand, and the next question is what shape it
has.
3.8
In rank one the two limits exclude each other
The second boundary of the introduction said that the two limits are neither the same nor
complementary. This section makes “not complementary” precise and proves an exclusion.
Proposition 3.9 (Exclusion in rank one). Let the multipliers of a rank-one tower be
dn ∈Z. Then
(i) if some dn = 0, then lim
←−= 0 and lim
←−
1 = 0;
(ii) if |dn| ≥2 for infinitely many n, then lim
←−= 0;
(iii) if dn is eventually 1 (or eventually −1), then lim
←−∼= Z and lim
←−
1 = 0.
Consequently lim
←−and lim
←−
1 are never both non-zero.
Proof. (i) If dn = 0 then Mn = 0 for all n > n0; compatibility gives x0 = 0, and
substituting back layer by layer gives xn = 0. For the derived limit, the tower is the zero
tower beyond n0, and the finite-layer lemma gives zero.
(ii) Let x ∈ker δ; then x0 = Mnxn for all n. If x0̸ = 0 then |x0| = |Mn||xn| ≥|Mn|,
while |Mn| →∞, a contradiction. So x0 = 0. Apply the same argument to x1 (truncate
the tower to n ≥1; the multiplier sequence is unchanged) to get x1 = 0, and by induction
x = 0.
(iii) If dn is eventually 1, the tail compatibility is xn = xn+1, so x is eventually constant
and lim
←−∼= Z. If dn is eventually −1, then xn = −xn+1, the tail alternates, and still one
integer xn0 determines x, so lim
←−∼= Z through x 7→xn0. For the derived limit, bounded
Mn is eventually constant; call the value M. In the layered sequence
0 →(MZ, ι) →(Z, id) →(Z/M, projection) →0
the right-hand layer maps are surjective and the layers finite, so by Lemma 2.6 its lim
←−
1
vanishes; substituting into the six-term sequence and noting the two limit values gives
lim
←−
1(MZ) = 0.
The last sentence: the three cases exhaust the possible behaviour of dn (some term
zero, infinitely many terms with |d| ≥2, eventually ±1), and in each case at most one of
the two limits is non-zero.
11

The proposition explains a phenomenon: in all computations of Chapters 3–5 the
limit is zero while the derived limit is non-zero. That is not a coincidence but a necessity
in rank one—whenever lim
←−
1 is non-zero the cumulative product is unbounded, and an
unbounded cumulative product kills lim
←−.
Table 6: The three shapes of a rank-one multiplier sequence
Shape of dn
lim
←−
lim
←−
1
some term zero
0
0
|dn| ≥2 infinitely often
0
non-zero (if some p-exponent is unbounded)
eventually ±1
Z
0
The third column of the three rows shows that a non-zero lim
←−
1 requires “growth
infinitely often”, and that same condition is sufficient for the limit to vanish. The exclusion
follows.
Note that “eventually ±1” and “|dn| ≥2 infinitely often” do not exhaust all cases: the
middle case is “|dn| ≥2 infinitely often and |dn| = 1 infinitely often”, which falls in the
second class because that class only requires growth infinitely often. The three classes do
exhaust.
4
Module Structure:
Automorphisms, Torsion, and
the Torsion-Free Part
4.1
Multiplication by the multiplier is an automorphism
Proposition 4.1 (Multiplication by d). The map ×d: Zd/Z →Zd/Z is an automorphism
of groups.
Proof. Use the layered short exact sequence
0 →Td
×d
−→Td →(Z/d, 0) →0.
Every layer of the third tower is Z/d and every layer map is zero. Its difference map
is δ(x)n = xn −0 = xn, so ker δ = 0 and coker δ = 0: limit and derived limit vanish
simultaneously.
One should pause here:
the two vanishings are not a single vague
“both vanish” but have independent reasons—the limit vanishes because compatibility
degenerates to “every layer is zero”, the derived limit vanishes because δ is surjective.
Substitute into the six-term sequence and use lim
←−Td = 0 from Theorem 3.1:
0 →0 →0 →0 →
1
lim
←−Td
×d
−→
1
lim
←−Td →0.
An exact sequence of the form 0 →A
f−→B →0 makes f an isomorphism, so ×d is an
automorphism.
The key to this proof is recognising that “0 →A →B →0 exact” is the same
statement as “f is an isomorphism”. It is not the conjunction of injectivity and surjectivity
proved separately but one sentence: the kernel and the cokernel both vanish. It is written
as one sentence here so as to avoid proving “surjective” and “injective” as two independent
facts, which makes it easy to skimp on one of them.
12

4.2
A natural miscalculation, and where it fails
The same statement invites a tempting but incorrect computation, worth writing down
because it exemplifies a common failure.
Miscalculation: for surjectivity, take α ∈Zd and write β = α/d, so dβ = α; for
injectivity, suppose dα = 0, then α = 0. Hence an automorphism.
Where does it fail? At the step β = α/d ∈Zd. The elements of Zd are d-adic integers,
that is, elements with d-adic valuation vd ≥0. Taking α = 1 gives β = 1/d with vd = −1,
which is not a d-adic integer. The step fails.
A correct surjectivity argument must allow “adding an integer to reposition”: given [α],
find m ∈Z with (α + m)/d ∈Zd. Writing the d-adic expansion α = a0 + da1 + d2a2 + · · ·
and choosing m ≡−a0 (mod d) gives α + m ≡0 (mod d), hence (α + m)/d ∈Zd. Then
d · [(α + m)/d] = [α + m] = [α],
and surjectivity holds. The point of the step is the quotient by Z: the quotient Zd/Z
allows one integer to compensate for the non-invertibility of d.
Table 7: Two writings of the inverse
Writing
Valid
Reason
β = α/d ∈Zd
no
vd(1/d) = −1
β = (α + m)/d with d | α + m
yes
after adding an integer vd ≥0
The two rows differ only by “with or without m”, and that decides whether the
argument holds.
This miscalculation is listed as counterexample B3 of Appendix B,
not because it is wildly wrong but because it is naturally wrong—and natural errors are
the ones a paper must name.
4.3
The torsion subgroup
Proposition 4.2 (Torsion subgroup). The torsion subgroup of lim
←−
1 Td is
T =
M
l∤d
Z[1/l]/Z,
the sum taken over all primes l not dividing d. In particular there is no p-primary torsion
for p | d, and for l ∤d the l-primary part is the Prüfer l-group.
Proof. Two cases.
First p | d. Suppose p · [α] = 0, that is, pα = m ∈Z. Write α = m/p. For α ∈Zd
one needs m/p ∈Zp′ for every p′ | d; taking p′ = p gives vp(m) ≥1, that is p | m. Hence
α = k ∈Z and [α] = 0. There is no p-torsion.
Now l ∤d. Then l is coprime to d and a unit in every component Zp′, hence invertible in
Zd, so 1/lk ∈Zd for every k ≥1. If lk[α] = 0 then lkα = m ∈Z and α = m/lk ∈(1/lk)Z,
whose class is killed by lk. Conversely, any m/lk lies in Zd (since l is invertible) and is
killed by lk, so its class lies in the torsion subgroup. Hence the l-primary part is exactly
[
k
(1/lk)Z/Z = Z[1/l]/Z.
The primary decomposition of a torsion group is a direct sum, so the torsion subgroup is
the stated direct sum.
13

One point of care in reading: the sum runs over infinitely many primes, so T is a
countably infinite direct sum; each Z[1/l]/Z is countable and a countable sum of countable
sets is countable, so T is countable. Together with Section 4.4 this gives a paired reading:
T is countable while the torsion-free part has the cardinality of the continuum.
Reading 4.3. Three values of d.
Table 8: The prime set of the torsion part
d
Prime set of the torsion part
p-torsion for p | d
2
all odd primes
none
3
all l̸ = 3
none
6
all l̸ = 2, 3
none
The three rows show that torsion occurs in the directions coprime to d and disappears
entirely in the directions of d. This is no accident but a direct consequence of the noninvertibility of d in Zd: the non-invertible prime directions are absorbed by the integer
part.
4.4
The torsion-free part: a rational vector space
Proposition 4.2 gives only the torsion subgroup. What is the quotient by it? This section
computes it.
Theorem 4.4 (Torsion-free part). Let S = {m/n : gcd(n, d) = 1} ⊆Q be the set of
rationals with denominator coprime to d. Then
(Zd/Z)/T ∼= Zd/S,
and the right-hand side is a divisible torsion-free group, that is, a Q-vector space; its
cardinality equals that of Zd, namely the continuum.
Proof. Three steps.
Step one: the preimage of T in Zd is S. Let α ∈Zd. Then [α] ∈T if and only if there
are l ∤d and k with lk[α] = 0, that is lkα = m ∈Z, that is α = m/lk. All such α form
the rationals with denominator coprime to d, namely S. The converse is clear: the class
of m/n ∈S is killed by n and hence lies in T.
Step two: Zd/S is divisible. For p | d: since Zd/pZd ∼= Fp (only the p-component
survives) and S ⊇Z surjects onto Fp, we get Zd = pZd + S, so every element is divisible
by p modulo S. For l ∤d: l is invertible in Zd and lS = S (since m/(ln) ∈S when
gcd(l, d) = 1), so l(Zd/S) = Zd/S. The two classes of primes together give divisibility by
every positive integer.
Step three: Zd/S is torsion-free. Suppose n·[α] = 0, that is nα ∈S; write nα = m/n′
with gcd(n′, d) = 1. For every p | d,
vp(α) = vp(m) −vp(n) −vp(n′) = vp(m) −vp(n),
and α ∈Zd gives vp(α) ≥0, so vp(m) ≥vp(n). Hence the part of n supported on p | d
is absorbed by m. For p ∤d the factors of n fall among the denominators allowed by S.
Hence m = nm′ and α = m′/n′ ∈S, so [α] = 0.
14

Thus Zd/S is a divisible torsion-free abelian group. A divisible torsion-free group is exactly a Q-vector space: divisibility gives “division by n”, torsion-freeness gives uniqueness
of that division, and together they let scalar multiplication extend to Q. Its cardinality
is |Zd|/|S| = 2ℵ0/ℵ0 = 2ℵ0.
This theorem is the only place in Chapter 4 where the argument needs a section of its
own: the first four sections reach the torsion part, and the quotient is settled only here.
Once settled, the sentence “neither torsion-free nor torsion” has two identifiable halves:
torsion is a Prüfer direct sum, the torsion-free part is a Q-vector space of continuum
dimension.
Table 9: The two pieces of G = lim
←−
1 Td
Piece
Structure
Cardinality
Countable
torsion T
L
l∤d Z[1/l]/Z
ℵ0
yes
torsion-free part
Q-vector space
2ℵ0
no
whole group
T ⊕Q(2ℵ0 )
2ℵ0
no
The third column of the table is the key: the torsion part is countable and the torsionfree part is not, so “how big is the group” is answered by the continuum while “how much
torsion does it have” is answered by a countable number. The two numbers must be
reported separately.
4.5
Four properties
Corollary 4.5. Let G = lim
←−
1 Td with d ≥2. Then
(i) G̸ = 0, with explicit non-zero element [1/(d + 1)];
(ii) G is divisible;
(iii) G is neither torsion-free nor torsion;
(iv) G is not finitely generated.
Proof. (i) is Theorem 3.2. (ii) combines the first two steps of the proof of Theorem 4.4:
G is divisible by every positive integer n. (iii) The torsion part is non-zero (it contains
Z[1/l]/Z for l ∤d) and the torsion-free part is non-zero (continuum dimension); both
statements hold. (iv) A finitely generated divisible group is necessarily Qk plus finitely
many Prüfer groups: its torsion part is a finite direct sum, whereas the torsion part of G
is an infinite direct sum; its torsion-free part has finite dimension, whereas that of G has
continuum dimension. Neither holds.
The four properties are independent, and this is worth stating: divisibility does not
imply non-torsion (Q is divisible and torsion-free); not finitely generated does not imply
non-torsion (L Z/p is not finitely generated and purely torsion); non-torsion-free does
not imply non-torsion (Z ⊕Z/p). Hence the four must be listed separately and cannot
substitute for one another.
15

4.6
A module over the localised integers, not “every integer invertible”
Proposition 4.1 shows that ×d is an automorphism, so G is a Z[1/d]-module: every m/dk
acts on G. That is correct.
But it does not follow that every integer acts as an automorphism. Counterexample:
take l ∤d; the kernel of ×l is G[l]. By Proposition 4.2 the l-primary part of G is Z[1/l]/Z,
which has elements of order l, so the kernel is non-zero and ×l is not an automorphism.
For p | d, on the other hand, G has no p-torsion (Proposition 4.2), so the kernel of ×p
is zero; and G is divisible, so ×p is surjective. Hence ×p is an automorphism.
Table 10: Which multipliers are automorphisms
Multiplier
Automorphism
Kernel
d
yes
0
p with p | d
yes
0 (no p-torsion)
l with l ∤d
no
Z/l
The three rows show that the set of automorphic multipliers is exactly the integers
generated by the prime factors of d, while torsion sits exactly in the remaining prime
directions. The two are complementary, two faces of one fact.
This also explains why G must not be called a Q-vector space. Divisible plus torsionfree is what gives a Q-vector space; G is divisible but has torsion, so it is only a divisible
group, and only its torsion-free part is a Q-vector space. Conflating the two yields the
false proposition “every divisible group is a Q-vector space”, whose counterexample is a
finite direct sum of Prüfer groups.
4.7
Structure: the torsion quotient and the global decomposition
Sections 4.3 and 4.4 computed the torsion part and its quotient separately without
combining them into one sentence. This section supplies that sentence and writes the
combined structure as a citable formula: it is the input to Corollary 4.7 and the precondition for the word “offset” in Chapter 7.
Theorem 4.6 (Structure decomposition). Let d ≥2, G = lim
←−
1 Td, and T the torsion
subgroup of G. Then the short exact sequence 0 →T →G →G/T →0 splits, and
G ∼=
M
l∤d
Z[1/l]/Z

⊕Q(2ℵ0),
where the torsion-free part G/T ∼= Zd/S is a divisible torsion-free group, of continuum
dimension as a Q-vector space.
Proof. Step one: identify the two pieces. By Proposition 4.2, T = L
l∤d Z[1/l]/Z, each
term countable, and a countable direct sum of countable groups is countable. By Theorem 4.4, G/T ∼= Zd/S, which is divisible and torsion-free.
Step two: prove splitting. A divisible abelian group is an injective Z-module (Baer’s
criterion: extending a homomorphism on the ideal nZ to Z uses precisely division by n),
so G/T is injective and the short exact sequence splits.
Step three: identify the torsion-free part. On a divisible torsion-free group division
by n exists and is unique, so scalar multiplication extends to Q; the group is a Q-vector
space with cardinality |Zd|/|S| = 2ℵ0, hence of continuum dimension.
16

Three readings. First, the two pieces have different cardinalities: torsion is countable,
the torsion-free part is a continuum, so “how big is the group” and “how much torsion
does it have” are two numbers and must be reported separately—the same remark closed
Section 4.4, and this is its structural version. Second, the splitting is not natural: injectivity guarantees a section, not a canonical one; any “choose a representative” procedure
uses choice, so the isomorphism cannot be written as a natural isomorphism. Third, the
theorem compresses Sections 4.3 and 4.4 into one sentence and shows that an isomorphism
criterion can only ask what determines each of the two pieces—and both are determined
by the prime set of d, which is the next section.
4.8
Isomorphism criterion: the prime set is an invariant
Theorem 4.6 splits G into two pieces, each determined by a simple function of d. The
question “when are the derived limits of two rank-one towers isomorphic” can then be
answered completely.
Corollary 4.7 (Isomorphism criterion). Let d, d′ ≥2. Then Zd/Z ∼= Zd′/Z if and only
if rad(d) = rad(d′), where rad denotes the set of prime divisors.
Proof. If the prime sets agree then {l : l ∤d} = {l : l ∤d′}, so by Proposition 4.2 the
torsion parts of the two pieces are isomorphic; the same prime set gives Zd ∼= Zd′ (take
inverse limits prime by prime and combine with the Chinese remainder theorem), so S is
the same and Zd/S ∼= Zd′/S′; by Theorem 4.6 both pieces are isomorphic, hence G ∼= G′.
Conversely, the torsion part of G determines on which primes torsion occurs, and torsion
occurs exactly in the directions l ∤d (Proposition 4.2), so rad(d) is read off from G.
Three readings. First, exponents are invisible: d = 2, 4, 8 give the same group, since
all three have prime set {2}; this is the group-level projection of the topological ring
isomorphism Z4 ∼= Z2. Second, composites are visible: Z6/Z and Z2/Z ⊕Z3/Z are not
isomorphic (Proposition 3.5), yet the latter is not the derived limit of any single rank-one
tower—it needs a two-coordinate tower (Section 7.1), so it is not a counterexample to
Corollary 4.7 but a sample of “quotient does not commute with direct sum”. Third, the
criterion decides only isomorphism: it gives neither the map nor “by how much”; those
two questions need the torsion multiplicities of Proposition 4.2 and the embedding offset
of Chapter 7.
4.9
A corner of the endomorphism ring
Section 4.6 gave the additive structure of G. This section gives one multiplicative fact,
to show that G is not analogous to a finitely generated module.
Proposition 4.8 (Endomorphism ring of a Prüfer group). For a prime p one has
End
 Z[1/p]/Z
 ∼= Zp.
Proof. This is a standard property of Prüfer groups (Fuchs, vol. 1, §106): an endomorphism of the Prüfer p-group is determined by the images of 1/pk, and the compatibility of
those images is exactly the expansion of a p-adic integer. It is quoted, not reproved.
17

Hence End(G) has an identifiable subring: for each p ∤d, projection onto the p-primary
part gives a ring homomorphism End(G) →Zp. Together these give
End(G) −→
Y
p∤d
Zp.
This map is surjective (each component is realised by “multiply by αp on the p-primary
part and by zero elsewhere”), so End(G) has Q
p∤d Zp as a quotient.
Three readings. First, multiplication by an integer corresponds to the element (m)p ∈
Q Zp, the same integer in every component; this is the smallest family of endomorphisms
in End(G). Second, Q
p∤d Zp is uncountable (cardinality 2ℵ0), so End(G) is uncountable,
consistent with G not being finitely generated: the endomorphism ring of a finitely
generated group is countable.
Third, the endomorphism ring of the torsion-free part
Q(2ℵ0) is a ring of 2ℵ0 × 2ℵ0 matrices over Q, which is larger. The true size of End(G)
is thus dominated by the torsion-free part; the Prüfer part only contributes countably
many p-adic directions.
Table 11: Endomorphism rings of the two pieces
Piece
Endomorphism ring
Cardinality
torsion L Z[1/p]/Z
Q
p∤d Zp
2ℵ0
torsion-free Q(2ℵ0 )
M2ℵ0 (Q)
2ℵ0
whole group
contains both
2ℵ0
The three rows have the same cardinality but different structure. Only the torsion
row is used here, because it is identifiable; the torsion-free row needs the axiom of choice
and linear algebra of continuum dimension, which is not developed here.
5
Supernatural Numbers: the Invariant of a Rank-One
Tower
5.1
Statement
Proposition 5.1 (Supernatural invariant). Let the layer multipliers of a rank-one
tower be dn ∈Z, with cumulative products Mn = Q
j<n dj (M0 = 1), exponents
ep = supn vp(Mn) ∈N ∪{∞}, supernatural number
s =
Y
p
pep,
and ˆ
Ms = lim
←−n Z/Mn. Then
(i) if |Mn| is unbounded, lim
←−
1 ∼= ˆ
Ms/Z;
(ii) if |Mn| is bounded, lim
←−
1 = 0;
(iii) if two rank-one towers give the same s, their derived limits are isomorphic.
18

Proof. (i) The layer map u 7→Mnu gives an isomorphism of the tower with the inclusion
tower (MnZ, ι) (step one of Theorem 3.1 applies verbatim). For the inclusion tower use
the layered sequence
0 →(MnZ, ι) →(Z, id) →(Z/Mn, projection) →0.
The left-hand limit is T MnZ, which vanishes when |Mn| is unbounded. The middle term
has limit Z and derived limit zero. The right-hand layer maps are surjective and the
layers finite, so the derived limit vanishes and the limit is lim
←−Z/Mn = ˆ
Ms. The six-term
sequence gives 0 →0 →Z →ˆ
Ms →lim
←−
1 →0, hence lim
←−
1 ∼= ˆ
Ms/Z.
(ii) If |Mn| is bounded, then since |dj| ≥1 the sequence |Mn| is non-decreasing and
Mn is eventually constant, say M. The tower is isomorphic to (MZ, ι). If M̸ = 0 the
layered sequence gives 0 →MZ →Z →Z/M →lim
←−
1(MZ) →0, whose right-hand maps
are surjective, so lim
←−
1(MZ) = 0. If M = 0 the tower is the zero tower and lim
←−
1 = 0.
(iii) s determines ˆ
Ms: prime by prime the inverse limit is Z/pep when ep is finite and
Zp when ep is infinite, and the Chinese remainder theorem gives ˆ
Ms = Q
p(Z/pep or Zp).
Hence s determines ˆ
Ms and therefore ˆ
Ms/Z.
5.2
Reading the supernatural number
The value of the proposition lies entirely in its reading: the two components of s read
the two pieces.
Table 12: What the components of s read
Component of s
What it reads
Example
support supp s = {p : ep > 0}
the torsion-free directions
d = 2: supp = {2}
{p : ep = ∞}
the source of non-zero lim
←−
1
d = 2: {2}
values of finite ep
no contribution to lim
←−
1
see below
The third row needs explanation. If ep is finite, say e, then Z/pe is finite and its
contribution to ˆ
Ms/Z is the image of Z/pe modulo Z; but Z →Z/pe is surjective, so the
image is zero. Hence finite exponents contribute nothing to lim
←−
1.
Table 13: Supernatural numbers and the resulting quotient
s
ˆ
Ms
ˆ
Ms/Z
Non-zero
2∞
Z2
Z2/Z
yes
3∞
Z3
Z3/Z
yes
2∞3∞
Z2 × Z3
(Z2 × Z3)/Z
yes
21
Z/2
0
no
2352
Z/8 × Z/25
0
no
s = 0
Z
0
no
In the six rows the first three have some ep = ∞and are non-zero; the last three have
all exponents finite or zero and vanish. This yields a compact criterion: the derived limit
of a rank-one tower is non-zero if and only if supn vp(Mn) = ∞for some prime p.
Is this equivalent to “|Mn| unbounded”?
If |Mn| is unbounded then some p has
unbounded vp(Mn) (otherwise every exponent is bounded, only finitely many primes have
positive exponent, and |Mn| is bounded). The converse is clear. So they are equivalent.
19

Table 14: Two equivalent formulations
Formulation
Strength
Equivalent to
non-vanishing
|Mn| unbounded
weak, only absolute values
equivalent in rank one
some p with vp(Mn) unbounded
strong, names the direction
equivalent and identifiable
The two rows show that the formulations agree in rank one, but the second names
the prime direction and is therefore better for a report.
5.3
Incompleteness: what the supernatural number cannot show
Proposition 5.1 asserts only “same s, isomorphic”. This section supplies the converse, and
the conclusion is a precise boundary.
Proposition 5.2 (The identifiable part). lim
←−
1 determines supp s and the set {p : ep = ∞}
completely; it does not determine the values of the finite ep.
Proof. First half: by Proposition 4.2 the torsion part of ˆ
Ms/Z is L
l:el=0 Z[1/l]/Z, whose
prime set is exactly the complement, so supp s is read from torsion. Non-vanishing gives
{p : ep = ∞}.
Second half: the counterexample is s = 21 versus s′ = 22. Here ˆ
Ms = Z/2 and ˆ
Ms′ =
Z/4; both images modulo Z vanish, so both derived limits vanish and are isomorphic.
Table 15: Which information about s is recoverable
Information in s
Determined by lim
←−
1
Reason
supp s
yes
complement of the torsion prime set
{p : ep = ∞}
yes
non-vanishing and p-adic structure
values of finite ep
no
s = 2 and s = 4 both give zero
The three rows separate complete from incomplete. This is the same fact as the separation theorem of Chapter 7 seen from the other side: the finite information dropped by
s produces no difference in group type, whereas a difference in the manner of embedding
produces a difference of one Z.
5.4
Reconciliation of the two routes
Chapters 3 and 4 take the route “layered sequence plus six-term sequence”; Chapter 5
takes the route “supernatural number plus completion”. Both give the same group for the
same tower. This section matches them step by step as a cross-check.
Take the power tower with d = 6.
First route: Theorem 3.1 gives lim
←−
1 T6 ∼= Z6/Z. Then Theorem 4.6 gives
Z6/Z ∼= Q(2ℵ0) ⊕
M
p̸=2,3
Z[1/p]/Z.
Second route: Proposition 5.1 gives s = 6∞= 2∞3∞and ˆ
Ms = Z6, hence lim
←−
1 ∼= Z6/Z.
To go further one must compute the structure of Z6/Z, which returns to Theorem 4.6.
The two routes therefore meet at Z6/Z, but carry different amounts of information
beyond the meeting point.
20

Table 16: What each route supplies
Route
Supplies
Does not supply
layered sequence
the group itself and the exact sequence
the internal decomposition
supernatural number
s and ˆ
Ms
the structure of the quotient
structure theorem
the two internal invariants
which tower gives the group
The third column shows that the three are complementary: the layered sequence gives
existence and exactness, the supernatural number gives parametrisation, the structure
theorem gives the position in a classification. None is complete alone.
Compare d = 2 and d = 4 once more. The first route gives Z2/Z and Z4/Z, which
look different; the second gives s = 2∞and s = 4∞, which also look different until one
notices that 4∞= Q 22∞= 2∞because ∞× 2 = ∞, so s is the same. The second route
therefore predicts the isomorphism at once, while the first needs Section 4.7 to see it.
Table 17: The same pair seen along three routes
Route
d = 2
d = 4
Same
layered sequence
Z2/Z
Z4/Z
not visible
supernatural number
2∞
4∞= 2∞
s equal
structure theorem
supp{2}
supp{2}
isomorphic
The difference between the three rows shows that which route “sees earlier” depends
on the question.
For “are the parameters equal” the supernatural number is fastest;
for “what is the internal decomposition” the structure theorem is most direct; for “why
non-zero” the layered sequence is cleanest.
This reconciliation also explains why the incompleteness of Section 5.3 is not a defect: the finite exponent information dropped by s produces no difference in group type
(Corollary 4.7). What is dropped is not useful information but redundancy.
6
Diagonal Towers and Jordan Blocks
6.1
The diagonal decomposition
Theorem 6.1 (Diagonal decomposition). Let the diagonal form of the tower be Mn =
diag(dn,1, . . . , dn,r). Then
1
lim
←−T ∼=
r
M
i=1
1
lim
←−T (i),
where T (i) is the rank-one tower of the i-th coordinate.
Proof. The diagonal tower is the direct sum of r rank-one towers, and the direct sum
splits in every layer (coordinate projections are layer maps); by Lemma 2.7 the direct
sum commutes with lim
←−
1.
Corollary 6.2 (Coordinate criterion). The i-th coordinate contributes zero if and only if
|dn,i| ∈{0, 1} for all sufficiently large n.
Proof. By Theorem 6.1 and Proposition 5.1(ii). If |dn,i| ∈{0, 1} then the cumulative
product of that coordinate is bounded, so its derived limit vanishes. Conversely, if |dn,i| ≥
2 infinitely often, then the p-adic exponent of the cumulative product is unbounded for
some p (only finitely many primes can divide the dn,i, so if every exponent were bounded
then |dn,i| would be bounded), so the coordinate is non-zero.
21

The criterion turns “which coordinate contributes” into a finite check coordinate by
coordinate: look at whether |dn,i| is eventually at most 1. Note that the 0 in {0, 1} cannot
be dropped—if some layer multiplier is 0, the tower is zero in that coordinate from then
on, the cumulative product stops growing, and the derived limit still vanishes. This has
the same effect as |d| = 1 but a different mechanism: freezing versus standing still.
Table 18: The eventual shape of a coordinate multiplier
Eventual shape of dn,i
lim
←−
1 of the
coordinate
Reason
eventually 1
0
cumulative product constant
eventually 0
0
the tower freezes to zero
some p-exponent unbounded̸
= 0
ˆ
Ms/Z̸ = 0
finitely many values different from ±1
0
cumulative product bounded
The four rows together say when one may stop early: as soon as a coordinate’s |d|
takes only finitely many values larger than 1, that coordinate may be struck from the
computation.
6.2
One block: the Jordan type
Theorem 6.3 (Jordan block). Let Mn = M n with M = ( 2 1
0 2 ). Then lim
←−J = 0 and
1
lim
←−J ∼= (Z2/Z)2.
Proof. Step one computes the limit. M n =
 2n n2n−1
0
2n

. Let x ∈ker δ, that is x0 = M nxn
for all n. The second coordinate gives x(2)
0
= 2nx(2)
n , so x(2)
0
is divisible by every 2n and
vanishes. Substituting back: 2nx(2)
n
= 0, and integers are torsion-free, so x(2)
n
= 0 for all
n. The first coordinate gives x(1)
0
= 2nx(1)
n + n2n−1x(2)
n
= 2nx(1)
n , so x(1)
0
is divisible by
every 2n and vanishes. Substituting back layer by layer gives xn = 0. Hence lim
←−J = 0.
Step two uses the layered sequence. Take the first axis E1 = Ze1; then Me1 = 2e1,
so (E1, M) ∼= T2. The quotient Z2/E1 ∼= Z carries the induced map ×2, so it is also T2.
Hence
0 →T2 →J →T2 →0.
Term by term: lim
←−T2 = 0 and lim
←−
1 T2 = Z2/Z by Theorem 3.1. The six-term sequence
gives 0 →0 →0 →lim
←−
1 J →Z2/Z →Z2/Z →0.
Step three fixes the splitting.
The right-hand lim
←−
1 T2 = Z2/Z is divisible (Corollary 4.5(ii)), and a divisible abelian group is an injective Z-module, so the short exact
sequence splits. Hence lim
←−
1 J ∼= (Z2/Z)2.
6.3
What the coupling changed
The Jordan block and the diagonal block diag(2, 2) both have derived limit (Z2/Z)2.
Their layer data agree as well: the image index is 4 in both cases and the Smith normal
form is diag(2, 2) in both. Has the coupling changed nothing at all?
It has changed one thing: the way the nilpotent part acts.
Write M = 2I+N with N = ( 0 1
0 0 ) and N 2 = 0. On the layers, Ne1 = 0 and Ne2 = e1.
On lim
←−
1, in the splitting basis of step one (the classes of e1 and e2), N induces
N∗(x, y) = (y, 0).
22

Hence the image is {(y, 0)} ∼= Z2/Z and the kernel is {(0, y)} ∼= Z2/Z. The nilpotent
part acts on lim
←−
1 as a shift: it maps the second Prüfer summand onto the first. This map
is neither zero nor an isomorphism.
Table 19: Group type versus nilpotent action
Tower
lim
←−
1
Action of N
Image
Kernel
diag(2, 2)
(Z2/Z)2
N = 0
0
all
Jordan (2, 1)
(Z2/Z)2
(x, y) 7→(y, 0)
one summand
one summand
The first two columns of the two rows agree and the last three differ. This shows
that “group type” and “nilpotent action” are two layers of information: the former is
determined by layer data (Corollary 6.4), the latter by the block structure, and the latter
cannot be read off from layer data.
6.4
Layer data determine the group type
Corollary 6.4 (Layer data determine the group type). If two towers have the same Smith
normal form in every layer, their derived limits are isomorphic.
Proof. The same Smith normal form gives layer-wise isomorphisms (between the same
pair of layers), so the two towers are isomorphic as towers and lim
←−
1 is naturally isomorphic.
This corollary settles the relation between “layer data” and “group type”: layer data
are complete up to group type but not up to the nilpotent action. The two rows of
Section 6.3 are the instances of the two levels.
6.5
A uniform form
Sections 6.1 and 6.2 each computed one block. This section gives a form covering both
and states the true boundary of the sentence “layer data determine the group type”.
Theorem 6.5 (Blocks of the form λI + N). Let M = λI + N with λ ∈Z, |λ| ≥2 and
N nilpotent (N m = 0). Then
lim
←−= 0,
1
lim
←−∼=
 Z|λ|/Z
r,
where r is the order of the matrix.
Proof. Induction on m.
For m = 1 we have N = 0 and M = λI, a diagonal block; Theorem 6.1 and
Theorem 3.1 give (Z|λ|/Z)r at once.
Assume the statement for m −1. Take the flag Vj = ker N j, so V0 = 0 and Vm =
V = Zr. Then NVj ⊆Vj−1, hence MVj ⊆Vj (since M = λI + N and N sends Vj into
Vj−1 ⊆Vj). Thus Vm−1 is an M-stable subtower.
Consider the layered short exact sequence
0 →Vm−1 →V →V/Vm−1 →0.
On the quotient V/Vm−1 the map N acts as zero (because N m = 0 gives NV ⊆Vm−1),
so M induces λ · id. The quotient tower is therefore T dim(V/Vm−1)
λ
, whose limit is 0 and
whose derived limit is (Z|λ|/Z)dim quot by Theorem 3.1.
23

On the subtower Vm−1 the nilpotency index of N is at most m−1, so by the induction
hypothesis its limit is 0 and its derived limit is (Z|λ|/Z)dim Vm−1.
The six-term sequence reads
0 →0 →lim
←−V →0 →(Zλ/Z)dim sub →
1
lim
←−V →(Zλ/Z)dim quot →0.
The two left-hand terms give lim
←−V = 0. The right-hand (Zλ/Z)dim quot is divisible, so the
short exact sequence splits and
1
lim
←−V ∼= (Zλ/Z)dim sub ⊕(Zλ/Z)dim quot = (Zλ/Z)r.
The theorem yields three corollaries.
Corollary 6.6. Theorem 6.1 is the case in which λ varies from coordinate to coordinate:
if M = diag(λ1, . . . , λr), the result is L
i Z|λi|/Z.
Corollary 6.7. Theorem 6.3 is the special case λ = 2, r = 2, N = ( 0 1
0 0 ).
Corollary 6.8 (Layer data are not necessary). The Jordan block ( 2 1
0 2 ) and the diagonal
block diag(2, 2) have different Smith normal forms (diag(1, 4) versus diag(2, 2)), yet their
derived limits are isomorphic.
Corollary 6.8 is a necessary clarification of Corollary 6.4: the latter says “same Smith
form implies isomorphic”, a sufficient condition; the former says the converse fails. The
sentence “layer data determine the group type” must therefore be read as “layer data
suffice to determine it, but are not the only data that do”—the true determining quantity
is the multiset of eigenvalue multiplicities.
Table 20: Which data determine the derived limit
Data
Determines lim
←−
1
Reason
Smith normal form
yes (sufficient)
Corollary 6.4
eigenvalue multiplicity multiset
yes, and coarser
Theorem 6.5
image index sequence
not enough to separate Jordan from diagonal
both have the same index
The third row needs comment: the image indices of the Jordan and diagonal towers
are both |λ|rn, hence equal, so the index sequence cannot separate them; but their derived
limits agree, so the failure to separate is harmless here. What really needs the index is
“whether some coordinate freezes” (Corollary 6.2), and that is decided by whether dn,i is
0.
6.6
An unproved conjecture
Theorem 6.5 covers only the case in which all eigenvalues are the same integer. For a
general integer matrix no proof is offered here, only a testable conjecture.
Conjecture 6.9. Let M ∈Mr(Z) have characteristic polynomial splitting completely
over Z as Q(x −λi), with |λi| ≥1. Then
1
lim
←−TM ∼=
M
i:|λi|≥2
Z|λi|/Z,
that is, every eigenvalue of absolute value at least 2 contributes one Prüfer summand,
and eigenvalues of absolute value 1 contribute none.
24

Three pieces of evidence support the conjecture. First, Theorem 6.5 is the case in
which all λi coincide. Second, Theorem 6.1 is the case in which M is diagonalisable.
Third, if some λi = 0 the corresponding direction freezes (Corollary 6.2) and contributes
nothing, consistent with “only |λi| ≥2 contributes”.
There is also one piece of evidence in the opposite direction: if λi = −2, then M is not
a pure dilation on the real vector space but a dilation composed with a flip, yet its p-adic
exponent grows as for λi = 2, so it should contribute the same Prüfer group—consistent
with the absolute value in the statement.
Conjecture 6.9 is not proved here. It is stated because it marks the boundary of
Theorem 6.5: not “the theorem extends naturally to wider hypotheses” but “under the
hypothesis that the characteristic polynomial splits there is a precise candidate formula,
while the general case (non-diagonalisable with distinct eigenvalues) is untouched”.
7
The Separation Theorem: the Embedding Offset is a
Group
7.1
Why a definition is needed
Chapter 6 gave a sufficient condition: equal layer data imply equal group type (Corollary 6.4). Sufficient is not necessary, and two towers with the same group type need not
have the same layer data. The question to ask is the converse one: when are the derived
limits of two towers non-isomorphic?
Two towers deserve comparison.
A: layers Z2, layer maps diag(6N, 1) with N = n(n + 1)/2;
B: layers Z2, layer maps diag(2N, 3N) with the same N.
By Theorem 6.1, the derived limit of A is Z6/Z (the second coordinate contributes
nothing), and that of B is Z2/Z ⊕Z3/Z. By Proposition 3.5 the two are not isomorphic:
the torsion at l = 5 has multiplicity one versus two.
Now look at the completions. For A the first coordinate gives lim
←−Z/6N = Z6 and the
second gives lim
←−Z/1 = 0, so ˆAA = Z6. For B the two coordinates give Z2 and Z3, so
ˆAB = Z2 × Z3. By the Chinese remainder theorem ˆAA ∼= ˆAB.
Hence the two towers have isomorphic completions, the same number of layers and
the same number of coordinates, while their derived limits are not isomorphic. Only one
thing differs: where the integers sit inside the completion. This section gives that thing
a name and a definition.
7.2
Completion description of a tower of rank r
The definition needs a lemma underneath it.
Lemma 7.1 (Completion description in rank r). Let the layers of the tower be Zr with
layer maps Mn = diag(mn,1, . . . , mn,r), each |mn,i| either tending to infinity or identically
1. Write
ˆAi = lim
←−
n
Z/mn,i,
ˆA =
rY
i=1
ˆAi,
25

where ˆAi = lim
←−Z/1 = 0 when mn,i is identically 1. Then lim
←−T = 0 and
1
lim
←−T ∼= ˆA/Zr,
where Zr embeds by coordinate-independent integers: ι(m1, . . . , mr) = (m1, . . . , mr), the
component of a degenerate coordinate being 0.
Proof. The tower is a direct sum of r rank-one towers and the direct sum splits in every
layer (coordinate projections), so by Lemma 2.7 both limits commute with the direct
sum.
The i-th coordinate tower has limit 0 and derived limit ˆAi/Z by Theorem 3.1
and its r-dimensional rewriting ( ˆAi = 0 giving the zero group). The direct sum gives
lim
←−
1 = L ˆAi/Z = (Q ˆAi)/Zr, and the limit is 0 coordinate by coordinate.
In this lemma “Zr” is coordinate-independent, not diagonal. That distinction is the
whole content of Chapter 7 and deserves an example.
Take B:
ˆA = Z2 × Z3. A diagonal embedding would give (Z2 × Z3)/ diag ∼= Z6/Z;
a coordinate-independent embedding gives (Z2 × Z3)/Z2 ∼= Z2/Z ⊕Z3/Z. The two are
not isomorphic (Proposition 3.5). The correct one is coordinate-independent, because
the construction of δ is coordinate by coordinate: coker δ is the direct sum of the coordinate cokernels, and the quotient in each coordinate is taken modulo the integers of that
coordinate.
Table 21: Two embeddings of the integers
Embedding
Image
Quotient
Equals lim
←−
1 B
diagonal
{(m, m)}
Z6/Z
no
coordinate-independent
Z × Z
Z2/Z ⊕Z3/Z
yes
The difference between the two rows is of the same kind as the miscalculation of
Section 4.2: reading “integers” as “one integer” instead of “one integer per coordinate”.
7.3
The definition
Definition 7.2 (Embedding offset). Let two towers A, B have the same number r of
coordinates and isomorphic completions ˆAA ∼= ˆAB (written φ), and let ιA : Zr →ˆAA,
ιB : Zr →ˆAB be the coordinate-independent embeddings of Lemma 7.1. Define
Off(A, B) =
 ιB(Zr) + φ ιA(Zr)

ιB(Zr).
An equivalent writing is
Off(A, B) ∼= φ ιA(Zr)
 φ ιA(Zr) ∩ιB(Zr)

.
The two are isomorphic by the second isomorphism theorem.
Three remarks. First, the offset depends on φ; in the example of this paper (Z6 and
Z2 ×Z3) the Chinese remainder isomorphism is unique up to the sign of each component,
so the offset is unique up to sign. Second, it is not symmetric in A and B; exchanging
them gives “the slack in the other direction”, in general not isomorphic. Third, it may
vanish: if φιA ⊆ιB then the offset is zero and the two derived limits are isomorphic.
26

7.4
The main theorem
Theorem 7.3 (Separation). Under the hypotheses of Definition 7.2 there is an exact
sequence
0 →Off(A, B) →
1
lim
←−A →
1
lim
←−B →0,
that is, Off(A, B) ∼= ker(lim
←−
1 A →lim
←−
1 B).
Proof. By Lemma 7.1, lim
←−
1 A = ˆAA/ιA(Zr) and lim
←−
1 B = ˆAB/ιB(Zr). The map ψ is
induced by φ:
ψ
 x + ιA(Zr)

= φ(x) + ιB(Zr).
It is well defined: if x′ −x ∈ιA(Zr) then φ(x′) −φ(x) ∈φιA(Zr) ⊆ιB(Zr) + φιA(Zr).
Compute the kernel. x + ιA(Zr) ∈ker ψ if and only if φ(x) ∈ιB(Zr), that is x ∈
φ−1(ιB(Zr)). Hence
ker ψ = φ−1 ιB(Zr)

ιA(Zr) ∼= ιB(Zr)
 ιB(Zr) ∩φιA(Zr)

,
which is isomorphic to the second writing of Definition 7.2 (exchange the roles of the two
subgroups; the quotients are isomorphic).
Compute the cokernel. ψ is surjective if and only if ˆAB = ιB(Zr) + φιA(Zr); in the
example of Section 7.5 this holds, as shown there.
Theorem 7.3 turns “offset” from an adjective into a group: it is the kernel of the
map between the derived limits. Hence “the derived limits of the two towers are not
isomorphic” is equivalent to “the offset is non-zero”, and “how large is the offset” has an
exact answer.
7.5
The computation: one copy of the integers
Return to the two towers of Section 7.1.
Step one, completions.
ˆAA = Z6 × 0 = Z6 (the second coordinate has m ≡1, so
lim
←−Z/1 = 0); ˆAB = Z2 × Z3. Take φ to be the Chinese remainder isomorphism.
Step two, embeddings. ιA : Z2 →Z6, (m1, m2) 7→m1 (the second coordinate goes to
0). ιB : Z2 →Z2 × Z3, (m1, m2) 7→(m1, m2).
Step three, carry the image of A into B. φιA : Z2 →Z2 × Z3, (m1, m2) 7→(m1 mod
2∞, m1 mod 3∞) = (m1, m1).
Step four, compute the offset.
ιB(Z2) + φιA(Z2) = {(α, β) ∈Z2 × Z3 : α −β ∈Z},
because ιB gives all (m1, m2), and adding the diagonal (m, m) makes the difference α −β
adjustable to any integer while no longer admitting a non-integral difference.
Step five, the quotient. Off = {(α, β) : α −β ∈Z}/Z2, and the map (α, β) 7→α −β
gives an isomorphism Off ∼= Z.
Hence
0 →Z →Z6/Z →(Z2 × Z3)/Z2 →0.
The kernel is one Z. This agrees with the direct computation: the “integer slack” by
which Z6/Z exceeds Z2/Z ⊕Z3/Z is exactly one Z.
27

Table 22: The two towers side by side
Quantity
A
B
completion
Z6
Z2 × Z3
isomorphic by CRT
embedding
m1 (second coordinate 0)
(m1, m2)
not the same
lim
←−
1
Z6/Z
Z2/Z ⊕Z3/Z
not isomorphic
offset
—
Z
the difference
The four rows give the whole table. “Not isomorphic” in the third row and “offset is
Z” in the fourth are two ways of saying the same thing.
A hand-check. The elements of Off are classes of (α, β) modulo Z2, and the class of
(α, β) is determined by the difference α −β: equal differences mean the two points differ
by (m, m) ∈Z2. Hence a generator is [(1, 0)] (difference 1), also writable [(0, −1)]; the two
differ by (1, 1) ∈Z2 and are the same class. The element to be careful about is (1, −1):
its difference is 2, equal to 2[(1, 0)], so it generates only 2Z and is not a generator; while
(1, 1) has difference 0 and is the zero class in Off. The phrase “explicit generator” of the
abstract refers to the [(1, 0)] fixed here.
Table 23: Classes in the offset
Writing
Same class
Explanation
(1, 0)
yes
difference 1
(0, −1)
yes
difference −1
(1, −1)
yes
difference 2, equals 2 · [(1, 0)]
(1, 1)
no
difference 0 and (1, 1) ∈φιA(Z2), zero in the quotient
The last row must be computed rather than asserted: (1, 1) ∈φιA(Z2), and the
numerator of Off is ιB + φιA modulo ιB, so (1, 1) lies in the part that is divided out; its
class is zero, not a generator.
Table 24: The difference coordinate is injective
Element
Difference
α −β
Class in Off
(1, 0)
1
generator
(0, 1)
−1
negative generator
(1, 1)
0
zero
(2, 0)
2
twice the generator
The four rows are one table saying that the difference coordinate is injective into Z
on Off, hence Off ∼= Z.
28

Z2
Z3
• the lattice Z × Z, the coordinate-independent embedding
−the diagonal {(m, m)}, which would give Z6/Z
• the class of (1, 0): α −β = 1, a generator
• the class of (2, 0): difference 2, twice the generator
Off ∼
= Z
Z6/Z
Z2/Z ⊕Z3/Z
0
inclusion of
the kernel
quotient by
ιB + φιA
0
the offset measures the slack
left by the embedding
Figure 2: The offset of the two towers A = diag(6N, 1) and B = diag(2N, 3N). Left: inside
ˆA = Z2 × Z3 the blue lattice Z × Z is the coordinate-independent embedding and the dashed
crimson line is the diagonal; the point (1, 0) has difference 1 and generates the offset, while (2, 0)
has difference 2 and generates only twice it. Right: the resulting exact sequence, in which the
offset is the kernel.
7.6
Two levels
Reading Chapters 6 and 7 together gives a two-level picture.
The first level is layer data: the index of each layer, the quotient groups, the Smith
normal form, the p-adic truncations.
This level suffices to determine the group type
(Corollary 6.4) but is not necessary (Corollary 6.8: Jordan and diagonal have different
Smith forms and the same group type).
The second level is completion plus embedding: ˆA and ι(Zr). This level determines
lim
←−
1 itself (Lemma 7.1) and displays the difference between two towers as a group (Theorem 7.3).
The level missing in between is this: can layer data yield ˆA and ι(Zr)? In rank one
they can (Proposition 5.1(iii)); in rank two they cannot (the two towers of Section 7.1
have the same number of layers, isomorphic ˆA and different embeddings). That is the
precise meaning of “layer data are incomplete”: the missing item is exactly the embedding
position, and it is written in no layer.
Table 25: Three levels of information
Level
Contains
Determines
layer data
indices, quotients, Smith form, p-adic
truncations
the group type (sufficient, Corollary 6.4)
completion plus embedding
ˆ
A, ι(Zr)
lim
←−
1 itself (Lemma 7.1, Theorem 7.3)
nilpotent block structure
the action of N
the shift on lim
←−
1 (Section 6.3)
The third column of the three rows does not overlap, which shows that these are three
levels and not three descriptions of one level. Compressing them into one yields “layer
data determine everything”, which Section 7.1 refutes.
29

7.7
Functoriality of the offset
Definition 7.2 depends on the choice of φ. This section says in what sense it is well
defined.
Proposition 7.4 (Invariance under tower isomorphism). Let A′ be isomorphic to A
as a tower, by an isomorphism preserving the coordinate-independent embedding. Then
Off(A′, B) ∼= Off(A, B).
Proof. A tower isomorphism gives ˆAA′ ∼= ˆAA and carries ιA′(Zr) onto ιA(Zr). Substituting
into the second writing of Definition 7.2, the images of numerator and denominator are
unchanged and the quotient is unchanged.
Proposition 7.5 (Zero offset criterion). Assume the hypotheses of Theorem 7.3 and let
ψ be the map constructed there. Then Off(A, B) = 0 if and only if ψ is an isomorphism,
that is, if and only if lim
←−
1 A ∼= lim
←−
1 B through ψ.
Proof. From the exact sequence 0 →Off →lim
←−
1 A
ψ−→lim
←−
1 B →0: if Off = 0 then ψ is
injective, and ψ is surjective by step four of Section 7.5 ( ˆAB = ιB + φιA); hence ψ is an
isomorphism. Conversely, if ψ is an isomorphism its kernel is zero, so Off = 0.
Proposition 7.5 turns the offset from “the size of the difference” into “the criterion for
a difference”: zero offset is equivalent to the two groups being isomorphic. The question
at the end of Chapter 6 (“can layer data agree while the derived limits differ”) then has
a precise answer: they can, and the criterion is a non-zero offset.
Table 26: Three shapes of the offset
Situation
Offset
Relation of the derived limits
φιA ⊆ιB
0
isomorphic
the two images cross
Z or a finite group
not isomorphic
the two images meet in zero
ιA(Zr)
differ by all of Zr
The three rows give the three shapes; the example of Section 7.5 falls in the second.
7.8
Relation to shape theory
The criterion of this section is easily confused with shape theory, and the two should be
kept apart.
Shape theory studies pro-isomorphisms of inverse systems: two systems have the same
shape if there is a homotopy-commutative diagram between cofinal subsystems. A basic
fact is that a cofinal subsystem does not change the shape (Mardešić–Segal).
The lim
←−
1 of this paper is also cofinal-invariant (Proposition 3.7). One may then ask
whether lim
←−
1 is a shape invariant. The answer is “yes, but incomplete”.
Proposition 7.6. If two towers are pro-isomorphic then their lim
←−
1 are isomorphic. The
converse fails.
Proof. The first half is the functoriality of derived functors (Mac Lane, Chapter IX). For
the second, the counterexample is T2 and T4. Both have lim
←−
1 ∼= Z2/Z (Corollary 4.7: the
prime sets are both {2}; and Z4 ∼= Z2, so the completions agree), hence isomorphic derived
limits; but their layer index sequences are 2n and 4n, and no layer isomorphism between
30

cofinal subsystems exists (2nj = 4mj requires nj = 2mj for all j, which prevents both
index sets from being cofinal and aligned), so they are not pro-isomorphic. One common
confusion must be avoided here: Z2/Z is not the 2-primary Prüfer group Z[1/2]/Z—the
torsion of the former lies in the directions l̸ = 2 (Proposition 4.2), the latter is purely
2-torsion, and their cardinalities differ (continuum versus countable).
Table 27: Shape and the derived limit
Relation
Holds
Reason
pro-isomorphic ⇒lim
←−
1 isomorphic
yes
derived functors
lim
←−
1 isomorphic ⇒pro-isomorphic
no
T2 versus T4
The asymmetry of the two rows shows that lim
←−
1 is a quotient of shape: it maps proisomorphism classes to isomorphism classes, but the map is not injective. Hence “using
lim
←−
1 to decide shape” is wrong, while “using shape to decide lim
←−
1” is right.
The counterexample T2 versus T4 deserves a separate note: it is simultaneously the
witness for “exponents are invisible” (Corollary 4.7) and for “lim
←−
1 is coarser than shape”
(Proposition 7.6). One example serving two conclusions shows that the two are two sides
of one fact—exponents do not affect lim
←−
1 precisely because lim
←−
1 cannot see “how fast a
subsequence is chosen”, while shape can.
7.9
Three limits of the offset
Limit one: the offset is defined only when the completions are isomorphic. If ˆAA ≇ˆAB
then φ does not exist; one falls back on Section 4.8 and compares the prime sets of the
coordinates.
Limit two: the offset depends on φ. If Aut( ˆA) is non-trivial, different φ give different
offsets. In the example of this paper the Chinese remainder isomorphism is unique up to
sign, so the offset is unique up to sign. In general Proposition 7.5 should be rewritten as
“there exists φ making the offset zero if and only if the groups are isomorphic”.
Limit three: the offset gives the kernel, not a “classification distance”. Theorem 7.3
only connects the two groups through Off; if Off = Zk it says “the integer slack differs by
k”, not “how far apart the two groups are in a classification”. The latter returns to the
two invariants of Theorem 4.6.
Table 28: The three limits and their substitutes
Limit
Manifestation
Substitute
completions not isomorphic
φ does not exist
compare prime sets (Section 4.8)
Aut( ˆ
A) non-trivial
offset depends on φ
report per φ, or fix φ
gives only the kernel
no classification distance
return to the structure theorem (Theorem 4.6)
The three rows give an order of use: first check whether ˆA is isomorphic, then fix φ,
then compute the kernel by the offset; for a classification, go directly to Theorem 4.6.
8
Boundaries
This section lists six boundaries. They follow one discipline: write “beyond this point the
method gives no conclusion”, never “the result extends naturally”.
31

One: d must be an integer. If d = p/q is rational, the layers are still Z but the
multipliers are not integers and the layer maps are no longer group homomorphisms
(unless q = 1). All conclusions are therefore confined to integer multipliers.
Two: the layers of a rank-one tower must be Z. If the layers are Zr the rank-one
hypothesis fails, and
ˆ
Ms in Proposition 5.1 must be replaced by a completion over a
matrix ring, which is not done here.
Three: only two-coordinate diagonal towers and one 2×2 block have been computed.
Diagonal towers with r ≥3 follow at once from Theorem 6.1, but mixed blocks (with
both a diagonal part and a non-trivial Jordan part) have no general criterion here.
Four: the layer maps must be multiplication by a fixed matrix. If the layer maps vary
(if Mn is not a power of a single M), the supernatural number of Proposition 5.1 is still
available (it uses only the cumulative products), but the decompositions of Theorems 6.1
and 6.3 fail, because the coordinates are no longer stable.
Five: the isomorphism φ of completions is unique in both examples. If the automorphism group of ˆA is non-trivial the offset depends on the choice of φ, and Theorem 7.3
must be restated as “one offset per φ”.
Six: “divisible” here means divisible as a Z-module, not “every element has a unique
n-th root”. A divisible group may have several n-th roots (in a Prüfer group every element
has n roots of order n); uniqueness needs torsion-freeness, and G has torsion.
9
Conclusion
Five sentences.
First, the derived limit of a rank-one tower is an identifiable group, Zd/Z: nonzero, divisible, not finitely generated, with a hand-checkable explicit non-zero element
[1/(d + 1)]. Every step of this conclusion can be checked independently and depends on
no unproved lemma.
Second, the module structure of that group has two pieces: torsion is a Prüfer direct
sum along the directions coprime to d (countable), the torsion-free part is a Q-vector space
of continuum dimension. The two must be reported separately, because their cardinalities
differ.
Third, the criterion for the module structure is the invertibility of d: ×d and ×p
with p | d are automorphisms, ×l with l ∤d is not.
The criterion pins the phrase
“Z[1/d]-module” in its correct place and excludes the false generalisation “every integer
is invertible”.
Fourth, the difference between two towers can be measured exactly: it is the kernel
of the map between their derived limits, one Z in the example of this paper. The measurement presupposes a definition (the embedding offset), and the definition presupposes
treating “completion” and “embedding” as two independent pieces of data—precisely the
piece that layer data lack.
Fifth, the group type of a rank-one tower is given in full by two quantities: the prime
set of the torsion part and the dimension of the torsion-free part (Theorem 4.6). Hence
“are they isomorphic” has a complete criterion (Corollary 4.7), while “by how much do
they differ” is left to Chapter 7 (Theorem 7.3). The two questions belong to two scales:
classification, and the slack between two embeddings inside one completion.
32

The Ledger and Consistency Checks
The ledger is ordered as the text. Labels take only the three values proved, measured,
programme. The number of rows of Table 29 equals the number of numbered theorems,
propositions, lemmas, corollaries, conjectures, problems and observations in the text; any
entry present in the ledger but absent from the text, or conversely, counts as a defect.
Table 29: The ledger
Statement
Content (abridged)
Label
Section
Lemma 2.1
presentation of lim
←−
1 by generators and relations
proved
2.2
Lemma 2.2
layered six-term sequence
proved
2.2
Lemma 2.3
finite layers stabilise; lim
←−
1 = 0
proved
2.2
Lemma 2.4
direct sums and cofinality
proved
2.2
Theorem 3.1
lim
←−Td = 0, lim
←−
1 Td ∼
= Zd/Z
proved
3.1
Theorem 3.2
truncated series, congruence, non-integrality
proved
3.2
Reading 3.3
the column for d = 2
measured
3.3
Counterexample 3.4
positive truncation diverges
proved
3.4
Proposition 3.5
Zd/Z ≇Za/Z ⊕Zb/Z
proved
3.5
Corollary 3.6
single prime factor: no multiplicity discriminant
proved
3.5
Proposition 3.7
cofinal invariance
proved
3.6
Observation 3.8
asymmetry of the quantifiers
measured
3.6
Proposition 3.9
exclusion of the two limits in rank one
proved
3.8
Proposition 4.1
×d is an automorphism
proved
4.1
Proposition 4.2
the torsion subgroup
proved
4.3
Reading 4.3
torsion prime sets for d = 2, 3, 6
measured
4.3
Theorem 4.4
the torsion-free part is Zd/S
proved
4.4
Corollary 4.5
the four properties of G
proved
4.5
Theorem 4.7
structure decomposition
proved
4.7
Corollary 4.8
isomorphism criterion by prime set
proved
4.8
Proposition 4.9
End(Z[1/p]/Z) ∼
= Zp
proved
4.9
Proposition 5.1
the supernatural invariant
proved
5.1
Proposition 5.2
the identifiable part of s
proved
5.3
Theorem 6.1
diagonal decomposition
proved
6.1
Corollary 6.2
coordinate criterion
proved
6.1
Theorem 6.3
the Jordan block
proved
6.2
Corollary 6.4
layer data determine the group type
proved
6.4
Theorem 6.5
blocks λI + N
proved
6.5
Corollary 6.6
diagonal case of Theorem 6.5
proved
6.5
Corollary 6.7
Jordan case of Theorem 6.5
proved
6.5
Corollary 6.8
layer data are not necessary
proved
6.5
Conjecture 6.9
general integer matrix
programme
6.6
Lemma 7.1
completion description in rank r
proved
7.2
Theorem 7.3
separation: the offset is the kernel
proved
7.4
Proposition 7.4
invariance under tower isomorphism
proved
7.7
Proposition 7.5
zero offset criterion
proved
7.7
Proposition 7.6
pro-isomorphism implies isomorphic lim
←−
1
proved
7.8
Table 30: Consistency checks
Check
Method
Criterion
Result
terminology
search for the proper names
each defined once, or in Appendix C
pass
labels
extract the trailing label of each
numbered statement
exactly one label family each
pass
scope lines
compare each statement with the line
after it
every statement has a kept-meaning
and misreading line
pass
ledger coverage
count statements, compare with the
rows of Table 29
the two numbers agree
pass
reference
reachability
extract references to appendices
each has a matching entry
pass
forbidden
phrasing
search for theorem-like statements
without a label
zero hits
pass
Table 31: Recomputation files
File
Content
First twelve of SHA256
recheck-B2.py
recomputation script
5ecf93e6fd1c
readings-B2.csv
ledger of readings
607742774010
33

Table 29 has 37 rows: 35 proved, 1 measured, 1 programme. The six items of the
consistency table were checked item by item on the final file; the result column says pass
or fail, never a degree. The two files of the third table accompany the manuscript, are
pure standard-library implementations, and print ALL PASS on the last line when they
pass.
Falsifications and Corrections
Each entry is one row, ordered as original idea, mode of refutation, where the asset went.
Only ideas actually refuted or narrowed are registered; conclusions that survived are not
listed.
Original idea: the derived limit of a rank-one tower is characterised by its torsion,
so empty torsion means a vanishing derived limit. Refutation: combining Theorems 3.1
and 4.4, beyond the torsion subgroup there is a divisible torsion-free part of continuum
cardinality, so the group can be non-zero with empty torsion.
Asset: the dichotomy
“torsion or zero” was rewritten as the pair “torsion plus divisible torsion-free part”, in the
module-structure section of Chapter 4.
Original idea: a positive truncation column suffices as a witness for a non-zero class.
Refutation: the counterexample of Section 3.4 shows that positive truncation diverges
d-adically and its class vanishes in the limit; the witness needs alternating signs. Asset:
the truncated power series was adopted instead, and the counterexample registered in
Appendix B.
Original idea: the prime factorisation of d splits Zd/Z as a direct sum, so that lim
←−
1
reads the factor structure of d. Refutation: Proposition 3.5 shows that Z6/Z and Z2/Z⊕
Z3/Z are not isomorphic; the splitting holds only at the level of Zd and fails past the
quotient. Asset: “the factorisation is readable” was narrowed to “the factorisation holds
only at the Chinese-remainder level”, written into Section 3.5.
Remark.
The translation of this article was done by Deepseek, and the mathematical
modeling and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger to find more open questions.
Comments and discussion are welcome!
References
[1] Milnor, John. 1968. “Infinite Cyclic Coverings.” In Conference on the Topology of
Manifolds, 115–133. Boston: Prindle, Weber & Schmidt.
[2] Mardešić, Sibe, and Jack Segal. 1982. Shape Theory: The Inverse System Approach.
Amsterdam: North-Holland.
[3] Verdier, Jean-Louis. 1972. “Pro-catégories.” In SGA 4 II, Lecture Notes in Mathematics 270, 196–208. Berlin: Springer.
[4] Mitchell, Barry. 1976. “The Cohomological Dimension of Inverse Limits.” Journal of
Pure and Applied Algebra 8: 1–8.
34

[5] Roos, Jan-Erik. 1961. “Sur les foncteurs dérivés de lim. Applications.” Comptes
Rendus de l’Académie des Sciences, Paris 252: 3702–3704.
[6] Bousfield, Aldridge K., and Daniel M. Kan. 1972. Homotopy Limits, Completions
and Localizations. Lecture Notes in Mathematics 304. Berlin: Springer.
[7] Mac Lane, Saunders. 1998. Categories for the Working Mathematician. 2nd ed.
Graduate Texts in Mathematics 5. New York: Springer.
[8] Serre, Jean-Pierre. 1962. Corps Locaux. Paris: Hermann. English translation: Local
Fields, Graduate Texts in Mathematics 67. New York: Springer, 1979.
[9] Fuchs, László. 1970. Infinite Abelian Groups. Vol. 1. New York: Academic Press.
[10] Hilton, Peter J., and Urs Stammbach. 1997. A Course in Homological Algebra. 2nd
ed. Graduate Texts in Mathematics 4. New York: Springer.
[11] Jensen, Christian U. 1972. Les foncteurs dérivés de lim et leurs applications en
théorie des modules. Lecture Notes in Mathematics 254. Berlin: Springer.
[12] Eilenberg, Samuel, and Norman Steenrod. 1952. Foundations of Algebraic Topology.
Princeton: Princeton University Press.
[13] Ribes, Luis, and Pavel Zalesskii. 2010. Profinite Groups. 2nd ed. Ergebnisse der
Mathematik 40. Berlin: Springer.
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
[17] Zhou, Changzheng, and Zhou Ziqing. 2026. “Filtered Geometric Compactness D:
The Vanishing Boundary for Torsion Growth and the Free–Torsion Decomposition
of Mixed Towers.” Zenodo. https://doi.org/10.5281/zenodo.24616096.
[18] Zhou, Changzheng, and Zhou Ziqing. 2026. “Filtered Geometric Compactness E,
Final Volume: The Completion Cokernel Paradigm and the Reduction of Effective
Betti Bounds.” Zenodo. https://doi.org/10.5281/zenodo.24616704.
35

Appendix A. Machine-Check Protocol
This appendix lists the machine-checkable items of the text in a uniform format. Each
gives an input domain, a predicate, a pass criterion, a cost bound, and at least two inputs
that must be rejected. All items were actually run while the paper was being written;
the conventions are in Appendix E.
A.1 Congruence.
Domain:
d ∈{2, 3, 4, 5, 6, 7}, k ≤12.
Predicate:
(d +
1) P
j<k(−d)j ≡1 (mod dk).
Criterion: all true.
Cost: at most 6 × 12 big-integer
multiplications, milliseconds on one machine.
Rejected inputs:
writing the sign as
positive (P dj) must be rejected, since for k = 2, (d + 1)(1 + d) = 1 + 2d + d2̸ ≡1
(mod d2); writing the modulus as dk−1 must be rejected, since for k = 1 the modulus is
1 and the predicate degenerates to a tautology.
A.2 Non-integrality. Domain: d ∈{2, . . . , 7}, candidate integers m ∈[−2×105, 2×
105], level bound k ≤13. Predicate: there is k ≤13 with m̸ ≡ak (mod dk). Criterion:
for every d and every m such a k exists; all true (2,400,006 pairs run; the maximal level
per d is given in the measurement line of Observation 3.8). Cost: 6×400001×13 modular
reductions. Rejected inputs: the bound k ≤12 must be rejected, since m = a12 passes
the first twelve levels; restricting to m ≥0 must be rejected, since ak alternates in sign
and positive candidates do not cover. This check shows only that the window has no
exception, and cannot replace item (iii) of Theorem 3.2: for any fixed bound K, m = aK
fails level K + 1.
A.3 Automorphisms.
Domain: d ∈{2, . . . , 7}, α ranging over the first twelve
digits of the d-adic expansion (d12 elements; complete enumeration for d ≤3, a random
sample of 105 for d ≥4). Predicate: there is m ∈{0, . . . , d −1} making the expansion of
(α + m)/d an integer vector, with d · [(α + m)/d] = [α]. Criterion: all hold. Cost: d12 or
105 vector operations. Rejected inputs: β = α/d without m must be rejected, since for
α = 1 the first digit of β is 1/d /∈Z; a constant m (say m = 0 always) must be rejected,
since it fails at α = 1.
A.4 Torsion primes. Domain: d ∈{2, . . . , 12}, primes l ≤97. Predicate: the
l-primary part is non-zero if and only if l ∤d. Criterion: all hold. Cost: π(97) × 11
decisions. Rejected inputs: the criterion “non-zero exactly when l | d” must be rejected,
since for d = 6, l = 2 the 2-primary part is zero; the bound l ≤2 must be rejected, since
for d = 2 only l = 2 is tested and everything is zero, so no non-zero item is seen.
A.5 Coordinate criterion.
Domain:
r ≤3, each coordinate multiplier in
{0, ±1, ±2, ±3, ±4, ±5}, n ≤20 (random 104 tuples).
Predicate: the coordinate has
lim
←−
1 = 0 if and only if |dn,i| ≤1 for all n ≥N. Criterion: all hold. Cost: 104 × 3 × 20
multiply-adds. Rejected inputs: “dn,i = 1 eventually” must be rejected, since eventual 0
also gives lim
←−
1 = 0; N = 0 (deciding from the start) must be rejected, since early large
multipliers do not affect eventual boundedness.
A.6 Offset. Domain: A = diag(6n, 1), B = diag(2n, 3n), n ≤6. Predicate: the
kernel (Z ⊕Z)/ diag(Z) is generated by [(1, 0)] and is Z; equivalently, the class of (α, β)
is determined by the difference α −β. Criterion: a generator exists, has infinite order,
and the quotient is torsion-free. Cost: integer arithmetic over 6 layers and 2 coordinates.
Rejected inputs: the generator (1, −1) must be rejected, since its difference is 2 and it
generates only 2Z; the generator (1, 1) must be rejected, since (1, 1) ∈diag(Z) is zero in
the quotient.
36

Appendix B. List of Counterexamples
B1 Positive truncation. bk = P
j<k dj diverges d-adically (Counterexample 3.4).
B2 Passing 1/(1 −d) off as 1/(d + 1). 1/(1 −d) ∈Zd is non-integral and its class is
non-zero, but it differs from [1/(d + 1)]. Passing one off as the other fails the congruence
check: at k = 1 both are 1 modulo d; at k = 2 the first is 1 + d and the second 1 −d,
differing by 2d̸ ≡0 (mod d2).
B3 β = α/d. See Section 4.2; it fails when d ∤α.
B4 Computing lim
←−(Z/d, 0) as Z/d. It fails by writing compatibility as xn = ρ(xn+1)
and forgetting the subtraction in δ. The correct value is 0.
B5 Computing the kernel of ×d as Z/d. It fails by treating 1/d as an element of
Zd. The correct value is 0 (Section 4.1).
B6 Calling G a Q-vector space. It fails because G has l-torsion for l ∤d. Divisible
plus torsion-free is what gives a Q-vector space.
B7 Reading “s determines lim
←−
1 completely” as “lim
←−
1 reads s completely”.
The first half is right, the second wrong (Proposition 5.2).
Appendix C. Notation
Table 32: Notation
Symbol
Meaning
Td
the rank-one tower with layer multiplier d
Zd
lim
←−k Z/dk, the d-adic integers
lim
←−, lim
←−
1
inverse limit and first derived limit
Mn
cumulative product Q
j<n dj
s, ep
supernatural number and p-adic exponent
ˆ
Ms
lim
←−n Z/Mn
T
torsion subgroup
S
rationals whose denominators are coprime to d
Off(A, B)
embedding offset
N
nilpotent part M −2I
Nine rows, enough for this paper.
Appendix D. Criterion Card
One page of quick reference: what to look at, what to conclude.
Table 33: Criterion card
Question
Look at
Conclude
is the derived limit of a rank-one
tower zero
whether ∃p with vp(Mn)
unbounded
zero if not, non-zero if so
does coordinate i of a diagonal
tower contribute
whether |dn,i| ≤1 eventually
zero if so
is ×d an automorphism
whether the kernel is 0
yes (Proposition 4.1)
is ×l an automorphism
whether l divides d
if so, no
do two towers have different
derived limits
whether Off is zero
non-zero means not isomorphic
can s be read from lim
←−
1
support and the infinite exponent
set
only these two items
37

Six rows covering the six main conclusions.
Appendix E. Recomputation Conventions
E.1 Integer arithmetic. All congruences and divisibility tests use arbitrary-precision
integers, never floating point. The bound on dk is 4096 (k ≤12; for d ≤6, d12 ≤2.2×109,
beyond 32 bits but far below 64).
E.2 Finite enumeration. The complete enumeration of A.3 is done for d ≤3, with
d12 ≤531441 elements; for d ≥4 it is replaced by a pseudorandom sample of 105 with a
fixed seed and is replayable.
E.3 Cost bounds. A.1 uses 72 multiplications, A.2 7.2 × 107 modular reductions,
A.4 275 decisions, A.5 6 × 105 multiply-adds, A.6 12 integer operations. All finish in
seconds on one machine.
E.4 Items not run. There is no item that is “passed but not run”. All six items
of Appendix A were actually run; every occurrence of “checkable” in the text has a
corresponding item number there.
E.5 Checks not performed. No check is made of “whether the results extend to noninteger multipliers”, because that needs another set of definitions (a tower with rational
multipliers is not a tower of groups). Such “not done” items are listed in Chapter 8, not
here, so that they do not enter the list of things checked.
Appendix F. Master Table of Readings
This table gives all data for d = 2 to 12: prime set, s, prime set of torsion, shape of lim
←−
1,
and whether the group is isomorphic to the case d = 2.
Table 34: Readings for d = 2 to 12
d
prime set
s
torsion primes
shape of lim
←−
1
isomorph ic to d = 2
2
{2}
2∞
odd primes
Z2/Z
—
3
{3}
3∞
l̸ = 3
Z3/Z
no
4
{2}
2∞
odd primes
Z4/Z
yes
5
{5}
5∞
l̸ = 5
Z5/Z
no
6
{2, 3}
2∞3∞
l̸ = 2, 3
Z6/Z
no
7
{7}
7∞
l̸ = 7
Z7/Z
no
8
{2}
2∞
odd primes
Z8/Z
yes
9
{3}
3∞
l̸ = 3
Z9/Z
no
10
{2, 5}
2∞5∞
l̸ = 2, 5
Z10/Z
no
12
{2, 3}
2∞3∞
l̸ = 2, 3
Z12/Z
no
The ten rows check in three groups.
First group (d = 2, 4, 8): the prime set is {2} in all three, so they are pairwise
isomorphic (Corollary 4.7) and all isomorphic to the case d = 2.
This group is the
shortest witness that exponents are invisible.
Second group (d = 6 and d = 12): the prime set is {2, 3} in both, so they are
isomorphic. This group shows that invisibility of exponents also holds for composites.
Third group (d = 2, d = 3, d = 6): the prime sets are pairwise different, so the groups
are pairwise non-isomorphic. This group witnesses that the prime set is visible.
38

Table 35: Isomorphism classes for d ≤12
Class
Representative
Members
1
d = 2
2, 4, 8, 16, . . . (all powers of 2)
2
d = 3
3, 9, 27, . . .
3
d = 6
6, 12, 18, 24, . . . (all 2a3b with a, b ≥1)
The three rows sample the partition “isomorphism class equals prime set”. The number
of classes equals the number of distinct prime sets among 2, . . . , 12, namely six: {2}, {3},
{5}, {7}, {11}, {2, 3}.
Every isomorphism decision in this appendix is made by Corollary 4.7 and depends on
no hand computation of group structure. To check a row independently, use the machine
check of A.4 (torsion primes).
Appendix G. Dependency Graph
This appendix lists the dependencies of every load-bearing conclusion, to show that the
argument has no cycle. Each row gives the conclusion and its direct premises.
Table 36: Dependencies of the numbered statements
Conclusion
Depends on
Lemma 2.1 (presentation)
Definition 2.2
Lemma 2.2 (six-term)
Definition 2.2, snake lemma
Lemma 2.3 (finite layers)
Definition 2.2
Lemma 2.4 (direct sums, cofinality)
Definition 2.2
Theorem 3.1
Lemma 2.2, Lemma 2.3, the isomorphism φ
Theorem 3.2
geometric summation (pure arithmetic)
Counterexample 3.4
d-adic valuation (pure arithmetic)
Proposition 3.5
Proposition 4.2, Chinese remainder theorem
Proposition 3.7
Lemma 2.4
Proposition 3.9
Definition 2.2, Lemma 2.3
Proposition 4.1
Theorem 3.1, Lemma 2.2
Proposition 4.2
the p-adic structure of Zd
Theorem 4.4
Proposition 4.2, Zd/pZd ∼
= Fp
Corollary 4.5
Theorem 3.2, Proposition 4.1, Theorem 4.4
Theorem 4.7
Proposition 4.2, Theorem 4.4, Fuchs classification
Corollary 4.8
Theorem 4.7
Proposition 4.9
Fuchs §106
Proposition 5.1
step one of Theorem 3.1, Lemma 2.2, Chinese remainder theorem
Proposition 5.2
Proposition 4.2
Theorem 6.1
Lemma 2.4, Theorem 3.1
Corollary 6.2
Theorem 6.1, Proposition 5.1(ii)
Theorem 6.3
Theorem 3.1, Corollary 4.5(ii)
Corollary 6.4
layer-wise isomorphism (Definition 2.1)
Theorem 6.5
Theorem 6.1, Theorem 3.1, Lemma 2.2, induction
Conjecture 6.9
unproved
Lemma 7.1
Lemma 2.4, Theorem 3.1
Theorem 7.3
Lemma 7.1, second isomorphism theorem
Proposition 7.4
Definition 7.2
Proposition 7.5
Theorem 7.3
Proposition 7.6
functoriality of derived functors, Corollary 4.8
Thirty rows. Three things are checked.
First, no row depends on itself or on a downstream row. Reading row by row: Theorem
3.1 depends on two lemmas of Chapter 2; Proposition 3.5 depends on Proposition 4.2,
39

and Proposition 4.2 depends on the p-adic structure of Zd and not on Proposition 3.5;
Theorem 4.7 depends on Theorem 4.4 and Proposition 4.2, both independent; Theorem
6.5 depends on Theorems 6.1 and 3.1, both earlier. No cycle.
Second, the dependence of Proposition 3.5 on Proposition 4.2 runs backwards (3.5 is
in Chapter 3, 4.2 in Chapter 4). This must be recorded: the proof of Proposition 3.5 uses
only the qualitative fact “torsion occurs along l ∤d and not along p | d”, a fact formalised
in Section 4.3. To prevent a reader from suspecting a cycle, the proof of Proposition 3.5
uses only the counting statement “each l ∤d contributes one copy, each p | d contributes
none”, whose proof is in Section 4.3, and that section does not use Proposition 3.5. The
dependence is therefore one-way: from 3.5 to 4.3, and 4.3 does not look back.
Third, two external citations (the Fuchs classification theorem and the Prüfer endomorphism ring) are the only premises not proved here. Both are standard and findable in
textbooks, and only their statements are used, never their proof techniques. Apart from
these two, the proof chains of all conclusions close inside the paper.
Table 37: External premises
External citation
Position
Use
Fuchs, Theorem 23.1
Theorem 4.7
classification of divisible groups
Fuchs, §106
Proposition 4.9
endomorphism ring of a Prüfer group
Milnor’s cokernel description
Definition 2.2
definition of the two limits
snake lemma
Lemma 2.2
the six-term sequence
The four rows are all external premises. The other items of the reference list appear
only as background and take no part in proofs.
Appendix H. Recomputation Files and Hashes
The three recomputable materials accompany the manuscript: the script recheck-B2.py,
the ledger of readings readings-B2.csv, and the correspondence of Table 38 between
readings and theorems. All three are pure standard-library implementations; the script
prints ALL PASS on its last line; every line of the readings ledger names the theorem it
belongs to, and a reading with no theorem does not enter the ledger.
Table 38: Readings and their theorems
Reading
Value
Theorem
Reading
T-01
72 pairs
Theorem 3.2
all congruences true; the witness is hand-checkable
T-02
Smith pair (1, 4)
Corollary 6.8
elementary divisors of the Jordan block
T-03
Smith pair (2, 2)
Corollary 6.8
elementary divisors of the diagonal block
T-04
determinant 4 in both
Corollary 6.8
Smith forms differ, derived limits agree
Table 39: Hashes of the recomputation files
File
Content
First twelve of SHA256
recheck-B2.py
recomputation script
5ecf93e6fd1c
readings-B2.csv
ledger of readings
607742774010
Hashes are the first twelve characters of SHA256; changing one character changes
them, so they verify that the delivered and recomputed files are the same version. The
values of Table 38 are printed by the script, not filled in by hand; assertions the script
does not cover never appear there.
40

Appendix I. Revision Record of This Version
Entries are ordered as position, previous state, disposition. Only places changed relative
to the semi-final draft are registered; unchanged places are not listed. Every change can
be compared sentence by sentence between the two drafts.
(i) One dangling reference in Chapter 4.
Previous state: the text referred nine
times to “Theorem 4.7” and “Corollary 4.8” (Sections 5.4, 7.1, 7.6, 7.9 and Appendix
F), while the section numbers of Chapter 4 jumped from 4.6 to 4.9 and the two cited
items never appeared. Disposition: Sections 4.7 (structure decomposition, Theorem 4.6)
and 4.8 (isomorphism criterion, Corollary 4.7) were added, each with a full proof; the old
Proposition 4.10 of Section 4.9 was renumbered 4.9, and the ledger updated.
(ii) The abstract and Section 7.5 disagreed on the generator. Previous state: the
abstract wrote “explicit generator (1, −1)”, while Section 7.5 argued that (1, −1) and
(1, 0) are in the same class and that “the generator should be written [(1, 0)]”. Disposition:
unified to [(1, 0)], with the remark that the difference of (1, −1) is 2 and it generates only
2Z.
(iii) Section 7.5 retained the self-questioning of the writing process. Previous state:
the text contained “because (1, −1) does not belong to Z2” followed by a whole paragraph
beginning with “correction”. Disposition: merged into one clean argument, procedural
text deleted.
(iv) The example of Proposition 7.6 used the wrong group name. Previous state:
it said the derived limits of T2 and T4 are “both isomorphic to Z[1/2]/Z”. Disposition:
changed to Z2/Z, with a sentence explaining that Z2/Z and the 2-primary Prüfer group
are not the same group (the former has torsion in the directions l̸ = 2 and continuum
cardinality; the latter is purely 2-torsion and countable).
(v) The level bound of A.2 was too small. Previous state: the criterion read k ≤12,
while m = a12 passes the first twelve levels, so under that criterion m = a12 is not refuted.
Disposition: the bound was changed to k ≤13, with the remark that any fixed bound is
pierced by m = aK and the machine check is only a window reading.
(vi) The generator of A.6 disagreed with Section 7.5. Previous state: the predicate
said “the kernel is generated by (1, −1)”, while the rejected inputs were (1, 1) and (2, −2).
Disposition: the predicate now uses [(1, 0)] and the rejected inputs are (1, −1) and (1, 1),
the same convention as Section 7.5.
(vii) Observation 3.8 carried a “measured” label with no reading. Previous state: the
label and the scope line were present, but the text went straight to the next paragraph.
Disposition: one measurement line added (2,400,006 pairs and the maximal level per d),
with the remark that the window does not replace the theorem.
(viii) The label of Proposition 3.9 sat in the middle of the statement. Previous state:
the label and scope line appeared after the first item, with the second and third items
after them. Disposition: label and scope line moved to the end of the statement, before
the proof.
(ix) Numbering conventions in the introduction and the ledger. Previous state: the
introduction said “Appendices A to G” while there are A to I; the ledger said “32 rows”
while after two additions it should be 37. Disposition: both numbers synchronised.
(x) The abstract’s module-structure sentence contradicted the text. Previous state:
the second item of the abstract said “multiplication by d is surjective with kernel exactly
Z/d, hence it is not a Z[1/d]-module”, contradicting Section 4.1 (the kernel of ×d on the
layers is 0) and Section 4.6 (G is exactly a Z[1/d]-module); the last row of the Section 7.5
41

table also kept a question mark; Corollary 6.6 and Conjecture 6.6 shared a number; rows
of Appendices F and G still cited “Proposition 4.10”. Disposition: the abstract now reads
“multiplication by d is surjective on G with kernel Z/d, so G is divisible and therefore
a Z[1/d]-module”, with non-torsion and non-torsion-freeness in the same sentence; the
conjecture was renumbered 6.9; the dependency rows now cite 4.9; the question mark
was replaced by “difference 0 and (1, 1) ∈φιA(Z2), zero in the quotient”; the scope
sentence of the introduction was moved to Appendix I.
Beyond these ten items, the numbering of theorems, section order, tables and the
reference list are unchanged; the two added sections are the only structural change of
this version, and their proofs use only Proposition 4.2, Theorem 4.4 and the injectivity
of divisible groups, introducing no external conclusion.
42
