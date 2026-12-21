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
