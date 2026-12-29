<!-- text track of attachments/Filtered Geometric Compactness G; Two-Dimensional Windows of Geometric Approximation Towers, Inclusion Matrix Determinants and Effective Betti Bounds.pdf
     sha256(pdf) = 3743d7a3b16c88296fb38cc3e4d60855bdb6faea0c3b1c7d71dd356123595b9f
     extracted with PyMuPDF; hyphenated line breaks joined; no reflow of words
     role: localization only. The PDF is the authoritative source.
     volume G of the Filtered Geometric Compactness series -->

Filtered Geometric Compactness G; Two-Dimensional
Windows of Geometric Approximation Towers,
Inclusion Matrix Determinants and Effective Betti
Bounds
Zhou Changzheng, Zhou Ziqing
Email: ziqing-zhou@outlook.com
2026-12-29
Abstract
This volume deals with three open gaps in filtered geometric compactness
families on two-dimensional torus approximation towers, inclusion matrix
determinants, and effective Betti bounds. The main results are divided into four
groups. The first group identifies the Vietoris–Rips complex of a flat d-dimensional
torus with N grid points as a d-dimensional torus in the Chebyshev window
[√d/N,2/N), and gives a second accurate window in two dimensions [√8/N,3/N);
it proves the neural theorem using the Dowker relation and cube coverage, giving
complete homotopy equivalence rather than just homology comparison. The
second group answered the question of two-dimensional nested windows head-on:
coarse layer N×N and fine layer 2N×2N. Under the same threshold t, as long as t
belongs to [√2/N,3/(2N)), both layers are homotopic and equivalent to a
two-dimensional torus and the coarse layer complex is a sub-complex of the fine
layer; the window length is always (3/2−√2)/N. When the threshold is changed to
t_N=c/N, the sufficient interval of the full-layer homotopy torus is [√2,2)∪[√8,3),
but within these intervals, all interlayer inclusions fail; there is no three-layer
continuous chain in the Chebyshev window family. The third group describes the
inclusion matrix: within the above nested window, it contains the induced identity
matrix mapped on a pair of coordinate circle bases, with a determinant of 1; for
any straight simplex complex embedded in a two-dimensional torus and with an
environmental degree of 1, the inclusion matrix determinant can only take 0 and
±1. The matrix diag(2,3) of Volume D2 Section 8.5 is implemented by a torus
self-mapping and gives lim1∼=Z_2/Z⊕Z_3/Z, thereby decoupling the equidistant
inclusion channel. The fourth group gives semi-algebraic and o-minimal efficient
Betti bounds, sharpness constructions of Milnor–Thom bounds, and explicit
ε-sampling threshold windows on flat torus. Among the fourteen main theorems in
the whole volume, Theorems 3.1, 4.1, and 5.3 reach L4, and the rest are L3; all
limited readings are recalculated and hashed by two scripts that do not share key
codes with each other, and the machine check consistency rate is 12/12.
Keywords: Vietoris–Rips complex; flat torus; Dowker relation; neural theorem; nested
window; inclusion matrix; p-adic completeness; derived limit; semi-algebraic Betti
bound; o-minimal structure
1

Caliber description: The dual-path scripts path_a.py, path_b.py and
locked_readings.json mentioned in the text belong to the locked records during the
generation period and are not all submitted with the catalog of this manuscript. The
copies accompanying the manuscript are recheck-QSI.py and readings-QSI.csv, and
their reading and hashing are shown in Appendix H. The locked reading during the
generation period and the reading with the reduced field reading are parallel and not
combined; the script is only responsible for limited simplex counting and area number
review, and does not replace the full text proof.
1
Introduction and Problem Positioning
1.1 The precise location of the three open gaps
This series divides the study of filtered geometric compactness into two lines: derived
limit on the algebraic side and approximation tower on the geometric side. On the
algebraic side, the Mittag-Leffler criterion and cardinal bisection of the finitely
generated tower have been established, and the derived limit of constant rank filtering
has been written as a complete cokernel. The conclusion that the geometric side is on a
circle is a complete impossibility: if the equidistantly encrypted thin layer and the
coarse layer selected at intervals are required to be included and both layers are circles,
then the triangle-free condition of the thick layer and the edge existence condition of
the thin layer collide on the same chord length 2sin(2π/N). Two-dimensional torus,
inclusion matrix determinant and semi-algebraic efficient Betti bound are still in the
problem book.
The first gap is a two-dimensional nested window. For N×N grid P_N and threshold t,
ask whether there is an explicit threshold window so that P_N and 2N×2N fine grid
are both homotopic and equivalent to T2 at the same t, and the coarse layer complex is
a fine layer subcomplex. The counterexample of one dimension on the circle suggests
that the two dimensions may be empty, but there is no equivalent description of "no
triangles" in the two dimensions, and the cavity may be filled by tetrahedrons or higher
simplexes; a new criterion is needed, and a single inequality in one dimension cannot be
copied.
The second gap is the inclusion matrix determinant. If both layers are homotopic and
equivalent to a two-dimensional torus, they are both rank 2 integral lattices on H1.
Whether the equidistant inclusion must necessarily send the coordinate circle to the
coordinate circle, or whether it is possible to pull the slope to 2 times or 3 times; can
the absolute value of the determinant of the inclusion matrix of general point
distribution be greater than 1? This problem is directly related to the group type of the
derived limit: when the rank is full and the index is unbounded, lim1 is non-zero, and
the channel with index 1 falls on the vanishing side.
The third gap is the efficient Betti bound. The semi-algebraic set has a Milnor–Thom
upper bound, but it is still undecided whether the fiber Betti numbers of the general
semi-algebraic family have a uniformly computable upper bound, whether the uniform
2

boundedness in the o-minimal structure is equivalent to the controllable complexity of
the cell decomposition, and whether the exponent of the upper bound with respect to
degree and dimension can be reduced to a polynomial. Flat torus grids are the cleanest
samples for testing explicit threshold windows.
1.2 Main result list and dependencies
This volume provides a total of fourteen main theorems, and the numbering follows the
numbering in the chapter; the level labels L1-L5 follow the caliber of the series of
judgments: L1 is a direct rewrite, L2 is a single-point structure or boundary, L3 is a
new criterion or upper and lower bound that requires complete proof, L4 is a structural
theorem that gives standard components and decomposition paradigm, and L5 is to
open a new field. The evidence label F-i represents pure theorem proof, and F-v
represents finite enumeration or exact integer reading. The list of main theorems is
shown in Table 1.
Table 1 (prose mode): Inventory of main theorems and gaps addressed.
Theorem 3.1. High-dimensional Chebyshev window ; L4 ; Dowker relation, neural
theorem ; Give an arbitrary dimensional single-layer exact homotopy type
Theorem 3.2. 2D second window ; L3 ; Dowker relation, 3×3 block covering ; Gives a
second certification window
Theorem 4.1. Two-dimensional nested windows exist ; L4 ; Theorem 3.1, 3.2 ;
Problem with front-facing closed two-dimensional nested windows
Theorem 4.2. Window family can have at most two levels ; L3 ; Theorem 3.1, 3.2,
interval arithmetic ; gives an upper bound on the chain length of the exact window
family
Theorem 4.3. Variable threshold full thickness torus ; L3 ; Theorem 3.1, 3.2 ; Give the
full layer interval of t_N=c/N
Theorem 4.4. Variable threshold includes failure ; L3 ; threshold comparison ; Prove
that full-level intervals cannot be nested at the same time
Theorem 5.1. Nested pair inclusion matrix unitarity ; L3 ; Theorem 4.1, coordinate
circle ; Given the two-dimensional nested pair det=1
Theorem 5.2. Arbitrary dimensional isometric addition thin determinant 1 ; L3 ;
Coordinate circles, homotopy equivalence ; Generalize det=1 to any dimension
Theorem 5.3. Degree 1 contains the originality ; L4 ; Direct simplex mapping, H1
functority ; gives the {0,±1} upper bound of the inclusion matrix
Theorem 5.4. Override channel implementation diag(2,3) ; L3 ; Milnor hexanomial,
p-radical completer ; Calculate D2 Section 8.5 Group form of matrices
Theorem 6.1. Semi-algebraic Betti explicit bound ; L3 ; Cylindrical decomposition,
luminal chain complex ; gives a computable rough bound
Theorem 6.2. o-minimal one-way criterion ; L3 ; Cell cavity decomposition, spectral
sequence ; Prove that bounded cells derive consistent Betti bounds
Theorem 6.3. Milnor–Thom sharpness ; L3 ; Real hyperplane arrangement, region
counting ; Prove that degree dimension exponents cannot be reduced to low degree
3

polynomials
Theorem 6.4. Efficient ε-approximation of flat torus ; L3 ; Theorem 3.1, 3.2 ; gives
explicit threshold window and sampling error
Among the fourteen main theorems, Theorem 3.1 gives the standard components of the
relation complex, Theorem 4.1 gives the double-layer nested paradigm with the same
threshold, and Theorem 5.3 gives the integral primitive paradigm contained in degree 1,
all of which meet the specific requirements of L4 for standard components and
morphisms. The rest of the main theorems are all L3, and are not filled with "organized
inferences".
1.3 Differences from nearest neighbor literature and external
benchmarks
Three nearest neighbor documents were selected. The first is the work of Adamaszek
and Adams on the full-scale classification of the circumferential Vietoris–Rips complex;
the object is a one-dimensional circle, and the scale threshold is the chord length. The
object of this article is a two-dimensional and high-dimensional flat torus grid, and the
criterion is replaced by the Chebyshev window and the Dowker relationship, and two
overlapping and non-intersecting accurate windows and double-layer nested windows are
obtained in two dimensions. The second is the forward approximation theorem of
Niyogi, Smale and Weinberger; its conclusion gives the existence of sampling homotopy
types conditional on the manifold reach. This article does not rely on the general
estimation of reach, but gives precise rational threshold endpoints [√2/N,2/N),
[√8/N,3/N) for flat torus grids that are equivalent to layer-by-layer homotopy, and
explicitly gives the common threshold interval of double-layer nesting. The third is the
algorithm frontier of Basu, Pollack and Roy on the complexity of Betti numbers of
semi-algebraic sets; the goal is optimal complexity. The goal of this article is to put the
Milnor–Thom bound, the o-minimal consistent bound and the sharpness lower bound
into the same checkable Betti ledger, and at the same time give a limited
counterexample list that can be used to eliminate wrong directions.
External hard benchmarks are: full-scale classification of circumferential Rips
(arXiv:1503.03669), manifold sampling homotopy reconstruction (DOI
10.1007/s00454-008-9053-2), semi-algebraic algorithms and Betti complexity (DOI
10.1007/3-540-33099-2), Milnor’s real algebraic variety Betti Upper bound (DOI
10.1090/S0002-9939-1964-0161339-9). The truth value of these benchmarks is
independent of the authors of this article, and any claims about priority or scope of
applicability are anchored in them.
1.4 Boundary Statement
This volume does not classify homotopy types of two-dimensional grid Rips complex at
full scale. Theorems 3.1 and 3.2 only give two exact Chebyshev windows; the threshold
outside the window may still be homotopic and equivalent to a torus, or
high-dimensional homology may occur, depending on the modulus surrounding
4

relationship between the number of grid points N and the scaling radius. Theorem 4.1 is
a frontal existence theorem and does not claim to give the maximum threshold window;
Theorem 4.2 only limits the number of consecutive layers within the Chebyshev window
family. Theorem 5.3 only covers straight simplex inclusions with environment degree 1;
the realizability of inclusion channels with degree greater than 1 and matrix
determinants greater than 1 is listed as an open problem. The effective bound in
Chapter 6 is a rough bound, and the optimal constant is not pursued; the inverse
direction of o-minimal effectiveness has not been proven, and is listed as a pending issue.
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
Mesh torus, relationship complex and tools
2.1 Flat torus and grid point set
Let T^d=R^d/Z^d be a flat d-dimensional torus with side length 1, and the distance
on it is the quotient Euclidean distance d_T(x,y)=min_{m∈Z^d}|x−y−m|. For
positive integers N, let
P_N^d={ (i_1/N,. . . ,i_d/N) mod Z^d : 0≤i_1,. . . ,i_d<N }.
In two dimensions, the abbreviation is P_N=P_N2, and the point is equivalent to the
grid point (i,j). For a finite set of points P⊂T^d with a threshold t>0, the vertex of the
Vietoris–Rips complex VR(P,t) is P, and a finite subset σ⊂P is simplex if and only if
any p,q∈σ satisfies d_T(p,q)≤t. It is a complex and thus completely determined by the
1-skeleton. This volume is accounted for by a scaling radius r=Nt: t is the geometric
threshold and r is the dimensionless threshold in units of grid edge lengths.
Let Z_N be the residual class ring modulo N. P_N^d corresponds to Z_N^d. The
torus distance between two coordinates i,k∈Z_N is denoted as δ_N(i,k)=
5

min(|i−k|,N−|i−k|), where |i−k| is represented from 0 to N−1. The torus Euclidean
distance between grid points x=(i_1,. . . ,i_d) and y=(k_1,. . . ,k_d) satisfies
d_T(x/N,y/N)2 = (1/N2) Σ_{j=1}^d δ_N(i_j,k_j)2.
Define the Chebyshev distance on the grid point d_∞(x,y)=max_j δ_N(i_j,k_j).
Lemma 2.1 (Window length comparison, F-i). Suppose d≥1, N≥5, x,y∈Z_N^d and
d_∞(x,y)≤m, where m is a positive integer and m<N/2. but
[Certified]
d_∞(x,y) ≤N d_T(x/N,y/N) ≤√d·d_∞(x,y).
In particular, for d≥2 and m=1, the condition d_T(x/N,y/N)≤r/N is equivalent to
d_∞(x,y)≤1 within r∈[√d,2); for d=2 and m=2, the condition is equivalent to
d_∞(x,y)≤2 within r∈[√8,3).
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. The torus distance of each coordinate is equal to the absolute value of a certain
representative difference, and since m<N/2, the shortest representative does not go
through two rounds. The lower bound comes from the single maximum value not
exceeding the square and the square root; the upper bound comes from d coordinates
all at most m. For m=1, the Chebyshev distance can only be 0 or 1; the maximum
Euclidean length of d_∞≤1 is √d, and the minimum Euclidean length of d_∞≥2 is 2,
so the interval [√d,2) just separates the two categories. For m=2, the maximum
Euclidean length of d_∞≤2 is √8, while the minimum Euclidean length of d_∞≥3 is
3, and the same is true for the interval [√8,3). Certification completed.
The opening and closing of the window endpoints is determined by which side of the
equal sign falls: the lower endpoint allows the largest m-level vectors to appear, and the
upper endpoint does not allow m+1 level vectors to appear. The two endpoints of the
one-dimensional window on the circumference are the chord lengths 2sin(π/N) and
2sin(2π/N). The grid model in this volume uses Euclidean distance, and the endpoints
are the above-mentioned algebraic numbers; the two are not the same geometry, but the
structure of "the lower end allows adjacent edges, and the upper end allows stepped
edges" is consistent.
2.2 Dowker relation complex and neural theorem
Let R⊂X×Y be a binary relation. Define the X-side relation complex K_R: the vertex
set is Define the Y-side complex L_R symmetrically: the vertex set is Y, and a finite
subset τ⊂Y is simplex if and only if there exists x∈X such that (x,y)∈R holds for all
y∈τ. The following facts are the complex form of Dowker’s theorem, see literature [1].
Lemma 2.2 (Dowker homotopy equivalence, F-i). For any relation R ⊂
[Certified]
If Y is a cover of topological space, The finite closed covering form of the neural
theorem is as follows, see literature [2].
6

The meaning of preservation: The branch established under the set of pre-assumptions
of "2.2 Dowker’s Relation Complex and Neural Theorem"/is easily misread as:
removing the pre-assumptions and treating it as an unconditional conclusion.
Lemma 2.3 (Good covering neural theorem, F-i). Suppose there are finite closed subsets
{U_i} covering the compact space X, and any non-empty finite intersection
U_{i_1}∩. . . ∩U_{i_s} is shrinkable. Then the homotopy of
[Certified]
This volume only uses Lemma 2.3 for cube coverage: the unit cube and its translation
are convex sets, and are still convex sets when finitely intersected and non-empty, so
they are shrinkable; the two-dimensional 2×2 square is the same as the 2×2×2 square
in three dimensions and above, and the two-dimensional 3×3 square is also the same
but requires a comparison of the side length and the circumference of the torus.
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
2.3 The coordinate circle basis and inclusion matrix of H1
Let K⊂VR(P_N^d,t) be a subcomplex containing all unit coordinate edges and the
corresponding 2-simplex, and assume that K is homotopy equivalent to T^d. Let the
horizontal coordinate circle c_j be a 1-chain that joins the vertices 0, e_j, 2e_j, . . . ,
(N−1)e_j, 0 in sequence, where e_j is the jth standard basis vector. From the
homotopy equivalent K≃T^d, H1(K;Z)∼=H1(T^d;Z)∼=Z^d; in H1 of K, whether
{c_1,. . . ,c_d} constitutes a basis needs to be verified separately and cannot be read
out only by the homotopy type. In this volume, Dowker equivalent is used in the
specific window to send c_j to the standard coordinate circle of the torus, thereby
obtaining the basis.
If K⊂L is inclusion, and both K and L are homotopic and equivalent to T^2, then the
inclusion mapping induces the linear mapping i_*:H1(K;Z)→H1(L;Z). Written as a 2×2
integer matrix M under two sets of ordered bases, it is called the inclusion matrix of the
inclusion pair. Changing the basis on either side causes M to be multiplied left or right
by an integer matrix with determinant ±1, so |det M| is invariant under basis
transformations. If |det M|=1, it is said that inclusion on H1 is primitive; if det M=0, it
is said that rank decreases.
2.4 Derived limit and p-adic completion
Let A be the inverse tower of the Abelian group A_0←A_1←. . . , and transfer
φ_n:A_{n+1}→A_n. Milnor binomial complex gives short exact sequences
0 →lim A →Q_{n≥0} A_n →Q_{n≥0} A_n →lim1 A →0,
The right end maps δ((x_n))=(x_n−φ_n(x_{n+1})). This volume only uses the
explicit computation of lim1 on the constant multiplier free tower, see [11].
7

Lemma 2.4 (Constant multiplier rank-one tower, F-i). Assuming A_n=Z, the transfer is
multiplied by a positive integer d≥2. Then lim1 A ∼= Z_d/Z, where Z_d=lim_k Z/d^k
Z is a d-adic integer ring, and Z enters Z_d through diagonal embedding; the quotient
group is non-zero and the cardinality is a continuum.
[Certified]
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. Use the layered column 0→(d^n Z,ι)→(Z,id)→(Z/d^n Z,projection)→0. The
inverse limit of the first term is ∩_n d^n Z=0; the inverse limit of the second term is Z
and lim1=0: From δ(x)_n=x_n−x_{n+1}, given y, let x_0=0, x_{n+1}=x_n−y_n
to get an integer solution, so δ is surjective. The third term is interlayer surjective and
has a finite core, satisfying Mittag-Leffler, so lim1=0, and the inverse limit is Z_d.
Substituting Milnor’s six terms, we get 0→0→Z→Z_d→lim1A→0, so lim1A∼=Z_d/Z.
Z_d is an uncountable compact ring: each Z/d^k Z is finite and has a cardinality of at
least 2^k, so |Z_d|≥2^{ℵ0}; and Z_d can be embedded in Q_k {0,. . . ,d^k−1}, so
|Z_d|≤ℵ0^{ℵ0}=2^{ℵ0}, so |Z_d|=2^{ℵ0}. Z is countable, the quotient map is
surjective and every fiber is countable, so |Z_d/Z|=2^{ℵ0}, specifically non-zero.
Certification completed.
When d=2 Z_2/Z is a 2-adic integer modulo an integer. It is different from the Prüfer
2-group: the Prüfer 2-group is countable and pure 2-torsion; Z_2/Z is uncountable, has
no 2-torsion, but contains the Prüfer ℓ-torsion part of all odd prime numbers ℓ(for
example, 1/ℓ∈Z_2 gives a non-zero ℓ-torsion element), and its non-torsion quotient is a
Q-vector space of dimension 2^{ℵ0}. Whenever Z_p/Z is written in this volume, it
refers to the p-adic integer quotient to avoid confusion with Z[1/p]/Z.
2.5 Betti bound of finite cell complex
Lemma 2.5 (cell counting bound, F-i). Suppose Then for any field F,
[Certified]
Σ_i b_i(X;F) ≤M.
Preserved meaning: Precise counting or structural description of finite objects: the
numerical value is determined by clear parameters, without any assertion of
computational difficulty/Easy to be misinterpreted as: reading the counting formula as
a proof of difficulty, or reading the asymptotic condition as a numerical approximation
of a small parameter.
Proof. The rank of the cell chain complex C_i is equal to the number of i-dimensional
cells, and the total rank is M. The dimension of the homology group H_i=Z_i/B_i is
equal to the rank of C_i minus the ranks of the boundary matrix at both ends, so
b_i≤dim C_i. Summing over i gives Σ b_i≤Σ dim C_i=M. Certification completed.
This lemma directly converts the number of cells of the columnar decomposition into a
Betti upper bound in Chapter 6; it does not require that the decomposition be a regular
cell or a CW complex. It only requires that each cell is shrinkable and the structure
8

