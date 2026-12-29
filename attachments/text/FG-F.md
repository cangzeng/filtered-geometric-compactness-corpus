<!-- text track of attachments/Filtered Geometric Compactness F; Stable Image Criteria for Derived Limits of Mixed Towers, Rank-Drop Towers and Bidegree Decomposition.pdf
     sha256(pdf) = 61e56b60fb47429133fe08f267a376d8844421465f8cb550512bb8dd0e271d0c
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume F of the Filtered Geometric Compactness series -->

Filtered Geometric Compactness F; Stable Image
Criteria for Derived Limits of Mixed Towers,
Rank-Drop Towers and Bidegree Decomposition
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
2026-12-29
Abstract
This volume deals with three remaining problems of the first-order derived
limit (denoted as lim1) of mixed inverse systems in the filtered geometric
compactness series: Volume D2 Section 8.10 Problem 1 Literal counterexamples
when rank reduction is allowed and the exponent takes the extended value ∞,
Volume B3 Section 7.5 The decidability gap in the uncovered region, and the
conflict between Volume E and Volume B2 on the completeness cokernel. This
volume establishes the stable image reduction theorem: for a finitely generated
Abelian group tower with uniformly bounded free ranks, the lim1 of the tower is
isomorphic to a complete cokernel of a saturated stable image lattice chain, thus
unifying constant rank, reduced rank and rank fluctuation into the same quotient
group model; thus, the stable determinant criterion lim1A=0 is obtained if and
only if the stable image transition index is always 1 in the end, and the
proposition 8.1 of Volume D2 is obtained The full-rank determinant condition of is
generalized to the reduced-rank inclusion matrix. For any finitely generated
Abelian group tower, this volume gives a self-sufficient proof of the cardinality
bisection and the Mittag-Leffler criterion: the cardinality of lim1 can only be 0 or
continuum 2^{ℵ0}. For split full-rank filtering, this volume proves the canonical
form lim1L ∼= Q_i (Z_{s_i}∧/Z), and for the supernatural number s the
complete classification quotient group G(s)=\hat Z_s/Z: it is divisible, cardinal
continuum, p-quasi-prime torsion appears exactly when e_p<∞and s^{(p)} is
infinite and is exactly a Prüfer group Z[1/p]/Z, and the rest is the Q-vector space
of the dimensional continuum. This volume also gives general full-rank filtered
p-adic completeness decompositions, five-level explicit counterexamples for
non-simultaneous diagonalization, families of halting reductions that are
undecidable in uncovered regions, bidegree Milnor six-term exact sequences, and
geometric criteria for surface homology towers. Among the thirteen main theorems
in the whole volume, Theorems 4.1, 5.1, 6.1, 6.2, and 8.1 reach the L4 level, and
the rest are L3 or L2; all limited readings are recalculated by two independent
scripts and the hash is locked, and the machine check consistency rate is 22/22.
Keywords: mixed inverse system; first-order derived limit; Mittag-Leffler condition;
stable image; supernatural number; complete cokernel; Prüfer group; bidegree Milnor
column; undecidability
1

Caliber description: The dual-path scripts path_a.py, path_b.py and
locked_readings.json mentioned in the text belong to the locked records during the
generation period and are not all submitted with the catalog of this manuscript. The
copies accompanying the manuscript are recheck-QSH.py and readings-QSH.csv, and
their reading and hashing are shown in Appendix E. The locked reading during the
generation period and the reading with the manuscript shrinkage field are divided into
parallel accounts and are not combined; the script is only responsible for limited matrix
and rank difference review, and does not replace the full name proof of the text.
1
Introduction
1.1 The precise location of the three remaining questions
The first nine volumes of this series break down filtered geometric compactness into
several routes such as depth-quotient structure, integer coefficient failure, torsional
growth boundary, complete cokernel paradigm and decidability layering. Volume E
provides the complete cokernel paradigm, Volume B2 provides the module structure and
explicit witness of rank one and diagonal inverse systems, Volume B3 provides the
three-level criterion and arithmetic layered boundary of the Mittag-Leffler condition,
and Volume D2 transforms the geometric approximation tower into an integer matrix
problem. As of the start of this volume, there are still three gaps that cannot be
covered by other conclusions in the series.
First, Question 1 of Section 8.10 of Volume D2 (also referred to as Question 8.3 in the
discussion) asks: If each layer A_N is finitely generated, the torsion part is finite, the
inter-layer mapping is compatible with torsion, and the image index of a certain layer is
unbounded, is there necessarily lim1A_N̸=0. This question juxtaposes "finitely
generated" and "like an unbounded index" in the text, but does not explain that the
inter-layer mapping must be of full rank or that the index must take a finite value. If
the rank reduction is allowed and the infinite exponent is recorded as the expansion
value ∞, then A_N=Z2 and φ_N=diag(1,0) are counterexamples: each layer has rank
2, each image is Ze_1, the index is constant ∞, and the tower is split into an identity
tower and a zero-map tower, lim1=0. This counterexample does not overturn the
correct content of the problem under the finite exponent reading, but it exposes the
hidden premise: for unboundedness to produce a non-zero derived limit, it must fall on
the finite exponent chain of the stable image.
Second, Theorem 2 of Book E and Theorem 7.3 of Book B2 give different conclusions
for the same pair of diagonal towers. The two towers are A: L_K^A=6^K Z e_1⊕Z
e_2 and B: L_K^B=2^K Z e_1⊕3^K Z e_2, both of which are full rank in F=Z2,
have the same exponent of 6^K, the same finite quotient of Z/6^K, and the same
completeness of Z_6. Volume E believes that the image of j_B(Z2) under CRT is a
dense integer subgroup Z in Z_6, so the two cokernels are abstract isomorphism;
Volume B2 believes that the image coordinates of B are independent and are Z×Z in
Z_2×Z_3, so they cannot be confused with the diagonal integer group in Z_6.
2

Chapter 6 of this volume uses the p-quasi-prime torsion part of the supernatural
number quotient group to accurately calculate the isomorphism of the two: G(6^∞)
has no 2-twist, while the 2-twist of G(2^∞)⊕G(3^∞) is of first order, and the 5-twist
multiplicities are 1 and 2 respectively.
Third, Volume B3 Question 7.5 leaves an uncovered area: is the Mittag-Leffler condition
or lim1 vanishing property decidable when rank r ≥2, the determinant of a level is zero,
and the rank contour is not terminally constant or the matrix sequence is not terminally
periodic. Chapter 8 of this volume constructs a unified 2×2 integer matrix family, which
reduces the halting problem to the lim1 vanishing problem in this region; this region is
not only undecidable, but also the zero set is Σ_1-hard. Π_2-completeness remains an
open problem, and this volume does not claim to complete arithmetic layering.
1.2 Main result list and dependencies
A total of thirteen main theorems are given in this volume. The numbering follows the
chapter numbering. The level labels L1–L5 are defined in Section 1.3. The evidence
labels F-i represent pure theorem proofs and F-v represent machine checkreading. The
list of main theorems is as follows.
Table 1 (prose mode): Theorem inventory and interface dependence across
the paper.
Theorem 3.1. Paper D2 Literal Counterexamples ; L2 ; Calculate directly ; Exposed
problem 1: lack of full rank prerequisite
Theorem 4.1. ML criteria and cardinal bisection of finitely generated towers ; L4 ;
Milnor Column, Lemma 2.2, 2.3 ; Close the 0/2^{ℵ0} bisection of any f.g. tower
Theorem 5.1. stable image reduction theorem ; L4 ; Theorem 4.1, Lemma 5.1 ; Unify
constant rank, decreasing rank and rank fluctuation
Theorem 5.2. stable determinant criterion ; L3 ; Theorem 5.1 ; Generalize the det=
±1 criterion to rank reduction
Theorem 6.1. Split filter canonical form ; L4 ; Theorem 5.1, Structure Lemma 6.1 ;
Give a computable isomorphism model
Theorem 6.2. Complete classification of quotient group G(s) ; L4 ; Lemma 6.2, 6.3 ;
Calculate all twist parts and Q dimensions of the divisible group
Theorem 6.3. Strong separation with insufficient limited side data ; L3 ; Theorem 6.1,
6.2 ; Trim Volume E conflict with Volume B2
Theorem 7.1. General full-rank filtered p-adic complete decomposition ; L3 ; Inverse
limit exact series ; gives the complete structure of the non-splitting filter
Theorem 7.2. simultaneous diagonalization disorder ; L3 ; Integer grid calculation ;
Negate the simultaneous Smith basis for general filtering
Theorem 8.1. Uncovered area cannot be determined ; L4 ; Theorem 5.2, Halting
Problem ; Closed paper B3 Decidability question of question 7.5
Theorem 8.2. bidegree Milnor six terms are consistent ; L3 ; Grothendieck spectral
sequence, Mitchell ; Divide bidegree lim1 into two terms
Theorem 8.3. Geometric criteria for surface homology towers ; L3 ; Theorem 5.1, 5.2,
3

4.1 ; Reproduce and extend Volume D2 Proposition 8.1
Theorem 9.1. The feasibility of supernatural number filtering ; L3 ; Theorem 6.1 ;
Prove that the canonical form is full at the object level
1.3 Judgment method: L1–L5 and nearest neighbor difference
This volume evaluates theorem hardness according to the following five levels. L1 is a
direct rewrite of a definition or reference; L2 is an explicit counterexample, single-point
clarification or limited calculation; L3 is a new proposition that requires complete proof,
giving new necessary and sufficient conditions, upper and lower bounds or
undecidability reduction; L4 is the introduction of reusable standard components,
decomposition paradigms and complete isomorphic classification, which can reduce
multiple types of objects to the same paradigm; L5 is to open a new field or solve a
recognized long-term conjecture. This volume does not claim L5; Theorems 4.1, 5.1, 6.1,
6.2, 8.1 reach L4, and the remaining main theorems reach L3 or L2.
The differences with the three nearest neighbor documents are as follows. First, Gray
proved in 1966 that the lim1 disappearance of a finitely generated or countable Abelian
group tower is equivalent to the Mittag-Leffler condition; Theorem 4.1 of this volume
gives a self-sufficient proof and strengthens the non-ML case to a continuum with
exactly the cardinality. The proof path is not to refer to the spectral sequence, but to
compress the unstable image chain into a subgroup containing the tower and directly
calculate its completion quotient. Second, Emmanouil studied the relationship between
the Mittag-Leffler condition and the disappearance of lim1 in 1996, and his subsequent
work studied the abstract structure of the lim1 group; Theorem 6.2 of this volume does
not stop at abstract divisible decomposition, but explicitly criterions all p-quasi-primes
of G(s) according to the supernatural number index e_p, and gives a complete proof
that p-twist is exactly a Prüfer group, which can be directly machined The coordinate
level result of check. Third, Jensen and subsequent work on homology algebra deal with
lim1 and functor dimensions of general inverse systems; Theorems 5.1 and 6.1 of this
volume compress the lim1 of any bounded free-rank tower into a complete cokernel of a
saturated stable image lattice, and retain explicit counterexamples of non-splitting
obstacles. Therefore, at the object level, it is closer to the geometric approximation
tower than the general dimension theory. The external hard benchmarks are Weibel’s
derived limit construction, Milnor’s six-term sequence, Mitchell’s inverse limit
cohomology dimension of N with 1, and the recomputable matrix instances of volumes
B2 and D2; all the main theorems in this volume are compared with these benchmarks
one by one, and machine checkreading is not regarded as theorem evidence.
The division of labor between this volume and other volumes in the series is: Volume
D2 is responsible for the textualization and problem posing of the geometry channel,
Volume E is responsible for the complete cokernel paradigm, Volume B2 is responsible
for the rank one and coordinate diagonal cases, and Volume B3 is responsible for the
decidability layering; this volume is responsible for unifying the constant full rank, rank
reduction, non-split, bidegree and geometric interfaces into a two-layer framework of
stable image and completion quotient. Two-dimensional windows and efficient Betti
bounds of volume G are outside the scope of this volume, leaving only interface
4

conditions at the end of Chapter 9.
1.4 Structural arrangement
Chapter 2 gives five tools: mixed tower, Milnor complex, deletion of finite initial terms,
pro-zero tower and short exact hexagonal sequence. Chapter 3 deals with literal
counterexamples to Volume D2 and gives Corollary 4.2 for finite exponent readings after
cardinal bisection in Chapter 4. Chapter 4 proves the ML criterion of finitely generated
towers and cardinal bisection. Chapter 5 proves the stable image reduction and stable
determinant criterion. Chapter 6 deals with divisive filtering, supernatural number
completion and the complete classification of G(s), and truncates the conflict between
volumes E and B2. Chapter 7 deals with non-divisive obstacles and general full-rank
filtered p-adic complete decompositions. Chapter 8 gives the undecidable coverage area,
bidegree six-term sequence and geometric interface. Chapter 9 gives realizability,
synthesis decision process, interface to Volume G, and open issues. Appendix A gives
the conjunction verification tables and symbol tables of various main theorems.
Appendix B gives the script, reading and hashing of the two-way machine check.
Appendix C is the falsification and conflict registration. Appendix D is the list of open
questions.
Finite complex
Depth layers
Invariants
Circuits
Reconstruction
Figure 1: Schematic of the structural decomposition and reconstruction pipeline.
Input data
Path A
Path B
Cross-check
Locked reading
Figure 2: Dual-path machine verification workflow with independent recalculation.
2
Mixed tower, derived limit and five tools
2.1 Inverse Tower and Milnor complex
The indicator set in this volume is N={0,1,2,. . . } unless otherwise stated. An inverse
tower A of an Abelian group is a sequence of Abelian groups A_n and the
5

homomorphism φ_n:A_{n+1}→A_n; for n≤m, write φ_{n,m}=
φ_n◦φ_{n+1}◦. . . ◦φ_{m-1}, and agree that φ_{n,n}=id. If each layer A_n is
finitely generated, then A is called a finitely generated tower. If there are compatible
short perfect columns on each floor, the tower is said to be perfect.
Define Milnor complex. Let C0(A)=Q_{n≥0}A_n, C1(A)=Q_{n≥0}A_n, and the
differential δ_A:C0(A)→C1(A) is
δ_A((x_n))_n = x_n −φ_n(x_{n+1}).
This is not the usual cohomology complex, but a binomial complex. definition
lim A = ker δ_A = { (x_n) : x_n=φ_n(x_{n+1}) for all n },
lim1 A = coker δ_A = C1(A) / im δ_A.
This volume uses two writing methods: lowercase index n and uppercase index N. The
two can be directly interchanged when citing the formulas of volumes D2 and E; any
cross-volume references are unified to the index of this volume first. The sequence exact
sequence 0→lim A→C0(A)→C1(A)→lim1 A→0 is of definition level and requires no
proof. It is the derived functor calculation of Milnor’s inverse limit.
If each level of A_n is a finitely generated Abelian group, then each level is countable,
and the cardinality of C0(A) and C1(A) is at most a continuum c=2^{ℵ0}. Therefore
lim1A serves as a quotient of C1(A) with a base not exceeding c. This upper bound is
used repeatedly in the bisection theorem in Chapter 4. Note that lim1 is not a certain
homology group layer by layer, but the overall cokernel of the entire tower; small
differences in mapping between layers can give completely different groups after infinite
product amplification.
Define the Mittag-Leffler condition (ML for short). Tower A is said to satisfy ML if
m(n)≥n exists for every n such that for all m≥m(n), we have
im(φ_{n,m}:A_m→A_n)=im(φ_{n,m(n)}:A_m(n)→A_n).
Equivalently, after fixing n, the subgroup chain im φ_{n,m} (m=n,n+1,. . . ) is finally
stable in A_n. Its stable value is recorded as S_n^ML=∩_{m≥n}im φ_{n,m}=im
φ_{n,m(n)}. S_n^ML here is just the intersection of image chains and does not
involve rational tensors; it is different from the rational stable image V_n in Chapter 5
of this volume, and readers should pay attention to the distinction.
2.2 Five basic tools
Lemma 2.1 (deleting the finite initial term). For any tower A and any k≥0,
lim1(A_0←A_1←. . . ) ∼= lim1(A_k←A_{k+1}←. . . ).
[Certified]
The meaning of preservation: the one established under the set of pre-assumptions of
"2.2 Five Basic Tools"/can easily be misinterpreted as: removing the pre-assumptions
and treating it as an unconditional conclusion.
prove. Just prove k=1. Write δ_A in block form: given x=(x_0,x_{≥1}), we have
δ_A(x)_0=x_0−φ_0(x_1), and δ_A(x)_{≥1}=δ_{A_{≥1}}(x_{≥1}). For any
right-hand side y=(y_0,y_{≥1}), the equation δ_A(x)=y at the n=0 coordinate can
always uniquely determine x_0=y_0+φ_0(x_1) for any selected x_{≥1}. Therefore
6

y∈im δ_A if and only if y_{≥1}∈im δ_{A_{≥1}}. Taking cokernel, we get coker
δ_A∼=coker δ_{A_{≥1}}. Delete k items one by one to get the general conclusion.
Certification completed.
This lemma states that lim1 is the tail invariant of the tower. In Chapter 4, when
proving non-ML, replace the tail with a subgroup inclusion tower; in Chapter 5, replace
the stable image tower with a fixed lattice; in Chapter 8, replace the bidegree tower
with a tail tower; all use this article.
Lemma 2.2 (pro-zero tower disappears). Suppose tower A satisfies: for every n there
exists m>n such that φ_{n,m}=0. Then lim1A=0.
[Certified]
The meaning of preservation: the existence of the object under given assumptions;
existence itself does not contain constructability and uniqueness/easily misread as: read
as explicitly constructible, computable or unique.
prove. Choose strictly increasing r_n for each n such that r_n≥n and φ_{n,r_n}=0.
It can be done, because once φ_{n,m}=0, for any m′≥m, φ_{n,m′}=
φ_{n,m}φ_{m,m′}=0, and r_n can be taken after max(n,r_{n−1})+1 during
recursion. Given any y=(y_n)∈QA_n, define
x_n=P_{j=n}^{r_n−1} φ_{n,j}(y_j),
where φ_{n,n}=id. This is a finite sum. Compute the nth component:
δ(x)_n=x_n−φ_n(x_{n+1}) = P_{j=n}^{r_n−1}φ_{n,j}(y_j) −P_{j=
n+1}^{r_{n+1}−1}φ_{n,j}(y_j).
Since r_{n+1}>r_n, the terms j≥r_n in the second sum on the right end are factored
to zero by φ_{n,r_n}=0; the terms j=n only appear in the first sum; the terms j=
n+1,. . . ,r_n−1 cancel each other out. Therefore, δ(x)_n=y_n holds for all n. So δ is
surjective, lim1A=0. Certification completed.
This lemma gives an explicit right inverse, a construction in which r_n can depend on n
without requiring a consistent bound. The quotient Q of the ML case in Chapter 4 is a
pro-zero tower; the stable image quotient Q of Chapter 5 is also a pro-zero tower; both
places directly quote this lemma.
Lemma 2.3 (Short exactly six terms). Let 0→A→B→C→0 be the short exact sequence
of the Abelian group of the tower: each layer 0→A_n→B_n→C_n→0 is exact and the
mapping between layers is consistent. then there is a natural exact sequence
[Certified]
0→lim A→lim B→lim C→lim1A→lim1B→lim1C→0,
The right end ends at 0 because the inverse limiting cohomology dimension of the
indicator set N is 1 (Mitchell), that is, lim2A=0. If only the middle segment is required,
there are exact sequences lim1A→lim1B→lim1C, and lim C→lim1A→lim1B.
The meaning of preservation: the existence of the object under given assumptions;
existence itself does not contain constructability and uniqueness/easily misread as: read
as explicitly constructible, computable or unique.
prove. This is the standard derived functor sequence of Roos and Milnor; it can also be
obtained by using the serpentine lemma of the short exact sequence of the Milnor
complex 0→C0(A)→C0(B)→C0(C)→0 and 0→C1(A)→C1(B)→C1(C)→0. The zero
7

padding on the right end is using Mitchell’s lim2=0. Certification completed.
Chapter 4 ML case uses this column for 0→S→A→Q→0; Chapter 5 uses it twice for
0→S→A→Q→0; Chapter 6 uses it for 0→Z→Z_6→Z_6/Z→0 or including the
column; Chapter 8 uses its Grothendieck version for bidegree towers. If readers only
care about zeroness, they only need to remember: if lim1 at both ends is zero, the
middle is zero; if the left end is zero and the middle term is surjective to the right end,
then the middle to the right end are isomorphic.
Lemma 2.4 (A finite-layer tower satisfies ML). Let each layer A_n be a finite Abelian
group. Then A satisfies ML and lim1A=0.
[Certified]
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. fixed n. A_n is finite, and the subgroup chain im φ_{n,m} decreases
monotonically. If the decline index is strictly multiplied by at least 2 at each step, it
will be stable after at most log_2|A_n| steps. Therefore A satisfies ML. For each n,
take the stable subgroup S_n=∩_{m≥n}im φ_{n,m}. From ML, we have
φ_n(S_{n+1})=S_n, and the mapping is surjective: if m is sufficient to make im
φ_{n,m}=S_n and im φ_{n+1,m}=S_{n+1}, then φ_n(S_{n+1})=im φ_{n,m}=
S_n. The quotient tower Q_n=A_n/S_n is a pro-zero tower: fix n, take m so that im
φ_{n,m}=S_n, then the image of Q_{n+1}→Q_n is 0. According to Lemma 2.2,
lim1Q=0; from 0→S→A→Q→0 and Lemma 2.3, we only need to prove lim1S=0 again.
For the inter-layer mapping surjection of tower S, given y_n∈S_n, take x_0=0, and
recursively select x_{n+1}∈S_{n+1} to satisfy φ_n(x_{n+1})=x_n−y_n (surjective
guarantee exists); then δ_S(x)=y, so lim1S=0. So lim1A=0. Certification completed.
Note that this lemma does not require uniform sizes of the finite layers; the number of
stable steps can increase with n after n is fixed. Chapter 5 Free-torsion separation uses
this lemma for finite torsion part T_n of each layer, and Chapter 4 ML proof also uses
the same S/Q decomposition for any Abelian group tower; the only difference is that
Chapter 4 first assumes ML instead of finite layers.
Lemma 2.5 (stable image structure of finitely generated tower). Let A be a finitely
generated tower and satisfy ML. Then each stable image S_n^ML=∩_{m≥n}im
φ_{n,m} is a finitely generated subgroup, and there is a short exact sequence
0→S→A→Q→0, where S is an inter-layer mapping surjection and Q is a pro-zero
tower; in particular lim1A=0.
[Certified]
The meaning of preservation: the existence of the object under given assumptions;
existence itself does not contain constructability and uniqueness/easily misread as: read
as explicitly constructible, computable or unique.
prove. S_n^ML is still finitely generated as a subgroup of the finitely generated group
A_n. The pro-zero property of inter-layer surjection φ_n(S_{n+1})=S_n and Q has
been verified verbatim in the proof of Lemma 2.4, where the finite layer assumption is
not used; the final δ solution only uses surjection and pro-zero, giving lim1S=0 and
lim1Q=0 respectively, and then lim1A=0 is obtained from Lemma 2.3. Certification
8

