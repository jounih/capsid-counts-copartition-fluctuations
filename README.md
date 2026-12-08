# Capsid Partition Counts, Fixed-Size Copartition Fluctuations, and Shifted Crank-Difference Asymptotics

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24988174.svg)](https://doi.org/10.5281/zenodo.24988174)

**Author:** Jouni Helminen (`jouni@helminen.co`)  
**Preprint PDF (19 pages):** [`main.pdf`](main.pdf)  
**Zenodo Archive (v1.0.0):** [10.5281/zenodo.24988174](https://zenodo.org/records/24988174) (Concept DOI: `10.5281/zenodo.24988173`)

## Summary

We establish the complete asymptotic enumeration and fixed-size fluctuation theory across the full three-parameter $(a,b,m)$-copartition family of Burson and Eichhorn, the complementary $(m,k)$-capsid partition family of Garvan and Schlosser, and the companion mod-11 signed crank-difference series $q\mathcal{B}_8(q)$ from page 86 of Ramanujan's Lost Notebook—including all-parameter leading counts, sharp shifted exponential remainder rates with $q = -1$ oscillations (reaching $1.15 \times 10^{-27}$ relative error at $n = 15{,}000$), eventual log-concavity and Jensen hyperbolicity, exact Beta limit laws and transverse $n^{1/4}$ Gaussian variance-mixture fluctuations, and unified mod-11 Entry 3.7.1 asymptotics (reaching $5.11 \times 10^{-31}$ at $n = 15{,}000$).

## Reproducibility

To rebuild `main.pdf` from LaTeX source:

```bash
pdflatex main && bibtex main && pdflatex main && pdflatex main
```

## AI-Assistance Disclosure

AI-assisted symbolic checking, numerical verification, and drafting tools were used during preparation; all mathematical proofs, formalizations, citations, and numerical outputs were independently audited and verified by the author.

## License

The manuscript (`main.tex`, `main.pdf`) is distributed under **CC-BY-4.0** (matching the Zenodo archive). Code and formalization scripts, where included, are released under the [MIT License](LICENSE).
