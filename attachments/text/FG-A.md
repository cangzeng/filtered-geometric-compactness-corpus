<!-- text track of attachments/Filtered Geometric Compactness A; Finite Length Forces the Vanishing of the lim1 of Mittag-Leffler --- Exact Characterisation of the Depth-Quotient Structure.pdf
     sha256(pdf) = 9f4ee18b6612124441144c46844db0476be21b19f6e8f761abd9030cb272ff16
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume A of the Filtered Geometric Compactness series -->

Filtered Geometric Compactness A: Finite Length
Forces the Vanishing of the lim1 of Mittag–Leffler —
Exact Characterisation of the Depth–Quotient
Structure
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
November 28, 2026
Abstract
Filtered geometric systems — the families of finite complexes produced by tubular
intersections, adaptive meshes, definable families of tame geometry, nested Vietoris–
Rips families, piecewise-linear dynamical subdivisions, or the space discretisation of
evolution equations — induce an N-indexed inverse system {Hq(KN), ρ(N, M)}. The
central question is whether lim1 Hq(KN) vanishes: only when it does does the Milnor
exact sequence guarantee that the strict inverse limit and the homotopy limit agree,
so that limit diagnostics can be read off the honest limit without contamination
by phantom terms. A recurrent three-axiom programme organises the problem
around the termwise Betti bound (BB), the finite homotopy type (FHT) and image
stabilisation (ISP), and treats ISP as a load-bearing geometric hypothesis. Working
in the category of modules over a ring, this paper proves that finite length of each
term already forces the Mittag–Leffler condition, hence lim1 = 0.
Main Theorem A′ gives an exact characterisation of the depth–quotient structure,
in five clauses. The upper bound is s(N) ≤ℓ(AN) −ℓ(SN), and one may take
M0(N) ≤N + s(N), where SN = T
M≥N im ρ(N, M) is the stable kernel and s(N)
is the number of strict descents of the image chain; equality holds if and only if every
strict quotient of the image chain is a module of length one, that is, a Jordan–Hölder
chain from AN to SN; every integer pair (a, s) with 0 ≤s ≤a is realised by an explicit
family; a uniform length bound and a uniform depth bound are not interchangeable,
the former being strictly stronger; and all of this depends on ℓ(AN) < ∞, the
inclusion tower piZ giving lim1 ∼= Zp/Z̸ = 0. The characterisation merges two
previously separate phenomena — control of the stable depth and semisimplicity of
the quotient structure — into a single necessary and sufficient condition.
Finite generation and finite length must be kept apart under integer coefficients.
Over Z the homology in each layer may be finitely generated and yet of infinite
length (Z itself is an example); over a field, finite dimension is finite length, and
the length criterion yields ML directly. The dichotomy of this paper is therefore
not “finitely generated versus not finitely generated” but “finite length versus finitely
generated with infinite length”. Tame geometry supplies finite generation, not finite
length; the obstruction under integer coefficients falls precisely in this gap.
The collapse pattern of the three-axiom programme is an elementary chain: BB
⇒finite length ⇒ISP ⇒lim1 = 0. Under finite length ISP is a theorem and uses
1

no geometry; in general it is only ML renamed. FHT is irrelevant to vanishing.
What a uniform Betti bound really buys is not vanishing but a finite asymptotic
form: the stable kernel is finite-dimensional, its dimension is eventually constant,
the kernel maps are eventually isomorphisms, and there is a transient splitting
AM ∼= SM ⊕ker ρ(N, M). Without a uniform bound all of these conclusions can fail
while lim1 still vanishes.
The only channel through which geometric input enters the argument is a bound
on the size of each term; the complexity theory of semialgebraic and definable
families, Hardt’s local triviality and o-minimal tame topology are all used through
that channel, and this paper imports none of their quantitative conclusions. The
open boundary problem is whether there is a filtered family of geometric origin whose
torsion in integer homology grows unboundedly with the number of layers, thereby
producing a non-zero lim1 by geometric means; this paper makes no decidability
claim about it.
The text follows the three-family labelling methodology: every numbered statement carries one of [PROVED], [MEASURED], [PROGRAMMATIC] at
its end, while meta-framework statements (positioning, boundary remarks, lists of
non-claims, methodological conventions) fall under [REGISTRATION] and take
no part in the derivation chain. [PROVED] means a closed proof chain, where compliant citation of external classical literature with explicit sourcing is allowed and no
complete independent proof may then be claimed; [MEASURED] means numerical
observation and readings from constructed examples, which are evidence and not
theorems and must not be written as theorem constants; [PROGRAMMATIC]
means conjecture or plan, which may not be cited by any downstream argument
unless such permission is explicitly labelled. This paper contains no Betti readings,
so the abstract makes no labelling claim about that class; the explicit tower readings
occurring in the text (such as s(N) = N in Remark 3.4.2) are [MEASURED],
serving only as witnesses and never written as theorem constants; machine-checked
numerics are always registered as in-paper machine checks (self-verification) and
never passed off as external adjudication.
Keywords: inverse system; first derived limit; Mittag–Leffler condition; finite
length; Jordan–Hölder theorem; filtered geometric system; stable kernel; uniform
Betti bound
1
Introduction
1.1
The problem
A filtered geometric system consists of a family of nested finite complexes KN (N ∈N)
together with transition maps
ρ(N, M): Hq(KM) −→Hq(KN)
(N ≤M, ρ(N, M)ρ(M, K) = ρ(N, K)).
Such systems arise in many settings: simplicial complexes of tubular intersections, cells of
adaptively refined meshes, definable strata in tame geometric structures, Vietoris–Rips
complexes of increasingly dense samples, cells of refined piecewise-linear subdivisions, and
nested sequences of discrete subspaces. The central problem is whether the first derived
limit lim
←−
1 Hq(KN) vanishes. Only when it vanishes does the strict inverse limit agree with
the homotopy limit (Milnor exact sequence [1]); only then can limit-level diagnostics be
read from the honest limit, without contamination by phantom terms.
2

1.2
The three-axiom programme used
A recurrent axiomatisation imposes three apparently independent conditions on such
systems:
(BB) Termwise Betti bound: dim Hq(KN) ≤B(q) uniformly in N.
(FHT) Finite homotopy type: only finitely many homotopy types occur among the
connected components of all KN.
(ISP) Image stabilisation: for every N there exists M0 such that im ρ(N, M ′) =
im ρ(N, M0) whenever M ′ ≥M0.
From these one concludes that lim
←−
1 Hq(KN) = 0, that the corresponding spectral
sequence degenerates at E2, and that the strict limit agrees with the homotopy limit. In
the common version of this programme, BB is supplied geometrically by Thom–Milnor
type bounds for semialgebraic families of fixed complexity, while ISP is identified as the
bottleneck: it has been proved in low dimensions, reduces in high dimensions to a problem
of stratified trivialisation, and remains open in general.
BB: termwise Betti bound
FHT: finite homotopy type
E2 degeneration; strict limit = homotopy limit
ISP: image stabilisation
Mittag–Leffler
lim
←−
1 Hq(KN) = 0
finite length of every term makes ML automatic (this paper, Theorem A′)
IS = ML
Milnor
sufficient, needs no ISP
amber = the load-bearing hypothesis
plum, dashed = the sufficient route proved here
navy = the programme’s own chain
green = the conclusion
grey = side consequences
Figure 1: The three-axiom programme and the route established in this paper. The programme
reaches lim
←−
1 Hq(KN) = 0 through image stabilisation, which is exactly the Mittag–Leffler
condition; BB and FHT enter only through the grey side consequences. The dashed route needs
no image stabilisation: termwise finite length already forces ML, so the load-bearing hypothesis
is redundant on that class of systems.
1.3
List of results of this article
First (Chapter 3, Theorem A′). For an inverse system of modules over a ring indexed by
N, if every term has finite length, then ISP holds automatically and hence lim
←−
1 = 0. The
main theorem is an equivalence characterisation rather than an estimate: writing
SN =
\
M≥N
im ρ(N, M)
and letting s(N) be the number of strict descents in the image chain
im ρ(N, N) ⊇im ρ(N, N + 1) ⊇· · · ,
3

one has
s(N) ≤ℓ(AN) −ℓ(SN),
M0(N) ≤N + s(N).
Equality holds if and only if every strict quotient in the image chain is a simple module,
that is, if and only if the chain forms a segment of a Jordan–Hölder chain from AN
to SN. Every integer pair (a, s) with 0 ≤s ≤a is realised by an explicit family. The
two uniformity notions—a uniform length bound and a uniform depth bound—are not
interchangeable.
Second (Chapter 4). What a uniform Betti bound really buys is not vanishing but a
finite asymptotic form: the stable kernels SN are finite-dimensional, their dimensions are
eventually constant, the kernel maps are eventually isomorphisms, and there is a transient
splitting
AM ∼= SM ⊕ker ρ(N, M).
Without a uniform bound, all of these conclusions can fail while lim
←−
1 still vanishes. The
two witness families in §4.1 realise this failure in the two cases where the stable kernel
equals the whole space and where its dimension is approximately ⌈N/2⌉.
Third (Chapter 5). The three-axiom programme collapses to one elementary chain:
BB =⇒finite length =⇒ISP =⇒lim
←−
1 = 0.
In the finite-length case, ISP is a theorem; in the general case it is only a renaming of the
Mittag–Leffler condition. FHT has nothing to do with vanishing.
Fourth (Chapters 6 and 7). The only channel through which geometric input enters
the argument is “put a bound on the size of each term”. The boundary of the phenomenon
lies not in the coefficient ring but in length: the tower of inclusions piZ satisfies
lim
←−
1 ∼= Zp/Z̸ = 0,
whereas every tower of finite groups automatically satisfies ML. The genuinely open
problem is not the verification of image stabilisation in high dimensions, but whether
there exist geometric families in which the torsion grows without bound.
1.4
Status, scope, and dependency boundaries
“ML ⇒lim
←−
1 = 0” is classical for N-indexed systems [2][3][4], and “finite length ⇒ML” is
likewise an elementary fact. What this article records is: (a) the explicit collapse of the
particular three-axiom programme described above; (b) the equivalence-characterisation
form of the main theorem A′, including the equality condition, the attaining families,
and the separation of the two uniformity notions; and (c) the corrected location of the
boundary. This article makes no claim of any kind about image stabilisation as a geometric
property in high dimensions, and it makes no decidability claims.
The dependency boundary must be stated already in the introduction, so that downstream conclusions are not read as unconditional. The dependencies of the entire article
are divided into three levels. D0 is self-contained and elementary: the proofs use only
the Milnor exact sequence, Hom(T, F) = 0, the finiteness of the number of subgroups of
bounded index in a finitely generated free group, the stabilisation of descending chains with
termwise finite length, and elementary properties of Smith normal form. D1 depends on
the criterion theorem “ML ⇒lim
←−
1 = 0” for inverse sequences of countable abelian groups
(Roos 1961; Weibel 1994, §3.5). This dependency is irremovable only when the free rank
4

is r ≥2 and the transition matrices cannot be diagonalised simultaneously; when r = 1
or simultaneous diagonalisation is available, it downgrades to D0. Reference [9] (Gray
1966) is retained in the bibliography, but this article does not use its homological-algebra
criterion; it is cited only as a reserve reference in the topology literature and therefore does
not enter D1. D2 depends on the theorem of Adamaszek–Adams on the homotopy type of
Vietoris–Rips complexes of finite point sets on the circle [10]. The argument chain in the
main text does not actually invoke this theorem, and the D2 marker is a reserve citation:
it serves only as background in statements concerning the homotopy type of the geometric
shell and is not used in the core proof chain. Whenever a D1 or D2 subitem is cited, the
level and the downgrade condition must be stated explicitly inside the statement; it is not
permissible to write only “by some theorem”.
1.5
The three-family labelling methodology
Every numbered statement in this article—theorem, proposition, lemma, remark, registration, or statement—carries an epistemological label at its end. The three base label
families are [Proved], [Measured], and [Programmatic]. Their semantics are defined strictly
as follows.
[Proved]. The statement possesses a closed proof chain inside this article. The proof
chain may include admissible citations of external classical literature, but in that case
the statement must not claim that “this article gives a complete independent proof”; the
cited source must be stated explicitly. Only when every argumentative step is completed
self-contained within the main text and appendices may it be understood as fully selfcertifying.
[Measured]. This label covers numerical observations, readings from constructed
examples, and outputs of machine checks. It is evidential material: it cannot be used
directly as a theorem constant and must not be cited downstream as a universal proposition.
[Programmatic]. This label covers conjectures, plans, open problems, and propertybookkeeping meta-conventions. Except where explicitly marked in the main text as
permitted, such statements are forbidden from being used as premises in downstream
arguments.
The supplementary bookkeeping rules are as follows.
First, meta-framework statements—that is, statements about this article’s own positioning, boundary explanations, lists of non-claims, and methodological conventions—are
not mathematical propositions and do not natively admit one of the three base labels.
Such meta-statements are uniformly assigned to the bookkeeping class [Registration].
[Registration] records positions, conventions, and boundaries only; it is not itself provable
and does not participate in chains of mathematical derivation. These [Registration] entries
correspond to the meta-framework level of the text itself, administer the internal contract
of the entire text, and do not enter the mathematical reasoning or verification at the
derivation and instance layers.
Second, numerical sources from machine checks are uniformly registered as “machine
check of this article (self-certifying)”. This registration records only the computational
source and does not confer theorem status on the reading. Material obtained by machine
check belongs to the instance layer; even if the machine check is reproducible, it cannot
automatically be promoted to a universal proposition. It must pass through argument at
the derivation layer before becoming a [Proved] statement.
5

Third, every numbered statement has an appended line of the form
Preserved meaning: · · ·
/
Easily misread as: · · · .
The first part fixes the content actually carried by the statement, while the second lists the
highest-risk direction of misreading. This line is a meta-bookkeeping defence mechanism: it
mitigates the gap between a strong claim and its actual premises by writing the highest-risk
misreadings explicitly into the main text, preventing readers from generalising conditional
conclusions unconditionally.
The following constraint applies to the sentence in the abstract stating that “the
numerical length-bound values and Betti readings in the text are marked [Measured]”:
only numerical readings actually occurring in the main text may carry the [Measured] label.
If the main text contains no Betti readings, the abstract may not claim that such labels
are attached. This article contains no Betti readings; the abstract has been synchronously
revised by removing that clause and retaining only the [Measured] annotation for explicit
tower readings, such as s(N) = N.
Preserved meaning: the three label families distinguish the epistemological status
of statements, meta-framework statements are assigned to [Registration], and [Proved] is
not forcibly reused for them. / Easily misread as: all textual content must be assigned
to one of [Proved], [Measured], and [Programmatic], and meta-positional text may also
carry [Proved].
1.6
How this article is to be used
In applications, KN is a finite complex and Hq(KN) is a finite R-module—usually a
finite-dimensional vector space over Q or a torsion-bounded Z-module. Geometric theory
(semialgebraic and definable parameter families, Thom–Milnor type bounds, stratified
local triviality) enters through only one output: a bound on the size of each term Hq(KN).
All statements below are made for abstract inverse systems; the geometric problems return
in Chapters 4 and 6.
Remark 1.1. The translation of this article was done by Deepseek, and the mathematical
modelling and the literature review of this article were assisted by Deepseek.
2
Preliminaries
This chapter fixes the language of categories, limits and length used throughout the text,
and delineates the boundaries of the hypotheses under which the core theorems apply.
Every numbered statement cited later carries an epistemological tag via its terminal label:
Proved means a closed proof chain exists (explicit citations of standard external
literature are permitted);
Measured denotes numerical observations, which constitute evidence rather
than theorems;
Programmatic denotes conjectures or plans, and may not be invoked in
downstream arguments unless specially marked;
Registration denotes meta-framework positions, conventions and boundary
records, which are not themselves provable and do not participate in deduction
chains.
6

Each numbered statement is accompanied, outside its proof, by one line reading “Preserved
meaning / Likely misread as”, which locks in the content actually secured by the statement
and the most probable direction of misinterpretation.
2.1
Inverse systems, lim
←−and lim
←−
1
N carries its usual total order. An inverse system in an abelian category consists of a family
of objects {AN} and morphisms ρ(N, M): AM →AN for N ≤M, satisfying ρ(N, N) = id
and the compatibility condition ρ(N, M)ρ(M, K) = ρ(N, K) for N ≤M ≤K; this system
is written {AN, ρ(N, M)}. The inverse limit lim
←−AN is the subobject of Q
N AN consisting
of compatible families. The functor lim
←−is left exact but not exact, and its first right
derived functor lim
←−
1 quantifies this failure. Since the cohomological dimension of N is 1,
Rq lim
←−= 0 for q ≥2, so only lim
←−and lim
←−
1 appear among the derived functors.
The Milnor exact sequence expresses this failure in closed form. Define d: Q AN →
Q AN by
d
 (aN)

=
 aN −ρ(N, N + 1)(aN+1)