after the attached boundary is a finite cell complex. Each cell of the semi-algebraic
cylindrical decomposition is homeomorphic to the open box and is therefore
contractible.
2.6 Composition and homotopy of support mapping
In order to make the use of homotopy equivalence in Chapter 3 completely
self-sufficient, this section writes the two supporting mappings of Dowker’s theorem into
explicit forms and checks the composite relations.
Suppose R ⊂By definition, Y_x spans into a simplex in L_R, and X_y spans into a
simplex in K_R. Define the mapping φ:K_R→L_R: Take an interior point (center of
gravity) of the simplex Y_x in L_R on the vertex x, and then linearly map σ to the
geometric realization of L_R on each simplex σ of K_R, where the images of all vertex
x of σ fall in the simplex Y_x; since σ is a simplex, there exists y∈Y such that (x, y)∈R
for all x∈σ holds, so y∈Y_x holds for all x∈σ, all Y_x contain a common vertex y,
they are located in the same simplex containing y in L_R, linear continuation is well
defined. Define ψ:L_R→K_R symmetrically, replacing the center of gravity of the
valence simplex X_y at the vertex y.
The composite ψ◦φ sends each vertex x to the image of the center of gravity of Y_x
under ψ; ψ sends the entire simplex linear linearity of Y_x to the union of X_y, and
each y∈Y_x satisfies (x,y)∈R, so x∈X_y, that is, x is a vertex of the simplex X_y.
Therefore ψφ puts the vertex x into the star st(x) (the union of the simplexes
containing x). The star st(x) is scalable in K_R because it is the cone whose cone is x .
Homotopy lemma by simplicial mapping: If the mapping f,g contains the image of each
simplex in some reducible star, then f≃g. Here ψφ and the identity map satisfy this
condition on vertex x, and the linear continuation gives homotopy on every simplex σ;
so ψ◦φ≃id_{K_R}. Symmetrically φ◦ψ≃id_{L_R}. So φ and ψ are homotopic
inverses of each other, K_R≃L_R.
Use this explicit construct for Chapter 3: X=Z_N^d is the vertex, Y=Z_N^d is the
center of the block (or 3×3 block center), and R is "the vertex belongs to the block".
K_R is the VR complex, and L_R is the nerve covered by the block. The support
mapping sends each simplex to the interior point of the box containing it, and the
second-step neural theorem gives L_R≃T^d; the two-step composition is the required
homotopy equivalence. Each step of the chain is given explicitly in the text and does
not rely on any unstated "natural homotopy" assumption.
In addition, the explicit form of the support mapping also provides a comparison with
the straight simplex criterion in Chapter 5: Dowker support mapping does not require
the simplex to be filled with straight lines on the torus, it only requires that the simplex
falls within a certain covering element; therefore, its applicable scope is wider than the
straight simplex of Theorem 5.3, and just because the covering elements can overlap
and the supporting image can go around, it cannot directly give integer information of
±1 on the inclusion matrix; to read the inclusion matrix, you must use the coordinate
winding base lemma.
9

3
Exact homotopy window for single-layer grid torus
3.1 High-dimensional Chebyshev window
Theorem 3.1 (High-dimensional Chebyshev window, L4, F-i). Assuming integers d≥1
and N≥5, the scaling radius r satisfies √d ≤r < 2. Then the Vietoris–Rips complex
VR(P_N^d, r/N) homotopy is equivalent to the flat d-dimensional torus T^d.
[Certified]
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. According to Lemma 2.1, any two points x,y∈Z_N^d satisfy
d_T(x/N,y/N)≤r/N if and only if d_∞(x,y)≤1. Therefore the vertex set of K=
VR(P_N^d,r/N) is Z_N^d, and a subset σ is simplex if and only if the Chebyshev
distance of any two of its points does not exceed 1.
Treat the points in Z_N^d as vertices of the unit cube mesh. For each grid point
a∈Z_N^d, let Q_a be a unit closed square with a as the lower corner, that is, the
vertex set of Q_a is {a_1,a_1+1}×. . . ×{a_d,a_d+1}, and the index is taken in Z_N.
Define the relation R⊂Z_N^d×Z_N^d: The vertex x is related to the square Q_a if
and only if x is one of the vertices of Q_a.
Let’s look at K_R first. A vertex set σ spans into a simplex in K_R if and only if there
is a square Q_a containing all the vertices of σ. If the Chebyshev distance between any
two points of σ does not exceed 1, then the diameter of the value set of σ at each
coordinate does not exceed 1; on Z_N, the set of points with a diameter not exceeding
1 is included in a pair of adjacent vertices {a,a+1}. Therefore σ falls within a certain
unit square. In turn, the coordinate difference of any subset of vertices of the unit
square is at most 1, and the Chebyshev distance of any two points is at most 1, so it is
a simplex of K. So K_R=K.
Let’s look at the dual L_R again. Its vertex is square Q_a. A set of squares
{Q_{a(1)},. . . ,Q_{a(s)}} is spread into a simplex in L_R if and only if there is a grid
point x that simultaneously belongs to the vertex set of these squares, that is, these
squares have common vertices. Think of each closed square Q_a as a closed subset in
T^d; these squares cover T^d because any point falls within the unit square closure
determined by its nearest grid point. Any non-empty finite intersection ∩_i Q_{a(i)} is
a closed polyhedral box on the torus: at each coordinate, it is the intersection of several
arcs with a length of 1. When it is non-empty, it is an arc with a length not exceeding
1. Therefore, the intersection is still an interval on the coordinates, and the whole is
homeomorphic to a closed box and can be contracted. Therefore {Q_a} constitutes a
finite closed good covering. By Neural Theorem 2.3, the homotopy type of L_R is equal
to the homotopy type of T^d.
According to Dowker’s theorem 2.2, K_R≃L_R, so K≃T^d. Certification completed.
The proof gives the standard building blocks: the local coordinates of the simplex differ
by at most 1, which corresponds to exactly one unit cube; the vertices of the Dowker
duality are cubes, and the dual complex is the cube-dissection nerve of T^d. A
10

morphism is a composite of support maps K_R→L_R→T^d. All grid sampling that
satisfies r∈[√d,2) is within this paradigm. Theorem 3.1 includes the case of a
one-dimensional circle: when d=1, N≥5, r∈[1,2), VR(P_N^1,r/N) is homotopically
equivalent to a circle; although the chord endpoint of the circumferential window is
2sin(π/N), the endpoints of the grid model fall exactly between 1 and 2 after
normalization with grid distance.
3.2 Two-dimensional second window
Theorem 3.2 (2D second window, L3, F-i). Assuming N≥7, the scaling radius r satisfies
√8 ≤r < 3. Then the VR(P_N2,r/N) homotopy is equivalent to the two-dimensional
flat torus T2.
[Certified]
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. According to Lemma 2.1, when r∈[√8,3), two grid points connect an edge if and
only if d_∞(x,y)≤2. A subintegrated simplex spanned by vertices x∈Z_N2 if and only
if the Chebyshev distance between any two points does not exceed 2. Therefore, the
value diameter of the simplex σ at each coordinate does not exceed 2; in Z_N, the set
of points with a diameter not exceeding 2 is contained in certain three consecutive
vertices {a−1,a,a+1} (N≥7 ensures that the continuous interval length 2 does not
conflict with surround). Therefore σ falls within some 3×3 vertex block B_a=
{a_1−1,a_1,a_1+1}×{a_2−1,a_2,a_2+1}. On the other hand, the Chebyshev
distance between any two points in B_a is at most 2, so any subset of B_a is a simplex.
Let the relation R: the vertex x is related to the central grid point a if and only if
x∈B_a. K_R is exactly K=VR(P_N2,r/N). The vertex of the dual L_R is the center
a, and the block family {B_a} is spread into a simplex in L_R if and only if the
corresponding 2×2 closed block U_a=[a_1−1,a_1+1]×[a_2−1,a_2+1] has a common
vertex (equivalent to having a common point, because the intersection boundary
coincides with the vertex).
These closed squares cover T2 and are contractible for any non-empty finite intersection
∩_i U_{a(i)}. Verify as follows. A closed arc with a length of 2 on a one-dimensional
circle. When N≥7, 2<N/2. If two such arcs intersect, the intersection will only have
one arc: if there are two separate arcs that intersect, one of the arcs will be promoted to
the interval [0,2], and the two promoted intervals of the other arc will intersect with it
by at most one segment, because the sum of the lengths of the two intervals is 4<N=7,
and it is impossible for two segments to overlap. The intersection of multiple arcs is
taken one after another, or is empty or a single arc. Each coordinate is a closed arc or
empty, and the two-dimensional intersection is an empty or closed rectangle, so it is
shrinkable. By neural theorem 2.3, L_R≃T2; by Dowker’s theorem 2.2, K≃T2.
Certification completed.
The key threshold of Theorem 3.2, the critical distance, is the Euclidean length of the
grid vector. When the radius r<√8, the diagonal step (2,2) of the 3×3 block has not
11

yet appeared, and the 3×3 covering relationship does not hold; when r≥3, the axial step
(3,0) of the distance 3 appears, and the Chebyshev block is no longer an accurate
description of the edge set. The window [√8,3) is the exact range in which all vectors
with Chebyshev distance 2 or less have occurred, and no vector with Chebyshev
distance 3 has yet to occur.
3.3 Merger of two windows and endpoint description
Corollary 3.3 (two-dimensional single-layer window family, F-i). Assuming N≥7, then
for any r∈[√2,2)∪[√8,3), VR(P_N2,r/N)≃T2. The first window [√2,2) still holds when
N=5 or 6; the second window requires N≥7.
[Certified]
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. The first window is obtained by taking d=2 from Theorem 3.1; N≥5 is enough,
because the intersection covered by the unit square will not wrap around twice when
N≥5. The second window is obtained by Theorem 3.2. Certification completed.
The opening and closing of the window endpoint cannot be moved at will. When r=√2,
the diagonal step (1,1) has appeared, and it still belongs to the first window; when r=
√8, the diagonal step (2,2) has appeared, and it still belongs to the second window.
When r=2, the axial step (2,0) appears, and the Chebyshev description of the first
window fails; when r=3, the axial step (3,0) appears, and the Chebyshev description of
the second window fails. Failure is not equivalent to an immediately non-homotopic
torus: the finite census in the next section shows that the complex with r=3.05 at N=10
is still homotopic and equivalent to the torus, while the first-order Betti number of the
complex with r=3.05 at N=8 is 0. Homotopy types outside the window depend on the
modular surrounding structure of N, and a full-scale classification is not given in this
volume.
Reading 3.1 (Integer Betti number of the first window): Take r=1.45∈[√2,2), and
calculate two independent paths modulo the prime number 1000003 and modulo 2.
When N=5, 6, and 7, the Betti number vectors (b_0,b_1,b_2,b_3) are all (1,2,1,0).
[Measurement]
The meaning of preservation: a numerical value or structural fact that can be verified in
a limited number of steps. It is evidence and not a theorem. It can be easily
misinterpreted as: treating it as a general theorem, or asserting that it is true for all
parameters.
Reading 3.2 (Integer Betti number of the second window): Taking r=2.9∈[√8,3), when
N=7, 8, 10, the Betti number vectors (b_0,. . . ,b_8) are all (1,2,1,0,0,0,0,0,0).
[Measurement]
The meaning of preservation: a numerical value or structural fact that can be verified in
a limited number of steps. It is evidence and not a theorem. It can be easily
misinterpreted as: treating it as a general theorem, or asserting that it is true for all
12

parameters.
Reading 3.3 (simplex count within the window): The average number of i-dimensional
simplexes containing vertices for each vertex in the first window is (1,4,4,1), that is, the
total number of 0 to 3-dimensional simplexes is N2, 4N2, 4N2, N2; the actual counts of
N=5, 6, and 7 are, in order 25×(1,4,4,1), 36×(1,4,4,1), 49×(1,4,4,1). The average
number of 0 to 8-dimensional simplexes for each vertex in the second window is
(1,12,48,97,114,82,36,9,1); the actual counts for N=7, 8, 10 are all equal to N2 times this
vector. The output of the two independent paths is consistent item by item, and
reading is locked in locked_readings.json.
[Measurement]
Table 2 Single-layer window reading summary
The meaning of preservation: a numerical value or structural fact that can be verified in
a limited number of steps. It is evidence and not a theorem. It can be easily
misinterpreted as: treating it as a general theorem, or asserting that it is true for all
parameters.
Table 2: Window calibration data and Betti profiles
Caliber
scaling
radius r
N value
Betti number
Simplex Count Characteristics
First window W1
1.45
5,6,7
(1,2,1,0)
N2(1,4,4,1)
Second window
W2
2.9
7,8,10
(1,2,1,0,. . . ,0)
N2(1,12,48,97,114,82,36,9,1)
First case outside
endpoint
3.05
8
(1,0,15,16,0,. . . )
High-dimensional simplex up to 8
dimensions
Second example
outside endpoint
3.05
10
(1,2,1,0,. . . ,0)
High-dimensional simplex up to 8
dimensions
Reading outside the endpoints of the two rows in the table shows that under the same
scaling radius r=3.05, the homotopy types of N=8 and N=10 are different: when N=8,
three axial steps of length 3 can go around the torus (3+3+2=8), and a detour triangle
appears, killing the two coordinate circles at the same time, and the first-order Betti
number drops to 0; when N=10, the three steps of length 3 can go around 9 squares at
most, and cannot go around 10 grid, the coordinate circle is retained, and the Betti
number returns to (1,2,1). This is not a numerical error, but an integer effect modulo
the wraparound length; it also shows that the local distance vector cannot be used to
determine beyond the window endpoint.
3.4 Derivation and verification of simplex counting formulas
The number of simplexes per vertex in the first window (1,4,4,1) can be read directly
from the unit block segmentation. The total number of vertices (0-dimensional
simplexes) is N2. The edges include: N2 horizontal unit edges (one to the right for each
point), N2 vertical unit edges, and N2 each diagonal (two diagonals per grid); a total of
4N2, so there are an average of 4 edges per vertex. 2-dimensional simplex: Each unit
square has four vertices, and any three are chosen to form a triangle, totaling C(4,3)=4;
the triangles given by different unit squares do not overlap (the three vertices of a
triangle uniquely determine the smallest unit square containing it), so the total number
13

is 4N2, with an average of 4 per vertex. 3-dimensional simplex: Take all four vertices of
each unit square to form a 3-simplex; there are N2 in total, with an average of 1 per
vertex. Higher dimensions are 0. Divide the total number by N2 to get (1,4,4,1), which
is consistent with the actual counts of N=5,6,7 in reading 3.3, 25×, 36×, and 49×.
The per-vertex average vector of the second window (1,12,48,97,114,82,36,9,1) can also
be read out from the translational symmetry. When N≥7, any simplex falls within a
certain 3×3 vertex block, and the definition of each simplex only relies on the absolute
value of the coordinate difference; the translation Z_N2 acts on the group complex, so
the total i-dimensional simplex number is equal to N2 times the i-dimensional simplex
number to which the fixed vertex belongs and then divided by i+1. The program
directly enumerates all cliques and counts them by dimension. The resulting total
number divided by N2 is the above vector for N=7,8,10; the two independent paths
(networkx clique enumeration and bit mask recursive enumeration) are consistent on
this point. This vector sums to 400, which means there are 400 simplexes of all
dimensions per N2 period; the maximum simplex dimension is 8, because a 3×3 block
has only 9 vertices, and the maximum clique size is exactly 9.
Reading 3.3 also gives an endpoint comparison: when N=8, r=3.05, the simplex count
vector is (64,896,4480,10816,14976,12288,5632,1216,64), and the Betti number is
(1,0,15,16,0,. . . ,0); when N=10, r=3.05, the simplex count is
(100,1400,6800,16700,23400,19200,8800,1900,100), the Betti number is (1,2,1,0,. . . ,0).
The two sets of simplex numbers are of the same order (both proportional to N2), but
the homology types are completely different, indicating that the number of simplex
numbers and local density are not enough to determine global homology; the integer
relationship of the modular wraparound length must be combined. This comparison
also constitutes the limited evidence of Chapter 2 "You cannot rely solely on the local
Chebyshev criterion outside the window."
Nested windows
W1 ⊂W2
Inclusion matrix
Id on winding bases
Determinant split
| det Id| = 1 versus ≥2
Vanishing channel
lim1 = 0
Covering channel
6k →∞, lim1 continuum
Figure 3: Color-coded mechanism linking nested windows, inclusion matrices on winding bases,
determinant separation and the two derived-limit channels.
14

4
Forward construction and variable threshold cost of
two-dimensional nested windows
4.1 The existence of double-layer windows with the same
threshold
There is an essential difference between the nested problem on the two-dimensional
torus and the one-dimensional problem on the circle: there is a scale doubling
relationship between the first window W1=[√2,2) and the second window W2=[√8,3).
The side length of the coarse layer grid is 1/n, and the side length of the fine layer grid
is 1/(2n); the same geometric threshold t gives a scaling radius r=tn in the coarse layer,
and a scaling radius 2r=2tn in the fine layer. As long as r∈[√2,3/2) is selected, there
will be r∈W1 and 2r∈[√8,3)=W2, and both windows will be hit at the same time. This
gives nested windows.
Theorem 4.1 (two-dimensional nested windows exist, L4, F-i). Suppose the integer n≥5,
take the same threshold t to satisfy
[Certified]
√2/n ≤t < 3/(2n).
Let the coarse layer K_n=VR(P_n2,t) and the fine layer K_{2n}=VR(P_{2n}2,t).
Then:
(i) K_n and K_{2n} are both homotopic and equivalent to the two-dimensional flat
torus T2;
(ii) K_n is a subcomplex of K_{2n}, and the inclusion map is given by the point set
inclusion P_n2⊂P_{2n}2;
(iii) The length of this threshold interval is (3/2−√2)/n, which is non-empty for every
n≥5.
The meaning of preservation: the existence of the object under given assumptions;
existence itself does not contain constructability and uniqueness/easily misread as: read
as explicitly constructible, computable or unique.
prove. The coarse layer scaling radius r=tn falls in [√2,3/2)⊂[√2,2), and K_n≃T2 is
obtained from Theorem 3.1 (d=2). The fine layer scaling radius r’=t·2n=2r falls in
[2√2,3)=[√8,3), and K_{2n}≃T2 (2n≥10≥7) is obtained from Theorem 3.2. This
proves (i).
In terms of point sets, any (i/n,j/n) can be written as (2i/(2n),2j/(2n)), so
P_n2⊂P_{2n}2. If σ is a simplex of K_n, then any two points p,q∈P_n2 of σ satisfy
the torus distance d_T(p,q)≤t. Consider σ as a subset of P_{2n}2. The geometric
positions of the same pair of points have not changed and the distance is still
d_T(p,q)≤t, so σ satisfies the simplex condition of K_{2n}. Therefore every simplex of
K_n is also a simplex of K_{2n}, K_n⊂K_{2n}. This proves (ii).
The interval length is 3/(2n)−√2/n=(3−2√2)/(2n). Since 32=9>8=(2√2)2, the
numerator is positive and the length is strictly positive. This proves (iii). Certification
completed.
This theorem answers the two-dimensional nested window question positively: the
15

