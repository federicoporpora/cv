# Federico Porpora — Curriculum Vitae

[![Build and Release CV](https://github.com/federicoporpora/cv/actions/workflows/build-cv.yml/badge.svg)](https://github.com/federicoporpora/cv/actions/workflows/build-cv.yml)
[![Latest Release](https://img.shields.io/github/v/release/federicoporpora/cv?label=latest%20release&style=flat-square&color=007ec6)](https://github.com/federicoporpora/cv/releases/tag/latest)
[![LaTeX](https://img.shields.io/badge/LaTeX-Source-008080?style=flat-square&logo=latex&logoColor=white)](https://www.latex-project.org/)

This repository contains the LaTeX sources for my standard CV in English and Italian. GitHub Actions builds and publishes the PDFs: every update to `main` compiles both versions and updates the [`latest` release](https://github.com/federicoporpora/cv/releases/tag/latest).

## Standard CVs

| Language | Source | Latest PDF |
| :--- | :--- | :--- |
| English | [`Federico_Porpora_CV_EN.tex`](Federico_Porpora_CV_EN.tex) | [Download PDF](https://github.com/federicoporpora/cv/releases/download/latest/Federico_Porpora_CV_EN.pdf) |
| Italian | [`Federico_Porpora_CV_IT.tex`](Federico_Porpora_CV_IT.tex) | [Download PDF](https://github.com/federicoporpora/cv/releases/download/latest/Federico_Porpora_CV_IT.pdf) |

The specialized versions used for individual applications are kept in a
private repository, together with the application material and the scoring
reports. This repository holds only the two standard CVs.

## Local compilation

With a TeX Live distribution installed, compile from the repository root:

```bash
pdflatex -interaction=nonstopmode Federico_Porpora_CV_EN.tex
pdflatex -interaction=nonstopmode Federico_Porpora_CV_IT.tex
```

The GitHub Actions workflow builds and publishes the standard English and
Italian PDFs.
