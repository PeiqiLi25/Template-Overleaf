# XJTLU Academic Notes and Lab Report Template

This is an unofficial LaTeX template for academic study notes, laboratory reports, and research summaries. It uses the provided Xi'an Jiaotong-Liverpool University and University of Liverpool logo files in the `logo/` directory.

The document is configured for A4 paper through both the document class and `geometry` package.

## Overleaf Use

1. Upload the whole project folder to Overleaf.
2. Set `main.tex` as the main document.
3. Set the compiler to **XeLaTeX** so Chinese text is supported.
4. Edit the metadata commands near the top of `main.tex`, such as `\documentTitle`, `\moduleName`, `\authorName`, and `\supervisorName`.

## Chinese Text

The template uses:

```tex
\usepackage[UTF8,scheme=plain]{ctex}
```

Write Chinese body text directly in `main.tex`. For Overleaf, choose **Menu > Compiler > XeLaTeX** before compiling.

## Theorems and Proofs

The template includes `amsthm` and predefined theorem-style environments:

```tex
\begin{theorem}
  ...
\end{theorem}

\begin{proof}
  ...
\end{proof}
```

Available environments include `theorem`, `lemma`, `proposition`, `corollary`, `definition`, `example`, and `remark`.

## Bibliography

The template uses numeric natbib citations:

```tex
\usepackage[numbers]{natbib}
```

The bibliography style is set to:

```tex
\bibliographystyle{harv}
```

Keep `references.bib` in the project root and add your own BibTeX entries there.

## Community Submission Note

This template is not an official XJTLU or University of Liverpool template. If submitting to the Overleaf template gallery, provide any official approval or policy link required by Overleaf for institution-specific templates.

## Files

- `main.tex`: main template and example document.
- `harv.bst`: local BibTeX style file used by `\bibliographystyle{harv}`.
- `references.bib`: sample BibTeX database.
- `logo/XJTLU_logo.png`: XJTLU logo image.
- `logo/UoL_logo.png`: University of Liverpool logo image.
- `previews/cover-options-real-logos.html`: local visual preview used during design.
