<!-- Language Switch -->
<div align="right">

  English | <a href="README.md">繁體中文</a>

</div>

<!-- Logo -->
<p align="center">
  <img src="frontpages/NTUSTLogo.png" alt="NTUST Thesis" height="150px">
</p>

<!-- Title and Description -->
<div align="center">

# NTUST Thesis LaTeX Template

📖 _Unofficial LaTeX template for master's and doctoral theses at National Taiwan University of Science and Technology._

![](https://img.shields.io/badge/LaTeX%202%CE%B5-3.14159265-blueviolet?logo=latex&style=flat-square)
![](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg?style=flat-square)
<br>
[![](https://img.shields.io/badge/Overleaf-Open%20as%20Template-46a247?logo=overleaf&style=flat-square)](https://www.overleaf.com/latex/templates/ntust-thesis-template-2-dot-0-1-chinese-version/hddrsvzrskrv)

</div>

## Structures

```
├── main.tex                    Entry point
├── common_env.tex              Packages and layout settings
├── chinese_trans.tex           Chinese term definitions
├── bib.bib                     References (BibTeX)
├── ntust_report.cls            Thesis class file
│
├── frontpages/
│   ├── names.tex               Personal info (title, name, advisor, etc.)
│   ├── cabstract.tex           Chinese abstract
│   ├── eabstract.tex           English abstract
│   ├── ackn.tex                Acknowledgements
│   └── symbols.tex             Symbol list (optional)
│
├── sections/
│   ├── 1_introduction.tex      Chapter 1: Introduction
│   ├── 2_relative-work.tex     Chapter 2: Related Work
│   ├── 3_method.tex            Chapter 3: Methodology
│   ├── 4_result.tex            Chapter 4: Results
│   ├── 5_discussion.tex        Chapter 5: Discussion
│   └── 6_conclusion.tex        Chapter 6: Conclusion
│
├── backpages/
│   ├── appendix.tex            Appendix (optional)
│   └── vita.tex                Autobiography (optional)
│
├── figures/                    Image assets
└── watermark/                  Watermark
```

## Getting Started

### 1. Fill in personal information

Edit `frontpages/names.tex` with the following:

- Thesis title (Chinese and English)
- Your name (Chinese and English)
- Student ID
- Advisor name(s) (Chinese and English)
- Department name
- Defense date

### 2. Write each chapter

Edit the `.tex` files under `sections/`. To skip a chapter during drafting, comment out the corresponding `\input` line in `main.tex` to speed up compilation.

### 3. Fill in abstracts and front/back matter

| File | Content |
|------|---------|
| `frontpages/cabstract.tex` | Chinese abstract |
| `frontpages/eabstract.tex` | English abstract |
| `frontpages/ackn.tex` | Acknowledgements |
| `backpages/appendix.tex` | Appendix (uncomment in `ntust_backpages.tex` to enable) |
| `backpages/vita.tex` | Autobiography (uncomment in `ntust_backpages.tex` to enable) |

### 4. Manage references

Add entries to `bib.bib` in BibTeX format and cite them in the text with `\cite{key}`.

### 5. Compile

Compile `main.tex` with **XeLaTeX**, running it twice to update the table of contents and page numbers:

```bash
xelatex main.tex
xelatex main.tex
```

> Recommended: use [Overleaf](https://www.overleaf.com) and set the compiler to **XeLaTeX**.

## Notes

- Framework files (`ntust_*.tex`, `ntust_report.cls`, `common_env.tex`) should not be modified unless the university updates its thesis format requirements.
- The watermark can be disabled in `common_env.tex` by commenting out `\input{watermark/ntust_watermark.tex}`.
- Figure, table, and equation numbering follows the chapter-based format (e.g., Figure 2-1, Table 2-1).

## Credit

Adapted from the [Overleaf template](https://www.overleaf.com/latex/templates/ntust-thesis-template-2-dot-0-1-chinese-version/hddrsvzrskrv).
