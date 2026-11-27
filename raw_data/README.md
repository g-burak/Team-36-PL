# RAW DATA - never edited

Countries: USA, GBR, DEU, FRA, JPN, KOR. Years: 2015-2024.
Industries: K = Financial and insurance activities, P = Education, _T = All industries (ISIC Rev. 4).

### data_v1

**VC investment (OECD.AI)** — columns: Country, INDUSTRY, STAGE (VC), Sum_of_deals (USD millions), Year 2012-2026

- `OECD.AI/US.csv`, `UK.csv`, `Germany.csv`, `France.csv`, `Japan.csv`, `Korea.csv` / VC investment in AI startups, Financial & insurance and Education, one file per country / OECD.AI
- `OECD.AI/All countries.csv` / Same two industries, all countries combined (world total, not just our 6) / OECD.AI
- `All industries VC investments.csv` / VC investment in AI startups, all industries, all 6 countries in one file / OECD.AI

**Gross value added (OECD STAN)** — national currency, millions

- `Real_GVA.csv` / Real GVA, industries K and P, chained 2020 prices, 2015-2025 / OECD STAN
- `Nominal GVA.csv` / Nominal GVA (current prices), industries K and P, 2014-2025 / OECD STAN
- `All industries GVA.csv` / Real GVA, all industries total, chained 2020 prices, 2014-2025 / OECD STAN
- `All industries Nominal GVA.csv` / Nominal GVA, all industries total, 2014-2025 / OECD STAN

**Employment (OECD National Accounts, Table 7)** — persons, thousands

- `Employment_Sectors.csv` / Total employment, industries K and P, 2015-2025 / OECD National Accounts, Table 7
- `All Industries Employment.csv` / Total employment, all industries, 2014-2025 / OECD National Accounts, Table 7

**Exchange rates**

- `Exchange Rates.csv` / Annual average exchange rate, national currency per USD (EUR, GBP, JPY, KRW), 2014-2025 / OECD National Accounts

### Things to know before cleaning

- VC data is in USD; GVA is in each country's own currency — convert with `Exchange Rates.csv` before comparing.
- OECD SDMX files (GVA, employment, exchange rates) have many code columns plus empty `Unnamed` columns; the useful ones are REF_AREA, ACTIVITY, TIME_PERIOD, OBS_VALUE.
- `Real_GVA.csv` and `Employment_Sectors.csv` also contain Australia (AUS) — drop it.
- Latest years are uneven: USA stops at 2023-2024, GBR education GVA stops at 2023; some recent values are estimates (OBS_STATUS E) or provisional (P).
- VC 2026 is a partial year. A few country-industry-years are missing rows in the OECD.AI files (likely zero deals).
