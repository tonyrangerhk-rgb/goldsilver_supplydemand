# World Silver & Gold Survey dashboard v2: data sources

Output: `/workspace/output/world_silver_gold_survey_v2.html` (one self-contained HTML, data inline).
Rebuild: `python3 build_data.py && python3 assemble.py` (raw downloads are in `raw/`).

## Silver page
- Charts 1 to 6: the user's original World Silver Survey 2026 dashboard (Metals Focus / Silver Institute appendices). The data is unchanged. Charts 1 to 4 now also have a 3D pie view by year.
- Chart 7, silver trade: UN Comtrade public preview API, `https://comtradeapi.un.org/public/v1/preview/C/A/HS?period=Y&cmdCode=7106&flowCode=M|X&partnerCode=0&motCode=0&customsCode=C00`.
  - Annual data, 2016 to 2025. 2025 is incomplete; for example, the UAE and Vietnam have no 2025 data yet.
  - The figures are what each reporter declares, so they are reporter-based: imports are mostly CIF and exports FOB.
  - Value is in US$. Weight is the declared net weight; it is missing for some reporters, for example Mexico and the UK in some years.
  - Silver shipped in concentrate (HS 2616) is not included.
  - Reporter names come from `https://comtradeapi.un.org/files/v1/app/reference/Reporters.json`. Group reporters are excluded.

## Gold page (v3: WGC Goldhub Excel files, signed in)
- **Files** (copied to `raw/`):
  - `GDT_Q326.xlsx`: WGC Gold Demand Trends Q3 2026 tables, data as of 2026-09-30. Sheets used: Gold Balance, Jewellery, Bar and Coin. Downloaded from https://www.gold.org/goldhub/data/gold-demand-by-country.
  - `mine.xlsx`: Gold Mining Production Volumes Data 2025 (Metals Focus), sheet "Mine production data". Downloaded from https://www.gold.org/goldhub/data/gold-production-by-country.
- **0, global supply and demand**: Gold Balance sheet, 2016–2025 (the file starts in 2010). It includes recycled gold, net producer hedging, technology, ETFs, central banks, and OTC and other. OTC and other is WGC's balancing item and can be negative.
- **1 and 3, mine production by country and region**: WGC / Metals Focus, 2016–2025, one basis for every year. Chart 1 shows the top 20 named countries ranked on 2025 output ("Other" rows are excluded). Chart 3 uses WGC's seven regional subtotals, including their "Other" countries. WGC puts Türkiye in Asia.
  - Unallocated = Gold Balance "Mine Production" minus the country table TOTAL, about 29 to 65 t a year, so regional totals add up to the global figure.
  - This replaces the earlier USGS/OWID and web-map data. The extra "2025 · WGC" pie option was dropped because it became redundant.
- **2 and 4, consumer demand by country and region**: Jewellery (jewellery consumption) and Bar and Coin sheets, tonnes, 2016–2025. Chart 2 shows the top 20 named countries ranked on 2025 jewellery plus bar & coin. Aggregates such as Other Middle East and Europe ex CIS are not ranked.
  - Regions are my grouping, not WGC's.
  - Asia = South Asia + Greater China + Japan/Korea/SE Asia + Middle East excluding Egypt.
  - Egypt goes to Africa. Türkiye and Europe ex CIS go to Europe. Russia goes to CIS. Australia goes to Oceania. Brazil goes to C&S America. The US, Canada and Mexico go to North America.
  - Each year's regions plus "Other & stock change" add up to the WGC world total, within ±1.5 t.
  - Note that the Q3 2026 file revises earlier editions (for example India jewellery 2025: 440.7 t here vs 430.5 t in the FY2025 web table).
