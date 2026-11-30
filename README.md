# regsensitivity <img src="man/figures/logo.png" align="right" height="139" alt="regsensitivity logo: a point estimate opening into an identified set" />

<!-- badges: start -->

*Build*
[![R-CMD-check](https://github.com/mikenguyen13/regsensitivity/actions/workflows/R-CMD-check.yaml/badge.svg)](https://github.com/mikenguyen13/regsensitivity/actions/workflows/R-CMD-check.yaml)
[![test-coverage](https://github.com/mikenguyen13/regsensitivity/actions/workflows/test-coverage.yaml/badge.svg)](https://github.com/mikenguyen13/regsensitivity/actions/workflows/test-coverage.yaml)
[![lint](https://github.com/mikenguyen13/regsensitivity/actions/workflows/lint.yaml/badge.svg)](https://github.com/mikenguyen13/regsensitivity/actions/workflows/lint.yaml)
[![pkgdown](https://github.com/mikenguyen13/regsensitivity/actions/workflows/pkgdown.yaml/badge.svg)](https://github.com/mikenguyen13/regsensitivity/actions/workflows/pkgdown.yaml)
[![Codecov test coverage](https://codecov.io/gh/mikenguyen13/regsensitivity/graph/badge.svg)](https://app.codecov.io/gh/mikenguyen13/regsensitivity)

*Install*
[![CRAN status](https://img.shields.io/cran/v/regsensitivity)](https://CRAN.R-project.org/package=regsensitivity)
[![GitHub tag](https://img.shields.io/github/v/tag/mikenguyen13/regsensitivity?label=github)](https://github.com/mikenguyen13/regsensitivity/tags)
[![R >= 4.1](https://img.shields.io/badge/R-%E2%89%A5%204.1-blue.svg)](https://cran.r-project.org/)

*Project*
[![Lifecycle: stable](https://img.shields.io/badge/lifecycle-stable-brightgreen.svg)](https://lifecycle.r-lib.org/articles/stages.html#stable)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Docs](https://img.shields.io/badge/docs-pkgdown-blue.svg)](https://mikenguyen13.github.io/regsensitivity/)
[![CRAN Task View: Causal Inference](https://img.shields.io/badge/CRAN%20Task%20View-CausalInference-blue.svg)](https://CRAN.R-project.org/view=CausalInference)
[![Last commit](https://img.shields.io/github/last-commit/mikenguyen13/regsensitivity)](https://github.com/mikenguyen13/regsensitivity/commits/main)
[![Issues](https://img.shields.io/github/issues/mikenguyen13/regsensitivity)](https://github.com/mikenguyen13/regsensitivity/issues)
[![Code of Conduct](https://img.shields.io/badge/contributor%20covenant-2.1-4baaaa.svg)](https://github.com/mikenguyen13/regsensitivity/blob/main/CODE_OF_CONDUCT.md)

<!-- badges: end -->

Regression sensitivity analysis for omitted-variable bias in R.

Implements the identified-set and breakdown-point analyses described in:

-   **Diegert, Masten and Poirier (2026)** — bounds on the long-regression coefficient under relaxations of the no-omitted-variables assumption, indexed by `rxbar` / `rybar` / `cbar`.
-   **Oster (2019)** — identified set in `(delta, R²(long))` and the associated breakdown point.
-   **Masten and Poirier (2026)** — extension with a maximum omitted-variable-bias constraint.

> Both arXiv working papers above are still revised periodically; citations in this package track the year of the latest arXiv revision.

The package provides a formula + `data.frame` API, `ggplot2`-based plotting, and percentile and bias-corrected-and-accelerated bootstrap intervals — i.i.d. or clustered — on the breakdown point.

Beyond the Stata original it computes the identified set at every triple of
sensitivity parameters, including the region `rxbar > rmax(cbar) > rybar`;
traces the breakdown frontier in either direction (`direction = "rybar"`);
takes Assumption A6 in its two-sided form (`clow`); and absorbs
high-dimensional fixed effects (`fe = ~ firm + year`) without building
dummy columns.

The package is listed in the
[CRAN Task View: Causal Inference](https://CRAN.R-project.org/view=CausalInference),
under sensitivity analyses.

## Installation

``` r
# Released version from CRAN:
install.packages("regsensitivity")

# Development version from GitHub:
# install.packages("remotes")
remotes::install_github("mikenguyen13/regsensitivity")
```

## Quickstart

``` r
library(regsensitivity)
data(bfg2020)
bfg2020$statea <- factor(bfg2020$statea)

compare <- c("log_area_2010", "lat", "lon", "temp_mean", "rain_mean",
             "elev_mean", "d_coa", "d_riv", "d_lak", "ave_gyi")
form <- avgrep2000to2016 ~ tye_tfe890_500kNI_100_l6 +
    log_area_2010 + lat + lon + temp_mean + rain_mean + elev_mean +
    d_coa + d_riv + d_lak + ave_gyi + statea

# Default DMP analysis, cbar = 0.1
bnds <- regsen_bounds(form, bfg2020, compare = compare, cbar = 0.1)
print(bnds)
plot(bnds)

# Breakdown across cbar grid
bd <- regsen_breakdown(form, bfg2020, compare = compare,
                        cbar = seq(0, 1, 0.05))
plot(bd)

# Cluster bootstrap CI on the breakdown point
boot <- regsen_boot(form, bfg2020, compare = compare,
                     cbar = 1, cluster = "km_grid_cel_code",
                     R = 199)
print(boot)
```

See `vignette("regsensitivity")` for a full tour, `vignette("interpreting-results")` for what the numbers mean and what to write in a paper, and `vignette("dmp2022-replication")` for the paper-exact replication.

## Crosswalk: Stata → R

| Stata syntax | R equivalent |
|-----------------------------|-------------------------------------------|
| `regsensitivity bounds y x w, compare(w1) cbar(.1)` | `regsen_bounds(y ~ x + w, data, compare = w1, cbar = 0.1)` |
| `regsensitivity bounds ... cbar(0(.2)1)` | `regsen_bounds(..., cbar = seq(0, 1, 0.2))` |
| `regsensitivity bounds ... rybar(=rxbar)` | `regsen_bounds(..., rybar_expr = function(rx) rx)` |
| `regsensitivity bounds ... oster` | `regsen_bounds(..., analysis = "oster")` |
| `regsensitivity bounds ... oster delta(-3 3 eq)` | `regsen_bounds(..., analysis = "oster", delta = seq(-3, 3, 0.05))` |
| `regsensitivity bounds ... oster delta(0(.001).999 bound)` | `regsen_bounds(..., analysis = "oster", delta = seq(0, .999, .001), delta_type = "bound")` |
| `regsensitivity breakdown ... cbar(0(.1)1)` | `regsen_breakdown(..., cbar = seq(0, 1, 0.1))` |
| `regsensitivity breakdown ... beta(-1(.2)1 lb)` | `regsen_breakdown(..., beta = bnd_lb(seq(-1, 1, 0.2)))` |
| `regsensitivity breakdown ... beta(4 ub)` | `regsen_breakdown(..., beta = bnd_ub(4))` |
| *(no equivalent)* | `regsen_breakdown(..., direction = "rybar", rxbar = ...)` |
| *(no equivalent)* | `regsen_bounds(..., clow = 0.5)` |
| `regsensitivity breakdown ... oster rmax(0(.1)1) beta(0 eq)` | `regsen_breakdown(..., analysis = "oster", r2long = seq(0, 1, 0.1), beta = bnd_eq(0))` |
| `regsensitivity plot` | `plot(result)` |
| `regsensitivity` (no subcommand) | `regsen_summary(...)` |

## Feedback wanted

The package is young, and the next round of changes should come from the
people using it. If you run `regsensitivity` on real data, please tell us
how it went:

-   **Used it in a paper, thesis, or course?** Open a
    [usage report](https://github.com/mikenguyen13/regsensitivity/issues/new?template=usage_report.md).
    Two minutes, every field optional.
-   **Stuck or unsure how to read a result?** Ask in
    [Discussions](https://github.com/mikenguyen13/regsensitivity/discussions).
-   **Found a bug or a missing feature?** Open an
    [issue](https://github.com/mikenguyen13/regsensitivity/issues/new/choose).
-   **Coming from Stata?** Tell us which parts of the crosswalk above
    did not map cleanly.

## Citation

Inside R, every format is one call away:

``` r
citation("regsensitivity")                       # rendered text
print(citation("regsensitivity"), bibtex = TRUE) # with BibTeX
toBibtex(citation("regsensitivity"))             # BibTeX only
```

Copy-pasteable forms below.

### BibTeX

``` bibtex
@Manual{regsensitivity,
    title  = {regsensitivity: Regression Sensitivity Analysis for Omitted Variable Bias},
    author = {Mike Nguyen},
    year   = {2026},
    note   = {R package version 0.3.1},
    url    = {https://github.com/mikenguyen13/regsensitivity}
}
```

### RIS (Zotero, EndNote, Mendeley)

``` ris
TY  - COMP
TI  - regsensitivity: Regression Sensitivity Analysis for Omitted Variable Bias
AU  - Nguyen, Mike
PY  - 2026
PB  - GitHub
ET  - 0.3.1
UR  - https://github.com/mikenguyen13/regsensitivity
ER  -
```

### APA 7

> Nguyen, M. (2026). *regsensitivity: Regression sensitivity analysis for omitted variable bias* (Version 0.3.1) \[R package\]. <https://github.com/mikenguyen13/regsensitivity>

### MLA 9

> Nguyen, Mike. *regsensitivity: Regression Sensitivity Analysis for Omitted Variable Bias*. Version 0.3.1, 2026. <https://github.com/mikenguyen13/regsensitivity>.

### Chicago (author-date)

> Nguyen, Mike. 2026. “regsensitivity: Regression Sensitivity Analysis for Omitted Variable Bias.” R package version 0.3.1. <https://github.com/mikenguyen13/regsensitivity>.

### Machine-readable

-   [`CITATION.cff`](https://github.com/mikenguyen13/regsensitivity/blob/main/CITATION.cff) — used by GitHub’s “Cite this repository” widget
-   [`codemeta.json`](https://github.com/mikenguyen13/regsensitivity/blob/main/codemeta.json) — CodeMeta JSON-LD, consumed by Zenodo, r-universe, OpenAIRE
-   [`inst/CITATION`](inst/CITATION) — R-side `utils::citation()` source

Methodology citations (the underlying papers, which are **separate works**) live below in [References](#references).

## References {#references}

-   Diegert, Masten, Poirier (2026). [Assessing Omitted Variable Bias when the Controls are Endogenous](https://arxiv.org/abs/2206.02303). arXiv:2206.02303.
-   Oster (2019). [Unobservable Selection and Coefficient Stability](https://doi.org/10.1080/07350015.2016.1227711). *JBES* 37(2), 187–204.
-   Masten, Poirier (2026). [The Effect of Omitted Variables on the Sign of Regression Coefficients](https://doi.org/10.1257/aer.20230242). *AER* 116(7), 2685–2710.

## Code of conduct

Please note that the regsensitivity project is released with a [Contributor Code of Conduct](https://github.com/mikenguyen13/regsensitivity/blob/main/CODE_OF_CONDUCT.md). By contributing to this project, you agree to abide by its terms.

## License

MIT. See `LICENSE.md`. The bundled `bfg2020` data set is a subset of the replication data from Bazzi, Fiszbein and Gebresilasse (2020), *Frontier Culture*, *Econometrica*.
