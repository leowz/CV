# Weng Zhang — CV

| File | Language |
| --- | --- |
| `cv_2026.tex` → `cv_2026.pdf` | English |
| `cv_2026_fr.tex` → `cv_2026_fr.pdf` | French |

Template: `res.cls` (latextemplates.com, "Long Professional CV"). The sources use
`fontspec`, so they need XeLaTeX or Tectonic, not pdflatex.

## Build

```bash
brew install tectonic        # once
tectonic cv_2026.tex
tectonic cv_2026_fr.tex
```

Or with MacTeX: `xelatex cv_2026.tex`.

Commit the PDFs with their sources, so each version keeps its rendered copy.

## Web page (GitHub Pages)

`index.html` is the English CV as a web page, served by GitHub Pages from the root of
`main` (`.nojekyll` turns off Jekyll). It links to `cv_2026.pdf` for download.
When you change `cv_2026.tex`, make the same change in `index.html`.

Site: https://leowz.github.io/CV/
