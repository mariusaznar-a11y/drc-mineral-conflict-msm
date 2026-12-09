# Mineral Market Shocks and Conflict Intensity in the DRC

Code and reproducible materials for the master's thesis *Multivariate Time Series
Analysis Applied on Strategic Mineral Market Shocks and Conflict Intensity in the
DRC*, submitted for the Master in Data Science at the Facultat d'Informàtica de
Barcelona (UPC).

The analysis applies Markov-switching regressions to monthly data (1997–2025,
336 observations in the reference panel) to examine how international benchmark
prices, upstream concentrate series and mining production volumes co-move with
armed conflict intensity in the Democratic Republic of the Congo (ACLED).

- **Executive summary (6 pages):** [`MT_Summary_ENG_AZNAR_Marius.pdf`](MT_Summary_ENG_AZNAR_Marius.pdf)
- **Full thesis (UPCommons):** [hdl.handle.net/2117/482138](https://hdl.handle.net/2117/482138)

![Spatial overlap between armed conflict and mining titles in the DRC (1997–2025)](assets/Map_Conflicts_Events.png)

## Key findings

- **Regime-dependent market dynamics:** Across specifications, the relationship
  between mineral markets and violent events switches between persistent calm and
  crisis regimes (monthly staying probabilities of 0.89–0.95, expected durations
  of 9–22 months). Key price variables reverse sign across regimes, a pattern a
  single-regime linear model averages towards zero.
- **Frequency versus lethality:** While mineral covariates account for most
  within-regime variation in monthly violent-event counts, fatalities split into
  a structured baseline regime ($R^2 = 0.82$) and a turbulent, high-casualty
  regime ($R^2 = 0.06$) driven by mass-atrocity spikes largely disconnected from
  monthly market variables.
- **Historical alignment:** Smoothed regime probabilities track documented
  security and market breaks, including the Second Congo War, the 2008 financial
  crisis, Dodd-Frank Section 1502, the 2018 Mining Code revision and cobalt peak,
  and the M23 resurgences, without break dates imposed a priori.
- **Data sourcing and robustness:** Main findings are cross-checked against
  upstream concentrate series (AsianMetal) and hand-transcribed Central Bank of
  the Congo (BCC) monthly production bulletins over shorter windows (2006–2025
  and 2011–2024).

## Methodological notes and limitations

This repository preserves the codebase submitted for the thesis (with minor path
and formatting cleanups for reproducibility). Four caveats should be kept in mind
when interpreting the outputs:

- **Association, not causality:** The models capture regime-specific co-movements
  rather than causal mechanisms.
- **Cointegration and inference:** Preliminary residual tests in the thesis
  compare Engle-Granger statistics against standard Dickey-Fuller critical
  values; under MacKinnon critical values for multiple $I(1)$ regressors, linear
  cointegration holds firmly for fatalities but not for the logarithmic event
  specification. A formal extension would rely on regime-dependent cointegration
  (e.g., Gregory-Hansen tests or MS-VECM).
- **Spatial aggregation and reporting bias:** Estimation uses national
  aggregates, which can conflate eastern artisanal conflict zones with southern
  industrial copper growth, and inherits ACLED's historical under-reporting in
  the late 1990s and early 2000s (audited in `src/Sexual_Violence.rmd`).
- **Copper concentrate proxy (AsianMetal):** The copper series used in the
  robustness specifications (`Copper Conc. TC 25%min CIF China`) tracks smelter
  treatment charges (TC) rather than a spot ore price. It is differenced in
  levels without logarithms in the univariate exploration; in the multivariate
  robustness overlap (June 2011–April 2024, *n* = 155), all values remain strictly
  positive (31.4–127.5 USD/t), as negative TCs occur only from June 2025 onwards.

## Repository layout

```text
.
├── assets/
│   └── Map_Conflicts_Events.jpg                 spatial overlap map (ACLED & CAMI)
├── data/
│   ├── Monthly_database_2505.xlsx               consolidated monthly database (see note below)
│   ├── ACLED_Sexual_Violence.xlsx               annual ACLED aggregates for reporting-bias audit
│   └── DATA.md                                  provenance, licences and coverage of every series
├── src/
│   ├── Univariate_2505.rmd                      exploratory analysis, CCF, Granger tests & correlations
│   ├── MS_1706_IMF_FRED_ICSG.Rmd                reference specification (IMF / FRED / ICSG)
│   ├── MS_1706_IMF_FRED_ICSG_BCC.Rmd            robustness: + BCC national production
│   ├── MS_1706_ASIANMETAL_IMF_FRED_ICSG.Rmd     robustness: + AsianMetal upstream series
│   ├── MS_1706_ASIANMETAL_IMF_FRED_ICSG_BCC.Rmd robustness: + both
│   ├── Mines_vs_Conflict.rmd                    interactive & static spatial mapping (Leaflet / sf)
│   └── Sexual_Violence.rmd                      ACLED sexual-violence reporting-bias audit
├── MT_Summary_ENG_AZNAR_Marius.pdf              6-page executive summary
├── LICENSE
└── README.md
```

## Requirements

The code runs in R (version 4.2 or later). Core time-series and econometric packages:

```r
install.packages(c("readxl", "dplyr", "vars", "tseries", "MSwM",
                   "car", "corrplot", "urca", "fUnitRoots", "aTSA", "lmtest"))
```

Optional packages for spatial mapping (`src/Mines_vs_Conflict.rmd`):

```r
install.packages(c("tidyverse", "sf", "leaflet", "leaflet.extras",
                   "htmltools", "htmlwidgets", "webshot2"))
```

## How to run

Open any `.Rmd` file in `src/` in RStudio and knit it. The univariate and
Markov-switching scripts read `../data/Monthly_database_2505.xlsx`; the reference
specification is `src/MS_1706_IMF_FRED_ICSG.Rmd`. `src/Sexual_Violence.rmd` runs
directly on the public workbook `../data/ACLED_Sexual_Violence.xlsx`.

## Data availability

The workbook in `data/` is provided so that the public part of the pipeline can
be reproduced. Two of the seven sheets are licensed and cannot be redistributed:

- **ICSG Monthly copper World** (copper mine production, International Copper Study Group)
- **Asian Metal Prices** (concentrate prices and copper TC, AsianMetal)

These two sheets contain only their column headers and a short notice. The
remaining sheets (ACLED national and eastern conflict series, IMF prices, FRED
diamond index, BCC production) are included. To run the full specifications,
obtain the two restricted series directly from the providers and paste them into
the matching sheets, keeping the headers unchanged. Raw geolocated ACLED events
and the CAMI mining cadastre GeoJSON used in `src/Mines_vs_Conflict.rmd` can be
downloaded directly from their public portals. Sources, terms and coverage for
every series are documented in [`data/DATA.md`](data/DATA.md).

## Licence

The code is released under the MIT Licence (see [`LICENSE`](LICENSE)). The
licence covers the source code only. The data remain under the terms of their
respective providers, as set out in `data/DATA.md`.

## Citation

Aznar, M. (2026). *Multivariate Time Series Analysis Applied on Strategic Mineral
Market Shocks and Conflict Intensity in the DRC*. Master's thesis, Facultat
d'Informàtica de Barcelona, Universitat Politècnica de Catalunya.
Available at: https://hdl.handle.net/2117/482138