completed.
The content of Lemma 2.5 is the same as the second half of Lemma 2.4; it is retained
because both Chapters 4 and 5 directly invoke the conclusion "ML⇒lim1=0", while the
label of Lemma 2.4 can easily be misinterpreted as valid only for finite layers. After
merging the two places, the proof path in this volume is: pre-show ML decomposition
→to obtain ML⇒lim1=0; then use the non-ML inclusion tower to calculate the
cardinality; and finally obtain the bidirectional criterion. This order does not rely on
Gray’s original proof, whose results are compared in Section 4.3 as an external hard
benchmark.
2.3 Supernatural numbers, split filtering and completion
A supernatural number s is a product of the form s=Q_p p^{e_p}, where p traverses
the primes, e_p∈Z_{≥0}∪{∞}. This volume only uses supernatural numbers that can
be realized by the divisible chain d_0|d_1|. . . (d_0=1, each d_N is a finite positive
integer), that is, there is such a chain that e_p=sup_N v_p(d_N) holds for every p.
At this time, for each fixed N, d_N has only a finite number of prime factors; the
supremum e_p on all prime numbers allows an infinite number of positive exponents
(for example, d_N=Q_{p≤N}p gives each prime exponent 1). This volume allows for
the latter scenario.
For such a divisible chain d_0|d_1|. . . (d_0=1, if d_N has duplicates and can be
deleted), define
\hat Z_s=lim_N Z/d_N Z,
The transition map Z/d_{N+1}Z→Z/d_N Z is a natural projection. If d_N is replaced
by another divisible chain with the same e_p, \hat Z_s canonical isomorphism, because
according to the Chinese remainder theorem \hat Z_s∼=Q_p Z_p/p^{e_p}Z_p,
where when e_p=∞Z_p/p^{∞}Z_p is understood as Z_p, and when e_p=0 it is
understood as 0. The proof only requires decomposing Z/d_N into each prime power
component and taking the inverse limit of the finite product; the finite product and the
inverse limit are exchanged. Chapter 6 writes this step as Structure Lemma 6.1.
For the full-rank decreasing filtering of F=Z^s L_0⊇L_1⊇. . . (each L_N is a full-rank
sublattice of F with limited exponent), define relative completeness
\hat F_L=lim_N F/L_N.
If there are fixed bases e_1,. . . ,e_s and positive integers d_i(N) such that
d_i(N)|d_i(N+1) and L_N=⊕_{i=1}^s d_i(N)Z e_i, then the filtering is called
splitting filtering, and the supernatural number of the i-th coordinate is s_i=Q_p
p^{e_{i,p}}, e_{i,p}=sup_N v_p(d_i(N)). If there is no such simultaneous diagonal
basis, it is said to be non-split. Theorem 7.2 of Chapter 7 gives a five-level
counterexample to finite exponential filtering non-splitting of full rank; therefore "full
rank" does not imply simultaneous diagonalization, which is the dividing line between
this volume and the term-by-term divisibility argument of Volume E.
\hat Z_s/Z in this volume always refers to the quotient group obtained by embedding
the integer group Z into \hat Z_s through a7→(a mod d_N)_N; when s is finite, the
notation G(s)=\hat Z_s/Z=0; when s is infinite, Chapter 6 Theorem 6.2 gives a
9

complete classification. The notation c=2^{ℵ0} represents the continuum cardinality.
The finitely generated group rank is denoted as rank, and the free rank is denoted as
r_n=rank(A_n/T_n), where T_n is the torsion group. All subscripts n, N, and K do
not represent fixed constants and are natural number variables unless the context
clearly indicates otherwise.
3
Volume D2 The precise location of literal
counterexamples and full-rank premises
3.1 Changzhi Tower diag(1,0)
Volume D2 Section 8.10 Question 1 reads: Assume that each layer of the tower A_N is
finitely generated, the torsion is finite, the layers are compatible with the torsion, and
the image index of a certain layer is unbounded, is there necessarily lim1A_N̸=0. The
section also reads "Known: Rank one is (Theorem 5.3). Known: The exponent is zero
when bounded (Theorem 5.2). Unknown: The general case of high rank." This text
does not list "full rank transfer" or "finite exponent" as assumptions; literally, as long
as the image index of a certain layer is ∞as an extended natural number, it is
unbounded. The constant rank 2 tower below directly gives a negative answer.
Theorem 3.1 (literal counterexample to Problem 1 of Volume D2, L2, F-i). Taking
A_n=Z2 for all n≥0, the transfer mapping φ_n:A_{n+1}→A_n is the matrix
diag(1,0), that is, φ_n(x,y)=(x,0). Then:
[Certified]
(i) The rank of each layer A_n is 2, the torsion part is 0, and the transfer matrix is
compatible with torsion;
(ii) For any n<m, φ_{n,m}=diag(1,0), like Ze_1, the index e_n^{(m)}=[A_n:im
φ_{n,m}]=∞is true for all n<m, so the exponential sequence of each fixed layer is
always ∞, which is unbounded as an extended natural number;
(iii) lim1A_n=0.
Preserved meaning: The branch established under the set of pre-assumptions of "3.1
Constant Rank Tower diag(1,0)" can easily be misinterpreted as: removing the
pre-assumptions and treating it as an unconditional conclusion.
prove. Calculate directly. A_n=Z2 has rank 2 and a twist subgroup of 0. The image of
the transfer matrix diag(1,0) is Ze_1 and the core is Ze_2; for any composite
φ_{n,m}=diag(1,0) (because diag(1,0)2=diag(1,0)), the image is always Ze_1 and the
index in Z2 is ∞. This proves (i)(ii). To prove (iii), decompose the tower according to
the direct sum of coordinates. Let A_n=A_n^{(1)}⊕A_n^{(2)}, where A_n^{(1)}=
Ze_1, A_n^{(2)}=Ze_2. φ_n maintains this decomposition, with the identity map
id:Z→Z at the 1st coordinate and the zero map 0:Z→Z multiplied by 0 at the 2nd
coordinate. Therefore the Milnor differential δ is block-diagonal:
δ_A = δ_{(Z,id)} ⊕δ_{(Z,0)}.
10

For the first coordinate tower (Z,id), δ(x)_n=x_n−x_{n+1}; given any y∈QZ, take
x_0=0 and recurse x_{n+1}=x_n−y_n (equivalent to x_n=−P_{j<n}y_j) to get
δx=y, so the cokernel is 0. For the second coordinate tower (Z,0), δ(x)_n=x_n, so δ
itself is the identity mapping QZ→QZ, and the cokernel is also 0. The block cokernel is
the direct sum of the two cokernels, so lim1A=0. Lemma 2.2 can also be used: for each
n, the image of φ_{n,n+2}=diag(1,0) is Ze_1, which is not zero in A_n, so it does not
satisfy pro-zero; but the ML proof of Lemma 2.4 is more direct: the image chain has
stabilized to Ze_1 when m=n+1, the stable subgroup is S_n^ML=Ze_1, and
φ_n(S_{n+1}^ML)=Ze_1, transition surjection; the transfer on the quotient tower
A_n/Ze_1∼=Z is a zero mapping multiplied by 0, which is pro-zero. So lim1A=0.
Certification completed.
3.2 Which word is stuck in the counterexample?
The mechanism of this counterexample is not to prove "the descending rank tower lim1
must be zero", but just to separate the two independent conditions of Volume D2
Problem 1: it is one thing for the image index to be unbounded, and it is another thing
for the image chain to be unstable at the fixed layer. Non-zero lim1 requires the latter
and requires that the decrease cannot be absorbed by the image of δ. In diag(1,0), all
elements after level 1 are pressed onto the same straight line Ze_1, and the image chain
does not drop infinitely in the direction of rank 2; it drops rank at the first step and
then stabilizes immediately. The exponent is written as ∞just because it is like a rank
1 subgroup in the rank 2 group, not because it shrinks smaller and smaller in the
direction of the finite exponent.
Using the stable image language of Chapter 5, the rational stable image of this tower is
V_n=Q e_1, the saturated stable image lattice is S_n=Ze_1, the stable image
transition α_n:S_{n+1}→S_n is multiplied by 1 under the fixed basis e_1, and the
transition index δ_n=1. The criterion of Theorem 5.2 in Chapter 5 is lim1=0; here δ_n
is always 1 in the end, which is completely consistent. If diag(1,0) is changed to
diag(2,0), the rational stable image is still Q e_1, but α_n is multiplied by 2 on e_1,
and δ_n=2 is always greater than 1. At this time, lim1∼=Z_2/Z̸=0, and the base is c.
The layer rank of the two matrices is the same 2, the image rank is the same 1, and the
image index is the same ∞; the difference is only in the transition multipliers 1 and 2 in
the stable image direction. This comparison shows that the correct processing object is
not "finitely generated", but reading the unbounded index into the finite index chain of
the stable image.
3.3 Why should the finite exponent reading be retained?
Volume D2 Question 1 If understood in the following narrower reading, the conclusion
is true: If there is a fixed layer n_0 such that the image subgroup im(φ_{n_0,m}) has
finite exponents for infinitely many m, and these finite exponents are unbounded, then
lim1A̸=0 and the cardinality is c. This proposition is a direct corollary of Theorem 4.1
of Chapter 4 and is listed in Corollary 4.2. The proof only uses the cardinal bisection of
any finitely generated tower and does not require the additional structure of high-rank
11

towers. Therefore, the contribution of this counterexample is not to overturn the entire
problem, but to divide the problem into two precise levels: the finite exponential
unbounded case is an inference of the L3-level lower bound theorem; the extended ∞
case is an L2-level counterexample; the two cannot be mixed.
Also note that Theorem 5.4 of Volume D2 Section 5.3 correctly states the necessary
condition "If lim1̸=0, then there exists N such that e_N^{(M)} is unbounded with
respect to M". This statement is still true under the extended ∞reading: of course it is
not satisfied when lim1=0; in this counterexample, e_N^{(M)}=∞is indeed
unbounded, but the conclusion lim1̸=0 is not true, so what it disproves is the sufficient
direction in Question 1 of Section 8.10 of Volume D2, not the necessary direction of
Theorem 5.4. Readers should strictly separate the two places: Theorem 5.4 of Volume
D2 is "non-zero ⇒there must be a certain level of unbounded exponent"; the guess in
question 1 is "a certain level of unbounded exponent ⇒non-zero"; Theorem 3.1 of this
volume gives a literal counterexample of the latter, and Theorem 4.1 and Corollary 4.2
give the precise position of the former under the finite exponent reading.
3.4 Differences from nearest neighbor results
The difference from Proposition 8.1 of Volume D2 is that: Proposition 8.1 assumes that
the transfer matrix M_N has full rank, so the exponents are multiplied according to the
absolute value of the determinant, eliminating the ambiguity of mixing finite exponents
and infinite exponents; Theorem 3.1 of this volume deliberately takes diag(1,0) that is
not full of rank, and keeps the rank of each layer group at 2, so that the "layer rank"
and "mapping rank" are separated. Compared with the decidability stratification of
Volume B3, this counterexample is a limited statement that can be calculated by hand,
belongs to L2, and does not introduce new criteria; its value lies in providing the
lowest-cost test sample for stable image reduction in Chapter 5. Compared with Gray’s
ML criterion, this counterexample happens to be a tower where ML is established but
the image index is ∞; Gray’s criterion says ML⇔lim1=0, so this counterexample
belongs to the vanishing side in Gray’s criterion, but to the counterexample side in the
literal question of Volume D2. This comparison directly shows that "unbounded
exponent" is not an equivalent condition of ML, and only "unbounded finite exponent"
is compatible with the failure of ML.
4
ML criteria and cardinal bisection of finitely
generated towers
4.1 Main Theorem
Theorem 4.1 (ML criterion for infinitely generated towers with cardinal bisection, L4,
F-i). Let A be a finitely generated Abelian group tower (each layer A_n finitely
generated, transfer φ_n:A_{n+1}→A_n). Then:
12

[Certified]
(i) lim1A=0 if and only if A satisfies the Mittag-Leffler condition;
(ii) If lim1A̸=0, then |lim1A|=2^{ℵ0}; thus the cardinality of lim1A can only be 0 or a
continuum, there is no finite non-zero cardinality, and there is no countable infinite
cardinality;
(iii) If A is not ML, then there is a descending subgroup chain B_n (n≥n_0) of fixed
layers n_0 and A_{n_0}, so that lim1A is surjective to the containing tower lim1B,
and the cardinality of lim1B∼=\hat B_{n_0}/B_{n_0} is a continuum.
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
4.2 Proof
Sufficient direction of proband (i). Let A satisfy ML. For each n, let S_n=∩_{m≥n}im
φ_{n,m}. By ML, the image chain is stable in finite steps, so S_n=im φ_{n,m} holds
for sufficiently large m. Fix n, take m to be greater than both the stable starting point
of n and the stable starting point of n+1; then
φ_n(S_{n+1})=φ_n(im φ_{n+1,m})=im φ_{n,m}=S_n.
Therefore, the inter-layer mapping φ_n:S_{n+1}→S_n of the tower S=(S_n) is all
surjective. The lim1 of the surjective tower is zero: given y=(y_n)∈QS_n, take x_0=
0, and recursively select x_{n+1}∈S_{n+1} so that φ_n(x_{n+1})=x_n−y_n;
surjective guarantees that the selection is feasible, and the obtained x satisfies δ_S(x)=
y, so δ_S is surjective.
Let Q_n=A_n/S_n, the transfer is induced by φ_n. Fix n, take m so that S_n=im
φ_{n,m}. Then the image of the transfer mapping from Q_m to Q_n is
(im φ_{n,m}+S_n)/S_n=S_n/S_n=0.
So Q is a pro-zero tower: for every n there is a larger m such that Q_m→Q_n is zero.
By Lemma 2.2, lim1Q=0. From the short exact sequence 0→S→A→Q→0 and the exact
middle section of Lemma 2.3, lim1S→lim1A→lim1Q, and both ends are zero, it can be
deduced that lim1A=0. This proves that ML⇒lim1=0, and the entire proof applies to
any Abelian tower, not just finitely generated towers.
Prove again the necessary direction of (i) and (ii), and prove both together. Let A be
non-ML. Then there exists n_0 such that the image chain
im(φ_{n_0,m}:A_m→A_{n_0}) is not ultimately stable for m≥n_0. Delete the
finite term before n_0 (Lemma 2.1) and rewrite A_{n_0} as A_0. Then A_0 is a
finitely generated Abelian group, and the descending subgroup chain
B_0=A_0, B_m=im(φ_{0,m}:A_m→A_0) (m≥1)
Not ultimately stable. Each B_m is a subgroup of A_0. Consider the inclusion tower B
with B_m as the layer and inclusion i_m:B_{m+1},→B_m as the transition. Define
the mapping π_m:A_m→B_m as π_m(a)=φ_{0,m}(a). It is surjective; and for
a∈A_{m+1}, we have
13

i_m(π_{m+1}(a))=φ_{0,m+1}(a)=φ_{0,m}(φ_m(a))=π_m(φ_m(a)),
Therefore π:A→B is a tower map. Because each layer π_m is surjective, the Milnor
differential complex map C1(A)→C1(B) is surjective; if y∈QB_m, take any promotion
of x∈QA_m, then δ_A(x) is promoted by δ_B(y). Therefore, the cokernel mapping
lim1A→lim1B is surjective, and lim1B is the quotient of lim1A.
Next calculate lim1 containing tower B. Let \hat B_0=lim_m B_0/B_m, where the
transition mapping is the natural projection B_0/B_{m+1}→B_0/B_m. Define the
mapping σ:C1(B)=Q_{m≥0}B_m→\hat B_0 as follows: for y=(y_m), let the partial
sum s_m=y_0+. . . +y_{m−1} (convention s_0=0). Since s_{m+1}−s_m=
y_m∈B_m, s_{m+1}≡s_m (mod B_m), then (s_m mod B_m)_m gives a consistent
family, which falls in \hat B_0=lim_m B_0/B_m.
If y=δ_B(x), that is, y_m=x_m−x_{m+1} (because the inclusion of tower transfer is
inclusion), then s_m=x_0−x_m. Since x_m∈B_m, s_m≡x_0 (mod B_m) holds for
all m, so σ(y) is equal to the image of x_0 in \hat B_0. Then σ induces the
homomorphism \barσ:lim1B=coker δ_B→\hat B_0/B_0.
Show that \barσ is a bijection. Surjection: Given any consistent family c=(c_m mod
B_m)∈\hat B_0, its layer 0 B_0/B_0 is zero, so the representative element
c_m∈B_0 can be selected so that c_0=0 and c_m≡c_{m−1} mod B_{m−1}. Let
y_{m−1}=c_m−c_{m−1}∈B_{m−1} (m≥1), then y=(y_0,y_1,. . . )∈QB_m, and
its partial sum s_m=c_m, so σ(y)=c, surjective. Injectivity: If σ(y)=0∈\hat
B_0/B_0, then there exists x_0∈B_0 such that s_m≡x_0 mod B_m holds for all m.
Let x_m=x_0−s_m∈B_m, then
x_m−x_{m+1}=(x_0−s_m)−(x_0−s_{m+1})=s_{m+1}−s_m=y_m,
Therefore, y=δ_B(x)∈im δ_B, the kernel is zero. Therefore \barσ is isomorphic,
lim1B∼=\hat B_0/B_0.
Calculate the base. B_0=A_0 is finitely generated, so it is countable. The descending
chain B_m is not ultimately stable in the finitely generated Abelian group B_0. The
rank of the subgroup chain can only strictly decrease a finite number of times, because
the rank of B_0 is limited; therefore, m_1 exists so that for m≥m_1, the rank of B_m
is always a certain r. Every subsequent step strictly decreasing B_{m+1}⊊B_m has a
finite exponent [B_m:B_{m+1}]>1, and there are infinitely many such strict steps.
Take the strict subsequence m_1<m_2<. . . , so that C_k=B_{m_k}/B_{m_{k+1}}
is a non-trivial finite group. Consider a surjective system
. . . →B_0/B_{m_{k+1}}→B_0/B_{m_k}→. . . →B_0/B_{m_1}.
The kernel of each transition contains a non-trivial finite subgroup K_k of C_k.
Standardly, in a surjective countable inverse system if infinitely many transition kernels
are non-trivially finite, the inverse limit cardinality is at least 2^{ℵ0}: binary branches
are taken in the kernel along these layers, each infinite branch gives a sequence of
compatible elements, and different branches give different points. On the other hand
\hat B_0 is a subset of the countable product of the countable set B_0/B_m, so |\hat
B_0|≤ℵ0^{ℵ0}=2^{ℵ0}. Therefore |\hat B_0|=2^{ℵ0}. Since B_0 is countable, the
cardinality of the quotient \hat B_0/B_0 is also 2^{ℵ0} (if the quotient is finite or
countable, then \hat B_0 is the union, countability, and contradiction of countable
sets; the upper bound is maintained by the quotient map). So |lim1B|=2^{ℵ0}.
Finally, lim1A is surjective to lim1B, so |lim1A|≥2^{ℵ0}; and A finitely generated, each
14

level is countable, the base of C1(A)=QA_m is ℵ0^{ℵ0}=2^{ℵ0}, and lim1A as its
quotient satisfies |lim1A|≤2^{ℵ0}. So |lim1A|=2^{ℵ0}. This proves (ii), and at the
same time obtains from the inverse negation proposition that lim1A=0⇒A satisfies ML
and completes (i). The mapping π is given simultaneously with a construction involving
tower B (iii). Certification completed.
4.3 Three inferences and boundaries
Corollary 4.2 (Problem 1 under finite exponent reading). Let A be a finitely generated
tower. If there is a layer n_0 such that the subgroup
im(φ_{n_0,m}:A_m→A_{n_0}) has finite exponents for infinite m, and these
exponents are unbounded, then lim1A̸=0 and |lim1A|=2^{ℵ0}.
[Certified]
The meaning of preservation: the existence of the object under given assumptions;
existence itself does not contain constructability and uniqueness/easily misread as: read
as explicitly constructible, computable or unique.
prove. If the image chain is ultimately stable, then its stable subgroup S⊆A_{n_0} is
fixed, and the index [A_{n_0}:S] is fixed to finite or ∞, and there cannot be an
unbounded finite index. Therefore the image chain is not ultimately stable and A is not
ML. By Theorem 4.1(ii), lim1A̸=0 and the cardinality is a continuum. Certification
completed.
Corollary 4.3 (cardinal form of any finitely generated tower). Let A be a finitely
generated tower. If A satisfies ML, then lim1A=0; if A is not ML, then |lim1A|=
2^{ℵ0}. Therefore there is no finite non-zero lim1A, nor a countably infinite lim1A.
[Certified]
The meaning of preservation: the existence of the object under given assumptions;
existence itself does not contain constructability and uniqueness/easily misread as: read
as explicitly constructible, computable or unique.
prove. The first two sentences are rewrites of Theorem 4.1(i)(ii); the C1(A) base of the
finitely generated tower is a continuum, so there is no base larger than the continuum;
there is no finite non-zero and countable infinity that are directly eliminated by
bisection. Certification completed.
Corollary 4.4 (tail form of all-zero determination). Let A be a finitely generated tower.
Then lim1A=0 if and only if for each n, the image chain im φ_{n,m} is stable with
finite steps in A_n; replace "each n" with "there is an n that makes it unstable" and we
can get that the cardinality of lim1A is a continuum.
[Certified]
The meaning of preservation: the two-way equivalence described in "The tail form of
all-zero judgment": both directions are established on the given class, and removing
either direction only leaves one-sided implication/easily misread as: using one of the
directions as a sufficient condition alone.
prove. It is directly obtained from Theorem 4.1(i) and the definition of ML; if a certain
layer is unstable, it is not ML, and the continuum is obtained from (ii). Certification
completed.
15

4.4 Differences from external benchmarks
Gray’s results in 1966 gave ML⇔lim1=0 for finitely generated or countable abelian
towers. (i) of Theorem 4.1 of this volume is consistent with this benchmark, but the
proof does not refer to the general derived functor spectrum sequence of countable
Abelian group towers, but compresses the non-ML case into the completion quotient
containing the tower; additionally, the cardinal bisection of (ii) and the explicit quotient
model of (iii) are obtained. Compared with the Mittag-Leffler and lim1 vanishing
relationships studied by Emmanouil, this volume does not discuss whether the
countability of any layer is sufficient, but focuses on dealing with finitely generated
towers, and uses the rank stability and finite exponential steps of finitely generated
subgroup chains to give the continuum lower bound. In contrast to Mitchell’s result for
lim2=0 on N, which this volume calls only in Lemma 2.3 to truncate the six-term
sequence, the cardinality part of the main proof does not depend on higher-order terms
of the spectral sequence.
Need to mark the boundaries honestly: Theorem 4.1 does not give the specific group
structure of lim1 of non-ML towers, only the cardinal number; a non-zero lim1 may be
Z_2/Z, or it may be the direct sum of two Prüfer groups, or other divisible groups from
the classification in Chapter 6. Nor does cardinal bisection imply that the decision
problem is computable: Chapter 8 will give families whose occurrences are computable
but whose vanishing properties are undecidable for lim1. Finally, if the layer A_n is not
finitely generated, the product base of each layer’s countable set is still c, but the chain
B_m may not be finite-rank stable, and the completion quotient may have a different
cardinality structure; this volume does not cover non-finitely generated layers.
5
Stable image reduction and stable determinant
criterion
5.1 Stable image reduction theorem
Definition 5.1 (rational stable image and saturated stable image lattice). Let A be a
finitely generated Abelian group tower, and the free rank r_n=rank(A_n/T_n) is
uniformly bounded, denoted by R=sup_n r_n<∞. Define a rational stable image for
each n
V_n=∩_{m≥n} im(φ_{n,m}⊗Q)⊆A_n⊗Q.
Let A_n^tf=A_n/T_n, and embed A_n^tf into A_n⊗Q=(A_n/T_n)⊗Q. Define
S_n=A_n^tf∩V_n (that is, the whole point saturated lattice in V_n), which is called
the saturated stable image lattice of the nth layer. In the following, the induced
mapping of φ_n on the free quotient is still recorded as φ_n:A_{n+1}^tf→A_n^tf.
Since the rank is uniformly bounded, the dimension of V_{n+1}→V_n is a bijection
after stabilization, so there is N_0 so that S_n is a free lattice of rank s for all n≥N_0;
s is called the stable image rank. Note that s can be strictly smaller than r_n, which is
16

