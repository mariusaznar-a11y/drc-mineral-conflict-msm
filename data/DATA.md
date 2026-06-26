# Data sources

The consolidated database `Monthly_database_2505.xlsx` brings together six providers.
All series are monthly. The table below records, for each sheet, what it contains, how
it was obtained, the coverage and whether it is included in this repository.

| Sheet | Provider | Content | Coverage | In repo | Terms |
|---|---|---|---|---|---|
| ACLED Violent events | ACLED | Monthly count of violent events and sum of reported fatalities, national aggregate | 1997 onwards | Yes (monthly aggregates) | Free academic use with attribution to ACLED |
| ACLED Violent events East | ACLED | Same, restricted to the eastern provinces | 1997 onwards | Yes (monthly aggregates) | Free academic use with attribution to ACLED |
| IMF Prices | IMF | Spot prices of gold, tin, copper and cobalt | 1990 onwards | Yes | Public, IMF Primary Commodity Prices |
| FRED Diamond Prices | FRED / US BLS | Diamond import price index (series IP7102) | 1992 onwards | Yes | Public domain (US BLS via FRED) |
| BCC Monthly Prod | Banque Centrale du Congo | National mining production, transcribed from the bank's bulletins | 2006 onwards | Yes | Public bulletins, transcribed by the author |
| ICSG Monthly copper World | International Copper Study Group | Copper mine production by country, with a rest-of-world figure | 1990 onwards | **No (withheld)** | Licensed, redistribution not permitted |
| Asian Metal Prices | AsianMetal | Concentrate prices for tantalum, tin, tungsten ores and copper, cobalt concentrates | 2004 onwards | **No (withheld)** | Licensed, redistribution not permitted |

## Obtaining the restricted series

- **ICSG copper production**: request the monthly copper mine production figures from
  the International Copper Study Group at <https://icsg.org>. Paste the values into the
  sheet `ICSG Monthly copper World`, keeping the existing column headers.
- **AsianMetal concentrate prices**: subscribe to AsianMetal at
  <https://www.asianmetal.com> and retrieve the series listed in the header of the
  sheet `Asian Metal Prices`. Paste the values into that sheet, keeping the headers.

Once both sheets are filled, every specification in `src/` can be reproduced.

## Attribution for ACLED

Armed Conflict Location and Event Data Project (ACLED). Data exported for the DRC and
aggregated to monthly series for this study. See <https://acleddata.com> for the data
and the terms of use.