.
Then there is an exact sequence
0 →lim
←−AN →
Y
N
AN →
Y
N
AN →
1
lim
←−AN →0,
whence lim
←−
1 AN = coker d. For a termwise short exact sequence
0 →{AN} →{BN} →{CN} →0,
the associated long exact sequence is
0 →lim
←−AN →lim
←−BN →lim
←−CN →
1
lim
←−AN →
1
lim
←−BN →
1
lim
←−CN →0.
A directional fact repeatedly used below must be emphasised here: left exactness of
lim
←−means the long exact sequence generally cannot be extended by a zero after lim
←−CN,
and lim
←−
1 AN is precisely the measure of this failure. Moreover, vanishing of lim
←−
1 AN is
equivalent to surjectivity of d; this serves as the sole entry point for the vanishing theorem
in §2.2.
2.2
The Mittag–Leffler condition and vanishing theorems
Definition 2.1 ((ML)). A system {AN, ρ(N, M)} satisfies the Mittag–Leffler condition if
for every N there exists M0 ≥N such that im ρ(N, M ′) = im ρ(N, M0) for all M ′ ≥M0.
Equivalently, for each N, the image chain
im ρ(N, N) ⊇im ρ(N, N + 1) ⊇· · ·
eventually stabilises.
Notation remark: The symbol (AB4∗) appears frequently in this paper. It denotes a
Grothendieck abelian category satisfying the exactness condition for countable products;
the canonical example is the category R -Mod of left modules over an arbitrary ring R.
All later citations of (AB4∗) are implicitly restricted to R -Mod, which automatically
7

satisfies the condition. The symbol (AB4∗) belongs to the structural layer of objects
and must be defined before being invoked inside theorems in the deductive layer; the
original manuscript contained an unclosed gap where the symbol was used heavily without
definition, which is repaired here. A neighbouring symbol must be distinguished: when
(AB4) appears in the proof of §5.2, it refers to the concrete realisation of the same
countable-product exactness condition on R -Mod. The only difference between the two
notations is the explicit asterisk; both are interpreted within R -Mod and impose no new
categorical hypotheses.
Theorem 2.2 (ML ⇒vanishing). [Proved] Let {AN, ρ(N, M)} be an N-indexed inverse
system in an (AB4∗) abelian category (e.g., left modules over a ring). If the system
satisfies ML, then lim
←−
1 AN = 0.
Sketch. By the Milnor exact sequence, it suffices to prove that d is surjective. For each
N, pick a threshold M0(N) furnished by ML and set IN = im ρ(N, M0(N)). Step one:
image stability from ML directly gives that for every bN ∈IN there exists aN+1 such that
ρ(N, N + 1)(aN+1) = bN; that is, targets inside the stable image are attainable. For any
N, take M ′ = max(M0(N), N + 1) and lift along the tower; IN ⊆im ρ(N, N + 1) holds
for sufficiently large indices, so this step is solvable.
Step two: recursive construction of a compatible family requires consistent selection
of thresholds. The supremum supN M0(N) of pointwise M0(N) need not be finite and
cannot be taken as a global uniform threshold. The standard device is diagonalisation:
choose an increasing sequence KN such that KN ≥max{M0(j) : j ≤N} and KN →∞,
then for fixed N take K ≥KN. Any coordinate chosen in the tail then lies within the
stabilised image, and the layerwise equations are solvable inside that stable image.
Step three: construct truncated systems {A(K)
N }, where A(K)
N
:= im ρ(N, K) for N ≤K,
with transition maps the restrictions of ρ. For fixed finite K, the system terminates at
index K. The K-th layer may be assigned arbitrary values, and one defines backwards
recursively aK−1 := ρ(K −1, K)(aK) + cK−1. Hence d is surjective on this truncation and
lim
←−
1 A(K) = 0.
Step four: let K increase along the diagonalising sequence KN. ML forces the lim
←−
1 of
the truncated systems to stabilise at zero. By naturality of the Milnor exact sequence,
the original system is the inverse limit of the truncated systems; the inverse limit of zero
systems is zero, so lim
←−
1 AN = 0.
A full rigorous proof may be found in standard references: Weibel, An Introduction to
Homological Algebra, §3.5; Roos (1961). Appendix B.2 of this paper provides a sketch of
the argument and does not claim to be a complete self-contained proof. The validity of
the [Proved] tag rests on the foregoing external citations, not on the outline in Appendix
B.2.
Remark 2.3. [Registration] ML is a statement about image chains. The sufficiency of
ML for vanishing of lim
←−
1 is a property of the pair (index set, category), not a property of
the index set alone. This paper uses this sufficiency only within the setting of N-indexed
R -Mod under (AB4∗); no assertion is made outside that category.
Preserved meaning: Within (AB4∗) N-indexed module categories, ML is sufficient to
guarantee lim
←−
1 vanishing; Appendix B gives only an outline, and full proofs are cited from
classical sources. / Likely misread as: Appendix B contains a complete self-contained
proof; ML is sufficient unconditionally for all abelian categories and all index sets; the
pointwise thresholds may be supremised to yield a finite global threshold.
8

2.3
Length
Let R be a ring and M a left R-module. The length ℓ(M) ∈N ∪{∞} is the supremum of
lengths s of strictly descending submodule chains
M = M0 ⊋M1 ⊋· · · ⊋Ms = 0,
where each Mi/Mi+1 is simple. M has finite length if and only if it is both Noetherian
and Artinian, equivalently if there exists a uniform constant ℓbounding the length of
any strictly descending submodule chain. For a finite-dimensional vector space V over a
field F, ℓ(V ) = dim V . For a finite abelian group G, ℓ(G) ≤log2 |G| + 1, since a proper
submodule has index at least 2. In particular, for Z-modules: finite length ⇐⇒finite
abelian group. This equivalence is the root of the requirement in the integer-coefficient
case of §5 to control both dimension and torsion order simultaneously: a bound on the
Q-dimension alone does not guarantee finite length for a Z-module.
2.4
Termwise finiteness, uniform length bounds and the
boundary of theorem hypotheses
This section cleanly separates the two hypotheses of different strength: “each term has
finite length” and “there exists a uniform length bound”; these form the premises for the
two main lines of argument below.
Definition 2.4. A system {AN} is called termwise finite if ℓ(AN) < ∞for every N. It
satisfies a uniform length bound (UL) if supN ℓ(AN) ≤L < ∞.
Proposition 2.5 (Relation between termwise finiteness and UL). [Proved] UL implies
termwise finiteness; termwise finite length does not imply UL.
Proof. The first implication is immediate from the definition. For the second, exhibit a
witness: set AN = Z/pN, with ρ(N, M) the quotient map modulo pN. Each AN is a finite
abelian group, so ℓ(AN) < ∞; but ℓ(Z/pN) = N is unbounded, so UL fails. This example
also shows that termwise finiteness only guarantees that each image chain bottoms out on
its own term, not that the depth of the bottom is uniform in N.
Preserved meaning: UL is strictly stronger than termwise finiteness. / Likely misread
as: termwise finiteness automatically yields a uniform bound.
Proposition 2.6 (Indispensability of theorem hypotheses). [Proved] All statements
of the core theorems assume ℓ(AN) < ∞for each N. If some term has infinite length,
expressions of the form ℓ(AN)−ℓ(SN) may be of type ∞−∞and undefined. Consequently,
examples with infinite length are used only to separate notions such as UD and UL, and
lie outside the scope of the core theorems.
Proof. Length takes values in N∪{∞}, and subtraction is defined only when both operands
are finite. Undefinedness of ∞−∞is an immediate consequence of length arithmetic.
Hence statements involving length differences require termwise finiteness.
Preserved meaning: The core theorems are theorems under the hypothesis of termwise
finiteness. / Likely misread as: the core theorems hold for terms of infinite length, or
length differences remain meaningful in the infinite case.
9

Proposition 2.7 (Bridge from uniform bounds). [Proved] If supN ℓ(AN) ≤L < ∞,
then both termwise finiteness and UL hold, so the core theorems and the later uniformbound theorems may be invoked together. The later conclusion that “uniform bounds buy
asymptotic behaviour” is valid precisely on this bridge.
Proof. By definition, UL gives supN ℓ(AN) ≤L < ∞, so every term is finite; by the first
half of Proposition 2.4.2, termwise finiteness follows. The hypotheses for both lines of
argument are therefore satisfied simultaneously.
Preserved meaning: A uniform bound is a sufficient condition to activate both the
vanishing and asymptotic-behaviour conclusions. / Likely misread as: a uniform bound is
a necessary condition for the core theorems.
2.5
Geometric origins and the mode of adoption in this paper
In applications, KN is a finite complex and Hq(KN) is a finite R-module. In geometric
settings such as semi-algebraic and definable parameter families, Thom–Milnor-type
bounds, and stratified local triviality, this is usually a finite-dimensional space over Q or
a Z-module with bounded torsion. Geometric theory enters this paper through exactly
one output: a bound on the size of each Hq(KN). All statements below are formulated
for abstract inverse systems; geometric problems return later.
A channel convention running through the text is fixed here: geometric inputs are
said to be “the same statement” only insofar as they output termwise bounds of the form
dim Hq ≤B or torsion order ≤B. The quantitative theorems native to each domain
(volume estimates, convergence rates, barcode characterisations) are not instances of
the statements in this paper, nor are they deduced from it. This restriction prevents
misreading “shared output form” as “shared full quantitative conclusions”.
2.6
Uniform Betti bounds and compatibility direction
This section fixes the compatibility direction repeatedly used in the proofs of the later
uniform-bound theorems, to avoid directional errors.
Let {AN, ρ(N, M)} be an inverse system. Compatibility is written
ρ(N, M)ρ(M, K) = ρ(N, K),
N ≤M ≤K.
When K′ ≤M, the correct expansion is ρ(N, K′) = ρ(N, M)ρ(M, K′), not ρ(N, M) =
ρ(N, K′)ρ(K′, M). This directional difference produces substantial errors in image calculations: given s ∈SM and K′ ≤M, one cannot write s = ρ(M, K′)(b) and deduce
ρ(N, M)(s) ∈im ρ(N, K′). The correct procedure uses stability SM ⊆im ρ(M, M ′) for
sufficiently large M ′: write s = ρ(M, M ′)(b), then by ρ(N, M)ρ(M, M ′) = ρ(N, M ′) we obtain ρ(N, M)(s) = ρ(N, M ′)(b) ∈im ρ(N, M ′), and im ρ(N, M ′) ⊆im ρ(N, K′) whenever
M ′ ≥K′.
Lemma 2.8 (Compatibility-direction lemma). [Proved] Let s ∈SM, where SM ⊆
im ρ(M, M ′) for all sufficiently large M ′.
Then for any K′ ≥N, ρ(N, M)(s) ∈
im ρ(N, K′).
Proof. If K′ ≥M, write s = ρ(M, K′)(b). Compatibility ρ(N, M)ρ(M, K′) = ρ(N, K′)
gives ρ(N, M)(s) = ρ(N, K′)(b) ∈im ρ(N, K′). If K′ ≤M, take sufficiently large M ′ ≥K′
such that s = ρ(M, M ′)(b). Then ρ(N, M)ρ(M, M ′) = ρ(N, M ′) yields ρ(N, M)(s) =
ρ(N, M ′)(b) ∈im ρ(N, M ′) ⊆im ρ(N, K′). The two cases cover all K′ ≥N.
10

Preserved meaning: Compatibility is fixed as “larger index acts first, smaller index
acts second”, and the inclusion relations for images are determined accordingly. / Likely
misread as: compatibility may be reordered arbitrarily, or s may be directly expressed as
ρ(M, K′)(b) when K′ ≤M.
2.7
Registration of scope and hypothesis boundaries
This section collects the boundary conditions scattered earlier for later citation. The three
entries below introduce no new mathematics; they restate the conclusions of §2.3–§2.6 by
usage scenario and attach tags.
Registration 2.9 (Intermediate layer: termwise finite but non-uniform). [Proved] There
exist systems with termwise finite length satisfying UD with unbounded UD, hence failing
UL. The witness is AN = Z/pN with quotient transition maps. This layer lies between
termwise finiteness and uniform bounds, and is the reason the asymptotic-behaviour
conclusions of §4 cannot extend unconditionally to all termwise finite systems.
Preserved meaning: A genuine intermediate layer exists between termwise finiteness
and uniform bounds. / Likely misread as: every termwise finite system is eligible for the
uniform-bound theorems.
Registration 2.10 (Isolation of infinite-length terms). [Proved] Any example with a single
term of infinite length (e.g., AN = Z, ρ = id) is used only to separate UD and UL, and
lies outside the termwise-finite hypothesis of the core theorems. If incorrectly admitted,
length-difference expressions lose definition.
Preserved meaning: infinite-length examples are tools for conceptual separation, not
theorem instances. / Likely misread as: the core theorems permit terms of infinite length.
Registration 2.11 (Linkage between BB and finite length). [Proved] In the vector-space
case, BB (dim ≤B) directly gives ℓ= dim ≤B, hence finite length. In the integercoefficient case, BB splits into two conditions: dimQ Hq ≤B and torsion order ≤B.
Together these imply finite length. A dimension bound alone with unbounded torsion
order breaks the finite-length condition; the core theorems do not apply, and vanishing of
lim
←−
1 is not governed by the framework of this paper.
Proof. For vector spaces, ℓ= dim is the equality from §2.3. For integer coefficients, finite
length of a Z-module is equivalent to being a finite abelian group, so both the rank of the
free part (the Q-dimension) and the order of the torsion part must be controlled. With
only the former, torsion may be of type Z/pN and unbounded, giving unbounded length
by the witness of Proposition 2.4.2.
Preserved meaning: Conversion of BB to finite length requires two bounds under
integer coefficients. / Likely misread as: a dimension bound alone suffices to guarantee
finite length.
2.8
Hypotheses for threshold formulas
Stable threshold estimates appearing later take the form M0(N) ≤N + ℓ(Hq(KN)). This
formula assumes ℓ(Hq(KN)) < ∞; if the length of that term is unbounded, the right-hand
side is undefined and the formula fails. The collapsing chain breaks at the “finite length”
condition, the core theorems are inapplicable, and the associated conclusions may not
be cited. This entry is the same gap as Registration 2.7.3, expressed at the level of
11

thresholds: finite length is both the premise for subtraction to be defined and the premise
for thresholds to be computable.
2.9
Chapter conclusions and caveats
The results established definitively in this chapter are: the Milnor exact sequence and
the equivalence lim
←−
1 = coker d; ML is sufficient for lim
←−
1 = 0 in (AB4∗) N-indexed
module categories; the length arithmetic equivalence finite length for Z-modules ⇐⇒
finite abelian group; UL is strictly stronger than termwise finiteness (Proposition 2.4.2);
uniform bounds are sufficient to activate both lines of argument (Proposition 2.4.4); the
compatibility-direction Lemma 2.6.1; and the boundary characterisations in Registrations
2.7.1–2.7.3.
Three limitations must be treated carefully. First, the vanishing theorem of §2.2 asserts
only the forward implication; the converse is outside the scope of this paper, and any use
of “vanishing ⇒ML” oversteps the framework. Second, the distinction between termwise
finiteness and UL is the central boundary of this chapter. Any later citation of “finite
length ⇒ML ⇒lim
←−
1 = 0” must be read as a statement under termwise finiteness; the
asymptotic behaviour purchased additionally by uniform bounds cannot be retroactively
deduced from termwise finiteness. Third, conversion of BB to finite length under integer
coefficients depends on a torsion-order bound. Absence of that bound invalidates the
framework of this paper; the corresponding geometric question is open, and no assertion
is made here.
In summary, the boundary division of this chapter may be stated precisely: vanishing
is governed by termwise finiteness, asymptotic behaviour by uniform bounds; the two
are connected by the bridge of Proposition 2.4.4, and regions outside that bridge are not
covered by the conclusions of this chapter.
[Machine-check note for this chapter]: This chapter contains no numerical experiments
or external data sources; all statements are theoretical deductions. The specific systems
appearing (Z/pN, Z) are constructive witnesses for conceptual separation and do not
constitute measured data. Their source registration is “machine-check ledger (self-proved)”,
and they are not used as theorem constants.
3
Theorem A′: Exact Characterisation of Depth and
Quotient Structure
Set-up. R is a ring, {AN, ρ(N, M)} an N-indexed inverse system of left R-modules, each
AN of finite length. Write SN = T
M≥N im ρ(N, M) (the stable kernel), and s(N) for
the number of strict descents of the image chain im ρ(N, N) ⊇im ρ(N, N + 1) ⊇. . . .
Termwise finiteness is the premise of every conclusion of this chapter; any construction
with infinite length serves only for concept separation and does not enter the scope of
Theorem A′. This is registered uniformly in Section 3.6; it is declared here in advance to
forestall misreading.
Theorem 3.1 (Theorem A′: exact characterisation of depth and quotient structure).
[proved]
(i) Upper bound: s(N) ≤ℓ(AN) −ℓ(SN), and one may take M0(N) ≤N + s(N).
(ii) Equality condition: s(N) = ℓ(AN) −ℓ(SN) if and only if every strict inclusion
im ρ(N, M +1) ⊊im ρ(N, M) has quotient im ρ(N, M)/ im ρ(N, M +1) a module of length
12

