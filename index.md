# ggsegPower

This package contains dataset for plotting the Power atlas for
ggsegverse.

Power JD, Cohen AL, Nelson SM, Wig GS, Barnes KA, Church JA, … &
Petersen SE (2011). Functional network organization of the human brain.
*Neuron*, 72(4), 665-678.
[PubMed](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3222858/)

## Installation

We recommend installing the ggseg-atlases through the ggseg
[r-universe](https://ggsegverse.r-universe.dev/#builds):

``` r

options(repos = c(
  ggsegverse = "https://ggsegverse.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))

install.packages("ggsegPower")
```

You can install this package from [GitHub](https://github.com/) with:

``` r

# install.packages("pak")
pak::pak("ggsegverse/ggsegPower")
```

## Power atlas

``` r

library(ggseg)
library(ggseg.formats)
library(ggsegPower)
#> 
#> Attaching package: 'ggsegPower'
#> The following object is masked from 'package:stats':
#> 
#>     power

plot(power())
```

![](reference/figures/README-power-1.png)

## Data source

Power JD, Cohen AL, Nelson SM, Wig GS, Barnes KA, Church JA, … &
Petersen SE (2011). Functional network organization of the human brain.
*Neuron*, 72(4), 665-678.
