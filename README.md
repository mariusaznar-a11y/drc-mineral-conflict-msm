# Mineral Market Shocks and Conflict Intensity in the DRC

Code and reproducible materials for the master's thesis *Multivariate Time Series
Analysis Applied on Strategic Mineral Market Shocks and Conflict Intensity in the
DRC*, submitted for the Master in Data Science at the Facultat d'Informàtica de
Barcelona (UPC).

The analysis fits Markov-switching cointegrating regressions relating the monthly
intensity of armed conflict in the Democratic Republic of the Congo (ACLED, 1997 to
2025) to international and concentrate-stage mineral prices and to mining production
volumes.

## Repository layout

```
.
├── data/
│   ├── Monthly_database_2505.xlsx   consolidated monthly database (see note below)
│   └── DATA.md                      provenance, licences and coverage of every series
├── src/
│   ├── MS_1706_IMF_FRED_ICSG.Rmd            reference specification (IMF / FRED / ICSG)
│   ├── MS_1706_IMF_FRED_ICSG_BCC.Rmd        robustness: + BCC production
│   ├── MS_1706_ASIANMETAL_IMF_FRED_ICSG.Rmd robustness: + AsianMetal concentrate prices
│   └── MS_1706_ASIANMETAL_IMF_FRED_ICSG_BCC.Rmd  robustness: + both
├── outputs/                         knitted reports land here if exported
├── LICENSE
└── README.md
```

## Requirements

The code runs in R (version 4.2 or later). The following packages are used:

```r
install.packages(c("readxl", "dplyr", "vars", "tseries", "MSwM",
                   "car", "corrplot", "urca", "fUnitRoots", "aTSA"))
```

## How to run

Open any file in `src/` in RStudio and knit it. Each script reads the workbook at
`../data/Monthly_database_2505.xlsx`, fits the models for one specification and
produces the corresponding report. The reference specification is
`MS_1706_IMF_FRED_ICSG.Rmd`.

## Data availability

The workbook in `data/` is provided so that the public part of the pipeline can be
reproduced. Two of the seven sheets are licensed and cannot be redistributed:

- **ICSG Monthly copper World** (copper mine production, International Copper Study Group)
- **Asian Metal Prices** (concentrate prices, AsianMetal)

These two sheets contain only their column headers and a short notice. The remaining
sheets (ACLED conflict series, IMF prices, FRED diamond index, BCC production) are
included. To run the full specifications, obtain the two restricted series directly
from the providers and paste them into the matching sheets, keeping the headers
unchanged. Sources, terms and coverage for every series are documented in
[`data/DATA.md`](data/DATA.md).

## Licence

The code is released under the MIT Licence (see `LICENSE`). The licence covers the
source code only. The data remain under the terms of their respective providers, as
set out in `data/DATA.md`.

## Citation

Aznar, M. (2026). *Multivariate Time Series Analysis Applied on Strategic Mineral
Market Shocks and Conflict Intensity in the DRC*. Master's thesis, Facultat
d'Informàtica de Barcelona, Universitat Politècnica de Catalunya.
