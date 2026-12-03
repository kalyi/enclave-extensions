# TeX Live

An opt-in TeX Live setup for scientific writing on Enclave’s Debian-based image. It includes pdfLaTeX, LuaLaTeX, XeLaTeX, recommended fonts, and packages for mathematics and PGF/TikZ. It installs selected collections, not `texlive-full`.

After [installing the feature](../../README.md), run `enclave --features +texlive` from your document checkout. Inside Enclave, run `latexmk -pdf main.tex` to build a PDF, or use `-lualatex` or `-xelatex` for a different engine. `latexmk` runs Biber when the document needs it. BibLaTeX styles are provided by `texlive-bibtex-extra`.

Use `chktex main.tex` to lint a source file and `latexdiff old.tex new.tex > diff.tex` to generate a marked-up revision. For PDFs, use `pdfinfo main.pdf` to inspect metadata, `pdftotext main.pdf -` to extract text, or `qpdf --check main.pdf` to check the file structure.

APT installs the packages when Enclave builds the image. The feature adds no runtime network access, credentials, ports, persistent caches, or startup scripts.
