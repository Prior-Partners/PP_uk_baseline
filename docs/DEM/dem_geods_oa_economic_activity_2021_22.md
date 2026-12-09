# Geographic Data Service (GeoDS) Unified UK Census 2021/2022, Economic activity status, United Kingdom small-area extent, March 2026

<p class="layer-short">Census 2021/22 Economic activity status (UK)</p>

`dem_geods_oa_economic_activity_2021_22`<button class="md-clipboard md-icon" data-clipboard-text="dem_geods_oa_economic_activity_2021_22" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/dem_geods_oa_economic_activity_2021_22.png" alt="Styling preview of dem_geods_oa_economic_activity_2021_22" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/dem_geods_oa_economic_activity_2021_22.png" alt="Styling preview of dem_geods_oa_economic_activity_2021_22" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Geographic Data Service (GeoDS), Smart Data Research UK. Unified UK Census Data (2021/2), topic table uk066 from variable_tables_csv.zip (published 19 February 2026, last modified 3 March 2026). Harmonised by GeoDS from Office for National Statistics (ONS), National Records of Scotland (NRS) and Northern Ireland Statistics and Research Agency (NISRA) census outputs. All 19 source columns copied as published; nothing derived or filtered. Columns carry readable names from the GeoDS labels (see SCOPE); the GeoDS identifier is recorded in every column comment.

**DOCUMENTATION**
{: .sec-label }

- Dataset page : https://data.geods.ac.uk/dataset/unified-uk-census-data
- Method paper (Goodwin and Singleton) : https://doi.org/10.1177/23998083261429563
- Source code : https://github.com/GeographicDataService/unified-uk-census-2021-22
- Variable Metadata and Table Notes files : shipped with the download; local copy on the G: source folder 260902_GeoDS_Unified UK Census 2021-22.

**DEFINITIONS**
{: .sec-label }

- "The Unified UK Census Dataset (2021/2022) is a harmonised, small-area dataset that brings together census data from the three UK census agencies -- ONS (England & Wales), NRS (Scotland), and NISRA (Northern Ireland) -- into a single, comparable release." (GeoDS dataset page)
- "The dataset available for download contains the counts for all 190 variables plus 25 table totals (215 variables in total) across each of the 239,023 small-area geographies. Data Zones are relabelled as "OA" in the dataset for consistency." (GeoDS dataset page)
- Table unit: "Person". Population scope: "Persons Aged 16 or over.". (GeoDS Table Notes)
- Census Day: "21 March 2021 for England, Wales, and Northern Ireland, and 20 March 2022 for Scotland." (GeoDS dataset page)

**SCOPE**
{: .sec-label }

- United Kingdom. 239,023 rows, one per small area: England 178,605; Wales 10,275; Scotland 46,363; Northern Ireland 3,780. Codes are Output Area 2021 (E00, W00), Output Area 2022 (S00) and Data Zone 2021 (N20).
- Counts only; `total` (GeoDS uk066001) is the table total. No percentages are supplied by the publisher and none were computed.
- Column names are readable forms of the GeoDS labels, signed off by the data manager on 2 September 2026; each column comment names the GeoDS source identifier. Mapping: scripts/unified_census/column_names.py.
- Sibling of the other 24 GeoDS Unified UK Census tables named dem_geods_oa_*_2021_22.

**CRS**
{: .sec-label }

- EPSG:27700 (OSGB 1936 / British National Grid). Geometry from uk_baseline.adm_ons_oa_boundaries_dec2021 (England and Wales, Output Area 2021), uk_baseline.adm_nrs_oa_boundary_2022 (Scotland, Output Area 2022) and uk_baseline.adm_nisra_dz_boundary_2021 (Northern Ireland, Data Zone 2021), joined at load on the row's code.

**LICENCE**
{: .sec-label }

- Open Government Licence v3.0. Attribution: "The data for this research have been provided by the Geographic Data Service (geods.ac.uk), a Smart Data Research UK Investment: ES/Z504464/1. These were created as part of an ESRC Census data opportunity grant - ES/Z50273X/1. Contains data from: ONS, NRS, NISRA"

**DATA QUALITY CAVEATS**
{: .sec-label }