exactly 1 (i.e. a simple module, hence a semisimple module); equivalently, the image chain
is a Jordan–Hölder segment from AN to SN.
(iii) Realisability: for every integer pair (a, s) with 0 ≤s ≤a, there exist a module A
of length a and a tower such that s(0) = s and ℓ(S0) = a −s; this holds for all (a, s) over
a field and over cyclic p-groups; over a general ring this paper asserts only the necessary
conditions.
(iv) Separation: a uniform length bound ⇒a uniform depth bound; the converse fails.
Hence “uniform depth” is strictly weaker than “uniform length”.
(v) Boundary: all of (i)–(iv) depend on ℓ(AN) < ∞; the inclusion tower piZ over
Z gives lim 1 ∼= Zp/Z̸ = 0 with the image chain never stabilising, while a tower of finite
groups never produces nonzero lim 1.
Preserved meaning: under the termwise finite premise, depth is controlled by the
length difference, and equality corresponds to the Jordan–Hölder form in which each
quotient is simple. / Easily misread as: the theorem also holds for terms of infinite length,
or uniform depth is equivalent to uniform length.
image chain, s(N) strict descents
AN
im ρ(N, N+1)
im ρ(N, N+2)
...
SN = T
M im ρ(N, M)
Q1, ℓ= 1?
Q2, ℓ= 1?
...
quotient
s(N) = ℓ(AN) −ℓ(SN) iff every
Qj has length 1
one step with ℓ(Qj) ≥2 costs a deficit: then s(N) < ℓ(AN) −ℓ(SN)
navy = the image chain and its strict descents
plum = the quotient of one strict step
green = the equality case
amber = the strict-inequality case
Figure 2: The depth–quotient structure of Theorem A′. The image chain descends from AN to
its stable kernel SN; each strict step contributes a quotient Qj. Equality in the depth bound
holds exactly when every Qj is simple, which is the Jordan–Hölder form of the same chain; a
single quotient of length ≥2 makes the descent count fall strictly short of the length difference.
3.1
Proof of part (i)
First verify that the image chain descends: when N ≤M ≤M ′, for a = ρ(N, M ′)(b)
with b ∈AM′, compatibility gives a = ρ(N, M)(ρ(M, M ′)(b)) ∈im ρ(N, M), hence
im ρ(N, M ′) ⊆im ρ(N, M).
Second, SN is a submodule of AN. By the descending property and the finiteness of
the length of AN (Artinian property), the chain is identically SN from some step onward;
hence ℓ(SN) is finite, and the sum of all strict drops of the image chain from AN to SN is
exactly ℓ(AN) −ℓ(SN). This is the telescoping identity for the length difference: along
the chain AN = V0 ⊇V1 ⊇· · · ⊇Vt = SN, one has P
j(ℓ(Vj) −ℓ(Vj+1)) = ℓ(AN) −ℓ(SN),
independently of how the chain descends.
13

Each strict inclusion lowers the length by at least 1: when V ′ ⊊V , ℓ(V ′) < ℓ(V ),
because a chain in V ′ can be prolonged by one step through V . Hence the number of
strict descents s(N) satisfies s(N) ≤ℓ(AN) −ℓ(SN). After the s(N)-th strict descent the
chain must already have touched bottom at SN (otherwise it could descend strictly once
more, contradicting the definition of s(N)), so M0(N) ≤N + s(N). Q.E.D.
Here the non-eliminability of the premise must be stressed: if ℓ(AN) = ∞, then
ℓ(AN) −ℓ(SN) may be of the ∞−∞type and undefined, so the right-hand side of (i)
loses meaning; meanwhile the Artinian property fails and the image chain need not touch
bottom. Thus the validity of (i) takes termwise finiteness as a necessary condition, not
one that can be weakened.
Preserved meaning: the depth upper bound is given by the length difference, and the
bottom-touching depth does not exceed N + s(N). / Easily misread as: the upper bound
still makes sense for terms of infinite length.
3.2
Proof of part (ii)
(⇒) Suppose equality holds. The sum of all strict drops of the image chain is ℓ(AN) −
ℓ(SN) = s(N); since there are exactly s(N) strict descents, each of drop at least 1, every
drop is exactly 1. If the quotient of some strict inclusion were not simple, that quotient
would have length ≥2, the drop of that step would be ≥2, and the total would be
≥s(N) + 1, a contradiction. Hence each strict quotient module has length exactly 1, i.e.
is simple, hence semisimple.
(⇐) Suppose every strict quotient module has length exactly 1 (in particular, is
semisimple). Each strict descent lowers the length by exactly 1; after s(N) strict descents
the total drop is exactly s(N); and the total drop also equals ℓ(AN) −ℓ(SN). Telescopic
summation gives s(N) = ℓ(AN) −ℓ(SN), i.e. equality.
Equivalence: every strict quotient being simple means, by definition, that the image
chain from AN to SN is already a composition series with every quotient simple, i.e. a
Jordan–Hölder chain segment. A further note: a semisimple module of length greater
than 1 (a nontrivial direct sum of simple modules) makes the drop of that step ≥2 and
thus breaks equality; hence in the equality context, “every quotient is semisimple” and
“every quotient is a semisimple module of length exactly 1 (i.e. simple)” are synonymous;
the characterisation is cleanest in the simple-module form. Q.E.D.
Preserved meaning: equality holds if and only if the image chain is a Jordan–Hölder
segment. / Easily misread as: semisimple quotients suffice, without length exactly 1.
3.3
Proof of part (iii)
Explicit family. Take a prime p, A = Z/pa (length a), Bj = pjZ/pa (length a −j),
j = 0, 1, . . . , a. Construct the tower: AN = Z/pa for all N; the transition map ρ(N, N +
1): AN+1 →AN is multiplication by p (mod pa) when N < s, and the identity when
N ≥s. Then im ρ(0, M) = Bmin(M,s), the image chain is B0 ⊋B1 ⊋· · · ⊋Bs, and
thereafter is constantly Bs = S0. Thus s(0) = s and ℓ(S0) = a −s. Every integer pair
(a, s) with 0 ≤s ≤a is thereby realised.
Realisability over a general ring. Fix a module A of length a and take every term of
the tower to be A. If the image chain runs as A = C0 ⊋C1 ⊋· · · ⊋Cs = S, then each
successive image Cj+1 must be the image of some endomorphism of A (that endomorphism
being ρ(N + j, N + j + 1)); hence realisability entails two necessary conditions: first, there
14

exists a chain of submodules starting from A, descending strictly s steps, with last term
of length t = ℓ(S0); second, every term of that chain is the image of some endomorphism
of A. By the Jordan–Hölder theorem, any strict chain can be refined to a composition
series, so the first condition is equivalent to s ≤a −t: the total drop a −t must be
distributed as s integers each at least 1. The second condition is ring-dependent: over a
field, every subspace is the image of some linear endomorphism (realised by projection onto
that subspace); over Z/pa, every submodule pjZ/pa is the image of the endomorphism
of multiplication by pj; in these two cases the two necessary conditions together are
sufficient, so (iii) holds for all 0 ≤s ≤a, with the attaining family already given in the
explicit construction above. Over a general ring, this paper asserts only the necessity
of these two conditions and their sufficiency in the two cases above; it does not claim a
necessary-and-sufficient characterisation over a general ring. Q.E.D.
Preserved meaning: realisability is complete over a field and over cyclic p-groups,
and only necessary conditions are available over a general ring. / Easily misread as: a
necessary-and-sufficient characterisation already exists over a general ring.
3.4
Proof of part (iv)
Write the two consistency notions as propositions, not slogans.
Definition (UL): supN ℓ(AN) ≤L < ∞(uniform length bound). Definition (UD):
supN s(N) ≤D < ∞(uniform depth bound).
Proposition 3.2 (The two consistency notions are not interchangeable). [proved] (a)
UL ⇒UD, with D = L available: by (i), s(N) ≤ℓ(AN) −ℓ(SN) ≤ℓ(AN) ≤L. (b) UD
⇏UL: take any module A of unbounded length (e.g. A = Z), set AN = A for all N and
ρ(N, M) = id. The image chain is constantly A, s(N) ≡0, so UD holds with D = 0,
while ℓ(AN) = ∞and UL fails for every L. Hence in this example every term has infinite
length; it serves only to separate UD from UL and lies outside the termwise finite premise
of Theorem A′; it shows that uniform depth is strictly weaker than uniform length, and no
geometric uniformity bound that assumes only uniform depth can substitute for the length
bound in deriving UL-type conclusions.
Preserved meaning: UL is strictly stronger than UD; the separating example for UD
lies outside the termwise finite premise. / Easily misread as: Theorem A′ internally allows
terms of infinite length.
Remark 3.3 (Termwise finiteness does not suffice for UD). [proved (construction), reading
[measured]] Even if every term has finite length (so s(N) is finite), s(N) can be unbounded
in N: take AN = Z/pN with ρ(N, M) multiplication by pM−N on mod pM classes; then
the image chain descends strictly exactly N times as M runs from N to 2N, so s(N) = N.
Here the reading s(N) = N is tagged [measured]; it serves only as a witness and is not
written as a theorem constant. This shows that what controls the uniformity of s(N) in
N is precisely UL, not termwise finiteness; there is a genuine intermediate layer between
termwise finiteness and UL.
Preserved meaning: termwise finiteness does not imply boundedness of UD. / Easily
misread as: termwise finiteness automatically gives uniform depth, or the reading s(N) =
N is a universal formula.
15

3.5
Proof of part (v)
Let p be prime, Ai = piZ (i ≥0), ρ(i, j): pjZ →piZ (i ≤j) the inclusion; Bi = Z with
the identity; Ci = Z/piZ with the projection. The termwise sequence 0 →piZ →Z →
Z/piZ →0 is exact, hence one obtains the long exact sequence
0 →lim Ai →lim Bi →lim Ci →lim 1Ai →lim 1Bi →lim 1Ci →0.
Compute the four limit terms termwise. lim Ai = 0: all coordinates of a compatible
family are divisible by arbitrarily high powers of p, hence must be zero. lim Bi = Z: a
compatible family is a constant integer sequence. lim Ci = Zp: a compatible family is a
sequence of residue classes compatible modulo every pi, which by definition is the p-adic
integer ring. lim 1Bi = 0: for the identity system, d is surjective — given (cN), take
a0 = 0, aN+1 = aN −cN; then aN −aN+1 = cN. lim 1Ci = 0: C is a surjective tower (the
Mittag–Leffler condition holds), so the classical theorem applies.
Substituting into the long exact sequence: 0 →0 →Z →Zp →lim 1Ai →0,
so lim 1Ai ∼= Zp/ im(Z). The image im(Z) is a countable subgroup, while Zp has the
cardinality of the continuum as a set, so the quotient group has the cardinality of the
continuum, hence lim 1Ai̸ = 0. In the p-adic topology Z is dense in Zp, and the quotient
is not Hausdorff; here only the abstract group structure is used. Looking directly at the
image chain: piZ ⊋pi+1Z is strict for every i, so it never stabilises and the Mittag–Leffler
condition fails — consistent with lim 1̸ = 0.
One explicit nonzero class. In Zp, the element 1/3 given by the residue-class sequence
(11, 171, 2731) (modulo 16, 256, 4096 respectively, compatible under the projections
going backward) satisfies: 3 · 11 = 33 ≡1 (mod 16); 3 · 171 = 513 ≡1 (mod 256);
3 · 2731 = 8193 ≡1 (mod 4096); and 171 ≡11 (mod 16), 2731 ≡171 (mod 256). For
general k, take ak to be any representative of 3−1 mod 2k; then 3ak ≡1 (mod 2k) and
ak+1 ≡ak (mod 2k), so the sequence is compatible; the three given terms are only the
explicit values of the first three coordinates. This compatible sequence lies in lim Ci but
not in im(Z): if an integer m satisfied 3m ≡1 (mod 2k) for all k, then 2k would divide
(3m −1) for all k, forcing 3m = 1, which has no integer solution. Hence this sequence
represents a nonzero class in lim 1(piZ).
The boundary lies in length, not in the coefficient ring. For any tower of finite groups:
every term is a finite abelian group, of finite length (§2.3); by (i) the Mittag–Leffler
condition holds, and by the classical theorem lim 1 = 0. Hence “every term finite while
lim 1̸ = 0” is impossible under N-indexing; the nonvanishing of the counterexample in part
(v) comes from piZ having infinite length as a Z-module, not from the coefficient ring
leaving fields. Q.E.D.
Preserved meaning: the source of nonzero lim 1 is the infinite length of the terms, not
the coefficient ring leaving fields. / Easily misread as: leaving fields by itself suffices to
produce nonzero lim 1.
3.6
Scope of application and boundaries of the premises
This section registers the three boundaries of Theorem A′ in one place, for later reference.
Proposition 3.4 (Relation between termwise finiteness and UL). [proved] UL implies
termwise finiteness; finite termwise length does not imply UL.
Proof. The first half follows directly from the definition. The witness for the second half is
AN = Z/pN with the quotient maps from Remark 3.3: each AN is a finite abelian group,
16

so ℓ(AN) < ∞; but ℓ(Z/pN) = N is unbounded and s(N) = N is unbounded, so UL fails.
This example also shows that termwise finiteness only guarantees that each image chain
touches bottom within its own term, and does not guarantee that the bottom-touching
depth is uniform in N.
Preserved meaning: UL is strictly stronger than termwise finiteness. / Easily misread
as: termwise finiteness automatically gives a uniform bound.
Proposition 3.5 (The premise of Theorem A′ is not eliminable). [proved] The ℓ(AN) −
ℓ(SN) in (i) and (ii) is premised on ℓ(AN) < ∞; if some term has infinite length, this
expression may be of the ∞−∞type and undefined. Hence every statement of Theorem
A′ is premised on termwise ℓ(AN) < ∞; the example AN = Z from 3.4(b) serves only for
the UD/UL separation and does not enter Theorem A′.
Proof. Length takes values in N∪{∞}, and subtraction is defined only when both operands
are finite; the undefinedness of ∞−∞is a direct consequence of length arithmetic. Hence
any statement involving a length difference must be termwise finite.
Preserved meaning: Theorem A′ is a theorem under the termwise finite premise. /
Easily misread as: Theorem A′ also holds for terms of infinite length.
Proposition 3.6 (The bridge of uniform bounds). [proved] If supN ℓ(AN) ≤L < ∞, then
termwise finiteness and UL both hold, so Theorem A′ and the uniform-bound theorems of
the sequel become simultaneously applicable; the later conclusion that “uniform bounds buy
asymptotic form” holds precisely on this bridge.
Proof. By definition, UL gives supN ℓ(AN) ≤L < ∞, so every term is finite; by the first
half of Proposition 3.4, termwise finiteness then holds. The premises of both main lines
are therefore satisfied simultaneously.
Preserved meaning: a uniform bound is the sufficient condition that simultaneously
activates both conclusions, “vanishing” and “asymptotic form”. / Easily misread as: a
uniform bound is a necessary condition for Theorem A′.
3.7
Conclusions of this chapter and statement of risks
What this chapter establishes is: (i) the depth upper bound is controlled by the length
difference, and the bottom-touching depth does not exceed N + s(N); (ii) equality holds
if and only if the image chain is a Jordan–Hölder segment; (iii) over a field and over
cyclic p-groups, realisability holds for all (a, s), and over a general ring only the necessary
conditions are asserted; (iv) UL is strictly stronger than UD, and the separating example
lies outside the termwise finite premise; (v) the source of nonzero lim 1 is the infinite length
of the terms. The three boundaries are locked in Section 3.6: termwise finiteness does not
imply UL (Proposition 3.4), the premise of the theorem is not eliminable (Proposition 3.5),
and the uniform bound is the bridge of the two main lines (Proposition 3.6).
There are three limitations to be treated with caution. First, (iii) is not a necessaryand-sufficient characterisation over a general ring; any use that transfers the conclusion
over fields directly to a general ring exceeds the boundary. Second, the distinction between
termwise finiteness and UL is the core boundary of this chapter: the vanishing conclusion
of Theorem A′ is governed by termwise finiteness, while the asymptotic form bought
by a uniform bound later is governed by UL; the two are connected by the bridge of
17

Proposition 3.6, and the region outside the bridge is not covered by the conclusions of this
chapter. Third, in the integer-coefficient case, when only dimension bounds are available
while the torsion orders are unbounded, the chain breaks at “finite length” and Theorem
A′ does not apply; the corresponding problem on the geometric side of this gap belongs to
the open range, and this chapter makes no assertion.
In sum, the boundary division of this chapter can be stated precisely as: the depth
characterisation is governed by termwise finiteness, and the asymptotic form is governed
by the uniform bound; between the two lies the bridge of Proposition 3.6. Whenever
Theorem A′ is cited later, one must check that the system under discussion falls within the
termwise finite premise, and if an asymptotic-form conclusion is cited, one must further
check that UL holds.
[Machine-check note for this chapter] This chapter contains no numerical experiments and no external data sources; all statements are theoretical derivations. The
concrete systems appearing in the text (Z/pN, Z, piZ, Z/pa) serve only for concept
separation and constructive witnessing, do not constitute measurement data, and are
registered with source “machine check of the present paper (self-certification)”, not to be
used as theorem constants. The s(N) = N of Remark 3.3 is an explicit tower reading,
tagged [measured].
4
What a Uniform Betti Bound Really Buys
4.1
Positioning and Interface of Assumptions
Theorem A′ does not require a uniform bound: under the hypothesis ℓ(AN) < ∞termwise,
it already yields the depth bound and the equality condition. What a uniform Betti bound
changes is not vanishing, but the existence of a finite asymptotic form. This chapter writes
this division of labour as two independent conclusions, and uses a transitional proposition
to connect the hypotheses of the two explicitly, making the division “vanishing is governed
by termwise finite length, asymptotic form is governed by the uniform bound” checkable
at the chapter level.
By Proposition 3.6.3 of §3.6 (3), a uniform length bound supN ℓ(AN) ≤L < ∞implies
both termwise finiteness and the UL condition simultaneously; hence all conclusions of
Theorem A′ are available under the hypotheses of Theorem B, and Theorem B further
characterises the asymptotic form on top of that. This chapter states results for vector
spaces over a field F; the corresponding statements for modules of finite length hold
verbatim, replacing dim by ℓ. Every appeal to Theorem A′ must be checked against the
termwise finiteness hypothesis, and every appeal to asymptotic form must be checked
against the UL hypothesis; the two must not be interchanged.
4.2
Theorem B and Its Proof
Theorem 4.1 (Stable kernel). [proved] Let {AN, ρ(N, M)} be an N-indexed inverse
system of F-vector spaces, with dim AN ≤B for all N. Write SN = T
M≥N im ρ(N, M)
and dN = dim SN. Then:
(i) SN is a subspace of AN, dim SN ≤B, and there exists M0(N) ≤N + B such that
for M ≥M0(N), im ρ(N, M) = SN;
(ii) ρ(N, M)(SM) ⊆SN for N
≤M, and for M
≥M0(N) the restriction
ρ(N, M)|SM : SM →SN is surjective;
18