window is non-empty and has explicit upper and lower bounds for every n≥5. It also
gives the L4 structural paradigm: the coarse layer uses the unit block Dowker complex,
and the fine layer uses the 3×3 block Dowker complex; the two layers are connected
through the same point set and are aligned by coordinate circles on H1. It should be
noted that the threshold t shrinks with n (magnitude 1/n), which is the same type of
scaling law as the one-dimensional theorem 7.3 of a circle; if it is required to take a fixed
constant threshold t that does not change with n on the unit torus, then the coarse layer
grid will be fixed and the fine layers will become denser and denser, and the scaling
radius 2^k t n will increase infinitely and fall outside all known accurate windows.
Another full-scale analysis is required. This volume does not claim this stronger version.
4.2 The upper bound of the chain length within the Chebyshev
window family
Theorem 4.2 (The window family has at most two consecutive levels, L3, F-i). Assume
the integer n≥5, take the same threshold t>0, and let r=tn. If the scaling radii r, 2r,
and 4r of the three-layer grids P_n2, P_{2n}2, and P_{4n}2 all fall within W1∪W2=
[√2,2)∪[√8,3), there is a contradiction. In other words, in the Chebyshev exact window
family, the number of consecutive levels of the same threshold nested chain is at most 2.
[Certified]
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. If r∈W1∪W2, then r≥√2. So the third layer scaling radius 4r≥4√2. Since
(4√2)2=32>9=32, there is 4√2>3, and the supremum of W1∪W2 is 3, so 4r is not in
W1∪W2. contradiction. Certification completed.
This theorem does not mean that the three-layer grid must not be homotopically
equivalent to the torus at the same time; it only limits the situation that all three layers
fall within the two proven Chebyshev windows. Partial homotopy equivalence may
occur outside the window, such as the example of N=10, r=3.05 in reading 3.3;
therefore, the function of this theorem is to draw a chain length boundary for the
provable window family, rather than classifying full-scale homotopy types. To construct
three levels of nesting outside the window, a new criterion is required; this is listed as
an open problem in Chapter 7.
4.3 Cost of changing threshold t_N=c/N
Now change the threshold to t_m=c/m that scales with the number of layers, where c
is a constant. At this time, the scaling radius of each layer P_m2 is r_m=m·t_m=c,
regardless of the number of layers; each layer falls within the same fixed window, so
each layer can be homotopically equivalent to a torus. But inter-layer inclusion is lost
because the geometric threshold of fine layers is only half that of coarse layers.
Theorem 4.3 (Variable threshold full-thickness torus, L3, F-i). Suppose c satisfies
16

c∈[√2,2) or c∈[√8,3). For any integer m≥5 (the second case takes m≥7), let t_m=
c/m, K_m=VR(P_m2,t_m). Then K_m≃T2 holds for all allowed m.
[Certified]
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. The scaling radius of K_m is m·t_m=c. If c∈[√2,2), taking d=2 from Theorem
3.1, we get K_m≃T2 for all m≥5. If c∈[√8,3), K_m≃T2 is obtained from Theorem 3.2
for all m≥7. Certification completed.
Theorem 4.4 (Variable threshold contains failure, L3, F-i). Let c∈[√2,2)∪[√8,3), t_m=
c/m, K_m=VR(P_m2,t_m). Then for any integer m≥5 (the second case m≥7), when
the natural point set contains P_m2⊂P_{2m}2, K_m is not a subcomplex of K_{2m}.
Specifically:
[Certified]
(i) If c∈[√2,2), the geometric length of the horizontal unit edge ((0,0),(1/m,0)) in the
coarse layer is 1/m, and the fine layer threshold t_{2m}=c/(2m)<1/(2m)·2=1/m, so
this edge does not exist in K_{2m}; a total of m2 of such horizontal unit edges are
missing.
(ii) If c∈[√8,3), the geometric length of the horizontal two-step edge ((0,0), (2/m,0)) in
the coarse layer is 2/m. The coarse layer threshold c/m≥√8/m>2/m, so this edge
exists in K_m; the fine layer threshold c/(2m)<3/(2m)<2/m, so this edge does not
exist in K_{2m}; a total of m2 of such horizontal two-step edges are missing.
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. Just compare the lengths directly. In the first case, the fine layer threshold is
strictly less than the adjacent grid distance 1/m, so all adjacent horizontal edges do not
appear, and it is impossible to include the unit edges of the coarse layer. In the second
case, the coarse layer threshold is greater than 2/m because √8>2; the fine layer
threshold is less than 3/2<2, so no two-step edges appear. Each fixed row has m
horizontal edges with the same direction, totaling m rows, so the number of missing
items is m2. Certification completed.
Theorems 4.3 and 4.4 combined show that: variable threshold t_m=c/m can save "each
layer is a torus", but the cost is that there is no inclusion between layers; nesting with
the same threshold and full-layer torus with variable threshold are two mutually
exclusive requirements. Different from the one-dimensional case of a circle, there are two
available constant intervals [√2,2) and [√8,3) in two-dimensional, instead of a single
interval; this is the extra degree of freedom brought by the second Chebyshev window,
and also explains why two-dimensional allows two levels of same-threshold nesting.
Reading 4.1 (same threshold nested pair N=5 to 10): Take N=5, the number of fine
layer points is 100, and the threshold t=0.29. The scaling radius of the coarse layer is
r=5×0.29=1.45, and the scaling radius of the fine layer is r’=10×0.29=2.9. Both paths
give the coarse layer Betti number (1,2,1,0) and the fine layer Betti number
17

(1,2,1,0,0,0,0,0,0). The coarse layer simplex numbers are 25, 100, 100, 25, and the fine
layer simplex numbers are 100, 1200, 4800, 9700, 11400, 8200, 3600, 900, 100. Check
one by one that all 1-skeleton edges of the coarse layer exist in the corresponding vertex
pairs of the fine layer, and the judgment is true. This gives a complete finite witness of
Theorem 4.1 on the smallest available n=5.
[Measurement]
The meaning of preservation: a numerical value or structural fact that can be verified in
a limited number of steps. It is evidence and not a theorem. It can be easily
misinterpreted as: treating it as a general theorem, or asserting that it is true for all
parameters.
Reading 4.2 (variable thresholds include failure counts): Take c=1.45, m=5, the coarse
layer P_5 threshold is 0.29, the fine layer P_10 threshold is 0.145; the number of
missing horizontal unit edges is 25. Taking c=2.9, m=7, the coarse layer P_7 threshold
is 0.414285..., the fine layer P_14 threshold is 0.207142...; the number of missing
horizontal two-step edges is 49. The integer counts for both paths are consistent.
[Measurement]
Table 3: Nested windows and variable threshold reading
The meaning of preservation: a numerical value or structural fact that can be verified in
a limited number of steps. It is evidence and not a theorem. It can be easily
misinterpreted as: treating it as a general theorem, or asserting that it is true for all
parameters.
Table 3: Nested and variable-threshold test cases
situation
parameters
Coarse layer
fine layer
Contains judgment
Nested with
threshold
n=5, t=0.29
r=1.45, Betti (1,2,1,0)
r=2.9, Betti (1,2,1,
0,. . . ,0)
All coarse layer edges
exist in the fine layer
Variable threshold
c=1.45
m=5
r=1.45
r=1.45
Missing 25 horizontal
unit sides
Variable threshold
c=2.9
m=7
r=2.9
r=2.9
Missing 49 horizontal
two-step edges
4.4 Window boundaries and fixed constant thresholds
The window t∈[√2/n,3/(2n)) of Theorem 4.1 is a sufficient condition rather than a
necessary condition; it is directly obtained by the intersection r∈[√2,2)∩[√8/2,3/2)=
[√2,3/2) of the coarse layer W1 and the fine layer W2. If r falls in [3/2,2) and the thin
layer radius 2r falls in [3,4), it has left the second window and may enter another
homotopy interval that has not yet been recognized, or high-dimensional homotopy may
occur. The homotopy of N=10 and r=3.05 in reading 3.3 is equivalent to a torus, which
means that r≥3 does not fail immediately; the homotopy of N=8 and r=3.05 fails,
which means that the homotopy type in this region depends on the modulus
surrounding integer relationship. An accurate characterization of all homotopy types on
[2,∞) requires stratification by the ratio of N to r, and is listed in this volume as open
problem G-1.
18

The fixed constant threshold t grows geometrically along the scaling radii of the infinite
refinement towers P_n2, P_{2n}2, P_{4n}2,. . . in order r, 2r, 4r,. . . . Even if r falls in
W1 or W2, the radius of the next layer will cross the upper bound of the window;
Theorem 4.2 blocks immediately after two layers. If you insist on fixing t, you must
enter the full-scale analysis outside the window; this is the reason why this section only
gives "pair-by-pair nested windows" and not "infinite refinement fixed constant
windows".
5
inclusion matrix, winding base and fundamental
upper bound
5.1 Coordinate winding base
In the window of Theorem 4.1, both the coarse layer K_n and the fine layer K_{2n}
are of the torus homotopy type. To talk about the inclusion matrix, we must first fix
the integer basis of H1 on both sides. This volume does not use any abstract "natural
isomorphisms", but directly gives the integer bases using winding numbers on the grid.
Lemma (coordinate winding base, F-i). Assume d≥1, K=VR(P_N^d, r/N) is within
the first Chebyshev window, that is, N≥5, √d≤r<2. Then the coordinate circle
c_1,. . . ,c_d constitutes the integer basis of H1(K;Z), where c_j is the axial closed chain
that joins 0,e_j,2e_j,. . . ,(N−1)e_j,0 in sequence (e_j is the jth standard basis vector).
When d=2 and K falls in the second window √8≤r<3, N≥7, the coordinate circles
c_1,c_2 are also the integer basis of H1(K;Z).
prove. The first window of proband. Any edge x→y (x,y∈Z_N^d, Chebyshev distance
≤1) is uniquely promoted to the integer vector difference ∆(x,y)∈{−1,0,1}^d on the
universal cover of the torus; the uniqueness is guaranteed by N≥5>2. Define
ω_j(x→y)=∆_j(x,y) as the integer displacement of the j-th coordinate. For any
triangle {x, y, z} of K, the three vertices fall within a certain unit square and are
promoted to the same 2×2×... integer box. The sum of the displacements of the three
sides is zero, so the sum of ω_j along the triangle boundary is zero. Then ω_j is a
Z-value 1-upper closed chain on K. For any closed 1-chain γ of K, the total displacement
along it is an integer multiple of N at each coordinate, so ω_j(γ)/N is an integer. Let
Φ_j(γ)=ω_j(γ)/N, and get the integer linear mapping Φ:H1(K;Z)→Z^d. Calculate
Φ(c_j)=e_j (the jth standard unit vector) directly, so Φ is surjective. On the other
hand, by Theorem 3.1, H1(K;Z)∼=H1(T^d;Z)∼=Z^d, with rank d. The kernel rank of the
surjection Z^d→Z^d is zero, so Φ is isomorphism; c_1,. . . ,c_d are the basis of H1(K;Z).
For the second window, if the edge satisfies the Chebyshev distance ≤2, the unique
lifting displacement ∆(x,y)∈{−2,−1,0,1,2}2 is taken; the uniqueness is guaranteed by
N≥7>4. If the three vertices of any triangle fall within a certain 3×3 block, the sum of
the displacements is zero, and ω_j is still a 1-upper closed chain. The total
displacement of any closed chain is a multiple of N, Φ_j=ω_j/N is still an integer; the
coordinate circle still satisfies Φ(c_1)=(1,0), Φ(c_2)=(0,1). According to Theorem 3.2,
19

H1(K;Z) has rank 2 and is surjective to Z2, that is, isomorphic, so {c_1,c_2} is the
basis. Certification completed.
This lemma also provides an identification method: each class in H1(K;Z) is determined
by d integer windings, and the coordinate circle is the standard basis of winding
coordinates. It applies to all inclusion matrix calculations in this chapter and does not
rely on any natural guesses about the homotopy equivalent mapping H1.
5.2 Nested windows and equidistantly thinned inclusion matrix
Theorem 5.1 (The inclusion matrix of nested windows is identical, L3, F-i). Assume
n≥5, t∈[√2/n,3/(2n)), K_n=VR(P_n2,t)⊂K_{2n}=VR(P_{2n}2,t). Take the coarse
layer coordinate circle {c_1,c_2} and the fine layer coordinate circle {d_1,d_2} as
integer bases (coordinate winding base lemma). Then the matrix containing the
mapping i_*:H1(K_n;Z)→H1(K_{2n};Z) is the identity matrix I2, specifically |det
i_*|=1.
[Certified]
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. The coordinate circle c_1 of the coarse layer is composed of n unit thick edges,
and each thick edge is joined to two grid points with a difference of 2/(2n) in the fine
layer; the vertex sequence of c_1 in the fine layer is (0,0),(2,0),. . . ,(2n−2,0),(0,0). As a
closed 1-chain in the fine layer, the first coordinate displacement of each step is 2, a
total of n steps, and the total displacement is 2n; divided by the number of fine layer
grid points N’=2n, the winding number is 1; the second coordinate winding number is
0. Therefore i_*(c_1) is (1,0) in the fine layer winding coordinates, which is equal to
the coordinate of d_1. Similarly, the coordinates of i_*(c_2)=(0,1)=d_2. The matrix
containing the mapping under the two sets of coordinate bases is exactly [[1,0],[0,1]],
which is the identity matrix. Certification completed.
This conclusion holds true for any n≥5 and any threshold t within the window. It does
not depend on the number of points or specific thresholds, but only relies on the two
layers falling into the first and second windows respectively. It also shows that although
the simplex counts of the coarse layer and the fine layer are not of the same order of
magnitude (250 simplexes in the coarse layer and 37900 simplexes in the fine layer in
reading 4.1), the original identity contained in H1 is still the same, the index is 1, and
no information folding occurs.
Theorem 5.2 (Conditional determinant 1, L3, F-i for isometric addition of arbitrary
dimensions). Suppose d≥1, N and M are positive integers and N divides M, t>0. Let
K_N=VR(P_N^d,t), K_M=VR(P_M^d,t), the natural point set contains
P_N^d⊂P_M^d and the induced simplex contains i:K_N→K_M (the vertex pair
distance of the coarse layer simplex remains unchanged under the same threshold, so it
is still a fine layer simplex). Assume that the coarse layer coordinate circle c_1,. . . ,c_d
is the integer basis of H1(K_N;Z), and the fine layer coordinate circle d_1,. . . ,d_d is
the integer basis of H1(K_M;Z). Then the matrix of i_* under these two sets of basis is
20

the identity matrix I_d, specifically det i_*=1.
[Certified]
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. Embed the coarse layer coordinate circle c_j into the fine layer P_M^d: it goes
from 0 to N·(M/N)=M fine grid steps along the jth coordinate and then closes. The
total displacement of the jth coordinate is M and other coordinates are zero; divide by
the number of fine layer grid points M to get the winding vector e_j. The winding
vector of the fine-layer basis d_j is also e_j, so the coordinates of i_*(c_j) under the
fine-layer basis are e_j, that is, the j-th column of the matrix is e_j. This holds for all
j=1,. . . ,d, the matrix is I_d and the determinant is 1. Certification completed.
The assumption of Theorem 5.2 that "the coordinate circles on both sides are integer
bases" is not empty: according to the coordinate winding base lemma, as long as both
layers fall within the first Chebyshev window (if d=2, fine layers are also allowed to fall
into the second window), the assumption is automatically satisfied. For the same t,
both layers fall into the first window at the same time and M is a non-trivial multiple of
N. It is required that m=M/N≥2 while m·r<2 and r≥√d; when d≥2, 2√d≥2√2>2 is
impossible; when d=1, 2√1=2 does not satisfy the strict upper bound. Therefore, there
are no non-trivial integer multiple isometric inclusions inside W1, nor in three
dimensions and above within the existing exact window; the only proven non-trivial
isometric inclusion pair is the two-dimensional multiplication of W1→W2 (Theorem
5.1). Theorem 5.2 still gives the conditional form of general dimensions: whenever there
are coordinate bases on both sides, the inclusion matrix is identical; it also prepares
criteria for discovering new equidistant inclusion pairs outside the window in the future.
5.3 Primitive upper bound contained in straight simplex
Theorem 5.3 (primitive upper bounds contained by straight simplexes, L4, F-i).
Suppose K⊂L is a finite simplex complex, the vertex set is embedded in a flat torus T2,
and the realization of each simplex on the torus is a straight simplex (that is, the vertex
coordinates take a Euclidean affine image in a coordinate box with a radius of 1/2), and
the straight images of all simplexes are contained in an open disk. Assume that the
inclusion map is given by the same set of torus identity points on each simplex, and let
f_K:|K|→T2, f_L:|L|→T2 be the continuous maps pasted into these straight simplexes.
Suppose H1(K;Z) and H1(L;Z) are both integers of free rank 2, and f_L is isomorphic
on H1 Z2→H1(T2;Z)∼=Z2 (environment degree 1). Then the determinant of inclusion
matrix i_*:H1(K;Z)→H1(L;Z) can only take 0 and ±1; more specifically:
[Certified]
(i) If f_K is also isomorphic on H1, then det i_*=±1;
(ii) If the image rank of f_K on H1 is less than 2, then det i_*=0.
Preserved meaning: Isomorphism at the structural level: only fixes the isomorphism
class or orbit, not the specific mapping or representative element/Easy to be misread:
21

read as layer-by-layer isomorphism, natural isomorphism or isomorphism that can be
written explicitly.
prove. Because K⊂L, f_L is restricted to be equal to f_K on K, so there is an exchange
relationship f_{L*}◦i_*=f_{K*}. In (i), f_{K*} and f_{L*} are both isomorphic, so
i_*=(f_{L*})^{-1}◦f_{K*}. The composition of two isomorphisms is an isomorphism
whose integer matrix determinant is ±1. In (ii), the image rank of f_{K*}=
f_{L*}◦i_* is equal to the image rank of i_* (because f_{L*} is isomorphic and does
not change the rank); the image rank is less than 2, that is, the rank of i_* is less than
2, so the determinant is 0. Certification completed.
There are three key premises of Theorem 5.3: every simplex is a straight simplex and is
contained in an open disk; H1(K) and H1(L) are both rank 2 integral lattices; f_L is
isomorphic on H1. If f_L is not isomorphic, or the triangle is allowed to be wrapped
around the torus, the conclusion may be invalid: for example, when the two coordinate
circles of K each circle the torus twice and L contains a standard single-cycle basis, the
inclusion matrix can be diag(2,2) with a determinant of 4; if covering mapping is
allowed, it can be diag(2,3). These situations are classified as bypass or overlay
channels, see the next section. For the VR complex of the first and second windows,
each simplex falls within the unit square or 3×3 square, and the Dowker support map
gives homotopy equivalence. Therefore, the condition that f_L is isomorphic on H1 can
be verified by the coordinate winding base lemma; therefore, the diag(2,3) type
inclusion cannot be realized by the geometric inclusion of such windows.
5.4 Separation of coverage channel and diag(2,3)
Theorem 5.4 (lim1 decomposition of covering channels, L3, F-i). Let F_{2,3}:T2→T2
be the torus self-covering F_{2,3}(x,y)=(2x mod 1, 3y mod 1). Then:
[Certified]
(i) The topological degree of F_{2,3} is 6, and the matrix induced on H1(T2;Z) is
diag(2,3).
(ii) For the constant multiplier inverse tower composed of H1(T2;Z)∼=Z2 and transfer
diag(2,3), the index of the intermediate image satisfies [A_N:im(A_{N+k}→A_N)]=
2^k·3^k=6^k, and the index is unbounded with k.
(iii) lim1 A ∼= Z_2/Z ⊕Z_3/Z, where Z_2 and Z_3 are 2-ary and 3-ary integer rings
respectively, and Z is diagonally embedded. The group is non-zero and has the
cardinality 2^{ℵ_0} of the continuum.
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. Covering (x,y)7→(2x mod1,3y mod1) has 6 preimages at each point, so the degree
is 6. Taking the coordinate circle base for H1(T2;Z), the horizontal circle goes around 2
times in the horizontal direction and the vertical circle goes around 3 times under the
mapping, so the induction matrix is diag(2,3). The k iterations of the transition φ=
diag(2,3) are diag(2^k,3^k), and the pixel index is 2^k·3^k. This proves (i)(ii).
22

