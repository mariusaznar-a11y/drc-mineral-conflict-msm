# Data sources

This repository uses two Excel workbooks inside `data/` plus two external public
spatial datasets (not hosted here) for the cartographic script.

## 1. Consolidated monthly database (`Monthly_database_2505.xlsx`)

The consolidated database `Monthly_database_2505.xlsx` brings together six providers.
All series are monthly. The table below records, for each sheet, what it contains, how
it was obtained, the coverage and whether it is included in this repository.

| Sheet | Provider | Content | Coverage | In repo | Terms |
|---|---|---|---|---|---|
| ACLED Violent events | ACLED | Monthly count of violent events and sum of reported fatalities, national aggregate | 1997–2025 | Yes (monthly aggregates) | Free academic use with attribution to ACLED |
| ACLED Violent events East | ACLED | Same, restricted to the eastern provinces (included for regional extensions) | 1997–2025 | Yes (monthly aggregates) | Free academic use with attribution to ACLED |
| IMF Prices | IMF | Spot prices of gold, tin, copper and cobalt | 1990 onwards | Yes | Public, IMF Primary Commodity Prices |
| FRED Diamond Prices | FRED / US BLS | Diamond import price index (series IP7102) | 1992 onwards | Yes | Public domain (US BLS via FRED) |
| BCC Monthly Prod | Banque Centrale du Congo | National mining production, transcribed from the bank's PDF bulletins | 2006–2025 | Yes | Public bulletins, transcribed by the author |
| ICSG Monthly copper World | International Copper Study Group | Copper mine production by country, with a rest-of-world figure | 1990–2025 | **No (withheld)** | Licensed, redistribution not permitted |
| Asian Metal Prices | AsianMetal | Concentrate prices for tantalum, tin, tungsten and cobalt, plus copper concentrate treatment charges (TC) | 2004–2026 | **No (withheld)** | Licensed, redistribution not permitted |

### Note on the AsianMetal copper series

The copper column in `Asian Metal Prices` (`Moyenne de Price Data-Copper Conc. TC 25%min CIF China USD/mt-Mid`) measures **smelter treatment charges (TC)** rather than a spot ore price. Treatment charges move inversely to concentrate scarcity and turn negative from June 2025 onwards. In the univariate script (`src/Univariate_2505.rmd`), the full series is differenced in levels without a logarithmic transformation. In the multivariate robustness specifications (`src/MS_1706_ASIANMETAL_*.Rmd`), the complete-case overlap is bounded by the AsianMetal cobalt series (June 2011 to April 2024, *n* = 155), over which all copper TC values remain strictly positive (31.4 to 127.5 USD/t).

### Obtaining the restricted series

- **ICSG copper production**: request the monthly copper mine production figures from
  the International Copper Study Group at <https://icsg.org>. Paste the values into the
  sheet `ICSG Monthly copper World`, keeping the existing column headers.
- **AsianMetal upstream series**: subscribe to AsianMetal at
  <https://www.asianmetal.com> and retrieve the series listed in the header of the
  sheet `Asian Metal Prices`. Paste the values into that sheet, keeping the headers.

Once both sheets are filled, every time-series specification in `src/` can be reproduced.

## 2. Annual sexual-violence aggregates (`ACLED_Sexual_Violence.xlsx`)

| Sheet | Provider | Content | Coverage | In repo | Terms |
|---|---|---|---|---|---|
| ACLED Annual Violent events | ACLED | Annual count of violent events in the DRC | 1997–2025 | Yes (annual aggregates) | Free academic use with attribution to ACLED |
| ACLED Annual Sexual V | ACLED | Annual count of events coded as sexual violence in the DRC | 1997–2025 | Yes (annual aggregates) | Free academic use with attribution to ACLED |

Used by `src/Sexual_Violence.rmd` to document ACLED's historical reporting-bias trend (Chapter 6 of the thesis).

## 3. Spatial datasets for mapping (`src/Mines_vs_Conflict.rmd`)

The two spatial inputs required to regenerate the interactive and static overlap maps are not hosted in this repository (due to file size and ACLED's terms against redistributing raw event-level records):

- **ACLED geolocated violent events**: export event-level DRC records (battles, violence against civilians, explosions/remote violence) directly from the ACLED Data Export Tool (<https://acleddata.com/conflict-data/data-export-tool>).
- **DRC Mining Cadastre (CAMI)**: retrieve spatial permit geometries (GeoJSON) from the official Congolese Mining Cadastre Portal (<https://drclicences.cami.cd/>).

## Attribution for ACLED

Armed Conflict Location and Event Data Project (ACLED). Data exported for the DRC and
aggregated to monthly and annual series for this study. See <https://acleddata.com> for
the data and the terms of use.