# Tips og triks
### Formelle versjoner av de latinske bokstavene

[[images/formalmath.png]]
```tex
\usepackage{mathrsfs}
% etter begin{document}
$$\mathscr{V}_0 = \mathscr{V} \sqrt{\frac{v^2}{c^2}}$$
```
### Inkludere bibtex

I preamble
```tex
\usepackage[natbib=true]{biblatex}
\addbibresource{references.bib}
```
Hvor du vil printe ut
```tex
\begingroup
\raggedright
\sloppy
\printbibliography
\endgroup
```