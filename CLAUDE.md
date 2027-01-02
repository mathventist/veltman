# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A LaTeX **critical digital edition** of Fred Veltman's 1988 *Life of Christ
Research Project* (LOCRP) — the study that analysed how Ellen G. White composed *The
Desire of Ages* (DA) from earlier sources. This repo is a typeset book, not software: the
"code" is the scholarly apparatus (custom macros) that renders sentence-by-sentence source
comparisons, dependency statistics, and documentary facsimiles. The scanned original is
`1988_veltman_lifeOfChristResearchProject.pdf`; transcriptions are rebuilt faithfully from
that and from the per-chapter standalone PDFs on documents.adventistarchives.org.

## Build

```bash
pdflatex -interaction=nonstopmode -halt-on-error veltman.tex   # run ×3 for TOC/cross-refs
```

A full build is just three `pdflatex` passes (the third resolves the TOC/cross-refs).
**There is no BibTeX step** — the abandoned `\cite`/`bib.bib` apparatus was removed on
2027-01-01; every book reference is now a plain page-bottom `\footnote{<verbatim citation>}`
transcribed from the source PDFs (so do NOT re-add `\cite`, `\bibliography*`, or `bib.bib`).
`pdflatex` must run from the repo root — all `\input` and `\includegraphics` paths resolve
relative to it, not to the file issuing them.

### Verify a build is clean (do this after every change)

```bash
grep -icE 'undefined (reference|citation)|multiply.defined' veltman.log   # want 0
grep -icE '^! |LaTeX Error' veltman.log                                   # want 0
grep -icE 'File .* not found|Cannot determine size' veltman.log           # want 0 (missing figures)
grep -E 'Output written' veltman.log                                      # page count
```

When a change is meant to be **content-preserving** (refactors, file splits), the build is
reproducible, so comparing the `Output written on veltman.pdf (… bytes)` line before and after
is a quick check — an identical byte count proves the output is unchanged. This holds for pure
relocations (e.g. the appendix folder split), but **splitting one file into several `\input`ed
files shifts the PDF by a few bytes** (benign EOF spacing); for those, verify at the source
level by diffing the reassembled pieces against the original instead.

## Architecture

`veltman.tex` is the master `book`-class document. Its preamble defines the entire
apparatus; the body is just `\input{…}` lines in reading order:

