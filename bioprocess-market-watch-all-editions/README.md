# Bioprocess Market Watch, all editions

Monthly counts of EMA authorisations, FDA approvals and warning letters, industry trials with biologics by territory, ANVISA and PMDA registrations and EU imports under heading 8419.89, one file per edition.

Bioprocess Market Watch is a monthly report by crida studio built on open data from the EMA, the FDA, ClinicalTrials.gov, Eurostat, ANVISA and the PMDA. It counts medicine approvals, clinical trials with biologics and equipment imports into the EU, and explains what they mean for anyone selling bioprocess equipment or services in Europe. Here are all the editions, newest first, with the data behind each one.

Published by crida studio (Caldes de Malavella, Girona, Spain) on 2026-11-06, last updated on 2026-11-06.
Web page with the charts, the analysis and the other languages: https://www.crida.studio/en/insights/guides/bioprocess-market-watch/

## Files

- data/observatori-bioproces-2026-01.csv
- data/observatori-bioproces-2026-01.json
- data/observatori-bioproces-2026-02.csv
- data/observatori-bioproces-2026-02.json
- data/observatori-bioproces-2026-03.csv
- data/observatori-bioproces-2026-03.json
- data/observatori-bioproces-2026-04.csv
- data/observatori-bioproces-2026-04.json
- data/observatori-bioproces-2026-05.csv
- data/observatori-bioproces-2026-05.json
- data/observatori-bioproces-2026-06.csv
- data/observatori-bioproces-2026-06.json
- data/observatori-bioproces-2026-07.csv
- data/observatori-bioproces-2026-07.json
- data/observatori-bioproces-2026-08.csv
- data/observatori-bioproces-2026-08.json
- data/observatori-bioproces-2026-09.csv
- data/observatori-bioproces-2026-09.json
- data/observatori-bioproces-2026-10.csv
- data/observatori-bioproces-2026-10.json

Period covered: 2025-01-01/2026-09-30.

Geographic coverage: Europe, United States, Asia and Latin America.

## Method

Edition prepared in November 2026 with the data for its period. All sources were downloaded on 1 November 2026 and the data run to 30 September 2026, except Eurostat, which runs to July, and the PMDA, to February. These are counts of official records, not equipment sales, and recent months may still rise. The list below gives the exact query, download date and limits for each source.

