# Provenance

Retrieved 2026-08-08 by `colab_pack/fetch_africa_data.py`; displacement.csv again on
2026-12-29, when its country codes were corrected (55 African origins instead of 22).

All sources are open and require no account. Re-running the script
regenerates every table from scratch.

| Table | Source |
|---|---|
| ISO-3166 with regional codes | <https://raw.githubusercontent.com/lukes/ISO-3166-Countries-with-Regional-Codes/master/all/all.csv> |
| UN DESA International Migrant Stock 2020, Table 1 | <https://www.un.org/development/desa/pd/sites/www.un.org.development.desa.pd/files/undesa_pd_2020_ims_stock_by_sex_destination_and_origin.xlsx> |
| World Bank indicator SM.POP.NETM | <https://api.worldbank.org/v2/en/indicator/SM.POP.NETM?downloadformat=csv> |
| World Bank indicator SP.POP.TOTL | <https://api.worldbank.org/v2/en/indicator/SP.POP.TOTL?downloadformat=csv> |
| World Bank indicator SP.URB.TOTL.IN.ZS | <https://api.worldbank.org/v2/en/indicator/SP.URB.TOTL.IN.ZS?downloadformat=csv> |
| World Bank indicator NY.GDP.PCAP.CD | <https://api.worldbank.org/v2/en/indicator/NY.GDP.PCAP.CD?downloadformat=csv> |
| World Bank indicator SL.UEM.TOTL.ZS | <https://api.worldbank.org/v2/en/indicator/SL.UEM.TOTL.ZS?downloadformat=csv> |
| UNHCR Refugee Data Finder API | <https://api.unhcr.org/population/v1/population/> |

## Transformations applied

- **migration_corridors.csv** — UN DESA Table 1 (both sexes) melted from
  year columns to long form; rows with zero or missing stock dropped;
  joined to ISO-3166 on M49 code, which drops the workbook's regional and
  development-group aggregate rows (keeping them would double count);
  restricted to African countries of origin; same-country pairs removed.
- **country_indicators.csv** — World Bank API, African countries only,
  1990-2023, one column per indicator, joined on ISO3 and year.
- **displacement.csv** — UNHCR API for 2022, each African country of
  origin broken down by country of asylum. Later years are not yet
  populated for the bilateral breakdown. UNHCR uses its own country codes;
  they are matched to ISO3 through its country list, and the totals by
  origin are checked against UNHCR's.
- **country_meta.csv** — ISO-3166 with UN M49 codes and region labels,
  used as the join key throughout.

## Known limits

- Migrant stock is a *stock*, not a flow: it counts people living outside
  their country of birth at a point in time, not moves during a period.
- Stocks are estimates built from censuses and registers of differing
  quality; coverage is weakest exactly where administrative capacity is
  weakest.
- UN DESA reports at five-year intervals, so nothing here supports a claim
  about a specific year between those points.
- UNHCR counts people under its mandate, which is not all displaced people.
