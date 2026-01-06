# Log4Shell Documentation

LaTeX documentation covering Log4Shell (CVE-2021-44228) and related vulnerabilities CVE-2021-45046 and CVE-2021-45105.

Written as an academic paper for Angewandte IT-Sicherheit.

## Authors

- @mariii
- @rathin

## Building the Document

### VSCode 

If you're using VSCode with LaTeX Workshop extension:

1. Open `it-sec-docu/main.tex`
2. Click the green "Build LaTeX project" button (▶️)
3. The PDF will be generated as `main.pdf`

LaTeX Workshop handles everything automatically using `latexmk`.

### Manual Compilation

If you prefer command line or don't use VSCode:
```bash
cd it-sec-docu
latexmk -pdf -synctex=1 -interaction=nonstopmode -file-line-error main.tex
```

Or if you don't have `latexmk` installed:
```bash
cd it-sec-docu
pdflatex -synctex=1 -interaction=nonstopmode -file-line-error main.tex
biber main
pdflatex -synctex=1 -interaction=nonstopmode -file-line-error main.tex
pdflatex -synctex=1 -interaction=nonstopmode -file-line-error main.tex
```

## Project Structure
```
.
├── it-sec-docu/
│   ├── main.tex           # Main document
│   ├── preamble.tex       # LaTeX preamble
│   ├── bibliography/      # Bibliography files
│   ├── sections/          # Document sections/content
│   ├── listings/          # Code listings
│   ├── figures/           # Figures and images
│   └── main.pdf           # Generated PDF (after build)
└── README.md
```

## Requirements

- LaTeX distribution (TeX Live, MiKTeX, etc.)
- `pdflatex`
- `biber` (for bibliography)
- `latexmk` (recommended, for automatic compilation)

