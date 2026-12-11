# 100 Medical Breakthroughs That Changed Human Survival

This project contains a LaTeX book about 100 medical and public-health breakthroughs that helped reduce death and disability. The chapters are presented in an approximate order of population-level impact and cover prevention, medicines, surgery, diagnostics, maternal and newborn care, and health systems. The book also includes a separate essay on the Indian medical paradox and a compiled evidence and references section.

## Project contents

- `med_breakthoughs.tex` is the main book source and includes the 100 numbered chapters.
- `chapters/` contains the individual chapter sources, numbered to match their order in the book.
- `indian_medical_paradox.tex` contains a standalone essay included near the beginning of the book.
- `references.tex` contains the bibliography and evidence notes.
- `med_breakthoughs.pdf` is a previously compiled copy of the book.

## Build the book

You need a LaTeX distribution with `pdflatex` and the packages used in the source, including `geometry`, `fontenc`, `inputenc`, `lmodern`, `microtype`, `amsmath`, and `hyperref`. TeX Live and MiKTeX provide these packages.

From the project directory, run LaTeX twice to refresh the table of contents and cross-references:

```sh
pdflatex med_breakthoughs.tex
pdflatex med_breakthoughs.tex
```

The resulting PDF is `med_breakthoughs.pdf`. Run the commands from the project root so the relative `\input{...}` paths resolve.

## Editing chapters

Each chapter is a separate `.tex` file in `chapters/`. The main file includes those chapters in numerical order. When adding or renaming a chapter, update both its file name and the corresponding `\input{...}` entry in `med_breakthoughs.tex`. Reference keys used by chapter citations should have matching bibliography entries in `references.tex`.

## Scope and use

This is a historical and educational overview, not personal medical advice. Clinical guidance changes; readers should consult qualified clinicians and current public-health guidance for decisions about care.
