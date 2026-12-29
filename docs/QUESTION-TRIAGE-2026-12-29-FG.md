# Question triage — volumes F and G (2026-12-29)

## Explicit items mined

| item | where | disposition |
|---|---|---|
| F:D-1 | F Appendix D | merged into the existing non-diagonal complete-classification thread (`QUESTIONS.md` Q13/Q20; `ROW-2026-0168`) — no new row |
| F:D-2 | F Appendix D | same question as Q23 / `ROW-2026-0169` (B3 Problem 7.5, Π₂-completeness); F Theorem 8.1 advances the negative side, no new row |
| F:D-3 | F Appendix D | new Q24 — math ledger `ROW-2026-0501` |
| F:D-4 | F Appendix D | new Q25 — math ledger `ROW-2026-0502` |
| F:D-5 | F Appendix D | interface list to G only, not a separate open problem |
| G:G-1 | G §7.3 | new Q26 — math ledger `ROW-2026-0503` |
| G:G-2 | G §7.3 | new Q27 — math ledger `ROW-2026-0504` |
| G:G-3 | G §7.3 | new Q28 — math ledger `ROW-2026-0505` |
| G:G-4 | G §7.3 | new Q29 — math ledger `ROW-2026-0506` |

F Appendix F and G Appendix F are follow-up suggestions/checklists, not items the
volumes register as open problems; they are not promoted. The G boundary sentence on
degree >1 and det >1 realizability is not a new explicit item; it overlaps Q19 /
`ROW-2026-0167` and is recorded under "status changes" below.

## Dedupe check against the three ledgers

Math ledger at `d52650b6d6622f8948b239b3bcb495fd12427e31` has 458 rows, maximum
`ROW-2026-0500`, including 21 rows of this series (`ROW-2026-0166..0170`,
`ROW-2026-0205..0207`, `0209`, `0211`, `0212`, `0214..0216`, `0236..0242`). Physics
ledger at `3378bbefe88584adbf13a6fcbccaf7b9738a6c3f` and falsification ledger at
`ab56fc69460b8a91154b0a02efd4e052d9fa48b3` contain 0 rows of this series. A
keyword sweep across the three repositories (bidegree, Milnor, free rank, Vietoris,
Rips, torus, o-minimal, semi-Pfaffian, non-split, filtered, lim1) found no other row
with the same proposition.

## Ledger split: math 6, physics 0, falsification 0

All eight explicit items are pure mathematics: structural classification, algorithmic
decidability, or exact finite-complex computation. They carry no unreleased
observation, no physical measurement direction, and no calibrated tolerance, so none
qualifies for the physics ledger; none targets a registered falsifiable physical or
statistical claim, so none qualifies for the falsification ledger. Six new math rows
are opened (Q24..Q29), all at registration maturity (open, no command, no pinned
output, `material_debt: true`, `certificate_status: SUSPENDED`). No row claims
ADMISSIBLE or runnable.

## Why six, not eight

- **F:D-1** asks for a complete isomorphism classification of non-split, non-general
  full-rank filtered quotients and a complete invariant of filtered quotients. Q13 and
  Q20 already register the same cut: there is no complete invariant of the general
  non-diagonal tower beyond the image-rank bound. Registering F:D-1 again would be a
  duplicate reward line without a new denominator. It is recorded here as an
  extension-of-same-cut reference only.
- **F:D-2** is the Π₂-completeness half of the B3 uncovered-region question (Q23,
  `ROW-2026-0169`). F Theorem 8.1 proves undecidability and Σ₁-hardness on the
  structural family, leaving Π₂-completeness open. The row remains one line; its
  status is annotated here, not rewritten in place.
- **G:G-3** is related to Q21 / `ROW-2026-0170` but is a different cut: Q21 asks for a
  general effective Betti bound (forward construction); G:G-3 asks whether uniform
  Betti bounds imply effective cell-decomposition complexity on an o-minimal structure
  (reverse implication). It is opened as its own row and cross-referenced in the cell.

## Status changes on older questions (recorded, old rows untouched)

| older item | change | reading |
|---|---|---|
| Q17 / `ROW-2026-0241` (D2:Prob-suff) | F Theorem 3.1: explicit counterexample with `A_n = Z₂`, `φ_n = diag(1,0)`, index ∞ and `lim¹ = 0` | literal "unbounded index ⇒ lim1 ≠ 0" statement refuted; the finite-exponent reading is preserved by F Corollary 4.2 / Theorem 4.1 |
| Q18 / `ROW-2026-0212` (D2:Prob-2d) | G Theorem 4.1: two-dimensional nested window | answered positively for the established two-window construction |
| Q19 / `ROW-2026-0167` (D2:Prob-det) | G Theorem 5.3: ambient degree 1 straight-simplex inclusions force det ∈ {0,±1}; G Theorem 5.4: diag(2,3) realized by a covering channel, not a geometric inclusion | det >1 straight-simplex case closed; general degree >1 inclusion realizability remains open and overlaps the existing row; no new row |
| Q23 / `ROW-2026-0169` (B3:Prob-uncovered) | F Theorem 8.1: undecidable and Σ₁-hard on the structural family | decision status half-answered; Π₂-completeness remains open (= F:D-2) |

## Lower-bound status and restart conditions

These six entries are open objects, not runnable commands. For each, the cell names
the missing slot: Q24 needs a splitting theorem or a non-splitting witness plus a
higher-dimensional `lim²` example; Q25 needs a `G(s)`-type coordinate model or a
no-go; Q26 needs a full segmentation criterion or a proved `r ∈ [3,N/2)` criterion;
Q27 needs an explicit `d≥3` pair or a no-go; Q28 needs a reverse-implication proof for
a named structure or a counterexample; Q29 needs matching-order upper/lower bounds
with locked constants. None has a registered pinned command or expected output.