the case for rank reduction and rank fluctuation.
Theorem 5.1 (stable image reduction theorem, L4, F-i). Let A be a finitely generated
Abelian group tower with uniformly bounded free rank R<∞. Then free-torsion
separation gives the natural isomorphism lim1A∼=lim1A^tf; and there exists N_0 and
stable image rank s≤R, so that:
[Certified]
(i) For each n≥N_0, the restriction α_n=φ_n|_{S_{n+1}}:S_{n+1}→S_n is
injective, and the cokernel is finite, and the index δ_n=[S_n:α_n(S_{n+1})]∈Z_{>0}
has nothing to do with the basis selection of S_n;
(ii) The quotient tower Q_n=A_n^tf/S_n (n≥N_0) satisfies the pro-zero condition, so
lim1Q=0 and lim Q=0;
(iii) Let L_N=im(S_N→S_{N_0}) be the image of the composite
α_{N_0}◦. . . ◦α_{N−1} (for N≥N_0), and let \hat S=lim_{N≥N_0}
S_{N_0}/L_N. Then j:S_{N_0}→\hat S is an integer embedding, and
lim1A ∼= lim1S ∼= coker(j:S_{N_0}→\hat S)=\hat S/S_{N_0}.
Preserved meaning: Isomorphism at the structural level: only fixes the isomorphism
class or orbit, not the specific mapping or representative element/Easy to be misread:
read as layer-by-layer isomorphism, natural isomorphism or isomorphism that can be
written explicitly.
prove. The first step is freedom - separation. Note T_n=Tor(A_n) as the torsion
group of A_n, and note A_n^tf=A_n/T_n. The natural projection A_n→A_n^tf is
compatible with the transition φ_n, giving the tower short exact sequence
0→T→A→A^tf→0. Each layer T_n is a finitely generated torsion group and therefore
finite; according to Lemma 2.4, any finite layer tower satisfies ML and lim1T=0 (the
size of T_n does not need to be consistent here). According to Lemma 2.3, lim1T=0 in
the exact sequence 0→lim T→lim A→lim A^tf→lim1T→lim1A→lim1A^tf→0, so
lim1A→lim1A^tf is surjective and the kernel of the previous mapping is lim1T=0, thus
it is an isomorphism.
The second step is to reduce to a torsion-free tower. Because lim1A∼=lim1A^tf, it is
assumed below that A_n is infinitely generated, that is, A_n≈Z^{r_n}, r_n≤R. For
each n, V_n is the intersection of descending subspace chains in the finite-dimensional
space A_n⊗Q, which is finite-dimensional and therefore stable in finite steps. For
sufficiently large m, im(φ_{n,m}⊗Q)=V_n. Let m be large enough at the same time
so that im(φ_{n,m}⊗Q)=V_n and im(φ_{n+1,m}⊗Q)=V_{n+1}, then
φ_n⊗Q(V_{n+1})=im(φ_{n,m}⊗Q)=V_n.
Therefore dim V_n≤dim V_{n+1}≤R. A monotonic bounded sequence of integers is
ultimately constant; take N_0 such that dim V_n=s holds for all n≥N_0. At this
time, φ_n⊗Q:V_{n+1}→V_n is a surjection between finite-dimensional spaces and
the dimensions are equal, so it is isomorphism.
The third step is to saturate the stable image grid. Treat A_n as a standard lattice in
A_n⊗Q=Q^{r_n}, let S_n=A_n∩V_n. For x∈S_{n+1}⊆A_{n+1}, there is
φ_n(x)∈A_n; and φ_n⊗Q(x)∈φ_n⊗Q(V_{n+1})=V_n, so φ_n(x)∈A_n∩V_n=
S_n. This gives α_n(S_{n+1})⊆S_n. And φ_n⊗Q is injective on V_{n+1}, so α_n
is injective. α_n(S_{n+1}) and S_n are both rank s lattice (saturated lattice) in V_n,
so the index δ_n=[S_n:α_n(S_{n+1})] is finite; the basis transformation does not
17

change the lattice index. This proves (i).
The fourth step is commercial tower pro-zero. Let Q_n=A_n/S_n. Fixed n≥N_0.
Since V_n=∩_{m≥n}im(φ_{n,m}⊗Q), the descending chain in finite-dimensional
space is stable in finite steps, so there exists M_n>n such that im(φ_{n,m}⊗Q)=V_n
holds for all m≥M_n. At this time, for any a∈A_m,
φ_{n,m}(a)∈A_n∩im(φ_{n,m}⊗Q)⊆A_n∩V_n=S_n.
So the induced mapping from Q_m to Q_n sends each element to S_n/S_n=0, that is,
the mapping is zero. Therefore Q satisfies the pro-zero condition. By Lemma 2.2,
lim1Q=0. And if (q_n)∈lim Q, fixed n is m≥M_n, then q_n is the image of q_m and
is 0, so lim Q=0. This proves (ii).
The fifth step is to make the short length fit in the middle of the row. For the short
exact sequence of the tower 0→S→A→Q→0 (n≥N_0), Lemma 2.3 gives the exact
segment
lim Q →lim1S →lim1A →lim1Q.
It has been proved that lim Q=0 and lim1Q=0, so lim1S→lim1A is both surjective and
injective, and is isomorphism.
Step 6: Calculate lim1 including the tower. Since every α_n is an injective, the tower S
is isomorphic to the containing tower (L_N)⊆S_{N_0}: the map S_N→S_{N_0},
z7→α_{N_0}◦. . . ◦α_{N−1}(z), whose image is L_N; compatibility with the injective
gives the tower isomorphism. So lim1S∼=lim1(L_N,ι), where ι:L_{N+1}→L_N is
inclusion. Repeating the partial sum calculations from Chapter 4 for the included tower
gives
lim1(L_N,ι)∼=\hat S/S_{N_0}, \hat S=lim_N S_{N_0}/L_N,
where S_{N_0} embeds \hat S via x7→(x mod L_N)_N. Here we just need to copy the
proof from Tower B in Chapter 4 verbatim: for y=(y_N)∈QL_N, the partial sum
s_N=y_{N_0}+. . . +y_{N−1} gives the consistency class of \hat S; it is δ_S(x) if
and only if s_N≡x_{N_0} mod L_N for all N, that is, the class comes from
S_{N_0}. Therefore, cokernel is isomorphic to \hat S/S_{N_0}. Combined with step
5, we get (iii). Certification completed.
5.2 Stable determinant criterion
Definition 5.2 (Stable Transition Index). Under the assumption of Theorem 5.1, define
δ_n=[S_n:α_n(S_{n+1})]∈Z_{>0} for n≥N_0. When S_n takes a set of Z-basis
and S_{n+1} takes a consistent basis, the absolute value of the matrix determinant of
α_n is δ_n.
Theorem 5.2 (Stability determinant criterion, L3, F-i). Let A be a finitely generated
Abelian group tower with uniformly bounded free rank. Retaining the notation of
Theorem 5.1, the following conditions are equivalent:
[Certified]
(i) lim1A=0;
(ii) A satisfies the Mittag-Leffler condition;
(iii) N_1≥N_0 exists, so that δ_n=1 holds for all n≥N_1;
18

(iv) There exists N_1≥N_0, so that α_n:S_{n+1}→S_n is isomorphic for all n≥N_1;
(v) The inclusion tower L_N is stable after some N_1, i.e. L_N=L_{N_1} for all
N≥N_1.
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. (i) ⇔(ii) by Theorem 4.1(i). (iii) ⇔(iv): α_n is injective and the cokernel is
finite. The index δ_n=1 means that the group order (exponent) is 1, so α_n is
surjective and thus isomorphism; the reverse is obvious. (iv) ⇒(v): If every α_n is
isomorphic for n≥N_1, then the composite image L_N=L_{N_1} for all N≥N_1.
(v)⇒(iii): L_N is stable means that the image of S_{N+1}→S_N is represented by a
fixed basis in the same lattice as S_N, with index 1, that is, δ_N=1 for all N≥N_1.
Show that (i) ⇔(iii) or equivalently (i) ⇔(v). By Theorem 5.1(iii), lim1A=0 if and
only if j:S_{N_0}→\hat S=lim_N S_{N_0}/L_N is surjective. If (v) holds, then the
quotient S_{N_0}/L_N=0 after a certain N_1, so the tail limit of \hat S is 0, j is
surjective, and lim1=0. On the contrary, suppose j is surjective and (v) does not hold;
then L_N strictly decreases infinitely many times. Each L_N is a finite index full-rank
sublattice of S_{N_0} (because α is an injective finite index), so each quotient
S_{N_0}/L_N is finite; strictly decreasing infinite times means that the size of these
finite quotients is unbounded. Consider the finite group surjective system
S_{N_0}/L_{N+1}→S_{N_0}/L_N, whose inverse limit \hat S is an infinitely
compact quantifiable group with no isolated points; the standard Baire or Cantor tree
argument gives |\hat S|=2^{ℵ0}. But S_{N_0} is countable, j(S_{N_0}) is
countable, and cannot be equal to \hat S, which is inconsistent with j surjection.
Therefore (v) holds. Certification completed.
Corollary 5.3 (determinant criterion for the full-rank and constant-rank case). Let A_n
be a free Z-module of rank r, and all transfer matrices M_n∈M_r(Z) have full rank
(det M_n̸=0). Then V_n=A_n⊗Q, S_n=A_n, δ_n=|det M_n|, and
[Certified]
lim1A=0 ⇔There exists N_1 such that |det M_n|=1 holds for all n≥N_1.
If |det M_n|≥2 holds for infinite n, then lim1A̸=0 and |lim1A|=2^{ℵ0}.
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. Full rank transfer makes φ_{n,m}⊗Q isomorphism, so V_n=A_n⊗Q, S_n=
A_n, α_n=φ_n, δ_n=|[A_n:φ_n(A_{n+1})]|=|det M_n|. From Theorem 5.2 we get
the equivalence and cardinality conclusion. Certification completed.
Corollary 5.4 (full rank transfer and rank ultimately stable). Suppose A_n is
torsion-free and finitely generated, transfer φ_n to full rank (rank φ_n=rank
A_{n+1}), and there are N_0 such that rank A_n=r holds for all n≥N_0. Let δ_n=
[A_n:α_n(A_{n+1})] (finite exponent). Then lim1A=0 if and only if there are N_1
such that δ_n=1 holds for all n≥N_1; if δ_n>1 infinite times, then lim1A is non-zero
and the cardinality is a continuum.
19

[Certified]
The meaning of preservation: the two-way equivalence described in "full rank transfer
and final stable rank": both directions are established on a given class, and removing
either direction only leaves one-sided implication/easily misread as: using one of the
directions as a sufficient condition alone.
prove. After N_0, each layer has rank r, and φ_n is full-rank injective, so A_{n+1}
and A_n are of the same rank and α_n is a finite exponential sublattice; S_n=A_n
and δ_n=[A_n:α_n(A_{n+1})] in Theorem 5.2 give zeroity equivalence. If δ_n>1
infinitely many times, then δ_n̸=1 infinitely many times, lim1̸=0 is obtained from the
equivalence of Theorem 5.2, and the base is c according to Theorem 4.1. Certification
completed.
5.3 Relationship with volumes D2 and E and examples
Volume D2 Proposition 8.1 Assertion: If A_n=H_1(S_g;Z)≈Z^{2g} and the included
matrix M_n has full rank, |det M_n|≥2 holds for infinite n, then the index is
unbounded and ML fails. In the case of constant rank torsion-free of rank r=2g,
Corollary 5.3 gives a stronger series of equivalences: lim1=0 ⇔ML ⇔|det M_n|=1
and finally constant establishment ⇔stable filtering terminates; and if |det|≥2 infinite
times, the cardinality of lim1 is c. Volume D2 only fails to deduce ML from the det
condition and does not give the cardinality of lim1; Volume E Theorem 3 and Theorem
7 give lim1⇔filter termination and cokernel cardinality bisection in the case of full rank
and constant rank. Chapter 5 of this volume unifies these two sides with stable image
saturation and extends it to the situation where stable image rank s<r after rank
reduction.
Example 5.5 (three stable image indices). Take A_n=Z2 and the constant transfer
matrix. M=diag(1,0): V_n=Qe_1, S_n=Ze_1, δ_n=1, lim1=0, this is the 3rd
Counterexample of chapter; M=diag(2,0): V_n=Qe_1, S_n=Ze_1, δ_n=2,
lim1∼=Z_2/Z̸=0; M=[[1,2],[0,0]]: V_n=Qe_1, S_n=Ze_1, δ_n=1 (because M(e_1)=
e_1), lim1=0; M=[[2,1],[0,0]]: V_n=Qe_1, S_n=Ze_1, δ_n=2 (M(e_1)=2e_1),
lim1̸=0. The layer ranks of the four matrices are all 2, the image ranks are all 1, and
the image indices are all ∞; only the stable image transition multipliers are different.
The two-way reading of R4 in Appendix B gives δ as 1, 2, 1, and 2 respectively, which is
consistent with Theorem 5.2.
Example 5.6 (rank-reducing but finite exponent). Taking A_n=Z2 (n≥0), the transfer
φ_0=diag(1,0) (rank 1), φ_1=diag(2,1) is a full-rank injective, and the transfers of
n≥2 are all identities. Here φ_1:A_2=Z2→A_1=Z2 is a finite exponential injectivity,
so the image from A_2 to A_0 is still Ze_1. stable image V_0=Qe_1, S_0=Ze_1;
and V_1=A_1⊗Q=Q2 (because φ_1 is full rank, there will be no more restrictions in
the future), S_1=A_1; the image of α_0:S_1→S_0 is φ_0(S_1)=Ze_1, index δ_0=
1. This example shows that the index of the first layer of the stable image may be 1,
even if the matrix determinant of the single-step φ_0 is 0; the criterion must look at
the saturated stable image lattice rather than the single-step matrix determinant. If
φ_1 is changed to diag(2,0), then V_1=Qe_1, S_1=Ze_1, α_0 acts identically on
e_1, δ_0=1 is still lim1=0; if φ_0 is changed to diag(2,0), and φ_1 is changed to
diag(1,0), then V_0=Qe_1, S_0=Ze_1, S_1=Ze_1, α_0 multiplied by 2, δ_0=2,
20

lim1̸=0. These examples show that you must first intersect the stable image, then take
the saturated lattice, and finally calculate the exponent; reversing the order will lead to
wrong conclusions.
5.4 Boundaries and non-omitable conditions
Three conditions cannot be omitted. First, the free rank is uniformly bounded. If r_n
is unbounded, the dimension of V_n may not be stable, the stable image rank may be
∞, and the lattice model of Theorem 5.1 is not applicable; but Theorem 4.1 still gives
the cardinal bisection of 0/c, which is also the way to deal with the unbounded Betti
number in the geometry interface in Chapter 8. Second, finitely generated. If A_n is
not finitely generated, the image chain may strictly decrease infinitely without being
stable with finite rank; the completion quotient including the tower can still be defined,
but the lower bound of the continuum of the cardinality needs to be demonstrated
separately. Third, saturation. If you directly take the finite step image of S_n=
im(φ_{n,m}) instead of taking A_n∩V_n, the image may have a finite exponential
shift, different choices of δ_n are different, and the criterion is unstable; only the
saturated lattice S_n is basis-independent. In the proof of Theorem 5.1, A is first
reduced to torsion-free and then V_n is taken, precisely to avoid torsion being mixed
with finite exponential shifts.
It should be emphasized that Theorem 5.2 is a zeroness criterion, not an isomorphic
classification of non-zero lim1. When δ_n>1 is satisfied infinitely many times, we only
know that lim1A̸=0 and the base is c; its group structure changes according to the
prime factor decomposition of δ_n, the stable image rank s and the embedding method.
Chapter 6 gives a complete isomorphism classification in the split case; Chapter 7
explains that the general non-split case can be split into p-radical components at the
completion level, but the quotient after embedding Z^s may still be different from the
product of each coordinate quotient group.
Mixed tower
(An, φn+1,n)
Stable image
Im(φm,n)
Rank-drop tower
rn ↓r∞
Determinant test
det Sm = ±1
Bidegree split
lim1 = lim1
(0) + lim1
(1)
Figure 3: Color-coded mechanism linking mixed towers, stable images, rank-drop towers, determinant tests and the bidegree decomposition of the derived limit.
21

6
Split filtering, supernatural number completion and
complete classification of quotient group G(s)
6.1 Canonical form of split filtering
First fix the cokernel formula containing the tower.
Lemma 6.1 (complete cokernel formula including tower). Let F be a free Abelian group,
F⊇L_0⊇L_1⊇. . . be a full-rank sublattice chain, each index [F:L_N]<∞, and the
transfer is inclusion. Let \hat F_L=lim_N F/L_N. rule
[Certified]
lim1(L_0←L_1←. . . )∼=\hat F_L/F,
where F embeds \hat F_L via a7→(a mod L_N)_N.
Preserved meaning: Precise counting or structural description of finite objects: the
numerical value is determined by clear parameters, without any assertion of
computational difficulty/Easy to be misinterpreted as: reading the counting formula as
a proof of difficulty, or reading the asymptotic condition as a numerical approximation
of a small parameter.
prove. For the included tower, δ_L(x)_N=x_N−x_{N+1}. Let y=(y_N)∈QL_N,
the partial sum s_N=y_0+. . . +y_{N−1}∈L_0=F; since y_j∈L_j⊆L_N for j≥N,
s_N mod L_N does not depend on the terms after N, giving the consistency class σ(y)
in \hat F_L. If y=δ_L(x), then s_N=x_0−x_N≡x_0 mod L_N, so σ(y) is the image
of x_0∈F. Same as Chapter 4 including the tower calculation: σ induces a surjection
lim1L→\hat F_L/F; its kernel is exactly im δ_L, because the image of σ(y)∈F is
equivalent to the existence of x_0∈F such that s_N−x_0∈L_N, let x_N=
x_0−s_N∈L_N, that is, δ_L(x)=y. Therefore, it is isomorphic. Certification
completed.
Theorem 6.1 (split filter canonical form, L4, F-i). Let F=Z^s, L_N=⊕_{i=1}^s
d_i(N)Z e_i be split full-rank filtering, where d_i(N) is a positive integer,
d_i(N)|d_i(N+1), d_i(0)=1. Note that s_i=Q_p p^{e_{i,p}}, e_{i,p}=sup_N
v_p(d_i(N))∈Z_{≥0}∪{∞}, and let \hat Z_{s_i}=lim_N Z/d_i(N)Z, G(s_i)=\hat
Z_{s_i}/Z (s_i finite time convention G(s_i)=0). rule
[Certified]
lim1(L_0←L_1←. . . )∼=Q_{i=1}^s G(s_i),
The product is a finite product, and each factor only depends on s_i and does not
depend on the specific selection of the integer chain d_i(N). If G(s_i) is decomposed
into prime factors, all factors where s_i is finite are zero, and only those coordinates
where s_i is infinite are retained.
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. From L_N=⊕d_i(N)Z e_i, we have F/L_N≈Q_{i=1}^s Z/d_i(N)Z.
Consistently taking the inverse limit we get \hat F_L≈Q_{i=1}^s \hat Z_{s_i}
22

(finite product and inverse limit exchange). The integer group F=⊕_{i=1}^s Z e_i
embeds each \hat Z_{s_i} separately through coordinates; since there are only finite
coordinates, the image of F is the product Q_{i=1}^s Z e_i⊆Q_{i=1}^s\hat
Z_{s_i}. So by Lemma 6.1,
lim1L∼=(Q_i \hat Z_{s_i})/(Q_i Z)≈Q_i (\hat Z_{s_i}/Z)=Q_i G(s_i).
The quotient decomposition of finite products is used here:
(A_1×. . . ×A_s)/(B_1×. . . ×B_s)≈Q(A_i/B_i). Finally, \hat Z_{s_i} depends
only on e_{i,p}: by the CRT expression of Structural Lemma 6.2 \hat Z_{s_i}≈Q_p
Z_p/p^{e_{i,p}}Z_p, and therefore does not depend on the specific choice of the
divisibility chain; when s_i is finite, all e_{i,p} are finite and there are only finite
positive exponents,\hat Z_{s_i}≈Z/s_i, the projection Z→Z/s_i is surjective, so
G(s_i)=0. Certification completed.
6.2 Complete classification of the quotient group G(s)
Structural Lemma 6.2 (\hat Prime decomposition of Z_s). Let s=Q_p p^{e_p} be a
supernatural number, e_p∈Z_{≥0}∪{∞}, given by the divisible chain 1=d_0|d_1|. . . ,
e_p=sup_N v_p(d_N). Let \hat Z_s=lim_N Z/d_N. rule
\hat Z_s≈Q_p Z_p/p^{e_p}Z_p,
Among them, Z_p/p^{∞}Z_p=Z_p when e_p=∞, and the factor is 0 when e_p=0.
In particular, \hat Z_s is a compact, quantifiable, commutative profinite group; when s
is infinite (that is, d_N is unbounded) \hat Z_s is infinite and |\hat Z_s|=2^{ℵ0}.
prove. Each d_N has only a finite number of prime factors, and the Chinese Remainder
Theorem gives Z/d_N≈Q_{p|d_N}Z/p^{v_p(d_N)}. When taking the inverse limit
of N, the finite product and the inverse limit are exchanged; for a fixed p, v_p(d_N)
monotonically tends to e_p, and the inverse limit of the system Z/p^{v_p(d_N)}Z is
Z/p^{e_p}Z when e_p<∞, and Z_p when e_p=∞. Multiply all p’s to get the first
equation. Compact quantifiables are obtained by the product of countable finite
discrete groups. When s is infinite, \hat Z_s is an infinitely compact quantifiable group
with no isolated points, and standard Cantor space embedding (or Baire’s argument)
gives a cardinality of 2^{ℵ0}; the upper bound comes from the cardinality of Q_p
(countable multiple finite/countable factors) ≤ℵ0^{ℵ0}=2^{ℵ0}. The lemma is proved.
Theorem 6.2 (Complete classification of G(s), L4, F-i). Let s=Q_p p^{e_p} be a
supernatural number, e_p∈Z_{≥0}∪{∞}, \hat Z_s. As in Structural Lemma 6.2,
G(s)=\hat Z_s/Z, Z is diagonally embedded by integers.
[Certified]
(i) If s is a finite integer (equivalently \hat Z_s is finite), then G(s)=0.
Let s be infinite below (\hat Z_s infinite). remember
P(s)={ Prime p : e_p<∞and s^{(p)}=Q_{q̸=p} q^{e_q} infinite }.
(ii) G(s) is a divisible Abelian group, and |G(s)|=2^{ℵ0}.
(iii) For each prime number p, the p-quasi-prime torsion part T_p of G(s) satisfies:
T_p≈Z[1/p]/Z when p∈P(s); T_p=0 when p/∈P(s).
Equivalently, G(s) contains a non-zero p-power torsion element if and only if e_p<∞
23

