# filtered-geometric-compactness-corpus — 滤链几何紧性系列语料仓 / Corpus and anchor material

**导航框 / Navigation frame**: this repository is CITATION MATERIAL for the
[agent-math-ledger](https://github.com/cangzeng/agent-math-ledger) register, not a
claim board. Every claim's status lives in the register
(VERIFIED / FALSIFIED / SUSPENDED). One-way dependency: register rows cite INTO this
corpus (`attachments/<file>@<commit-sha>:"<quote-prefix>"`); this corpus never points back.

**收录 / Contents**: the Filtered Geometric Compactness series, volumes
A, B, B2, B3, C, D, D2, E (Zhou Changzheng, Zhou Ziqing; English typeset; each
volume's own remark notes DeepSeek-assisted translation, modeling and literature
review). The eight PDFs are in `attachments/`, byte-for-byte copies of the files under
`F:\投稿\101\物理\555\1110滤链几何紧性D-R-F             open questions 搞了， 仓库没有            研究员没有`;
each attachment's sha256 is recorded in `MANIFEST.txt`, and each published volume's
Zenodo DOI is recorded in `DOIS.json`. Local PDFs match the Zenodo published
attachments by size and md5.

## What is here

| file | what it is |
|---|---|
| `QUESTIONS.md` | twenty-three open items lifted from the volumes' own Open Problems / Debt / Residual sections, in three tiers |
| `AGENT-FACING.md` | the same twenty-three as receipt cells FC-01..FC-23: input / operation / output / verifier / failure branch / weight |
| `ANCHORING.md` | the citation format rows use to point at this repository |
| `MANIFEST.txt` | sha256 of the eight attached PDFs |
| `DOIS.json` | Zenodo DOI per published volume, with attachment hash anchors and the retained Chinese-draft hash mirror |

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
  classes. The uncovered region's decision status is open; in rank one the condition
  is Σ₂ and is not Π₂-complete.
- **C**'s tameness supplies layerwise finiteness (F1), not a uniform torsion-order
  bound. The computable criterion decides whether stabilisation occurs, not when.
  Its three open problems are registered only.
- **D**'s five residual questions each carry a dependency premise and a restart
  condition; Residual Question 2 is independent of the D1 premise. No complete
  invariant is known for the general non-diagonal case.
- **D2**'s vanishing criterion is closed in rank one; the higher-rank sufficiency,
  the two-dimensional nesting window, and the determinant >1 question are open. The
  one-dimensional inclusion nesting is impossible.
- **E**'s nine theorems come with three pending machine-check debts (D01–D03) and
  three residual open ledgers (OL1–OL3). The general o-minimal uniform bound is
  established only for subclasses; the general existence has no machine certificate.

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
`B3:Q1`, `C:Q1`, `D:RQ1`, `D2:Q1`, `E:OL1`.