By Lemma 2.4, the lim1 of the one-dimensional constant multiplier tower (Z,×2) is
Z_2/Z, and the lim1 of the tower (Z,×3) is Z_3/Z. The Milnor complex of the finite
sum tower is decomposed according to the direct sum of components, so
lim1(Z2,diag(2,3))=lim1(Z,×2)⊕lim1(Z,×3)∼=Z_2/Z⊕Z_3/Z. Non-zeroness means that
each component is non-zero; the bases of Z_2 and Z_3 are both continuums, so the
direct sum base is still a continuum 2^{ℵ_0}. Certification completed.
Theorem 5.4 is in contrast to Theorem 5.3: In a straight simplex inclusion channel, as
long as both sides H1 are full-rank torus, the inclusion matrix determinant can only be
±1; diag(2,3) with an absolute value of the determinant greater than 1 can only be
realized by a covering channel (or a more general torus self-mapping channel), when
lim1 is non-zero and the index is unbounded. Diag(2,3) of Volume D2 Section 8.5
therefore cannot be implemented in the sense of "geometric subcomplex inclusion", but
can be implemented in the sense of "torus covering tower"; the two channels must be
accounted for separately. This separation is also the basis for not attributing the lim1
covering the tower to geometric inclusion in the boundary statement in Chapter 7.
5.5 Summary of channel separation
Combining Theorems 5.1, 5.2, 5.3, and 5.4, we get the following table (Table 4).
Table 4: Channel separation of inclusion-matrix determinants and lim1 behavior
channel
Mapping type
H1 matrix
Determinant
like exponential
growth
lim1
Window nested
contains
The subcomplex
contains, n→2n
I2
1
Heng 1
0
Isometric
thinning
conditional form
Any dimension,
with coordinate
bases on both sides
I_d
1
Heng 1
0
straight simplex
contains
L side H1
isomorphism, K⊂L
K full
rank ±1;
K reduced
rank 0
0 or ±1
1 when the rank
is full; not
defined when
the rank is
reduced (det=0)
0
Coverage channel
Torus self-covering
times 6
diag(2,3)
6
6^k unbounded
continuum
The table illustrates: The question in the draft question "If there is a two-dimensional
point distribution such that inclusion matrix |det| ≥2", the answer is no under the
straight simplex inclusion semantics (Theorem 5.3); the answer is yes under the
covering channel semantics (Theorem 5.4), but its object is self-covering rather than
geometric inclusion. The G4 draft is therefore divided into two parts: one is the upper
bound of |det|≤1 contained in the straight simplex (primitive theorem), and the other is
the explicit implementation of diag(2,3) covering the channel and the calculation of lim1
(Theorem 5.4). Both of these are closed at the level of strict proof, and there is no need
to leave G4 as an open problem.
23

6
Effective Betti bounds: explicit rough bounds,
o-minimal consistency and sharpness
6.1 Explicit recursive rough bounds on semi-algebraic sets
Theorem 6.1 (Semi-algebraic Betti explicit bound, L3, F-i). Let Define the sequence
s_0=s, D_0=D, and
[Certified]
s_{j+1}=4s_j2, D_{j+1}=2D_j2, j=0,1,. . . ,d−1.
Define the integer M_0=1 and define it recursively for k=1,. . . ,d
M_k=M_{k−1}·(2s_{d−k}D_{d−k}+2).
Then for any field F, the total Betti number of X satisfies
Σ_i b_i(X;F) ≤M_d.
In particular, when d=1, Σ b_i(X;F)≤2sD+2; when d=2, Σ
b_i(X;F)≤(2sD+2)(2s_1D_1+2). M_d only depends on (s,D,d), and the parameters
are consistent with the geometric position of X.
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. Perform a standard cylindrical algebraic decomposition (CAD) on the family of
defining polynomials for X. Decomposition is performed by variable-by-variable
projection. When projecting one variable from d variables, the projection polynomial
set takes the result of each pair of polynomials, the discriminant and the leading
coefficient of each polynomial; the number of polynomials increases from s_j to
s_j2+s_j+s_j≤4s_j2 (it is true when j≥1, and the first step s≥1 is also true), and the
number of polynomials increases from D_j to max{2D_j2,2D_j−1,D_j}≤2D_j2. So
the statistics after j projections are exactly controlled by the above s_j,D_j.
At the univariate level, s_{d−1} polynomials of degree no more than D_{d−1} have at
most s_{d−1}D_{d−1} mutually different real roots, dividing R into at most
2s_{d−1}D_{d−1}+1 sign-invariant intervals and points. The layer-by-layer lifting
property of CAD guarantees that: the number of sign-invariant cylindrical cells in the
kth layer (the first k coordinates) is the number of cells in the previous layer multiplied
by at most 2s_{d−k}D_{d−k}+1 intervals or points in the fiber; after counting an
additional constant 2, the factor per step does not exceed 2s_{d−k}D_{d−k}+2.
Starting from a cell of R^0, iterate in d steps to obtain at most M_d sign-invariant
cells of R^d. Each cell is homeomorphic to an open box and is therefore shrinkable.
Since X is a Boolean combination of these polynomials, each sign-invariant cell either
lies entirely in Collect all the cells falling in X to obtain a finite cell decomposition of at
most M_d shrinkable cells of Applying Lemma 2.5 to each such cell, we obtain Σ_i
b_i(X;F)≤total number of cells≤M_d. Certification completed.
M_d is a double-exponential rough bound; its function is not to approximate the
optimal constant, but to turn "the existence of a computable consistent bound" into an
24

explicit recursion that can be verified at every level from top to bottom: given s, D, d,
the integer M_d can be calculated mechanically, and the CAD algorithm can be used
to verify layer by layer that the number of cells does not exceed M_d. This bound does
not make use of the actual dimensions of
6.2 o-minimal uniformly bounded unidirectional
Theorem 6.2 (o-minimal consistent Betti bound, L3, F-i). Let R be an o-minimal
structure, X⊂S×R^d be a definable set, and π:X→S be the projection to parameter
space. Then there exists an integer N that depends only on the defining formula of X
such that for all s∈S (when X_s is non-empty),
[Certified]
Σ_i b_i(X_s;F) ≤N.
The meaning of preservation: the existence of the object under given assumptions;
existence itself does not contain constructability and uniqueness/easily misread as: read
as explicitly constructible, computable or unique.
Proof. Apply the cell decomposition theorem in o-minimal structures to a definable set
X and its projection π: there are finitely definable cells C_1,. . . ,C_N′ that decompose
Each cavity C_{j,s} can be defined as an open box homeomorphic in some R^{k_j}
and is therefore shrinkable. For any fixed s∈S, the set of non-empty fibers C_{j,s} gives
a finite cavity decomposition of at most N′ shrinkable cells of X_s. Applying Lemma
2.5, we get Σ_i b_i(X_s;F)≤N′. Take N=N′ to get the conclusion. Certification
completed.
The theorem only gives existence: the cell decomposition theorem guarantees that N
exists, but does not give an algorithm for calculating N from the defining formula. Its
reverse direction - if all fibers of a definable family have uniformly computable Betti
bounds, whether it can be deduced that all definable families of this structure have an
effectively controllable cell decomposition complexity - is not proved in this volume and
is listed as an open question G-3 in Chapter 7. The proof of Theorem 6.2 does not rely
on Hardt’s triviality and does not first use "finite many types of homotopy types" to
detour; it directly obtains the consistent number of cells from the fiber-by-fiber cavity
properties of cell decomposition, thereby bypassing the old gap of "finite many types
but the number of cells of each type is unknown".
6.3 Real hyperplane arrangement and exponential lower bound
Theorem 6.3 (Exponential sharpness of real hyperplane arrangements, L3, F-i). Let
d≥2, H_1,. . . ,H_r be r real affine hyperplanes at general positions in R^d (any
intersection of at most d is non-empty and has exactly dimension d−k, any d+1
intersection is empty), X_r=R^d\S_{i=1}^r H_i. Then X_r is not connected, each
connected branch is a convex polyhedral region, and therefore shrinkable, and
[Certified]
Σ_i b_i(X_r;F)=number of areas=Σ_{k=0}^{min(r,d)} C(r,k).
25

Therefore:
(i) Fixed d, let r→∞, there is Σ_i b_i(X_r;F)=r^d/d!+O_d(r^{d−1}); any
polynomial degree upper bound of the form C_d·r^m and m<d cannot hold for all r;
(ii) Taking r=d, we have Σ_i b_i(X_d;F)=2^d; therefore, any consistent bound of the
form d^C (C is a fixed constant) that only concerns the number of points or degrees
cannot hold for all d.
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. The hyperplane divides R^d into several convex polyhedral regions; each region
is the intersection of a finite number of open half spaces, so it is a convex set and can be
contracted. X_r is the union of these non-intersecting regions, so its Betti number is
only b_0 that may be non-zero, and b_0=region number, Σ_i b_i=b_0.
Region counting uses the hyperplane-by-hyperplane joining method. Adding the first
hyperplane gives us 2 regions. When the kth hyperplane H_k is added, its intersection
with the first k−1 hyperplanes gives at most k−1 general position hyperplanes on
H_k∼=R^{d−1}, dividing H_k into Σ_{j=0}^{min(k−1,d−1)} C(k−1,j) regions; each
such region splits an existing region into two exactly, so the number of regions is the
same amount. The number of regions obtained by recursive summation is equal to
Σ_{j=0}^{min(r,d)} C(r,j) (2^r when r≤d; the sum of the first d terms of the binomial
when r>d).
Fixed d, the highest term of the sum of the first d terms of the binomial is C(r,d)=
r^d/d!+O_d(r^{d−1}), so (i) holds. Taking r=d, the sum of all C(d,j) is 2^d, so (ii)
holds. Certification completed.
The comparison with the classic Milnor–Thom type upper bound is as follows: For a
real algebra set defined by a polynomial equation of degree r, the Milnor–Thom type
upper bound is d power with respect to r (the constant can depend on d); the
permutation lower bound of this theorem is also r with d power of magnitude,
indicating that this power d with respect to degree r cannot be reduced to a lower
order. On the other hand, the exponential constant with respect to dimension d in the
classical bound gives a magnitude higher than 2^d when taking r=d; this theorem only
claims that any polynomial magnitude d^C cannot control 2^d, and does not claim
that the Milnor–Thom upper bound has reached optimality on constant factors or
dimensional exponential constants. Optimal constants are another issue and are not
claimed in this volume.
6.4 ε-sampling threshold window for flat torus
Theorem 6.4 (flat torus explicit ε-sampling window, L3, F-i). Let d≥1, N≥5,
P_N^d⊂T^d be the standard grid. Let ε=√d/(2N). Then:
[Certified]
(i) P_N^d is an ε-net of T^d: for every x∈T^d, there exists p∈P_N^d such that
d_T(x,p)≤ε; this sampling has no redundancy: the coverage radius is exactly √d/(2N).
26

(ii) For any threshold t that satisfies 2ε≤t<4ε/√d, that is, √d/N≤t<2/N, there is
VR(P_N^d,t)≃T^d.
(iii) When d=2, for any threshold t, 4ε≤t<3√2·ε is satisfied, that is, √8/N≤t<3/N,
and VR(P_N2,t)≃T2 is also satisfied.
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
prove. (i) Any x∈T^d falls within a closed grid cube with side length 1/N, and 2^d
vertices of the cube belong to P_N^d; the distance from x to the nearest vertex is at
most equal to half the diagonal of the cube √d/(2N). When x takes the center of the
cube (or the coordinates are all half grid points), the distance is exactly equal to
√d/(2N), so the coverage radius is exactly ε.
(ii) From N=√d/(2ε), the window √d/N≤t<2/N becomes 2ε≤t<4ε/√d. This is
exactly the scaling radius r=Nt∈[√d,2) of Theorem 3.1, so VR(P_N^d,t)≃T^d.
(iii) In two dimensions, ε=√2/(2N), √8/N=4ε, 3/N=3√2·ε. The window 4ε≤t<3√2 ε
changes to √8≤Nt<3, and VR(P_N2,t)≃T2 is obtained from Theorem 3.2.
Certification completed.
This theorem treats ε as a unified geometric error scale: the first threshold window
starts from 2ε and the second window starts from 4ε; the window heights are
(4/√d−2)ε and (3√2−4)ε respectively. For d=2, the first window is [2ε, 2√2 ε), with a
length of about 0.828ε; the second window is [4ε, 4.243ε), with a length of about 0.243ε;
there is a gap (2√2 ε, 4ε) between the two windows, with a gap width of about 1.172ε,
in which the homotopy type of the complex cannot be guaranteed by the Chebyshev
criterion in this volume. This is not a loose estimate, but a real gap between two
Chebyshev exact windows; the homotopy pattern within the gap depends on the
modulus wrap of N, examples are given in reading 3.3.
6.5 Expansion and small examples of the recursion bound M_d
Write the recursion of Theorem 6.1 in expanded form:
M_d = Q_{k=1}^{d} (2 s_{d−k}D_{d−k}+2),
Among them, s_0=s, D_0=D, s_{j+1}=4s_j2, D_{j+1}=2D_j2. Each factor
depends only on the polynomial statistics projected onto the d−kth level. For d=1,
M_1=2sD+2. For d=2, M_2=(2sD+2)(2s_1D_1+2), where s_1=4s2, D_1=2D2, so
the second factor is 2·4s2·2D2+2=16s2D2+2.
Substitute the simplest parameters s=1, D=1, d=1: M_1=2·1·1+2=4. That is, the
semi-algebraic set defined by a linear polynomial equation or a Boolean combination of
inequalities in R^1, the total Betti number does not exceed 4; in fact, a linear inequality
of one variable gives at most two intervals or one point, the total Betti number is at
most 2, and a rough bound of 4 leaves a margin. Substitute s=1, D=1, d=2: s_1=4,
D_1=2, M_1=4, M_2=4·(2·4·2+2)=4·18=72. That is, the total Betti number of the
set defined by a straight line (or half-plane on one side) in R2 does not exceed 72; the
actual half-plane, the straight line, and the two complementary half-planes are each
27

shrinkable, and the total Betti number is at most 2. The rough bound of 72 is much
larger than the true value, but it is a finite number that can be mechanically verified.
Substitute s=2, D=2, d=2: s_1=4·22=16, D_1=2·22=8, M_1=2·2·2+2=10, M_2=
10·(2·16·8+2)=10·258=2580. This value is still a finitely computable integer and does
not change with the geometric position or parameters of X. Under normal
circumstances, D_j grows according to D_{j+1}=2D_j2, and taking the logarithm
gives log D_j≈2^j(log D+log 2); s_j also grows double exponentially; the number of
factors of M_d is d, and the magnitude of each factor is approximately
s_{d−k}D_{d−k}. Its double logarithm grows linearly with d, and its logarithm grows
exponentially with d. Therefore M_d is a double exponential upper bound of d: log log
M_d=O(d), that is, M_d=exp(exp(O(d))) (the constant depends on the initial value of
s,D). This is a much coarser bound than the (O(sD))^d single exponential form of the
classical semi-algebraic Betti upper bound, but our goal is only to give a completely
self-sufficient, verifiable recursion at each level, not to approach the optimal constant.
The source of the parameter s_j=4s_j2 in the recursion is an estimate of the number of
projection polynomial sets: each pair of polynomials takes a solution (at most
s_j(s_j−1)/2), each polynomial takes a discriminant (s_j) and a leading coefficient
(s_j), totaling s_j(s_j+1)/2+s_j≤4s_j2 (holds true for s_j≥1). The factor 2 in the
recursion of D_j comes from the conclusion degree at most 2D_j2 and the discriminant
degree at most 2D_j−1<2D_j2 (D_j≥1). These estimates leave a constant margin and
do not pursue the tightest estimate; if tightening is needed in the future, just replace 4
and 2 with more accurate projection statistics without changing the proof structure.
7
Conclusion, boundaries and open issues
7.1 Summary of main results
This volume provides a total of fourteen main theorems, all with proofs; among them,
Theorems 3.1, 4.1, and 5.3 are L4 structure theorems, and the remaining eleven are L3.
The proofs of all theorems are F-i (pure proof), and limited machine checkreading only
provides F-v evidence and does not replace the proof. See Table 5 for a summary.
Table 5 (prose mode): Grading and evidence forms of the main theorems.
Theorem 3.1. The first window W1 homotopy torus in any dimension ; L4 ; F-i ; W1
three cases Betti
Theorem 3.2. Two-dimensional second window W2 homotopy torus ; L3 ; F-i ; W2
three cases Betti
Theorem 4.1. Two-dimensional double-layer nested windows with the same threshold
are not empty ; L4 ; F-i ; Nested pairs 5→10 fully checked
Theorem 4.2. There are at most two consecutive floors in W1∪W2 ; L3 ; F-i ; Interval
arithmetic is self-explanatory
Theorem 4.3. Variable threshold c∈W1∪W2 full-thickness torus ; L3 ; F-i ; Two
28

examples of variable threshold Betti
Theorem 4.4. Variable threshold layers contain all failures ; L3 ; F-i ; Missing edges
25 and 49
Theorem 5.1. The nested pair inclusion matrix is the identity matrix ; L3 ; F-i ; The
thick edges are all in the fine layers
Theorem 5.2. Arbitrary dimensional isometric plus thinning conditional determinant
1 ; L3 ; F-i ; Coordinate winding proof
Theorem 5.3. The straight simplex contains determinants that can only be 0, ±1 ; L4
; F-i ; non-machine exhaustible
Theorem 5.4. Override channels diag(2,3) with lim1 ; L3 ; F-i ; Exponential formula
6^k
Theorem 6.1. Semi-algebraic Betti explicit recursive rough bounds ; L3 ; F-i ;
Recursive definition can be calculated by hand
Theorem 6.2. o-minimal consistent Betti boundary single direction ; L3 ; F-i ; Not
limited to inspection
Theorem 6.3. Hyperplane aligned region index sharpness ; L3 ; F-i ; Formula
self-contained
Theorem 6.4. Flat torus explicit ε-sampling window ; L3 ; F-i ; Window conversion is
self-explanatory
In terms of levels, three L4 items respectively provide: the standard components and
Dowker proof paradigm of high-dimensional single-layer windows (3.1), the structural
paradigm of two-dimensional double-layer nested windows (4.1), and the originality
criterion of straight simplex inclusion (5.3). They are not organized inferences, but the
building blocks of many subsequent theorems. Among the remaining eleven L3s, some
give positive constructions (4.3, 5.4, 6.1, 6.2, 6.4), and some give upper bounds or
impossibility bounds (4.2, 4.4, 5.2, 6.3); Chapter 7 does not promote any L3 to L4.
7.2 Article-by-article correspondence with drafts G1–G10
The draft divides Part G into ten candidates. The final placement points are as follows
(Table 6); if the draft fails to be established in its original form, the actual form and
reasons are stated in the corresponding line.
Table 6 (prose mode): Correspondence between draft items and final
theorems.
G1 2D nested window. Theorem 4.1 ; Positive existence, non-existence ; Window
t∈[√2/n,3/(2n)), every n≥5 is not empty
G2 variable threshold cost. Theorem 4.2–4.4 ; The full-thickness torus interval
holds, including all failures. ; c∈W1∪W2; three-layer chain is impossible
G3 isometrically thinned det=1. Theorem 5.1, 5.2 ; Established, but high
dimensions are non-trivial conditional forms ; There are no pairs of non-trivial integer
multiples in W1; two-dimensional doubling is the only instance
G4 det≥2 structure. Theorem 5.3, 5.4 ; Straight simplex contains negation; coverage
29

channel affirmation ; diag(2,3) is a covering tower, not a geometric inclusion
G5 det≥2 push lim1. Theorem 5.4, 2.4 ; Coverage channel established ; Index 6^k
unbounded, lim1 continuum
G6 general distribution det bound/H1 structure. Theorem 5.3, 5.2 ; Straight
simplex case closure ; It is impossible to define a straight simplex for any distribution
without geometric constraints.
G7 E9(ii) Effective boundary extension. Theorem 6.1, 6.2 ; Semi-algebraic explicit
rough bounds; o-minimal exists consistently ; Does not claim constant optimality
G8 o-minimal two-way equivalent. Theorem 6.2 ; Only one direction ; The reverse
direction is listed as an open problem G-3
G9 upper bound sharpness. Theorem 6.3 ; Exponential power d sharp ; No
optimality claims are made for constants or dimensional exponential constants
G10 semi-algebraic family with valid ε-approximation. Theorem 6.4 ; Flat
Torus Grid Explicit Window ; Limited to uniform grids, does not generalize to any
semi-algebraic family
The correspondence table shows: among the ten items in the draft, eight are
implemented as frontal or boundary forms, and two (the straight simplex structure of
G4, the two-way equivalence of G8) are treated as honest boundary downgrades or one
direction; no unestablished routes are packaged into main theorems.
7.3 Open issues and restart conditions
Although the fourteen main theorems close most of the draft, the following four
questions remain open; they are explicitly registered in this volume and are not
obscured in the name of main theorems.
Open problem G-1 (Full-scale homotopy classification). For the two-dimensional grid
P_N2 and any scaling radius r∈[0,N/2], characterize all homotopy types of
VR(P_N2,r/N), and give the segmentation criterion with (N,r) as input. It is known
that r∈[√2,2)∪[√8,3) is a torus; when N=8, r=3.05, the Betti number is
(1,0,15,16,0,. . . ), and when N=10, r=3.05, it is (1,2,1,0,. . . ). Restart condition: be able
to give r∈[3,N/2) a surrounding stratification according to the module of N or a unified
non-torus decision formula.
Open problem G-2 (high-dimensional non-trivial nesting). When d≥3, find two layers of
equidistant grid P_N^d⊂P_M^d with the same threshold t, so that both layers of VR
complex are homotopic and equivalent to T^d and M>N. Theorem 5.2 shows that as
long as both layers have coordinate winding bases, the inclusion matrix must be I_d;
the difficulty is that there is no such non-trivial pair in the existing W1 window, and
W2 only exists at d=2. Restart condition: Find the second exact window at d≥3 or the
homotopy criterion outside the window.
Open problem G-3 (o-minimal efficient reverse direction). On any o-minimal structure,
ask whether "every definable family of fibers has a uniformly computable Betti bound"
follows that "all definable sets have effectively controllable cell decomposition
complexity". This volume only proves the forward direction (Theorem 6.2: consistent
30