(iii) the sequence dN is eventually constant, equal to some d∗≤B; for N fixed and M
sufficiently large, ρ(N, M)|SM is an isomorphism;
(iv) for N fixed and M sufficiently large, AM = SM ⊕ker ρ(N, M) (internal direct
sum), and ρ(N, M) takes the block form (isomorphism, 0) under this decomposition.
Preserved content: the uniform dimension bound guarantees that the stable kernel is
reached within finite depth, that the dimension is eventually constant, and that sufficiently
far out a direct-sum decomposition into an isomorphism–zero block occurs.
/ Easily
misread as: these form conclusions also hold without a uniform bound.
Proof. (i) SN is a subspace as an intersection; dim SN ≤dim AN ≤B. By Theorem A′(i)
plus the termwise finiteness hypothesis, take M0(N) ≤N +s(N) ≤N +dim AN ≤N +B;
for M ≥M0(N) the image chain has already hit bottom, so im ρ(N, M) = SN.
(ii) We first prove the inclusion.
Take s ∈SM = T
K≥M im ρ(M, K); for arbitrary K′ ≥N we want ρ(N, M)(s) ∈im ρ(N, K′). Split into two cases. If K′ ≥M,
write s = ρ(M, K′)(b) with b ∈AK′; by compatibility ρ(N, M)ρ(M, K′) = ρ(N, K′)
we get ρ(N, M)(s) = ρ(N, K′)(b) ∈im ρ(N, K′).
If K′ ≤M, take M ′ sufficiently
large, M ′ ≥max(M, M0(M)), such that s = ρ(M, M ′)(b) (this is the stability of
SM ⊆im ρ(M, M ′)); by compatibility ρ(N, M)ρ(M, M ′) = ρ(N, M ′) we get ρ(N, M)(s) =
ρ(N, M ′)(b) ∈im ρ(N, M ′); and by monotonicity of the image chain for M ′ ≥K′,
im ρ(N, M ′) ⊆im ρ(N, K′), we obtain ρ(N, M)(s) ∈im ρ(N, K′). The two cases together
give ρ(N, M)(s) ∈T
K′≥N im ρ(N, K′) = SN.
We now prove surjectivity.
Let M ≥M0(N), take K ≥max(M, M0(M)) and
a ∈SN; from a ∈im ρ(N, K) write a = ρ(N, K)(c) and set b = ρ(M, K)(c). First
show b ∈SM:
for arbitrary L ≥M, if L ≥K, write c = ρ(K, L)(c′), then
b = ρ(M, K)ρ(K, L)(c′) = ρ(M, L)(c′) ∈im ρ(M, L); if L ≤K, take L′ ≥max(K, M0(L));
similarly, from c = ρ(K, L′)(c′′) and compatibility, b = ρ(M, L′)(c′′) ∈im ρ(M, L′),
and then im ρ(M, L′) ⊆im ρ(M, L) gives b ∈im ρ(M, L).
Hence b ∈SM.
Then
ρ(N, M)(b) = ρ(N, M)ρ(M, K)(c) = ρ(N, K)(c) = a, and surjectivity holds.
(iii) dN takes values in the finite set {0, . . . , B}. Let d = lim sup dN and pick Nk →∞
with dNk = d. For arbitrary N and k sufficiently large (Nk ≥M0(N)), the surjectivity
of (ii) gives dNk ≥dN, so dN ≤d: d is the maximum. Take N with dN = d; then for
M ≥M0(N) surjectivity gives dM ≥d and hence dM = d, so dN is eventually constant;
for such M, the map of (ii) is a surjection between equidimensional spaces, hence an
isomorphism.
(iv) With N fixed and dim SM = dim SN, the above restriction is an isomorphism,
so ker ρ(N, M) ∩SM = 0; adding dimensions: dim ker ρ(N, M) = dim AM −dim SN,
and dim SM = dim SN, so dim SM + dim ker ρ(N, M) = dim AM; therefore AM = SM ⊕
ker ρ(N, M), and ρ(N, M) vanishes on the second direct summand.
One point must be stated explicitly here: the direction in which compatibility is used
in (ii). When K′ ≤M one may not write ρ(N, M) = ρ(N, K′)ρ(K′, M); the correct
expansion is ρ(N, K′) = ρ(N, M)ρ(M, K′); therefore s cannot be written as ρ(M, K′)(b)
when K′ ≤M, and one must instead use the image stability of SM at the further index
M ′, then land in the target image via im ρ(N, M ′) ⊆im ρ(N, K′). An incorrect direction
directly reverses the inclusion and kills the proof.
Preserved content: both the inclusion and surjectivity hold in the compatibility
direction “large index acts first, small index acts last”. / Easily misread as: compatibility
may be reordered arbitrarily, or that for K′ ≤M one may write s = ρ(M, K′)(b) directly.
19

4.3
A Uniform Bound Is Not Decorative
Proposition 4.2 (A uniform bound cannot be removed). [proved] Without a uniform
bound, conclusions (iii) and (iv) of Theorem B can fail entirely while lim1 still vanishes.
Proof. Take F a field, AN = FN, and ρ(N, M): FM →FN the projection onto the first N
coordinates. This is an inverse system: ρ(N, N) = id, and ρ(N, M)ρ(M, K) = ρ(N, K)
is verified directly from the composition of coordinate projections. For all M ≥N,
im ρ(N, M) = AN, so SN = AN, ML holds with M0(N) = N, and lim1 AN = 0; but
dim SN = N is unbounded, dN is not eventually constant, and for M > N the map
ρ(N, M)|SM is surjective but not injective. Hence the form conclusions (iii) and (iv) fail
while vanishing still holds. The uniform bound is precisely the gap between “vanishing”
and “finite asymptotic form”.
Preserved content: there exist systems with lim1 = 0 but no finite asymptotic form.
/ Easily misread as: lim1 = 0 automatically yields finite-time reachability of the stable
kernel and eventually constant dimension.
4.4
A Middle Layer: Termwise Finite but Not Uniform
Proposition 4.3 (Existence of a middle layer). [proved] There exist systems with termwise
finite length, lim1 = 0, but not satisfying UL; their stable-kernel dimension is unbounded,
and conclusions (iii) and (iv) of Theorem B fail.
Proof. First example: take AN = FN and ρ(N, N + 1): FN+1 →FN the projection onto
the first N coordinates. Each term is finite; im ρ(N, M) = AN always holds; SN = AN;
ML holds with M0(N) = N + 1; lim1 = 0; but dim SN = N is unbounded and UL fails.
In this example the stable kernel equals the whole space, so it shows only “the form
conclusions fail”; it does not show the situation “the stable kernel is strictly smaller than
the whole space yet termwise finite still holds”.
Second example (the replacement witness family). Take AN = FN, with transition
map “project onto the first ⌈N/2⌉coordinates and zero out the rest, then embed”:
ρ(N, N + 1)(x1, . . . , xN+1) = (x1, . . . , x⌈N/2⌉, 0, . . . , 0).
(1)
Here ⌈N/2⌉denotes the ceiling. Termwise verification: ρ(N, N) = id; for N ≤M ≤K,
projecting first onto ⌈M/2⌉coordinates and then onto ⌈N/2⌉coordinates agrees with
projecting directly onto ⌈N/2⌉coordinates, so compatibility ρ(N, M)ρ(M, K) = ρ(N, K)
holds. Each term dim AN = N < ∞, so termwise finiteness holds. The image im ρ(N, N +
1) is the subspace of AN spanned by the first ⌈N/2⌉basis vectors; and for all M ≥N + 1,
im ρ(N, M) equals the same subspace (since subsequent projections act only on earlier
coordinate segments, already lying inside that subspace). Hence SN = im ρ(N, N + 1),
dim SN = ⌈N/2⌉, unbounded in N, so UL fails; while the image chain hits bottom at
M = N + 1, ML holds with M0(N) = N + 1, and lim1 = 0.
The original manuscript used “projection onto the first N −1 coordinates then embed”
as the second example here, claiming that SN has dimension roughly N −1, still unbounded.
Recomputing that construction gives SN = 0: for M ≥N the image lies in the subspace
spanned by the first N −1 coordinates, and taking the layerwise composition as M →∞,
the nested projections kill the tail image layer by layer, and the intersection degenerates to
the zero subspace. Hence the original description does not match the recomputation and
20

cannot realise the intention “SN of dimension roughly N −1, unbounded”. Per the ledger
constraints this has been replaced by the ⌈N/2⌉witness family above: that family realises
dim SN = ⌈N/2⌉unbounded, and simultaneously satisfies termwise finiteness, lim1 = 0,
and failure of UL. Both types of example show: there is a genuine middle layer between
termwise finiteness and UL, and the form conclusions of Theorem B cannot be promoted
unconditionally to all termwise finite systems.
Preserved content: termwise finiteness + lim1 = 0 does not imply the form conclusions
of Theorem B. / Easily misread as: as soon as lim1 = 0, the finite asymptotic form of
the stable kernel holds automatically; or that “projection onto the first N −1 coordinates”
yields a stable kernel of dimension N −1.
4.5
What the Uniform Bound Buys, and at What Cost
The four conclusions of Theorem B can be summarised as follows: the uniform dimension
bound dim AN ≤B simultaneously guarantees (a) the stable kernel is reachable within
finite depth N +B; (b) the restriction maps between stable kernels are surjective sufficiently
far out, and hence isomorphisms when dimensions are equal; (c) the sequence of stablekernel dimensions is eventually constant; (d) sufficiently far out one has the direct-sum
decomposition SM ⊕ker ρ(N, M), with the transition map in (isomorphism, 0) block form.
None of these four is guaranteed by “termwise finiteness” alone, nor by “lim1 = 0” alone;
all four are guaranteed by UL.
The cost and the boundaries must be noted. First, the uniform bound dim AN ≤B is
a sufficient condition, not a necessary one: systems without a uniform bound but still
exhibiting a finite asymptotic form may exist, and this paper makes no assertion about
them. Second, the direct-sum decomposition in (iv) of Theorem B holds for fixed N
and sufficiently large M; the roles of N and M are not interchangeable; misreading “M
sufficiently large” as “for all M” yields a false conclusion. Third, the eventual constancy of
dN in (iii) depends on dN taking values in the finite set {0, . . . , B}; if B is unbounded the
argument fails, and this is exactly what the separating example of Proposition 4.2 exhibits.
Fourth, in the integer-coefficient case, a uniform dimension bound must be paired with a
torsion-order bound to yield finite length (see §2.7, Registration 2.7.3 of 2); when there
is only a dimension bound but the torsion order is unbounded, the argument breaks at
“finite length”, and neither Theorem A′ nor Theorem B applies.
Preserved content: the uniform bound suffices to guarantee a finite asymptotic form,
and its argument depends on the dimension taking values in a finite set. / Easily misread
as: the uniform bound is a necessary condition for a finite asymptotic form, or the
direct-sum decomposition holds for all M.
4.6
The Precise Statement of the Dichotomy
Combining §3.6 (3) with this chapter, the dichotomy can be stated precisely as follows:
termwise finiteness governs vanishing (conclusions (i) and (ii) of Theorem A′ together with
the chain ML ⇒lim1 = 0), while uniform finiteness governs the finite asymptotic form (the
four conclusions of Theorem B). The two are connected by the bridge of Proposition 3.6.3:
supN ℓ(AN) ≤L < ∞activates both main lines simultaneously. Outside the bridge —
termwise finite but not uniform — one is guaranteed only vanishing, not form; Proposition
4.3 is the witness for that region.
21

It is the latter that geometry is used for, and genuinely used for: the working position
of Thom–Milnor-type inputs in the present programme is to supply Theorem B with
a uniform dimension bound or a uniform torsion-order bound, thereby purchasing a
finite asymptotic form, not to work for vanishing; vanishing is already borne by termwise
finiteness plus ML. This division of labour is precise: mistaking a geometric uniform bound
for a necessary condition of vanishing underestimates the scope of vanishing, and mistaking
termwise finiteness for a sufficient condition of form overestimates the universality of form;
both misreadings are excluded by the separating examples of this chapter.
4.7
Risks and Limitations of This Chapter
What this chapter establishes is: the four conclusions of Theorem B and their proof;
the correct handling of the compatibility direction in (ii); the two separating examples,
Propositions 4.2 and 4.3 (in the latter, the second example has been replaced by the
⌈N/2⌉witness family per the recomputation); the uniform bound as a sufficient condition
for the form conclusions and its non-necessity; and the precise statement of the dichotomy.
There are three limitations to be treated with caution. First, the form conclusions of
Theorem B are stated only for F-vector spaces (and verbatim for modules of finite length);
the corresponding statement in a general Abelian category requires additional generators
and finiteness hypotheses, and this chapter makes no assertion about it. Second, both
examples of Proposition 4.3 satisfy lim1 = 0, so they separate “vanishing” from “form” only,
not “vanishing” from “UL”; the latter is borne by AN = Z/pN of Proposition 3.6.1, and
the two must not be confused. Third, in the integer-coefficient case the uniform bound
must be split into a dimension bound and a torsion-order bound; when the torsion-order
bound is missing, the conclusions of this chapter fail wholesale, and the corresponding
geometric-side question of this gap belongs to the open range, about which this chapter
makes no assertion.
[Machine-check note for this chapter] This chapter contains no numerical experiments
and no external data sources; all statements are theoretical derivations. The specific
systems appearing in the text (FN, the projection tower, the ⌈N/2⌉witness family, Z/pN)
are constructive witnesses for conceptual separation, do not constitute measured data, and
are registered under “machine check of this paper (self-certifying)”, not used as theorem
constants.
5
The Exact Form in Which the Three-Axiom
Programme Collapses
5.0 Tasks and Premise Stratification of This Chapter
The original formulation of the programme states: BB, FHT and ISP hold for filtered
geometric systems, so lim1 Hq(KN) = 0, whence the corresponding spectral sequence E2
degenerates and the strict inverse limit coincides with the homotopy limit. It further
identifies ISP as the load-bearing hypothesis, whose general verification is an open problem.
This chapter decomposes the formulation into a chain verifiable item by item, and identifies
the premises of each link and the true load-bearing locus.
The chain hinges on three distinct premises: BB is a termwise size bound, whose
content differs between the vector-space setting and the integer-coefficient setting; finite
22

length is the finiteness of length in §2.3 and constitutes the sole premise of Theorem A′;
ISP is a theorem rather than a hypothesis under finite length, and reduces to a renaming
of ML under infinite length. The conclusion of this chapter is: under termwise finiteness,
the functionally relevant part of BB is the component that delivers finite length; vanishing
is furnished by classical theorems, and ISP contributes no additional content. In the
integer-coefficient setting, BB alone is insufficient to guarantee finite length, the chain
breaks at the condition “finite length”, and the framework of this paper no longer applies.
5.1 Proposition: The Exact Form of Collapse
Proposition 5.1 (The exact form of collapse). [proved] Let the terms Hq(KN) be modules
over a ring, and write AN = Hq(KN). Then:
(i-a) Vector-space case: if dim AN ≤B for all N, then ℓ(AN) = dim AN ≤B, termwise
finiteness holds, and UL holds.
(i-b) Integer-coefficient case:
BB splits into two conditions — dimQ AN ≤B and
|AN|tors ≤B. Their conjunction yields finite length. With only a dimension bound
and unbounded torsion order, the length of AN may be unbounded, and termwise
finiteness fails.
(ii) Finite length ⇒ISP: under the hypothesis that ℓ(AN) < ∞termwise, Theorem A′(i)
implies the image chain bottoms out, i.e., the Mittag–Leffler condition holds, so ISP
holds. The proof uses no geometry whatsoever.
(iii) ISP ⇒lim1 = 0: this holds by the classical theorem in §2.2 within the N-indexed
module category satisfying (AB4∗).
(iv) Therefore, under the conjunction of (i-a) or (i-b), BB ⇒lim1 = 0 is already valid.
The stability threshold satisfies M0(N) ≤N + ℓ(AN); this threshold formula assumes
ℓ(AN) < ∞. All geometric machinery attached to ISP in the original programme
does not enter the argument.
(v) FHT is unrelated to vanishing: finite length already implies finite generation, and
the proof of Theorem A′ uses only finite generation and finiteness of length. FHT
contributes nothing to the vanishing conclusion of the programme.
(vi) In the general case where term lengths are infinite, ISP is ML by definition, i.e., it
is merely a renaming of the hypothesis required by the classical theorem in §2.2 and
carries no extra content.
Preserved reading: under termwise finiteness, the substantive content of BB is to
supply finite length, vanishing is furnished by classical theorems, and ISP adds no extra
content. / Common misreading: BB alone (especially a dimension bound alone in the
integer-coefficient setting) suffices to imply lim1 = 0, or ISP remains a verifiable geometric
hypothesis under infinite length.
5.2 Itemwise Proofs and Premise Boundaries
Proof of (i-a). On vector spaces, ℓ= dim (§2.3). Thus dim AN ≤B directly gives
ℓ(AN) ≤B, and termwise finiteness together with UL hold simultaneously. The validity
23

