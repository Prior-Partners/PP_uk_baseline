# Office for Health Improvement and Disparities (OHID), Wider Determinants of Health, local authority districts (LAD), December 2026

<p class="layer-short">Wider Determinants of Health District 2026</p>

`hth_ohid_lad_wider_determinants_health_dec2026`<button class="md-clipboard md-icon" data-clipboard-text="hth_ohid_lad_wider_determinants_health_dec2026" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/hth_ohid_lad_wider_determinants_health_dec2026.png" alt="Styling preview of hth_ohid_lad_wider_determinants_health_dec2026" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/hth_ohid_lad_wider_determinants_health_dec2026.png" alt="Styling preview of hth_ohid_lad_wider_determinants_health_dec2026" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for Health Improvement and Disparities (OHID), Department of Health and Social Care, Fingertips public health profiles. Wider Determinants of Health (profile 130), area type "Districts & UAs (from Apr 2023)", downloaded 7 December 2026 (December 2026 update), loaded as published for the indicators in SCOPE.
- File fingertips_profile_130_area_type_501_all_data.csv (33,971,738 bytes), from the Fingertips API all-data download by profile.

**DOCUMENTATION**
{: .sec-label }

- Profile                : https://fingertips.phe.org.uk/profile/wider-determinants
- Fingertips API         : https://fingertips.phe.org.uk/api
- Indicator definitions  : the Definitions tab of the profile, and the indicator metadata file in the download

**DEFINITIONS**
{: .sec-label }

- "Wider determinants are a diverse range of social, economic and environmental factors which impact on people’s health." (Fingertips, Wider Determinants of Health introduction)
- 94124 Fast food outlets per 100,000 population: "Crude rate per 100,000 population: the number of fast food outlets is divided by the population of the area and multiplied by 100,000." (Fingertips indicator metadata)
- 90282 Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate: "The percentage point gap between the percentage of respondents in the Labour Force Survey who have a long term condition who are classified as employed (aged 16 to 64) and the percentage of all respondents in the Labour Force Survey classed as employed (aged 16 to 64)" (Fingertips indicator metadata)

**SCOPE**
{: .sec-label }

- England. 296 local authority districts in England (May 2025 boundary), one row each; geometry from uk_baseline.adm_ons_lad_boundary_may2025.
- 2 indicators chosen for the place_plus intake (filtered list of 29 October 2026): 94124 Fast food outlets per 100,000 population; 90282 Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate.
- 2 series (indicator, sex, age and period length). Each has one column per published period, oldest first (11 columns), and for its latest period the lower and upper limits of the 95% confidence interval, the count and the denominator where Fingertips publishes them (6 columns). Column names: <indicator>_<period>_<indicator id>; lci95 and uci95 are the lower and upper limits of the 95% confidence interval; denom is the denominator.
- Not loaded (kept in the G: download): breakdown rows (deprivation deciles and other categories), the 99.8% confidence limits, value notes, trend and comparison fields, and the profile's other indicators.

**CRS**
{: .sec-label }

- EPSG:27700 (British National Grid). Fingertips publishes no geometry; the shapes come from uk_baseline.adm_ons_lad_boundary_may2025, joined on lad25cd.

**LICENCE**
{: .sec-label }

- Fingertips sets reuse terms for each indicator; no single licence covers this layer. No in-house or non-commercial limit is stated for these indicators.
- 90282: "You may use and re use Crown copyright information from this website (other than the Royal Arms and departmental or agency logos) free of charge in any format or medium, under the terms and conditions of the Open Government Licence, provided it is reproduced accurately and not used in a misleading context. Where any of the Crown copyright items on this website are being republished or copied to others, the source of the material must be identified and the copyright status acknowledged." (Fingertips indicator metadata)
- 94124: no reuse statement in the Fingertips indicator metadata.
- Fingertips asks users to cite: Office for Health Improvement and Disparities. Public health profiles. 2026 https://fingertips.phe.org.uk/ © Crown copyright 2026.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- Barnsley and Sheffield are published by Fingertips under E08000016 and E08000019; lad25cd carries their 2025 codes E08000038 and E08000039 (data manager's decision, 3 December 2026); area_code keeps Fingertips' codes.
- Suppressed, missing or unpublished values are empty, never a number such as -999.
- For some indicators Fingertips gives one value to two areas: Hackney and City of London, Cornwall and Isles of Scilly, Leicester or Leicestershire and Rutland combined; county values applied to the new North Yorkshire, Somerset and Buckinghamshire unitary authorities for earlier years.
- Fingertips attaches a value note to 25 of the loaded values (for example "Value for North Yorkshire Cty applied to North Yorkshire UA", "Value for Somerset Cty applied to Somerset UA"); the notes are in the download, not in this table.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- hth_ohid_lad25_fast_food_outlets_2024 (equal): fast_food_outlets_2024_94124
- hth_ohid_lad25_ltc_employment_gap_2023 (equal): long_term_condition_employment_gap_<years>_90282
- place_plus also keeps counts, denominators and England values for every period; this layer keeps counts and denominators for the latest period only.

**LOADED INTO uk_baseline**
{: .sec-label }