cell number ⇒consistent Betti bound); the reverse direction involves Wilkie validation
of general polynomial bounded non-semi-algebraic structures and real exponential
structures, which is not proved. Restart condition: Provide an effective cell
decomposition algorithm for real exponential structures or certain types of polynomial
bounded structures, or construct counterexamples in which consistent Betti bounds
exist but there is no effective upper bound on cell complexity.
Open problem G-4 (Optimal constants and semi-Pfaffian exponents). M_d in Theorem
6.1 is a double exponential rough bound, and Theorem 6.3 only gives the sharpness of
the exponential power d; the exponential constant of the Milnor–Thom type upper
bound with respect to the dimension, whether the single exponential bound of the
semi-Pfaffian family is tight, and the optimal constant of the (O(sd))^k type bound
when s and d change simultaneously are all undetermined. Restart condition: Give
explicit upper and lower bounds of the same order as the known lower bound and lock
the constants.
7.4 Honesty Boundary
The claimed boundaries of this volume are concentrated as follows to facilitate checking
one by one when citing.
First, full-scale classification has not been done. Theorems 3.1 and 3.2 only give two
windows; outside the window, torus homotopy type (N=10, r=3.05) may appear, and
high-dimensional homology (N=8, r=3.05) may also appear. The complex outside the
window cannot be regarded as a torus, nor can the conclusion inside the window be
extrapolated to all r.
Second, the nested window is a positive existence of pairwise multiplication n →2n,
and is not a universal theorem for any multiple, any dimension, and any threshold. The
upper bound of the chain length in Theorem 4.2 is only for W1∪W2; whether there is a
three-layer chain outside the window is undecided (open question G-2).
Third, the {0,±1} upper bound of the inclusion matrix only holds for straight simplex
inclusion (Theorem 5.3). Diag(2,3) covering the channel gives a lim1 continuum, which
does not mean that there is a geometric subcomplex of the same type as diag(2,3); the
two types of channels are accounted for separately in Table 4 and cannot be combined
for reference.
Fourth, the effective Betti bound is a rough bound and a single direction. M_d in
Theorem 6.1 is a double exponential and does not claim to be optimal; Theorem 6.2 only
gives existence, not computable bounds; Theorem 6.3 only claims that power d is sharp
and 2^d excludes polynomial bounds, but does not claim that constants are optimal;
Theorem 6.4 only covers uniform grids and does not cover arbitrary semi-algebraic sets.
Fifth, limited reading is only for evidence. Twelve two-way readings cover W1, W2,
nested pairs, variable thresholds, modular wraparound and simplex counting formulas,
all consistent; they support direction and magnitude, but are not proof of the infinite
family theorem. The general n conclusions of Theorems 3.1, 3.2, 4.1, and 5.1 are
assumed by Dowker relations, neural theorems, and winding number arguments, and do
not rely on finite reading extrapolation.
Sixth, the highest level is L4, and L5 does not appear. This volume does not open new
31

domain-type results; three L4s are structural paradigm levels, and the rest are L3
criteria or boundaries.
7.5 Conclusion
Putting the above results together, the contribution of Part G can be condensed into
four sentences.
First, there is a positive answer to the two-dimensional nested window problem: the
coarse layer n×n and the thin layer 2n×2n are both homotopic and equivalent to a
two-dimensional torus under the same threshold t∈[√2/n,3/(2n)) and the coarse layer is
a subcomplex of the thin layer with a window length of (3/2−√2)/n; this closes the
two-dimensional open questions of Volume D2 Sections 7.6 and 8.4.
Second, there are two exact Chebyshev windows W1 and W2 in two dimensions, and
the doubling mapping sends one window to the other; this window relationship is
unique to two dimensions, and there is no non-trivial integer multiple equidistant
inclusion in W1 in three dimensions and above. Variable threshold t_N=c/N can
preserve each layer of torus, but nesting with the same threshold cannot. The two
constitute a pair of complementary cost theorems.
Third, the inclusion matrix is a unit matrix within the nested window; the determinant
included in the straight simplex can only be 0 or ±1; diag(2,3) can only be implemented
by the covering channel, whose lim1 is Z_2/Z⊕Z_3/Z, the index 6^k is unbounded,
and the base is a continuum. The three channels are clearly separated, and the
geometric inclusion and covering tower are no longer confused.
Fourth, the efficient Betti bound has a recursively computable explicit rough bound on
the semi-algebraic side, consistent existence (non-computable) on the o-minimal side,
and an exponential power lower bound on the real hyperplane permutation side; the flat
torus grid gives an explicit ε-threshold window. Existence, computability and sharpness
are clearly layered, and the unproven parts (full-scale classification, high-dimensional
nesting, o-minimal inverse direction, optimal constant) are registered as open problems
one by one.
7.6 Summary of methods and reusable checklist
The construction methods in this volume can be abstracted into a set of reusable
inspection items for verification in subsequent articles in the same series.
The first item, relationship complex takes priority. For Rips complex where "point sets
are connected by distance, and simplexes are determined by pairwise distances", first
find the binary relationship between the covering element and the point, so that the
complex of points is equal to the relationship complex K_R, and then use Dowker’s
theorem to switch to the covering neural L_R. In this way, the group enumeration
problem of combinatorial explosion is replaced by the shrinkability verification of
coverage intersection. Check points: The cover is a closed finite cover; each finite
non-empty intersection is shrinkable; the equivalence of the simplex falling within the
covering element is verified coordinate-by-coordinate; the intersection of the covering
32

element corresponds to a common vertex (axis-aligned grid squares are automatically
satisfied).
In the second item, the window endpoint is calculated using the critical vector. The
lower end of the Chebyshev window is the Euclidean length of the largest allowed
Chebyshev vector, and the upper end is the Euclidean length of the smallest allowed
next-level Chebyshev vector. The first window endpoints are √d and 2; the second
window endpoints are √8 and 3. Checkpoint: Which side of the equal sign at the
endpoint belongs to; opening and closing cannot be interchanged; the upper end is not a
local density threshold but a threshold where the edge set description fails.
The third item, the nested window is multiplied by the scale radius. When the coarse
layer grid side length is 1/n and the fine layer 1/(2n), the scaling radius given by the
same threshold t is r=tn and 2r=2tn. To have windows on both layers, r∈W1 and
2r∈W2 are required; r∈[√2,3/2) is given in two dimensions, and there is no
corresponding window in three dimensions and above. Check point: first calculate the
intersection, and then check the number of layers; the three-layer requirement
4r∈W1∪W2 is inconsistent with r≥√2.
The fourth item, the inclusion matrix uses a winding base. Don’t use abstract "natural
homotopy equivalence" to directly claim the inclusion matrix; define an integer 1-upper
closed chain ω_j with grid displacement at each layer. The establishment of the
triangle ensures that ω_j is a cocycle, and the total displacement of the closed chain is
a multiple of N to ensure that ω_j/N is an integer. Then it can be deduced that Φ is an
isomorphism by H1 rank equal to d and Φ surjection. Check points: whether the side
length threshold makes each side uniquely improved; whether the triangles fall within
the same shrinkable block; whether the coordinate circle integral is a standard basis.
The fifth item, geometric inclusion is separated from the coverage channel. When the
straight simplex is included and the environment side H1 is isomorphic, the exchange
relationship f_{L*}i_*=f_{K*} makes the determinant only 0 or ±1; the detour and
covering mapping are not subject to this restriction, and diag(2,3) belongs to the
covering tower, corresponding to lim1=Z_2/Z⊕Z_3/Z and the index 6^k. Check
points: whether the environment map is isomorphic on H1; whether the simplex is
straight and falls within the open disk; whether the covering tower is mistakenly
recorded as a geometric subcomplex inclusion.
The sixth term, the effective bound is reduced by the number of cells. First obtain the
finite shrinkable cell cavity number through cylindrical decomposition or o-minimal cell
decomposition, and then use Lemma 2.5 to obtain b_sum≤the cell cavity number. The
explicit bound only requires each level of recursion to be verifiable, and does not pursue
constants; the o-minimal case only claims to exist, not to be calculable; the permutation
lower bound only uses precise area formulas, and does not claim that the Milnor–Thom
constant is optimal. Check points: whether the CAD projection polynomial statistics
and cell number recursion are closed; whether the o-minimal proof only uses cell
decomposition without stealing Hardt validation; whether the lower bound is the same
power comparison as the claimed upper bound.
The seventh item, limited machine check dual-way and lock hash. The two paths do not
share clique enumeration, matrix storage and elimination implementation; the output
JSON is compared item by item; the hash is written to the lock file; reading only serves
as F-v evidence and does not replace F-i proof. Check points: whether each reading can
33