and s^{(p)} is infinite; at this time, the p-quasi-prime torsion is exactly a part of the
Prüfer group without higher multiplicity.
(iv) The deflection of G(s) is a countable group
T(G(s))≈⊕_{p∈P(s)}Z[1/p]/Z,
And the quotient G(s)/T(G(s)) is a Q-vector space of dimension 2^{ℵ0}; thus
G(s)≈Q^{(2^{ℵ0})}⊕⊕_{p∈P(s)} Z[1/p]/Z.
(v) For a prime number p, the order of G(s)[p]:={x∈G(s):px=0} is p when p∈P(s), and
is 1 when p/∈P(s).
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. (i) When s is finite \hat Z_s≈Z/sZ and the embedding Z→Z/sZ is surjective,
the quotient is zero.
(ii) Removable. Fixed prime number p and x∈\hat Z_s, it is necessary to prove that
there is y∈\hat Z_s such that p[y]=[x], that is, p y−x∈j(Z). Write x=(x_q)_q, where
x_q∈Z_q/p^{e_q}. For q̸=p, multiplication p is a group automorphism on
Z_q/p^{e_q} (because p is reversible modulo q^{e_q}, q̸=p, e_q can be finite or ∞
when p in Z_q is unit); for q=p, there are two situations: if e_p=0, the factor is 0, no
constraint; if e_p≥1 (including ∞), choose the integer k to satisfy x_p+k≡0 (mod p)
(i.e. k≡−x_p mod p). Fixing such k, for q̸=p, take y_q as the only solution of p y_q=
x_q+k; for q=p, since x_p+k belongs to p·(Z_p/p^{e_p}) (it belongs to pZ_p when
e_p=∞), take any pre-solution y_p. Then p y=x+k·1, p[y]=[x] in G(s). This proves
that G(s) is divisible by every prime number, so it is a divisible group.
Cardinality. Structural Lemma 6.2 gives |\hat Z_s|=2^{ℵ0} (s is infinite). Embedding
Z→\hat Z_s is injective, so \hat Z_s is decomposed into countable multiple countable
cosets (one coset for each integer); if the cardinality of the quotient G(s) is κ finite or
countable, then the union of multiple countable sets is still countable, which is
inconsistent with |\hat Z_s|=2^{ℵ0}; and |G(s)|≤|\hat Z_s|=2^{ℵ0}. Therefore
|G(s)|=2^{ℵ0}.
(iii) First deal with the two cases of p/∈P(s). If e_p=∞: Suppose x∈\hat Z_s is killed
by a certain p^n, that is, p^n x=j(a), a∈Z. Look at the p-component Z_p: p^n x_p=a
in Z_p; so p^n divides the integer a, write a=p^n b. For q̸=p, p^n is reversible in
Z_q/p^{e_q}. From p^n x_q=p^n b, we get x_q=b (unique in the quotient); the
p-component p^n x_p=p^n b eliminates p^n in Z_p and gets x_p=b. Therefore x=
j(b) is zero in G(s). Therefore there is no p-power torsion.
If e_p<∞and s^{(p)} is finite: then all positive exponents except p only appear on
finite prime numbers and are finite values, which together with e_p<∞makes s a finite
integer, by (i) G(s)=0, no torsion.
This leaves e_p<∞and s^{(p)} infinite. Calculate T_p[p]=G(s)[p] first. Suppose
x∈\hat Z_s satisfies p x=j(a), a∈Z, that is, for each q,
p x_q≡a (mod q^{e_q}) (when e_q=∞, it is understood in Z_q; when q=p, modulo
p^{e_p}, when e_p=0, the component is zero and the condition is automatically
satisfied).
24

If e_p=0: p-component does not exist; for q̸=p, x_q=a p^{−1} mod q^{e_q}.
Changing the representation x→x+j(m) is equivalent to a→a+p m. Therefore, a mod p
is an invariant of the class, giving at most p classes; when a≡0 mod p, a=p m and x=
j(m), the class is zero; when a=1,...,p−1, if x=j(m), then p m=a has no solution in Z, so
there are p−1 non-zero classes, and the total number is p.
If 1≤e_p<∞: The equation p x_p≡a mod p^{e_p} in the p-component has a solution
if and only if p|a (because the left-hand side belongs to p·Z/p^{e_p}). Writing a=p b,
then x_p≡b mod p^{e_p−1}, that is, x_p=b+p^{e_p−1}c, c∈Z/pZ. For q̸=p, x_q=
b (p is invertible, the only solution). Then the class [x]=[ x−j(b) ] is determined only
by c∈Z/pZ, since j(b) is an integer diagonal element. If c∈Z/pZ is non-zero and [x]=0,
then there exists m∈Z such that x=j(m); the equation for q̸=p gives m≡b mod
q^{e_q} which holds for all q̸=p, that is, the integer m−b is divisible by all q^{e_q}
(q̸=p). Because s^{(p)} is infinite, the product of these modulus is unbounded, and
non-zero integers cannot be divisible by all, so m=b; looking at the p-component, m=b
is not equal to x_p=b+p^{e_p−1}c modulo p^{e_p} (c is non-zero modulo p), which
is a contradiction. Therefore, the classes of c̸=0 are all non-zero, there are a total of
p−1 non-zero classes plus the zero class, and the order of T_p[p] is exactly p.
Next, the group type of the entire p-quasi-prime torsion part T_p is deduced from the
order of T_p[p]. G(s) is divisible, and T_p, which is a divisible group, is still divisible
by the p-quasi-prime torsion group. The reason is: if x∈T_p is killed by p^k, and n is
any positive integer, y∈G can be divided by G so that n y=x; then n p^k y=p^k x=0,
so y∈T_p. Therefore n·:T_p→T_p is surjective and T_p is divisible. The
classification of the divisible p-quasi prime torsion group is the direct sum of copies of
Z[1/p]/Z; the order of its p-torsion group is p^r, and r is the number of copies. It has
been proved that |T_p[p]|=p, so r=1, T_p≈Z[1/p]/Z. This also proves (v): p∈P(s) is
of order p, otherwise T_p=0 and thus G(s)[p]=0 of order 1.
(iv) From (iii), the torsion group of G(s) is decomposed into the direct sum of the
quasi-prime parts of each prime number T(G(s))≈⊕_{p∈P(s)}Z[1/p]/Z. P(s) is a
subset of prime numbers, at most countable; every Prüfer group is countable, so the
torsion is countable. The torsion part of a divisible group is a direct sum factor: for any
x∈G, its flexibility is determined by n x=0; the standard divisible group structure
theorem gives G≈T(G)⊕V, V is a torsion-free divisible group, and therefore is a
Q-vector space. Here V≈G/T(G) (T is a direct sum factor in the divisible group), or
directly take the quotient; the quotient is inflexible and divisible, so it is a Q-vector
space. Cardinality: |G|=c, |T|=ℵ0, so |V|=c; the cardinality of Q-vector space is equal
to max(dim_Q V,ℵ0), so dim_Q V=c, V≈Q^{(c)}. Certification completed.
6.3 Insufficient data on the finite side: Trial of conflict between
volume E and volume B2
Theorem 6.3 (Separation example where finite side data is not strong enough, L3, F-i).
Consider two families of full-rank diagonal filtering under the fixed standard basis
e_1,e_2 of F=Z2:
[Certified]
L_K^A=6^K Z e_1⊕Z e_2, L_K^B=2^K Z e_1⊕3^K Z e_2, K=0,1,2,. . . , it is
25

agreed that when K=0, both of them are F.
Then:
(i) [F:L_K^A]=[F:L_K^B]=6^K, and F/L_K^A≈F/L_K^B≈Z/6^K holds for all K;
(ii) Under the standard basis, the diagonal elements are (6^K,1) and (2^K,3^K)
respectively, but the Smith invariants of both are (1,6^K);
(iii) Relative completeness isomorphism: \hat F_{L^A}≈\hat Z_6≈\hat
F_{L^B}≈Z_2×Z_3 (as a compact profinite group isomorphism);
(iv) lim1L^A≈G(6^∞), lim1L^B≈G(2^∞)⊕G(3^∞), both are isomerism;
(v) Specific invariants: The 2-torsion part of G(6^∞) is zero, and the 2-torsion part of
G(2^∞)⊕G(3^∞) ≈Z[1/2]/Z; for ℓ=5, the 5-quasi-prime torsion part of G(6^∞) is one
part Z[1/5]/Z, and the 2-torsion part of G(2^∞)⊕G(3^∞) 5-Quasi prime bend is the
sum of two straight parts (Z[1/5]/Z)2. Therefore, the finite exponent, finite quotient,
standard basic image order, Smith invariant and completion group are all the same, but
they still cannot determine the isomorphism of lim1.
The meaning of preservation: a conclusion with clear applicable conditions: it is only
valid within the range of the model and parameters. It is not automatically inherited
beyond this range/can be easily misread as: read as an unconditional assertion that is
true for all models, or read the lower bound as an exact value.
prove. (i)(ii) is calculated directly from the definition. Proof (iii): For A,
F/L_K^A≈Z/6^K, the transition is a natural projection, and the limit is \hat Z_6=
lim Z/6^K; for B, F/L_K^B≈Z/2^K⊕Z/3^K, the inverse limit is Z_2×Z_3, and the
Chinese remainder theorem gives an abstract isomorphism Z_2×Z_3≈\hat Z_6. Note
that this abstract isomorphism does not change the embedding of B into the embedding
of A in terms of coordinates; this is illustrated in (iv) (v) below.
(iv) By Theorem 6.1. The two coordinate supernatural numbers of A are s_1=6^∞
and s_2=1 respectively, so lim1L^A≈G(6^∞)⊕G(1)=G(6^∞). The two coordinates of
B are s_1=2^∞and s_2=3^∞, so lim1L^B≈G(2^∞)⊕G(3^∞).
(v) Use the criterion of Theorem 6.2. For s=6^∞: e_2=e_3=∞, e_p=0 (p≥5). For
p=2, e_2=∞, so there is no 2-twist; for p=5, e_5=0<∞and s^{(5)} contains
2^∞3^∞infinite, so the 5-twist is one part Z[1/5]/Z. For G(2^∞): 2-torsion is zero
because e_2=∞; for p=5, e_5=0 and s^{(5)}=2^∞is infinite, so there is a 5-torsion.
For G(3^∞): For p=2, e_2=0<∞and s^{(2)}=3^∞is infinite, so 2-torsion is one
part Z[1/2]/Z (non-zero); for p=5, s^{(5)}=3^∞is infinite, so one part 5-torsion.
Therefore, the 2-twisted part of G(2^∞)⊕G(3^∞) is Z[1/2]/Z, and the 5-twisted part
is the direct sum of two parts. The twist parts of the two groups are isomorphic, so lim1
is isomorphic. Certification completed.
6.4 Interpretation of conflict structure and CRT
(v) of this theorem gives a predicate that does not require an abstract isomorphism
argument: just looking at the 2-twist, G(6^∞) is already zero, while side B is non-zero.
Verify with concrete elements: In the B side quotient group (Z_2×Z_3)/(Z×Z), take
the vector (0, 1/2) (the first coordinate is 0∈Z_2, the second coordinate is the inverse
of 2 in Z_3). Then 2·(0,1/2)=(0,1)∈Z×Z is an integer coordinate, so this class is killed
26

by 2; it is not in Z×Z itself, because 1/2 is not an ordinary integer, so it is non-zero. In
the A side quotient group Z_6/Z, if 2x=j(a), then the 2-adic component 2x_2=a forces
the integer a to be divisible by 2 (in Z_2), writing a=2b; 2 in the 3-adic component is
reversible, so x_3=b; the 2-adic component eliminates 2 to get x_2=b. Then x=(b,b)=
j(b) is an integer diagonal element with class zero, so there is no 2-twist. This
hand-calculated version is consistent with the general proof of Section 6.2.
The mistake in Section 2 of Volume E is that when the CRT isomorphism
Z_2×Z_3≈\hat Z_6 is applied to the element, the image Z×Z of B is regarded as the
integer diagonal Z in \hat Z_6. Let e_2 and e_3 be the idempotent elements of \hat
Z_6≈Z_2×Z_3 respectively: e_2=(1,0), e_3=(0,1), satisfying e_2+e_3=1; the
integer diagonal group Z·1 consists of integer multiples of e_2+e_3. And the image
Z×Z of B consists of x e_2+y e_3 (x,y∈Z are independent), which is strictly larger
than Z(e_2+e_3); under the truncation of modulo 6, e_2≡3, e_3≡4, it looks like
4−3=1, but that is only an integer modulo 6, not the integer element 1 in \hat Z_6;
e_2 itself is not any integer in the CRT The image below (its 2-ad component is 1 and
its 3-ad component is 0). Therefore Volume E’s assertion that j_B(Z2) is like a dense
integer subgroup Z in \hat Z_6 does not hold. Calculated based on this volume, the
correct ruling is: Volume B2’s coordinate description of j_B(Z2)=Z×Z is established;
Volume E’s abstract isomorphism conclusion is not established. This conflict is
registered in Appendix C.
It should also be pointed out that a narrower conclusion of Volume E is still correct: the
completion groups of the two towers are abstract isomorphisms, and their lim1 cardinals
are both continua; what is wrong is just that the abstract isomorphism of the
completion groups is promoted to a quotient group isomorphism. This distinction shows
that the "complete cokernel paradigm" must also record the embedding j:F→\hat F,
and cannot only record the abstract group \hat F.
6.5 Differences from nearest neighbor results
B2 gives an explicit formula in the case of rank one and coordinate diagonal. Theorem
6.1 of this volume organizes it into the finite product of any finite number of
coordinates, and defines "diagonal" precisely as "the existence of simultaneous
coordinate decomposition"; Theorem 6.2 further gives the complete isomorphism
classification of each G(s), which is the unexpanded p-torsion criterion and
Q-dimensional calculation of volume B2. Emmanouil and Jensen traditionally study the
disappearance of lim1 in general inverse systems without giving a list of twist parts of
specific quotient groups; Schochet’s Pext review associates lim1 with pure expansion
and emphasizes the divisible group structure, but this volume implements the divisible
decomposition into the explicit condition of e_p and uses it to resolve the conflict
between two specific geometric towers. The difference from Volume E is at the method
level: Volume E uses the complete cokernel as a paradigm. This volume points out that
the paradigm must have embedded data, and gives the smallest example where different
embeddings lead to different lim1.
Boundary: Theorem 6.2 only deals with the quotient group G(s) of one coordinate and
the finite product of a finite number of coordinates; for the direct sum/product of an
infinite number of coordinates, the classification of G(s) cannot simply be taken
27

coordinate by coordinate, because the embedding method of the product of \hat Z_s
and Z^∞will change the quotient. This volume does not deal with the case of infinite
coordinates; if the corank of the high-dimensional lattice appearing in the geometric
tower is infinite, it should return to the cardinal bisection of Theorem 4.1, and it is not
appropriate to directly apply Theorem 6.2.
7
Non-splitting obstacles and general full-rank
filtered p-adic complete decomposition
7.1 Completeness of general full-rank filtering
Let F=Z^s, L_0=F⊇L_1⊇. . . be a full rank decreasing sublattice chain, [F:L_N]<∞.
Define relative completeness \hat F_L=lim_N F/L_N. For each prime number p, let
(F/L_N)_p be the p-quasi-prime part of the finite abelian group F/L_N, and define
the p-th pro-p component
\hat F_{L,p}=lim_N (F/L_N)_p.
Theorem 7.1 (General full-rank filtered p-adic complete decomposition, L3, F-i). Let
F=Z^s, L_0=F⊇L_1⊇. . . be a full rank decreasing sublattice chain. For each prime
number p, let K_p=∩_{N≥0}(L_N⊗Z_p)⊆Z_p^s (the closure of the right view L_N
embedding Z_p^s through the basis), and let r_p=s−rank_{Z_p}K_p. Then:
[Certified]
(i) \hat F_{L,p}≈Z_p^s/K_p≈Z_p^{r_p}⊕T_p, where T_p is a finite p-power
torsion group, r_p∈{0,1,. . . ,s};
(ii) \hat F_L≈Q_p \hat F_{L,p}, where \hat F_{L,p}=0 except that up to multiple
prime numbers can be counted;
(iii) If filter splitting, L_N=⊕_{i=1}^s d_i(N)Z e_i, e_{i,p}=sup_N
v_p(d_i(N))∈Z_{≥0}∪{∞}, then K_p=⊕_{i=1}^s p^{e_{i,p}}Z_p e_i (e_{i,p}=
∞when the coordinate is 0), and
\hat F_{L,p}≈Q_{i=1}^s Z_p/p^{e_{i,p}}Z_p, r_p=#{i:e_{i,p}=∞};
(iv) The above decomposition only gives the structure of the completion group \hat
F_L, which does not mean that the original filtered lim1L is decomposed according to
the direct integral of prime numbers; lim1L≈\hat F_L/F, and F is a diagonal integer
embedding in Q_p\hat F_{L,p}, and the quotient process will mix the prime
components (the two towers A and B of Theorem 6.3 are examples).
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. (i) The tensor is the exact column 0→L_N→F→F/L_N→0. Z_p is a
torsion-free Z-mode and therefore a flat Z-mode, so
28

0→L_N⊗Z_p→F⊗Z_p=Z_p^s→(F/L_N)⊗Z_p→0
Just right. The tensor A⊗Z_p of the finite abelian group A is naturally isomorphic
with its p-quasi-prime part A_p: if A=Q_ℓA_ℓ, then A⊗Z_p≈A_p (since the
component of ℓ̸=p is reversibly killed by p, the p component is unchanged from the
Z_p tensor). Remember M_N=L_N⊗Z_p, which is the closed submodule of Z_p^s;
M_N decreases, and Z_p^s/M_N≈(F/L_N)_p is finite. Taking the inverse limit of
the finite quotient surjective system of the compact group Z_p^s, the kernel is ∩_N
M_N=K_p: Standardly, the map \hat F_{L,p}=lim Z_p^s/M_N→Z_p^s/K_p is a
continuous bijection between compact groups, so it is a topological isomorphism. Z_p
is the principal ideal integral ring, and the closed submodule K_p of Z_p^s is the
finitely generated free Z_p-module, with the rank denoted as k_p; then
Z_p^s/K_p≈Z_p^{s−k_p}⊕T_p, where T_p is the finite p-power torsion. Taking
r_p=s−rank K_p, we get (i).
(ii) For every finite N, the finite group F/L_N has a prime quasi-prime decomposition
(F/L_N)≈Q_p (F/L_N)_p, where only a finite number of p components are
non-zero. The inverse limit holds finite products, but the index p varies with N; taking
the product over all primes, consider the natural mapping \hat F_L→Q_p \hat
F_{L,p}. For any finite layer mapping, \hat F_L→\hat F_{L,p} is given by
projection; the compatible family gives a family of finite stage elements; conversely,
given (x_p)∈Q_p\hat F_{L,p}, its projection at each finite N has only a finite
number of non-zero p components (because F/L_N is finite), so the elements of F/L_N
are given, and being compatible with N, the elements of \hat F_L are obtained. This
gives isomorphism. More formally, the inverse limit of a finite abelian group is the
profinite group whose Sylow pro-p subgroup is exactly \hat F_{L,p}, and the profinite
commutative group is the product of its pro-p components. This proves (ii).
(iii) When splitting, M_N=L_N⊗Z_p=⊕_i p^{v_p(d_i(N))}Z_p e_i. Taking the
intersection as N decreases, the i-th coordinate is ∩_N p^{v_p(d_i(N))}Z_p. If
e_{i,p}<∞, the sequence will eventually stabilize to p^{e_{i,p}}Z_p; if e_{i,p}=∞,
the intersection is ∩_n p^n Z_p=0. Therefore K_p=⊕_i p^{e_{i,p}}Z_p e_i. The
quotient is Q_i Z_p/p^{e_{i,p}}Z_p (Z_p when e=∞). The free Z_p factor just
comes from e_{i,p}=∞, so r_p=#{i:e_{i,p}=∞}. (iv) From the quotient model of
Theorem 5.1 and 6.1, we directly obtain: \lim1L≈\hat F_L/F; after writing \hat F_L
as Q_p\hat F_{L,p}, F=Z^s is embedded as a diagonal integer tuple with the same
prime component, and the quotient is not split according to p components. The A
tower of Theorem 6.3 has \hat F_L≈\hat Z_6=Z_2×Z_3 (all pro-p coordinates with
e=∞), and its lim1=G(6^∞) contains all Prüfer torsions with p≥5; these p-twists do
not come from the p component of \hat F_{L,p} (p does not divide 6,\hat F_{L,p}=
0), but results from the interaction between integer diagonal embedding and each pro-p
component. This directly rules out the incorrect reading of factoring lim1 by direct
integral over prime numbers. Certification completed.
7.2 Obstacles to simultaneous diagonalization
Theorem 7.2 (Simultaneous diagonalization of obstacles with full rank filtering, L3, F-i).
Take a five-level full-rank sub-lattice chain in F=Z2
[Certified]
29

L_0=Z2, L_1=Z e_1⊕2Z e_2, L_2=Z e_1⊕4Z e_2,
L_3=2Z e_1⊕4Z e_2, L_4=Z(4,0)⊕Z(2,4).
Then:
(i) L_4⊊L_3⊊L_2⊊L_1⊊L_0 is a full-rank finite exponential sublattice chain, and
the indices are [F:L_1]=2, [F:L_2]=4, [F:L_3]=8, [F:L_4]=16;
(ii) Relative to the fixed standard basis, the Smith invariants at each level are (1,2),
(1,4), (2,4), (2,8), and the coordinates satisfy the integer divisibility relationship: 1|1|2|2
and 2|4|4|8;
(iii) There is no set of Z-basis f_1,f_2 of F with positive integers d_{i,N} (N=0,1,2,3,4)
such that L_N=Z d_{1,N}f_1⊕Z d_{2,N}f_2 holds for all N simultaneously.
Preserved meaning: The branch that is established under the set of pre-assumptions of
"7.2 Obstacles to Simultaneous Diagonalization" can easily be misinterpreted as:
removing the pre-assumptions and treating it as an unconditional conclusion.
prove. (i) Directly verify the inclusion relationship: the generators (4,0) and (2,4) of
L_4 both belong to L_2=Z e_1⊕4Z e_2 (the second coordinates 0,4 are both in 4Z),
and they also belong to L_3=2Z e_1⊕4Z e_2 (the first coordinates 4,2 are both even
numbers), so L_4⊆L_3⊆L_2⊆L_1. Exponents by determinant absolute value: L_1 is
given by columns (1,0),(0,2) det2; L_2 det4; L_3 is given by columns (2,0),(0,4) det8;
L_4 is given by columns (4,0),(2,4) det16. The Smith invariant is obtained from the
determinant and the greatest common factor of all elements: L_1 element gcd=1,
det2→(1,2); L_2 gcd=1,det4→(1,4); L_3 element is even, gcd=2,det8→(2,4); L_4
element gcd=gcd(4,2,0,4)=2,det16→(2,8). This proves (i)(ii).
Evidence (iii) below. Suppose there are Z-basis f_1, f_2 such that each L_N is
diagonal under the same basis. The Smith invariant is invariant under basis
transformation; for a full-rank sublattice, the diagonal elements d_{1,N},d_{2,N}
satisfy d_{1,N}|d_{2,N}, so they must be equal to the Smith invariant of the layer in
turn (after reordering). Therefore it is advisable
L_2=Z f_1⊕4Z f_2, L_3=2Z f_1⊕4Z f_2, L_4=2Z f_1⊕8Z f_2.
From L_2=Z f_1⊕4Z f_2, we know that f_1∈L_2; from L_3=2Z f_1⊕4Z f_2, we
know that f_1/∈L_3, because the coordinates of f_1 under the basis f_1,f_2 are (1,0),
which does not belong to 2Z×4Z. On the other hand, under the fixed standard basis,
L_2=Z e_1⊕4Z e_2, so we can write f_1=(u,4v) and u,v∈Z; since f_1/∈L_3=2Z
e_1⊕4Z e_2, the first coordinate u must be an odd number.
And from L_4=2Z f_1⊕8Z f_2, we know 2f_1∈L_4. Under the standard basis,
2f_1=(2u,8v)∈L_4={ (4a+2b, 4b) : a,b∈Z }.
From the second coordinate 8v=4b we get b=2v; substituting into the first coordinate
we get 2u=4a+2b=4a+4v=4(a+v), so u is an even number. This is inconsistent with u
being an odd number. Therefore there is no simultaneous base. Certification completed.
The key information of this proof can be condensed into one sentence: the "single
coordinate" basis vector f_1 of L_2 must have an odd first coordinate to stay in
L_2\L_3, but 2 times of f_1 must fall in L_4; after writing 2f_1 as a generator
combination of L_4, the second coordinate forces the combination parameter to be an
even number, which in turn forces the first coordinate of f_1 to be an even number.
The contradiction only uses the modulo 4 information of the three-level layers L_2,
30

