# ONS Census 2021 industry and occupation at Lower-layer Super Output Area (LSOA) 2021

<p class="layer-short">Census 2021 Industry and Occupation</p>

`dem_ons_lsoa_industry_occupation_2021`<button class="md-clipboard md-icon" data-clipboard-text="dem_ons_lsoa_industry_occupation_2021" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/dem_ons_lsoa_industry_occupation_2021.png" alt="Styling preview of dem_ons_lsoa_industry_occupation_2021" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/dem_ons_lsoa_industry_occupation_2021.png" alt="Styling preview of dem_ons_lsoa_industry_occupation_2021" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for National Statistics (ONS), Census 2021, England and Wales.
- From 10 December 2026 also ONS Census 2021 TS063 Occupation, 10 categories (version 1; Nomis metadata ts063-2021-1.txt, issued 8 December 2022), from Nomis, downloaded 9 December 2026: bulk file census2021-ts063.zip (3,721,824 bytes; member census2021-ts063-lsoa.csv, counts) and the Nomis API dataset NM_2080_1 for LSOA 2021 (measures value and percent). Loaded: the counts and percentages of the 9 major groups of SOC 2020 and the total in employment (columns occ_…_count, occ_…_perc and total_occupation_pop_count). Counts and percentages as published; nothing recomputed or rounded. The bulk file and the API give the same count in every LSOA.

**DOCUMENTATION**
{: .sec-label }

- ONS dataset (TS060, Industry) : https://www.ons.gov.uk/datasets/TS060/editions/2021/versions/1
- ONS dataset (TS063, Occupation) : https://www.ons.gov.uk/datasets/TS063/editions/2021/versions/1
- Nomis dataset (TS063) : https://www.nomisweb.co.uk/datasets/c2021ts063
- Nomis bulk file : https://www.nomisweb.co.uk/output/census/2021/census2021-ts063.zip
- Nomis API (NM_2080_1) : https://www.nomisweb.co.uk/api/v01/dataset/NM_2080_1.data.csv
- SIC 2007 classification : https://onsdigital.github.io/dp-classification-tools/standard-industrial-classification/ONS_SIC_hierarchy_view.html
- SOC 2020 classification : https://onsdigital.github.io/dp-classification-tools/standard-occupational-classification/ONS_SOC_hierarchy_view.html

**DEFINITIONS**
{: .sec-label }

- "Industry: The industry in which a person aged 16 years and over works refers to the type of economic activity of their employer or business. Coded using the UK Standard Industrial Classification (SIC) 2007." (ONS Census 2021 Industry variable)
- "Occupation: The occupation of a person aged 16 years and over describes the type of work they do. Coded using the UK Standard Occupational Classification (SOC) 2020." (ONS Census 2021 Occupation variable)
- TS063: "It classifies people who were in employment between 15 March and 21 March 2021, by the SOC code that represents their current occupation." (Nomis metadata ts063-2021-1.txt)

**SCOPE**
{: .sec-label }

- England and Wales.
- Base population: usual residents aged 16+ in employment the week before Census Day.
- Industry: 8 groups, by sex (TS060, loaded first). Occupation: the 9 major groups of SOC 2020 (TS063, added 10 December 2026).

**CRS**
{: .sec-label }

- EPSG:27700.

**LICENCE**
{: .sec-label }