- "The Scottish census was conducted one year later than the rest of the UK (2022 vs 2021), which may introduce temporal differences in some variables." (GeoDS dataset page)
- "The data are compiled from the official census releases of the three UK statistical agencies, each of which applies its own disclosure control and data quality procedures." (GeoDS dataset page)
- Northern Ireland geometry was reprojected from Irish Grid with about 3 m accuracy; see uk_baseline.adm_nisra_dz_boundary_2021.
- 9 Scottish polygons (S00136407, S00136544, S00138851, S00142130, S00148144, S00162192, S00176070, S00177785, S00181661) were published with a ring touching itself at one vertex and were repaired on 2 September 2026 with the data manager's approval; no change in area.
- Geography coverage by nation: lad22*/lad25* filled on all 239,023 rows; msoa21cd/msoa21nm/msoa21hclnm and ctyua25* filled on the 188,880 England and Wales rows only; iz22* on the 46,363 Scotland rows only; sdz21* on the 3,780 Northern Ireland rows only; sds_name/sds_group on 178,596 England rows (NULL for Wales, Scotland, Northern Ireland and 9 Isles of Scilly Output Areas).

**ENRICHMENT**
{: .sec-label }

- Route attr_join on `oa`, applied 2 September 2026 through the uk_new staging schema. England and Wales rows carry Output Area 2021 codes, which nest wholly within LSOA 2021 and MSOA 2021, so the join is exact rather than best-fit; all eleven geography columns were copied from uk_baseline.adm_ons_oa_boundaries_dec2021 (itself enriched 5 August 2026: MSOA 2021 via the ONS 2021 output-area hierarchy, Local Authority District 2022 and 2025, county or unitary authority 2025 and Spatial Development Strategy via uk.ref_lad25_ctyua25_sds_lu_jul2026). Row count unchanged at 239,023. No numeric value was changed, recomputed or apportioned.
- Scotland (Output Area 2022) and Northern Ireland (Data Zone 2021) rows, 50,143 in all, have no MSOA, county or Spatial Development Strategy in this scheme and are NULL in those columns; their Local Authority District columns were filled on 3 September 2026 (next bullet). Wales carries a county but no SDS.
- Scotland and Northern Ireland geography, added 3 September 2026 through the uk_new staging schema (route attr_join, data manager decision to keep the nations' own units in their own columns): `iz22cd`/`iz22nm` hold the Intermediate Zone 2022 for the 46,363 Scottish rows, code from the NRS Census 2022 Output Area to Data Zone and Intermediate Zone lookup (uk.ref_oa22_dz22_iz22_lu_dec2024) and name from uk_baseline.adm_sg_iz_boundary_2022; `sdz21cd`/`sdz21nm` hold the Super Data Zone 2021 for the 3,780 Northern Ireland rows, from uk_baseline.adm_nisra_dz_boundary_2021. `lad22cd`/`lad22nm` and `lad25cd`/`lad25nm` were filled for Scotland from the NRS `council` code and for Northern Ireland from the NISRA `lgd2014_cd` code, names from uk_baseline.adm_ons_lad_boundary_may2022 and _may2025 (the Office for National Statistics local authority district geography is UK-wide, so these are the same geography, not an equivalent). Row count unchanged at 239,023; no numeric value changed.
- Intermediate Zones (2,500 to 6,000 household residents) and Super Data Zones (about 2,240 people) are each nation's next level above the small area; they are not the same size as an MSOA (5,000 to 15,000 people) and must not be compared with MSOA figures as like for like. `msoa21cd`, `msoa21nm`, `msoa21hclnm`, `ctyua25cd`, `ctyua25nm`, `sds_name` and `sds_group` remain NULL outside England and Wales because those geographies and classifications do not exist there (Wales has a county but no SDS).

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- ecn_ons_lsoa21_census_economic_activity_2021 (part): active_excl_students_employed, active_student_unemployed, inactive_retired, inactive_student, inactive_looking_after_home_or_family, inactive_long_term_sick_or_disabled, inactive_other; ours are Output Area counts, place_plus's are LSOA figures

**LOADED INTO uk_baseline**
{: .sec-label }

- Loaded by PNC, 2 September 2026.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `fid` | `integer` |  |
| `oa` | `character varying(9)` | Source field `OA`; small-area code: "OA21CD (England/Wales), OA22CD (Scotland), DZ21CD (Northern Ireland)" (GeoDS). Northern Ireland Data Zones are labelled OA by the publisher. |
| `total` | `integer` | Source field `uk066001`; "Economic activity status: Total: All usual residents aged 16 years and over". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `active_excl_students` | `integer` | Source field `uk066002`; "Economic activity status: Economically active (excluding full-time students)". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `active_excl_students_employed` | `integer` | Source field `uk066003`; "Economic activity status: Economically active (excluding full-time students):In employment". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `active_excl_students_employee` | `integer` | Source field `uk066004`; "Economic activity status: Economically active (excluding full-time students):In employment:Employee". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `active_excl_students_self_employed_with_employees` | `integer` | Source field `uk066005`; "Economic activity status: Economically active (excluding full-time students):In employment:Self-employed with employees". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `active_excl_students_self_employed_no_employees` | `integer` | Source field `uk066006`; "Economic activity status: Economically active (excluding full-time students):In employment:Self-employed without employees". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `active_excl_students_unemployed` | `integer` | Source field `uk066007`; "Economic activity status: Economically active (excluding full-time students): Unemployed". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `active_student` | `integer` | Source field `uk066008`; "Economic activity status: Economically active and a full-time student". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `active_student_employed` | `integer` | Source field `uk066009`; "Economic activity status: Economically active and a full-time student:In employment". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `active_student_employee` | `integer` | Source field `uk066010`; "Economic activity status: Economically active and a full-time student:In employment:Employee". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `active_student_self_employed_with_employees` | `integer` | Source field `uk066011`; "Economic activity status: Economically active and a full-time student:In employment:Self-employed with employees". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `active_student_self_employed_no_employees` | `integer` | Source field `uk066012`; "Economic activity status: Economically active and a full-time student:In employment:Self-employed without employees". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `active_student_unemployed` | `integer` | Source field `uk066013`; "Economic activity status: Economically active and a full-time student: Unemployed". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `inactive` | `integer` | Source field `uk066014`; "Economic activity status: Economically inactive". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `inactive_retired` | `integer` | Source field `uk066015`; "Economic activity status: Economically inactive: Retired". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `inactive_student` | `integer` | Source field `uk066016`; "Economic activity status: Economically inactive: Student". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `inactive_looking_after_home_or_family` | `integer` | Source field `uk066017`; "Economic activity status: Economically inactive: Looking after home or family". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `inactive_long_term_sick_or_disabled` | `integer` | Source field `uk066018`; "Economic activity status: Economically inactive: Long-term sick or disabled". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `inactive_other` | `integer` | Source field `uk066019`; "Economic activity status: Economically inactive: Other". Unit: "Person". Column renamed from the GeoDS identifier on 2 September 2026 (data manager sign-off). |
| `geom` | `geometry(MultiPolygon,27700)` | Geometry from uk_baseline.adm_ons_oa_boundaries_dec2021 (England and Wales, Output Area 2021), uk_baseline.adm_nrs_oa_boundary_2022 (Scotland, Output Area 2022) and uk_baseline.adm_nisra_dz_boundary_2021 (Northern Ireland, Data Zone 2021), joined at load on the row's code. |
| `msoa21cd` | `character varying(9)` | Middle Layer Super Output Area (MSOA) 2021 code of the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. Copied at load from uk_baseline.adm_ons_oa_boundaries_dec2021 on `oa` (Output Area 2021 code); NULL for every Scotland and Northern Ireland row. |
| `msoa21nm` | `text` | Official Office for National Statistics MSOA 2021 name of the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. Copied at load from uk_baseline.adm_ons_oa_boundaries_dec2021 on `oa` (Output Area 2021 code); NULL for every Scotland and Northern Ireland row. |
| `msoa21hclnm` | `text` | House of Commons Library readable MSOA name of the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021, which carries the House of Commons Library name. Open Parliament Licence. Copied at load from uk_baseline.adm_ons_oa_boundaries_dec2021 on `oa` (Output Area 2021 code); NULL for every Scotland and Northern Ireland row. |
| `lad22cd` | `character varying(9)` | Local Authority District 2022 code (2021 LAD geography, anchored to the MSOA 2021 name scoping), best-fit assigned from the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. Copied at load from uk_baseline.adm_ons_oa_boundaries_dec2021 on `oa` (Output Area 2021 code). Scotland rows carry the council area code from the NRS `council` field and Northern Ireland rows the local government district code from the NISRA `lgd2014_cd` field; both are the same ONS local authority district geography, names from the ONS LAD table. Filled 3 September 2026. |
| `lad22nm` | `text` | Local Authority District 2022 name (2021 LAD geography), best-fit assigned from the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. Copied at load from uk_baseline.adm_ons_oa_boundaries_dec2021 on `oa` (Output Area 2021 code). Scotland rows carry the council area code from the NRS `council` field and Northern Ireland rows the local government district code from the NISRA `lgd2014_cd` field; both are the same ONS local authority district geography, names from the ONS LAD table. Filled 3 September 2026. |
| `lad25cd` | `character varying(9)` | Local Authority District 2025 code (current administering authority), best-fit assigned from the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. Copied at load from uk_baseline.adm_ons_oa_boundaries_dec2021 on `oa` (Output Area 2021 code). Scotland rows carry the council area code from the NRS `council` field and Northern Ireland rows the local government district code from the NISRA `lgd2014_cd` field; both are the same ONS local authority district geography, names from the ONS LAD table. Filled 3 September 2026. |
| `lad25nm` | `text` | Local Authority District 2025 name (current administering authority), best-fit assigned from the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. Copied at load from uk_baseline.adm_ons_oa_boundaries_dec2021 on `oa` (Output Area 2021 code). Scotland rows carry the council area code from the NRS `council` field and Northern Ireland rows the local government district code from the NISRA `lgd2014_cd` field; both are the same ONS local authority district geography, names from the ONS LAD table. Filled 3 September 2026. |
| `ctyua25cd` | `character varying(9)` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. Copied at load from uk_baseline.adm_ons_oa_boundaries_dec2021 on `oa` (Output Area 2021 code); NULL for every Scotland and Northern Ireland row. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. Copied at load from uk_baseline.adm_ons_oa_boundaries_dec2021 on `oa` (Output Area 2021 code); NULL for every Scotland and Northern Ireland row. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. Copied at load from uk_baseline.adm_ons_oa_boundaries_dec2021 on `oa` (Output Area 2021 code); NULL for every Scotland and Northern Ireland row. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. Copied at load from uk_baseline.adm_ons_oa_boundaries_dec2021 on `oa` (Output Area 2021 code); NULL for every Scotland and Northern Ireland row. |
| `iz22cd` | `character varying(9)` | Intermediate Zone 2022 code (S02 prefix), Scotland rows only, NULL elsewhere. Joined at load on `oa` via uk.ref_oa22_dz22_iz22_lu_dec2024 (NRS Census 2022 Output Area to Data Zone and Intermediate Zone lookup, December 2024). Scotland's level above the Data Zone; not size-equivalent to an MSOA. Open Government Licence v3.0. |
| `iz22nm` | `text` | Intermediate Zone 2022 name, Scotland rows only, NULL elsewhere. Name taken from uk_baseline.adm_sg_iz_boundary_2022 (Scottish Government) on the code from the NRS lookup; the NRS lookup's own name field carries trailing spaces on 14 names and was not used. Caveat as iz22cd. |
| `sdz21cd` | `character varying(9)` | Super Data Zone 2021 code (N21 prefix), Northern Ireland rows only, NULL elsewhere. Joined at load on `oa` via uk_baseline.adm_nisra_dz_boundary_2021 (NISRA). Northern Ireland's level above the Data Zone; not size-equivalent to an MSOA. Open Government Licence v3.0. |
| `sdz21nm` | `text` | Super Data Zone 2021 name, Northern Ireland rows only, NULL elsewhere. Source and caveat as sdz21cd. |
| `census_2021_population` | `integer` | Census usual residents of this Output Area: GeoDS Unified UK Census (England, Wales and Northern Ireland 2021; Scotland 2022), from `total` in uk_baseline.dem_geods_oa_sex_2021_22, joined on oa. Unit: "Person". |
