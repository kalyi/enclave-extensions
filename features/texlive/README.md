# texlive

TeX Live tools for scientific writing, mathematics, and PGF/TikZ. Opt-in (disabled by default).

**Priority**: 70

```sh
enclave features add kalyi/enclave-extensions --name texlive
enclave --features +texlive  # from your document checkout
```

## Packages (APT)

| Package | Purpose |
| --- | --- |
| `biber` | BibLaTeX bibliography processor |
| `chktex` | LaTeX linting |
| `latexdiff` | Marked-up differences between LaTeX sources |
| `latexmk` | Automated LaTeX and bibliography builds |
| `poppler-utils` | PDF inspection and extraction tools |
| `qpdf` | PDF structure checks and manipulation |
| `texlive-bibtex-extra` | BibLaTeX and additional bibliography styles |
| `texlive-fonts-recommended` | Common TeX fonts |
| `texlive-latex-base` | pdfLaTeX and core LaTeX packages |
| `texlive-latex-extra` | Additional LaTeX packages |
| `texlive-latex-recommended` | Recommended LaTeX packages |
| `texlive-luatex` | LuaTeX support |
| `texlive-pictures` | PGF/TikZ and other graphics packages |
| `texlive-science` | Mathematics and science packages |
| `texlive-xetex` | XeTeX support |

## Usage

Inside Enclave, run `latexmk -pdf main.tex` to build a PDF, or use `-lualatex` or `-xelatex` for a different engine. `latexmk` runs Biber when the document needs it.

Use `chktex main.tex` to lint a source file and `latexdiff old.tex new.tex > diff.tex` to generate a marked-up revision. For PDFs, use `pdfinfo main.pdf` to inspect metadata, `pdftotext main.pdf -` to extract text, or `qpdf --check main.pdf` to check the file structure.

## Credentials, egress, and persistence

No credentials, extra runtime network access, ports, persistent caches, or startup scripts. APT fetches the packages when Enclave builds the image.

## Limitations

This feature installs selected collections, not `texlive-full`. It does not include a PDF viewer or PDF comparison tool.
