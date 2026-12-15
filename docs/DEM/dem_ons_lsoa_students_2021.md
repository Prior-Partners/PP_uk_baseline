# ONS Census 2021 students at Lower-layer Super Output Area (LSOA) 2021

<p class="layer-short">Census 2021 Students</p>

`dem_ons_lsoa_students_2021`<button class="md-clipboard md-icon" data-clipboard-text="dem_ons_lsoa_students_2021" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/dem_ons_lsoa_students_2021.png" alt="Styling preview of dem_ons_lsoa_students_2021" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/dem_ons_lsoa_students_2021.png" alt="Styling preview of dem_ons_lsoa_students_2021" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for National Statistics (ONS), Census 2021, England and Wales.

**DOCUMENTATION**
{: .sec-label }

- ONS Census 2021 student variable info : https://www.ons.gov.uk/census/planningforcensus2021/censusdesign/studentscensus2021
- ONS dataset (TS068) : https://www.ons.gov.uk/datasets/TS068/editions/2021/versions/1
- ONS Census 2021 landing page : https://www.ons.gov.uk/census/2021

**DEFINITIONS**
{: .sec-label }

- "A student is a person who is in full-time education, or who is enrolled on a course at any educational establishment in the UK. Students are usually counted at their term-time address." (ONS Census 2021 Schoolchildren and students variable)
- "Higher-education students were counted at their term-time address, even if they were not at that address on Census Day." (ONS Census 2021 student counting design page)

**SCOPE**
{: .sec-label }

- England and Wales.
- Base population: schoolchildren and full-time students; some columns subset further by age band or accommodation type.

**CRS**
{: .sec-label }

- EPSG:27700.

**LICENCE**
{: .sec-label }

