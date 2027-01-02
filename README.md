# The *Life of Christ Research Project* — A Critical Digital Edition

A LaTeX-typeset **critical digital edition** of Fred Veltman's 1988 *Life of Christ
Research Project* (LOCRP) — the study commissioned by the Seventh-day Adventist Church
that analysed, sentence by sentence, how Ellen G. White composed *The Desire of Ages*
(1898) from earlier lives of Christ and devotional sources.

This repository is a **book, not a software project**. The "code" is the scholarly
apparatus: custom LaTeX macros that render the source-by-source colour-coded comparisons,
the dependency-strength statistics, and the documentary facsimiles. The text is a faithful,
verbatim transcription rebuilt from the scanned original
(`1988_veltman_lifeOfChristResearchProject.pdf`) and from the per-chapter standalone PDFs
published on [documents.adventistarchives.org](https://documents.adventistarchives.org/Resources/LOCRP/).

The finished PDF is ~1,270 pages.

## What's in the book

- **Front matter & report chapters** — Preface, Introduction Parts A & B, then the
  analysed *Desire of Ages* chapters (numbered by their DA *report* number: 3, 10, 13, 14,
  24, 37, 39, 46, 53, 56, 72, 75, 76, 83, 84), each with its verse-by-verse apparatus,
  analysis essay, summary, and dependency-matrix figures.
- **Summary & Conclusions** — the report's concluding division with its summary charts and
  general statistics.
- **Appendices A–E** — DA sentence evaluations, pre-DA text evaluations, literary-source
  tables, documentary evidence (EGW letters/manuscripts with facsimile images), and
  biographical sketches of the major source authors.
- **Works Reviewed** and the **General Selected Bibliography** — the report's own
  back-matter source lists, transcribed verbatim.

## Software needed to compile

- A **TeX distribution** with `pdflatex` — any recent
  [TeX Live](https://www.tug.org/texlive/) (2018 or later), [MiKTeX](https://miktex.org/),
  or MacTeX. A *full* installation is recommended; otherwise install the packages below on
  demand.
- No other toolchain is required — **there is no BibTeX/Biber step** and no external build
  system or Makefile. Everything is plain `\input` files compiled by `pdflatex`.

### LaTeX packages used

All are standard and ship with a full TeX Live / MiKTeX install:

`babel`, `booktabs`, `longtable`, `amsthm`, `xspace`, `xcolor`, `colortbl`, `pdflscape`,
`pgfplots` (with `tikz`/`pgf`), `soul`, `graphicx`, `hyperref`.

The document class is `book` (`letterpaper`, 10pt, one-sided).

## How to build the PDF

Run `pdflatex` **from the repository root** (all `\input` and `\includegraphics` paths
resolve relative to it, not to the file issuing them). Run it **three times** so the table
of contents and all cross-references resolve:

```bash
pdflatex -interaction=nonstopmode -halt-on-error veltman.tex
pdflatex -interaction=nonstopmode -halt-on-error veltman.tex
pdflatex -interaction=nonstopmode -halt-on-error veltman.tex
```

The result is `veltman.pdf`.

### Verifying a clean build

After a build, these should all report `0`:

```bash
grep -icE 'undefined (reference|citation)|multiply.defined' veltman.log   # cross-refs OK
grep -icE '^! |LaTeX Error' veltman.log                                   # no errors
grep -icE 'File .* not found|Cannot determine size' veltman.log           # no missing figures
grep -E 'Output written' veltman.log                                      # page count
```

## Repository layout

- `veltman.tex` — the master document: its preamble defines the entire apparatus
  (colour-coded source highlighters, dependency badges, statistics meters); its body is a
  sequence of `\input` lines in reading order.
- `chN/` — one folder per analysed report chapter (wrapper + apparatus / analysis /
  summary / figures parts).
- `appendix_a/` … `appendix_e/` — the back-matter appendices (Appendix D also holds its
  facsimile images under `appendix_d/figures/`).
- `sumcon.tex`, `works_reviewed.tex`, `bibliography.tex` — the concluding and
  source-list divisions.
- `1988_veltman_lifeOfChristResearchProject.pdf` — the scanned original, for reference
  (not used by the build).

A more detailed architecture and editorial-conventions guide for contributors lives in
`CLAUDE.md`.

## Editorial conventions

Transcription is **verbatim**: original spelling and typographical errors in the source
documents are preserved (EGW source text is marked `[sic]`; Veltman's own apparatus keeps
its typos unmarked). Editorial insertions appear in `[brackets]`. The aim throughout is
fidelity to the documentary record rather than correction.