- Open Government Licence v3.0.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- 9 geometries repaired on 23 September 2026 to meet the geometry validity rules: Stockport 006C (E01005866), Bristol 027B (E01014674), Thurrock 001C (E01015946), Dorset 008C (E01020541), Colchester 021C (E01021733), Wyre Forest 007C (E01032465), Swale 007G (E01032655), North Somerset 026D (E01032668), Chichester 012H (E01035327). Each outline touched itself at a single point, enclosing a void as part of the outer boundary; the void is now drawn as a separate hole. Areas are unchanged.
- The occupation columns (TS063, added 10 December 2026) and the industry columns (loaded earlier) come from different loads: total_occupation_pop_count, TS063's published total, equals total_industry_pop_count in 5,961 of 35,672 LSOAs and is within 5 of it in 34,130. Use total_occupation_pop_count with the occupation columns and total_industry_pop_count with the industry columns.
- TS063 percentages are as Nomis publishes them, rounded to one decimal place, so across the 9 groups they need not add to exactly 100.
- "As Census 2021 was during a unique period of rapid change, take care when using this data for planning purposes." (Nomis metadata ts063-2021-1.txt, quality statement)
- 1 geometry replaced on 11 December 2026: Bristol 008E (E01014496). Its outline ran out into the Severn estuary (128.79 sqkm, against 7.39 sqkm for the same LSOA in uk_baseline.adm_ons_lsoa_boundary_2021); it is now the outline from that boundary layer. area_ha recalculated from the new outline; no other row changed.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm` — House of Commons Library readable MSOA name, joined at load on msoa21cd from House of Commons Library MSOA Names v2.3 (13 February 2026). Open Parliament Licence.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- dem_ons_lsoa21_census_industry_occupation_2021 (equal): the industry counts and percentages (8 groups, persons, female and male, with their totals), the 9 occupation counts and percentages, and total_employed_16_plus (here total_occupation_pop_count); same names, except our percentages end in _perc where place_plus's end in _percent and our occupation columns start occ_. Our occupation percentages are ONS's own, rounded to one decimal place; place_plus works its occupation percentages out from the counts (they agree to one decimal place).
- dem_ons_lsoa21_census_occupation_2021 (equal): the 9 occupation counts and percentages and total_employed_16_plus, as above.

**LOADED INTO uk_baseline**
{: .sec-label }

- Data: Census Day 21 March 2021.
- TS063 occupation columns added by PNC, 10 December 2026.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `FID` | `bigint` |  |
| `lsoa21cd` | `text` | Source field "LSOA21CD"; ONS GSS 9-character LSOA 2021 code. |
| `lsoa21nm` | `text` | Source field "LSOA21NM"; human-readable LSOA 2021 name. |
| `geom` | `geometry(MultiPolygon,27700)` | MultiPolygon in EPSG:27700. Boundary geometry joined at load. |
| `msoa21cd` | `text` | Joined at load from ONS LSOA->MSOA lookup; 2021 MSOA GSS code. |
| `msoa21nm` | `text` | Joined at load from ONS LSOA->MSOA lookup; 2021 MSOA name. |
| `lad22cd` | `text` | Local Authority District 2022 code, best-fit assigned from the feature's Middle Layer Super Output Area (MSOA) 2021 code. The 2022 reference is the 2021 LAD geography that the MSOA 2021 names are scoped to. Joined at load from the ONS MSOA (2021) to LAD (2022) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad22nm` | `text` | Local Authority District 2022 name, best-fit assigned from the feature's MSOA 2021 code (the 2021 LAD geography matching the MSOA 2021 name scoping). Joined at load from the ONS MSOA (2021) to LAD (2022) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `rgn22cd` | `text` | Joined at load from ONS LSOA->Region lookup; 2022 Region GSS code. |
| `rgn22nm` | `text` | Joined at load from ONS LSOA->Region lookup; 2022 Region name. |
| `data_source` | `text` | Added during an earlier Prior + Partners loading pass. Fixed-string annotation; same value every row. |
| `data_resolution` | `text` | Added during an earlier Prior + Partners loading pass. Fixed-string annotation; same value every row. |
| `data_time_period` | `timestamp without time zone` | Added during an earlier Prior + Partners loading pass. Fixed annotation; same value every row. |
| `data_web_link` | `text` | Added during an earlier Prior + Partners loading pass. Fixed annotation; URL to the ONS dataset page. |
| `area_ha` | `double precision` | Area in hectares, computed at load from the geometry. Unit: hectares. Stale if geometry is later edited. |
| `agriculture_energy_and_water_count` | `bigint` | Source field; count of "agriculture energy and water" in LSOA usual residents aged 16+ in employment. |
| `manufacturinge_count` | `bigint` | Source field; count of "manufacturinge" in LSOA usual residents aged 16+ in employment. |
| `construction_count` | `bigint` | Source field; count of "construction" in LSOA usual residents aged 16+ in employment. |
| `distribution_hotels_and_restaurants_count` | `bigint` | Source field; count of "distribution hotels and restaurants" in LSOA usual residents aged 16+ in employment. |
| `transport_and_communication_count` | `bigint` | Source field; count of "transport and communication" in LSOA usual residents aged 16+ in employment. |
| `finance_realestate_prof_admin_activity_count` | `bigint` | Source field; count of "finance realestate prof admin activity" in LSOA usual residents aged 16+ in employment. |
| `public_administration_education_health_count` | `bigint` | Source field; count of "public administration education health" in LSOA usual residents aged 16+ in employment. |
| `other_industries_count` | `bigint` | Source field; count of "other industries" in LSOA usual residents aged 16+ in employment. |
| `total_industry_pop_count` | `bigint` | Source field; count of "total industry pop" in LSOA usual residents aged 16+ in employment. |
| `agriculture_energy_and_water_perc` | `double precision` | Source field; percentage of "agriculture energy and water" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `manufacturinge_perc` | `double precision` | Source field; percentage of "manufacturinge" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `construction_perc` | `double precision` | Source field; percentage of "construction" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `distribution_hotels_and_restaurants_perc` | `double precision` | Source field; percentage of "distribution hotels and restaurants" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `transport_and_communication_perc` | `double precision` | Source field; percentage of "transport and communication" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `finance_realestate_prof_admin_activity_perc` | `double precision` | Source field; percentage of "finance realestate prof admin activity" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `public_administration_education_health_perc` | `double precision` | Source field; percentage of "public administration education health" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `other_industries_perc` | `double precision` | Source field; percentage of "other industries" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `agriculture_energy_and_water_female_count` | `bigint` | Source field; count of "agriculture energy and water female" in LSOA usual residents aged 16+ in employment. |
| `manufacturinge_female_count` | `bigint` | Source field; count of "manufacturinge female" in LSOA usual residents aged 16+ in employment. |
| `construction_female_count` | `bigint` | Source field; count of "construction female" in LSOA usual residents aged 16+ in employment. |
| `distribution_hotels_and_restaurants_female_count` | `bigint` | Source field; count of "distribution hotels and restaurants female" in LSOA usual residents aged 16+ in employment. |
| `transport_and_communication_female_count` | `bigint` | Source field; count of "transport and communication female" in LSOA usual residents aged 16+ in employment. |
| `finance_realestate_prof_admin_activity_female_count` | `bigint` | Source field; count of "finance realestate prof admin activity female" in LSOA usual residents aged 16+ in employment. |
| `public_administration_education_health_female_count` | `bigint` | Source field; count of "public administration education health female" in LSOA usual residents aged 16+ in employment. |
| `other_industries_female_count` | `bigint` | Source field; count of "other industries female" in LSOA usual residents aged 16+ in employment. |
| `total_female_industry_pop_count` | `bigint` | Source field; count of "total female industry pop" in LSOA usual residents aged 16+ in employment. |
| `agriculture_energy_and_water_female_perc` | `double precision` | Source field; percentage of "agriculture energy and water female" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `manufacturinge_female_perc` | `double precision` | Source field; percentage of "manufacturinge female" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `construction_female_perc` | `double precision` | Source field; percentage of "construction female" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `distribution_hotels_and_restaurants_female_perc` | `double precision` | Source field; percentage of "distribution hotels and restaurants female" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `transport_and_communication_female_perc` | `double precision` | Source field; percentage of "transport and communication female" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `finance_realestate_prof_admin_activity_female_perc` | `double precision` | Source field; percentage of "finance realestate prof admin activity female" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `public_administration_education_health_female_perc` | `double precision` | Source field; percentage of "public administration education health female" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `other_industries_female_perc` | `double precision` | Source field; percentage of "other industries female" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `agriculture_energy_and_water_male_count` | `bigint` | Source field; count of "agriculture energy and water male" in LSOA usual residents aged 16+ in employment. |
| `manufacturinge_male_count` | `bigint` | Source field; count of "manufacturinge male" in LSOA usual residents aged 16+ in employment. |
| `construction_male_count` | `bigint` | Source field; count of "construction male" in LSOA usual residents aged 16+ in employment. |
| `distribution_hotels_and_restaurants_male_count` | `bigint` | Source field; count of "distribution hotels and restaurants male" in LSOA usual residents aged 16+ in employment. |
| `transport_and_communication_male_count` | `bigint` | Source field; count of "transport and communication male" in LSOA usual residents aged 16+ in employment. |
| `finance_realestate_prof_admin_activity_male_count` | `bigint` | Source field; count of "finance realestate prof admin activity male" in LSOA usual residents aged 16+ in employment. |
| `public_administration_education_health_male_count` | `bigint` | Source field; count of "public administration education health male" in LSOA usual residents aged 16+ in employment. |
| `other_industries_male_count` | `bigint` | Source field; count of "other industries male" in LSOA usual residents aged 16+ in employment. |
| `total_male_industry_pop_count` | `bigint` | Source field; count of "total male industry pop" in LSOA usual residents aged 16+ in employment. |
| `agriculture_energy_and_water_male_perc` | `double precision` | Source field; percentage of "agriculture energy and water male" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `manufacturinge_male_perc` | `double precision` | Source field; percentage of "manufacturinge male" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `construction_male_perc` | `double precision` | Source field; percentage of "construction male" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `distribution_hotels_and_restaurants_male_perc` | `double precision` | Source field; percentage of "distribution hotels and restaurants male" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `transport_and_communication_male_perc` | `double precision` | Source field; percentage of "transport and communication male" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `finance_realestate_prof_admin_activity_male_perc` | `double precision` | Source field; percentage of "finance realestate prof admin activity male" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `public_administration_education_health_male_perc` | `double precision` | Source field; percentage of "public administration education health male" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `other_industries_male_perc` | `double precision` | Source field; percentage of "other industries male" in LSOA usual residents aged 16+ in employment. Unit: "percent (0 to 100)". |
| `occ_managers_directors_senior_officials_count` | `bigint` | ONS Census 2021 TS063 Occupation (current), category `1. Managers, directors and senior officials`, measure `Value` (Nomis dataset NM_2080_1; the same figure as column `Occupation (current): 1. Managers, directors and senior officials` of the Nomis bulk file census2021-ts063-lsoa.csv): usual residents aged 16 and over in employment the week before the census, Census Day 21 March 2021. Unit: "Person" (TS063 metadata). |
| `occ_professional_count` | `bigint` | ONS Census 2021 TS063 Occupation (current), category `2. Professional occupations`, measure `Value` (Nomis dataset NM_2080_1; the same figure as column `Occupation (current): 2. Professional occupations` of the Nomis bulk file census2021-ts063-lsoa.csv): usual residents aged 16 and over in employment the week before the census, Census Day 21 March 2021. Unit: "Person" (TS063 metadata). |
| `occ_associate_professional_technical_count` | `bigint` | ONS Census 2021 TS063 Occupation (current), category `3. Associate professional and technical occupations`, measure `Value` (Nomis dataset NM_2080_1; the same figure as column `Occupation (current): 3. Associate professional and technical occupations` of the Nomis bulk file census2021-ts063-lsoa.csv): usual residents aged 16 and over in employment the week before the census, Census Day 21 March 2021. Unit: "Person" (TS063 metadata). |
| `occ_administrative_secretarial_count` | `bigint` | ONS Census 2021 TS063 Occupation (current), category `4. Administrative and secretarial occupations`, measure `Value` (Nomis dataset NM_2080_1; the same figure as column `Occupation (current): 4. Administrative and secretarial occupations` of the Nomis bulk file census2021-ts063-lsoa.csv): usual residents aged 16 and over in employment the week before the census, Census Day 21 March 2021. Unit: "Person" (TS063 metadata). |
| `occ_skilled_trades_count` | `bigint` | ONS Census 2021 TS063 Occupation (current), category `5. Skilled trades occupations`, measure `Value` (Nomis dataset NM_2080_1; the same figure as column `Occupation (current): 5. Skilled trades occupations` of the Nomis bulk file census2021-ts063-lsoa.csv): usual residents aged 16 and over in employment the week before the census, Census Day 21 March 2021. Unit: "Person" (TS063 metadata). |
| `occ_caring_leisure_other_service_count` | `bigint` | ONS Census 2021 TS063 Occupation (current), category `6. Caring, leisure and other service occupations`, measure `Value` (Nomis dataset NM_2080_1; the same figure as column `Occupation (current): 6. Caring, leisure and other service occupations` of the Nomis bulk file census2021-ts063-lsoa.csv): usual residents aged 16 and over in employment the week before the census, Census Day 21 March 2021. Unit: "Person" (TS063 metadata). |
| `occ_sales_customer_service_count` | `bigint` | ONS Census 2021 TS063 Occupation (current), category `7. Sales and customer service occupations`, measure `Value` (Nomis dataset NM_2080_1; the same figure as column `Occupation (current): 7. Sales and customer service occupations` of the Nomis bulk file census2021-ts063-lsoa.csv): usual residents aged 16 and over in employment the week before the census, Census Day 21 March 2021. Unit: "Person" (TS063 metadata). |
| `occ_process_plant_machine_operatives_count` | `bigint` | ONS Census 2021 TS063 Occupation (current), category `8. Process, plant and machine operatives`, measure `Value` (Nomis dataset NM_2080_1; the same figure as column `Occupation (current): 8. Process, plant and machine operatives` of the Nomis bulk file census2021-ts063-lsoa.csv): usual residents aged 16 and over in employment the week before the census, Census Day 21 March 2021. Unit: "Person" (TS063 metadata). |
| `occ_elementary_count` | `bigint` | ONS Census 2021 TS063 Occupation (current), category `9. Elementary occupations`, measure `Value` (Nomis dataset NM_2080_1; the same figure as column `Occupation (current): 9. Elementary occupations` of the Nomis bulk file census2021-ts063-lsoa.csv): usual residents aged 16 and over in employment the week before the census, Census Day 21 March 2021. Unit: "Person" (TS063 metadata). |
| `total_occupation_pop_count` | `bigint` | ONS Census 2021 TS063 Occupation (current), category `Total: All usual residents aged 16 years and over in employment the week before the census`, measure `Value` (Nomis dataset NM_2080_1; the same figure as column `Occupation (current): Total: All usual residents aged 16 years and over in employment the week before the census` of the Nomis bulk file census2021-ts063-lsoa.csv): usual residents aged 16 and over in employment the week before the census, Census Day 21 March 2021. Unit: "Person" (TS063 metadata). |
| `occ_managers_directors_senior_officials_perc` | `double precision` | ONS Census 2021 TS063, category `1. Managers, directors and senior officials`, measure `Percent` (Nomis dataset NM_2080_1): people in this major group as a percentage of usual residents aged 16 and over in employment in the LSOA, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `occ_professional_perc` | `double precision` | ONS Census 2021 TS063, category `2. Professional occupations`, measure `Percent` (Nomis dataset NM_2080_1): people in this major group as a percentage of usual residents aged 16 and over in employment in the LSOA, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `occ_associate_professional_technical_perc` | `double precision` | ONS Census 2021 TS063, category `3. Associate professional and technical occupations`, measure `Percent` (Nomis dataset NM_2080_1): people in this major group as a percentage of usual residents aged 16 and over in employment in the LSOA, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `occ_administrative_secretarial_perc` | `double precision` | ONS Census 2021 TS063, category `4. Administrative and secretarial occupations`, measure `Percent` (Nomis dataset NM_2080_1): people in this major group as a percentage of usual residents aged 16 and over in employment in the LSOA, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `occ_skilled_trades_perc` | `double precision` | ONS Census 2021 TS063, category `5. Skilled trades occupations`, measure `Percent` (Nomis dataset NM_2080_1): people in this major group as a percentage of usual residents aged 16 and over in employment in the LSOA, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `occ_caring_leisure_other_service_perc` | `double precision` | ONS Census 2021 TS063, category `6. Caring, leisure and other service occupations`, measure `Percent` (Nomis dataset NM_2080_1): people in this major group as a percentage of usual residents aged 16 and over in employment in the LSOA, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `occ_sales_customer_service_perc` | `double precision` | ONS Census 2021 TS063, category `7. Sales and customer service occupations`, measure `Percent` (Nomis dataset NM_2080_1): people in this major group as a percentage of usual residents aged 16 and over in employment in the LSOA, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `occ_process_plant_machine_operatives_perc` | `double precision` | ONS Census 2021 TS063, category `8. Process, plant and machine operatives`, measure `Percent` (Nomis dataset NM_2080_1): people in this major group as a percentage of usual residents aged 16 and over in employment in the LSOA, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `occ_elementary_perc` | `double precision` | ONS Census 2021 TS063, category `9. Elementary occupations`, measure `Percent` (Nomis dataset NM_2080_1): people in this major group as a percentage of usual residents aged 16 and over in employment in the LSOA, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `dominant_industry_group` | `text` | Derived during an earlier Prior + Partners loading pass; label of the modal category for this LSOA. |
| `dominant_industry_group_female` | `text` | Added during an earlier Prior + Partners loading pass. Label of the modal industry group among female usual residents aged 16+ in employment in the LSOA. |
| `dominant_industry_group_male` | `text` | Added during an earlier Prior + Partners loading pass. Label of the modal industry group among male usual residents aged 16+ in employment in the LSOA. |
| `wd22cd` | `character varying` | Joined at load from ONS LSOA->Ward lookup; 2022 Ward GSS code. |
| `wd22nm` | `character varying` | Joined at load from ONS LSOA->Ward lookup; 2022 Ward name. |
| `fid` | `bigint` |  |
| `msoa21hclnm` | `text` | House of Commons Library readable MSOA name. Source field `msoa21hclnm` from House of Commons Library MSOA Names v2.3 (13 February 2026), joined at load on msoa21cd. Open Parliament Licence. |
| `lad25cd` | `text` | Local Authority District 2025 code (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad25nm` | `text` | Local Authority District 2025 name (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `ctyua25cd` | `text` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `census_2021_population` | `integer` | Census 2021 usual residents of this area: ONS Census 2021 TS001 "Number of usual residents in households and communal establishments", Census Day 21 March 2021, joined on lsoa21cd from uk_new.ref_census21_ts001_usual_residents. Unit: "Person". |