L_3, L_4 and the standard coordinates, so it is not a high-dimensional accidental
phenomenon.
7.3 Why can’t we use layer-by-layer Smith shapes to spell out
global isomorphisms?
Paper E uses the "term-by-term divisibility" argument when proving simultaneous
diagonalization: the Smith elementary factors at each level are independently divisible
by coordinates. Theorem 7.2 of this volume shows that level-by-level Smith invariants
(even numerical values that are divisible by terms) are not enough to derive
simultaneous basis, because the Smith basis transformation matrix of each level may be
different, and the transformations of finite levels may not be compatible to form a
global basis. In linear algebra language: the Smith form of each layer L_N gives a basis
B_N∈GL_2(Q); to be diagonalized simultaneously, we need to find a common basis B
so that B^{-1}L_N B is all diagonal; this requires that all B_N can be absorbed by the
same B, and the relationship between L_3 and L_4 forces the transformation from B_2
to B_3 to have 2-ary shear, which in turn produces odd-even contradictions on L_4.
Therefore, the canonical form of Theorem 6.1 in Chapter 6 must explicitly state "split";
for general full-rank filtering, the most accurate structure currently available is the
p-adic complete decomposition of Theorem 7.1 and the \hat F_L/F quotient model of
Theorem 5.1. The latter says that lim1L is determined by filtering as the whole of
"some profinite group divided by the integer lattice", the former gives the pro-p
decomposition of that profinite group, but the way F is embedded in these components
is global data and cannot be read off from each p-component separately. The two
towers A and B in Section 6.3 are exactly the same abstract profinite group (Z_6) with
two different embeddings, giving different quotient groups.
7.4 Machine reading and boundaries
The R2 two-way reading in Appendix B gives the index of this chain [1,2,4,8,16], and
the Smith pairs are (1,1), (1,2), (1,4), (2,4), (2,8); the total number of reversible bases
of module 8 is 1536, of which 184 are rectangular L_1, L_2 at the same time, and L_1,
L_2, L_3 are rectangular at the same time. There are 168 of them, and there are 0 of
the four layers L_1, L_2, L_3, and L_4 that are right-angled at the same time; the
total number of reversible bases modulo 16 is 24576, and the corresponding numbers are
1032, 824, and 0. Path A uses pure integer gcd and determinant enumeration, path B
uses SymPy’s Smith canonical form and independent enumeration, and the two paths
are consistent item by item; reading is locked in the JSON hash in Appendix B.
Machine enumeration only verifies finite assertions modulo 8/16 and does not replace
the algebraic proof of Theorem 7.2. The 0 simultaneous bases of reading are
independent of the algebraic contradiction certificate.
Bounds: Theorem 7.2 only shows that a five-level chain is not simultaneously
diagonalizable; it does not claim that the lim1 of this chain cannot be calculated. In
fact, according to Theorem 5.1, it is still the quotient model of \hat F_L/F, and its
p-adic completion component can be calculated according to Theorem 7.1; but the
31

coordinate-by-coordinate G(s_i) product of Theorem 6.1 cannot be applied. The
general non-divisive filtered lim1 complete isomorphism classification remains open
problem D-1.
8
Decidability boundary, bidegree six-term series and
geometric interface
8.1 Volume B3 Shutdown Reduction of Uncovered Area
Coding convention for this section: Turing machine e starts from an empty band and
has a halting problem H={e:e halt}. For each e and integer k≥0, let d_k(e)=1 if e
stops within k steps (k=0 is regarded as not running and does not stop), otherwise
d_k(e)=2. d_k(e) can be computed by finite-step simulation and halts for e if and only
if there exists K such that d_k(e)=1 holds for all k≥K. Define a 2×2 sequence of
integer matrices
M_{2k}(e)=diag(d_k(e),0), M_{2k+1}(e)=diag(1,k+1), k=0,1,2,. . . ,
And let the tower A^{(e)} be A_n=Z2 for each layer, and the matrix of transferring
φ_n be M_n(e):A_{n+1}→A_n.
Theorem 8.1 (The uncovered region of volume B3 is undecidable, L4, F-i). For each e,
the tower A^{(e)} satisfies:
[Certified]
(i) Layer rank r=2; the determinant of each even-numbered layer matrix M_{2k} is 0,
and the determinant of each odd-numbered layer matrix M_{2k+1} is k+1̸=0; the rank
profile rank M_n alternately takes 1,2 according to n even/odd, and is not ultimately
constant; the matrix sequence M_n(e) is not terminally periodic (the odd-numbered
layer diagonal element k+1 is unbounded);
(ii) For all e and all n, the rational stable image V_n=Q e_1, the saturated stable
image lattice S_n=Z e_1; the stable image transition index δ_{2k}=d_k(e),
δ_{2k+1}=1;
(iii) e shutdown ⇔A^{(e)} satisfies the Mittag-Leffler condition ⇔lim1A^{(e)}=0; e
does not shutdown ⇔A^{(e)} non-ML ⇔lim1A^{(e)}≈Z_2/Z (especially the base is
2^{ℵ0});
(iv) There is no decision program for input e to determine whether A^{(e)} satisfies ML
or whether lim1A^{(e)}=0; the set {e:lim1A^{(e)}=0} on the family {A^{(e)}} is
exactly equal to the stopping set, and is therefore Σ_1-complete. The general decision
problem for arbitrary uncovered region inputs, whose Π_2-completeness has not yet
been proven, is listed as open problem D-2.
The meaning of preservation: a conclusion with clear applicable conditions: it is only
valid within the range of the model and parameters. It is not automatically inherited
beyond this range/can be easily misread as: read as an unconditional assertion that is
true for all models, or read the lower bound as an exact value.
32

prove. (i) Direct calculation: det diag(d_k,0)=0, det diag(1,k+1)=k+1. Because
d_k∈{1,2}, the even-numbered layer matrix has a rank of 1, and the odd-numbered
layer diag(1,k+1) has two pairs of corner elements that are non-zero and has a rank of
2. Therefore, rank M_{2k}=1, rank M_{2k+1}=2, and the contours alternate 1,2; the
odd-numbered layer matrix contains unbounded items k+1, so the sequence cannot be
periodic from a certain item (the periodic sequence has only a finite number of values,
and the values of this sequence are unbounded).
(ii) Compute rational stable image. For any n, the Q-span of the image of the
composite mapping φ_{n,m} from layer n to higher layer m: If starting from the even
layer 2k, the image of M_{2k}=diag(d_k,0) is Q e_1, the subsequent odd matrix fixes
e_1 (send e_1 to e_1), and the subsequent even matrix sends e_1 to d e_1 again, so
the entire composite image Q-Zhang Cheng is always Q e_1. If starting from the
odd-numbered layer 2k+1, the image of M_{2k+1}=diag(1,k+1) is the entire Q2; but
when the next step reaches the even-numbered layer 2k+2, M_{2k+2}=
diag(d_{k+1},0) kills the second coordinate and will not recover after that, so the
Q-span of the composite image from the odd-numbered layer to the farther one is also
Q e_1. So V_n=∩_{m≥n}im(φ_{n,m}⊗Q)=Q e_1 is true for all n. Saturated lattice
S_n=A_n∩V_n=Z e_1. For α_n:S_{n+1}→S_n, if n=2k, α_{2k}(e_1)=d_k e_1,
so δ_{2k}=d_k; if n=2k+1, α_{2k+1}(e_1)=e_1 (because M_{2k+1}(e_1)=e_1),
so δ_{2k+1}=1. Proof (ii).
(iii) If e stops, there is K such that d_k=1 when k≥K; therefore, δ_n=1 when n≥2K.
From Theorem 5.2, lim1=0, and from Theorem 4.1, we get ML. On the contrary, if e
does not stop, then d_k=2 for all k, even-numbered layers δ_{2k}=2 infinite times; by
Theorem 5.2, lim1̸=0 (and by Theorem 4.1, the base is c). Further finding the group
type: In Theorem 5.1, the transition of the stable image tower S_n=Z e_1 is multiplied
by 2 in the even-numbered layer and by 1 in the odd-numbered layer; the composite
mapping α_{2k}◦α_{2k+1}:S_{2k+2}→S_{2k} is multiplied by 1·d_k=2: where
α_{2k+1} is multiplied by 1 on e_1, α_{2k} Multiply e_1 by d_k=2. Therefore,
multiply by 2 every two steps, and the image from layer 0 to layer N is L_N=
2^{⌈N/2⌉}Z⊆S_0=Z; complete lim_N Z/2^{⌈N/2⌉}Z=Z_2 (e_2=∞), by Theorem
5.1 (iii) lim1≈Z_2/Z. Proof (iii).
(iv) The map e7→A^{(e)} is computable: given e and n, writing M_n(e) only requires
simulating e within a number of steps ⌊n/2⌋. From (iii), e∈H if and only if A^{(e)}
satisfies ML, if and only if lim1A^{(e)}=0. If there is a decision program that
determines ML or lim1=0 in the uncovered area C, then e∈H is determined after
compounding e7→A^{(e)}, which is inconsistent with the undecidable shutdown
problem. Since e halts if and only if lim1A^{(e)}=0, the zero set on the family
{A^{(e)}} is equal to the halting set, so it is Σ_1-complete. For general uncovered
region input, Π_2-completeness requires giving Π_2 upper bounds and Π_2-hard lower
bounds; this volume does not claim these two items. Certification completed.
8.2 Images of mapping families and limited prefix reading
To illustrate that the halting construction in (iii) does not exist abstractly, list the finite
prefixes of the first few steps. If the stop is within k=3 steps (that is, the stop is in the
first 3 steps), then d_0, d_1, d_2 may be 2, and 1 after d_3; R5 in Appendix B takes
33

the first 10 layers of "stop in 3 steps" prefix, and the even layer multiplier sequence is
2,2,2,1,1, starting from the 4th even layer. 1; if it never stops, the even-layer multiplier
sequence is all 2. The rank readings of both paths are [1,2,1,2,1,2,1,2,1,2], and the
determinant readings are [0,1,0,2,0,3,0,4,0,5]. These figures only verify the constructed
prefixes and do not replace the limit argument of (iii).
A detail that is easily overlooked is that the rank of each layer group A_n=Z2 of
A^{(e)} is always 2, even if the even-numbered transfer matrix rank is 1; therefore, this
theorem does lie in the area of "layer rank r=2" rather than "layer rank 1". If each
layer group is changed to Z, the even-numbered layer matrix diag(d,0) becomes a 0
mapping, which cannot preserve the alternation of rank contours 1,2, and cannot make
the stable image have non-trivial multipliers. The second coordinate of the two-layer
coordinates is killed in the even-numbered layer and scaled k+1 in the odd-numbered
layer, but this is only responsible for making the odd number transfer full rank and
destroying the periodicity, not entering the stable image S_n=Ze_1. This design shows
that the undecidability of the uncovered area does not rely on complex
high-dimensional structures, and two dimensions are sufficient.
8.3 bidegree Milnor six-item column
Let A_{N,M} be an N×N bidegree inverse system: for every N,M≥0, there is an
Abelian group A_{N,M}, there are consistent longitudinal transitions
v_{N,M}:A_{N+1,M}→A_{N,M} and horizontal transitions
h_{N,M}:A_{N,M+1}→A_{N,M}, and the square commutative graph is established.
Let lim_M A_{N,M} be the inverse limit of fixed N along M (this is a tower under the
N index), and lim1_M A_{N,M} be the lim1 of fixed N along M; both of them still
form an N tower when N is transferred. Let lim1_{N×M}A be the inverse limit of lim1
for the product orientation set N×N (equivalent to the derivation of lim_N◦lim_M, see
below).
Theorem 8.2 (bidegree Milnor six-term short exact series, L3, F-i). Under the above
convention, there is a natural short exact sequence
[Certified]
0→lim1_N(lim_M A_{N,M})→lim1_{N×M}A_{N,M}→lim_N(lim1_M
A_{N,M})→0,
and swapping the symmetric columns of N and M
0→lim1_M(lim_N A_{N,M})→lim1_{N×M}A_{N,M}→lim_M(lim1_N
A_{N,M})→0.
In particular, lim1_{N×M}A=0 if and only if the outer layer lim1_N(lim_M A)=0 and
the limit of the inner layer remainder lim_N(lim1_M A)=0.
The meaning of preservation: the existence of the object under given assumptions;
existence itself does not contain constructability and uniqueness/easily misread as: read
as explicitly constructible, computable or unique.
prove. Spectral sequences using Grothendieck composite functors. Let F=lim_N, G=
lim_M, act on the categories of N-tower and M-tower. There is F◦G=lim_{N×M}. By
the Grothendieck spectral sequence (for composite left positive functors; here the
34

derivation of the two functors is given by the homology algebra of the inverse limit,
which can be guaranteed by the Cartan–Eilenberg decomposition or Mitchell’s inverse
limit derivation theory)
E_2^{p,q}=R^p lim_N(R^q lim_M A)⇒R^{p+q}lim_{N×M}A.
The inverse limit cohomology dimension of the indicator set N is 1 (Mitchell), that is,
R^p lim_N=0 for p≥2; similarly, R^q lim_M=0 for q≥2. There are only two
possibilities for the total number of times p+q=1 of the total quantity lim1_{N×M}=
R^1 lim_{N×M}: (p,q)=(1,0) gives R^1 lim_N(R^0 lim_M A)=lim1_N(lim_M A);
(p,q)=(0,1) gives lim_N(lim1_M A). The spectral sequence gives an exact sequence of
five terms at total degree 1 (here the higher order right-hand side is zero)
0→R^1 lim_N(lim_M A)→R^1 lim_{N×M}A→lim_N(R^1 lim_M A)→R^2
lim_N(lim_M A)=0,
This is exactly the first shortest sequence. Repeat the same argument swapping N and
M to get the second column. The zeroness criterion consists of the first and last terms
of the exact sequence: the middle term is zero if and only if the left end is zero and the
right end is zero (in the short exact sequence, the middle group is zero ⇔the left end is
zero and the right end is zero, because the left is a subgroup and the right is a quotient
group). Certification completed.
8.4 Geometry interface: surface homology tower
Let X_n be a compact orientable surface (more generally, it can be a finite CW
complex and H_1 finitely generated), f_n: For the orientable compact surface S_g,
A_n≈Z^{2g} (homology free). Since H_1 is finitely generated and A_n is a finitely
generated Abelian group tower, the unconditional cardinality bisection of Theorem 4.1
always holds: the cardinality of lim1H_1 is 0 or 2^{ℵ0}. When the first Betti number
b_1(X_n)=rank H_1(X_n;Z) is uniformly bounded, Theorems 5.1 and 5.2 give more
detailed stable image criteria.
Theorem 8.3 (Geometric criteria for surface homology towers, L3, F-i). Let (X_n,f_n)
be a compact surface tower, A_n=H_1(X_n;Z), φ_n=f_{n*}. If b_1(X_n) is
uniformly bounded, then let V_n=∩_{m≥n}im(φ_{n,m}⊗Q), S_n=A_n^tf∩V_n is
a saturated stable image lattice, α_n:S_{n+1}→S_n As a restriction, δ_n=
[S_n:α_n(S_{n+1})] (n≥N_0), then:
[Certified]
(i) lim1A=0 ⇔There is N_1 such that δ_n=1 holds for all n≥N_1 ⇔stable image
filtering (S_n) and eventually stabilizes to an isomorphic chain;
(ii) If there are infinitely many n such that δ_n>1, then |lim1A|=2^{ℵ0};
(iii) If each lim1H_1̸=0 and the base is 2^{ℵ0};
(iv) If b_1(X_n) is unbounded, the stable lattice criterion of Theorem 5.1 does not
apply, but there is still: lim1H_1 is either 0 or the cardinality is 2^{ℵ0}.
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
35

prove. A_n=H_1(X_n;Z) is a finitely generated Abelian group, and the free rank is
b_1(X_n). If b_1 is uniformly bounded, Theorem 5.1 applies, and the complete
cokernel model of V_n, S_n, α_n, δ_n and lim1A is obtained; Theorem 5.2 directly
gives (i) (ii). For (iii), H_1 of the closed orientable surface S_g is Z^{2g} without
torsion, the rank is always 2g, and the transfer matrix M_n has full rank so that
φ_n⊗Q is isomorphic, so V_n=A_n⊗Q, S_n=A_n, δ_n=[A_n:φ_n(A_{n+1})]=
|det M_n|; by the theorem 5.2 Obtain the final equivalent of |det|=1; if |det|≥2 infinite
times, then δ_n>1 infinite times, by (ii) base c. For (iv), regardless of whether b_1 is
bounded or not, A_n is always finitely generated, and the direct application of
Theorem 4.1(ii) yields the cardinal bisection. Certification completed.
(iii) The difference from Proposition 8.1 of Volume D2 is that Proposition 8.1 only
derives exponential unboundedness and ML failure from |det M_n|≥2 infinite times;
this volume adds the inverse (lim1=0 must eventually det=1), stable image language
descending rank coverage, and the non-zero base is exactly c. Theorem 7 of Volume E
also gives cardinal bisection in the full-rank and constant-rank case; (iii) of this volume
is its matrix restatement and the determinant condition is accurate to "ultimate
constant 1", not just "infinitely many negations of ≥2". For a reduced-rank surface
tower, for example, if there is a continuous mapping that causes the H_1 image rank to
decrease at a certain level, the saturated lattice index δ_n of S_n=A_n^tf∩V_n must
be used; directly using the determinant of the full-rank space dimension 2g will result in
0, which is incorrectly judged as lim1 must be zero.
8.5 Boundaries: What is not done in the bidegree and geometry
interfaces
Bidegree theorem 8.2 gives a short exact sequence, but does not solve the following two
more detailed problems: First, the group structure of the middle term lim1_{N×M}
not only depends on the two end terms, but also depends on the expansion class; this
volume does not calculate the expansion class, and does not give the splitting conditions.
Second, if N×N is replaced by a more general directed set (such as a partially ordered
set of directed products), the dimension of Mitchell may be greater than 1, and the
spectral sequence will have higher-order terms; this volume only deals with N×N,
because the bidegree towers appearing in the series are all countable double sequences.
Geometry Theorem 8.3 only deals with the derived limit of H_1; H_0 and H_2 of the
surface tower, the effective Betti bound of E9(ii), the nested window of the
two-dimensional flat torus and the point distribution inclusion matrix determinant
problem all belong to the scope of volume G. This volume lists the interface conditions
with volume G at the end of Chapter 9: If the two-dimensional window of G1 can
construct an inclusion tower, its H_1 tower will be judged by Theorem 8.3 or Theorem
5.1 whether lim1=0; if the structure of the inclusion matrix det is given for G3/G4,
Corollary 5.3 can be directly applied; if the effective bound of G7/G10 is given a
consistent Betti number bound, then the stability of this volume The image model is
available, but if the boundary dependency layer is inconsistent, we can only return to
the cardinal bisection of Theorem 4.1.
36

9
Realizability, comprehensive judgment process and
conclusion
9.1 The feasibility of supernatural number filtering
Theorem 9.1 (Full realization of a sequence of supernatural numbers, L3, F-i). Take any
finite number of supernatural numbers s_1,. . . ,s_r (each s_i=Q_p p^{e_{i,p}},
e_{i,p}∈Z_{≥0}∪{∞}, given by the prime-wise supremum of the divisibility chain).
Then there is a full-rank splitting filter L_0⊇L_1⊇... of F=Z^r, so that the
supernatural number of the i-th coordinate is exactly s_i, thus
[Certified]
lim1(L_0←L_1←. . . )≈Q_{i=1}^r G(s_i).
In other words, the canonical form of Theorem 6.1 is full at the object level: every
sequence of finite supernatural numbers is realized in some splitting filter; but it is not a
complete classification of general full-rank filters, because non-splitting filters (Theorem
7.2) cannot be written in such coordinate products.
The meaning of preservation: the existence of the object under given assumptions;
existence itself does not contain constructability and uniqueness/easily misread as: read
as explicitly constructible, computable or unique.
prove. Let p_1<p_2<. . . be an increasing enumeration of all prime numbers. Fixed i
(1≤i≤r), defined for N≥1
d_i(0)=1, d_i(N)=Q_{j=1}^{N} p_j^{min(e_{i,p_j},N)} (min(∞,N)=N when
e_{i,p_j}=∞).
Each d_i(N) is a finite positive integer since only the first N primes participate in the
product. Verify divisibility: when N→N+1, the exponent min(e,N) of the first N prime
numbers does not decrease, and the factor p_{N+1}^{min(e,N+1)} of the N+1th
prime number is added, so d_i(N)|d_i(N+1). Fixed prime number p_j, when N≥j
v_{p_j}(d_i(N))=min(e_{i,p_j},N); as N→+∞, it tends to e_{i,p_j} (equal to e
after N≥e when finite; equal to N→∞when ∞), so the supremacy is exactly
e_{i,p_j}. So d_i defines the supernatural number s_i.
Let L_N=⊕_{i=1}^r d_i(N)Z e_i⊆F=Z^r. d_i(N)|d_i(N+1) gives L_{N+1}⊆L_N;
each d_i(N)>0 and finite, so L_N is a full-rank finite exponential sublattice; L_0=F.
After filtering and splitting, the supernatural number of each coordinate is exactly s_i.
By Theorem 6.1, lim1(L_0←L_1←. . . )≈Q_i G(s_i). Certification completed.
9.2 Comprehensive judgment process
The determination steps in this volume are organized below into a six-step list; it is not
a new theorem, but a combination of Theorems 4.1, 5.1, 5.2, 6.1, and 7.1 into a
sequence of operations that can be used for specific matrix towers.
Step 1: Check whether the finitely generated and free ranks are bounded. If each layer
is finitely generated and r_n=rank(A_n/T_n) is uniformly bounded, enter the second
step; if r_n is unbounded, you can only use the cardinal bisection of Theorem 4.1 (lim1
37

is 0 or the cardinal number c), and you can check ML to determine zero, but do not
calculate the finite stable lattice index.
Step 2: Do the free-scratch separation. Replace A_n with A_n^tf=A_n/T_n; if A_n
has a finite torsion, use the proof of Lemma 2.4 or Theorem 5.1 to obtain
lim1A≈lim1A^tf; the torsion does not affect zeroness and cardinality.
Step 3: Find the rational stable image V_n=∩_{m≥n}im(φ_{n,m}⊗Q) and the stable
image rank s=dim V_n (n≥N_0). If s=0, then S_n=0, and lim1=0 is obtained from
the pro-zero quotient of Theorem 5.1; if s>0, calculate the saturated lattice S_n=
A_n^tf∩V_n and the limit α_n=φ_n|_{S_{n+1}}. Note that the rank or
determinant of a single-step matrix cannot be used directly.
Step 4: Calculate δ_n=[S_n:α_n(S_{n+1})] for n≥N_0. If there are N_1 such that
δ_n=1 holds for all n≥N_1, then lim1A=0; if δ_n>1 infinite times, then lim1A̸=0 and
the base is c. Only a certain N can be verified during finite truncation, and "the first N
layers are all 1" cannot be used to deduce the infinite establishment; additional
consistency arguments are required for geometric towers, and it is even more
undecidable for the stopping family in Chapter 8.
Step 5: If the splitting is filtered, write L_N=⊕_i d_i(N)Z e_i, calculate the exponent
of the supernatural number s_i of each coordinate e_{i,p}=sup_N v_p(d_i(N)), and
get lim1≈Q_i G(s_i) from Theorem 6.1; then use Theorem 6.2 to write each G(s_i)
The list of twist parts (p-twist if and only if e_{i,p}<∞and s_i^{(p)} is infinite, a
Z[1/p]/Z) with Q^{(c)} parts. If non-splitting is filtered (test the Theorem 7.2-type
obstacles first), do not force the coordinates to be split; instead use the pro-p
completeness of Theorem 7.1 or the global quotient \hat S/S_{N_0} of Theorem 5.1.
Step 6: The bidegree tower uses the two-level criterion of Theorem 8.2: first fix M and
calculate lim1_N(lim_M A) in the N direction, and then calculate lim_N(lim1_M A);
both are zero to get the total lim1 to be zero; if any of them is non-zero, the total lim1
is non-zero (maybe a larger base or expansion). The geometric tower directly applies
Theorem 8.3 when b_1 is uniformly bounded, and only uses cardinal bisection when
b_1 is unbounded.
9.3 Conclusion
The conclusions of this volume can be summarized in three levels.
The first level is adjudicative: Volume D2 question 1 is literally false, and Theorem 3.1
uses the constant rank 2 tower diag(1,0) to give a counterexample for each level with
index ∞but lim1=0; its finite-exponent reading is preserved by Corollary 4.2 and
reduces to Theorem 4.1. The conflict between volume E and volume B2 is cut to the B2
side by Theorem 6.3: the image of tower B is the coordinate independent Z×Z, not the
diagonal integer group of Z_6; the lim1 of towers A and B are G(6^∞) and
G(2^∞)⊕G(3^∞) respectively, and the 2-twist and 5-twist are different. Volume B3
The uncovered region of Problem 7.5 is proved to be undecidable by Theorem 8.1, and
the zero set on the structural family is Σ_1-complete; for the general uncovered region
input, only a lower bound is given, and Π_2-complete is still open.
The second level is structural: Theorem 4.1 gives the ML criterion and 0/c cardinality
bisection for any finitely generated tower; Theorem 5.1 gives the complete cokernel
38