EMA, medicines table (https://www.ema.europa.eu/en/medicines/download-medicine-data). File medicines-output-medicines_json-report_en.json of the medicines table on the Download medicine data page, with the keys category, marketing_authorisation_date and biosimilar. Rows with category equal to Human and marketing_authorisation_date within the month. Biosimilars are the subset with biosimilar equal to Yes. Downloaded on 2026-11-01. Centralised procedure medicines only. Counted by marketing authorisation date, including medicines later withdrawn. Includes generics and biosimilars. The table flags biosimilars but does not single out other biologics. The EMA updates the file twice a day and figures may shift slightly.

FDA, CDER novel drug approvals (https://www.fda.gov/drugs/novel-drug-approvals-fda/novel-drug-approvals-2026). Table on the Novel Drug Approvals page for 2025 and 2026, one row per approval, counted by the month in the Approval Date column. Downloaded on 2026-11-01. New molecular entities and new therapeutic biological products approved by CDER only. Excludes generics, biosimilars and new indications for products already approved.

FDA, CBER biologics license approvals (https://www.fda.gov/vaccines-blood-biologics/development-approval-process-cber/2026-biological-license-application-approvals). Table on the Biological License Application Approvals page for 2025 and 2026, one row per license, counted by the month in the Approval Date column. Downloaded on 2026-11-01. New CBER licenses, such as vaccines, blood products and gene therapies, plus some diagnostic reagents and tests licensed as BLAs. Excludes supplements to licenses already approved. Approvals from the last few weeks may not be on the page yet.

FDA, warning letters (https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/compliance-actions-and-activities/warning-letters). Full table on the Warning Letters page, 3,779 letters on the download date, read through the table's own data endpoint with the same columns as the XLSX export. Rows with Issuing Office CDER or CBER and CGMP in Subject, counted by the month of Letter Issue Date. Downloaded on 2026-11-01. The FDA posts each letter days or weeks after issuing it, so recent months may still rise. Only CDER and CBER letters count, not those from other FDA centers and offices such as foods, medical devices, veterinary medicine or inspections. The subject is set by the FDA and mixes finished drugs, active ingredients and biologics. The page's XLSX export returns at most 1,000 rows, so it was not used.

ClinicalTrials.gov, API v2 (https://clinicaltrials.gov/api/v2/studies). ClinicalTrials.gov API v2, /api/v2/studies with countTotal=true, pageSize=1 and fields=NCTId, reading totalCount. For each month, filter.advanced equal to AREA[StartDate]RANGE[2026-09-01,2026-09-30] AND AREA[StudyType]INTERVENTIONAL AND AREA[LeadSponsorClass]INDUSTRY AND AREA[InterventionType]BIOLOGICAL AND AREA[LocationCountry]COVERAGE[FullMatch]"Spain", where the last term is replaced by the territory's country or an OR of its countries, and dropped for the world. Europe is the 27 EU member states plus the United Kingdom, Switzerland, Norway and Iceland. Asia is Japan, China, India and South Korea. Latin America is Brazil, Mexico, Argentina, Colombia and Chile. Downloaded on 2026-11-01. A count of study records, not of equipment demand. Each study falls in the month of its start date, which in some records is still an estimate. A study with sites in several countries counts in each country, so the countries add up to more than the territory total. Many studies are registered weeks after they start, so recent months may rise. The intervention type is chosen by whoever registers the study and many antibodies are registered as DRUG, so the count falls short. Database updated on 30 October 2026.

Eurostat, Comext DS-045409 (https://ec.europa.eu/eurostat/web/international-trade-in-goods/database). Comext dissemination API, ec.europa.eu/eurostat/api/comext/dissemination/statistics/1.0/data/DS-045409 with freq=M, reporter set to each of the 27 member states, partner=WORLD, product=841989, flow=1 (imports), indicators=VALUE_IN_EUROS and sinceTimePeriod=2024-01. The EU27 total is the sum of the 27 states and is only computed for months with data for all 27. Downloaded on 2026-11-01. Subheading 8419.89 covers other machinery, plant and laboratory equipment for treating materials through a change of temperature, and includes much equipment that is neither a bioreactor nor a fermenter. These are each state's imports from any country, including other EU states, in current euros. The latest month with data for all 27 states within the edition period is July 2026, and Eurostat may revise the figures. Data updated on 16 October 2026.

ANVISA, open medicines data (https://dados.anvisa.gov.br/dados/). File DADOS_ABERTOS_MEDICAMENTOS.csv in the ANVISA open data directory, Latin-1 encoded and semicolon separated. Rows with CATEGORIA_REGULATORIA equal to Biológico, counted once per NUMERO_REGISTRO_PRODUTO, by the month of DATA_FINALIZACAO_PROCESSO. Downloaded on 2026-11-01. The file has no registration date column, so the process completion date is used. The file repeats rows for the same registration and each registration number is counted once. It includes registrations now inactive and drops dates with impossible years. File updated on 13 October 2026, and the months since then are not given because they are not complete yet.

PMDA, list of approved drugs (https://www.pmda.go.jp/english/review-services/reviews/approved-information/drugs/0002.html). PDF «April 2004 to February 2026 [3.06 MB]» linked from the List of Approved Products page, converted to text with pdftotext. One entry per number in each New Drugs Approved section, assigned to a fiscal year by approval date. Downloaded on 2026-11-01. Counts new approvals and partial changes, such as new indications or doses, not only new active ingredients. One entry may group several presentations. The PDF runs to February 2026 and the current fiscal year is partial. It is context and is not compared month by month.

## Sources

- EMA, medicines table: https://www.ema.europa.eu/en/medicines/download-medicine-data
- FDA, CDER novel drug approvals: https://www.fda.gov/drugs/novel-drug-approvals-fda/novel-drug-approvals-2026
- FDA, CBER biologics license approvals: https://www.fda.gov/vaccines-blood-biologics/development-approval-process-cber/2026-biological-license-application-approvals
- FDA, warning letters: https://www.fda.gov/inspections-compliance-enforcement-and-criminal-investigations/compliance-actions-and-activities/warning-letters
- ClinicalTrials.gov, API v2: https://clinicaltrials.gov/api/v2/studies
- Eurostat, Comext DS-045409: https://ec.europa.eu/eurostat/web/international-trade-in-goods/database
- ANVISA, open medicines data: https://dados.anvisa.gov.br/dados/
- PMDA, list of approved drugs: https://www.pmda.go.jp/english/review-services/reviews/approved-information/drugs/0002.html

## Licence

CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). Credit crida studio and link to https://www.crida.studio/en/insights/guides/bioprocess-market-watch/. The source data keep the terms of each source.

## How to cite

crida studio (2026). Bioprocess Market Watch, all editions. https://www.crida.studio/en/insights/guides/bioprocess-market-watch/

## Contact

hola@crida.studio

## Also on Harvard Dataverse

The same dataset, with a permanent identifier: https://doi.org/10.7910/DVN/LRHYTC