of UL here is the key advantage of (i-a) over (i-b): it not only yields vanishing but also
makes the asymptotic form conclusions of Theorem B in §4 available.
Proof of (i-b). With integer coefficients, an Z-module has finite length ⇐⇒it is a
finite abelian group (§2.3). Finite length therefore requires simultaneous boundedness
of the rank of the free part (the Q-dimension) and the order of the torsion part. If only
dimQ AN ≤B is imposed, the torsion part may be of type Z/pN, and Proposition 3.6.1
in §3.6 witnesses that its length can be unbounded, so termwise finiteness fails. Hence
BB is not a single condition in the integer-coefficient setting but the conjunction of two
conditions. Treating it as a single condition creates a break at the “finite length” link.
Proof of (ii). When ℓ(AN) < ∞termwise, Theorem A′(i) gives the number of strict
descents of the image chain s(N) ≤ℓ(AN) −ℓ(SN) < ∞. Therefore the image chain
bottoms out within N + s(N) steps, which is exactly the Mittag–Leffler condition. ML
is the content of ISP (within the category of this paper, ISP is defined as the geometric
formulation of ML). This proof uses only finiteness of length and monotonicity of the
image chain, with no geometric input.
Proof of (iii). Classical theorem from §2.2: within the N-indexed module category
satisfying (AB4), ML is sufficient for lim1 = 0. One must check the categorical hypothesis:
the geometric systems in this paper take values in modules over a ring, lying in R -Mod,
which satisfies (AB4) (the concrete instantiation of (AB4∗) on R -Mod), so the theorem
applies. If the target category fails this axiom, this step fails. The dependency rank is
D1; when the free rank r = 1 or the transition matrices are simultaneously diagonalizable,
this step reduces to the elementary D0 case.
Proof of (iv). From (i-a) or (i-b) we obtain termwise finiteness; (ii) yields ML; (iii)
yields lim1 = 0. The threshold M0(N) ≤N + s(N) ≤N + ℓ(AN) is given by Theorem
A′(i), and its right-hand side assumes ℓ(AN) < ∞. If lengths are unbounded, s(N) may
be unbounded, the threshold formula becomes meaningless, and the bottom-out argument
in (ii) collapses.
Proof of (v). The proof of Theorem A′ relies only on finite length of AN (Artinianity
forces the image chain to bottom out) and monotonicity of the image chain, with no
structure beyond finite generation. Finite length already implies finite generation (modules
of finite length are Noetherian), so FHT supplies no content beyond Theorem A′. That
FHT contributes nothing to the vanishing chain of the programme does not mean FHT
is geometrically meaningless; it merely occupies no functional position in this particular
chain of reasoning.
Proof of (vi). In the general setting of infinite term lengths, the bottom-out argument
of Theorem A′ fails (Proposition 3.6.2 in §3.6). Here ISP is no longer a consequence
of finite length and is ML by definition. ML is the hypothesis required by the classical
theorem in §2.2, so ISP is just a renaming of that hypothesis and carries no extra content.
Calling ISP a “load-bearing hypothesis” misrepresents the hypothesis of the classical
theorem as a geometric proposition to be verified.
Preserved reading: the conjunction of the two conditions in (i-b) is necessary for the
chain to hold under integer coefficients; the threshold formula in (iv) assumes termwise
finiteness; the renaming statement in (vi) applies only under infinite length. / Common
misreading: a dimension bound alone suffices in the integer-coefficient setting, the threshold
formula remains valid for unbounded lengths, or ISP is an independent hypothesis in all
cases.
24

5.3 The Precise Meaning of ISP Redundancy
Remark 5.2 (The precise meaning of ISP redundancy). [proved] Under the finite-length
hypothesis, ISP is not an extra geometric hypothesis to verify or conjecture; it is a
theorem requiring no geometric input. In the general (infinite-length) regime where it
is not a theorem, it is merely a tautological restatement of ML. It follows that “BB and
ISP ⇒lim1 = 0” is not a statement that can be sharpened or obstructed by geometric
considerations: all its content resides in classical theorems, and ISP contributes nothing.
Preserved reading: ISP is a theorem under finite length and a renaming under infinite
length, and contributes no extra content in either regime. / Common misreading: ISP is
an independent hypothesis requiring geometric verification, and its verification constitutes
the open problem of the programme.
A directional clarification is required to avoid reading redundancy as irrelevance. ISP
redundancy means it supplies no extra content within the vanishing chain, not that the
condition ML/ISP itself can be deleted. The classical theorem in §2.2 assumes ML, and
termwise finiteness furnishes ML via Theorem A′. Therefore the load-bearing step of
the chain is “termwise finiteness ⇒ML”, not ISP itself. The genuine geometric input is
required for the finite asymptotic form (uniform bounds) of §4, not for vanishing. This
division of labour was formulated precisely in §4.5.
5.4 The Location and Consequences of Chain Breakage
Proposition 5.3 (Breakpoint under integer coefficients). [proved] In the integer-coefficient
setting, if only dimQ AN ≤B holds while torsion orders are unbounded, termwise finiteness
fails, Theorem A′ is inapplicable, and the vanishing of lim1 is not governed by the framework
of this paper.
Proof. By (i-b), with only a dimension bound the torsion part may be of type Z/pN,
giving unbounded length. By Proposition 3.6.2 in §3.6, every claim of Theorem A′ assumes
ℓ(AN) < ∞termwise. When this premise fails, the bottom-out argument of (ii) collapses,
and the chain breaks at “finite length”. Whether lim1 vanishes in this regime is not asserted
by the framework; other mechanisms might enforce vanishing, but such mechanisms lie
outside the scope of this chapter.
Preserved reading: a dimension bound alone is insufficient under integer coefficients;
the chain breaks at finite length. / Common misreading: lim1 is necessarily nonvanishing
with only a dimension bound, or the framework of this paper covers that case.
It is critical to emphasise that the consequence of breakage is “inapplicability”, not
“false conclusion”. That the framework fails for unbounded torsion orders does not force
lim1̸ = 0 in that regime. Interpreting “inapplicable” as “counterexample” is an illicit
inference; neither Proposition 3.6.2 in §3.6 nor the present section supports that reading.
5.5 Chapter Conclusions and Risk Statement
The content established in this chapter consists of the six clauses of Proposition 5.1.1
and their proofs; the conjunctive structure of the two conditions in (i-b); the termwisefiniteness premise of the threshold formula M0(N) ≤N + ℓ(AN); that ISP is a theorem
under finite length and a renaming under infinite length; that FHT contributes no content
within the vanishing chain; and the breakpoint caused by a dimension bound alone in the
integer-coefficient setting.
25

Three limitations require careful handling. First, the conclusions of this chapter are
restricted to the N-indexed module category satisfying (AB4∗). Outside this category, the
classical theorem in (iii) fails, the chain collapses, and no claim is made here. Second,
the renaming statement in Proposition 5.1.1(vi) applies only under infinite length; under
termwise finiteness ISP is a theorem rather than a renaming, and the two regimes must
not be conflated. Third, this chapter does not assert that lim1 is necessarily nonvanishing
for unbounded torsion orders under integer coefficients; it only asserts that the framework
is inapplicable. Vanishing in that regime remains open.
In summary, the exact form of collapse can be encapsulated as follows: the load-bearing
step of the vanishing chain is “termwise finiteness ⇒ML”. The substantive contribution
of BB is to deliver termwise finiteness (directly from the dimension bound in the vectorspace case, and from the conjunction of dimension bound and torsion-order bound in the
integer-coefficient case). Classical theorems handle ML ⇒lim1 = 0, and neither ISP nor
FHT contributes extra content within this chain. Uniform bounds purchase the finite
asymptotic form of §4, not vanishing.
[Machine-check ledger for this chapter]: This chapter contains no numerical experiments
or external data sources; all statements follow from theoretical deduction. The concrete
systems appearing in the text (Z/pN, projection towers of vector spaces) are conceptual.
6
Relation to the Geometric Shell
6.1
The Task and Layering of This Chapter
This chapter specifies the exact position of geometric sources within the programme of
this paper. The geometric shell has several sources: tubular-intersection type complex
families, adaptive meshes and finite-element exterior calculus, o-minimal definable families,
persistent cohomology and Vietoris–Rips/Čech families, piecewise-linear discrete dynamics,
and layerwise discrete spaces of discrete evolution equations. In their respective literatures
these shells obtain termwise size bounds through the complexity theory of semialgebraic
and definable families. What this chapter clarifies is: at which link in the chain of this
paper these bounds are actually used, and in what sense the phrase “the same statement”
holds and in what sense it does not.
The conclusion comes first: the only input from the geometric shell to this paper is
the channel of “termwise size bounds”, whose role is to supply termwise finiteness (hence
ML via Theorem A′, and lim1 = 0 via the classical theorem), and in finer situations to
supply uniform bounds (hence finite asymptotic shape via Theorem B). The quantitative
theorems of the respective fields are not instances of the statements of this paper, nor are
they derived by this paper. Below this layering is written as verifiable statements.
6.2
The Unique Channel of Geometric Input
Statement 1 (Geometric input channel). [Proved] The use this paper makes of the
geometric literature has only one channel: they output termwise bounds of the form
dim Hq(KN) ≤B or torsion order ≤B, thereby placing the system under the jurisdiction
of “finite length”. This paper does not transplant any quantitative conclusion of this
literature, makes no new claim about their field theorems, and attaches no new guarantee
to their correctness; their sole role in this paper is to show that the channel “give a bound
for each term’s size” does indeed have standard geometric sources.
26

Meaning preserved: the geometric literature contributes only the input of termwise
size bounds to this paper. / Easily misread as: this paper transplants the quantitative
theorems of this literature, or endorses their correctness.
Here the word “channel” must be made fully precise. The termwise bound itself is
a scalar condition: dim Hq(KN) ≤B is a control on the dimension of each term, and
torsion order ≤B is a control on the order of the torsion part of each term. These two
kinds of condition have already been translated into termwise finiteness or uniform bounds
in (i-a)(i-b) of §2.3 and §5.1, and the subsequent arguments—Theorem A′, the classical
theorem of §2.2, Theorem B—all proceed at the level of abstract inverse systems and
no longer refer back to geometry. Hence the point of action of the geometric input is at
the very front of the chain; once the abstract level is entered, the geometric mechanism
exits the argument. This exit is not a disparagement of geometry but a division of labour:
geometry supplies bounds, the abstract machine turns bounds into vanishing and shape
conclusions.
6.3
The Precise Meaning of “the Same Statement”
Statement 2 (Qualification of “the same statement”). [Proved] The so-called “six shells
carry six instances of the same elementary statement” refers only to the channel that
they all output termwise bounds of the form dim Hq ≤B or torsion order ≤B; the
quantitative theorems of the respective fields (volume estimates, convergence rates, barcode
characterisations) are not instances of the statements of this paper, nor are they derived
by this paper.
Meaning preserved: the six shells share the same statement at the level of “outputting
termwise bounds”. / Easily misread as: the quantitative theorems of the six fields are all
the same statement, or this paper derives their field conclusions.
It must be added that this qualification is necessary. If “the same statement” is read
as “the six field theorems are all the same statement”, two kinds of overreaching inference
arise. The first is to take geometric quantitative conclusions as corollaries of this paper: for
example, the quantitative relation between the incidence patterns of intersection complexes
and the volume of tube unions in the tubular-intersection papers, the convergence rates
that hold uniformly for all refinement histories in adaptive meshes, and the statements
about barcodes in persistent cohomology—these all require independent proofs within
their own fields and are not derived from lim1 = 0. The second is to take the vanishing
conclusions of this paper as a substitute for geometric theorems: lim1 = 0 supplies a
licence to pass from the finite-level statements of a tower to its limit statement, not an
estimate of any geometric quantity. Both kinds of overreaching inference are excluded by
the qualification of Statement 6.2.1.
6.4
Correspondence of Geometric Input with the Two Main
Lines
Statement 3 (Geometric input and the division of the main lines). [Proved] The termwise
bounds supplied by the geometric shell fall, by strength, into two tiers, corresponding
respectively to the two main lines of this paper:
(a) termwise bounds (dim Hq(KN) ≤B for each N, or torsion order termwise ≤B):
via (i-a)(i-b) of §5.1 they give termwise finiteness, via Theorem A′ they give ML, and via
§2.2 they give lim1 = 0. This tier corresponds to vanishing.
27

(b) uniform bounds (supN dim Hq(KN) ≤B, or supN torsion order ≤B): by Proposition 3.6.3 of §3.6 they give termwise finiteness and UL simultaneously, via Theorem
A′ they give vanishing, and via Theorem B they give finite asymptotic shape. This tier
corresponds to vanishing plus shape.
Meaning preserved: geometric bounds, in the two tiers of termwise and uniform,
correspond respectively to the two main lines of vanishing and shape. / Easily misread
as: termwise bounds already suffice to obtain shape conclusions, or uniform bounds are
merely a repetition of termwise bounds.
The boundary between the two tiers must be checked. If under integer coefficients a
termwise bound has only a dimension bound while the torsion order is unbounded, then
by Proposition 5.4.1 of §5.4 the chain breaks at “finite length”, Theorem A′ does not apply,
and vanishing is not under the jurisdiction of the framework of this paper; in this case
the geometric input is insufficient to activate tier (a). The case of uniform bounds is
analogous: under integer coefficients a uniform bound must be split into a dimension
bound and a torsion-order bound, and only when both are present does it fall into tier
(b). This boundary is the link most easily overlooked at the junction between geometric
input and the abstract machine; this chapter lists it explicitly, lest “a bound was given”
be misread as “a sufficient bound was given”.
6.5
Independence of Field Quantitative Conclusions
Statement 4 (Independence of field theorems). [Proved] A field-specific theorem must
be proved independently of the limit machine. For example, the tubular-intersection
papers require the quantitative relation between the incidence patterns of intersection
complexes and the volume of tube unions; the adaptive-mesh papers require convergence
rates that hold uniformly for all refinement histories; the persistent-cohomology papers
require statements about barcodes. None of these is derived from lim1 = 0, and this paper
does not claim to derive them.
Meaning preserved: field quantitative theorems must be proved independently and
are not derived by the limit machine of this paper. / Easily misread as: the vanishing
conclusions of this paper can replace quantitative proofs within a field.
The significance of this item lies in drawing the boundary of responsibility. The
limit machine of this paper answers only the question “can finite-level statements pass
to the limit statement”, and the answer is: yes, under the premise of termwise finiteness
(or uniform bounds), the licence being provided by lim1 = 0. It does not answer any
question of estimating geometric quantities. To conflate the two is either to overestimate
the conclusions of this paper (believing that geometric quantitative theorems have been
derived) or to underestimate the role of geometry (believing that geometry is merely
decorative). The correct reading is: geometry supplies bounds, this paper supplies the
transition licence; each performs its own function, and neither can be dispensed with.
6.6
Conclusions of This Chapter and Risk Statement
The content established in this chapter is: the unique channel of geometric input is
termwise size bounds (Statement 6.1.1); “the same statement” holds only at the level
of outputting termwise bounds (Statement 6.2.1); geometric bounds, in the two tiers
of termwise and uniform, correspond respectively to the two main lines of vanishing
28

and shape (Statement 6.3.1); field quantitative theorems must be proved independently
(Statement 6.4.1).
There are three limitations to be treated with caution. First, this chapter does not
claim that the quantitative conclusions of the geometric literature can be derived by this
paper, nor does it attach any new guarantee to their correctness; the threefold qualification
of Statement 6.1.1—“no transplanting, no claiming, no endorsing”—must be observed to
the letter. Second, the two-tier correspondence of Statement 6.3.1 presupposes, under
integer coefficients, that a dimension bound and a torsion-order bound are both present;
when only a dimension bound is available the chain breaks, and this chapter makes no
claim as to whether vanishing holds or fails in that case. Third, the division of labour
“geometry supplies bounds, this paper supplies the transition licence” is relative to the
framework of this paper; beyond the N-indexed model categories satisfying (AB4*), the
transition licence itself fails, the division of labour lapses, and this chapter makes no
assertion.
In summary, the relation between the geometric shell and this paper can be stated
precisely as follows: the geometric shell enters this paper through the unique channel of
termwise size bounds, and its point of action is to supply termwise finiteness or uniform
bounds; the abstract machine of this paper turns termwise finiteness into vanishing and
uniform bounds into vanishing plus shape; the quantitative theorems of the respective fields
lie outside this channel and must be proved independently. Reading “the same statement”
as “the same channel” is precise; reading it as “the same field theorem” overreaches.
[Machine-check note for this chapter] This chapter has no numerical experiments and
no external data sources; all statements are theoretical derivations and conceptual layering.
The names of geometric shells appearing in the text serve only to identify the sources of
the input channel and do not constitute citation or endorsement of their field conclusions;
the source is registered as “machine check of this paper (self-verified)”.
7
Boundaries and Open Problems
7.1
The task and position of this chapter
This chapter fixes two things: where the boundary of the present framework lies, and
which problems remain open beyond that boundary. The boundary has two senses. The
first is the categorical boundary: all statements of this paper hold within the N-indexed
R-Mod and (AB4*) category; outside this category the classical theorem does not apply
and the chain fails. The second is the length boundary: Theorem A′ — from the upper
bound (i) to the counterexample (v) — depends throughout on termwise ℓ(AN) < ∞;
in the integer-coefficient case this premise is not met by a dimension bound alone and
requires a torsion-order bound as well. Between the two boundaries lies a cross-cutting
gap: when the torsion part of a geometric system grows unboundedly with N, the system
lies both inside the category and outside termwise finiteness; the present framework does
not apply to it, and whether it genuinely produces nonzero lim1 in a geometric way is
the open problem recorded in this chapter. In what follows, the boundaries and the open
problem are written as verifiable statements, with the epistemic status of each made
explicit.
29