- **Front matter / report chapters:** `preface.tex`, `intro_a.tex`, `intro_b.tex`, then the
  analysed chapters `ch3`, `ch10`, `ch13`, … `ch84` (filenames/numbers use the **DA report
  chapter number**, not the book edition's). **Every report chapter is a folder** `chN/` with a
  wrapper plus three role-based parts (same shape as the appendices):
  - `chN/chN.tex` — the **wrapper**: `\chapter[…]{…}\label{ch:daN}`, the block of `\let`
    source-siglum aliases (e.g. `\let\haL\Al \let\haD\Ab` → Hanna = blue slot A) mapping this
    chapter's sources onto the generic colour slots, and the legend box — then `\input`s the
    parts. The aliases and legend **must stay in the wrapper**: the parts call `\haD` etc., and
    the wrapper is input before them.
  - `chN/apparatus.tex` — the verse-by-verse `\da`/`preDA` body (the bulk). This part also
    absorbs any leading "Pre-DA Writings" section and any mid-body re-aliasing `\let` block
    (e.g. ch13 re-assigns source colours partway through).
  - `chN/analysis.tex` — the `\section*{Analysis}` essay and its subsections.
  - `chN/summary.tex` — the Summary (a top-level `\section*` in some chapters, a `\subsection*`
    under Analysis in others; it's split into its own file either way).
  - (A former `chN/figures.tex` part — a `\section*{… Figures}` of inline tikz/pgfplots
    dependency matrices — once existed in every chapter but the **Figures sections were removed
    from the edition**; those files are deleted and no wrapper `\input`s them any more.)
  - **Adding/splitting a chapter:** cut only at `\section*`/`\subsection*` seams so no
    `preDA`/`preDAx` cluster spans two files; `cNdaM`/`cNms51sK` labels are global so appendix
    cross-refs survive. A chapter split shifts the PDF by a few bytes (benign `\input`-boundary
    spacing, swallowed in vertical mode), so verify faithfulness by **diffing the concatenated
    parts against the pre-split file** (`diff <(cat chN/apparatus.tex chN/analysis.tex
    chN/summary.tex) <original lines from the apparatus start>`), not by byte
    count.
- **`sumcon.tex`:** the Summary & Conclusions division (edition Ch. 18).
- **Back matter after `\appendix`:** each appendix is a **folder** `appendix_X/` containing a
  wrapper `appendix_X/appendix_X.tex` (`\chapter{…}` + cover/intro, then one
  `\input{appendix_X/chN.tex}` per analysed chapter) and per-chapter files `appendix_X/chN.tex`.
  - `appendix_a/` — DA Sentence Evaluations; `appendix_b/` — Pre-DA Text Evaluations;
    `appendix_c/` — Pre-DA Literary Sources (14 chapters: no ch56). Each `chN.tex` is a single
    `\section{Chapter~N}` of longtables and uses only the preamble apparatus (defines no macros).
  - `appendix_d/` — Documentary Evidence; same folder shape but its wrapper also holds Appendix-D-
    only macros and it has a `figures/` subfolder — see below.
  - **Adding a chapter to any appendix:** create `appendix_X/chNN.tex` and add an
    `\input{appendix_X/chNN.tex}` line to that appendix's wrapper.
- **`bibliography.tex`:** the final division, `\input` last (after `appendix_e`). The report's
  verbatim *General Selected Bibliography* — an unnumbered `\chapter*{General Selected
  Bibliography}` (+ `\addcontentsline` + `\markboth`) holding a local `\bibent{}` hanging-indent
  macro, one `\bibent{…}` per source. It is **not** BibTeX; add/edit entries by hand, book and
  periodical titles in `\emph{}`, and preserve the typescript's own typos (no `[sic]`).

### The source-comparison apparatus (preamble of `veltman.tex`)

This is the heart of the edition and must be understood before editing any chapter:

- **Colour slots A–G, O, Z** each have three shades (`srcXbg`/`srcXmd`/`srcXdk`). A slot is
  *generic*; each chapter's legend maps it to that chapter's actual source (e.g. Ch. 3:
  A=Thayer, B=Kennedy, C=Harris). Z is always the Bible; O is misc one-off sources.
- **Highlighters:** `\Al`/`\Ab` … `\Zl`/`\Zb` wrap spans — `…l` = light tint (reused /
  paraphrased), `…b` = medium tint + bold (verbatim). (Built on `soul`'s `\hl`.)
- **`\da{label}{badge}`** starts a DA sentence: left label like `DA1/31`, right a dependency
  badge. **`\dasrc{colour}{text}`**, `\dasrctext`, `\danote` render the indented source
  lines beneath it. **`preDA` / `preDAx`** environments wrap clusters of Ellen White's
  earlier writings presented as subordinate evidence.
- **`\depbar{0..7}`** draws the fixed-width dependency-strength meter used in appendix tables.
- Sentence anchors are `\phantomsection\label{cNdaM}` (chapter N, DA sentence M); appendix
  tables `\hyperref` back to these, so labels are global across the whole document.

### Appendix D (`appendix_d/`) — documentary exhibits

Reproduces the actual documents (EGW letters/manuscripts/articles + facsimiles), a different
kind of appendix from A/B/C. **Layout to follow when adding chapters:**

- `appendix_d/appendix_d.tex` is the **wrapper**: `\chapter{Documentary Evidence}` + intro +
  the Table of Contents + **all shared Appendix-D macros** (`\dline`/`\dgrp`/`\dpend` for the
  TOC; `\sn` superscript sentence numbers; the facsimile/typescript helpers `\apxdfacs`,
  `\apxdtype`, `\dbfolio`, `\dbtwo`, `\msfacs`, `\mstype`), then one `\input{appendix_d/chN.tex}`.
- Per-chapter files `appendix_d/ch3.tex`, `ch13.tex`, `ch14.tex` hold only that chapter's
  exhibits (each starts with `\section{DA Chapter~N}`); they define **no macros**. Add a new
  chapter as `appendix_d/chNN.tex` plus an `\input` line in the wrapper.
- Facsimile images live in `appendix_d/figures/`. Crops are made with `pdftoppm` and cited
  with full paths from the repo root (`appendix_d/figures/X.png`); save new crops there.
- The Appendix-D TOC lists every planned document; a not-yet-typeset entry shows an en-dash
  placeholder (`\dpend`), promoted to a live `\pageref{…}` once its section exists.

## Conventions specific to this edition

- **Fidelity over correctness.** Transcribe EGW typescripts/holographs verbatim, preserving
  original spelling/grammar errors followed by `[sic]`; editorial insertions go in
  `[brackets]`, scripture references in brackets, crossed-out text noted inline. Do not
  "fix" the source text.
- **OCR sweep.** Transcriptions pulled from scanned PDFs carry OCR artifacts (e.g. `o`→`c`);
  run an `aspell` pass over new/changed chapter text before considering it done.
- **DA report number vs edition number.** Chapter filenames and `Chapter~N` section titles
  use the DA *report* number, not the book edition's chapter number — don't conflate them.
- **Division numbering & titles** (set up in the `veltman.tex` preamble, after `hyperref`,
  inside `\makeatletter…\makeatother`):
  - Divisions keep book class's **default arabic** chapter numbering: **1** Intro A, **2** Intro
    B, **3** Chapter 3 … **17** Chapter 84, **18** Summary and Conclusions; `\appendix` then
    numbers the appendices A,B,C,D. (A Roman-numeral scheme was tried and reverted — the wide
    numerals collided in the TOC and read poorly, so `\thechapter` is left at its default.)
  - `\renewcommand{\@chapapp}{}` drops book class's leading "Chapter" word so a chapter head
    reads just the number "7" (not "Chapter 7") and doesn't double with the title's "Chapter 24".
    `\appendix` resets `\@chapapp` to "Appendix", so the appendices still read "Appendix A".
  - `\renewcommand{\chaptermark}[1]{\markright{\MakeUppercase{#1}}}` — the running head is the
    uppercased division title; no per-section `\markboth` anywhere (removed), so every page of a
    chapter shows that one running head. **Do not re-add section-level `\markboth`.**
  - **Each analysed report chapter's wrapper** titles the chapter `\chapter[Chapter N ---
    <Title>]{Chapter N --- ``<Title>''}` (report number N; `<Title>` keeps its quotes where it
    has them). TOC then reads e.g. "7 Chapter 24 --- ``Is Not This the Carpenter's Son?''".
    Intro A/B and Summary & Conclusions keep plain titles (→ "1 Introduction - Part A", etc.).
- **Standardized section headings** (every analysed chapter follows these exact forms):
  - Apparatus heading: `\section*{The \emph{Desire of Ages} --- Chapter~N}` (report number); it
    has **no** `\addcontentsline` and **no** `\markboth` (it is the chapter body, not a TOC item).
  - Each back-matter division is a top-level `\section*{Analysis}` / `{Summary}`
    immediately followed by only `\addcontentsline{toc}{section}{Analysis}` (plain name, no
    "Chapter~N ---" prefix, no `\markboth`). Summary is a `\section*`, never a `\subsection*`.
    (There was formerly a third such division, `\section*{Figures}`, now removed — see above.)
  - The recurring analysis subsections are exactly `\subsection*{Source Analysis --- the
    \emph{DA} Text}`, `\subsection*{Source Analysis --- the Pre-\emph{DA} Text}`, and the two
    `Redaction Analysis` counterparts. (Use `\emph{DA}` here, not `\DA` — `\DA` expands to
    "*The* Desire of Ages", which would read "the The Desire of Ages Text".) Chapter-specific
    extra subsections (e.g. ch39/46/72) are left as-is.
  - A chapter's optional "Pre-DA Writings" section uses `\section*{Pre-\DAbare{} Writings …}`
    in the heading and `\addcontentsline{toc}{section}{Pre-\emph{DA} Writings (<descriptor>)}`
    (no `\markboth`).
- **PDF page-offset quirk** (for facsimile cropping): the printed page number in the built
  PDF = the physical `pdftoppm` page number − 1 (roman-numeral front matter), so render the
  physical page = printed + 1.

## Memory

Running project context (document structure/progress, the Appendix D folder refactor, OCR
notes) is kept in the Claude Code memory directory for this project under `memory/MEMORY.md`
and its linked files — consult it for where modernization stands and the current batch of
Appendix D work.