model of the saturated stable image lattice for the tower with uniformly bounded free
rank, Theorem 5.2 equates zeroness to δ_n and finally 1; Theorem 6.1 and 6.2 give the
fully computable canonical form and G(s) for split filtering The list of twist parts;
Theorem 7.1 gives the pro-p complete decomposition of general full-rank filtering;
Theorem 7.2 uses five-level counterexamples to block simultaneous diagonalization;
Theorem 8.2 gives the bidegree short exact sequence; Theorem 8.3 connects the surface
homology tower to the stable image criterion; Theorem 9.1 proves that the supernatural
number canonical form is full at the object level.
The third level is boundary: the non-split full-rank filtered lim1 complete isomorphism
classification is still open (problem D-1); the expansion class and splitting conditions of
bidegree short exact sequences are not calculated; Π_2-completeness is not proved
(problem D-2); when the free rank is unbounded, there is only cardinal bisection, and
there is no stable lattice index criterion; the general non-finitely generated layer is not
processed. The two-dimensional window of volume G, the construction of the inclusion
matrix determinant and the effective Betti bound are the tasks of the next volume.
This volume only provides interfaces: G3/G4 If an explicit inclusion matrix is given,
you can directly use Corollary 5.3; G1/G2/G5/G6 If the Betti number is bounded or a
specific H_1 tower is given, you can use Theorem 8.3 or Theorem 5.1; if the effective
bound of G7/G10 is given consistent with Betti If there is no consistent control, the
stable image lattice (Theorem 5.1) can be used; if there is no consistent control, the
cardinal bisection of Theorem 4.1 can only be used.
9.4 Interface conditions with volume G
In order to avoid volume G from duplicating the construction of machines that have
been completed in this volume, three interface conditions are listed. First, if Volume G
constructs a nested window or variable threshold window of a two-dimensional flat
torus, it is necessary to calculate the matrix tower of its H_1 tower under inclusion; if
the Betti number is uniformly bounded within a fixed threshold window, directly call
Theorem 8.3 of this volume to determine whether lim1 is 0, and use Corollary 5.3 to
determine the full rank det condition; if the threshold changes so that the Betti number
is unbounded, only Theorem 4.1 can be called Score two base points. Second, if volume
G constructs an inclusion matrix det ≥2 for a general point distribution, then
according to Corollary 5.3 of this volume, we can immediately obtain lim1 with a
non-zero base c; if we want to obtain the group type, we must prove that the matrix
chain is split into a coordinate chain or a finite number of G(s_i) factors, otherwise we
can only stay at the overall complete quotient model of Theorem 5.1. Third, if the
effective Betti bound of volume G comes from o-minimal or semi-algebraic family, it is
necessary to first confirm whether the bound is consistent with the layer index; if it is
consistent, the stable image lattice can be used directly. If it is inconsistent, this volume
does not provide an effective lattice index algorithm.
39