- **5, top 20 gold mines in 2025**: MINING.COM, "World's top 20 largest gold mines (2026 Updated)", 2026-03-25, S&P Global data. Production is in koz on a 100% mine basis. Year-on-year changes are copied from the article. Sukari's figure ("5000koz") is a misprint in the source, so it is omitted. Coordinates are approximate.
- **6, top 20 gold producers in 2025**: company 2025 results, as compiled by farmonaut.com. The Newmont, Agnico Eagle and Barrick figures were cross-checked against the companies' own releases. The basis differs by company (attributable, payable, total or gold-equivalent), and three companies use June fiscal years. 2025 only.
- **7, gold trade**: UN Comtrade public API, HS 7108, 2016–2025 (2025 incomplete). Same method as silver.

## Remaining gaps
- Country-level consumer demand covers only jewellery and bar & coin. WGC publishes no country split for technology, ETFs or central banks. Central banks, ETFs and OTC appear only in the global chart 0. Gold recycling has no country data either.
- Switzerland has bar & coin only, with no jewellery series. Australia has no data for 2016–2020 (WGC starts in 2021). Sri Lanka has no bar & coin series (not in the top 20). Negative values (for example France bar & coin in 2024) are shown as 0 in charts.
- Mine production has no company-level history. Top 20 mines and companies are 2025 only, from secondary sources, and bases differ across companies.
- WGC's country table does not cover the whole global mine production figure. The "Unallocated" band is shown explicitly.
- Trade data (UN Comtrade): 2025 is incomplete; UAE has no gold data for 2024–2025; some reporters give no net weight (n/a); silver in concentrate is excluded.

