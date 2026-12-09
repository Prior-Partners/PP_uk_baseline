# Office for Health Improvement and Disparities (OHID), Mortality Rate, Middle layer Super Output Areas (MSOA), 2019 to 2023

<p class="layer-short">Mortality Rate</p>

`hth_ohid_msoa_mortality_rate`<button class="md-clipboard md-icon" data-clipboard-text="hth_ohid_msoa_mortality_rate" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/hth_ohid_msoa_mortality_rate.png" alt="Styling preview of hth_ohid_msoa_mortality_rate" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/hth_ohid_msoa_mortality_rate.png" alt="Styling preview of hth_ohid_msoa_mortality_rate" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for Health Improvement and Disparities (OHID), Department of Health and Social Care, Fingertips public health profiles. Local health, public health data for small geographic areas (profile 143), area type "MSOA", downloaded 8 December 2026 (December 2026 update).
- The same figures as uk_baseline.hth_ohid_msoa_local_health_dec2026, which also holds other Local Health indicators.

**DOCUMENTATION**
{: .sec-label }

- Profile                : https://fingertips.phe.org.uk/profile/local-health
- Fingertips API         : https://fingertips.phe.org.uk/api
- Indicator definitions  : the Definitions tab of the profile, and the indicator metadata file in the download

**DEFINITIONS**
{: .sec-label }

- 93250 Mortality from all causes: "Standardised mortality ratio (SMR) for deaths from all causes at all ages" (Fingertips indicator metadata)
- 93252 Mortality from all causes (aged under 75): "Standardised mortality ratio (SMR) for deaths from all causes, aged under 75" (Fingertips indicator metadata)
- 93253 Mortality from cancer: "Standardised mortality ratio (SMR) for deaths from all cancer at all ages" (Fingertips indicator metadata)
- 93254 Mortality from cancer (aged under 75): "Standardised mortality ratio (SMR) for deaths from all cancer, aged under 75" (Fingertips indicator metadata)
- 93255 Mortality from cardiovascular disease: "Standardised mortality ratio (SMR) for deaths from all cardiovascular diseases at all ages" (Fingertips indicator metadata)
- 93256 Mortality from cardiovascular disease (aged under 75): "Standardised mortality ratio (SMR) for deaths from all cardiovascular diseases, aged under 75" (Fingertips indicator metadata)
- 93257 Mortality from coronary heart disease: "Standardised mortality ratio (SMR) for deaths from all coronary heart disease at all ages" (Fingertips indicator metadata)
- 93259 Mortality from stroke: "Standardised mortality ratio (SMR) for deaths from stroke at all ages" (Fingertips indicator metadata)
- 93260 Mortality from respiratory diseases: "Standardised mortality ratio (SMR) for deaths from all respiratory disease at all ages" (Fingertips indicator metadata)
- 93480 Mortality from causes considered preventable (aged under 75): "Standardised mortality ratio (SMR) for deaths from causes considered preventable, aged under 75" (Fingertips indicator metadata)

**SCOPE**
{: .sec-label }

- England. 6,856 Middle layer Super Output Areas (2021 boundary), one row each; geometry from uk_baseline.adm_ons_msoa_boundary_2021.
- Period: 2019 to 2023. The figures held before (2016 to 2020, on 2011 MSOAs) are kept in uk.archive_hth_ohid_msoa_mortality_rate_2016_20.

**CRS**
{: .sec-label }

- EPSG:27700 (British National Grid).

**LICENCE**
{: .sec-label }

