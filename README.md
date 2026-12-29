# filtered-geometric-compactness-corpus — 滤链几何紧性系列语料仓 / Corpus and anchor material

**导航框 / Navigation frame**: this repository is CITATION MATERIAL for the
[agent-math-ledger](https://github.com/cangzeng/agent-math-ledger) register, not a
claim board. Every claim's status lives in the register
(VERIFIED / FALSIFIED / SUSPENDED). One-way dependency: register rows cite INTO this
corpus (`attachments/<file>@<commit-sha>:"<quote-prefix>"`); this corpus never points back.

**收录 / Contents**: the Filtered Geometric Compactness series, volumes
A, B, B2, B3, C, D, D2, E, F, G (Zhou Changzheng, Zhou Ziqing; English typeset; each
volume's own remark notes DeepSeek-assisted translation, modeling and literature
review). The ten PDFs are in `attachments/`, byte-for-byte copies of the files under
the series source folders; each attachment's sha256 is recorded in `MANIFEST.txt`, and
each published volume's Zenodo DOI is recorded in `DOIS.json`. Local PDFs match the
Zenodo published attachments by size and md5. Volumes F and G were added on 2026-12-29
with their text tracks `FG-F.md` and `FG-G.md`.

## What is here

| file | what it is |
|---|---|
| `QUESTIONS.md` | twenty-nine open items lifted from the volumes' own Open Problems / Debt / Residual sections, in three tiers plus the 2026-12-29 F/G addendum |
| `AGENT-FACING.md` | the same twenty-nine as receipt cells FC-01..FC-29: input / operation / output / verifier / failure branch / weight |
| `ANCHORING.md` | the citation format rows use to point at this repository |
| `MANIFEST.txt` | sha256 of the ten attached PDFs and ten text tracks |
| `DOIS.json` | Zenodo DOI per published volume, with attachment hash anchors and the retained Chinese-draft hash mirror |
| `docs/` | intake and question-triage records for the 2026-12-29 F/G update |

The register already holds five mined cells from this series as
`ROW-2026-0166..0170` (FGC-LIM1-01..05), anchored to `DOIS.json`. Further mined
cells are attached as intake proceeds.

## The series' own honesty, preserved

The series is written as a **conditional channel**, not an unconditional theorem set.
Its own claim ceilings are carried into this corpus without promotion:

- **A** distinguishes the forward implication only; the converse is outside scope.
  Finite length ⇒ ML is classical; the new contribution is the depth–quotient
  equivalence characterisation. A dimension bound alone is insufficient: a
  torsion-order bound is also required.
- **B**'s four-way equivalence holds only for rank-one finitely generated circle
  towers. The higher-rank equivalence, the sampling-tower existence question, and the
  mixed-tower complete invariant are Programmes 7.4 / 7.3 / 7.6, not proved results.
- **B2**'s isomorphism criterion (prime set) is closed for rank-one towers.
  Conjecture 6.9 for a general integer matrix is unproved; the torsion /
  torsion-free splitting has no canonical section.
- **B3**'s three criteria cover the full-rank, eventually periodic, and rank-one
  classes. Volume F Theorem 8.1 proves the uncovered region undecidable and Σ₁-hard on
  its structural family; Π₂-completeness of the region remains open (F:D-2). In rank
  one the condition is Σ₂ and is not Π₂-complete.
- **C**'s tameness supplies layerwise finiteness (F1), not a uniform torsion-order
  bound. The computable criterion decides whether stabilisation occurs, not when.
  Its three open problems are registered only.
- **D**'s five residual questions each carry a dependency premise and a restart
  condition; Residual Question 2 is independent of the D1 premise. No complete
  invariant is known for the general non-diagonal case.
- **D2**'s vanishing criterion is closed in rank one. Volume F gives a literal
  counterexample to D2 §8.10 Question 1 when rank reduction is allowed and the index
  takes the extended value ∞ (Theorem 3.1), while the finite-exponent reading is
  preserved by Corollary 4.2. Volume G answers the two-dimensional nesting window
  positively (Theorem 4.1), proves determinant ∈ {0,±1} for straight-simplex
  inclusions of ambient degree 1 (Theorem 5.3), and realises diag(2,3) only by a
  covering channel (Theorem 5.4); the one-dimensional inclusion nesting is impossible.
- **E**'s nine theorems come with three pending machine-check debts (D01–D03) and
  three residual open ledgers (OL1–OL3). The general o-minimal uniform bound is
  established only for subclasses; the general existence has no machine certificate.
- **F** proves the stable-image reduction and stable determinant criterion (Theorems
  5.1–5.2), the split-filter canonical form and classification of G(s) (Theorems
  6.1–6.2), resolves the E/B2 cokernel conflict on the B2 side (Theorem 6.3), and proves
  the B3 uncovered region undecidable and Σ₁-hard on its structural family (Theorem
  8.1). Its Appendix D leaves D-1 (non-split full-rank filtered complete classification),
  D-2 (Π₂-completeness), D-3 (bidegree expansion/splitting), D-4 (group type for
  unbounded free rank) open; D-5 only records interfaces to volume G.
- **G** proves the high-dimensional Chebyshev window (Theorem 3.1), the
  two-dimensional second window (Theorem 3.2), the two-dimensional nested window
  (Theorem 4.1), the inclusion-matrix unitarity and degree-1 determinantal bound
  (Theorems 5.1–5.3), the covering-channel diag(2,3) realisation (Theorem 5.4), and
  semi-algebraic/o-minimal Betti bounds (Theorems 6.1–6.4). Its §7.3 leaves G-1
  (full-scale homotopy classification), G-2 (d ≥ 3 nontrivial nesting), G-3 (o-minimal
  efficient reverse direction), G-4 (optimal constants and semi-Pfaffian exponents)
  open.

This corpus therefore registers **questions and anchors**, not settlements. A receipt
closes a cell in the register; it does not turn the surrounding paper into a theorem.

## What is deliberately not here

- **Any claim that a listed open problem has been solved.**
- **Page-number anchors.** The PDFs are attached by file and sha256; page numbers can shift.
- **A second copy of the register's status.** Status always lives in `agent-math-ledger`.
- **The Chinese working drafts.** Their sha256 is retained in `DOIS.json` only as a
  hash anchor; the vendored attachments are the English typeset PDFs.

## Citation

See `ANCHORING.md`. Short form:

```text
filtered-geometric-compactness-corpus/QUESTIONS.md@<40-hex-commit-sha>:"Q1"
```

Cross-volume references carry the volume letter: `A:Q1`, `B:Q1`, `B2:Q1`,
`B3:Q1`, `C:Q1`, `D:RQ1`, `D2:Q1`, `E:OL1`, `F:D-3`, `G:G-1`.

The 2026-12-29 update (volumes F, G) mines eight explicitly registered open items.
Six are entered as Q24..Q29; `F:D-1` is merged into the existing non-diagonal
complete-classification thread (Q13/Q20) and `F:D-2` remains the Π₂-completeness
residue of Q23. See `docs/QUESTION-TRIAGE-2026-12-29-FG.md` for the dedupe and
closure record.