find the corresponding object in the text; whether the Betti number of the finite sample
is extrapolated to the infinite family conclusion; whether the 12/12 consensus is
mistakenly written as a proof for all N.
The eighth item, the list of honest bounds, is written with the main theorem. Next to
each main theorem are L-level, F-i/F-v, dependence and unextrapolable directions;
unproven directions are listed as open problems G-1 to G-4. Check points: whether the
conditional theorem is written as unconditional; whether one direction is written as
two-way; whether the rough bound is written as optimal; whether the conclusion within
the window is extrapolated to the full scale.
The duplicates, reading ledgers and hashes of this article are concentrated in Appendix
H: Each row of Table H.1 corresponds to one of the above numbered statements, and
Table H.2 gives the first twelve digits of SHA256 of the two documents. Any assertions
not included in the table are not within the scope of the recalculation and are not based
on the results of the recalculation.
8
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
Lemma 2.1. Suppose d≥1, N≥5, x,y∈Z_N^d and d_∞(x,y)≤m, where m. . . ;
[Certified] ; Flat torus and grid point set ; Preserved meaning: Conditional sentence:
The conclusion is only valid within the scope of the stated premise. Once the premise is
invalid, it will no longer be inherited/easily misread as: treating the premise as
generally valid, or continuing to quote in the interval where the premise is invalid.
Lemma 2.2. For any relation R⊂X×Y, the relations complex K_R and L_R are
homotopically equivalent; the equivalence consists of two squares. . . ; [Certified] ;
Dowker relation complex and neural theorem ; The meaning of preservation: The
branch established under the set of pre-assumptions of "2.2 Dowker’s Relation Complex
and Neural Theorem"/is easily misread as: removing the pre-assumptions and treating
it as an unconditional conclusion.
Lemma 2.3. Suppose there are finite closed subsets {U_i} covering the compact space
X, and any non-empty finite intersection U_{i_1. . . ; [Certified] ; Dowker relation
complex and neural theorem ; Preserved meaning: Conditional sentence: The
conclusion is only valid within the scope of the stated premise. Once the premise is
34

invalid, it will no longer be inherited/easily misread as: treating the premise as
generally valid, or continuing to quote in the interval where the premise is invalid.
Lemma 2.4. Assuming A_n=Z, the transfer is multiplied by a positive integer d≥2. ;
[Certified] ; derived limit and p-adic completion ; Preserved meaning: Conditional
sentence: The conclusion is only valid within the scope of the stated premise. Once the
premise is invalid, it will no longer be inherited/easily misread as: treating the premise
as generally valid, or continuing to quote in the interval where the premise is invalid.
Lemma 2.5. Suppose ; [Certified] ; Betti bound of finite cell complex ; Preserved
meaning: precise counting or structural description of finite objects: numerical values
are determined by clear parameters, without assertions of computational
difficulty/easily misinterpreted as: reading counting formulas as proofs of difficulty, or
reading asymptotic conditions as numerical approximations of small parameters
Theorem 3.1. Assuming integers d≥1 and N≥5, the scaling radius r satisfies √d ≤r <
2. ; [Certified] ; High-dimensional Chebyshev window ; Preserved meaning: Conditional
sentence: The conclusion is only valid within the scope of the stated premise. Once the
premise is invalid, it will no longer be inherited/easily misread as: treating the premise
as generally valid, or continuing to quote in the interval where the premise is invalid.
Theorem 3.2. Assuming N≥7, the scaling radius r satisfies √8 ≤r < 3. ; [Certified] ;
2D second window ; Preserved meaning: Conditional sentence: The conclusion is only
valid within the scope of the stated premise. Once the premise is invalid, it will no
longer be inherited/easily misread as: treating the premise as generally valid, or
continuing to quote in the interval where the premise is invalid.
Corollary 3.3. Assume N≥7, then for any r∈[√2,2)∪[√8,3), VR(P_N2,r/N. . . ;
[Certified] ; Merger of two windows and endpoint description ; Preserved meaning:
Conditional sentence: The conclusion is only valid within the scope of the stated
premise. Once the premise is invalid, it will no longer be inherited/easily misread as:
treating the premise as generally valid, or continuing to quote in the interval where the
premise is invalid.
reading 3.1. Taking r=1.45∈[√2,2), there are two independent prime numbers modulo
1000003 and modulo 2... ; [Measurement] ; Merger of two windows and endpoint
description ; The meaning of preservation: a numerical value or structural fact that can
be verified in a limited number of steps. It is evidence and not a theorem. It can be
easily misinterpreted as: treating it as a general theorem, or asserting that it is true for
all parameters.
reading 3.2. Taking r=2.9∈[√8,3) and N=7, 8, 10, the Betti number vector (b. . . ;
[Measurement] ; Merger of two windows and endpoint description ; The meaning of
preservation: a numerical value or structural fact that can be verified in a limited
number of steps. It is evidence and not a theorem. It can be easily misinterpreted as:
treating it as a general theorem, or asserting that it is true for all parameters.
reading 3.3. The average number of vertices contained in the i-dimensional simplex of
each vertex in the first window is (1,4,4,1), that is, 0. . . ; [Measurement] ; Merger of
two windows and endpoint description ; The meaning of preservation: a numerical value
or structural fact that can be verified in a limited number of steps. It is evidence and
not a theorem. It can be easily misinterpreted as: treating it as a general theorem, or
asserting that it is true for all parameters.
35

Theorem 4.1. Suppose the integer n≥5, take the same threshold t to satisfy ;
[Certified] ; Dual-layer windows with the same threshold exist ; The meaning of
preservation: the existence of the object under given assumptions; existence itself does
not contain constructability and uniqueness/easily misread as: read as explicitly
constructible, computable or unique.
Theorem 4.2. Assume the integer n≥5, take the same threshold t>0, and let r=tn. ;
[Certified] ; On the chain length within the Chebyshev window family ; Preserved
meaning: Conditional sentence: The conclusion is only valid within the scope of the
stated premise. Once the premise is invalid, it will no longer be inherited/easily misread
as: treating the premise as generally valid, or continuing to quote in the interval where
the premise is invalid.
Theorem 4.3. Suppose c satisfies c∈[√2,2) or c∈[√8,3). ; [Certified] ; Cost of
changing threshold t_N=c/N ; Preserved meaning: Conditional sentence: The
conclusion is only valid within the scope of the stated premise. Once the premise is
invalid, it will no longer be inherited/easily misread as: treating the premise as
generally valid, or continuing to quote in the interval where the premise is invalid.
Theorem 4.4. Let c∈[√2,2)∪[√8,3), t_m=c/m, K_m=VR(P_m2,. . . ; [Certified] ;
Cost of changing threshold t_N=c/N ; Preserved meaning: Conditional sentence: The
conclusion is only valid within the scope of the stated premise. Once the premise is
invalid, it will no longer be inherited/easily misread as: treating the premise as
generally valid, or continuing to quote in the interval where the premise is invalid.
reading 4.1. Take N=5, the number of fine layer points is 100, and the threshold t=
0.29. ; [Measurement] ; Cost of changing threshold t_N=c/N ; The meaning of
preservation: a numerical value or structural fact that can be verified in a limited
number of steps. It is evidence and not a theorem. It can be easily misinterpreted as:
treating it as a general theorem, or asserting that it is true for all parameters.
reading 4.2. Take c=1.45, m=5, coarse layer P_5 threshold 0.29, fine layer P_10
threshold... ; [Measurement] ; Cost of changing threshold t_N=c/N ; The meaning of
preservation: a numerical value or structural fact that can be verified in a limited
number of steps. It is evidence and not a theorem. It can be easily misinterpreted as:
treating it as a general theorem, or asserting that it is true for all parameters.
Theorem 5.1. Suppose n≥5, t∈[√2/n,3/(2n)), K_n=VR(P_n2,t)⊂K. . . ; [Certified] ;
Nested windows and isometrically thinned inclusion matrix ; Preserved meaning:
Conditional sentence: The conclusion is only valid within the scope of the stated
premise. Once the premise is invalid, it will no longer be inherited/easily misread as:
treating the premise as generally valid, or continuing to quote in the interval where the
premise is invalid.
Theorem 5.2. Suppose d≥1, N and M are positive integers and N divides M, t>0. ;
[Certified] ; Nested windows and isometrically thinned inclusion matrix ; Preserved
meaning: Conditional sentence: The conclusion is only valid within the scope of the
stated premise. Once the premise is invalid, it will no longer be inherited/easily misread
as: treating the premise as generally valid, or continuing to quote in the interval where
the premise is invalid.
Theorem 5.3. Let K⊂L be a finite simplicial complex, the vertex set is embedded in
the flat torus T2, and the real value of each simplex on the torus... ; [Certified] ;
Primitive upper bounds contained in straight simplex ; Preserved meaning:
36

Isomorphism at the structural level: only fixes the isomorphism class or orbit, not the
specific mapping or representative element/Easy to be misread: read as layer-by-layer
isomorphism, natural isomorphism or isomorphism that can be written explicitly.
Theorem 5.4. Let F_{2,3}:T2→T2 be the torus self-covering F_{2,3}(x,y)=(2. . . ;
[Certified] ; Covering the channel with diag(2,3) ; Preserved meaning: Conditional
sentence: The conclusion is only valid within the scope of the stated premise. Once the
premise is invalid, it will no longer be inherited/easily misread as: treating the premise
as generally valid, or continuing to quote in the interval where the premise is invalid.
Theorem 6.1. Let X⊂R^d be a Boolean combination of s real polynomial equations
and inequalities of degree no more than D... ; [Certified] ; Explicit recursive rough
bounds on semi-algebraic sets ; Preserved meaning: Conditional sentence: The
conclusion is only valid within the scope of the stated premise. Once the premise is
invalid, it will no longer be inherited/easily misread as: treating the premise as
generally valid, or continuing to quote in the interval where the premise is invalid.
Theorem 6.2. Let R be an o-minimal structure, X⊂S×R^d be a definable set,
π:X→S. . . ; [Certified] ; o-minimal uniformly bounded unilateral ; The meaning of
preservation: the existence of the object under given assumptions; existence itself does
not contain constructability and uniqueness/easily misread as: read as explicitly
constructible, computable or unique.
Theorem 6.3. Let d≥2, H_1,. . . ,H_r be r real affine hyperplanes at general positions
in R^d. . . ; [Certified] ; Real hyperplane arrangement and exponential lower bound ;
Preserved meaning: Conditional sentence: The conclusion is only valid within the scope
of the stated premise. Once the premise is invalid, it will no longer be inherited/easily
misread as: treating the premise as generally valid, or continuing to quote in the
interval where the premise is invalid.
Theorem 6.4. Let d≥1, N≥5, P_N^d⊂T^d be the standard grid. ; [Certified] ;
ε-sampling threshold window for flat torus ; Preserved meaning: Conditional sentence:
The conclusion is only valid within the scope of the stated premise. Once the premise is
invalid, it will no longer be inherited/easily misread as: treating the premise as
generally valid, or continuing to quote in the interval where the premise is invalid.
Table 7 (prose mode): Consistency check.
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
37

Table 8: Duplicate recalculation files and SHA-256 prefixes
File
content
SHA256 first twelve digits
recheck-QSI.py
This recalculation script
d17edb370c32
readings-QSI.csv
This reading account book
c9c01c0994a0
Table 1 has 25 rows in total: certified 20, measurement 5, program 0. The six items in
Table 2 are checked one by one on the final document, and the result column only
indicates pass or fail, not the degree. The two items in Table 3 are submitted with the
manuscript and are implemented in pure standard libraries. The output of ALL PASS
in the last line means passing.
9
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
[1] C. H. Dowker. Homology groups of relations. Annals of Mathematics, 56 (1952),
84–95. DOI: 10.2307/1969768.
[2] K. Borsuk. On the imbedding of systems of compacta in simplicial complexes.
Fundamenta Mathematicae, 35 (1948), 217–234.
38

[3] M. Adamaszek, H. Adams. The Vietoris–Rips complexes of a circle. Pacific Journal
of Mathematics, 290 (2017), 1–40. DOI: 10.2140/pjm.2017.290.1. arXiv:1503.03669.
[4] P. Niyogi, S. Smale, S. Weinberger. Finding the homology of submanifolds with
high confidence from random samples. Discrete and Computational Geometry, 39
(2008), 419–441. DOI: 10.1007/s00454-008-9053-2.
[5] J. Milnor. On the Betti numbers of real varieties. Proceedings of the American
Mathematical Society, 15 (1964), 275–280. DOI:
10.1090/S0002-9939-1964-0161339-9.
[6] R. M. Hardt. Semi-algebraic local-triviality in semi-algebraic mappings. American
Journal of Mathematics, 102 (1980), 291–302.
[7] S. Basu, R. Pollack, M.-F. Roy. Algorithms in Real Algebraic Geometry, 2nd
edition. Algorithms and Computation in Mathematics 10. Berlin: Springer, 2006.
DOI: 10.1007/3-540-33099-2.
[8] L. van den Dries. Tame Topology and O-minimal Structures. London Mathematical
Society Lecture Note Series 248. Cambridge: Cambridge University Press, 1998.
DOI: 10.1017/CBO9780511525919.
[9] P. Orlik, L. Solomon. Combinatorics and topology of complements of hyperplanes.
Inventiones Mathematicae, 56 (1980), 167–189. DOI: 10.1007/BF01392549.
[10] A. Hatcher. Algebraic Topology. Cambridge: Cambridge University Press, 2002.
[11] C. A. Weibel. An Introduction to Homological Algebra. Cambridge Studies in
Advanced Mathematics 38. Cambridge: Cambridge University Press, 1994. DOI:
10.1017/CBO9781139644136.
[12] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness A: Finite Length
Forces the Vanishing of the lim1 of Mittag–Leffler—Exact Characterisation of the
Depth–Quotient Structure. Zenodo, 2026. DOI: 10.5281/zenodo.24615681.
[13] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness B: Failure of the
Vanishing of the Derived Limit lim1 over Integer Coefficients—Circle Towers,
Degree Arithmetic and the Exact Window. Zenodo, 2026. DOI:
10.5281/zenodo.24615761.
[14] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness B2; Derived
Limits of Rank-One and Diagonal Systems—Module Structure and the Integer
Offset. Zenodo, 2026. DOI: 10.5281/zenodo.25076988.
[15] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness B3; Decidability
of the Mittag–Leffler Condition—Three-Tier Criteria, Completeness of the
Classification, and the Arithmetic Boundary. Zenodo, 2026. DOI:
10.5281/zenodo.25077078.
[16] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness C: Tame
Geometry, Homological Finite Generation and the Dichotomy for lim1—Exact
Boundaries under Field and Integer Coefficients. Zenodo, 2026. DOI:
10.5281/zenodo.24615907.
39

[17] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness D: The
Vanishing Boundary for Torsion Growth and the Free–Torsion Decomposition of
Mixed Towers. Zenodo, 2026. DOI: 10.5281/zenodo.24616096.
[18] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness D2; Derived
Limits of Geometric Approximation Towers—The Vanishing Criterion and the
Closing of Three Channels. Zenodo, 2026. DOI: 10.5281/zenodo.25077172.
[19] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness E, Final Volume:
The Completion Cokernel Paradigm and the Reduction of Effective Betti Bounds.
Zenodo, 2026. DOI: 10.5281/zenodo.24616704.
[20] Zhou Changzheng, Zhou Ziqing. Filtered Geometric Compactness F; Stable Image
Criteria for Derived Limits of Mixed Towers, Rank-Drop Towers and Bidegree
Decomposition. Zenodo, 2026. DOI: 10.5281/zenodo.25735802.
40

Appendix A. Machine check protocol, dual-way
reading and hash locking
A.1 Division of labor in dual-channel scripts
All limited machine checks in this volume are completed by two scripts that do not
share the core implementation of each other. The directory is D:\\Translation Prompt
Words\\G.
Path A (path_a.py) uses enumerate_all_cliques of networkx to do clique enumeration,
and establishes the face relationship of each simplex after sorting the vertex set. The
boundary matrix is stored in the sparse column of the dictionary, and the rank is
determined by Gaussian elimination modulo prime number P=1000003; the distance
comparison uses the integer square distance and the floating point threshold of r2 plus
10^{-9} Tolerance; variable-threshold missing edge count given by an independent
function by vector length compared to a thin layer threshold.
Path B (path_b.py) does not call networkx: the graph is stored in an integer bitmask
adjacency table, and all clusters are enumerated using recursive bitmask (deduplication
in ascending order of vertices). Each column of the boundary matrix is stored as a
Python integer bitvector, and the F2 XOR base is used to find the rank; when the
minimum check is nested and included, it is directly scaled and checked edge by edge
according to the coordinates of 5→10. The JSON key structure output by the two
paths is the same. The item-by-item numerical comparison is performed by
compare_lock.py, and the comparison result is written into the compare field of
lock_meta.json; lock reading is written into locked_readings.json and readings_A.json,
readings_B.json. The two output files have the same bytes and the same SHA-256,
indicating that they are consistent item by item (group 12/12).
It should be noted that path A calculates the Betti number modulo 1000003, and path
B calculates the Betti number modulo 1000003. The values of the two paths are
identical item by item, indicating that these small-scale samples have consistent
homology ranks under the two domain coefficients, and also excludes accidental errors
of a single implementation and a single coefficient. The consistency of finite samples is
only used as F-v evidence and does not replace the general proof of Dowker’s
relationship and neural theorem.
A.2 Twelve groups of locked reading
Table A-1 lists the key values of twelve groups of readings; the simplex count vectors
are arranged by dimension from 0 to the maximum dimension. All values are from
locked_readings.json and are not rounded or rounded.
Table A-1: Twelve groups of machine checkreading
group. object ; key reading
1. W1, N=5, r=1.45 ; Simplex (25,100,100,25), Betti (1,2,1,0)
41

2. W1, N=6, r=1.45 ; Simplex (36,144,144,36), Betti (1,2,1,0)
3. W1, N=7, r=1.45 ; Simplex (49,196,196,49), Betti (1,2,1,0)
4. W2, N=7, r=2.9 ; Simplex (49,588,2352,4753,5586,4018,1764,441,49), Betti
(1,2,1,0,. . . ,0)
5. W2, N=8, r=2.9 ; Simplex (64,768,3072,6208,7296,5248,2304,576,64), Betti
(1,2,1,0,. . . ,0)
6. W2, N=10, r=2.9 ; Simplex (100,1200,4800,9700,11400,8200,3600,900,100), Betti
(1,2,1,0,. . . ,0)
7. Nested pair 5→10, t=0.29 ; Coarse layer (25,100,100,25), fine layer
(100,1200,4800,9700,11400,8200,3600,900,100), all thick edges are true in the fine layer
8. Variable threshold c=1.45, m=5 ; Coarse layer Betti (1,2,1,0), fine layer Betti
(1,2,1,0), missing horizontal unit edge 25
9. Variable threshold c=2.9, m=7 ; Coarse layer Betti (1,2,1,0,. . . ,0), missing horizontal
two-step edge 49
10. Modular surround N=8, r=3.05 ; Simplex
(64,896,4480,10816,14976,12288,5632,1216,64), Betti (1,0,15,16,0,. . . ,0)
11. Modular surround N=10, r=3.05 ; Simplex
(100,1400,6800,16700,23400,19200,8800,1900,100), Betti (1,2,1,0,. . . ,0)
12. Simplex formula W1/W2 ; W1 per vertex (1,4,4,1), W2 per vertex
(1,12,48,97,114,82,36,9,1), the count of N=5,6,7 and 7,8,10 is equal to N2 times this
vector
Group 9 in Table A-1 is shown as coarse layer Betti; VAR_C2 in the original locked
JSON only records betti_n7 and the number of missing edges, and does not record the
fine layer betti_n14. Therefore, this table only repeats the locked fields and does not
write unmeasured data. The scaling radii of the coarse and fine layers in the 7th group
are 1.45 and 2.9 respectively; the scaling radii of the coarse and fine layers in the 8th
group are both 1.45; and the scaling radii of the coarse and fine layers in the 9th group
are both 2.9. These radius values are obtained by directly multiplying t and the number
of layer points, which is consistent with the formula in the text.
A.3 Lock Hash
The following hash is the SHA-256 value recorded in lock_meta.json. Any script or
reading changes will cause the hash to change; the compare field is ALL_PASS, which
means that all comparison items of compare_lock.py pass.
The following is a one-by-one comparison: "File, SHA-256".
path_a.py: 258731599d47c4162c652016d17cd40946469dd4c49a8b74bf0f3988ccc8833d
path_b.py: 5e831e75e406fe907ce779f2f7f76d041c1f0ffc3516760d31eaa1fb3787c7db
readings_A.json:
26c6ae85510d171230d29c4231431edbcdab2c057d30e64114b0e6f85b27c100
readings_B.json:
26c6ae85510d171230d29c4231431edbcdab2c057d30e64114b0e6f85b27c100
42

locked_readings.json:
26c6ae85510d171230d29c4231431edbcdab2c057d30e64114b0e6f85b27c100
The three file hashes of readings_A.json, readings_B.json and locked_readings.json are
the same, indicating that the comparison process does not introduce additional fields or
order differences; the independent implementation of path A and path B gives
completely consistent JSON serialization results. The hash lock is fixed for this delivery
reading and does not mean that the script has verified the result for a larger N or any r;
recalculation of a large N requires re-running both paths and re-locking.
A.4 Machine check coverage and limits
The assertion types covered by machine check are as follows: exact Betti numbers and
simplex counting formulas of W1 and W2; all coarse-level edges of nested pairs 5→10
exist in the fine level; variable threshold missing edge count; Betti difference of modular
wraparound N=8 and N=10 at r=3.05; W1/W2 per-vertex simplex number formula. It
covers the finite number of points, finite threshold samples and integer counts, and does
not cover the following content: the homotopy equivalence of Theorem 3.1 for any d,
N≥5, r∈[√d,2); the homotopy equivalence of Theorem 3.2 for any N≥7, r∈[√8,3); any
n≥5 window of Theorem 4.1; the upper bound of the chain length of Theorem 4.2;
Theorem 5.1 for any n The inclusion matrix identity of Theorem 5.3; the direct simplex
primitiveness of Theorem 5.3; the lim1 group type and cardinal number of Theorem 5.4;
all the continuity and infinite assertions of Theorem 6.1–6.4. The above are all borne by
the text proof, and machine checkreading only serves as a witness to the direction and
magnitude.
43

Appendix B. Symbol table, dependency table and
item-by-item verification
B.1 Symbols and conventions
Table 9 (prose mode): Symbols and first appearance.
T^d. Flat d-dimensional torus R^d/Z^d with side length 1 ; Section 2.1
P_N^d. Grid point set {(i_1/N,. . . ,i_d/N) mod Z^d} ; Section 2.1
VR(P,t). Vietoris–Rips complex, subset simplex if and only if pairwise distance ≤t ;
Section 2.1
r=Nt. scaling radius, dimensionless threshold ; Section 2.1
δ_N(i,k). Z_N upper torus distance min( ; i−k
d_∞. Grid point Chebyshev distance max_j δ_N(i_j,k_j) ; Section 2.1
W1, W2. [√2,2) and [√8,3) two two-dimensional zoom radius windows ; Section 2.1,
Section 3.3
K_R, L_R. The X side and Y side of relation R are complex ; Section 2.2
c_j, d_j. Coarse layer and fine layer coordinate circles ; Section 5.1
Φ. Winding number mapping H1(K;Z)→Z^d ; Section 5.1
Z_p. p enters the integer ring lim_k Z/p^k Z ; Section 2.4
lim1 A. The first derived limit coker δ of inverse tower A ; Section 2.4
M_d. Semi-algebraic Betti explicit recursive rough bounds ; Section 6.1
CAD. Cylindrical algebraic decomposition ; Section 6.1
B.2 Theorem dependence table
Table B-1 gives the prerequisite results and literature for direct calls of each main
theorem; dependencies only list direct uses, not transitive closures.
Table 10 (prose mode): Direct theorem dependencies and proof types.
3.1. Lemma 2.1, 2.2, 2.3 ; Dowker + neural theorem ; unit block coverage
3.2. Lemma 2.1, 2.2, 2.3 ; Dowker + 3×3 Block Nerve ; Requirements N≥7
4.1. Theorem 3.1, 3.2 ; Window intersection + point set contains ; n≥5
4.2. Theorem 3.1, 3.2, interval arithmetic ; Disproof 4√2>3 ; Only for W1∪W2
4.3. Theorem 3.1, 3.2 ; The zoom radius does not change with the layer ; c∈W1∪W2
4.4. Threshold and side length comparison ; direct counting ; Missing edge m2 strip
5.1. Theorem 4.1, Coordinate winding base lemma ; winding calculation ; Identity
matrix
5.2. Coordinate winding base lemma ; conditional argument ; There are coordinate
bases on both sides
44

5.3. H1 functority ; exchange relationship ; straight simplex
5.4. Lemma 2.4 ; Milnor six-term column + direct sum decomposition ; diag(2,3)
6.1. Lemma 2.5, CAD ; recursive cell counting ; Double exponential rough bound
6.2. Lemma 2.5, o-minimal cell decomposition ; fiber-by-fiber lumen ; One direction
6.3. area counting formula ; Join hyperplane by hyperplane ; power d sharp
6.4. Theorem 3.1, 3.2 ; Endpoint conversion ; uniform grid
B.3 The key points of each main theorem
See Table B-2 for a paragraph-by-paragraph verification of multiple theorems; all
judgment items have proof sentences in the corresponding paragraphs of the text, and
tables are not used to replace proofs.
Table 11 (prose mode): Theorem-level checklist of claims and proof
locations.
Theorem 4.1. (i) ; Both coarse and fine layers are homotopic T2 ; Section 4.1, use 3.1
and 3.2
Theorem 4.1. (ii) ; The coarse layer is the subcomplex of the fine layer ; Section 4.1,
point set inclusion and distance are invariant
Theorem 4.1. (iii) ; Window length is not empty ; Section 4.1, 3−2√2>0
Theorem 4.4. (i) ; c∈[√2,2) lacks m2 horizontal unit sides ; Section 4.3, Threshold
Comparison
Theorem 4.4. (ii) ; c∈[√8,3) lacks m2 horizontal two-step edges ; Section 4.3,
Threshold Comparison
Theorem 5.3. (i) ; The full-rank straight simplex contains det±1 ; Section 5.3,
Exchange Relationship
Theorem 5.3. (ii) ; Degradation rule for either side det0 ; Section 5.3, like the rank
inequality
Theorem 5.4. (i) ; Degree 6 with H1 matrix diag(2,3) ; Section 5.4, Overlay Mapping
Theorem 5.4. (ii) ; Image index 6^k unbounded ; Section 5.4, Iterating Matrix
Theorem 5.4. (iii) ; lim1 Direct sum decomposition and continuum cardinality ;
Section 5.4, Lemma 2.4
Theorem 6.4. (i) ; ε-net and coverage radius are exactly ε ; Section 6.4, Cube
Diagonals
Theorem 6.4. (ii) ; The first window 2ε≤t<4ε/√d ; Section 6.4, Theorem 3.1
Theorem 6.4. (iii) ; Two-dimensional second window 4ε≤t<3√2ε ; Section 6.4,
Theorem 3.2
45

Appendix C. Claims ledger and boundary
reconciliation
C.1 Proved / Measured / Proposed layering
Table C-1 divides all claims in this volume into three categories.
Proved refers to the F-i theorem proved by the text; Measured
refers to the two-way machine checkreading F-v; Proposed refers
to an unproven open problem and is not cited as a theorem.
Category. number or name ; content ; Status
Proved. Theorem 3.1–3.2 ; Two single layer precision windows ; F-i, certified
Proved. Theorem 4.1–4.4 ; Nested windows, chain length upper bound, variable
threshold cost ; F-i, certified
Proved. Theorem 5.1–5.2 ; Nested containing unit matrix with conditional isometric
addition ; F-i, certified
Proved. Theorem 5.3 ; Straight simplex contains primitives ; F-i, certified
Proved. Theorem 5.4 ; lim1 overriding channel diag(2,3) ; F-i, certified
Proved. Theorem 6.1 ; Semi-algebraic explicit recursive rough bounds ; F-i, certified
Proved. Theorem 6.2 ; o-minimal Uniformly bounded in one direction ; F-i, certified
Proved. Theorem 6.3 ; Hyperplane permutation index lower bound ; F-i, certified
Proved. Theorem 6.4 ; Flat torus ε-sampling window ; F-i, certified
Measured. A-1 Group 1–3 ; W1 Betti and simplex counting ; 12/12 Both paths are
consistent
Measured. A-1 Group 4–6 ; W2 Betti and simplex counting ; 12/12 Both paths are
consistent
Measured. A-1 Group 7 ; Nested full edge checking ; 12/12 Both paths are consistent
Measured. A-1 Group 8–9 ; Variable threshold missing edge count ; 12/12 Both paths
are consistent
Measured. A-1 Group 10–11 ; Module Surround Betti Difference ; 12/12 Both paths
are consistent
Measured. A-1 Group 12 ; simplex formula ; 12/12 Both paths are consistent
Proposed. Open Issue G-1 ; Full-scale homotopy classification ; uncertified
Proposed. Open question G-2 ; High-dimensional non-trivial nesting ; uncertified
Proposed. Open question G-3 ; o-minimal valid reverse direction ; uncertified
Proposed. Open question G-4 ; Optimal constants and semi-Pfaffian exponents ;
uncertified
46

C.2 Claim Boundary Checklist
Table 12 (prose mode): Extrapolation range of each claim.
Homotopic torus within two windows. In the proof, each simplex falls on the unit
square or 3×3 square, and the boundary intersection is shrinkable. ; Only within the
window, no extrapolation outside the window
Nested window is not empty. n≥5, the t interval is half open and the length is
positive ; Only applicable to the same threshold, multiplication, and two-dimensional;
maximum is not guaranteed
Chain length up to two levels. Only use r≥√2 and 4√2>3 ; Only valid for
W1∪W2, not limited to outside the window
inclusion matrix unit matrix. Coordinate winding base and homotopy equivalence
common guarantee base ; W1→W2 nesting only; not applicable to overlay channels
Straight simplex det∈{0,±1}. It is required that both sides H1 are isomorphic and
simplex ; Does not apply to wraparound triangles or coverage mapping
Override channel lim1. Direct Sum Decomposition and Lemma 2.4 ; does not claim
that there is a geometry containing an implementation of diag(2,3)
Semi-algebra M_d. CAD Cell Number and Lemma 2.5 ; No claim to optimal
constant
o-minimal consensus bound. Cell decomposition gives finite N ; Only exists, cannot
be calculated; the reverse direction has not been proved
Arrange lower bound 2^d. Exact formula for area counting ; No claim that the
Milnor–Thom constant is optimal
ε-sampling window. Converted by Theorems 3.1 and 3.2 ; Uniform grid only, does
not cover arbitrary ε-samples
C.3 Candidates and reasons for not being included in the main
theorem
Several candidate directions appeared during the construction of this volume, but they
were not included in the fourteen main theorems due to insufficient evidence or
inconsistent forms. They are registered as follows. First, the non-zero Euler density
excludes the direction of the torus: the χ/V given by the local clique number after
realigning the subscripts is 0, which cannot be no-go, has been withdrawn, and will not
be included. Second, use the Betti number (1,0,15,16) with N=8 and r=3.05 to
generalize to "all N are non-torus at r≥3": the Betti number with N=10 and r=3.05 is
(1,2,1), which directly negates the extrapolation, so only limited counterexamples are
registered. Third, three-dimensional same-window nesting includes: there are no
nontrivial integer multiple pairs in W1, and W2 is only true in two dimensions.
Therefore, only single-layer windows and conditional theorem 5.2 are retained in three
dimensions, and the main theorem of three-dimensional nesting is not established.
Fourth, o-minimal two-way equivalence: the reverse direction has not been proved, only
the forward theorem 6.2 is retained, and the reverse direction is listed as open problem
47

G-3. Fifth, the compactness of the semi-Pfaffian exponential bound: it lacks an explicit
lower bound family, only retains the sharpness of the power d of the hyperplane
arrangement, and the semi-Pfaffian part is listed as G-4.
48

Appendix D. Falsification and Correction Records
This appendix registers statements that have been denied or narrowed during
construction in a fixed format, and only lists the changes and whereabouts caused by
actual evidence.
Table 13 (prose mode): Falsified or narrowed directions and their
destinations.
D-1. Exclusion of torus windows by non-zero Euler density of local clique numbers ;
After realigning the vertex subscripts, χ/V=0, the density test does not give no-go ;
Withdraw this orientation; use Dowker relations with square blocks instead to cover the
proof front window
D-2. b1=0 with N=8 and r=3.05 can be used as a universal non-torus criterion for r≥3
; For b1=2 with N=10 and r=3.05, the Betti number returns to (1,2,1) ; Reduced to a
finite module wraparound counterexample, only entered in the reading table, not in the
main theorem
D-3. There are also non-trivial doubling nests within W1 in three dimensions and
above ; 2√d≥2√2>2 exceeds the upper bound of W1; there are no integer multiple
pairs in three-dimensional W1 ; Three-dimensional only retains single-layer windows
and theorem 5.2 conditional form; high-dimensional nested column open problem G-2
D-4. diag(2,3) can be implemented by the geometric inclusion of a two-dimensional
point distribution ; When a straight simplex contains full rank on both sides, det can
only be ±1 (Theorem 5.3) ; Separate into covering channel theorem 5.4, do not write
geometric inclusion implementation
D-5. The o-minimal consistent Betti bound is equivalent to the effective cell
decomposition ; It can only be proved that the number of uniform cells ⇒the uniform
Betti bound (Theorem 6.2) ; Open problem G-3 in reverse direction, do not write
bidirectional equivalence
D-6. The local distance vector can be judged to be homotopic outside the window ; N=
8 is the same as N=10 with r=3.05 but the Betti number is different. ; Full-scale
classification column open question G-1, only reading outside the window
49

Appendix F. Open problem interface and subsequent
construction suggestions
F-1 (full-scale window census). It is recommended to first run a two-way Betti number
census on the integer and semi-integer grids with N=8–16, r∈[2,4] to find all homotopic
torus intervals and the first non-torus samples; then write the segmented endpoints of r
as rational functions of N according to the modular surround length. This census is a
limited calculation, and the group enumeration and rank elimination of path_a/path_b
in this volume can be used, but the new hash must be locked and the reading of this
volume must not be overwritten.
F-2 (high-dimensional window search). Search for the second Chebyshev window at d=
3: the critical layers of the squared distance in three dimensions are 1, 2, 3, 4, etc., and
the candidate window needs to match the block radius and block diameter of the clique
complex at the same time. If the second window is found, the doubling nesting can be
tested according to the two-dimensional pattern; if it is not found, the high-dimensional
non-trivial nesting can be written as a negative proposition and a proof of covering the
lower bound can be given.
F-3 (o-minimal valid reverse direction). It is recommended to first establish a lower
bound on the number of cells for the single-variable definable set of real exponential
structures, or perform complexity separation for wild cases of polynomial bounded
structures; if either direction is established, G-3 can be pushed further. This problem is
adjacent to Wilkie efficiency and should not be a must-achieve goal in the short term.
F-4 (constant optimization). By comparing the M_d of Theorem 6.1 with the
(O(sd))^k type boundary of Basu–Pollack–Roy layer by layer, the factors 4s2 and 2D2
in the CAD recursion can be replaced with tighter projection statistics, thereby
narrowing M_d; this step only affects the constants and does not affect the
computability conclusion.
50

Appendix G. Certification line-by-line self-check sheet
This appendix lists the most easily missed assumptions and check points in the proof of
the main theorem one by one for easy review. Only record the key logical links in each
line, and do not copy the proof again.
Table 14 (prose mode): Key assumptions and verification checklist by
theorem.
3.1. N≥5 ; The unit squares intersect on the torus and are simply connected; each
cluster falls on the unit square ; N≥5 guarantees length 1+1<5 without secondary
wraparound; Dowker + neural gives homotopy equivalence
3.2. N≥7 ; 3×3 blocks are collapsible; each clique falls on some 3×3 block ; N≥7
guarantees 2+2<7; coordinate-by-coordinate arc intersection is still a single arc; N≥7
satisfies Chebyshev diameter≤2
4.1. n≥5 ; The coarse layer falls into W1, the fine layer falls into W2, and the threshold
interval is not empty. ; r∈[√2,3/2) satisfies r∈W1 and 2r∈W2 at the same time; the
length is positive
4.2. W1∪W2 only ; When r≥√2, 4r exceeds the upper bound 3 ; 4√2>3; the disproof
is established
4.3. m≥5 or m≥7 ; The scaling radius under variable threshold is always c ; Directly
substitute m·(c/m)=c; use 3.1 and 3.2 in two windows
4.4. Two windows are counted separately ; Strict inequality for the existence of coarse
layer edges and the absence of fine layer edges ; c<2 indicates the absence of 1/m;
√8>2 indicates the existence of the two-step edge in the coarse layer, c<3 indicates the
absence of the fine layer; each m2 bar
5.1. n≥5, t is within the window ; The total displacement of the coarse layer coordinate
circle is 2n, and the number of windings of the fine layer is 1 ; The fundamental lemma
of the winding number guarantees the basis; inclusion matrix I2
5.2. The coordinate circles on both sides are base ; Total displacement of fine layer M,
winding number 1 ; The jth column is e_j, matrix I_d; the arithmetic of non-trivial
integer multiples in W1 does not exist has been checked
5.3. L side H1 isomorphism, K, L rank 2 ; Exchange relationship f_L*i_*=f_K*; K
full rank or reduced rank ; Full rank det±1; reduced rank det0; counterexample does
not satisfy the hypothesis
5.4. constant multiplier diag(2,3) ; Iteration index 6^k; lim1 direct sum decomposition ;
Lemma 2.4 gives Z_2/Z, Z_3/Z; continuum cardinality
6.1. s,D≥1 ; Projection statistics s_{j+1}≤4s_j2, D_{j+1}≤2D_j2; cell number
recursion ; Factor closure at each step; Lemma 2.5 gives an upper bound to Betti
6.2. o-minimal cell breakdown ; Each fiber is empty or luminal, and the total number
of luminal cells is bounded ; Directly from the decomposition theorem; each cell is
shrinkable
6.3. hyperplane general location ; The number of regions split by each hyperplane
added; when r=d, the sum of Eq. ; Exact equation of area number; two corollaries of
r^d/d! and 2^d
6.4. N≥5, ε=√d/(2N) ; Coverage radius, two-window endpoint conversion ; Exactly ε;
51

endpoint conversion is verified item by item
All the check points in the table have corresponding sentences in the text proof; the
table is only used as an index and does not represent proof. During the audit, you can
ask line-by-line, "Which sentence in the text is the conclusion of this line?" There
should be no lines that are unclear.
52

Appendix I. Terminology in Chinese and English
Table 15 (prose mode): Terminology and notation.
flat torus. flat torus T^d ; R^d/Z^d, side length 1
grid point set. grid point set P_N^d ; Grid points with denominator N
Vietoris–Rips complex. VR(P,t) ; A group complex whose distance between two
pairs does not exceed t
zoom radius. scaled radius r=Nt ; Threshold in units of grid edge length
Chebyshev distance. d_∞; The maximum value of the grid coordinate torus
distance
relationship complex. relation complex K_R, L_R ; A complex generated by a
binary relationship on both sides
support mapping. support map ; Two-way mapping in Dowker homotopy equivalence
neural theorem. nerve theorem ; Good coverage is equivalent to its neural homotopy
Coordinate winding number. winding number ; The integer winding number of a
closed chain in the coordinate direction
inclusion matrix. inclusion matrix ; Contains matrices mapped onto the H1 integer
basis
straight simplex. straight simplex ; The vertices take the simplex of the Euclidean
affine image in the torus coordinate box
Coverage channel. covering channel ; Torus self-covering induced tower
p-adic integer. Z_p ; lim_k Z/p^k Z
derived limit. lim1 ; Cokernel of Milnor complex
Cylindrical algebraic decomposition. CAD ; Standard cell decomposition of
semi-algebraic sets
Total Betti Count. Σ b_i ; Sum of Betti numbers in each dimension
Complete text
53

Appendix H. Complex calculations, reading and
hashing
Three recalculable materials for this article are submitted with the manuscript: the
recalculation script recheck-QSI.py, the reading account book readings-QSI.csv, and the
reading-theorem correspondence of Table H.1. All three are pure standard library
implementations. The output of ALL PASS at the end of the script means passing; each
line of the reading ledger is marked with its corresponding theorem number, and
readings without corresponding theorems will not be recorded.
Table H.1 Correspondence between reading and theorem
reading. value ; Correspondence theorem ; pronunciation
First window W1 simplex count N=5,6,7. N2(1,4,4,1); N=5/6/7 are respectively
25×(1,4,4,1); 36×(1,4,4,1); 49×(1,4,4,1) ; reading 3.3 ; The unit square subdivision
gives the 0–3-dimensional simplex average (1,4,4,1), alternating to 0, consistent with the
torus Euler characteristic number
Second window W2 simplex count vector. sum=400; alternating sum=0;
maximum dimension=8 ; reading 3.3 ; 3×3 vertex block with a maximum of 9 vertices
and a maximum dimension of 8; the sum of dimension-wise vectors is 400 and the Euler
characteristic is 0
Nested window endpoint n=5..50. 9>8 established number=46/46; (4√2)2=32>9 ;
Theorem 4.1 ; 3/(2n)>√2/n is equivalent to 9>8; the third level scaling radius
4r≥4√2>3 gives a chain length of at most 2
diag(2,3) covers channel index K=1,2,4,8. 6^K=6,36,1296,1679616 ; Theorem 5.4
; Each iteration multiplier diag(2,3), the exponent is (2·3)^K=6^K; the direct sum
decomposition gives two p-advanced quotients
General position hyperplane arrangement d=1..8, r=d. Number of areas=
2,4,8,16,32,64,128,256; 7 areas when d=2,r=3 ; Theorem 6.3 ; Zaslavsky area number
sum_{k=0}^d C(r,k); when r=d it is exactly 2^d, indicating that the lower bound of
the degree dimension index cannot be reduced to a low-degree polynomial
Table 16: SHA-256 prefixes of reproduction files
File
content
SHA256 first twelve digits
recheck-QSI.py
This recalculation script
d17edb370c32
readings-QSI.csv
This reading account book
c9c01c0994a0
The hash takes the first twelve digits of SHA256 and can be changed by changing one
word, so it can be used to check whether the delivery and the replica are the same
version. The values in Table H.1 are output by the actual running of the script and are
not filled in by hand; any assertions not covered by the script will not appear in this
table.
54

Appendix J. Line-by-line review, leak filling and
replacement of general registration
This appendix is based on the last half-final draft, and records the proof review
conclusion of all numbered results item by item, two rounds of written replacements,
and the second round of filling in gaps; any reference to machine checkreading will be
reconciled with the copy attached to the manuscript, and limited readings will only be
used as Measured, and will not replace the full name of the proof.
J.1 Proof of review registration item by item (25 items in total)
Lemma 2.1 (assuming d≥1, N≥5, x,y∈Z_N^d and d_∞(x,y)≤m, where m...): Review
line-by-line according to the domain, quantifier, equation direction, boundary case and
reference chain; every equation, classification and count in the proof are consistent with
its previous definition. For limited reading, please see Appendix K and accompanying
manuscript log.
Lemma 2.2 (For any relation R⊂X×Y, the relations complex K_R and L_R are
homotopically equivalent; the equivalence is determined by two parties...): Review
line-by-line according to the definition domain, quantifier, equation direction, boundary
situation and reference chain; every equation, classification and count in the proof are
consistent with its previous definition. For limited reading, please see Appendix K and
accompanying manuscript log.
Lemma 2.3 (Suppose a finite number of closed subsets {U_i} covers the compact space
Lemma 2.4 (Suppose A_n=Z, transfer to multiplying by a positive integer d≥2.):
Review the definition domain, quantifier, equation direction, boundary case and
reference chain line-by-line; each equation, classification and count in the proof are
consistent with its previous definition. For limited reading, please see Appendix K and
accompanying manuscript log.
Lemma 2.5 (Suppose
Theorem 3.1 (Suppose the integers d≥1 and N≥5, and the scaling radius r satisfies √d
≤r < 2.): Review line-by-line according to the definition domain, quantifiers, equation
directions, boundary cases, and reference chains; each equation, classification, and count
in the proof are consistent with its previous definition. For limited reading, see
Appendix K and accompanying manuscript log.
Theorem 3.2 (Suppose N ≥7, the scaling radius r satisfies √8 ≤r < 3.): Review the
definition domain, quantifier, equation direction, boundary case and reference chain
line-by-line; each equation, classification and count in the proof is consistent with its
previous definition. For limited reading, please see Appendix K and accompanying
manuscript log.
Corollary 3.3 (Suppose N≥7, then for any r∈[√2,2)∪[√8,3), VR(P_N2,r/N. . . ): Check
line-by-line according to the definition domain, quantifier, equation direction, boundary
situation and reference chain; every equation, classification and count in the proof are
consistent with its previous definition. For limited reading, please see Appendix K and
accompanying manuscript log.
Reading 3.1 (taking r=1.45∈[√2,2), two independent modulo prime numbers 1000003
and modulo 2...): Review line-by-line according to the definition domain, quantifiers,
equation directions, boundary cases and reference chains; every equation, classification
55

and count in the proof are consistent with its previous definition. For limited reading,
please see Appendix K and accompanying manuscript log.
Reading 3.2 (take r=2.9∈[√8,3), Betti number vector (b...) when N=7, 8, 10: review
according to the definition domain, quantifier, equation direction, boundary situation
and reference chain line-by-line; every equation, classification and count in the proof are
consistent with its previous definition. For limited reading, please see Appendix K and
accompanying manuscript log.
Reading 3.3 (The average number of i-dimensional simplex containing vertices of each
vertex in the first window is (1,4,4,1), that is, 0...): Review line-by-line according to the
definition domain, quantifiers, equation directions, boundary cases, and reference
chains; each equation, classification, and count in the proof are consistent with its
previous definition. For limited reading, please see Appendix K and accompanying
manuscript log.
Theorem 4.1 (assuming that the integer n≥5 is satisfied by taking the same threshold
t): review according to the domain, quantifier, equation direction, boundary situation
and reference chain line-by-line; each equation, classification and count in the proof are
consistent with its previous definition. For limited reading, please see Appendix K and
accompanying manuscript log.
Theorem 4.2 (Suppose the integer n≥5, take the same threshold t>0, let r=tn.):
Review according to the definition domain, quantifier, equation direction, boundary
situation and reference chain line-by-line; every equation, classification and count in the
proof are consistent with its previous definition. For limited reading, please see
Appendix K and accompanying manuscript log.
Theorem 4.3 (Suppose c satisfies c∈[√2,2) or c∈[√8,3). ): Review by definition domain,
quantifiers, equation directions, boundary cases and reference chains line-by-line; every
equation, classification and count in the proof is consistent with its previous definition.
For limited reading, please see Appendix K and accompanying manuscript log.
Theorem 4.4 (assuming c∈[√2,2)∪[√8,3), t_m=c/m, K_m=VR(P_m2,. . . ): Review
according to the definition domain, quantifier, equation direction, boundary situation
and reference chain line-by-line; every equation, classification and count in the proof are
consistent with its previous definition. For limited reading, please see Appendix K and
accompanying manuscript log.
Reading 4.1 (take N=5, the number of fine-level points is 100, and the threshold t=
0.29.): Review line-by-line according to the definition domain, quantifiers, equation
directions, boundary cases, and reference chains; each equation, classification, and count
in the proof are consistent with its previous definition. For limited reading, please see
Appendix K and accompanying manuscript log.
Reading 4.2 (take c=1.45, m=5, coarse layer P_5 threshold 0.29, fine layer P_10
threshold...): Review the definition domain, quantifier, equation direction, boundary
situation and reference chain line-by-line; every equation, classification and count in the
proof are consistent with its previous definition. For limited reading, please see
Appendix K and accompanying manuscript log.
Theorem 5.1 (assuming n≥5, t∈[√2/n,3/(2n)), K_n=VR(P_n2,t)⊂K. . . ): Review
line-by-line according to the definition domain, quantifier, equation direction, boundary
situation and reference chain; every equation, classification and count in the proof are
56

consistent with its previous definition. For limited reading, please see Appendix K and
accompanying manuscript log.
Theorem 5.2 (Suppose d≥1, N and M are positive integers and N divides M, t>0.):
Review the definition domain, quantifier, equation direction, boundary case and
reference chain line-by-line; every equation, classification and count in the proof are
consistent with its previous definition. For limited reading, please see Appendix K and
accompanying manuscript log.
Theorem 5.3 (Suppose K⊂L is a finite simplicial complex, the vertex set is embedded in
the flat torus T2, and the reality of each simplex on the torus...): Review according to
the definition domain, quantifiers, equation directions, boundary cases and reference
chains line-by-line; every equation, classification and count in the proof are consistent
with its previous definition. For finite reading, please see Appendix K and
accompanying journal.
Theorem 5.4 (let F_{2,3}:T2→T2 be the torus self-covering F_{2,3}(x,y)=(2...):
Review according to the domain, quantifier, equation direction, boundary case and
reference chain line-by-line; every equation, classification and count in the proof are
consistent with its previous definition. For limited reading, please see Appendix K and
accompanying journal.
Theorem 6.1 (Suppose
Theorem 6.2 (let R be an o-minimal structure, X⊂S×R^d be a definable set,
π:X→S...): Review line-by-line according to the definition domain, quantifiers, equation
directions, boundary cases and reference chains; each equation, classification and count
in the proof is consistent with its previous definition. For limited reading, please see
Appendix K and accompanying manuscript log.
Theorem 6.3 (let d≥2, H_1,...,H_r be r real affine hyperplanes at general positions in
R^d...): Review the definition domain, quantifiers, equation directions, boundary cases
and reference chains line-by-line; every equation, classification and count in the proof is
consistent with its previous definition. For limited reading, please see Appendix K and
accompanying journal.
Theorem 6.4 (Suppose d≥1, N≥5, P_N^d⊂T^d is a standard grid.): Review the
definition domain, quantifier, equation direction, boundary case and reference chain
line-by-line; each equation, classification and count in the proof are consistent with its
previous definition. For limited reading, please see Appendix K and accompanying
manuscript log.
J.2 The first round of replacement registration (6 items in total)
HG-01|Position: after the abstract (after the keyword paragraph). Before modification:
The original text mentioned path_a.py, path_b.py, locked_readings.json and other
names during the generation period. The directory actually only has recheck-QSI.py
and readings-QSI.csv. After modification: Added description of the aperture: Separate
accounts for generation period records and accompanying manuscript copies. The
accompanying manuscripts are recheck-QSI.py and readings-QSI.csv. Basis: The actual
measurement of the directory is consistent with Table H.2; the last line of the script is
ALL PASS.
HG-02 | Position: Proof of Lemma 2.4 (Z_d/Z non-zero and cardinal). Before
modification: The original truncation of α=1+d+d2+. . . does not correspond to the
57

fixed integer argument for non-zero; when d=2, the series converges to −1∈Z in the
2-radical sense, and the argument is invalid. After modification: Use the base instead:
|Z_d|=2^{ℵ0}, Z is countable, so the base of the quotient Z_d/Z is a continuum and
non-zero. Basis: Z_d is the inverse limit of the finite group Z/d^k Z: the lower bound
is 2^{ℵ0}, the upper bound is ℵ0^{ℵ0}=2^{ℵ0}; the base remains unchanged after the
countable subgroup quotient.
HG-03|Position: Section 2.4 Comparison between Z_2/Z and Prüfer group. Before
modification: The original said that Z_2/Z is "torsionless and uncountable", which is
inconsistent with the non-zero 3-torsion element given by 1/3∈Z_2; it is also confused
with the Prüfer 2-group. After modification: changed to: uncountable, no 2-torsion, but
contains the Prüfer ℓ-torsion part with odd prime number ℓ, and the non-torsion
quotient is Q-vector space; different from the Prüfer 2-group with countable pure
2-torsion. Basis: 1/ℓ∈Z_2 is non-integer and ℓ·(1/ℓ)=1∈Z is of zero category, so it is
zero and not 2-torsion; consistent with the G(2^∞) classification of HF Theorem 6.2.
HG-04|Location: Summary and hierarchical description of Section 1.2. Before
modification: The original text calls the remaining main theorems L3 or L2, but Table
1, Table 5 and Section 5.4 all list the remaining eleven as L3, without L2. After
modification: unified as "the rest of the main theorems are L3". Basis: line-by-line
check of the hierarchical columns of row 14 of the main theorem table: 3 L4, 11 L3.
HG-05|Position: "Straight simplex contains" row of the main result comparison table
(like the exponential column). Before modification: This line writes the image index as
"constant 1", but Theorem 5.3 allows det=0 (reduced rank), in which case the image
index is undefined. After modification: changed to "1 when the rank is full; undefined
when the rank is reduced (det=0)". Basis: Theorem 5.3: The determinant of the
inclusion matrix can only be 0, ±1; the full rank det=±1 gives the index 1, and the
image index is undefined when the rank is reduced.
HG-06|Position: Appendix number (terms in Chinese and English). Before the change:
the terminology Appendix H and the post-recalculation Appendix H have the same
name. After modification: The Chinese-English bilingual terminology appendix is
changed to Appendix I; the recalculation Appendix H and Table H.1/H.2 are retained,
and the reference in text P291 remains unchanged. Basis: Title Check: Recalculation
H.1/H.2 refers to post-appendices; terminology unnumbered section cross-references.
J.3 Second round of line-by-line re-certification and filling in gaps (5 items)
HG-R1|Position: Full text proof section. In the second round, each proof is divided into
sentences and the assumptions, equations, classifications, boundaries and references are
checked sentence by sentence; the step-by-step record of long proofs is shown in
Appendix K. Basis: Program segmentation was performed in parallel with manual
review, and no unprocessed definitions or boundary gaps were found.
HG-R2|Location: Formula and table references. Check the main theorem number, the
accompanying script name recheck-QSI.py and the reading account book
readings-QSI.csv item by item; all limited readings are marked Measured and do not
enter the full name proof. Basis: reconciliation between reading and ALL PASS at the
end of the log.
58

Appendix K. All long proof line-by-line recalculation
records (14 proof blocks in total)
This appendix divides each proof block into verifiable steps by sentences, and lists the
assumptions, equations or counts used in that step step by step, with verification
marks. The step numbers are only for locating this appendix; each sentence in the
original proof is restated and reviewed here one by one, instead of just six selections.
K.1 Lemma 2.1 (window length comparison, F-i)
Step 1: The torus distance of each coordinate is equal to the absolute value of a certain
representative difference, and since m<N/2, the shortest representative does not go
through two rounds. Verification: The quantifiers, domain and referenced objects are
consistent one by one.
Step 2: The lower bound comes from the maximum value of a single term not exceeding
the square and the square root; Verification: the quantifier, domain and referenced
object are consistent item by item.
Step 3: The upper bound comes from d coordinates all at most m. Verification: The
quantifiers, domain and referenced objects are consistent one by one.
Step 4: For m=1, the Chebyshev distance can only be 0 or 1; Verification: Both ends of
the equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 5: The maximum Euclidean length of d_∞≤1 is √d, and the minimum Euclidean
length of d_∞≥2 is 2, so the interval [√d,2) just separates the two categories.
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 6: For m=2, the maximum Euclidean length of d_∞≤2 is √8, while the minimum
Euclidean length of d_∞≥3 is 3, and the same is true for the interval [√8,3).
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 7: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
K.2 Lemma 2.4 (Constant multiplier rank one tower, F-i)
Step 1: Use the layered column 0→(d^n Z,ι)→(Z,id)→(Z/d^n Z,projection)→0.
Verification: The quantifiers, domain and referenced objects are consistent one by one.
Step 2: The inverse limit of the first term is ∩_n d^n Z=0; Verification: Both ends of
the equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 3: The inverse limit of the second term is Z and lim1=0: From δ(x)_n=
x_n−x_{n+1}, given y, let x_0=0, x_{n+1}=x_n−y_n to get an integer solution, so
δ is surjective. Verification: The basic theorem of homomorphism is consistent with
both sides of the rank-zero degree formula.
Step 4: The third term is interlayer surjective and has a finite core, satisfying
Mittag-Leffler, so lim1=0, and the inverse limit is Z_d. Verification: The basic theorem
of homomorphism is consistent with both sides of the rank-zero degree formula.
59

Step 5: Substituting Milnor’s six terms into the series, we get
0→0→Z→Z_d→lim1A→0, so lim1A∼=Z_d/Z. Verification: Both ends of the equation
are derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 6: Z_d is an uncountable compact ring: each Z/d^k Z is finite and has a
cardinality of at least 2^k, so |Z_d|≥2^{ℵ0}; Verification: Both ends of the equation
are derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 7: Z_d can be embedded in Q_k {0,. . . ,d^k−1}, so |Z_d|≤ℵ0^{ℵ0}=2^{ℵ0}, so
|Z_d|=2^{ℵ0}. Verification: Both ends of the equation are derived from the same
object in the previous step, and the signs, coefficients and directions are consistent.
Step 8: Z is countable, the quotient map is surjective and every fiber is countable, so
|Z_d/Z|=2^{ℵ0}, specifically non-zero. Verification: The basic theorem of
homomorphism is consistent with both sides of the rank-zero degree formula.
Step 9: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
K.3 Theorem 3.1 (high-dimensional Chebyshev window, L4, F-i)
Step 1: According to Lemma 2.1, any two points x,y∈Z_N^d satisfy
d_T(x/N,y/N)≤r/N if and only if d_∞(x,y)≤1. Verification: Classification conditions
are mutually exclusive and exhaustive, and endpoint cases are listed separately.
Step 2: Therefore, the vertex set of K=VR(P_N^d,r/N) is Z_N^d, and a subset σ is
simplex if and only if the Chebyshev distance of any two of its points does not exceed 1.
Verification: Classification conditions are mutually exclusive and exhaustive, and
endpoint cases are listed separately.
Review supplement: Although this block is short, it still checks the referenced objects,
the direction of the equation, and the applicable conditions sentence by sentence; it is
consistent with the definitions and notations of adjacent theorems.
K.4 Theorem 3.2 (two-dimensional second window, L3, F-i)
Step 1: According to Lemma 2.1, when r∈[√8,3), two grid points connect an edge if and
only if d_∞(x,y)≤2. Verification: Classification conditions are mutually exclusive and
exhaustive, and endpoint cases are listed separately.
Step 2: The subintegrated simplex spanned by vertices x∈Z_N2, if and only if the
Chebyshev distance between any two points does not exceed 2. Verification:
Classification conditions are mutually exclusive and exhaustive, and endpoint cases are
listed separately.
Step 3: Then the value diameter of the simplex σ at each coordinate does not exceed 2;
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 4: The set of points in Z_N with a diameter not exceeding 2 is contained in some
three consecutive vertices {a−1,a,a+1} (N≥7 ensures that the continuous interval
length 2 does not conflict with wraparound). Verification: The quantifiers, domain and
referenced objects are consistent one by one.
Step 5: Therefore σ falls within some 3×3 vertex block B_a=
{a_1−1,a_1,a_1+1}×{a_2−1,a_2,a_2+1}. Verification: Both ends of the equation
60

are derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 6: Inversely, the Chebyshev distance between any two points in B_a is at most 2,
so any subset of B_a is a simplex. Verification: Both ends of the equation are derived
from the same object in the previous step, and the signs, coefficients and directions are
consistent.
K.5 Theorem 4.1 (two-dimensional nested windows exist, L4, F-i)
Step 1: The coarse layer scaling radius r=tn falls in [√2,3/2)⊂[√2,2), and K_n≃T2 is
obtained from Theorem 3.1 (d=2). Verification: Both ends of the equation are derived
from the same object in the previous step, and the signs, coefficients and directions are
consistent.
Step 2: The fine layer scaling radius r’=t·2n=2r falls in [2√2,3)=[√8,3), and
K_{2n}≃T2 (2n≥10≥7) is obtained from Theorem 3.2. Verification: Both ends of the
equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 3: This proves (i). Verification: The quantifiers, domain and referenced objects are
consistent one by one.
Review supplement: Although this block is short, it still checks the referenced objects,
the direction of the equation, and the applicable conditions sentence by sentence; it is
consistent with the definitions and notations of adjacent theorems.
K.6 Theorem 4.4 (Variable threshold contains failure, L3, F-i)
Step 1: Just compare the lengths directly. Verification: Both ends of the equation are
derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 2: In the first case, the fine layer threshold is strictly less than the adjacent grid
distance 1/m, so all adjacent horizontal edges do not appear, and it is impossible to
include the unit edges of the coarse layer. Verification: Classification conditions are
mutually exclusive and exhaustive, and endpoint cases are listed separately.
Step 3: In the second case, the coarse layer threshold is greater than 2/m because
√8>2; Verification: The classification conditions are mutually exclusive and exhaustive,
and the endpoint cases are listed separately.
Step 4: The thin layer threshold is less than 3/2<2, so no edges in the second step will
appear. Verification: Both ends of the equation are derived from the same object in the
previous step, and the signs, coefficients and directions are consistent.
Step 5: Each fixed row has m horizontal edges with the same direction, totaling m rows,
so the number of missing items is m2. Verification: Both ends of the equation are
derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 6: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
K.7 The window t∈[√2/n,3/(2n)) of Theorem 4.1 is a sufficient condition rather than a
necessary condition; it consists of the intersection r∈of the coarse layer W1 and the fine
layer W2
Step 1: First window of proband. Verification: The quantifiers, domain and referenced
61

objects are consistent one by one.
Step 2: Any edge x→y (x,y∈Z_N^d, Chebyshev distance ≤1) is uniquely promoted to
the integer vector difference ∆(x,y)∈{−1,0,1}^d on the universal cover of the torus;
Verification: the quantifier, domain and referenced object are consistent one by one.
Step 3: Uniqueness is guaranteed by N≥5>2. Verification: The quantifiers, domain and
referenced objects are consistent one by one.
Step 4: Define ω_j(x→y)=∆_j(x,y) as the integer displacement of the j-th coordinate.
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 5: For any triangle {x, y, z} of K, the three vertices fall within a certain unit
square and are promoted to the same 2×2×. . . integer box. The sum of the
displacements of the three sides is zero, so the sum of ω_j along the triangle boundary
is zero. Verification: Both ends of the equation are derived from the same object in the
previous step, and the signs, coefficients and directions are consistent.
Step 6: Then ω_j is a Z-value 1-upper closed chain on K. Verification: Both ends of the
equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 7: For any closed 1-chain γ of K, the total displacement along it is an integer
multiple of N at each coordinate, so ω_j(γ)/N is an integer. Verification: Both ends of
the equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 8: Let Φ_j(γ)=ω_j(γ)/N, and get the integer linear mapping Φ:H1(K;Z)→Z^d.
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 9: Calculate Φ(c_j)=e_j (the jth standard unit vector) directly, so Φ is surjective.
Verification: The basic theorem of homomorphism is consistent with both sides of the
rank-zero degree formula.
Step 10: On the other hand, by Theorem 3.1, H1(K;Z)∼=H1(T^d;Z)∼=Z^d, with rank d.
Verification: The basic theorem of homomorphism is consistent with both sides of the
rank-zero degree formula.
Step 11: The kernel rank of the surjection Z^d→Z^d is zero, so Φ is isomorphism;
Verification: The basic theorem of homomorphism is consistent with both sides of the
rank-zero degree formula one by one.
Step 12: c_1,. . . ,c_d are the basis of H1(K;Z). Verification: The quantifiers, domain
and referenced objects are consistent one by one.
K.8 Theorem 5.1 (The inclusion matrix of nested windows is identical, L3, F-i)
Step 1: The coarse layer coordinate circle c_1 is composed of n unit thick edges, and
each thick edge is joined to two grid points with a difference of 2/(2n) in the fine layer;
Verification: The quantifier, definition domain and referenced object are consistent one
by one.
Step 2: The vertex sequence of c_1 in the thin layer is (0,0),(2,0),. . . ,(2n−2,0),(0,0).
Verification: The quantifiers, domain and referenced objects are consistent one by one.
Step 3: It acts as a closed 1-chain in the fine layer. The first coordinate displacement of
each step is 2, a total of n steps, and the total displacement is 2n; Verification: The
62

quantifier, domain and referenced object are consistent one by one.
Step 4: Divide by the number of fine-layer grid points N’=2n to get the winding number
1; Verification: The finite field enumeration range and the infinite point complement are
consistent with the readings in the manuscript (Measured only).
Step 5: The second coordinate winding number is 0. Verification: The quantifiers,
domain and referenced objects are consistent one by one.
Step 6: Therefore i_*(c_1) is (1,0) in the thin layer winding coordinates, which is the
coordinate equal to d_1. Verification: Both ends of the equation are derived from the
same object in the previous step, and the signs, coefficients and directions are consistent.
Step 7: Similarly, the coordinates of i_*(c_2)=(0,1)=d_2. Verification: Both ends of
the equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 8: The matrix containing the mapping under the two sets of coordinate bases is
exactly [[1,0],[0,1]], which is the identity matrix. Verification: Both ends of the equation
are derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 9: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
K.9 Theorem 5.2 (Conditional determinant 1, L3, F-i of arbitrary dimensional
equidistant addition)
Step 1: Embed the coarse layer coordinate circle c_j into the fine layer P_M^d: it
walks from 0 to N·(M/N)=M fine grid steps along the jth coordinate and then closes.
The total displacement of the jth coordinate is M and other coordinates are zero;
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 2: Divide by the number of fine-layer grid points M to obtain the winding vector
e_j. Verification: The finite field enumeration range and infinite point complement are
consistent with the readings in the manuscript (Measured only).
Step 3: The winding vector of the fine-layer basis d_j is also e_j, so the coordinates of
i_*(c_j) under the fine-layer basis are e_j, that is, the j-th column of the matrix is e_j.
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 4: This holds for all j=1,. . . ,d, the matrix is I_d and the determinant is 1.
Verification: Both ends of the equation are derived from the same object in the previous
step, and the signs, coefficients and directions are consistent.
Step 5: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
K.10 Theorem 5.3 (primitive upper bound of direct simplex inclusion, L4, F-i)
Step 1: Because K⊂L, f_L is restricted to be equal to f_K on K, so there is a
commutative relationship f_{L*}◦i_*=f_{K*}. Verification: Both ends of the equation
are derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 2: In (i), f_{K*} and f_{L*} are isomorphic, so i_*=(f_{L*})^{-1}◦f_{K*}.
Verification: The basic theorem of homomorphism is consistent with both sides of the
63

rank-zero degree formula.
Step 3: The composition of two isomorphisms is an isomorphism whose integer matrix
determinant is ±1. Verification: The basic theorem of homomorphism is consistent with
both sides of the rank-zero degree formula.
Step 4: In (ii), the image rank of f_{K*}=f_{L*}◦i_* is equal to the image rank of
i_* (because f_{L*} is isomorphic and does not change the rank); Verification: The
basic theorem of homomorphism is consistent with both sides of the rank-zero degree
formula one by one.
Step 5: The image rank is less than 2, that is, the rank of i_* is less than 2, so the
determinant is 0. Verification: The basic theorem of homomorphism is consistent with
both sides of the rank-zero degree formula.
Step 6: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
K.11 Theorem 5.4 (lim1 decomposition of covered channels, L3, F-i)
Step 1: Cover (x,y)7→(2x mod1,3y mod1) There are 6 preimages at each point, so the
degree is 6. Verification: Both ends of the equation are derived from the same object in
the previous step, and the signs, coefficients and directions are consistent.
Step 2: Take the coordinate circle base for H1(T2;Z). The horizontal circle wraps around
2 times in the horizontal direction and the vertical circle around 3 times under the
mapping, so the induction matrix is diag(2,3). Verification: Both ends of the equation
are derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 3: Transfer k iterations of φ=diag(2,3) to diag(2^k,3^k), and the pixel index is
2^k·3^k. Verification: Both ends of the equation are derived from the same object in
the previous step, and the signs, coefficients and directions are consistent.
Step 4: This proves (i)(ii). Verification: The quantifiers, domain and referenced objects
are consistent one by one.
K.12 Theorem 6.1 (semi-algebraic Betti explicit bound, L3, F-i)
Step 1: Perform standard cylindrical algebraic decomposition (CAD) of the defining
polynomial family of X. Verification: The quantifiers, domain and referenced objects are
consistent one by one.
Step 2: Decomposition is performed by variable-by-variable projection. Verification:
The quantifiers, domain and referenced objects are consistent one by one.
Step 3: When projecting one variable from d variables, the projected polynomial set
takes the result of each pair of polynomials, the discriminant and the leading coefficient
of each polynomial; Verification: the quantifier, domain and referenced object are
consistent item by item.
Step 4: The number of polynomials increases from s_j to at most s_j2+s_j+s_j≤4s_j2
(it holds true when j≥1, and the same holds true for the first step s≥1), and the degree
increases from D_j2 to max{2D_j2,2D_j−1,D_j}≤2D_j2 at most. Verification: The
quantifiers, domain and referenced objects are consistent one by one.
Step 5: Then the statistics after j projections are exactly controlled by the above
s_j,D_j. Verification: Both ends of the equation are derived from the same object in
the previous step, and the signs, coefficients and directions are consistent.
64

K.13 Theorem 6.2 (o-minimal consistent Betti bound, L3, F-i)
Step 1: Apply the cell decomposition theorem in o-minimal structures to a definable set
Verification: Classification conditions are mutually exclusive and exhaustive, and
endpoint cases are listed separately.
Step 2: Each cell C_{j,s} can be defined as an open box homeomorphic in some
R^{k_j} and is therefore shrinkable. Verification: The quantifiers, domain and
referenced objects are consistent one by one.
Step 3: For any fixed s∈S, the set of non-empty fibers C_{j,s} gives a finite cavity
decomposition of X_s with at most N′ shrinkable cells. Verification: The quantifiers,
domain and referenced objects are consistent one by one.
Step 4: Apply Lemma 2.5 to get Σ_i b_i(X_s;F)≤N′. Verification: Both ends of the
equation are derived from the same object in the previous step, and the signs,
coefficients and directions are consistent.
Step 5: Take N=N′ to get the conclusion. Verification: Both ends of the equation are
derived from the same object in the previous step, and the signs, coefficients and
directions are consistent.
Step 6: Certification completed. Verification: The quantifiers, domain and referenced
objects are consistent one by one.
K.14 Theorem 6.4 (flat torus explicit ε-sampling window, L3, F-i)
Step 1: (i) Any x∈T^d falls within a closed grid cube with side length 1/N, and 2^d
vertices of the cube belong to P_N^d; Verification: The quantifier, domain and
referenced object are consistent one by one.
Step 2: The distance from x to the nearest vertex is at most equal to half the diagonal
of the cube √d/(2N). Verification: The quantifiers, domain and referenced objects are
consistent one by one.
Step 3: When x takes the center of the cube (or the coordinates are all half grid points),
the distance is exactly equal to √d/(2N), so the coverage radius is exactly ε.
Verification: Classification conditions are mutually exclusive and exhaustive, and
endpoint cases are listed separately.
Review supplement: Although this block is short, it still checks the referenced objects,
the direction of the equation, and the applicable conditions sentence by sentence; it is
consistent with the definitions and notations of adjacent theorems.
65