- Fingertips sets reuse terms for each indicator. No in-house or non-commercial limit is stated for these indicators.
- 93250, 93252, 93253, 93254, 93255, 93256, 93257, 93259, 93260, 93480: "Please cite any use of this website as follows specifying the date of access: Office for Health Improvement and Disparities. Public health profiles. 202x https://fingertips.phe.org.uk/ © Crown copyright 202x" (Fingertips indicator metadata)
- Fingertips asks users to cite: Office for Health Improvement and Disparities. Public health profiles. 2026 https://fingertips.phe.org.uk/ © Crown copyright 2026.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- The columns ending in `_perc` hold standardised mortality ratios, not percentages: England is 100; 120 means 20% more deaths than expected for the area's ages. The names are kept so that existing maps keep working.
- Suppressed, missing or unpublished values are empty, never a number such as -999.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm`, `lad22cd` / `lad22nm`, `lad25cd` / `lad25nm` — joined at load on the source msoa21cd from the MSOA 2021 backbone (uk_baseline.adm_ons_msoa_boundary_2021): House of Commons Library readable MSOA name (Open Parliament Licence) and the ONS MSOA-to-district best-fit assignments (Open Government Licence v3.0).
- `rgn22cd` / `rgn22nm` — region, joined at load on msoa21cd from uk.ref_msoa21_lad22_rgn22_lu_dec2022_v2 (ONS best-fit lookup, December 2022).

**LOADED INTO uk_baseline**
{: .sec-label }

- Loaded by PNC, 9 December 2026.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `msoa21cd` | `text` | Middle layer Super Output Area 2021 code: Fingertips' `Area Code`, matched to the 2021 boundary. |
| `msoa21nm` | `text` | Official Office for National Statistics MSOA 2021 name, joined at load on msoa21cd from uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. |
| `geom` | `geometry(MultiPolygon,27700)` | Geometry from uk_baseline.adm_ons_msoa_boundary_2021, joined on msoa21cd; MultiPolygon in EPSG:27700. |
| `lad22cd` | `text` | Local Authority District 2022 code, best-fit assigned from the feature's Middle Layer Super Output Area (MSOA) 2021 code. The 2022 reference is the 2021 LAD geography that the MSOA 2021 names are scoped to. Joined at load from the ONS MSOA (2021) to LAD (2022) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad22nm` | `text` | Local Authority District 2022 name, best-fit assigned from the feature's MSOA 2021 code (the 2021 LAD geography matching the MSOA 2021 name scoping). Joined at load from the ONS MSOA (2021) to LAD (2022) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `rgn22cd` | `text` | Best-fit join on msoa21cd from uk.ref_msoa21_lad22_rgn22_lu_dec2022_v2.rgn22cd (ONS, December 2022). |
| `rgn22nm` | `text` | Best-fit join on msoa21cd from uk.ref_msoa21_lad22_rgn22_lu_dec2022_v2.rgn22nm (ONS, December 2022). |
| `data_source` | `text` | Fixed-string annotation added during an earlier Prior + Partners loading pass; same value every row. Value: "Office for Health Improvement & Disparities". |
| `data_resolution` | `text` | Fixed-string annotation (Prior + Partners load); same value every row. Value: "MSOA 2021". |
| `data_time_period` | `text` | Fixed-string annotation (Prior + Partners load); reporting period for this dataset, same value every row. |
| `data_web_link` | `text` | Fixed-string annotation (Prior + Partners load); source platform URL, same value every row. Value: "https://fingertips.phe.org.uk/". |
| `area_ha` | `double precision` | Area in hectares, computed at load from the geometry. Stale if the geometry is later edited. |
| `deaths_from_all_causes_all_ages_perc` | `double precision` | Standardised mortality ratio, not a percentage (England = 100). Fingertips indicator 93250 "Mortality from all causes", Persons, All ages, 2019 - 23 (5-year period): value. Unit: "per 100" (Indirectly standardised ratio). England 2019 - 23: 100. Same as `mortality_all_causes_2019_23_93250` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_all_causes_all_ages_count` | `double precision` | Count for Fingertips indicator 93250 "Mortality from all causes", Persons, All ages, 2019 - 23 (5-year period), Fingertips field `Count`. Fingertips: "The total number of deaths among persons of all ages." Same as `mortality_all_causes_2019_23_count_93250` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_all_causes_all_ages_denominator` | `double precision` | Denominator for Fingertips indicator 93250 "Mortality from all causes", Persons, All ages, 2019 - 23 (5-year period), Fingertips field `Denominator`. Its definition is in the indicator metadata file of the download. Same as `mortality_all_causes_2019_23_denom_93250` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_all_causes_all_ages_under_75_years_perc` | `double precision` | Standardised mortality ratio, not a percentage (England = 100). Fingertips indicator 93252 "Mortality from all causes (aged under 75)", Persons, <75 yrs, 2019 - 23 (5-year period): value. Unit: "per 100" (Indirectly standardised ratio). England 2019 - 23: 100. Same as `mortality_all_causes_u75_2019_23_93252` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_all_causes_all_ages_under_75_years_count` | `double precision` | Count for Fingertips indicator 93252 "Mortality from all causes (aged under 75)", Persons, <75 yrs, 2019 - 23 (5-year period), Fingertips field `Count`. Fingertips: "The total number of deaths among persons aged under 75 years." Same as `mortality_all_causes_u75_2019_23_count_93252` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_all_causes_all_ages_under_75_years_denominator` | `double precision` | Denominator for Fingertips indicator 93252 "Mortality from all causes (aged under 75)", Persons, <75 yrs, 2019 - 23 (5-year period), Fingertips field `Denominator`. Its definition is in the indicator metadata file of the download. Same as `mortality_all_causes_u75_2019_23_denom_93252` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_causes_considered_preventable_under_75_years_perc` | `double precision` | Standardised mortality ratio, not a percentage (England = 100). Fingertips indicator 93480 "Mortality from causes considered preventable (aged under 75)", Persons, <75 yrs, 2019 - 23 (5-year period): value. Unit: "per 100" (Indirectly standardised ratio). England 2019 - 23: 100. Same as `mortality_preventable_u75_2019_23_93480` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_causes_considered_preventable_under_75_years_count` | `double precision` | Count for Fingertips indicator 93480 "Mortality from causes considered preventable (aged under 75)", Persons, <75 yrs, 2019 - 23 (5-year period), Fingertips field `Count`. Fingertips: "The total number of deaths from causes considered preventable among persons aged under 75 years." Same as `mortality_preventable_u75_2019_23_count_93480` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_causes_considered_preventable_under_75_years_denomi` | `double precision` | Denominator for Fingertips indicator 93480 "Mortality from causes considered preventable (aged under 75)", Persons, <75 yrs, 2019 - 23 (5-year period), Fingertips field `Denominator`. Its definition is in the indicator metadata file of the download. Same as `mortality_preventable_u75_2019_23_denom_93480` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_all_cancer_all_ages_perc` | `double precision` | Standardised mortality ratio, not a percentage (England = 100). Fingertips indicator 93253 "Mortality from cancer", Persons, All ages, 2019 - 23 (5-year period): value. Unit: "per 100" (Indirectly standardised ratio). England 2019 - 23: 100. Same as `mortality_cancer_2019_23_93253` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_all_cancer_all_ages_count` | `double precision` | Count for Fingertips indicator 93253 "Mortality from cancer", Persons, All ages, 2019 - 23 (5-year period), Fingertips field `Count`. Fingertips: "The total number of deaths from all cancer among persons of all ages." Same as `mortality_cancer_2019_23_count_93253` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_all_cancer_all_ages_denominator` | `double precision` | Denominator for Fingertips indicator 93253 "Mortality from cancer", Persons, All ages, 2019 - 23 (5-year period), Fingertips field `Denominator`. Its definition is in the indicator metadata file of the download. Same as `mortality_cancer_2019_23_denom_93253` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_all_cancer_under_75_years_perc` | `double precision` | Standardised mortality ratio, not a percentage (England = 100). Fingertips indicator 93254 "Mortality from cancer (aged under 75)", Persons, <75 yrs, 2019 - 23 (5-year period): value. Unit: "per 100" (Indirectly standardised ratio). England 2019 - 23: 100. Same as `mortality_cancer_u75_2019_23_93254` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_all_cancer_under_75_years_count` | `double precision` | Count for Fingertips indicator 93254 "Mortality from cancer (aged under 75)", Persons, <75 yrs, 2019 - 23 (5-year period), Fingertips field `Count`. Fingertips: "The total number of deaths from all cancer among persons aged under 75 years." Same as `mortality_cancer_u75_2019_23_count_93254` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_all_cancer_under_75_years_denominator` | `double precision` | Denominator for Fingertips indicator 93254 "Mortality from cancer (aged under 75)", Persons, <75 yrs, 2019 - 23 (5-year period), Fingertips field `Denominator`. Its definition is in the indicator metadata file of the download. Same as `mortality_cancer_u75_2019_23_denom_93254` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_circulatory_disease_all_ages_perc` | `double precision` | Standardised mortality ratio, not a percentage (England = 100). Fingertips indicator 93255 "Mortality from cardiovascular disease", Persons, All ages, 2019 - 23 (5-year period): value. Unit: "per 100" (Indirectly standardised ratio). England 2019 - 23: 100. Same as `mortality_cardiovascular_2019_23_93255` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_circulatory_disease_all_ages_count` | `double precision` | Count for Fingertips indicator 93255 "Mortality from cardiovascular disease", Persons, All ages, 2019 - 23 (5-year period), Fingertips field `Count`. Fingertips: "The total number of deaths from cardiovascular disease among persons of all ages." Same as `mortality_cardiovascular_2019_23_count_93255` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_circulatory_disease_all_ages_denominator` | `double precision` | Denominator for Fingertips indicator 93255 "Mortality from cardiovascular disease", Persons, All ages, 2019 - 23 (5-year period), Fingertips field `Denominator`. Its definition is in the indicator metadata file of the download. Same as `mortality_cardiovascular_2019_23_denom_93255` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_circulatory_disease_all_ages_under_75_years_perc` | `double precision` | Standardised mortality ratio, not a percentage (England = 100). Fingertips indicator 93256 "Mortality from cardiovascular disease (aged under 75)", Persons, <75 yrs, 2019 - 23 (5-year period): value. Unit: "per 100" (Indirectly standardised ratio). England 2019 - 23: 100. Same as `mortality_cardiovascular_u75_2019_23_93256` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_circulatory_disease_all_ages_under_75_years_count` | `double precision` | Count for Fingertips indicator 93256 "Mortality from cardiovascular disease (aged under 75)", Persons, <75 yrs, 2019 - 23 (5-year period), Fingertips field `Count`. Fingertips: "The total number of deaths from cardiovascular disease among persons aged under 75 years" Same as `mortality_cardiovascular_u75_2019_23_count_93256` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_circulatory_disease_all_ages_under_75_years_denomin` | `double precision` | Denominator for Fingertips indicator 93256 "Mortality from cardiovascular disease (aged under 75)", Persons, <75 yrs, 2019 - 23 (5-year period), Fingertips field `Denominator`. Its definition is in the indicator metadata file of the download. Same as `mortality_cardiovascular_u75_2019_23_denom_93256` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_coronary_heart_disease_all_ages_perc` | `double precision` | Standardised mortality ratio, not a percentage (England = 100). Fingertips indicator 93257 "Mortality from coronary heart disease", Persons, All ages, 2019 - 23 (5-year period): value. Unit: "per 100" (Indirectly standardised ratio). England 2019 - 23: 100. Same as `mortality_coronary_heart_2019_23_93257` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_coronary_heart_disease_all_ages_count` | `double precision` | Count for Fingertips indicator 93257 "Mortality from coronary heart disease", Persons, All ages, 2019 - 23 (5-year period), Fingertips field `Count`. Fingertips: "The total number of deaths from coronary heart disease among persons of all ages" Same as `mortality_coronary_heart_2019_23_count_93257` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_coronary_heart_disease_all_ages_denominator` | `double precision` | Denominator for Fingertips indicator 93257 "Mortality from coronary heart disease", Persons, All ages, 2019 - 23 (5-year period), Fingertips field `Denominator`. Its definition is in the indicator metadata file of the download. Same as `mortality_coronary_heart_2019_23_denom_93257` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_respiratory_diseases_all_ages_perc` | `double precision` | Standardised mortality ratio, not a percentage (England = 100). Fingertips indicator 93260 "Mortality from respiratory diseases", Persons, All ages, 2019 - 23 (5-year period): value. Unit: "per 100" (Indirectly standardised ratio). England 2019 - 23: 100. Same as `mortality_respiratory_2019_23_93260` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_respiratory_diseases_all_ages_count` | `double precision` | Count for Fingertips indicator 93260 "Mortality from respiratory diseases", Persons, All ages, 2019 - 23 (5-year period), Fingertips field `Count`. Fingertips: "The total number of deaths from respiratory diseases among persons of all ages" Same as `mortality_respiratory_2019_23_count_93260` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_respiratory_diseases_all_ages_denominator` | `double precision` | Denominator for Fingertips indicator 93260 "Mortality from respiratory diseases", Persons, All ages, 2019 - 23 (5-year period), Fingertips field `Denominator`. Its definition is in the indicator metadata file of the download. Same as `mortality_respiratory_2019_23_denom_93260` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_stroke_perc` | `double precision` | Standardised mortality ratio, not a percentage (England = 100). Fingertips indicator 93259 "Mortality from stroke", Persons, All ages, 2019 - 23 (5-year period): value. Unit: "per 100" (Indirectly standardised ratio). England 2019 - 23: 100. Same as `mortality_stroke_2019_23_93259` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_stroke_count` | `double precision` | Count for Fingertips indicator 93259 "Mortality from stroke", Persons, All ages, 2019 - 23 (5-year period), Fingertips field `Count`. Fingertips: "The total number of deaths from stroke among persons of all ages." Same as `mortality_stroke_2019_23_count_93259` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `deaths_from_stroke_denominator` | `double precision` | Denominator for Fingertips indicator 93259 "Mortality from stroke", Persons, All ages, 2019 - 23 (5-year period), Fingertips field `Denominator`. Its definition is in the indicator metadata file of the download. Same as `mortality_stroke_2019_23_denom_93259` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `fid` | `bigint` | Row identifier made at load; not from Fingertips. |
| `msoa21hclnm` | `text` | House of Commons Library readable MSOA name. Source field `msoa21hclnm` from House of Commons Library MSOA Names v2.3 (13 February 2026), joined at load on msoa21cd. Open Parliament Licence. |
| `lad25cd` | `text` | Local Authority District 2025 code (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad25nm` | `text` | Local Authority District 2025 name (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `ctyua25cd` | `text` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `census_2021_population` | `integer` | Census 2021 usual residents of this area: ONS Census 2021 TS001 "Number of usual residents in households and communal establishments", Census Day 21 March 2021, joined on msoa21cd from uk_new.ref_census21_ts001_usual_residents. Unit: "Person". |