7.2
The categorical boundary and the length boundary
Proposition 7.1 (Precise location of the length boundary). [proved]. Within the Nindexed R-Mod and (AB4*) category of this paper, the entire content of Theorem A′
depends on termwise ℓ(AN) < ∞. The location of the boundary is marked precisely
by Theorem A′ (v): for the inclusion tower piZ, the image chain never stabilises and
lim1 ∼= Zp/Z̸ = 0, whereas every finite-group tower is automatically ML with lim1 = 0.
Within this category, “termwise finite with lim1̸ = 0” cannot occur; the entirety of the
sources of nonzero lim1 is infinite length of the terms.
Proof. The first half is a restatement of Theorem A′ (v). For the second half: suppose
each term AN has finite length; then by Theorem A′ (i) the number of strict descents of
the image chain satisfies s(N) ≤ℓ(AN) −ℓ(SN) < ∞, so the image chain bottoms out
in finitely many steps and ML holds; by the classical theorem of §2.2 (in the N-indexed
module category under (AB4*), relying on level D1) one obtains lim1 = 0. Hence “termwise
finite with lim1̸ = 0” is impossible within this category. The boundary example piZ has
infinite length, hence lies outside the premises of Theorem A′; its lim1̸ = 0 shows precisely
that the length premise cannot be dispensed with.
Preserved content: within the N-indexed R-Mod and (AB4*) category, the source
of nonzero lim1 is infinite length of the terms. Easily misread as: the conclusion holds
for arbitrary Abelian categories and arbitrary index sets, or infinite length alone suffices
to produce nonzero lim1.
Two qualifications must be emphasised as indispensable.
First, “(AB4*)” is the
condition of applicability of the classical theorem; without this condition, the step ML ⇒
lim1 = 0 fails and the location of the boundary changes accordingly; this chapter makes
no extra-categorical assertion. Second, “all sources” is meant within the said category;
outside the category, other mechanisms producing nonzero lim1 may exist, which this
paper does not cover. Reading Statement 7.1.1 as an unconditional universal jurisdiction
principle is overreach.
7.3
Restating the boundary: termwise finiteness versus uniform
bounds
Proposition 7.2 (Termwise finiteness does not imply UL). [proved]. Termwise finite
length does not imply the uniform length bound UL; UL implies termwise finiteness. The
witness is AN = Z/pN with the quotient maps: each term is finite while the lengths are
unbounded, and s(N) = N is unbounded.
Proof. That UL implies termwise finiteness follows directly from the definition. For the
converse, the witness AN = Z/pN is a finite Abelian group with ℓ(AN) = N < ∞, hence
termwise finite; but supN ℓ(AN) = ∞, so UL fails, and by Remark 3.4.2 one has s(N) = N
unbounded. This example lies within the termwise-finiteness premise, so it is not the
length-boundary example of Section 7.1 but a witness to the intermediate layer between
termwise finiteness and uniform bounds.
Preserved content: there is a genuine intermediate layer between termwise finiteness
and UL. Easily misread as: termwise finiteness automatically yields a uniform bound, or
the existence of the intermediate layer already constitutes a counterexample to Theorem
A′.
30

This distinction is crucial for the open problem of this chapter. The length-boundary
example of Section 7.1 (piZ) lies outside the termwise-finiteness premise; the intermediatelayer example of Section 7.2 (Z/pN) lies inside the termwise-finiteness premise but does
not satisfy UL. Both produce an “unbounded” phenomenon, but of different kinds: the
former disables Theorem A′, while the latter disables the asymptotic-form conclusion of
Theorem B while Theorem A′ remains valid. Confusing the two misreads “intermediate
layer” as “boundary counterexample” and thereby misjudges the applicable range of the
present framework.
7.4
Open problem: geometric families with unbounded torsion
growth
Remark 7.3 (Open problem). [programmatic]. Does there exist a geometrically sourced
family of filtered systems such that the torsion part of Hq(KN; Z) grows unboundedly
with N, so that lim1̸ = 0 occurs in a geometric way rather than being produced by an
algebraic construction (such as piZ)? This paper makes no decidability claim whatsoever:
it does not claim to have verified any concrete family, nor does it claim that the problem
has an algorithmic solution in any sense. It is recorded as an open problem.
Preserved content: the problem asks whether geometrically sourced unbounded
torsion growth can produce nonzero lim1. Easily misread as: this paper has verified
that some class of geometric families has unbounded torsion growth, or that the problem
has been solved by this paper.
This open problem must be put in explicit correspondence with item (i-b) of §5.1. In
the integer-coefficient case, BB must be split into two bounds, “dimQ Hq ≤B” and “torsion
order ≤B”; together they give finite length. When only the dimension bound holds while
the torsion order is unbounded, the chain of §5 breaks at “finite length”: Theorem A′ does
not apply, and the vanishing of lim1 is not under the jurisdiction of the present framework.
What Statement 7.3.1 asks is precisely whether this broken-chain situation can be realised
from a geometric source: if such a geometric family exists, the present framework does
not apply to it and whether lim1 is nonzero requires independent determination; if no
such family exists, then every geometrically sourced integer-coefficient system falls within
termwise finiteness and is covered by the present framework. The determination of neither
branch is given by this paper. This is the geometric-side formulation of the algebraic gap
“a dimension bound alone is insufficient; a torsion-order bound is required”.
It must further be explained why this is “the only gap through which the vanishing
problem re-meshes with geometric content”. In the vector-space case, or in the integercoefficient case with bounded torsion order, the geometric input is fed through the channel
of §6 into termwise finiteness, vanishing is borne by the classical theorem, and the geometric
mechanism exits the argument; here the meshing between the vanishing problem and
geometric content is loose — geometry only supplies bounds and does not participate in
the determination of vanishing. Only when the torsion order is unbounded can vanishing
come to depend on the deep structure of the geometric family rather than merely on the
existence of bounds, and the meshing becomes tight. Statement 7.3.1 records precisely
this possible tight meshing point. This paper makes no tendentious claim about it: it
neither conjectures existence nor conjectures nonexistence.
31

7.5
The boundary of the pass: after lim1 = 0
Proposition 7.4 (The boundary of the pass). [proved]. lim1 = 0 issues exactly one pass:
the transition from layer-by-layer statements about a tower to a statement about its limit.
The domain conclusions after the pass — volume estimates, convergence rates, barcode
characterisations — must each be proved independently within their own domains. The
limit machine is blind to geometry: it does not “see” tubes, meshes, or sample points; it
sees only the module structure of each term and the transition maps. The output boundary
of the present framework is therefore a clean division of labour: vanishing is governed by
termwise finiteness, asymptotic form by uniform bounds, and all quantitative geometry by
the respective domains.
Preserved content: lim1 = 0 provides only the transition licence from layers to
the limit, not any quantitative geometric conclusion. Easily misread as: lim1 = 0 can
replace quantitative proofs within a domain, or geometry in this paper is mere decoration.
This division of labour must be aligned with the dichotomy of §4.5. Vanishing is
governed by termwise finiteness (items (i-a) and (i-b) of §5.1 supply termwise finiteness,
and §2.2 supplies lim1 = 0); asymptotic form is governed by uniform bounds (Theorem
B of §4); the two are joined by the bridge of Proposition 3.6.3 in §3.6. What Statement
7.4.1 adds is the third block: quantitative geometry is governed by the respective domains,
neither by termwise finiteness nor by uniform bounds. The three blocks together constitute
the complete output boundary. Moving the conclusion of any one block to another is
overreach: deducing volume estimates from lim1 = 0 is overreach, and deducing vanishing
in the unbounded-torsion case from uniform bounds is equally overreach.
7.6
Conclusions and caveats of this chapter
What this chapter establishes is: the length boundary and categorical qualification of
Statement 7.1.1; the separation of termwise finiteness from UL in Statement 7.2.1; the
open problem of Statement 7.3.1 and its correspondence with item (i-b) of §5.1; and the
boundary of the pass and the three-block division of labour of Statement 7.4.1.
There are four limitations to be handled with care. First, the “all sources” of Statement
7.1.1 is restricted to the N-indexed R-Mod and (AB4*) category; this chapter makes
no assertion about the extra-categorical situation. Second, Statement 7.3.1 is an open
problem carrying the [programmatic] tag and must not be cited by any downstream
argument as an established premise; this paper neither conjectures its answer to be
yes nor conjectures it to be no. Third, the correspondence between Statement 7.3.1
and item (i-b) of §5.1 is two formulations of the same gap (the algebraic side and the
geometric side), not two independent problems; treating the two as separate problems
to be solved individually may produce duplication or omission. Fourth, the three-block
division of labour of Statement 7.4.1 presupposes that the present framework holds; when
the framework fails (e.g. unbounded torsion order with an existing geometric family), the
division itself needs re-examination, a situation this chapter does not cover.
In sum, the boundary of this chapter can be summarised as two layers plus one gap:
within the categorical boundary (the N-indexed module category under (AB4*)) and the
length boundary (termwise ℓ(AN) < ∞), the present framework holds; the unboundedtorsion case at the cross of the two boundaries is the gap, whose geometric realisability is
an open problem; and the output boundary of the framework is the three-block division
of vanishing, form, and quantitative geometry, each governed by its own authority and
32

not interchangeable. Reading these three layers correctly renders both the applicable and
the inapplicable ranges of the present framework precise.
[Machine-check note for this chapter].
This chapter contains no numerical
experiments and no external data sources; all statements are theoretical derivations and
boundary registrations. The concrete systems appearing in the text (piZ, Z/pN) serve as
conceptual separations and constructive witnesses and do not constitute measurement data;
the source registration is “machine check of this paper (self-verification)” and is not used
as a theorem constant. Statement 7.3.1 is an open problem carrying the [programmatic]
tag; it is not a theorem and is not cited by any argument of this chapter.
7.7
Internal textual commitments and epistemic bookkeeping
This section gathers the meta-level internal-consistency constraints of the whole text;
it belongs to the class of [registration]-type meta notes and does not participate in the
chain of mathematical derivation. The section as a whole sits at the meta-framework
level (denoted level F0) and serves to align the bookkeeping of the structural level (F1),
the derivation level (F2), and the instance level (F3) of the whole text; it produces no
derivation-level mathematical theorem and yields no instance-level object.
Bookkeeping constraints on labels. The three-family label methodology establishes
a set of internal commitments: the label of a numbered statement must match the actual
proof-bearer of the statement. If a statement is tagged [proved], then either the main
text and the appendices carry a closed proof chain, or an external classical reference is
cited explicitly with the note “this paper is a sketch / overview”, and a sketch must not
be written up as if it were a complete self-contained proof. Meta statements (boundary
explanations, lists of non-claims, methodological conventions) are assigned to [registration]
and are no longer forcibly attached to [proved]. The [measured] tag is attached only to
numerical readings actually appearing in the main text; the abstract may not fabricate
reading types absent from the main text and claim the tags are attached. This paper
contains no Betti readings, so the corresponding formulations in the abstract have been
synchronously corrected, and the main text likewise carries no such entries. The sentence
“length-bound numerics and Betti readings are both tagged [measured]” that once appeared
in the abstract has been rewritten under the corrected-abstract commitment constraint of
§1.5.
Bookkeeping constraints on constructed examples. Every explicitly constructed
inverse system example must satisfy: the textual description of the example agrees with
the mathematical recalculation of the construction. If there is a discrepancy between the
description and the recalculation, the textual description is revised, or the construction is
replaced. Examples belong to instance-level objects; when a recalculation mismatch occurs
at the instance level, the instance description is corrected in priority, and the derivationlevel theorem assertions are not altered upward. For the second example of §4.3.1: the
original wording “project the first N −1 coordinates and then re-embed” recalculates to
SN = 0 and cannot realise “dim SN approximately N −1 and unbounded”; the passage
has been replaced according to the recalculation with the witness family AN = FN,
ρ(N, N + 1)(x1, . . . , xN+1) = (x1, . . . , x⌈N/2⌉, 0, . . . , 0), which achieves dim SN = ⌈N/2⌉
unbounded and satisfies termwise finiteness, lim1 = 0, and failure of UL. The replacement
alters only the instance-level description and does not alter the assertions of Theorem B
or Proposition 4.3.1.
Constraints on correction records and snapshots of the main text. Falsification
33

and correction records record conceptions from historical construction snapshots, not the
state of the current main text. Therefore every record must explicitly distinguish: which
conceptions have been implemented in the current main text, and which are conceptions of
old versions with no corresponding entity in the current main text. It is forbidden to treat
the assets of an old snapshot as entities existing in the current main text; if the comparison
tables or stratification tables described in a correction record have no entity in the current
main text, the entry is marked “historical snapshot, not implemented in the main text”
and cannot be treated as a valid asset of the main text. This clause addresses cross-level
bookkeeping inconsistency: old-version snapshots are historical products and must not
be mixed into the entities of the current main text; this is an internal documentation
bookkeeping debt that requires no change to mathematical conclusions, only meta-level
marking and isolation.
Bookkeeping constraints on terminology and notation. The same concept may
not carry two mutually incompatible naming systems simultaneously without explanation;
if two naming schemes exist, the correspondence must be stated explicitly, one must be
chosen as the main naming of the main text, and the other must be marked as an alias /
historical scheme. This paper contains two “three-axiom” namings: one is (BB / FHT /
ISP); the other is “termwise finite generation / homological finiteness / compactness shell”.
The two do not correspond one-to-one; the main text uniformly adopts (BB / FHT / ISP)
as the main naming, and the second set serves as a historical alternative, stated only
within the falsification and correction records and not mixed into theorem statements.
Naming, numbering, and appendix attribution belong to the structural level; dangling
references are forbidden: if a lemma, stratification comparison table, or a numbered item
such as E.1 has no entity in the main text or appendices, the numbered reference is deleted
or the entity is supplied. The appendices of this paper stop at A / B / C; Appendix E
does not exist, and all references to E.1 have been removed.
Bookkeeping constraints on the dependency grading D0 / D1 / D2. §1.4
introduces the D0 / D1 / D2 dependency grading; every proposition using D1 or D2
dependencies must state the dependency level and the downgrade condition explicitly
inside the proposition; writing merely “by such-and-such theorem” is not allowed. D2
(Adamaszek–Adams) is not actually invoked by the argument chain of the main text of
this paper, so the D2 dependency is marked as a reserve reference, not used in the core
proof chain; its bibliographic entry is likewise not registered, and if it is invoked in the
future it must be supplied at the same time.
Preserved content: this section is internal-consistency bookkeeping; it produces no
new mathematical proposition and serves to align the mutual consistency of the main
text, labels, examples, correction records, and terminology naming. Easily misread as:
this section contains new mathematical theorems or conjectures.
This subsection is followed by Chapter 8 (the rewritten conclusion).
8
Conclusion
8.0 The task of this chapter
This chapter consolidates the mathematical conclusions of the whole paper, and at the
same time makes explicit the premises, category boundaries, and epistemic bookkeeping
constraints of each conclusion.
The core of the paper distinguishes two levels: termwise means that for each N one
34

has ℓ(AN) < ∞; a uniform length bound UL means supN ℓ(AN) ≤L < ∞. UL implies
termwise finiteness, but termwise finiteness does not imply UL; the witness is AN = Z/pN
with transition maps the quotient maps modulo pN (Proposition 3.6.1, Statement 7.2.1).
The two main lines divide the labour: vanishing falls under the jurisdiction of termwise
finiteness; finite asymptotic shape falls under the jurisdiction of a uniform length bound;
the bridge of Proposition 3.6.3 activates both lines simultaneously.
Bookkeeping reminder in advance: the mathematical conclusions of this chapter do not
include meta-level bookkeeping constraints; the meta-level labels, examples, correction
snapshots, and terminology constraints are found in §7.6. This chapter belongs to the
derivation layer and the instance layer, §7.6 belongs to the meta-framework layer; the
two have separate responsibilities, so that meta-constraints are not mixed into theorem
assertions.
8.1 First group: depth of Theorem A′ — exact characterisation of
the quotient structure
Statement 8.1.1 (depth — characterisation of the quotient structure) [proved].
Let
{AN, ρ(N, M)} be an N-indexed inverse system of left R-modules, each term satisfying
ℓ(AN) < ∞. Write SN = T
M≥N im ρ(N, M), and let s(N) be the number of strict descents
of the image chain im ρ(N, N) ⊇im ρ(N, N + 1) ⊇· · · . Then:
(i) upper bound: s(N) ≤ℓ(AN) −ℓ(SN), and one may take the threshold M0(N) ≤
N + s(N);
(ii) necessary and sufficient condition for equality: each strict quotient im ρ(N, M)/
im ρ(N, M + 1) is simple, equivalently the image chain from AN to SN is itself a Jordan–
Hölder chain;
(iii) realisability: for integer pairs (a, s) with 0 ≤s ≤a, over a field and over cyclic
p-groups there exist a module of length a and an inverse system realising s(0) = s and
ℓ(S0) = a −s; over a general ring this paper obtains only necessary conditions and does
not claim a necessary and sufficient characterisation;
(iv) UL ⇒UD (uniform depth bound), but the converse fails; the infinite-length
example used for the separation serves only for conceptual separation and does not fall
within the premises of Theorem A′;
(v) boundary: over Z the inclusion tower piZ gives lim1 ∼= Zp/Z̸ = 0; the terms of this
tower have infinite length and lie outside the premises of Theorem A′; a tower of finite
groups is necessarily termwise finite, hence automatically ML, and lim1 = 0.
What is preserved: under the premise of termwise finiteness, the number of strict
descents of the image chain is controlled by the length difference; equality corresponds to
the image chain being a Jordan–Hölder segment. / Commonly misread as: the theorem
holds for terms of infinite length; uniform depth is equivalent to uniform length.
The premises cannot be omitted: ℓ(AN) < ∞holds for each N, otherwise the length
difference ℓ(AN) −ℓ(SN) is of the form ∞−∞and the expression is undefined; at the
same time Artinianness fails and the image chain need not reach bottom. (iii) is not a
necessary and sufficient characterisation over a general ring; the separating example of
(iv) (AN = Z, ρ = id) has infinite length in every term and serves only to separate UD
from UL, and does not enter the premises of Theorem A′.
35

