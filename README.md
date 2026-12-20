# MAT211: Calculus-II Lecture Notes

[Read the compiled lecture notes](main.pdf) or browse the LaTeX sources by unit.

## Lecture units

| Lectures | Unit | Topics |
| --- | --- | --- |
| 01–06 | [Foundations](Lectures/Foundations/) | Linear approximation, vector and metric spaces, sequences, and limits |
| 07–12 | [Differentiation](Lectures/Differentiation/) | Partial and total derivatives, Jacobians, the chain rule, and the inverse and implicit function theorems |
| 13–14 | [Taylor Series and Extrema](Lectures/Taylor-and-Extrema/) | Taylor expansion, the Hessian, and the second derivative test |
| 15–16 | [Integration](Lectures/Integration/) | Double integrals, changes of variables, and volume |

[main.tex](main.tex) assembles the lectures in order. The shared figures are in [Lectures/images](Lectures/images/), and the bibliography is in [bib.bib](bib.bib).

## Build the notes

Run this command from the project root with a LaTeX distribution and `latexmk` installed.

```sh
latexmk -pdf -outdir=build main.tex
```

The build writes `build/main.pdf` and its auxiliary files to `build/`. The checked-in [main.pdf](main.pdf) is the published copy.

## Development

Always pull the latest commit from github:

```sh
git pull origin main
```

Otherwise, you may face conflict issues. 

## Reference Books
- Multivariable Mathematics: Linear Algebra, Multivariable Calculus, and Manifolds by Theodore Shifrin
- Calculus on Manifold by Michael Spivak
- Vector Calculus, Linear Algebra, And Differential Forms by Barbara Burke Hubbard 

## Course Information

**Course:** MAT211: Calculus-II  
**Instructor**: Emon Hossain<br>
**Email**: `emon.hossain@bracu.ac.bd`<br>
**Format:** LaTeX source files and compiled PDF files
