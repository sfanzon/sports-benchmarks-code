# Quantifying reasonable performance expectations in (non-traditional) sports <!-- omit in toc -->


This repository contains the code and data needed to reproduce the computational
results of the paper below.

> Fry, J., Stevenson, F., Fanzon, S., Serbera, J.-P., & Smales, T. (forthcoming).
> *Quantifying reasonable performance expectations in (non-traditional) sports*.

[Read the paper](PAPER_URL).

The paper uses probabilistic models to benchmark performance in the Chess
Candidates Tournament and the NCAA cross-country championships. It also
examines how competition formats and scoring rules affect the relationship
between teammates’ performances.

The code is written in [R](https://www.r-project.org/) and the analysis is
presented in a [Quarto](https://quarto.org/) notebook that brings together text,
code and results.

- [Rendered notebook](https://www.silviofanzon.com/sports-benchmarks-code/)
- [Quarto notebook source](analysis.qmd)

## Index <!-- omit in toc -->

- [Code, data and figures](#code-data-and-figures)
  - [Notebook guide](#notebook-guide)
  - [Data](#data)
  - [R scripts and figure outputs](#r-scripts-and-figure-outputs)
- [Running the notebook](#running-the-notebook)
- [Licence and attribution](#licence-and-attribution)

## Code, data and figures

This GitHub repository contains:

- **Data:** CSV files containing the data reported in Tables 1–3 and 5 of the
  paper, described in notebook.
- **R notebook:** code reproducing Figures 1–3 and Tables 4–5 of the paper, together with additional rank diagnostics and sensitivity checks.
- **R Scripts:**
    * [chess_figures.R](scripts/chess_figures.R) generates Figures 1–3;
    * [cross_country.R](scripts/cross_country.R) runs the cross-country simulations and all diagnostics.
    * Both use the same R code as the notebook.
- **Figures:** high-quality copies of Figures 1–3 in `figures/`, available as
  vector PDFs and 600 dpi PNGs.

Details about each are below.


### Notebook guide

| Paper reference | Analysis | Notebook location |
|---|---|---|
| Section 2.1, Figure 1 | Performance bounds as a function of draw probability. | [Figure 1](https://www.silviofanzon.com/sports-benchmarks-code/#sec-chess-figure-1) |
| Section 2.1, Figure 2 | Performance bounds as a function of tournament length. | [Figure 2](https://www.silviofanzon.com/sports-benchmarks-code/#sec-chess-figure-2) |
| Section 2.2, Figure 3 | Homogeneous and heterogeneous performance bounds. | [Figure 3](https://www.silviofanzon.com/sports-benchmarks-code/#sec-chess-figure-3) |
| Section 3.3, Table 4 | Simulation and comparison of the three models. | [Comparison of models](https://www.silviofanzon.com/sports-benchmarks-code/#sec-model-comparison) |
| Section 3.3, Table 5 | Performance evaluation and sensitivity analysis. | [Performance evaluation](https://www.silviofanzon.com/sports-benchmarks-code/#sec-performance-evaluation) |



### Data

The `data/` folder contains CSV transcriptions of the manuscript tables:

| File | Paper table | Rows | Columns | Data source |
|---|---|---|---|---|
| [candidates_winners_2013_2026.csv](data/candidates_winners_2013_2026.csv) | Table 1 | 8 | `year`, `winner`, `score_out_of_14` | [Chess.com (2026)](https://www.chess.com/news/view/sindarov-vaishali-win-7-fide-candidates-2026-conclusions) |
| [candidates_2026_results.csv](data/candidates_2026_results.csv) | Table 2 | 8 | `position`, `player`, `score_out_of_14` | [FIDE (2026)](https://candidates2026.fide.com/crosstable) |
| [fide_ratings_2026_10.csv](data/fide_ratings_2026_10.csv) | Table 3 | 9 | `player`, `rating` | [ChessBase (2026)](https://en.chessbase.com/post/fide-ratings-october-2026) |
| [ncaa_2025_team_scores.csv](data/ncaa_2025_team_scores.csv) | Table 5 | 32 | `team`, `score` | [TFRRS (2025)](https://www.tfrrs.org/results/xc/27301/NCAA_Division_I_Cross_Country_Championships) |

The sources were accessed on 9 December 2026.



### R scripts and figure outputs

The `scripts/` folder contains two standalone scripts using the same code as
the notebook:

- [chess_figures.R](scripts/chess_figures.R): generates Figures 1–3; Saves the figures in `figures/`.
- [cross_country.R](scripts/cross_country.R): runs the cross-country simulations and all diagnostics. Requires the R package MASS and the NCAA CSV file in `data/`.

Run either script from the replication-package folder:

```sh
Rscript scripts/chess_figures.R
Rscript scripts/cross_country.R
```

Each chess figure is saved at 7 by 5 inches as a vector PDF and a 600 dpi PNG
(4200 by 3000 pixels). Use the PDF for scalable lines and text, or the PNG when
an image file is required.

| Figure in the paper | Vector PDF | High-resolution PNG |
| --- | --- | --- |
| Figure 1 | [figure-1.pdf](figures/figure-1.pdf) | [figure-1.png](figures/figure-1.png) |
| Figure 2 | [figure-2.pdf](figures/figure-2.pdf) | [figure-2.png](figures/figure-2.png) |
| Figure 3 | [figure-3.pdf](figures/figure-3.pdf) | [figure-3.png](figures/figure-3.png) |

When changing a calculation or plot in the notebook, update the corresponding
script as well so that the two copies remain consistent.



## Running the notebook

The notebook is written in [R](https://cran.r-project.org/) and [Quarto](https://quarto.org/). To reproduce the analysis, clone
or download the complete GitHub repository,
keeping the repository structure intact.

To clone the repository, run:

```sh
git clone https://github.com/sfanzon/sports-benchmarks-code.git
cd sports-benchmarks-code
```

You will need R, Quarto and the R packages `MASS`, `knitr` and `rmarkdown`.
The required R packages can be installed using:

```r
install.packages(c("MASS", "knitr", "rmarkdown"))
```


Open `analysis.qmd` in RStudio or in VS Code with the R and Quarto extensions, and run the code blocks in document order.
The blocks share an R session:
run the shared plot-styling block before the chess figures, and the cross-country
setup and normal-model simulation before the rank diagnostics and sensitivity checks.

To render the complete notebook, run the following command from
the repository root:

```sh
quarto render
```

The rendered notebook is saved as `docs/index.html`. By default,
rendering executes all calculations and includes their outputs,
tables and figures.

To render without running the calculations, change
`eval: true` to `eval: false` in the `analysis.qmd` header.

## Licence and attribution

The code is licensed under the [MIT Licence](https://opensource.org/license/mit).
The notebook text and original figures are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Please credit Silvio Fanzon and John Fry as the notebook authors
and cite the accompanying paper using the [BibTeX citation](citation.bib).

Third-party data remain subject to their respective source terms.

See [LICENSE.md](LICENSE.md) for details.