- Loaded by PNC, 7 December 2026.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `gid` | `bigint` | Row identifier made at load; not from Fingertips. |
| `area_code` | `text` | Source field `Area Code`: Fingertips area code; Barnsley and Sheffield as Fingertips publishes them (E08000016, E08000019). |
| `area_name` | `text` | Source field `Area Name`: Fingertips area name. |
| `lad25cd` | `text` | Local Authority District 2025 code: Fingertips' `Area Code`, with Barnsley E08000016 and Sheffield E08000019 given their 2025 codes E08000038 and E08000039 (data manager's decision, 3 December 2026). |
| `fast_food_outlets_2024_94124` | `double precision` | Fingertips indicator 94124 "Fast food outlets per 100,000 population", Persons, All ages, 2024 (1-year period): value. Unit: "per 100,000" (Crude rate). England 2024: 115.9483888. |
| `fast_food_outlets_2024_lci95_94124` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 94124 "Fast food outlets per 100,000 population", Persons, All ages, 2024 (1-year period). Unit: "per 100,000" (Crude rate). |
| `fast_food_outlets_2024_uci95_94124` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 94124 "Fast food outlets per 100,000 population", Persons, All ages, 2024 (1-year period). Unit: "per 100,000" (Crude rate). |
| `fast_food_outlets_2024_count_94124` | `double precision` | Count for Fingertips indicator 94124 "Fast food outlets per 100,000 population", Persons, All ages, 2024 (1-year period), Fingertips field `Count`. Fingertips: "The numerator is a count, at a specific point in time, of fast food outlets in each geographic area." |
| `fast_food_outlets_2024_denom_94124` | `double precision` | Denominator for Fingertips indicator 94124 "Fast food outlets per 100,000 population", Persons, All ages, 2024 (1-year period), Fingertips field `Denominator`. Fingertips: "Count of the population in each geographic area from Office for National Statistics (ONS) mid-year population estimates 2023." |
| `long_term_condition_employment_gap_2013_14_90282` | `double precision` | Fingertips indicator 90282 "Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate", Persons, 16-64 yrs, 2013/14 (1-year period): value. Unit: "Percentage points" (Gap). England 2013/14: 13.1. |
| `long_term_condition_employment_gap_2014_15_90282` | `double precision` | Fingertips indicator 90282 "Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate", Persons, 16-64 yrs, 2014/15 (1-year period): value. Unit: "Percentage points" (Gap). England 2014/15: 12.8. |
| `long_term_condition_employment_gap_2015_16_90282` | `double precision` | Fingertips indicator 90282 "Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate", Persons, 16-64 yrs, 2015/16 (1-year period): value. Unit: "Percentage points" (Gap). England 2015/16: 12.9. |
| `long_term_condition_employment_gap_2016_17_90282` | `double precision` | Fingertips indicator 90282 "Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate", Persons, 16-64 yrs, 2016/17 (1-year period): value. Unit: "Percentage points" (Gap). England 2016/17: 12.1. |
| `long_term_condition_employment_gap_2017_18_90282` | `double precision` | Fingertips indicator 90282 "Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate", Persons, 16-64 yrs, 2017/18 (1-year period): value. Unit: "Percentage points" (Gap). England 2017/18: 11.5. |
| `long_term_condition_employment_gap_2018_19_90282` | `double precision` | Fingertips indicator 90282 "Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate", Persons, 16-64 yrs, 2018/19 (1-year period): value. Unit: "Percentage points" (Gap). England 2018/19: 11.4557022619698. |
| `long_term_condition_employment_gap_2019_20_90282` | `double precision` | Fingertips indicator 90282 "Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate", Persons, 16-64 yrs, 2019/20 (1-year period): value. Unit: "Percentage points" (Gap). England 2019/20: 10.6189252883503. |
| `long_term_condition_employment_gap_2020_21_90282` | `double precision` | Fingertips indicator 90282 "Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate", Persons, 16-64 yrs, 2020/21 (1-year period): value. Unit: "Percentage points" (Gap). England 2020/21: 10.7. |
| `long_term_condition_employment_gap_2021_22_90282` | `double precision` | Fingertips indicator 90282 "Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate", Persons, 16-64 yrs, 2021/22 (1-year period): value. Unit: "Percentage points" (Gap). England 2021/22: 9.8610868380092. |
| `long_term_condition_employment_gap_2022_23_90282` | `double precision` | Fingertips indicator 90282 "Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate", Persons, 16-64 yrs, 2022/23 (1-year period): value. Unit: "Percentage points" (Gap). England 2022/23: 10.4. |
| `long_term_condition_employment_gap_2022_23_lci95_90282` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 90282 "Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate", Persons, 16-64 yrs, 2022/23 (1-year period). Unit: "Percentage points" (Gap). |
| `long_term_condition_employment_gap_2022_23_uci95_90282` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 90282 "Gap in the employment rate between those with a physical or mental long term health condition (aged 16 to 64) and the overall employment rate", Persons, 16-64 yrs, 2022/23 (1-year period). Unit: "Percentage points" (Gap). |
| `geom` | `geometry(MultiPolygon,27700)` | Geometry from uk_baseline.adm_ons_lad_boundary_may2025 (full resolution, extent of the realm), joined on lad25cd; MultiPolygon in EPSG:27700. |
| `ctyua25cd` | `text` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `census_2021_population` | `integer` | Census 2021 usual residents of this area: ONS Census 2021 TS001 "Number of usual residents in households and communal establishments", Census Day 21 March 2021, joined on lad25cd from uk_new.ref_census21_ts001_usual_residents. Unit: "Person". The four unitary authorities formed in April 2023 carry the sum of their former districts' figures; Barnsley and Sheffield carry their 2021 figures under their 2025 codes. |
