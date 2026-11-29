# Advanced maths playground

Quarto **website** (HTML only) for visual notes: differential
equations, linear algebra, analysis, and probability. The folder
layout follows
[Rag-llm-playground](https://github.com/bastienchassagnol/Rag-llm-playground);
the project type is a
[website](https://quarto.org/docs/websites/#config-file), not a book.

## Contents

| Page | Path |
|------|------|
| Welcome | `index.qmd` |
| Differential equations | `dynamics/differential-equations.qmd` |
| Linear algebra | `linear-algebra/matrix-decompositions.qmd` |
| Analysis | `analysis/calculus-and-complex.qmd` |
| Statistics and probability | `statistics/probability.qmd` |
| Dynamic modelling | `statistics/dynamic-modelling.qmd` |

Instagram stills (from [@eeanimation](https://www.instagram.com/eeanimation/))
are lightbox galleries. Re-fetch with `/instagram-carousel`.

## Build

```bash
quarto preview         # live HTML
quarto render          # writes HTML under docs/
```

Quarto ≥ 1.8. Computations use freeze (`execute.freeze: auto`) if you
later enable evaluation. There is no PDF format.
