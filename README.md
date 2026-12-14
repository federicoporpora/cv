# Federico Porpora — Curriculum Vitae

[![Build and Release CV](https://github.com/federicoporpora/cv/actions/workflows/build-cv.yml/badge.svg)](https://github.com/federicoporpora/cv/actions/workflows/build-cv.yml)
[![Latest Release](https://img.shields.io/github/v/release/federicoporpora/cv?label=latest%20release&style=flat-square&color=007ec6)](https://github.com/federicoporpora/cv/releases/tag/latest)
[![LaTeX](https://img.shields.io/badge/LaTeX-Source-008080?style=flat-square&logo=latex&logoColor=white)](https://www.latex-project.org/)

This repository contains the LaTeX sources for my standard CV in English and Italian, along with five specialized English versions. GitHub Actions automatically builds and publishes the standard PDFs: each update to `main` builds both versions and updates the [`latest` release](https://github.com/federicoporpora/cv/releases/tag/latest).

## Standard CVs

| Language | Source | Latest PDF |
| :--- | :--- | :--- |
| English | [`Federico_Porpora_CV_EN.tex`](Federico_Porpora_CV_EN.tex) | [Download PDF](https://github.com/federicoporpora/cv/releases/download/latest/Federico_Porpora_CV_EN.pdf) |
| Italian | [`Federico_Porpora_CV_IT.tex`](Federico_Porpora_CV_IT.tex) | [Download PDF](https://github.com/federicoporpora/cv/releases/download/latest/Federico_Porpora_CV_IT.pdf) |

## Specialized CVs

The five tailored English sources are in [`specialized/`](specialized/), and their compiled PDFs are in [`specialized/pdfs/`](specialized/pdfs/):

| Focus | Source | PDF |
| :--- | :--- | :--- |
| AI, Machine Learning, and Data Engineering | [Source](specialized/AI_Machine_Learning_and_Data_Engineering.tex) | [PDF](specialized/pdfs/AI_Machine_Learning_and_Data_Engineering.pdf) |
| Cybersecurity, Cloud, DevOps, and Reliability | [Source](specialized/Cybersecurity_Cloud_DevOps_and_Reliability.tex) | [PDF](specialized/pdfs/Cybersecurity_Cloud_DevOps_and_Reliability.pdf) |
| Data Engineering and Analytics Systems | [Source](specialized/Data_Engineering_and_Analytics_Systems.tex) | [PDF](specialized/pdfs/Data_Engineering_and_Analytics_Systems.pdf) |
| Software Engineering, Backend, and Platforms | [Source](specialized/Software_Engineering_Backend_and_Platforms.tex) | [PDF](specialized/pdfs/Software_Engineering_Backend_and_Platforms.pdf) |
| Systems, Embedded, Hardware, and Industrial Engineering | [Source](specialized/Systems_Embedded_Hardware_and_Industrial_Engineering.tex) | [PDF](specialized/pdfs/Systems_Embedded_Hardware_and_Industrial_Engineering.pdf) |

## Local compilation

With a TeX Live distribution installed, compile from the repository root:

```bash
pdflatex -interaction=nonstopmode Federico_Porpora_CV_EN.tex
pdflatex -interaction=nonstopmode Federico_Porpora_CV_IT.tex
```

The GitHub Actions workflow builds and publishes the standard English and Italian PDFs.