8.2 Second group: the finite asymptotic shape purchased by a
uniform bound
Statement 8.2.1 (shape conclusion of a uniform bound) [proved]. Let {AN, ρ(N, M)}
be an N-indexed inverse system of F-vector spaces with dim AN ≤B for all N. Write
SN = T
M≥N im ρ(N, M) and dN = dim SN.
(i) SN is a subspace and dim SN ≤B; there exists M0(N) ≤N + B such that
im ρ(N, M) = SN whenever M ≥M0(N);
(ii) ρ(N, M)(SM) ⊆SN for N ≤M; and ρ(N, M)|SM is surjective when M ≥M0(N);
(iii) dN is eventually constant with value d∗≤B; for fixed N and M sufficiently large,
ρ(N, M)|SM is an isomorphism;
(iv) for fixed N and M sufficiently large, AM = SM ⊕ker ρ(N, M), and the map is an
(isomorphism, 0) block under this decomposition.
Important: without a uniform bound, (iii) and (iv) may fail entirely, yet one may
still have lim1 = 0; the coordinate-projection tower AN = FN is the standard witness
(Proposition 4.2.1).
In the case of integer coefficients, obtaining finite length requires controlling both the
Q-dimension and the order of the torsion; a dimension bound alone does not suffice for
finite length (Registration 2.7.3 in §2.7). A uniform bound is a sufficient condition, not a
necessary one: there may exist systems without a uniform bound that nonetheless exhibit
finite asymptotic shape, and this paper makes no assertion about them. The direct-sum
decomposition of (iv) holds for fixed N and sufficiently large M; the roles of N and M
cannot be interchanged.
What is preserved: a uniform dimension bound sufficiently guarantees that the stable
kernel is attained, that the dimension is eventually constant, and the far-zone isomorphism–
zero-block direct-sum decomposition; but a uniform bound is not a necessary condition
for the shape conclusions. / Commonly misread as: lim1 = 0 automatically implies finite
asymptotic shape.
8.3 Third group: the exact shape of the collapse of the
three-axiom programme
Statement 8.3.1 (exact shape of the collapse) [proved]. Let AN = Hq(KN) be modules
over a ring. Then:
(i-a) vector spaces: dim AN ≤B directly gives ℓ(AN) ≤B, and termwise finiteness
and UL hold simultaneously;
(i-b) integer coefficients: BB must be split into two items — “dimQ AN ≤B” and
“the order of the torsion is bounded by B” — and only together do they imply termwise
finiteness; with a dimension bound alone and unbounded torsion order, termwise finiteness
fails and the chain of the present framework breaks;
(ii) under the premise of termwise finiteness: finite length ⇒ML, i.e. ISP; the proof
uses only module theory and introduces no geometric input;
(iii) ISP ⇒lim1 = 0: this holds in the category of N-indexed modules over R satisfying
(AB4*), by appeal to the classical ML vanishing theorem (dependency level D1);
(iv) under the two complete conditions (i-a) or (i-b), BB ⇒lim1 = 0 with threshold
M0(N) ≤N + ℓ(AN), the premise still being termwise finiteness;
(v) FHT (finite homotopy type) adds nothing new to the vanishing chain; finite length
already implies finite generation;
36

(vi) in the general case of terms of infinite length, ISP is merely another name for ML
and carries no independent geometric hypothesis.
What is preserved: under the premise of termwise finiteness, the real contribution of
BB is to supply termwise finiteness; vanishing is borne by the classical ML theorem; ISP
under this premise is a theorem rather than an open geometric hypothesis. / Commonly
misread as: under integer coefficients a dimension bound alone suffices to imply finite
length; ISP is always an independent conjecture requiring geometric verification.
Key distinction: in the termwise finite case, ISP is a theorem; in the infinite-length
case, ISP is only a renaming of ML. With integer coefficients and only a dimension bound
the chain breaks, and the present framework does not apply, but this is not the same as
asserting that lim1 must then be nonzero; to read “does not apply” as “counterexample” is
an inference beyond the boundary.
8.4 Fourth group: the geometric channel, boundary localisation,
open problems
Statement 8.4.1 (the geometric input channel) [proved]. The sole channel through which
geometric wrappers (tubular intersections, adaptive meshes, o-minimal definable families,
Vietoris–Rips, etc.) enter the abstract inverse-system arguments of this paper is: the output
of termwise size bounds (dimension bounds or torsion-order bounds). The quantitative
theorems of the geometric domains themselves (volume, convergence rates, barcode
characterisations) are not derived in this paper, and this paper does not endorse these
domain theorems. The phrase “several geometric wrappers share the same statement”
means only that they all output termwise bounds through this one channel; it does not
mean that all quantitative conclusions of the respective domains are the same proposition.
Statement 8.4.2 (length — category boundary) [proved]. Within the category of
N-indexed R-Mod satisfying (AB4*): a termwise finite inverse system is necessarily ML,
hence lim1 = 0; within this category, the only source of nonzero lim1 is that the terms
themselves have infinite length. The inclusion tower piZ is the algebraic witness of this
boundary, not a geometric family.
Statement 8.4.3 (open problem) [programmatic]. Does there exist a filtered family of
geometric origin such that the torsion order of its integral homology grows unboundedly
with the number of layers, thereby realising unbounded torsion order at the geometric level
and falling outside the scope of the present framework? This paper makes no decidability
claim; the question is recorded only as an open problem, tagged [programmatic], and
is forbidden as a premise for downstream arguments. This question is the geometric
realisation version of the gap in Statement 8.3.1 (i-b).
Statement 8.4.4 (passport boundary) [proved]. lim1 = 0 provides exactly one thing:
permission to pass from propositions about the finite layers layer by layer to the limit
object; after the limit, all geometric quantitative conclusions must be proved independently
within the corresponding geometric domain; the limit machine itself is blind to geometric
detail.
8.5 Status of this paper and list of non-claims [registration]
Statement 8.5.1 (status of this paper) [registration]. ML ⇒lim1 = 0, and finite length
⇒ML, are themselves elementary classical results of homological algebra. The new
contributions of this paper are three: first, the depth–quotient equivalence characterisation
37

of Theorem A′, including the equality condition, the realisable family, and the UL/UD
separation; second, the explicit decomposition of the collapse chain of the three-axiom
programme, distinguishing the two routes of vector spaces and integer coefficients and
making clear that ISP is a theorem under the premise of termwise finiteness; third, precise
boundary localisation: vanishing belongs to termwise finiteness, asymptotic shape to
uniform bounds, quantitative geometry to the respective domains, together with the
distinction between algebraic witnesses and geometric open problems.
Statement 8.5.2 (list of non-claims) [registration]. This paper does not claim:
(a) any conclusion concerning high-dimensional image stabilisation as a geometric
property;
(b) Kakeya-type measure estimates;
(c) any general decidability assertion;
(d) direct derivation of domain quantitative theorems of geometric wrappers, nor does
it endorse their correctness;
(e) that lim1 is necessarily nonzero in the case of unbounded torsion order; this paper
states only that the framework does not apply there;
(f) corresponding conclusions for general Abelian categories beyond (AB4*).
What is preserved: the scope of the claims of this paper is limited to the two main lines
of vanishing and shape for abstract inverse systems and their boundaries. / Commonly
misread as: this paper covers geometric quantitative conclusions, decidability, or transcategorical situations.
8.6 Risks and limitations of the whole paper
Restriction on all mathematical conclusions: N-indexed, R-Mod; dependent on (AB4*)
(automatically satisfied by R-Mod); beyond this category this paper makes no assertion.
Integer coefficients: finite length is equivalent to a finite Abelian group, requiring both
a dimension bound and a torsion-order bound; with only a dimension bound the chain
breaks and the present framework does not apply. This is “the framework does not apply”,
not “the conclusion is false”.
The realisability part (iii) of Theorem A′ holds fully only over a field and over cyclic
p-groups; over a general ring only necessary conditions are obtained, and no necessary
and sufficient characterisation is claimed.
Statement 8.4.3 is an open problem [programmatic] and may not serve as a premise
for argument; this paper does not guess the answer.
Meta-bookkeeping constraints (labels, examples, correction snapshots, naming conflicts)
are found in §7.6; they are not mathematical theorems, but they maintain the internal
consistency of the whole paper.
In summary, the conclusions of the whole paper may be summarised in three layers. The
first layer is the exact characterisation under the premise of termwise finiteness: Theorem
A′ gives that depth is controlled by the length difference, that equality corresponds to the
image chain being a Jordan–Hölder segment, and the separation of UL from UD. The
second layer is the shape characterisation under the premise of a uniform bound: Theorem
B gives that the stable kernel is attained in finite time, that the dimension is eventually
constant, and the isomorphism–zero-block decomposition, and that a uniform bound is
sufficient but not necessary. The third layer is the programme and its boundaries: the
load-bearing position of the vanishing chain of the three-axiom programme is “termwise
finite ⇒ML”, and ISP and FHT supply nothing extra; geometry supplies only termwise
38

size bounds, and the boundary lies in length rather than in the coefficient ring; the
geometric realisability of unbounded torsion growth is an open problem, on which this
paper makes no judgement. Each of the three layers has its premises and its boundaries;
to read the premises clearly is to read the scope of application clearly.
[Machine-check note for this chapter] This chapter has no numerical experiments and
no external data sources; all statements are theoretical derivations and registrations of
conclusions; the concrete systems appearing in the text (Z/pN, piZ, FN) are all conceptual
separations and constructive witnesses, do not constitute measured data, are registered
as to source as “machine check of this paper (self-verified)”, and are not used as theorem
constants.
Statement 8.4.3 is an open problem tagged [programmatic]; it does not
constitute a theorem and is not cited by any argument of this chapter.
Falsification and correction record
Bookkeeping note:
this section records ideas that were once envisaged during the
construction-history stage and later falsified; some of these ideas were never implemented
in the current main-text version and are historical snapshots. Each entry distinguishes
three items: the original idea (old construction version), the falsification mechanism, and
the assetisation destination (noting either “implemented in the current main text” or
“historical snapshot only, no entity in the current main text”). This subsection belongs to
[registration] meta-bookkeeping, sits at the meta-framework layer, is devoted to storing
snapshots of old-version ideas, and is isolated from the entities of the current main text, so
that historical ideas are not misread as current main-text content and do not participate
in mathematical derivation.
Entry one. Original idea (old construction): the finite-length condition can be replaced
by termwise finite generation, and under integer coefficients the two are equivalent.
Falsification mechanism: this equivalence holds only for field coefficients. Z is singly
generated, yet contains a strictly descending and non-terminating submodule chain
2Z ⊋4Z ⊋8Z ⊋· · · , hence is not Artinian and has infinite length; finite generation
preserves only the Noetherian property, not the Artinian property, whereas the existence
of a length requires both simultaneously. The consequence is not loose wording but a
misplaced criterion: every layer of the tower may be termwise finitely generated while
the image chain still descends strictly infinitely many times, and the non-vanishing of
lim1 is borne precisely by this infinite descent; if “termwise finite generation” is taken as
“finite length”, the criterion is misused as “infinite descent can already be excluded”, and
the phenomenon described by the negative theorem is judged to lie outside the scope
of application and thus excluded as a counterexample, whereas it is in fact a positive
example within that scope. This misplacement can be removed only by stratification and
coefficient restrictions. Assetisation destination: implemented in the current main text,
with the substantive content distributed over §2.3 (the Noether–Artin double condition
for length and the Z-module equivalence), §2.4 (the separation of termwise finiteness from
UL), Registration 2.7.3 (BB under integer coefficients must be split into the dimension
bound and the torsion-order bound), §5.1 (i-b) and Proposition 5.4.1 (location of the
broken chain), with the infinite descending chain in Z as the witness that stratification
is impossible. The old construction draft used a set of stratified names F1/F2/F3; this
paper sets up no separate correspondence table for these names, and that set of names
appears only at the bookkeeping layer as aliases, not as entities of the main text.
Entry two. Original idea (old construction): Theorem A′ has five segments, and
39

the main text already contains a segment-by-segment annotation of dependency levels
for all five; the old correction record describes “(iv)(v) conditionalised, already listed
separately in the main text”. Falsification mechanism: the current main text contains
no table of dependency levels for five segments as described by the old idea; the old
correction record describes an old-version snapshot, not the state of the current main
text. Treating the conditional segment and the self-contained segment as equally strong
would make “under the premise that the lifting theorem holds, depth corresponds to the
quotient structure” be read as “depth corresponds to the quotient structure”, with the
condition silently deleted by the reader; such misreading does not change the truth of the
theorem but changes its scope of application, and cannot be detected from the surface
of the text. Assetisation destination: historical snapshot only; the current main text
does not implement this table (and will not add it retroactively). The current main text
discharges the duty of dependency annotation through the D0/D1/D2 dependency grading
of §1.4 and the item-by-item textual explanations in the subsections of §3: §§3.1–3.3 are
self-contained segments (using only length, monotonicity of the image chain, and the
direction of compatibility), while §§3.4–3.5 explicitly annotate D1 where classical theorems
are involved. §7.6 has registered this “version–main-text disconnection”.
Entry three. Original idea (old construction): a Lemma E.1 exists and can be cited in
the main text. Falsification mechanism: the current appendices stop at A/B/C; there is no
Appendix E and no entity Lemma E.1; this is a dangling number, not a naming preference.
The harm of dangling citations is transmissible: it makes arguments depending on E.1
formally complete while substantively missing a premise, and if later someone, on the
grounds that “it has already been cited”, refrains from rechecking, the gap is solidified
into part of the style. Completeness is a joint proposition about “every number has an
entity, and every entity is cited”, and can be checked only item by item for existence and
for being cited; it cannot be inferred from continuity of numbering or uniformity of style.
Assetisation destination: implemented in the current main text; all citations of E.1 have
been deleted; Appendix D serves as a bookkeeping note and retains no empty appendix
number; any triple inconsistency in which the number exists, the entity does not, and a
citation exists is uniformly treated as unclosed and may not be released under the name
of “only a minor revision”.
Entry four. Original idea (old construction): the two sets of names for the three
axioms correspond one-to-one (BB/FHT/ISP and “termwise finite generation/homological
finiteness/compactness wrapper”). Falsification mechanism: the two sets of names cannot
be mapped strictly one-to-one and belong to two different historical schemes; if used side
by side, the reader will take the two sets of conditions as different formulations of the same
set of hypotheses, and thus carry conclusions that hold only under the first set over to
the second. Assetisation destination: implemented in the current main text; the primary
naming of the main text is fixed as BB/FHT/ISP; the second set of names is a historical
alternative, appears only in this correction record, and is no longer mixed into theorems
and propositions; §7.6 has established naming bookkeeping constraints requiring that the
same concept not be used under two sets of names simultaneously without explanation.
Entry five. Original idea (old construction): Appendix B.2’s “taking the tail to be zero
yields compatibility” requires no special treatment of the issue that the supremum of the
thresholds need not be finite; the sketch already constitutes a complete proof. Falsification
mechanism: the supremum of the pointwise M0(N) over N need not be finite and cannot
be taken directly as a global uniform threshold; the correct procedure is to choose an
increasing sequence KN for diagonalisation, first completing the uniform choice, and then
40

verifying layer by layer that the forward images land inside the already-determined image
chain; “taking the tail to be zero” is an operation performed after the uniform choice is
complete and cannot serve as the starting point. The old sketch moved the condition
to be proved into an inconspicuous position, so that the reader would mistakenly think
compatibility is given for free by the free choice of coefficients. Assetisation destination:
implemented in the current main text; Appendix B.2 has been rewritten as “outline of the
proof idea”, explicitly annotated as not providing a complete self-contained independent
proof, with the complete rigorous proof citing Weibel §3.5 and Roos 1961, and the key
gap of the diagonalisation choice has been supplied; the main text and the abstract no
longer claim that Appendix B gives a complete self-contained proof.
Bookkeeping summary: entry two above is a case of disconnection between an old
construction snapshot and the current main text; it is no longer forcibly supplied with an
entity of the old idea in the main text, and is instead converted into a meta-bookkeeping
note; the gaps involved in entries one, three, four, and five have been implemented in the
corresponding places of the main text and appendices. The five entries of this section fall
into three groups: entries one and four belong to the premise and scope-of-application
layer; entries two and five belong to the dependency-level and proof-closure layer; entry
three belongs to the citation-completeness layer. The landing points of all five entries
are verifiable objects: length stratification and coefficient restriction, segment-by-segment
dependency explanation, the two-dimensional checklist, separation of primary names from
aliases, and the diagonalisation choice together with external-literature annotation, all of
which can be traced back to specific items rather than being settled merely by wording.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling and
the literature review of this article were assisted by Deepseek.
References
[1] John Milnor, “On axiomatic homology theory”, Pacific Journal of Mathematics 12
(1962), no. 1, 337–341.
[2] Charles A. Weibel, An Introduction to Homological Algebra, Cambridge Studies in
Advanced Mathematics 38, Cambridge University Press, Cambridge, 1994.
[3] Jan-Erik Roos, “Sur les foncteurs dérivés de lim. Applications”, Comptes Rendus de
l’Académie des Sciences, Paris 252 (1961), 3702–3704.
[4] Jan-Erik Roos, “Derived functors of inverse limits revisited”, Journal of the London
Mathematical Society 73 (2006), no. 1, 65–83.
[5] Michael F. Atiyah and Ian G. Macdonald, Introduction to Commutative Algebra,
Addison-Wesley, Reading, MA, 1969.
41

