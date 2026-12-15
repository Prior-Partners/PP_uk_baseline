# ONS Census 2011 schoolchildren and full-time students at Lower-layer Super Output Area (LSOA) 2011

<p class="layer-short">Census 2011 Students</p>

`dem_ons_lsoa_students_2011`<button class="md-clipboard md-icon" data-clipboard-text="dem_ons_lsoa_students_2011" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/dem_ons_lsoa_students_2011.png" alt="Styling preview of dem_ons_lsoa_students_2011" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/dem_ons_lsoa_students_2011.png" alt="Styling preview of dem_ons_lsoa_students_2011" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for National Statistics (ONS), Census 2011, England and Wales.

**DOCUMENTATION**
{: .sec-label }

- NOMIS Census 2011 KS501UK : https://www.nomisweb.co.uk/census/2011/ks501uk
- ONS Census 2011 landing page : https://www.ons.gov.uk/census/2011census

**DEFINITIONS**
{: .sec-label }

- "A student is a person who is in full-time education either at school or in higher or further education." (Scotland's Census schoolchild / student indicator definition — same definition used by ONS for E&W Census 2011)
- "Schoolchildren and full-time students aged 16 and over were classified as economically active or inactive based on whether they were also in some form of employment in the week before Census Day." (ONS Census 2011 economic activity guidance)

**SCOPE**
{: .sec-label }

- England and Wales. LSOA 2011 boundary; 34,753 distinct lsoa11cd.
- Base population: schoolchildren and full-time students at home address; subset breakdowns by age and economic activity.

**CRS**
{: .sec-label }

- EPSG:27700 (OSGB 1936 / British National Grid).

**LICENCE**
{: .sec-label }

- Open Government Licence v3.0.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- Published on 2011 LSOA boundaries. Each row's msoa21cd, msoa21nm, msoa21hclnm and lad22/lad25 codes are best-fit onto 2021 geography — the 2021 MSOA the row's 2011 LSOA overlaps most by area (uk.ref_lsoa11_msoa21_bestfit_lu). LSOAs that straddle a 2011-to-2021 boundary change are assigned to their largest-overlap MSOA, so for those a small share of the LSOA area lies outside the assigned MSOA.
- This is Census 2011 data — superseded by Census 2021 (`dem_ons_lsoa_students_2021`); use the 2021 layer for current analysis. The two are not directly comparable: different source table (2011 NOMIS KS501UK, 2021 ONS TS068), different LSOA boundaries (2011 vs the redrawn 2021 set), a different student definition (2021 additionally counts those enrolled on a course at any UK educational establishment), and different age bands (2011 uses 4-15, 16-17, 18-19, 20-24, 25+; 2021 uses under 4, 5-15, 16-17, 18-20, 21-24, 25-29, 30+). Only the six living-arrangement categories match across both. For cross-year change, harmonise geography and age banding first.
- Census 2011 counted higher-education students at their term-time address (same convention as 2021). University-town LSOAs show inflated student counts in term time.
- 1 geometry replaced on 11 December 2026: Bristol 008E (E01014496). Its outline ran out into the Severn estuary (128.62 sqkm, against 7.39 sqkm for the same LSOA in uk_baseline.adm_ons_lsoa_boundary_2021; the LSOA code is unchanged from 2011 to 2021); it is now the outline from that boundary layer. area_ha recalculated from the new outline; no other row changed.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm` — House of Commons Library readable MSOA name, best-fit assigned at load from the row's 2011 LSOA by largest-area-overlap 2021 MSOA (uk.ref_lsoa11_msoa21_bestfit_lu). Open Parliament Licence.

**LOADED INTO uk_baseline**
{: .sec-label }

- Data: Census Day 27 March 2011.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `lsoa11cd` | `text` | Source field "LSOA11CD"; ONS GSS 9-character LSOA 2011 code. |
| `lsoa11nm` | `text` | Source field "LSOA11NM"; human-readable LSOA 2011 name. |
| `geom` | `geometry(MultiPolygon,27700)` | MultiPolygon in EPSG:27700. Boundary geometry joined at load. |
| `lsoa21cd` | `text` | Source field "LSOA21CD"; ONS GSS 9-character LSOA 2021 code. |
| `lsoa21nm` | `text` | Source field "LSOA21NM"; human-readable LSOA 2021 name. |
| `lad22cd` | `text` | Local Authority District 2022 code (2021 LAD geography, anchored to the MSOA 2021 name scoping), best-fit assigned from this row's Lower Layer Super Output Area (LSOA) 2011 by largest area overlap with the 2021 MSOA boundaries, joined at load on lsoa11cd via uk.ref_lsoa11_msoa21_bestfit_lu, then that MSOA's 2022 district. Open Government Licence v3.0. |
| `lad22nm` | `text` | Local Authority District 2022 name (2021 LAD geography), best-fit assigned from this row's Lower Layer Super Output Area (LSOA) 2011 by largest area overlap with the 2021 MSOA boundaries, joined at load on lsoa11cd via uk.ref_lsoa11_msoa21_bestfit_lu, then that MSOA's 2022 district. Open Government Licence v3.0. |
| `rgn22cd` | `text` | Joined at load from ONS LSOA->Region lookup; 2022 Region GSS code. |
| `rgn22nm` | `text` | Joined at load from ONS LSOA->Region lookup; 2022 Region name. |
| `data_source` | `text` | Added during an earlier Prior + Partners loading pass. Fixed-string annotation; same value every row. |
| `data_resolution` | `text` | Added during an earlier Prior + Partners loading pass. Fixed-string annotation; same value every row. |
| `data_time_period` | `timestamp without time zone` | Added during an earlier Prior + Partners loading pass. Fixed annotation; same value every row. |
| `data_web_link` | `text` | Added during an earlier Prior + Partners loading pass. Fixed annotation; URL to the ONS dataset page. |
| `area_ha` | `double precision` | Area in hectares, computed at load from the geometry. Unit: hectares. Stale if geometry is later edited. |
| `total_students_count` | `bigint` | Source field; total schoolchildren and full-time students in the LSOA at Census 2011. |
| `total_students_age_4_15_count` | `bigint` | Source field; count of "total students age 4 15" students in the LSOA at Census 2011. |
| `total_students_age_16_17_count` | `bigint` | Source field; count of "total students age 16 17" students in the LSOA at Census 2011. |
| `total_students_age_18_19_count` | `bigint` | Source field; count of "total students age 18 19" students in the LSOA at Census 2011. |
| `total_students_age_20_24_count` | `bigint` | Source field; count of "total students age 20 24" students in the LSOA at Census 2011. |
| `total_students_age_25_above_count` | `bigint` | Source field; count of "total students age 25 above" students in the LSOA at Census 2011. |
| `total_students_age_4_15_perc` | `double precision` | Source field; percentage of "total students age 4 15" students in the LSOA. Unit: "percent (0 to 100)". |
| `total_students_age_16_17_perc` | `double precision` | Source field; percentage of "total students age 16 17" students in the LSOA. Unit: "percent (0 to 100)". |
| `total_students_age_18_19_perc` | `double precision` | Source field; percentage of "total students age 18 19" students in the LSOA. Unit: "percent (0 to 100)". |
| `total_students_age_20_24_perc` | `double precision` | Source field; percentage of "total students age 20 24" students in the LSOA. Unit: "percent (0 to 100)". |
| `total_students_age_25_above_perc` | `double precision` | Source field; percentage of "total students age 25 above" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_with_parents_count` | `bigint` | Source field; count of "living with parents" students in the LSOA at Census 2011. |
| `living_in_communal_establishment_uni_count` | `bigint` | Source field; count of "living in communal establishment uni" students in the LSOA at Census 2011. |
| `living_in_communal_establishment_other_count` | `bigint` | Source field; count of "living in communal establishment other" students in the LSOA at Census 2011. |
| `living_in_all_student_household_count` | `bigint` | Source field; count of "living in all student household" students in the LSOA at Census 2011. |
| `living_alone_count` | `bigint` | Source field; count of "living alone" students in the LSOA at Census 2011. |
| `living_in_other_household_count` | `bigint` | Source field; count of "living in other household" students in the LSOA at Census 2011. |
| `living_with_parents_perc` | `double precision` | Source field; percentage of "living with parents" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_perc` | `double precision` | Source field; percentage of "living in communal establishment uni" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_perc` | `double precision` | Source field; percentage of "living in communal establishment other" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_perc` | `double precision` | Source field; percentage of "living in all student household" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_alone_perc` | `double precision` | Source field; percentage of "living alone" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_other_household_perc` | `double precision` | Source field; percentage of "living in other household" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_with_parents_age_4_15_count` | `bigint` | Source field; count of "living with parents age 4 15" students in the LSOA at Census 2011. |
| `living_in_communal_establishment_uni_age_4_15_count` | `bigint` | Source field; count of "living in communal establishment uni age 4 15" students in the LSOA at Census 2011. |
| `living_in_communal_establishment_other_age_4_15_count` | `bigint` | Source field; count of "living in communal establishment other age 4 15" students in the LSOA at Census 2011. |
| `living_in_all_student_household_age_4_15_count` | `bigint` | Source field; count of "living in all student household age 4 15" students in the LSOA at Census 2011. |
| `living_alone_age_4_15_count` | `bigint` | Source field; count of "living alone age 4 15" students in the LSOA at Census 2011. |
| `living_in_other_household_age_4_15_count` | `bigint` | Source field; count of "living in other household age 4 15" students in the LSOA at Census 2011. |
| `living_with_parents_age_4_15_perc` | `double precision` | Source field; percentage of "living with parents age 4 15" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_age_4_15_perc` | `double precision` | Source field; percentage of "living in communal establishment uni age 4 15" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_age_4_15_perc` | `double precision` | Source field; percentage of "living in communal establishment other age 4 15" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_age_4_15_perc` | `double precision` | Source field; percentage of "living in all student household age 4 15" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_alone_age_4_15_perc` | `double precision` | Source field; percentage of "living alone age 4 15" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_other_household_age_4_15_perc` | `double precision` | Source field; percentage of "living in other household age 4 15" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_with_parents_age_16_17_count` | `bigint` | Source field; count of "living with parents age 16 17" students in the LSOA at Census 2011. |
| `living_in_communal_establishment_uni_age_16_17_count` | `bigint` | Source field; count of "living in communal establishment uni age 16 17" students in the LSOA at Census 2011. |
| `living_in_communal_establishment_other_age_16_17_count` | `bigint` | Source field; count of "living in communal establishment other age 16 17" students in the LSOA at Census 2011. |
| `living_in_all_student_household_age_16_17_count` | `bigint` | Source field; count of "living in all student household age 16 17" students in the LSOA at Census 2011. |
| `living_alone_age_16_17_count` | `bigint` | Source field; count of "living alone age 16 17" students in the LSOA at Census 2011. |
| `living_in_other_household_age_16_17_count` | `bigint` | Source field; count of "living in other household age 16 17" students in the LSOA at Census 2011. |
| `living_with_parents_age_16_17_perc` | `double precision` | Source field; percentage of "living with parents age 16 17" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_age_16_17_perc` | `double precision` | Source field; percentage of "living in communal establishment uni age 16 17" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_age_16_17_perc` | `double precision` | Source field; percentage of "living in communal establishment other age 16 17" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_age_16_17_perc` | `double precision` | Source field; percentage of "living in all student household age 16 17" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_alone_age_16_17_perc` | `double precision` | Source field; percentage of "living alone age 16 17" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_other_household_age_16_17_perc` | `double precision` | Source field; percentage of "living in other household age 16 17" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_with_parents_age_18_19_count` | `bigint` | Source field; count of "living with parents age 18 19" students in the LSOA at Census 2011. |
| `living_in_communal_establishment_uni_age_18_19_count` | `bigint` | Source field; count of "living in communal establishment uni age 18 19" students in the LSOA at Census 2011. |
| `living_in_communal_establishment_other_age_18_19_count` | `bigint` | Source field; count of "living in communal establishment other age 18 19" students in the LSOA at Census 2011. |
| `living_in_all_student_household_age_18_19_count` | `bigint` | Source field; count of "living in all student household age 18 19" students in the LSOA at Census 2011. |
| `living_alone_age_18_19_count` | `bigint` | Source field; count of "living alone age 18 19" students in the LSOA at Census 2011. |
| `living_in_other_household_age_18_19_count` | `bigint` | Source field; count of "living in other household age 18 19" students in the LSOA at Census 2011. |
| `living_with_parents_age_18_19_perc` | `double precision` | Source field; percentage of "living with parents age 18 19" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_age_18_19_perc` | `double precision` | Source field; percentage of "living in communal establishment uni age 18 19" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_age_18_19_perc` | `double precision` | Source field; percentage of "living in communal establishment other age 18 19" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_age_18_19_perc` | `double precision` | Source field; percentage of "living in all student household age 18 19" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_alone_age_18_19_perc` | `double precision` | Source field; percentage of "living alone age 18 19" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_other_household_age_18_19_perc` | `double precision` | Source field; percentage of "living in other household age 18 19" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_with_parents_age_20_24_count` | `bigint` | Source field; count of "living with parents age 20 24" students in the LSOA at Census 2011. |
| `living_in_communal_establishment_uni_age_20_24_count` | `bigint` | Source field; count of "living in communal establishment uni age 20 24" students in the LSOA at Census 2011. |
| `living_in_communal_establishment_other_age_20_24_count` | `bigint` | Source field; count of "living in communal establishment other age 20 24" students in the LSOA at Census 2011. |
| `living_in_all_student_household_age_20_24_count` | `bigint` | Source field; count of "living in all student household age 20 24" students in the LSOA at Census 2011. |
| `living_alone_age_20_24_count` | `bigint` | Source field; count of "living alone age 20 24" students in the LSOA at Census 2011. |
| `living_in_other_household_age_20_24_count` | `bigint` | Source field; count of "living in other household age 20 24" students in the LSOA at Census 2011. |
| `living_with_parents_age_20_24_perc` | `double precision` | Source field; percentage of "living with parents age 20 24" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_age_20_24_perc` | `double precision` | Source field; percentage of "living in communal establishment uni age 20 24" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_age_20_24_perc` | `double precision` | Source field; percentage of "living in communal establishment other age 20 24" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_age_20_24_perc` | `double precision` | Source field; percentage of "living in all student household age 20 24" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_alone_age_20_24_perc` | `double precision` | Source field; percentage of "living alone age 20 24" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_other_household_age_20_24_perc` | `double precision` | Source field; percentage of "living in other household age 20 24" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_with_parents_age_25_above_count` | `bigint` | Source field; count of "living with parents age 25 above" students in the LSOA at Census 2011. |
| `living_in_communal_establishment_uni_age_25_above_count` | `bigint` | Source field; count of "living in communal establishment uni age 25 above" students in the LSOA at Census 2011. |
| `living_in_communal_establishment_other_age_25_above_count` | `bigint` | Source field; count of "living in communal establishment other age 25 above" students in the LSOA at Census 2011. |
| `living_in_all_student_household_age_25_above_count` | `bigint` | Source field; count of "living in all student household age 25 above" students in the LSOA at Census 2011. |
| `living_alone_age_25_above_count` | `bigint` | Source field; count of "living alone age 25 above" students in the LSOA at Census 2011. |
| `living_in_other_household_age_25_above_count` | `bigint` | Source field; count of "living in other household age 25 above" students in the LSOA at Census 2011. |
| `living_with_parents_age_25_above_perc` | `double precision` | Source field; percentage of "living with parents age 25 above" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_uni_age_25_above_perc` | `double precision` | Source field; percentage of "living in communal establishment uni age 25 above" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_communal_establishment_other_age_25_above_perc` | `double precision` | Source field; percentage of "living in communal establishment other age 25 above" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_all_student_household_age_25_above_perc` | `double precision` | Source field; percentage of "living in all student household age 25 above" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_alone_age_25_above_perc` | `double precision` | Source field; percentage of "living alone age 25 above" students in the LSOA. Unit: "percent (0 to 100)". |
| `living_in_other_household_age_25_above_perc` | `double precision` | Source field; percentage of "living in other household age 25 above" students in the LSOA. Unit: "percent (0 to 100)". |
| `total_students_2021_count` | `double precision` | Source field; total schoolchildren and full-time students in the LSOA at Census 2021. Added by P+P load for cross-year comparison. |
| `change_instudent_population_10_yr` | `double precision` | Derived during P+P load; change in total student count from Census 2011 to Census 2021. Calculation rule not recorded. |
| `wd22cd` | `character varying` | Joined at load from ONS LSOA->Ward lookup; 2022 Ward GSS code. |
| `wd22nm` | `character varying` | Joined at load from ONS LSOA->Ward lookup; 2022 Ward name. |
| `fid` | `bigint` |  |
| `msoa21cd` | `text` | Middle Layer Super Output Area (MSOA) 2021 code, best-fit assigned from this row's Lower Layer Super Output Area (LSOA) 2011 by largest area overlap with the 2021 MSOA boundaries, joined at load on lsoa11cd via uk.ref_lsoa11_msoa21_bestfit_lu. Open Government Licence v3.0. |
| `msoa21nm` | `text` | Official Office for National Statistics MSOA 2021 name, best-fit assigned from this row's Lower Layer Super Output Area (LSOA) 2011 by largest area overlap with the 2021 MSOA boundaries, joined at load on lsoa11cd via uk.ref_lsoa11_msoa21_bestfit_lu. Open Government Licence v3.0. |
| `msoa21hclnm` | `text` | House of Commons Library readable MSOA name, best-fit assigned from this row's Lower Layer Super Output Area (LSOA) 2011 by largest area overlap with the 2021 MSOA boundaries, joined at load on lsoa11cd via uk.ref_lsoa11_msoa21_bestfit_lu. Open Parliament Licence. |
| `lad25cd` | `text` | Local Authority District 2025 code (current administering authority), best-fit assigned from this row's Lower Layer Super Output Area (LSOA) 2011 by largest area overlap with the 2021 MSOA boundaries, joined at load on lsoa11cd via uk.ref_lsoa11_msoa21_bestfit_lu, then that MSOA's 2025 district. Open Government Licence v3.0. |
| `lad25nm` | `text` | Local Authority District 2025 name (current administering authority), best-fit assigned from this row's Lower Layer Super Output Area (LSOA) 2011 by largest area overlap with the 2021 MSOA boundaries, joined at load on lsoa11cd via uk.ref_lsoa11_msoa21_bestfit_lu, then that MSOA's 2025 district. Open Government Licence v3.0. |
| `ctyua25cd` | `text` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
