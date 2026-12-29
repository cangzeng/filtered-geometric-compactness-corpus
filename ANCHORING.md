# ANCHORING.md — citation format for filtered-geometric-compactness-corpus

This repository is citation material for `cangzeng/agent-math-ledger`. A register row cites
INTO this corpus; this corpus never points back. Status always lives in the register
(VERIFIED / FALSIFIED / SUSPENDED).

## Citation shape

```text
filtered-geometric-compactness-corpus/QUESTIONS.md@<40-hex-commit-sha>:"Q1"
```

The PDF is the authoritative source. `QUESTIONS.md` is the mined locator. Any extracted
text is for localization only.

Volume-level strengthening:

```text
filtered-geometric-compactness-corpus/attachments/<volume file>@<40-hex-commit-sha>:"<quote-prefix>"
```

Adding a volume-level anchor is allowed; silently dropping the question anchor is not.

## Cross-volume anchors

Anchors that cross volumes MUST carry the volume letter in the locator, e.g.:

```text
A:Statement-8.4.3
B:Programme-7.3
B2:Conjecture-6.9
B3:Prob-uncovered
C:Registration-8.3
D:Residual-Question-2
D2:Prob-suff
E:Debt-D01
E:Open-Ledger-1
F:D-1
F:D-3
G:G-1
```

Text-track anchors into `attachments/text/FG-F.md` or `FG-G.md` carry the same
volume letter and a verbatim quote prefix that occurs in both the PDF and the text
track, e.g. `FG-F.md@<commit>:"D-3 (bidegree expansion class and splitting)."`.

A bare `Q1` or `Programme-7.3` is ambiguous across the series and is rejected as an anchor.

## Discipline

- Readings are registered, never promoted.
- "Not detected" is never written as "nonexistent".
- A receipt closes a cell; it does not settle the surrounding paper.
- The volume's own claim ceilings are carried into every row's `translation_debt` or alignment layer.

## Known weakness, stated

An anchor into `QUESTIONS.md` proves the question is filed here. It does not prove the
question is the volume's own open item; that claim rests on the mining pass and is recorded
as `translation_debt` in each row. The PDF is attached by file and sha256, not by page:
the quote-prefix is the locator.