- Open Government Licence v3.0.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- Students are counted at their term-time address. This means university towns / cities show artificially high student counts in term time; home addresses show artificially low counts. Use this layer for term-time demographic analysis, not for home-residence analysis.
- Not directly comparable with Census 2011 (`dem_ons_lsoa_students_2011`): different source table (2021 ONS TS068, 2011 NOMIS KS501UK), different LSOA boundaries (the redrawn 2021 set vs 2011), a different student definition (2021 additionally counts those enrolled on a course at any UK educational establishment), and different age bands (2021 uses under 4, 5-15, 16-17, 18-20, 21-24, 25-29, 30+; 2011 uses 4-15, 16-17, 18-19, 20-24, 25+). Only the six living-arrangement categories match across both. Harmonise geography and age banding before any cross-year comparison.
- 9 geometries repaired on 23 September 2026 to meet the geometry validity rules: Stockport 006C (E01005866), Bristol 027B (E01014674), Thurrock 001C (E01015946), Dorset 008C (E01020541), Colchester 021C (E01021733), Wyre Forest 007C (E01032465), Swale 007G (E01032655), North Somerset 026D (E01032668), Chichester 012H (E01035327). Each outline touched itself at a single point, enclosing a void as part of the outer boundary; the void is now drawn as a separate hole. Areas are unchanged.
- 1 geometry replaced on 11 December 2026: Bristol 008E (E01014496). Its outline ran out into the Severn estuary (128.79 sqkm, against 7.39 sqkm for the same LSOA in uk_baseline.adm_ons_lsoa_boundary_2021); it is now the outline from that boundary layer. area_ha recalculated from the new outline; no other row changed.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm` — House of Commons Library readable MSOA name, joined at load on msoa21cd from House of Commons Library MSOA Names v2.3 (13 February 2026). Open Parliament Licence.

**LOADED INTO uk_baseline**
{: .sec-label }

- Data: Census Day 21 March 2021.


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
| `total_students` | `bigint` | Source field; total schoolchildren and full-time students recorded in the LSOA at Census 2021 (term-time address basis). |
| `age_4_under_count` | `bigint` | Source field; count of "age 4 under" in LSOA schoolchildren and full-time students. |
| `age_5_15_count` | `bigint` | Source field; count of "age 5 15" in LSOA schoolchildren and full-time students. |
| `age_16_17_count` | `bigint` | Source field; count of "age 16 17" in LSOA schoolchildren and full-time students. |
| `age_18_20_count` | `bigint` | Source field; count of "age 18 20" in LSOA schoolchildren and full-time students. |
| `age_21_24_count` | `bigint` | Source field; count of "age 21 24" in LSOA schoolchildren and full-time students. |
| `age_25_29_count` | `bigint` | Source field; count of "age 25 29" in LSOA schoolchildren and full-time students. |
| `age_30_over_count` | `bigint` | Source field; count of "age 30 over" in LSOA schoolchildren and full-time students. |
| `age_4_under_perc` | `double precision` | Source field; percentage of "age 4 under" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `age_5_15_perc` | `double precision` | Source field; percentage of "age 5 15" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `age_16_17_perc` | `double precision` | Source field; percentage of "age 16 17" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `age_18_20_perc` | `double precision` | Source field; percentage of "age 18 20" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `age_21_24_perc` | `double precision` | Source field; percentage of "age 21 24" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `age_25_29_perc` | `double precision` | Source field; percentage of "age 25 29" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `age_30_over_perc` | `double precision` | Source field; percentage of "age 30 over" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_with_parents_count` | `bigint` | Source field; count of "living with parents" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_uni_count` | `bigint` | Source field; count of "living in communal establishment uni" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_other_count` | `bigint` | Source field; count of "living in communal establishment other" in LSOA schoolchildren and full-time students. |
| `living_in_all_student_household_count` | `bigint` | Source field; count of "living in all student household" in LSOA schoolchildren and full-time students. |
| `living_alone_count` | `bigint` | Source field; count of "living alone" in LSOA schoolchildren and full-time students. |
| `living_in_other_household_count` | `bigint` | Source field; count of "living in other household" in LSOA schoolchildren and full-time students. |
| `living_with_parents_perc` | `double precision` | Source field; percentage of "living with parents" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_perc` | `double precision` | Source field; percentage of "living in communal establishment uni" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_perc` | `double precision` | Source field; percentage of "living in communal establishment other" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_perc` | `double precision` | Source field; percentage of "living in all student household" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_alone_perc` | `double precision` | Source field; percentage of "living alone" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_other_household_perc` | `double precision` | Source field; percentage of "living in other household" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_with_parents_age_4_under_count` | `bigint` | Source field; count of "living with parents age 4 under" in LSOA schoolchildren and full-time students. |
| `living_with_parents_age_5_15_count` | `bigint` | Source field; count of "living with parents age 5 15" in LSOA schoolchildren and full-time students. |
| `living_with_parents_age_16_17_count` | `bigint` | Source field; count of "living with parents age 16 17" in LSOA schoolchildren and full-time students. |
| `living_with_parents_age_18_20_count` | `bigint` | Source field; count of "living with parents age 18 20" in LSOA schoolchildren and full-time students. |
| `living_with_parents_age_21_24_count` | `bigint` | Source field; count of "living with parents age 21 24" in LSOA schoolchildren and full-time students. |
| `living_with_parents_age_25_29_count` | `bigint` | Source field; count of "living with parents age 25 29" in LSOA schoolchildren and full-time students. |
| `living_with_parents_age_30_over_count` | `bigint` | Source field; count of "living with parents age 30 over" in LSOA schoolchildren and full-time students. |
| `living_with_parents_age_4_under_perc` | `double precision` | Source field; percentage of "living with parents age 4 under" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_with_parents_age_5_15_perc` | `double precision` | Source field; percentage of "living with parents age 5 15" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_with_parents_age_16_17_perc` | `double precision` | Source field; percentage of "living with parents age 16 17" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_with_parents_age_18_20_perc` | `double precision` | Source field; percentage of "living with parents age 18 20" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_with_parents_age_21_24_perc` | `double precision` | Source field; percentage of "living with parents age 21 24" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_with_parents_age_25_29_perc` | `double precision` | Source field; percentage of "living with parents age 25 29" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_with_parents_age_30_over_perc` | `double precision` | Source field; percentage of "living with parents age 30 over" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_age_4_under_count` | `bigint` | Source field; count of "living in communal establishment uni age 4 under" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_uni_age_5_15_count` | `bigint` | Source field; count of "living in communal establishment uni age 5 15" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_uni_age_16_17_count` | `bigint` | Source field; count of "living in communal establishment uni age 16 17" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_uni_age_18_20_count` | `bigint` | Source field; count of "living in communal establishment uni age 18 20" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_uni_age_21_24_count` | `bigint` | Source field; count of "living in communal establishment uni age 21 24" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_uni_age_25_29_count` | `bigint` | Source field; count of "living in communal establishment uni age 25 29" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_uni_age_30_over_count` | `bigint` | Source field; count of "living in communal establishment uni age 30 over" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_uni_age_4_under_perc` | `double precision` | Source field; percentage of "living in communal establishment uni age 4 under" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_age_5_15_perc` | `double precision` | Source field; percentage of "living in communal establishment uni age 5 15" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_age_16_17_perc` | `double precision` | Source field; percentage of "living in communal establishment uni age 16 17" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_age_18_20_perc` | `double precision` | Source field; percentage of "living in communal establishment uni age 18 20" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_age_21_24_perc` | `double precision` | Source field; percentage of "living in communal establishment uni age 21 24" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_age_25_29_perc` | `double precision` | Source field; percentage of "living in communal establishment uni age 25 29" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_age_30_over_perc` | `double precision` | Source field; percentage of "living in communal establishment uni age 30 over" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_age_4_under_count` | `bigint` | Source field; count of "living in communal establishment other age 4 under" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_other_age_5_15_count` | `bigint` | Source field; count of "living in communal establishment other age 5 15" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_other_age_16_17_count` | `bigint` | Source field; count of "living in communal establishment other age 16 17" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_other_age_18_20_count` | `bigint` | Source field; count of "living in communal establishment other age 18 20" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_other_age_21_24_count` | `bigint` | Source field; count of "living in communal establishment other age 21 24" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_other_age_25_29_count` | `bigint` | Source field; count of "living in communal establishment other age 25 29" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_other_age_30_over_count` | `bigint` | Source field; count of "living in communal establishment other age 30 over" in LSOA schoolchildren and full-time students. |
| `living_in_communal_establishment_other_age_4_under_perc` | `double precision` | Source field; percentage of "living in communal establishment other age 4 under" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_age_5_15_perc` | `double precision` | Source field; percentage of "living in communal establishment other age 5 15" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_age_16_17_perc` | `double precision` | Source field; percentage of "living in communal establishment other age 16 17" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_age_18_20_perc` | `double precision` | Source field; percentage of "living in communal establishment other age 18 20" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_age_21_24_perc` | `double precision` | Source field; percentage of "living in communal establishment other age 21 24" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_age_25_29_perc` | `double precision` | Source field; percentage of "living in communal establishment other age 25 29" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_age_30_over_perc` | `double precision` | Source field; percentage of "living in communal establishment other age 30 over" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_age_4_under_count` | `bigint` | Source field; count of "living in all student household age 4 under" in LSOA schoolchildren and full-time students. |
| `living_in_all_student_household_age_5_15_count` | `bigint` | Source field; count of "living in all student household age 5 15" in LSOA schoolchildren and full-time students. |
| `living_in_all_student_household_age_16_17_count` | `bigint` | Source field; count of "living in all student household age 16 17" in LSOA schoolchildren and full-time students. |
| `living_in_all_student_household_age_18_20_count` | `bigint` | Source field; count of "living in all student household age 18 20" in LSOA schoolchildren and full-time students. |
| `living_in_all_student_household_age_21_24_count` | `bigint` | Source field; count of "living in all student household age 21 24" in LSOA schoolchildren and full-time students. |
| `living_in_all_student_household_age_25_29_count` | `bigint` | Source field; count of "living in all student household age 25 29" in LSOA schoolchildren and full-time students. |
| `living_in_all_student_household_age_30_over_count` | `bigint` | Source field; count of "living in all student household age 30 over" in LSOA schoolchildren and full-time students. |
| `living_in_all_student_household_age_4_under_perc` | `double precision` | Source field; percentage of "living in all student household age 4 under" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_age_5_15_perc` | `double precision` | Source field; percentage of "living in all student household age 5 15" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_age_16_17_perc` | `double precision` | Source field; percentage of "living in all student household age 16 17" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_age_18_20_perc` | `double precision` | Source field; percentage of "living in all student household age 18 20" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_age_21_24_perc` | `double precision` | Source field; percentage of "living in all student household age 21 24" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_age_25_29_perc` | `double precision` | Source field; percentage of "living in all student household age 25 29" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_age_30_over_perc` | `double precision` | Source field; percentage of "living in all student household age 30 over" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_alone_age_4_under_count` | `bigint` | Source field; count of "living alone age 4 under" in LSOA schoolchildren and full-time students. |
| `living_alone_age_5_15_count` | `bigint` | Source field; count of "living alone age 5 15" in LSOA schoolchildren and full-time students. |
| `living_alone_age_16_17_count` | `bigint` | Source field; count of "living alone age 16 17" in LSOA schoolchildren and full-time students. |
| `living_alone_age_18_20_count` | `bigint` | Source field; count of "living alone age 18 20" in LSOA schoolchildren and full-time students. |
| `living_alone_age_21_24_count` | `bigint` | Source field; count of "living alone age 21 24" in LSOA schoolchildren and full-time students. |
| `living_alone_age_25_29_count` | `bigint` | Source field; count of "living alone age 25 29" in LSOA schoolchildren and full-time students. |
| `living_alone_age_30_over_count` | `bigint` | Source field; count of "living alone age 30 over" in LSOA schoolchildren and full-time students. |
| `living_alone_age_4_under_perc` | `double precision` | Source field; percentage of "living alone age 4 under" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_alone_age_5_15_perc` | `double precision` | Source field; percentage of "living alone age 5 15" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_alone_age_16_17_perc` | `double precision` | Source field; percentage of "living alone age 16 17" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_alone_age_18_20_perc` | `double precision` | Source field; percentage of "living alone age 18 20" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_alone_age_21_24_perc` | `double precision` | Source field; percentage of "living alone age 21 24" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_alone_age_25_29_perc` | `double precision` | Source field; percentage of "living alone age 25 29" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_alone_age_30_over_perc` | `double precision` | Source field; percentage of "living alone age 30 over" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_other_household_age_4_under_count` | `bigint` | Source field; count of "living in other household age 4 under" in LSOA schoolchildren and full-time students. |
| `living_in_other_household_age_5_15_count` | `bigint` | Source field; count of "living in other household age 5 15" in LSOA schoolchildren and full-time students. |
| `living_in_other_household_age_16_17_count` | `bigint` | Source field; count of "living in other household age 16 17" in LSOA schoolchildren and full-time students. |
| `living_in_other_household_age_18_20_count` | `bigint` | Source field; count of "living in other household age 18 20" in LSOA schoolchildren and full-time students. |
| `living_in_other_household_age_21_24_count` | `bigint` | Source field; count of "living in other household age 21 24" in LSOA schoolchildren and full-time students. |
| `living_in_other_household_age_25_29_count` | `bigint` | Source field; count of "living in other household age 25 29" in LSOA schoolchildren and full-time students. |
| `living_in_other_household_age_30_over_count` | `bigint` | Source field; count of "living in other household age 30 over" in LSOA schoolchildren and full-time students. |
| `living_in_other_household_age_4_under_perc` | `double precision` | Source field; percentage of "living in other household age 4 under" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_other_household_age_5_15_perc` | `double precision` | Source field; percentage of "living in other household age 5 15" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_other_household_age_16_17_perc` | `double precision` | Source field; percentage of "living in other household age 16 17" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_other_household_age_18_20_perc` | `double precision` | Source field; percentage of "living in other household age 18 20" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_other_household_age_21_24_perc` | `double precision` | Source field; percentage of "living in other household age 21 24" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_other_household_age_25_29_perc` | `double precision` | Source field; percentage of "living in other household age 25 29" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `living_in_other_household_age_30_over_perc` | `double precision` | Source field; percentage of "living in other household age 30 over" in LSOA schoolchildren and full-time students. Unit: "percent (0 to 100)". |
| `dominant_student_age_group` | `text` | Derived during an earlier Prior + Partners loading pass; label of the modal category for this LSOA. |
| `dominant_student_household_group` | `text` | Derived during an earlier Prior + Partners loading pass; label of the modal category for this LSOA. |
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