[6] Robert M. Hardt, “Semi-algebraic local-triviality in semi-algebraic mappings”, American Journal of Mathematics 102 (1980), no. 2, 291–302.
[7] Lou van den Dries, Tame Topology and O-Minimal Structures, London Mathematical
Society Lecture Note Series 248, Cambridge University Press, Cambridge, 1998.
[8] Herbert Edelsbrunner and John L. Harer, Computational Topology: An Introduction,
American Mathematical Society, Providence, RI, 2010.
[9] Brayton Gray, “Spaces of the same n-type, for all n”, Topology 5 (1966), no. 3,
241–243.
[10] Michał Adamaszek and Henry Adams, “The Vietoris–Rips complexes of a circle”,
Pacific Journal of Mathematics 290 (2017), no. 1, 1–40.
[11] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality A: An Arithmetic Energy Fractal Uncertainty Principle on the Hopf Fibration”, Zenodo, 2026.
https://doi.org/10.5281/zenodo.24096635.
[12] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality B: Arithmetic
Spectral Gap Correspondence on Compact Lie Group Principal Bundles—Conditional
Channel, Discrimination Threshold, and Boundary Declarations”, Zenodo, 2026.
https://doi.org/10.5281/zenodo.24074124.
[13] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality C: Viscous
Spectrum and Viscous Dimension—Scaled Definitions, Discrimination Thresholds, and
Conditional Inequality Chains”, Zenodo, 2026. https://doi.org/10.5281/zenodo.
24094944.
[14] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality D: Encoding
of Adaptive Mesh Refinement Direction Sets, Viscous Control, and Skeleton Energy”,
Zenodo, 2026. https://doi.org/10.5281/zenodo.24096188.
[15] Changzheng Zhou and Ziqing Zhou, “Hopf Arithmetic–Energy Duality E: CrossCategorical Interfaces in the Kakeya Context”, Zenodo, 2026. https://doi.org/10.
5281/zenodo.24099285.
Appendix A. Notation, Conventions and Categorical
Assumptions
A.1 Index sets and inverse systems
Take the index set N = {0, 1, 2, . . . } with its total order. An inverse system of left
R-modules over a ring R is denoted {AN, ρ(N, M)}, satisfying ρ(N, N) = idAN and the
compatibility condition: for N ≤M ≤K, ρ(N, K) = ρ(N, M) ◦ρ(M, K). The transition
map points from AM to AN for N ≤M, i.e., projection toward smaller indices. All
42

occurrences of lim
←−and lim
←−
1 in the sequel are defined with respect to this orientation.
[Proved]
Preserved meaning: the transition direction is opposite to the index order, which is
the standard convention for an inverse system. / Common misreading: transition maps
go AN →AM; reversal of direction inverts the inclusion relations of the image chain.
A.2 Categorical assumptions
This paper uses the Milnor description for R-Mod only in the following form: countable
products Q
N AN exist, and lim
←−
1 AN ∼= coker
 d: Q
N AN →Q
N AN

, where d
 (aN)

=
 aN −ρ(N, N + 1)(aN+1)

. The category R-Mod satisfies this condition for any ring
R, and also satisfies axiom (AB4∗) (exactness of countable products) as defined in the
notation remarks of §2.2. The cohomological dimension of N is 1, so Rq lim
←−= 0 for q ≥2;
the only derived functors are lim
←−and lim
←−
1. [Proved]
Preserved meaning: the Milnor representation gives the cokernel characterisation of
lim
←−
1, which is the starting point for all subsequent computations. / Common misreading:
this characterisation requires special properties of the ring; it holds in the module category
over an arbitrary ring.
A.3 Length
Let R be a ring and M a left R-module. The quantity ℓ(M) ∈N ∪{∞} is defined as the
supremum of lengths s of strictly descending chains of submodules
M = M0 ⊋M1 ⊋· · · ⊋Ms = 0,
where each quotient Mi/Mi+1 is simple.
Lemma 8.1. [Proved]. M has finite length if and only if M is both Noetherian and
Artinian.
Proof. (⇒) If ℓ(M) = s < ∞, any strictly descending chain has length at most s, so M
satisfies the descending chain condition (Artinian); dually, any strictly ascending chain has
length at most s, so M satisfies the ascending chain condition (Noetherian). (⇐) Suppose
M is both Noetherian and Artinian. By the Noetherian and Artinian conditions, M admits
a finite composition series (existence theorem for composition series for modules that are
simultaneously Noetherian and Artinian). Let its length be t; then ℓ(M) = t < ∞.
Preserved meaning: finite length is equivalent to the joint Noetherian–Artinian condition. / Common misreading: Noetherian or Artinian alone suffices for finite length; both
conditions are required, and the existence theorem for composition series is a standard
result.
Lemma 8.2. [Proved]. For a finite abelian group G, ℓ(G) ≤log2 |G|.
Proof. Each quotient in a composition series is a non-trivial simple abelian group, i.e.,
Z/p for some prime p, whose order is at least 2. A composition series of length s yields
|G| = Q |quotients| ≥2s, hence s ≤log2 |G|.
Preserved meaning: the length of a finite group is bounded above by the logarithm of
its order. / Common misreading: this bound can be inverted; it is only an upper bound
and does not give the exact length.
43

Corollary 8.3. [Proved]. A Z-module has finite length if and only if it is a finite abelian
group.
A.4 Core notation table
SN =
\
M≥N
im ρ(N, M)
(stable kernel), which depends only on the image chain; s(N) denotes the number of strict
descents of the image chain im ρ(N, N) ⊇im ρ(N, N + 1) ⊇· · · , which depends only on
the image chain; M0(N) is the minimal threshold such that im ρ(N, M) = SN whenever
M ≥M0(N), provided the image chain stabilises; UL means supN ℓ(AN) ≤L < ∞
(uniform length bound), imposed on the whole system; UD means supN s(N) ≤D < ∞
(uniform depth bound), imposed on the whole system; dN = dimF SN (in the field case),
imposed on the whole system. Conventions: s(N) depends only on the image chain and
not on any auxiliary choices; the intersection defining SN is taken in the submodule lattice
of AN and is well-defined; all phrases “eventually” and “for all sufficiently large” refer to a
cofinite tail along N. [Proved (conventional)]
Preserved meaning: SN and s(N) depend only on the image chain, independent of
splittings or choices of bases. / Common misreading: SN depends on splittings of the
inverse system; splittings affect only decompositions, not the image chain or stable kernel.
A.5 Verbatim correspondence rules for the two families of
statements
This paper uses the language “vector space + dim” in the field case and “finite-length
module + ℓ” in the ring case. The correspondence rules are as follows: dim AN ≤B
corresponds directly to ℓ(AN) ≤B; subspaces correspond directly to submodules; a
surjective map of equal dimension ⇒isomorphism corresponds to a surjective map of
equal length ⇒isomorphism, the latter being supplied by Lemma A.6; the internal direct
sum decomposition AM = SM ⊕ker ρ(N, M) corresponds to direct-sum decompositions,
which require splitting under finite length; additivity of dim corresponds to additivity of ℓ
over short exact sequences, which is classical. [Proved]
Lemma 8.4. [Proved]. Let f : M →N be a surjective homomorphism between finitelength modules with ℓ(M) = ℓ(N). Then f is an isomorphism.
Proof. The sequence 0 →ker f →M →N →0 is exact. Additivity of length gives
ℓ(M) = ℓ(ker f) + ℓ(N). From ℓ(M) = ℓ(N) we obtain ℓ(ker f) = 0, so ker f = 0 and f is
an isomorphism.
Preserved meaning: equal-length surjectivity gives an isomorphism uniquely up to
isomorphism; this is the ring-theoretic counterpart of “equal-dimension surjectivity ⇒isomorphism”. / Common misreading: the isomorphism property of equal-length surjections
applies unconditionally to infinite-length modules; the lemma holds only for finite-length
modules.
This table serves as the reference base for the subsequent appendices; entries marked
“to be verified” within the table must not be assumed to hold verbatim in the main text.
44

Appendix B. Proof Sketch of ML ⇒lim
←−
1 = 0
B.1 Milnor exact sequence
Proposition 8.5 (Proved). Let {AN, ρ(N, M)} be an N-indexed inverse system in R- Mod.
There is an exact sequence
0 →lim
←−AN →
Y
N
AN →
Y
N
AN →
1
lim
←−AN →0,
where d((aN)) = (aN −ρ(N, N + 1)(aN+1)). In particular, lim
←−
1 AN ∼= coker d.
Proof. The equality lim
←−AN = ker d is a restatement of the definition of a compatible
family. Exactness at the product group is a middle-term condition: im(lim
←−→Q) = ker d
by definition; the isomorphism coker d ∼= lim
←−
1 follows from the Milnor presentation.
Preserved reading: lim
←−
1 is the cokernel of d, and the vanishing of lim
←−
1 is equivalent to
d being surjective. / Common misreading: surjectivity of d is equivalent to independent
solvability of each component equation; surjectivity of d requires the existence of a global
compatible family.
B.2 Outline of the proof of the theorem (ML ⇒vanishing)
Theorem 8.6 (Proved). Let {AN, ρ(N, M)} be an N-indexed inverse system in R- Mod
satisfying the Mittag–Leffler condition. Then lim
←−
1 AN = 0.
Important declaration: this appendix is a proof sketch and does not supply a complete,
self-contained, standalone proof. For a full rigorous proof, consult the standard references:
Weibel, An Introduction to Homological Algebra, §3.5 [2]; Roos, 1961 [3]. The validity
of the [Proved] tag for this theorem rests on these external citations, not on the present
sketch. This appendix is auxiliary material for the derivation layer; the claim that “the
appendix contains a complete proof” is explicitly eliminated here.
Proof sketch:
By Proposition B.1, lim
←−
1 AN = 0 is equivalent to surjectivity of d: Q AN →Q AN.
For each N, the Mittag–Leffler condition yields a stability threshold M0(N) such that
im ρ(N, M ′) = im ρ(N, M0(N)) whenever M ′ ≥M0(N). Write IN = im ρ(N, M0(N)). For
any b ∈IN, there exists a ∈AN+1 satisfying ρ(N, N + 1)(a) = b; that is, the equation is
solvable inside the stable image.
Remark: the pointwise-assigned thresholds M0(N) need not have a finite supremum
supN M0(N), so this supremum cannot be directly adopted as a global uniform threshold.
The standard device is a diagonalisation argument: choose an increasing sequence KN
such that for each fixed j, KN ≥M0(j) for all N ≥j. For each fixed N, after selecting
KN, one solves recursively along a finite segment.
Construct the truncated system A(K) by A(K)
j
= im ρ(j, K) for j ≤K. For a fixed
finite K, the truncated system terminates at index K, and the map d is surjective on this
truncation: given c, perform backward recursion starting at j = K. Choose aK arbitrarily,
set aK−1 = ρ(K −1, K)(aK) + cK−1, and continue downwards to a0. The component
equations hold for all j ≤K, so lim
←−
1 A(K) = 0.
Using the Mittag–Leffler property, as K runs over the increasing diagonalised sequence,
the lim
←−
1 of the truncated systems stabilises to zero. By naturality of the Milnor exact
45

sequence, the lim
←−
1 of the original system is the inverse limit of the lim
←−
1 of the truncated
systems; the inverse limit of a zero system vanishes, giving lim
←−
1 AN = 0.
This sketch gives an existence argument and does not construct an explicit, termwisewritable compatible family.
Remark 8.7 (Registered). This paper only uses the forward implication ML ⇒lim
←−
1 = 0.
The converse implication lim
←−
1 = 0 ⇒ML is not asserted here. The vanishing of the
torsion component in the free–torsion separation only invokes this forward implication.
Preserved reading: Appendix B.2 is a sketch; full proofs are delegated to external
standard sources. The pointwise thresholds need not have a finite supremum, so diagonal
selection is required. / Common misreading: this appendix contains a complete standalone
proof; one may directly take supN M0(N) as a finite global threshold.
B.3 Long exact sequence
Proposition 8.8 (Proved). A termwise short exact sequence 0 →{AN} →{BN} →
{CN} →0 induces a long exact sequence
0 →lim
←−AN →lim
←−BN →lim
←−CN →
1
lim
←−AN →
1
lim
←−BN →
1
lim
←−CN →0.
Proof. Standard application of the snake lemma to the d-diagram from Proposition
B.1.
Preserved reading: a short exact sequence induces a six-term long exact sequence
at the level of inverse limits, which is the technical tool for free–torsion separation. /
Common misreading: this long exact sequence holds for arbitrary index sets; this paper
only employs it under N-indexing.
B.4 Boundary of usage
This paper only uses the forward implication ML ⇒lim
←−
1 = 0 from B.2 and does not
claim the converse. The vanishing lim
←−
1 = 0 for the torsion component in free–torsion
separation cites only B.2 (the Mittag–Leffler condition follows from termwise finite length)
and invokes no stronger statement. [Proved]
Appendix C. Complete Proof of the Length Criterion
and the Equality Condition
C.1 Setup
Let R be a ring and {AN, ρ(N, M)} an N-indexed inverse system of left R-modules, each
AN of finite length. Let SN = T
M≥N im ρ(N, M), and let s(N) be the number of strict
descents of the image chain.
C.2 Upper bound
Proposition 8.9 (proved). s(N) ≤ℓ(AN) −ℓ(SN).
46

Proof. Write the image chain as V0 = AN ⊋V1 ⊋. . . ⊋Vs = SN (where s = s(N),
the chain is constant after SN, Vj = im ρ(N, N + j) for j ≤s, and Vs = SN). Each
strict inclusion Vj ⊋Vj+1 gives ℓ(Vj) > ℓ(Vj+1) (length is strictly monotone). Hence
ℓ(AN) = ℓ(V0) > ℓ(V1) > . . . > ℓ(Vs) = ℓ(SN), i.e. s ≤ℓ(AN) −ℓ(SN).
What is preserved: the number of strict descents of the image chain is bounded above
by the difference of lengths. / Easily misread as: equality always holds; equality requires
an additional simple-quotient condition, see C.3.
C.3 Equality condition
Proposition 8.10 (proved). s(N) = ℓ(AN) −ℓ(SN) if and only if every strict quotient
Vj/Vj+1 at each step is a simple module.
Proof. (⇒) If s = ℓ(AN) −ℓ(SN), then the difference of lengths equals exactly the number
of strict steps, so each step reduces the length by exactly 1, i.e. Vj/Vj+1 has length 1 and
is simple. (⇐) If every quotient at each step is simple, then each step reduces the length
by 1, so s = ℓ(AN) −ℓ(SN).
What is preserved: equality characterises the “optimal descent” of the image chain, i.e.
each step loses exactly one simple module. / Easily misread as: equality holds for every
finite-length tower; it requires every strict quotient at each step to be simple, which is an
additional condition.
C.4 Case-by-case verification of compatibility
Proposition 8.11 (proved). For the tower of multiplication by pM−N on Z/pN, the
composition compatibility ρ(N, K) = ρ(N, M) ◦ρ(M, K) holds case by case: if M ≤N,
the map is the identity; if N < s ≤M (where s is the stabilisation step), ρ(N, M) =
ρ(N, s) ◦ρ(s, M), where the first factor is multiplication by ps−N and the second is id,
so it equals multiplication by ps−N, while ρ(N, K) for K ≥M ≥s is also multiplication
by ps−N, hence compatible; if N < M ≤s, both sides are iterations of multiplication by
pM−N, and their composites agree directly.
What is preserved: compatibility of the multiplication-by-p tower modulo pN is given
by additivity of exponents and truncation. / Easily misread as: compatibility depends on
a special choice of tower; it holds for any multiplication-by-p tower and depends only on
the exponent arithmetic.
C.5 Endomorphism remark for general towers
Proposition 8.12 (proved). In Proposition C.3, the phrase “each term of the chain is
the image of some endomorphism of A” refers to the endomorphisms ρ(N + j, N + j + 1);
in the tower where each term is a copy of A, these are indeed endomorphisms of A.
Proof. TN = Z/pN, and ρ(N, N + 1) is reduction modulo pN, i.e. the action of the
multiplication-by-p map on Z/pN+1 →Z/pN; its compatible extension in the tower is the
endomorphism multiplication by p on A = Zp.
47

What is preserved: the transition maps of the multiplication-by-p tower extend to
endomorphisms of Zp. / Easily misread as: this extension holds for an arbitrary tower;
the extension depends on the inverse-limit structure of the tower and is not guaranteed in
general.
Appendix D. Scope Statement
This appendix introduces no new theorems; it only states the correspondence between
Appendices A–C and the chapters of the main text, together with the appendix numbers
that are not cited. The main text cites no appendix numbered D or later; hence this
appendix retains no numbering beyond D, and the list of appendices is limited to A,
B, C. If a citation to D is subsequently added in the main text, the content of D must
be supplied at the same time, and an empty number must not be retained. An earlier
working draft contained a citation to “Lemma E.1”; since no such entity exists in either
the main text or the appendices, it has been removed entirely in accordance with the
dangling-reference clause of §7.6; this appendix establishes no E number. [Registration
(bookkeeping convention)]
Meaning preserved: appendix numbers correspond one-to-one with citations in the
main text, and uncited empty numbers are not retained. / Commonly misread as: this
appendix is a content appendix; it is merely a registration of the relation between numbers
and citations.
48