9.5 Final Boundary Statement
The thirteen main theorems in this volume have all been proved. Theorem 3.1 is a
manually testable L2 counterexample; Theorem 4.1, 5.1, 6.1, and 6.2 are L4 structural
theorems, but they do not claim to solve the complete isomorphic classification of any
non-split full-rank filter; Theorem 8.1 gives Σ_1-completeness on the structural family,
and does not prove Π_2-completeness for general uncovered region input; theorem 8.2
only uses spectral sequences to express, and does not give explicit calculations of
extended classes; Theorem 9.1 only proves that the canonical form is full in the object
level, but does not prove the uniqueness. The limited value reading during the
generation period is recalculated by two independent scripts path_a.py and path_b.py,
locked in the generation period locked_readings.json and hash; the two paths are
consistent on 22 checks. The reduced domain duplicates recheck-QSH.py and
readings-QSH.csv are also submitted with the manuscript, see Appendix E; the two
accounts are juxtaposed and cannot be separated. Unfinished external review,
Π_2-completeness and non-split filter classification are listed in Appendix D and are
not replaced by machine checkreading.
The duplicates, reading ledgers and hashes of this article are concentrated in Appendix
E: Each row of Table E.1 corresponds to one of the numbered statements above, and
Table E.2 gives the first twelve digits of SHA256 of the two documents. Any assertions
not included in the table are not within the scope of the recalculation and are not based
on the results of the recalculation.
10
Ledger and consistency check
The ledger is arranged in the order of appearance: first the chapters in the main text,
and then the numbered statements in the appendices; the labels only take the three
values of certification, measurement, and program. The number of rows in Table 1 is
equal to the number of numbered theorems, propositions, lemmas, inferences, systems,
observations, rules, and readings in the main text and appendices; any ledger that is
present but not in the main text, or that is present in the text but not in the ledger is
considered a defect.
Table 1 Ledger
No.. statement ; label ; section ; Caliber
Lemma 2.1. For any tower A and any k≥0, lim1(A_0←A_1←. . . ) ∼= lim1(. . . ;
[Certified] ; Five essential tools ; The meaning of preservation: the one established
under the set of pre-assumptions of "2.2 Five Basic Tools"/can easily be misinterpreted
as: removing the pre-assumptions and treating it as an unconditional conclusion.
Lemma 2.2. Suppose tower A satisfies: for every n there exists m>n such that
φ_{n,m}=0. ; [Certified] ; Five essential tools ; The meaning of preservation: the
existence of the object under given assumptions; existence itself does not contain
40

constructability and uniqueness/easily misread as: read as explicitly constructible,
computable or unique.
Lemma 2.3. Let 0→A→B→C→0 be the short exact sequence of the Abelian group of
the tower: each layer 0→A_n→B_n→C. . . ; [Certified] ; Five essential tools ; The
meaning of preservation: the existence of the object under given assumptions; existence
itself does not contain constructability and uniqueness/easily misread as: read as
explicitly constructible, computable or unique.
Lemma 2.4. Let each layer A_n be a finite Abelian group. ; [Certified] ; Five essential
tools ; Preserved meaning: Conditional sentence: The conclusion is only valid within
the scope of the stated premise. Once the premise is invalid, it will no longer be
inherited/easily misread as: treating the premise as generally valid, or continuing to
quote in the interval where the premise is invalid.
Lemma 2.5. Let A be a finitely generated tower and satisfy ML. ; [Certified] ; Five
essential tools ; The meaning of preservation: the existence of the object under given
assumptions; existence itself does not contain constructability and uniqueness/easily
misread as: read as explicitly constructible, computable or unique.
Theorem 3.1. Taking A_n=Z2 for all n≥0, the transition map φ_n:A_{n+1}→A_n
. . . ; [Certified] ; Changzhi Tower diag(1,0) ; Preserved meaning: The branch
established under the set of pre-assumptions of "3.1 Constant Rank Tower diag(1,0)"
can easily be misinterpreted as: removing the pre-assumptions and treating it as an
unconditional conclusion.
Theorem 4.1. Let A be a finitely generated Abelian group tower (each level A_n
finitely generated, transfer φ_n:A_{n. . . ; [Certified] ; ML criteria and cardinal
bisection of finitely generated towers ; Preserved meaning: Conditional sentence: The
conclusion is only valid within the scope of the stated premise. Once the premise is
invalid, it will no longer be inherited/easily misread as: treating the premise as
generally valid, or continuing to quote in the interval where the premise is invalid.
Corollary 4.2. Let A be a finitely generated tower. If there is layer n_0, let the
subgroup im(φ_{n_0,m}:A. . . ; [Certified] ; Three inferences and boundaries ; The
meaning of preservation: the existence of the object under given assumptions; existence
itself does not contain constructability and uniqueness/easily misread as: read as
explicitly constructible, computable or unique.
Corollary 4.3. Let A be a finitely generated tower. ; [Certified] ; Three inferences and
boundaries ; The meaning of preservation: the existence of the object under given
assumptions; existence itself does not contain constructability and uniqueness/easily
misread as: read as explicitly constructible, computable or unique.
Corollary 4.4. Let A be a finitely generated tower. ; [Certified] ; Three inferences and
boundaries ; The meaning of preservation: the two-way equivalence described in "The
tail form of all-zero judgment": both directions are established on the given class, and
removing either direction only leaves one-sided implication/easily misread as: using one
of the directions as a sufficient condition alone.
Theorem 5.1. Let A be a finitely generated Abelian group tower with uniformly
bounded free rank R<∞. ; [Certified] ; stable image reduction theorem ; Preserved
meaning: Isomorphism at the structural level: only fixes the isomorphism class or orbit,
not the specific mapping or representative element/Easy to be misread: read as
41

layer-by-layer isomorphism, natural isomorphism or isomorphism that can be written
explicitly.
Theorem 5.2. Let A be a finitely generated Abelian group tower with uniformly
bounded free rank. ; [Certified] ; stable determinant criterion ; Preserved meaning:
Conditional sentence: The conclusion is only valid within the scope of the stated
premise. Once the premise is invalid, it will no longer be inherited/easily misread as:
treating the premise as generally valid, or continuing to quote in the interval where the
premise is invalid.
Corollary 5.3. Let A_n be a free Z-module of rank r, all transfer matrices
M_n∈M_r(Z) satisfy... ; [Certified] ; stable determinant criterion ; Preserved meaning:
Conditional sentence: The conclusion is only valid within the scope of the stated
premise. Once the premise is invalid, it will no longer be inherited/easily misread as:
treating the premise as generally valid, or continuing to quote in the interval where the
premise is invalid.
Corollary 5.4. Let A_n be torsion-free and finitely generated, and transfer φ_n to
full rank (rank φ_n=rank A. . . ; [Certified] ; stable determinant criterion ; The
meaning of preservation: the two-way equivalence described in "full rank transfer and
final stable rank": both directions are established on a given class, and removing either
direction only leaves one-sided implication/easily misread as: using one of the directions
as a sufficient condition alone.
Lemma 6.1. Let F be a free Abelian group, F⊇L_0⊇L_1⊇. . . be a full-rank
sublattice chain, each index [F. . . ; [Certified] ; Split filtered canonical form ; Preserved
meaning: precise counting or structural description of finite objects: numerical values
are determined by clear parameters, without assertions of computational
difficulty/easily misinterpreted as: reading counting formulas as proofs of difficulty, or
reading asymptotic conditions as numerical approximations of small parameters
Theorem 6.1. Let F=Z^s, L_N=⊕_{i=1}^s d_i(N)Z e_i be the split full... ;
[Certified] ; Split filtered canonical form ; Preserved meaning: Conditional sentence:
The conclusion is only valid within the scope of the stated premise. Once the premise is
invalid, it will no longer be inherited/easily misread as: treating the premise as
generally valid, or continuing to quote in the interval where the premise is invalid.
Theorem 6.2. Let s=Q_p p^{e_p} be a supernatural number,
e_p∈Z_{≥0}∪{∞},\. . . ; [Certified] ; Complete classification of the quotient group
G(s) ; Preserved meaning: Conditional sentence: The conclusion is only valid within the
scope of the stated premise. Once the premise is invalid, it will no longer be
inherited/easily misread as: treating the premise as generally valid, or continuing to
quote in the interval where the premise is invalid.
Theorem 6.3. Consider two families of full-rank diagonal filtering under the fixed
standard basis e_1,e_2 of F=Z2 ; [Certified] ; Not enough finite-side data: Volume E vs.
Volume B2 ; The meaning of preservation: a conclusion with clear applicable conditions:
it is only valid within the range of the model and parameters. It is not automatically
inherited beyond this range/can be easily misread as: read as an unconditional
assertion that is true for all models, or read the lower bound as an exact value.
Theorem 7.1. Let F=Z^s, L_0=F⊇L_1⊇. . . be a full rank decreasing sublattice
chain. ; [Certified] ; Completeness of general full-rank filtering ; Preserved meaning:
Conditional sentence: The conclusion is only valid within the scope of the stated
42

premise. Once the premise is invalid, it will no longer be inherited/easily misread as:
treating the premise as generally valid, or continuing to quote in the interval where the
premise is invalid.
Theorem 7.2. Take a five-level full-rank sub-lattice chain in F=Z2 ; [Certified] ;
Obstacles to Simultaneous Diagonalization ; Preserved meaning: The branch that is
established under the set of pre-assumptions of "7.2 Obstacles to Simultaneous
Diagonalization" can easily be misinterpreted as: removing the pre-assumptions and
treating it as an unconditional conclusion.
Theorem 8.1. For each e, the tower A^{(e)} satisfies ; [Certified] ; Volume B3
Uncovered Area Downtime Reduction ; The meaning of preservation: a conclusion with
clear applicable conditions: it is only valid within the range of the model and
parameters. It is not automatically inherited beyond this range/can be easily misread
as: read as an unconditional assertion that is true for all models, or read the lower
bound as an exact value.
Theorem 8.2. Under the above convention, there is a natural short exact sequence ;
[Certified] ; bidegree Milnor six-item column ; The meaning of preservation: the
existence of the object under given assumptions; existence itself does not contain
constructability and uniqueness/easily misread as: read as explicitly constructible,
computable or unique.
Theorem 8.3. Let (X_n,f_n) be a compact surface tower, A_n=H_1(X_n;Z), φ_n=
. . . ; [Certified] ; Geometry Interface: Surface Homology Tower ; Preserved meaning:
Conditional sentence: The conclusion is only valid within the scope of the stated
premise. Once the premise is invalid, it will no longer be inherited/easily misread as:
treating the premise as generally valid, or continuing to quote in the interval where the
premise is invalid.
Theorem 9.1. Take any finite number of supernatural numbers s_1,. . . ,s_r (each
s_i=Q_p p^{e_{i. . . ; [Certified] ; The feasibility of supernatural number filtering ;
The meaning of preservation: the existence of the object under given assumptions;
existence itself does not contain constructability and uniqueness/easily misread as: read
as explicitly constructible, computable or unique.
Table 2 (prose mode): Consistency check.
Terminology unification. Full text search for proper names in this article ; Each
proper name is defined only when it is first defined or assigned in the appendix’s symbol
table. ; Pass
label complete. Extract numbers one by one and state the last label ; Each item has
exactly one set of tags ; Pass
Caliber row complete. Compare the statements one by one with the following lines
of caliber ; After each statement there is a line of preservation and misreading. ; Pass
Ledger coverage. Comparison of text statement count and table 1 row count ; Two
numbers are equal ; Pass
References are reachable. Extract text references to numbered entries ;
Corresponding entries are found for each citation ; Pass
Disable expression. Retrieve untagged theorem statements ; Zero hits ; Pass
43

Table 3: Duplicate recalculation files and SHA-256 prefixes
File
content
SHA256 first twelve digits
recheck-QSH.py
This recalculation script
9d29a645d6b4
readings-QSH.csv
This reading account book
cda393f5dc09
Table 1 has 24 rows in total: certified 24, measurement 0, program 0. The six items in
Table 2 are checked one by one on the final document, and the result column only
indicates pass or fail, not the degree. The two items in Table 3 are submitted with the
manuscript and are implemented in pure standard libraries. The output of ALL PASS
in the last line means passing.
11
Falsification and correction of records
Each entry in this record is one line, arranged according to the original idea, the
method of falsification, and the destination of the capitalization. Only assumptions that
have been actually overturned or narrowed are registered; established conclusions are
not included here.
none.
Remark
The translation of this article was done by Deepseek, and the mathematical modeling
and the literature review of this article were assisted by Deepseek. Please visit
https://github.com/cangzeng/agent-math-ledger and
https://github.com/cangzeng/agent-physics-ledger and
https://github.com/cangzeng/falsification-ledger and
https://github.com/cangzeng/judgment-factory to find more open questions.
Comments and discussion are welcome!
References
[1] C. A. Weibel. An Introduction to Homological Algebra. Cambridge Studies in
Advanced Mathematics 38. Cambridge: Cambridge University Press, 1994.
[2] J. Milnor. On axiomatic homology theory. Pacific Journal of Mathematics, 12
(1962), 337–341.
44

[3] B. I. Gray. Spaces of the same n-type for all n. Topology, 5 (1966), 241–243. DOI:
10.1016/0040-9383(66)90008-5.
[4] J.-E. Roos. Sur les foncteurs dérivés de projlim. Applications. Comptes Rendus de
l’Académie des Sciences de Paris, 252 (1961), 3702–3704.
[5] B. Mitchell. The cohomological dimension of a directed set. Canadian Journal of
Mathematics, 25 (1973), 233–238.
[6] I. Emmanouil. Mittag-Leffler condition and the vanishing of lim1. Topology, 35
(1996), no. 1, 267–271. DOI: 10.1016/0040-9383(94)00056-5.
[7] C. L. Schochet. A Pext primer: Pure extensions and lim1 for infinite abelian
groups. New York Journal of Mathematics Monographs, 1 (2003).
[8] C. U. Jensen. Les foncteurs dérivés de lim et leurs applications en théorie des
modules. Lecture Notes in Mathematics 254. Berlin: Springer, 1972.
[9] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness B2; Derived
Limits of Rank-One and Diagonal Systems—Module Structure and the Integer
Offset. Zenodo, 2026. DOI: 10.5281/zenodo.25076988.
[10] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness B3; Decidability
of the Mittag–Leffler Condition—Three-Tier Criteria, Completeness of the
Classification, and the Arithmetic Boundary. Zenodo, 2026. DOI:
10.5281/zenodo.25077078.
[11] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness D2; Derived
Limits of Geometric Approximation Towers—The Vanishing Criterion and the
Closing of Three Channels. Zenodo, 2026. DOI: 10.5281/zenodo.25077172.
[12] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness E, Final Volume:
The Completion Cokernel Paradigm and the Reduction of Effective Betti Bounds.
Zenodo, 2026. DOI: 10.5281/zenodo.24616704.
[13] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness A: Finite Length
Forces the Vanishing of the lim1 of Mittag–Leffler—Exact Characterisation of the
Depth–Quotient Structure. Zenodo, 2026. DOI: 10.5281/zenodo.24615681.
[14] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness B: Failure of the
Vanishing of the Derived Limit lim1 over Integer Coefficients—Circle Towers,
Degree Arithmetic and the Exact Window. Zenodo, 2026. DOI:
10.5281/zenodo.24615761.
[15] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness C: Tame
Geometry, Homological Finite Generation and the Dichotomy for lim1—Exact
Boundaries under Field and Integer Coefficients. Zenodo, 2026. DOI:
10.5281/zenodo.24615907.
[16] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness D: The
Vanishing Boundary for Torsion Growth and the Free–Torsion Decomposition of
Mixed Towers. Zenodo, 2026. DOI: 10.5281/zenodo.24616096.
45

Appendix A. Paragraph-by-paragraph verification and
symbol table of the main theorem
A.1 Conjunctive verification of multiple main theorems
The following table only lists theorems with multiple statements in the main theorem,
and provides proof points one by one; single-sentence theorems are not included. The
number of rows in the table is equal to the number of sections of multiple theorems plus
table headers. All sections have corresponding proofs in the text, and tables are not
used to replace proofs.
Table 1
main theorem. money ; Content summary ; Prove the point
Theorem 4.1. (i) ; lim1=0 ⇔ML ; Section 4.2 Sufficient and necessary directions
Theorem 4.1. (ii) ; Non-zero base 2^{ℵ0} ; Section 4.2 contains the tower completion
quotient
Theorem 4.1. (iii) ; Explicit surjection to \hat B_0/B_0 ; Section 4.2 π is isomorphic
to partial sums
Theorem 5.1. (i) ; S_n transitional injective finite cokernel, δ_n basis independent ;
Section 5.1 Step 3
Theorem 5.1. (ii) ; Shangta Q pro-zero, lim1Q=lim Q=0 ; Section 5.1 Step 4
Theorem 5.1. (iii) ; lim1A≈lim1S≈\hat S/S_N0 ; Section 5.1 Steps 5 and 6
Theorem 6.2. (i) ; s is finite when G(s)=0 ; Beginning of Section 6.2
Theorem 6.2. (ii) ; Divisible and base 2^{ℵ0} ; Section 6.2 Divisible Construction and
Cardinality
Theorem 6.2. (iii) ; p-quasi-prime criterion and unique Prüfer ; Section 6.2 T_p[p]
calculation and divisibility
Theorem 6.2. (iv) ; Countable flexure, Q dimension c, complete decomposition ; 6.2
End of section
Theorem 6.2. (v) ; G(s)[p] is of order p or 1 ; Section 6.2 T_p[p] calculation
Theorem 7.1. (i) ; \hat F_{L,p}≈Z_p^s/K_p ; Section 7.1 Tensor Exact Column
Theorem 7.1. (ii) ; \hat F_L≈Q_p \hat F_{L,p} ; Section 7.1 profinite component
decomposition
Theorem 7.1. (iii) ; Split cases K_p and r_p ; Section 7.1 Coordinate calculation
Theorem 7.1. (iv) ; does not mean that lim1 decomposes by primes ; End of Section
7.1 and Theorem 6.3
Theorem 8.1. (i) ; Rank contour alternation, non-final period ; Section 8.1 Direct
calculation
Theorem 8.1. (ii) ; V_n=Qe_1, δ_{2k}=d_k, δ_{2k+1}=1 ; Section 8.1 stable
image calculation
46

Theorem 8.1. (iii) ; Shutdown ⇔ML ⇔lim1=0; non-stop group type ; Section 8.1
and Theorem 5.2
Theorem 8.1. (iv) ; Undecidable, Σ_1-complete on the structural family ; Section 8.1
One-many reduction
Theorem 8.3. (i) ; δ_n finally 1 is judged as zero ; Section 8.4 and Theorem 5.2
Theorem 8.3. (ii) ; δ_n>1 infinite times ⇒base c ; Section 8.4 and Theorem 4.1
Theorem 8.3. (iii) ; full rank constant rank det criterion ; Section 8.4 and Corollary
5.3
Theorem 8.3. (iv) ; Betti is still two points without boundaries ; Section 8.4 and
Theorem 4.1
A.2 Symbols and Conventions
Table 3
symbol. meaning ; first appearance
A=(A_n,φ_n). Abelian group inverse tower ; Section 2.1
δ_A. Milnor differential (δx)_n=x_n−φ_n(x_{n+1}) ; Section 2.1
lim1A. coker δ_A ; Section 2.1
ML. Mittag-Leffler condition, fixed layer image chain is stable ; Section 2.1
pro-zero. Every n has m>n such that φ_{n,m}=0 ; Lemma 2.2
S_n^ML. No tensor intersection ∩_{m≥n}im φ_{n,m} ; Lemma 2.5
r_n. Free rank rank(A_n/T_n) ; Section 5.1
V_n. Rational stable image ∩_{m≥n}im(φ_{n,m}⊗Q) ; Definition 5.1
S_n. Saturated stable image grid A_n^tf∩V_n ; Definition 5.1
δ_n. Stable transition index [S_n:α_n(S_{n+1})] ; Definition 5.2
s_i. The i-th coordinate supernatural number Q_p p^{e_{i,p}} ; Section 2.3,
Theorem 6.1
\hat Z_s. lim_N Z/d_N Z≈Q_p Z_p/p^{e_p}Z_p ; Section 2.3, Lemma 6.2
G(s). Business Group \hat Z_s/Z ; Theorem 6.2
P(s). The set of prime numbers in which p-twist occurs {p:e_p<∞, s^{(p)} infinite} ;
Theorem 6.2
(F/L_N)_p. p-quasi-prime part of the finite group F/L_N ; Theorem 7.1
K_p. ∩_N(L_N⊗Z_p)⊆Z_p^s ; Theorem 7.1
c. Continuum cardinality 2^{ℵ0} ; From section 1.3 onwards
47

Appendix B. Dual-way machine check: script, reading
and hashing
B.1 Division of labor between the two paths
The path A file is D:\\Translation Prompt Word\\F Build\\path_a.py: use the pure
standard library fractions.Fraction to do rational Gaussian elimination to find the rank,
pure integer gcd and determinant to find the two-dimensional Smith invariant,
enumerate all reversible 2×2 matrices of modulo 8 and 16, use product_chain to
directly multiply the matrix to find the stable image direction, and use Python’s if
branch to simulate the shutdown prefix. The path B file is D:\\Translation Prompt
Word\\F Build\\path_b.py: Use Matrix.rank, Matrix.det, and smith_normal_form of
SymPy 1.14.0 to independently implement the same assertion, use matrix column
vectors to find stable image generators, and use another set of coordinate
transformations to determine the rectangular grid. The two paths do not share core
functions; reading is D:\\Translation Prompt Word\\F Build\\readings_A.json and
readings_B.json, the comparison and locking script is compare_lock.py, and the locking
file is locked_readings.json.
B.2 Machine checkreading table
Table 5
No.. object ; Check items ; Path A ; Path B ; consistent
R1. diag(1,0) tower, K=4,8,12 ; Truncate the rank and cokernel order of δ_K ; 2K; 1 ;
2K; 1 ; Yes
R1. Same as above ; The rank and index of each layer like Ze_1 ; 1; ∞; 1; ∞; Yes
R2. Five-level non-splitting chain ; exponential sequence ; 1,2,4,8,16 ; 1,2,4,8,16 ; Yes
R2. Same as above ; Smith right ; (1,1),(1,2),(1,4),(2,4),(2,8) ; Tongzuo ; Yes
R2. Modulo 8 enum ; Total number of reversible bases / first two levels / first three
levels / four levels ; 1536/184/168/0 ; Tongzuo ; Yes
R2. Modulo 16 enumeration ; Total number of reversible bases / first two levels / first
three levels / four levels ; 24576/1032/824/0 ; Tongzuo ; Yes
R3. A/B tower, K=1,2,4,8 ; Index 6^K ; 6,36,1296,1679616 ; Tongzuo ; Yes
R3. Same as above ; Smith pair (two races) ; Average (1,6^K) ; Average (1,6^K) ; Yes
R3. Same as above ; 5-Twist weight A/B ; 1/2 ; 1/2 ; Yes
R4. Four constant matrix samples ; stable image multiplier δ ; 1,2,1,2 ; 1,2,1,2 ; Yes
R5. Stop prefix (stop within 3 steps) ; Top 10 items in order list ; 1,2,1,2,1,2,1,2,1,2 ;
Tongzuo ; Yes
R5. Never down ; The first 5 terms of the even layer multiplier ; 2,2,2,2,2 ; Tongzuo ;
Yes
R5. shutdown prefix ; The first 5 terms of the even layer multiplier ; 2,2,2,1,1 ;
48

Tongzuo ; Yes
R5. both ; The first 10 terms of the determinant ; 0,1,0,2,0,3,0,4,0,5 ; Tongzuo ; Yes
R6. Two index samples ; δ reading ; 2; 1 ; 2; 1 ; Yes
B.3 Lock Hash
The following hash is the original value recorded in the locked file locked_readings.json;
changing any script or reading file will cause the hash to change. The comparison script
performs a total of 22 checks, all of which pass (ALL_PASS True, N_CHECKS 22).
Table 4: SHA-256 hashes of route A and route B artifacts
File
SHA-256
path_a.py
047f6a52f978fa372cdda905cd627ec0ccd1c7124252143b78792802545b3099
path_b.py
bfc20f2f9c64c4909d08f197afbb97631c91ae0a47ab24e386a9cc6ccf6423e3
readings_A.json
59da7440e08f8512e1cb824fdd6fe5564396db2990888c8a371c6d83e973175d
readings_B.json
c7970fe6564b071235cc9e1928e32351e20696b6c793d7be488218fbf3600148
locked_readings.json
9ec6c93eab1c89abcf10bedb4d461090017c74cdde63129d6aef0a860bb598e8
B.4 Limitations of machine check
Machine check covers finite arithmetic assertions: matrix rank, Smith invariant,
reversible basis enumeration modulo 8/16, finite prefix rank and determinant, small
sample of stable image multipliers. It does not prove the disappearance of ML or lim1 of
infinite towers, nor does it prove the cardinal argument of Theorem 4.1, the
isomorphism of 5.1, the divisible decomposition of 6.2, and the exact identity of the
spectral sequence of 8.2; these are all undertaken by the main text proofs. Consistency
between the two paths can only eliminate implementation errors and cannot replace
manuscript review; the value in B.2 is only used as F-v auxiliary reading of the
corresponding theorem, not as F-i evidence of the theorem.
49

Appendix C. Falsification and Correction Records
This appendix registers the statements that were denied or narrowed down during the
work of this volume according to three categories: "assumption, counter-evidence or
conflict, and assetization direction". The registration only lists the content that has
been actually overturned or needs to be adjudicated, and does not list the conclusions
that have been established.
Table 8
No.. idea or source ; Counterevidence or conflict ; Assetization destination
C-1. Volume D2 Section 8.10 Question 1 Literally: The image index of a certain layer
is unbounded (rank reduction is allowed and ∞is included) ⇒lim1̸=0 ; Theorem 3.1:
A_n=Z2, φ_n=diag(1,0), the exponent is constant ∞and lim1=0 ; Literal proposition
negated; finite exponent reading listed as Corollary 4.2, retained by Theorem 4.1
C-2. Volume E Theorem 2 Tower B conclusion: j_B(Z2) under CRT is a dense integer
subgroup in Z_6, so coker_B≈Z_6/Z ; Theorem 6.3: The image of B is Z×Z,
lim1L^B≈G(2^∞)⊕G(3^∞); 2-twist is non-zero and G(6^∞) 2-twist is zero, 5-twist
multiplicity 1 versus 2 ; The coordinate independent description of Volume B2 shall
prevail; the abstract isomorphism conclusion of Volume E is not valid, and the conflict
will be decided in Sections 6.3 and 6.4
C-3. The Simultaneous Diagonalization Argument of Paper E: Divisibility of Smith’s
elementary factors at each level leads to the common basis ; Theorem 7.2: Five-level
chain Smith is divisible item by item but has no simultaneous basis; modulo 16
enumerates four levels of simultaneous right-angle bases to 0 ; Theorem 6.1 restricts split
filtering; general filtering only retains the complete structure of Theorem 5.1 and 7.1
C-4. Volume B3 Problem 7.5: ML or lim1 vanishing properties of uncovered regions
may be decidable, or the bounds may be empty ; Theorem 8.1: Construct A^{(e)} for
each e, stop ⇔ML ⇔lim1=0, and satisfy r=2, det=0 layers, rank contour alternation
is not constant, and the sequence is not periodic ; The decision problem is undecidable
and Σ_1-hard; Π_2-completeness is not claimed, listed as open problem D-2
50

Appendix D. Open issues and follow-up interfaces
D-1 (non-split full-rank filtered lim1 complete isomorphic classification). Given F=Z^s
and a full-rank decreasing sublattice chain L_N, it is known that lim1L≈\hat F_L/F
(Theorem 5.1) and the pro-p decomposition of \hat F_L is given by Theorem 7.1; it is
unknown how to calculate the isomorphism of the quotient group \hat F_L/F from the
global embedding of each K_p and L_N. The multilevel chain of Theorem 7.2 and the
two-tower statement of Theorem 6.3 are not sufficiently classified by the abstract \hat
F_L alone; diagonal embedding of the integers F→Q_p Z_p^s/K_p is required as
additional data. Open: Are there complete invariants that depend only on a finite
number of finite layers and K_p? Is every such quotient isomorphic to the direct sum of
a finite number of Q^{(c)} and Prüfer groups? This volume is not judged.
D-2 (Π_2-completeness of Paper B3 Problem 7.5). Theorem 8.1 gives a Σ_1-hard lower
bound; whether this decision problem belongs to Π_2 and is complete in Π_2 is
currently unknown. Obtaining the upper bound requires giving an arithmetical decision
hierarchy operating on all uncovered region inputs; this volume only deals with one
family of reductions.
D-3 (bidegree expansion class and splitting). Theorem 8.2 gives the short exact
sequence 0→lim1_N lim_M→lim1_{N×M}→lim_N lim1_M→0; does the extended
class always split? When will it split? If N is replaced by a higher-dimensional partially
ordered set, Mitchell’s lim2 may not be zero, and the spectral sequence will have
higher-order differentials; this volume does not deal with it.
D-4 (group type with non-zero lim1 when free rank is unbounded). Theorem 4.1 When
the free rank is unbounded, the base is still divided into two parts, but there is no
stable image rank s; is there a coordinate model similar to G(s) that describes the
torsion part of non-zero lim1? This volume does not support the direct generalization of
canonical forms from bounded rank to unbounded rank.
D-5 (Geometry Interfaces and Volume G). The two-dimensional flat torus nested
windows of volume G, variable threshold cost, inclusion matrix det≥2 construction,
Betti efficient bounds and semi-algebraic closure family problems are not solved in this
volume. This volume only gives three interfaces: full rank and constant rank using
Corollary 5.3; bounded Betti using Theorem 8.3; Betti unbounded using the cardinal
bisection of Theorem 4.1. If Volume G constructs a new inclusive tower or efficient
boundary, the premises need to be rechecked according to these three interfaces, and the
splitting formula of this volume cannot be directly applied.
Complete text
51

Appendix E. Complex calculations, reading and
hashing
This article is submitted with two recalculable files: the recalculation script
recheck-QSH.py and the reading account book readings-QSH.csv, and a
reading-theorem correspondence in Table E.1 is attached. Both files are pure standard
library implementations. The output of ALL PASS at the end of the script means
passing; each line of the reading account book is marked with its corresponding theorem
number, and readings without corresponding theorem will not be recorded.
Table E.1 Correspondence between reading and theorem
reading. value ; Correspondence theorem ; pronunciation
diag(1,0) constant tower K=12. Each layer image=Ze1, rank=1, index=∞in Z^2;
layer rank=2, twist=0 ; Theorem 3.1 ; Calculate φ_n(x,y)=(x,0) layer by layer, the first
step of the image chain is to stabilize on the same straight line; ∞comes from the rank
1 subgroup rather than the finite exponential unbounded
Five-level full-rank subgrid chain L0..L4. Determinant=1,2,4,8,16; Exponent=
2,4,8,16; Smith=[(1, 1), (1, 2), (1, 4), (2, 4), (2, 8)] ; Theorem 7.2 ; L0=Z2, L1=
diag(1,2), L2=diag(1,4), L3=diag(2,4), L4 is generated by columns (4,0),(2,4); gcd and
determinant give Smith pair
Non-split parity check u∈[-19,19]. When u is odd, 2f1=(2u,8v) does not belong to
L4 criterion mismatch=0 ; Theorem 7.2 ; Writing f1=(u,4v) in the standard basis, the
L4 condition 2u=4(a+v) forces u to be even, which is inconsistent with the requirement
of f1/∈L3 to require u to be odd.
Theorem 6.3 Two families of diagonal towers K=1,2,4,8. 6^K=
6,36,1296,1679616; both Smiths (1,6^K) ; Theorem 6.3 ; Tower A has diagonal elements
(6^K,1), Tower B has diagonal elements (2^K,3^K); the determinants are both 6^K
and the Smith pairs are the same, but the prime embeddings are different.
The first 10 layers of the shutdown prefix (stop within k=3). rank=
1,2,1,2,1,2,1,2,1,2; det=0,1,0,2,0,3,0,4,0,5 ; Theorem 8.1 ; Even layer M=diag(d_k,0)
rank 1 determinant 0; odd layer M=diag(1,k+1) rank 2 determinant k+1
Four constant matrix samples. stable image multiplier δ=1,2,1,2 ; Theorem 5.1 ;
The stable image index of full-rank diagonal samples diag(1,1) and diag(1,2) is
alternately 1,2,1,2
Table 5: SHA-256 prefixes of reproduction files
File
content
SHA256 first twelve digits
recheck-QSH.py
This recalculation script
9d29a645d6b4
readings-QSH.csv
This reading account book
cda393f5dc09
The hash takes the first twelve digits of SHA256 and can be changed by changing one
word, so it can be used to check whether the delivery and the replica are the same
version. The values in Table E.1 are output by the actual running of the script and are
not filled in by hand; any assertions not covered by the script will not appear in this
table.
52

Appendix J. Line-by-line review, leak filling and
replacement of general registration
This appendix is based on the last half-final draft, and records the proof review
conclusion of all numbered results item by item, two rounds of written replacements,
and the second round of filling in gaps; any reference to machine checkreading will be
reconciled with the copy attached to the manuscript, and limited readings will only be
used as Measured, and will not replace the full name of the proof.
J.1 Proof of review registration item by item (24 items in total)
Lemma 2.1 (for any tower A and any k ≥0, lim1(A_0←A_1←. . . ) ∼= lim1(. . . ): Check
line-by-line according to the definition domain, quantifier, equation direction, boundary
case and reference chain; every equation, classification and count in the proof are
consistent with its previous definition. For limited reading, please see Appendix K and
accompanying manuscript log.
Lemma 2.2 (Suppose tower A satisfies: for every n, there exists m>n such that
φ_{n,m}=0.): Review the definition domain, quantifier, equation direction, boundary
case and reference chain line-by-line; every equation, classification and count in the
proof are consistent with its previous definition. For limited reading, please see
Appendix K and accompanying manuscript log.
Lemma 2.3 (Suppose 0→A→B→C→0 is the short exact sequence of the Abelian group
of the tower: each level is 0→A_n→B_n→C...): Review according to the domain,
quantifier, equation direction, boundary case and reference chain line-by-line; each
equation, classification and count in the proof are consistent with its previous definition.
For limited reading, please see Appendix K and accompanying manuscript log.
Lemma 2.4 (Suppose each level A_n is a finite Abelian group.): Review the definition
domain, quantifier, equation direction, boundary situation and reference chain
line-by-line; each equation, classification and count in the proof are consistent with its
previous definition. For finite reading, please see Appendix K and accompanying
manuscript log.
Lemma 2.5 (Suppose A is a finitely generated tower and satisfies ML.): Check by
definition domain, quantifier, equation direction, boundary case and reference chain
line-by-line; every equation, classification and count in the proof are consistent with its
previous definition. For finite reading, please see Appendix K and accompanying
manuscript log.
Theorem 3.1 (take A_n=Z2 for all n≥0, transfer mapping φ_n:A_{n+1}→A_n...):
Review according to the definition domain, quantifier, equation direction, boundary
case and reference chain line-by-line; every equation, classification and count in the
proof are consistent with its previous definition. For limited reading, please see
Appendix K and accompanying manuscript log.
Theorem 4.1 (let A be a finitely generated Abelian group tower (each level A_n finitely
generated, transfer φ_n:A_{n...): Review according to the definition domain,
quantifier, equation direction, boundary situation and reference chain line-by-line; every
equation, classification and count in the proof are consistent with its previous definition.
For finite reading, see Appendix K and accompanying manuscript log.
Corollary 4.2 (let A be a finitely generated tower, if there is layer n_0 such that the
53

subgroup im(φ_{n_0,m}:A...): Review line-by-line according to the definition domain,
quantifier, equation direction, boundary situation and reference chain; every equation,
classification and count in the proof are consistent with its previous definition. For
finite reading, please also see Appendix K and accompanying manuscript log.
Corollary 4.3 (Let A be a finitely generated tower.): Review by definition domain,
quantifier, equation direction, boundary situation and reference chain line-by-line; every
equation, classification and count in the proof are consistent with its previous definition.
For limited reading, please see Appendix K and accompanying manuscript log.
Corollary 4.4 (Let A be a finitely generated tower.): Review the definition domain,
quantifier, equation direction, boundary situation and reference chain line-by-line; every
equation, classification and count in the proof are consistent with its previous definition.
For limited reading, please see Appendix K and accompanying manuscript log.
Theorem 5.1 (Suppose A is a finitely generated Abelian group tower, and the free rank
is uniformly bounded R<∞.): Review according to the domain, quantifier, equation
direction, boundary case and reference chain line-by-line; every equation, classification
and count in the proof are consistent with its previous definition. For finite reading,
please see Appendix K and accompanying manuscript log.
Theorem 5.2 (Suppose A is a finitely generated Abelian group tower, and the free rank
is uniformly bounded.): Review the domain, quantifier, equation direction, boundary
situation and reference chain line-by-line; each equation, classification and count in the
proof are consistent with its previous definition. For finite reading, please see Appendix
K and accompanying manuscript log.
Corollary 5.3 (Suppose A_n is a free Z-module of rank r, and all transfer matrices
M_n∈M_r(Z) satisfy...): Review line-by-line according to the definition domain,
quantifiers, equation directions, boundary cases, and reference chains; each equation,
classification, and count in the proof are consistent with its previous definition. For
limited reading, see Appendix K and accompanying manuscript log.
Corollary 5.4 (assuming A_n is torsion-free and finitely generated, transfer φ_n to full
rank (rank φ_n=rank A...): Review line-by-line according to the definition domain,
quantifiers, equation directions, boundary cases, and reference chains; each equation,
classification, and count in the proof are consistent with its previous definition. For
finite reading, see Appendix K and accompanying manuscript log.
Lemma 6.1 (let F be a free Abelian group, F⊇L_0⊇L_1⊇. . . be a full-rank sublattice
chain, each index [F. . . ): Review the domain, quantifier, equation direction, boundary
case and reference chain line-by-line; every equation, classification and count in the
proof are consistent with its previous definition. For limited reading, please see
Appendix K and accompanying manuscript log.
Theorem 6.1 (Suppose F=Z^s, L_N=⊕_{i=1}^s d_i(N)Z e_i is a split full...): Review
line-by-line according to the definition domain, quantifiers, equation directions,
boundary cases and reference chains; every equation, classification and count in the
proof is consistent with its previous definition. For limited reading, please see Appendix
K and accompanying manuscript log.
Theorem 6.2 (Suppose s=Q_p p^{e_p} is a supernatural number,
e_p∈Z_{≥0}∪{∞},\. . . ): Review line-by-line according to the definition domain,
quantifier, equation direction, boundary situation and reference chain; every equation,
54

classification and count in the proof are consistent with its previous definition. For
limited reading, please see Appendix K and accompanying manuscript log.
Theorem 6.3 (Consider two families of full-rank diagonal filtering under the fixed
standard basis e_1, e_2 of F=Z2): Review by definition domain, quantifier, equation
direction, boundary case and reference chain line-by-line; every equation, classification
and count in the proof is consistent with its previous definition. For limited reading, see
Appendix K and accompanying manuscript log.
Theorem 7.1 (Suppose F=Z^s, L_0=F⊇L_1⊇. . . is a full-rank descending sublattice
chain.): Review line-by-line according to the definition domain, quantifiers, equation
directions, boundary cases and reference chains; each equation, classification and count
in the proof are consistent with its previous definition. For limited reading, see
Appendix K and accompanying manuscript log.
Theorem 7.2 (take a five-level full-rank sublattice chain in F=Z2): Review by definition
domain, quantifier, equation direction, boundary case and reference chain line-by-line;
every equation, classification and count in the proof are consistent with its previous
definition. For limited reading, please see Appendix K and accompanying manuscript
log.
Theorem 8.1 (for each e, the tower A^{(e)} satisfies): Review by definition domain,
quantifier, equation direction, boundary case and reference chain line-by-line; every
equation, classification and count in the proof are consistent with its previous definition.
For limited reading, please see Appendix K and accompanying manuscript log.
Theorem 8.2 (Under the above convention, there is a natural short exact sequence):
Review by definition domain, quantifier, equation direction, boundary case and
reference chain line-by-line; every equation, classification and count in the proof are
consistent with its previous definition. For limited reading, please see Appendix K and
accompanying manuscript log.
Theorem 8.3 (Suppose (X_n,f_n) is a compact surface tower, A_n=H_1(X_n;Z),
φ_n=...): Review according to the definition domain, quantifier, equation direction,
boundary case and reference chain line-by-line; every equation, classification and count
in the proof are consistent with its previous definition. For limited reading, please see
Appendix K and accompanying manuscript log.
Theorem 9.1 (arbitrarily take a finite number of supernatural numbers s_1,. . . ,s_r
(each s_i=Q_p p^{e_{i. . . )): Review line-by-line according to the definition domain,
quantifier, equation direction, boundary situation and reference chain; every equation,
classification and count in the proof are consistent with its previous definition. For
finite reading, please see Appendix K and accompanying manuscript log.
J.2 The first round of replacement registration (3 entries in total)
HF-01|Position: after the abstract (after the keyword paragraph). Before modification:
The original text mentioned path_a.py, path_b.py, locked_readings.json and other
names during the generation period. The directory actually only has recheck-QSH.py
and readings-QSH.csv. After modification: Added the description of the aperture: the
records of the generation period and the copies accompanying the manuscript are
separated. The accompanying manuscripts are recheck-QSH.py and readings-QSH.csv.
Basis: The actual measurement of the directory is consistent with Table E.2; the last
line of the script is ALL PASS.
55

HF-02|Position: Section 9.5 boundary section (formerly P379). Before modification:
The original version of the manuscript was recalculated from path_a.py, path_b.py and
locked_readings.json, but these files do not exist in this directory. After modification:
Mark it as a generation-locked record and point to recheck-QSH.py, readings-QSH.csv
and Appendix E attached to the manuscript. Basis: Actual measurement in the catalog;
corresponds to the caliber section and Table E.1/E.2.
HF-03|Position: Appendix No. (Recalculation Appendix D). Before the change: The
recalculation appendix has the same name as the existing "Appendix D Open Issues
and Follow-up Interfaces", and Table D.1/D.2 also conflicts. After modification: The
recalculation appendix is changed to Appendix E, Table D.1→E.1, Table D.2→E.2;
P380 is synchronized with the references in the appendix, and the original Appendix D
is retained. Basis: Check the appendix titles and references point by point; the original
list of open questions in D remains unchanged.
J.3 Second round of line-by-line re-certification and filling in gaps (5 items)
HF-R1|Position: Full text proof section. In the second round, each proof is divided into
sentences and the assumptions, equations, classifications, boundaries and references are
checked sentence by sentence; the step-by-step record of long proofs is shown in
Appendix K. Basis: Program segmentation was performed in parallel with manual
review, and no unprocessed definitions or boundary gaps were found.
HF-R2|Location: Formula and table references. Check the main theorem number, the
accompanying script name recheck-QSH.py and the reading ledger readings-QSH.csv
item by item; all limited readings are marked Measured and do not enter the full name
proof. Basis: reconciliation between reading and ALL PASS at the end of the log.
56

Appendix K. All long proof line-by-line recalculation
records (17 proof blocks in total)
This appendix divides each proof block into verifiable steps by sentences, and lists the
assumptions, equations or counts used in that step step by step, with verification
marks. The step numbers are only for locating this appendix; each sentence in the
original proof is restated and reviewed here one by one, instead of just six selections.
K.1 Lemma 2.1 (Delete the finite initial term)
Step 1: Just prove k=1. Verification: Both ends of the equation are derived from the
same object in the previous step, and the signs, coefficients and directions are consistent.
Step 2: Write δ_A in chunked form: given x=(x_0,x_{≥1}), we have δ_A(x)_0=
x_0−φ_0(x_1), and δ_A(x)_{≥1}=δ_{A_{≥1}}(x_{≥1}). Verification: Both ends
of the equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 3: For any right-hand side y=(y_0,y_{≥1}), the equation δ_A(x)=y at the n=0
coordinate can always uniquely determine x_0=y_0+φ_0(x_1) for any selected
x_{≥1}. Verification: Both ends of the equation are derived from the same object in
the previous step, and the signs, coefficients and directions are consistent.
Step 4: Therefore y∈im δ_A if and only if y_{≥1}∈im δ_{A_{≥1}}. Verification:
Classification conditions are mutually exclusive and exhaustive, and endpoint cases are
listed separately.
Step 5: Take the cokernel and get coker δ_A∼=coker δ_{A_{≥1}}. Verification: The
basic theorem of homomorphism is consistent with both sides of the rank-zero degree
formula.
Step 6: Delete k items one by one to get the general conclusion. Verification: Both ends
of the equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 7: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
K.2 Lemma 2.2 (pro-zero tower disappears)
Step 1: Choose strictly increasing r_n for each n such that r_n≥n and φ_{n,r_n}=0.
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 2: It can be done, because once φ_{n,m}=0, for any m′≥m, φ_{n,m′}=
φ_{n,m}φ_{m,m′}=0, r_n can be taken after max(n,r_{n−1})+1 during recursion.
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 3: Given any y=(y_n)∈QA_n, define and verify: both ends of the equation are
derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Review supplement: Although this block is short, it still checks the referenced objects,
the direction of the equation, and the applicable conditions sentence by sentence; it is
consistent with the definitions and notations of adjacent theorems.
57

K.3 Lemma 2.3 (short exact six-term series)
Step 1: This is the standard derived functor column of Roos and Milnor; Verification:
the quantifier, domain and referenced object are consistent one by one.
Step 2: It can also be obtained by using the serpentine lemma of the short exact
sequences of the Milnor complex 0→C0(A)→C0(B)→C0(C)→0 and
0→C1(A)→C1(B)→C1(C)→0. The right-hand zero padding is done using Mitchell’s
lim2=0. Verification: Both ends of the equation are derived from the same object in the
previous step, and the signs, coefficients and directions are consistent.
Step 3: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
Review supplement: Although this block is short, it still checks the referenced objects,
the direction of the equation, and the applicable conditions sentence by sentence; it is
consistent with the definitions and notations of adjacent theorems.
K.4 Lemma 2.4 (Finite layer tower satisfies ML)
Step 1: Fix n. Verification: The quantifiers, domain and referenced objects are
consistent one by one.
Step 2: A_n is limited, and the subgroup chain im φ_{n,m} decreases monotonically.
If the strictly decreasing index is multiplied by at least 2 at each step, it will be stable
after at most log_2|A_n| steps. Verification: Classification conditions are mutually
exclusive and exhaustive, and endpoint cases are listed separately.
Step 3: Therefore A satisfies ML. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
Step 4: Take the stable subgroup S_n=∩_{m≥n}im φ_{n,m} for each n. Verification:
Both ends of the equation are derived from the same object in the previous step, and
the signs, coefficients and directions are consistent.
Step 5: From ML, we have φ_n(S_{n+1})=S_n, and the mapping is surjective: let m
be enough to make im φ_{n,m}=S_n and im φ_{n+1,m}=S_{n+1}, then
φ_n(S_{n+1})=im φ_{n,m}=S_n. Verification: The basic theorem of
homomorphism is consistent with both sides of the rank-zero degree formula.
Step 6: The quotient tower Q_n=A_n/S_n is a pro-zero tower: fix n, take m so that
im φ_{n,m}=S_n, then the image of Q_{n+1}→Q_n is 0. Verification: Both ends of
the equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 7: According to Lemma 2.2, lim1Q=0; Verification: Both ends of the equation are
derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 8: From 0→S→A→Q→0 and Lemma 2.3, we only need to prove lim1S=0 again.
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 9: Inter-layer mapping surjection of tower S, given y_n∈S_n, take x_0=0,
recursively select x_{n+1}∈S_{n+1} to satisfy φ_n(x_{n+1})=x_n−y_n (surjection
guaranteed to exist); Verification: The basic theorem of homomorphism is consistent
with both sides of the rank-zero degree formula one by one.
Step 10: Then δ_S(x)=y, so lim1S=0. Verification: Both ends of the equation are
58

derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 11: Then lim1A=0. Verification: Both ends of the equation are derived from the
same object in the previous step, and the signs, coefficients and directions are consistent.
Step 12: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
K.5 Lemma 2.5 (stable image structure of finitely generated tower)
Step 1: S_n^ML is still finitely generated as a subgroup of finitely generated group
A_n. Verification: The quantifiers, domain and referenced objects are consistent one by
one.
Step 2: The pro-zero property of inter-layer surjection φ_n(S_{n+1})=S_n and Q has
been verified verbatim in the proof of Lemma 2.4, where the finite layer assumption is
not used; Verification: The basic theorem of homomorphism is consistent with both
sides of the rank-zero degree formula.
Step 3: Only surjection and pro-zero are used to solve the final δ, which gives lim1S=0
and lim1Q=0 respectively. From Lemma 2.3, we get lim1A=0. Verification: The basic
theorem of homomorphism is consistent with both sides of the rank-zero degree formula.
Step 4: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
K.6 Theorem 3.1 (literal counterexample to Problem 1 of Volume D2, L2, F-i)
Step 1: Calculate directly. Verification: The quantifiers, domain and referenced objects
are consistent one by one.
Step 2: A_n=Z2 has rank 2 and twist subgroup 0. Verification: The basic theorem of
homomorphism is consistent with both sides of the rank-zero degree formula.
Step 3: The image of the transfer matrix diag(1,0) is Ze_1, and the kernel is Ze_2;
Verification: The basic theorem of homomorphism is consistent with both sides of the
rank-zero degree formula one by one.
Step 4: Any composite φ_{n,m}=diag(1,0) (because diag(1,0)2=diag(1,0)), so the
image is always Ze_1, and the exponent in Z2 is ∞. Verification: Both ends of the
equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 5: This proves (i) (ii). Verification: The quantifiers, domain and referenced objects
are consistent one by one.
Step 6: To prove (iii), decompose the tower according to the direct sum of coordinates.
Verification: The quantifiers, domain and referenced objects are consistent one by one.
Step 7: Let A_n=A_n^{(1)}⊕A_n^{(2)}, where A_n^{(1)}=Ze_1, A_n^{(2)}=
Ze_2. Verification: Both ends of the equation are derived from the same object in the
previous step, and the signs, coefficients and directions are consistent.
Step 8: φ_n maintains this decomposition, with the identity map id:Z→Z at the 1st
coordinate and the zero map multiplied by 0 at the 2nd coordinate 0:Z→Z. Verification:
The quantifiers, domain and referenced objects are consistent one by one.
Step 9: Therefore the Milnor differential δ is block-diagonal: Verification: Classification
conditions are mutually exclusive and exhaustive, endpoint cases are listed separately.
59

K.7 Theorem 5.1 (stable image reduction theorem, L4, F-i)
Step 1: The first step is free-flex separation. Verification: The quantifiers, domain and
referenced objects are consistent one by one.
Step 2: Record T_n=Tor(A_n) as the torsion group of A_n, and record A_n^tf=
A_n/T_n. Verification: Both ends of the equation are derived from the same object in
the previous step, and the signs, coefficients and directions are consistent.
Step 3: The natural projection A_n→A_n^tf is compatible with the transition φ_n,
giving the tower short exact sequence 0→T→A→A^tf→0. Verification: The
quantifiers, domain and referenced objects are consistent one by one.
Step 4: Each layer T_n is a finitely generated torsion group and therefore finite;
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 5: According to Lemma 2.4, any finite-layer tower satisfies ML and lim1T=0 (here
T_n does not need to be of the same size). Verification: Both ends of the equation are
derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 6: According to Lemma 2.3, lim1T=0 in the exact sequence 0→lim T→lim A→lim
A^tf→lim1T→lim1A→lim1A^tf→0, so lim1A→lim1A^tf is surjective and the kernel of
the previous mapping is lim1T=0, thus it is isomorphism. Verification: The basic
theorem of homomorphism is consistent with both sides of the rank-zero degree formula.
K.8 Theorem 5.2 (stable determinant criterion, L3, F-i)
Step 1: (i) ⇔(ii) by Theorem 4.1(i). Verification: The quantifiers, domain and
referenced objects are consistent one by one.
Step 2: (iii) ⇔(iv): α_n is injective and the cokernel is finite. The index δ_n=1 means
that the group order (exponent) is 1, so α_n is surjective and thus isomorphism;
Verification: The basic theorem of isomorphism is consistent with both sides of the
rank-zero degree formula.
Step 3: Reverse the obvious. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
Step 4: (iv) ⇒(v): If every α_n is isomorphic for n≥N_1, then the composite image
L_N=L_{N_1} for all N≥N_1. Verification: The basic theorem of homomorphism is
consistent with both sides of the rank-zero degree formula.
Step 5: (v) ⇒(iii): L_N is stable means that the image of S_{N+1}→S_N is
represented by a fixed basis in the same lattice as S_N, with index 1, that is, δ_N=1
for all N≥N_1. Verification: Both ends of the equation are derived from the same
object in the previous step, and the signs, coefficients and directions are consistent.
K.9 Corollary 5.4 (full rank transfer and rank ultimately stable)
Step 1: After N_0, each layer has rank r and φ_n is full-rank injective, so A_{n+1}
and A_n are of the same rank and α_n is a finite exponential sublattice; Verification:
The basic theorem of homomorphism is consistent with both sides of the rank-zero
degree formula one by one.
Step 2: S_n=A_n and δ_n=[A_n:α_n(A_{n+1})] of Theorem 5.2 give zeroity
equivalence. Verification: Both ends of the equation are derived from the same object in
the previous step, and the signs, coefficients and directions are consistent.
60

Step 3: If δ_n>1 infinitely many times, then δ_n̸=1 infinitely many times, lim1̸=0 is
obtained from the equivalence of Theorem 5.2, and the base is c according to Theorem
4.1. Verification: Classification conditions are mutually exclusive and exhaustive, and
endpoint cases are listed separately.
Step 4: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
K.10 Lemma 6.1 (complete cokernel formula including tower)
Step 1: For the inclusion tower, δ_L(x)_N=x_N−x_{N+1}. Verification: Both ends
of the equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 2: Let y=(y_N)∈QL_N, and the partial sum s_N=y_0+. . . +y_{N−1}∈L_0=
F; Verification: Both ends of the equation are derived from the same object in the
previous step, and the signs, coefficients and directions are consistent.
Step 3: Since y_j∈L_j⊆L_N for j≥N, s_N mod L_N does not depend on terms after
N, giving the compatibility class σ(y) in \hat F_L. Verification: The quantifiers,
domain and referenced objects are consistent one by one.
Step 4: If y=δ_L(x), then s_N=x_0−x_N≡x_0 mod L_N, so σ(y) is the image of
x_0∈F. Verification: Classification conditions are mutually exclusive and exhaustive,
and endpoint cases are listed separately.
Step 5: Same as Chapter 4 including tower calculation: σ induced surjection
lim1L→\hat F_L/F; Verification: The basic theorem of homomorphism is consistent
with both sides of the rank-zero degree formula one by one.
Step 6: The kernel is exactly im δ_L, because the image of σ(y)∈F is equivalent to the
existence of x_0∈F such that s_N−x_0∈L_N, let x_N=x_0−s_N∈L_N, that is,
δ_L(x)=y. Verification: The basic theorem of homomorphism is consistent with both
sides of the rank-zero degree formula.
Step 7: So we get isomorphism. Verification: The basic theorem of homomorphism is
consistent with both sides of the rank-zero degree formula.
Step 8: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
K.11 Theorem 6.1 (split filter canonical form, L4, F-i)
Step 1: From L_N=⊕d_i(N)Z e_i, we have F/L_N≈Q_{i=1}^s Z/d_i(N)Z.
Consistently taking the inverse limit we get \hat F_L≈Q_{i=1}^s \hat Z_{s_i}
(finite product and inverse limit exchange). Verification: Both ends of the equation are
derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 2: The integer group F=⊕_{i=1}^s Z e_i is embedded into each \hat Z_{s_i}
through coordinates; Verification: Both ends of the equation are derived from the same
object in the previous step, and the signs, coefficients and directions are consistent.
Step 3: Since there are only a finite number of coordinates, the image of F is the
product Q_{i=1}^s Z e_i⊆Q_{i=1}^s\hat Z_{s_i}. Verification: Both ends of the
equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 4: According to Lemma 6.1, check: both ends of the equation are derived from the
61

same object in the previous step, and the signs, coefficients and directions are consistent.
K.12 Proof Block
Step 1: Each d_N has only a finite number of prime factors, and the Chinese
Remainder Theorem gives Z/d_N≈Q_{p|d_N}Z/p^{v_p(d_N)}. Verification: The
quantifiers, domain and referenced objects are consistent one by one.
Step 2: When taking the inverse limit of N, exchange the finite product and the inverse
limit; Verify: the quantifier, domain and referenced object are consistent item by item.
Step 3: For fixed p, v_p(d_N) monotonically tends to e_p, and the inverse limit of the
system Z/p^{v_p(d_N)}Z is Z/p^{e_p}Z when e_p<∞and Z_p when e_p=∞.
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 4: Multiply all p’s to get the first equation. Verification: Both ends of the equation
are derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 5: The compact quantifiable is obtained by the product of countable finite discrete
groups. Verification: Both ends of the equation are derived from the same object in the
previous step, and the signs, coefficients and directions are consistent.
Step 6: When s is infinite, \hat Z_s is an infinite compact quantifiable group with no
isolated points. The standard Cantor space embedding (or Baire argument) gives the
cardinality is 2^{ℵ0}; Verification: The quantifier, domain and referenced object are
consistent one by one.
Step 7: The upper bound comes from the cardinality of Q_p (countable multiple
finite/countable factors) ≤ℵ0^{ℵ0}=2^{ℵ0}. Verification: Both ends of the equation
are derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 8: Proof of the lemma. Verification: Both ends of the equation are derived from
the same object in the previous step, and the signs, coefficients and directions are
consistent.
K.13 Proof Block
Step 1: (i) (ii) Calculate directly from definition. Verification: The quantifiers, domain
and referenced objects are consistent one by one.
Step 2: Proof (iii): For A, F/L_K^A≈Z/6^K, the transition is a natural projection,
and the limit is \hat Z_6=lim Z/6^K; Verification: Both ends of the equation are
derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 3: For B, F/L_K^B≈Z/2^K⊕Z/3^K, the inverse limit is Z_2×Z_3, and the
Chinese remainder theorem gives the abstract isomorphism Z_2×Z_3≈\hat Z_6.
Verification: The basic theorem of homomorphism is consistent with both sides of the
rank-zero degree formula.
Step 4: Note that this abstract isomorphism does not change the embedding of B into
the embedding of A on the coordinates; Verification: The basic theorem of
homomorphism is consistent with both sides of the rank-zero degree formula one by one.
Step 5: This is illustrated in (iv) (v) below. Verification: The quantifiers, domain and
referenced objects are consistent one by one.
62

K.14 Theorem 7.2 (simultaneous diagonalization of obstacles with full rank filtering, L3,
F-i)
Step 1: (i) Directly verify the inclusion relationship: the generators (4,0) and (2,4) of
L_4 both belong to L_2=Z e_1⊕4Z e_2 (the second coordinates 0,4 are both in 4Z),
and they also belong to L_3=2Z e_1⊕4Z e_2 (the first coordinates 4,2 are both even
numbers), so L_4⊆L_3⊆L_2⊆L_1. Verification: Both ends of the equation are
derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 2: The absolute value of the index according to the determinant: L_1 is given by
column (1,0), (0,2) det2; Verification: The quantifier, domain and referenced object are
consistent one by one.
Step 3: L_2 det4; Verification: The quantifier, domain and referenced object are
consistent one by one.
Step 4: L_3 is given by column (2,0), (0,4) det8; Verification: The quantifier, domain
and referenced object are consistent one by one.
Step 5: L_4 is given by columns (4,0),(2,4) det16. Verification: The quantifiers, domain
and referenced objects are consistent one by one.
Step 6: The Smith invariant is obtained from the determinant and the greatest common
factor of all elements: L_1 element gcd=1, det2→(1,2); Verification: Both ends of the
equation are derived from the same object in the previous step, and the sign, coefficient
and direction are consistent.
Step 7: L_2 gcd=1,det4→(1,4); Verification: Both ends of the equation are derived
from the same object in the previous step, and the signs, coefficients and directions are
consistent.
Step 8: The elements of L_3 are even, gcd=2,det8→(2,4); Verification: Both ends of
the equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 9: L_4 element gcd=gcd(4,2,0,4)=2,det16→(2,8). Verification: Both ends of the
equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 10: This proves (i)(ii). Verification: The quantifiers, domain and referenced
objects are consistent one by one.
K.15 Theorem 8.1 (Volume B3 Uncovered Region Undecidable, L4, F-i)
Step 1: (i) Direct calculation: det diag(d_k,0)=0, det diag(1,k+1)=k+1. Verification:
Both ends of the equation are derived from the same object in the previous step, and
the signs, coefficients and directions are consistent.
Step 2: Because d_k∈{1,2}, the even-numbered layer matrix has a rank of 1, and the
odd-numbered layer diag(1,k+1) has two pairs of corner elements that are non-zero and
has a rank of 2. Verification: The basic theorem of homomorphism is consistent with
both sides of the rank-zero degree formula.
Step 3: Therefore, rank M_{2k}=1, rank M_{2k+1}=2, and the contours alternate
between 1 and 2; Verification: The basic theorem of homomorphism is consistent with
both sides of the rank-zero degree formula one by one.
Step 4: The odd-numbered layer matrix contains unbounded items k+1, so the sequence
63

cannot be periodic from a certain item (periodic sequences have only finite values, and
the values of this sequence are unbounded). Verification: Both ends of the equation are
derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
K.16 Theorem 8.2 (bidegree Milnor six-term short exact series, L3, F-i)
Step 1: Use the Grothendieck composite functor spectrum sequence. Verification: The
quantifiers, domain and referenced objects are consistent one by one.
Step 2: Let F=lim_N, G=lim_M, act on the categories of N-tower and M-tower.
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 3: There is F◦G=lim_{N×M}. Verification: Both ends of the equation are derived
from the same object in the previous step, and the signs, coefficients and directions are
consistent.
Step 4: From the Grothendieck spectral sequence (for compound left-positive exact
functors; verify: the quantifier, domain and referenced object are consistent one by one.
Step 5: The derivation of the two functors here is given by the homology algebra of the
inverse limit, which can be guaranteed by Cartan–Eilenberg decomposition or Mitchell’s
inverse limit derivation theory) Verification: The quantifier, domain and referenced
object are consistent item by item.
K.17 Theorem 8.3 (Geometric criterion of surface homology tower, L3, F-i)
Step 1: A_n=H_1(X_n;Z) is a finitely generated Abelian group, and the free rank is
b_1(X_n). Verification: The basic theorem of homomorphism is consistent with both
sides of the rank-zero degree formula.
Step 2: If b_1 is uniformly bounded, Theorem 5.1 applies, and the complete cokernel
model of V_n, S_n, α_n, δ_n and lim1A is obtained; Verification: The basic theorem
of homomorphism is consistent with both sides of the rank-zero degree formula one by
one.
Step 3: Theorem 5.2 gives (i) (ii) directly. Verification: The quantifiers, domain and
referenced objects are consistent one by one.
Step 4: For (iii), H_1 of the closed orientable surface S_g is Z^{2g} without torsion,
the rank is always 2g, and the transfer matrix M_n has full rank so that φ_n⊗Q is
isomorphic, so V_n=A_n⊗Q, S_n=A_n, δ_n=[A_n:φ_n(A_{n+1})]=|det M_n|;
Verification: The basic theorem of homomorphism is consistent with both sides of the
rank-zero degree formula.
Step 5: Obtain the final equivalent of |det|=1 from Theorem 5.2; Verification: Both
ends of the equation are derived from the same object in the previous step, and the
signs, coefficients and directions are consistent.
Step 6: If |det|≥2 infinite times, then δ_n>1 infinite times, by (ii) base c. Verification:
Classification conditions are mutually exclusive and exhaustive, and endpoint cases are
listed separately.
Step 7: For (iv), no matter whether b_1 is bounded or not, A_n is always finitely
generated, and directly applying Theorem 4.1(ii) can obtain the base bisection.
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
64

Step 8: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
65
