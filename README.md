# Quantifying reasonable performance expectations in (non-traditional) sports

This [GitHub repository](https://github.com/sfanzon/sports-benchmarks-code) contains the complete replication package accompanying
the paper:

> Fry, J., Stevenson, F., Fanzon, S., Serbera, J.-P., & Smales, T. (forthcoming).
> *Quantifying reasonable performance expectations in (non-traditional) sports*.

[Read the paper](PAPER_URL).

The computational results of the paper are reproduced using R in a Quarto
notebook written by Silvio Fanzon and John Fry.

- [Rendered notebook](https://www.silviofanzon.com/sports-benchmarks-code/)
- [Quarto notebook source](analysis.qmd)

The repository also contains standalone R scripts, empirical data and
high-resolution figures. See the sections below for the repository
structure and instructions for reproducing the analysis.


The paper uses probabilistic models of round-robin and rankings-based
competitions to quantify what counts as reasonable performance given the level
of competition and the variability of results. It applies these models to the
Chess Candidates Tournament and the NCAA cross-country championships to assess
observed performances against those benchmarks. It also examines how competition
formats and scoring rules shape whether teammates' performances reinforce one
another or come at each other's expense.

## Contents

This replication package contains:

- **Data:** CSV transcriptions of Tables 1–3 and 5 of the paper in `data/`,
  described in notebook Section 4 and below.
- **Quarto notebook:** [analysis.qmd](analysis.qmd) contains the R code
  reproducing Figures 1–3 and Tables 4–5, together with rank diagnostics
  and sensitivity checks. Written by Silvio Fanzon and John Fry.
- **Scripts:** The `/scripts` folder contains
  [chess_figures.R](scripts/chess_figures.R) for Figures 1–3 and
  [cross_country.R](scripts/cross_country.R) for the complete cross-country
  analysis. Both use the same code as the notebook.
- **Figures:** vector PDFs and 600 dpi PNGs of Figures 1–3 in `figures/`.

The notebook is organised as follows:

| Paper reference | Analysis | Notebook location |
|---|---|---|
| Section 2.1, Figure 1 | Performance bounds as a function of draw probability. | Section 4.1: Figure 1 |
| Section 2.1, Figure 2 | Performance bounds as a function of tournament length. | Section 4.2: Figure 2 |
| Section 2.2, Figure 3 | Homogeneous and heterogeneous performance bounds. | Section 4.3: Figure 3 |
| Section 3.3, Table 4 | Simulation and comparison of the three models. | Section 5.4: Comparison of models |
| Section 3.3, Table 5 | Performance evaluation and sensitivity analysis. | Section 5.5: Performance evaluation |

## Data

The `data/` folder contains CSV transcriptions of the manuscript tables:

| File | Paper table | Rows | Columns | Data source |
|---|---|---|---|---|
| [candidates_winners_2013_2026.csv](data/candidates_winners_2013_2026.csv) | Table 1 | 8 | `year`, `winner`, `score_out_of_14` | [Chess.com (2026)](https://www.chess.com/news/view/sindarov-vaishali-win-7-fide-candidates-2026-conclusions) |
| [candidates_2026_results.csv](data/candidates_2026_results.csv) | Table 2 | 8 | `position`, `player`, `score_out_of_14` | [FIDE (2026)](https://candidates2026.fide.com/crosstable) |
| [fide_ratings_2026_10.csv](data/fide_ratings_2026_10.csv) | Table 3 | 9 | `player`, `rating` | [ChessBase (2026)](https://en.chessbase.com/post/fide-ratings-october-2026) |
| [ncaa_2025_team_scores.csv](data/ncaa_2025_team_scores.csv) | Table 5 | 32 | `team`, `score` | [TFRRS (2025)](https://www.tfrrs.org/results/xc/27301/NCAA_Division_I_Cross_Country_Championships) |

The sources were accessed on 9 December 2026.



## R scripts and figure outputs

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

### Inspect and run individual code blocks

Open `analysis.qmd` in RStudio or in VS Code with the Quarto and R extensions.
Run the code blocks in document order. The blocks share an R session. Run the
shared plot-styling block in Section 5 before the chess figures, and run the
cross-country setup and normal-model simulation before the rank diagnostics
and sensitivity checks.
There is no need to render the entire document to inspect each calculation.

### Render the complete report

Open it in RStudio and run the chunks, or click **Render** to produce an HTML
report. It requires Quarto, R, MASS, rmarkdown and knitr. To render from this folder:

```sh
quarto render analysis.qmd
```

With the accompanying `_quarto.yml`, rendering produces `docs/index.html` inside the replication-package folder,
running all calculations and including their outputs and plots by default.

Run code blocks individually to inspect their
outputs. To render without running the calculations, change `eval: true` to
`eval: false` under `execute` in the notebook header. 


## Licence and attribution

The code is licensed under the [MIT Licence](https://opensource.org/license/mit).
The notebook text and original figures are licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Please credit Silvio Fanzon and John Fry as the notebook authors
and cite the accompanying paper using the [BibTeX citation](citation.bib).

Third-party data remain subject to their respective source terms.

See [LICENSE.md](LICENSE.md) for details.
