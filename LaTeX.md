# LShort har det meste:
[Tobi Oetiker not so short intro to LaTeX](https://tobi.oetiker.ch/lshort/lshort.pdf)


[WikiBooks om LaTeX](https://en.wikibooks.org/wiki/LaTeX)
# Tips og triks

## FYS 100 i LaTeX

[[images/fys100.png]]

```tex
% preamble
\usepackage{amsmath}
\newcommand{\nvec}[1]{\boldsymbol{#1}}
\newcommand{\ihat}{\boldsymbol{\hat{\textbf{\i}}}}
\newcommand{\jhat}{\boldsymbol{\hat{\textbf{\j}}}}
\newcommand{\hhat}{\boldsymbol{\hat{\textbf{k}}}}

% test
\begin{align*}
   \nvec{v} &= x \ihat + y \jhat + z \hhat \\
   \vec{v} &= x \ihat + y \jhat + z \hhat
\end{align*}
```
### Kryssprodukt av to vektorer
[[images/fys100_2.png]]

```tex
% preamble
\newcommand{\nvec}[1]{\boldsymbol{#1}}
\newcommand{\vect}[1]{\vec {\mathbf #1}}
\newcommand{\vecsymb}[1]{\vec {\nvec{#1}}}
% i bruk
$$ \vecsymb{\tau} = \vect{r} \times \vect{F}$$
```

### Formelle versjoner av de latinske bokstavene

[[images/formalmath.png]]
```tex
% i preamble
\usepackage{mathrsfs}
% i bruk
$$\mathscr{V}_0 = \mathscr{V} \sqrt{\frac{v^2}{c^2}}$$
```
### Inkludere bibtex med natbibstil og fornuftig linjebryting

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