## v4 changes (2026-11-28)
- Title 「白銀黃金世界供需表」 / "World Silver & Gold Supply and Demand" (h1 and <title>, both languages).
- zh-HK / English toggle (top right, saved in localStorage key `wsg_lang`); all UI text, tooltips, legends, notes, source/gap boxes are bilingual. Dataset names (company, mine, country) stay in English.
- Charts 1–4 (silver and gold): line charts replaced by stacked bars (2016–2025; country charts show top 10 + Other countries; hover shows segment values, % of year total, year total, and which countries are in "Others"). The 3D pie toggle is unchanged.
- Gold chart 6 fix: root cause was the Top 20 company list losing its field names in build_data.py (rows were arrays, the page read `.n/.moz`) → undefined/NaN. Fixed in build_data.py; the data values are unchanged.
- China: present in WGC mine production (#1, 384.3 t in 2025). Chart 5 (single mines, MINING.COM/S&P) has no Chinese mine because Chinese output is spread over many small/mid mines; Zijin (#6) and Shandong Gold (#11) are in chart 6. Note added on-page under chart 5.
- Tools: tools/check4.js (console errors, undefined/NaN scan in both languages), tools/shots4.js (wss4_*), tools/legend4.js (legend/segment colours), tools/persist.js (language persistence).

## v5 changes (2026-11-28)
- Charts 1–4 (silver and gold): default view is again the line chart; stacked bars removed. New heatmap view (rows = countries/regions, columns = 2016–2025, colour = value). Views: 折線圖 / 熱力圖 / 3D 圓餅圖 (Line / Heatmap / 3D pie). Heatmap hover shows name, year, value and % of that year's chart total; a colour-scale legend is included. 3D pie toggle unchanged.
- Chart 6 (silver and gold): country filter by company HQ / listing country. Dual labels (e.g. Fresnillo: United Kingdom / Mexico) appear under either country. The pie, list and footer total update with the filter.
- Silver chart 6 HQ countries were not in World Silver Survey Appendix 12a, so they were added from public company information (filter only; production figures unchanged):
  - Fresnillo: United Kingdom / Mexico (LSE-listed; Mexican operations — same treatment as gold chart 6)
  - KGHM Polska Miedź: Poland; Polymetal JSC: Russia (WSS note: wholly owned by Mangazeya JSC)
  - Newmont Corporation, Coeur Mining, Hecla Mining: United States; Southern Copper: United States (Phoenix HQ)
  - Pan American Silver, San Cristobal Mining, First Majestic Silver, Teck Resources: Canada (San Cristobal Mining: head office Canmore, Alberta, sancristobalmining.com; Vancouver / BC corporation, OSC)
  - Glencore: Switzerland; Hindustan Zinc: India; CODELCO: Chile; BHP: Australia
  - Buenaventura, Volcan Compañía Minera: Peru; Industrias Peñoles: Mexico; Boliden: Sweden
  - Nexa Resources: Luxembourg / Brazil (official HQ Luxembourg, 2025 Annual Report / Form 20-F; controlling shareholder Votorantim S.A., office in São Paulo)
- Gold chart 6 uses the existing `home` field (e.g. "South Africa / UK", "UK (West Africa)" → United Kingdom, "UK / Mexico").
- Gold chart 5 now matches silver chart 5: company (owner/operator) filter, view chips (World / Americas / Mexico / Eurasia / Australia), zoom/pan, and an attributable-output box when a company is selected. Ownership shares are parsed from the existing MINING.COM / S&P owner strings (e.g. Newmont 38.5% of Nevada Gold Mines). Mines with no displayed output (Sukari) are omitted from the attributable total.

## v6 changes (2026-11-28)
- Gold chart 5 is a Top 25, not a Top 30. MINING.COM, "World's top 20 largest gold mines (2026 Updated)", 2026-03-25 (S&P Global data, 2025 output, koz, 100% mine basis) only publishes a top 20 plus five "Notable omissions". Those five are added as ranks 21–25, on the same basis. Ranks 26–30 are not in that ranking. Other lists (company reports, GlobalData-style compilations) use different bases (attributable vs 100%, gold vs gold-equivalent, complexes split or combined), so they were not mixed in.
- Ranks 21–25, all from that MINING.COM "Notable omissions" line:
  - 21 Tasiast, Mauritania, Kinross Gold 100%, 500 koz (tied with Sukari). Ownership: Kinross 2025 AIF / TMLSA, 100%. Kinross reports 503,429 oz for 2025 (company basis; the chart keeps the S&P/MINING.COM 500 koz). Coordinates approx. 20.57, −15.50 (Mindat / public locators).
  - 22 Fruta del Norte, Ecuador, Lundin Gold 100%, 498.3 koz. Ownership: Lundin Gold 2025 AIF / company site, 100%. Coordinates approx. −3.83, −78.60.
  - 23 Meadowbank, Canada, Agnico Eagle 100%, 493.3 koz. Agnico reported 493,314 oz for the Meadowbank Complex in 2025 (ore from Amaruq, milled at Meadowbank). Coordinates are the approximate location of Amaruq (65.42, −96.70).
  - 24 Geita, Tanzania, AngloGold Ashanti 100%, 492 koz (matches AngloGold's 492,000 oz). Ownership: AngloGold Ashanti Geita page / 2025 technical report, 100%. Coordinates approx. −2.87, 32.19 (process plant in AGA technical report).
  - 25 Tarkwa, Ghana, Gold Fields 90% · Ghana government 10%, 488 koz. Ownership: Gold Fields Ghana / Tarkwa disclosures, 90/10. Coordinates approx. 5.32, −2.01.
  - Year-on-year changes for 21–25 are not given in the MINING.COM omissions line, so they are left blank.
- Sukari (#20): the article's "5000koz" typo is now shown as 500 koz, with a note. AngloGold Ashanti reported 500,000 oz; Tasiast is also 500 koz in the same article. The article ranked Sukari #20 and listed Tasiast just outside. Sukari is no longer a dashed/blank point, and it is included in AngloGold's attributable total.
- Company filter, attributable box, view chips and zoom/pan still apply to all 25 mines. New names in the company filter: Lundin Gold; Kinross now also matches Tasiast; Agnico Eagle also Meadowbank; AngloGold Ashanti also Geita and Sukari; Gold Fields also Tarkwa (90%).
