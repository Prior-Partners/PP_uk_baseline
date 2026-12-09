# Office for Health Improvement and Disparities (OHID), Life Expectancy at Birth, Middle layer Super Output Areas (MSOA), 2019 to 2023

<p class="layer-short">Life Expectancy 2023</p>

`hth_ohid_msoa_life_expectancy_2023`<button class="md-clipboard md-icon" data-clipboard-text="hth_ohid_msoa_life_expectancy_2023" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/hth_ohid_msoa_life_expectancy_2023.png" alt="Styling preview of hth_ohid_msoa_life_expectancy_2023" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/hth_ohid_msoa_life_expectancy_2023.png" alt="Styling preview of hth_ohid_msoa_life_expectancy_2023" loading="lazy" class="layer-map layer-map--night">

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

- "Life expectancy is the average number of years a person would expect to live based on contemporary mortality rates. For a particular area and time period, it is an estimate of the average number of years a newborn baby would survive if he or she experienced the age specific mortality rates for that area and time period throughout his or her life. Figures reflect mortality among those living in an area in each time period, rather than mortality among those born in the area. The figures are not therefore the number of years a baby born in the area could actually expect to live, both because the mortality rates of the area are likely to change in the future and because many of those born in the area will live elsewhere for at least some part of their lives." (Fingertips indicator 93283 metadata, Definition)

**SCOPE**
{: .sec-label }

- England. 6,856 Middle layer Super Output Areas (2021 boundary), one row each; geometry from uk_baseline.adm_ons_msoa_boundary_2021.
- Period: 2019 to 2023. The figures held before (2019 to 2023, first version, from provisional populations) are kept in uk.archive_hth_ohid_msoa_life_expectancy_2019_23.

**CRS**
{: .sec-label }

- EPSG:27700 (British National Grid).

**LICENCE**
{: .sec-label }

- Fingertips sets reuse terms for each indicator. No in-house or non-commercial limit is stated for these indicators.
- 93283: "Please cite any use of this data as follows: Office for National Statistics (ONS), released 30 July 2026, ONS website, statistical bulletin, Health state life expectancy estimates for Middle layer Super Output Areas, England and Wales: 2019 to 2023" (Fingertips indicator metadata)
- Fingertips asks users to cite: Office for Health Improvement and Disparities. Public health profiles. 2026 https://fingertips.phe.org.uk/ © Crown copyright 2026.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- Boundary attributes (lad22cd, lad22nm, rgn22cd, rgn22nm) are LAD May 2022 / Region 2022 vintage. The April 2023 LAD reorganisations (creation of Cumberland, Westmorland and Furness, North Yorkshire UA, Somerset UA, and the Buckinghamshire merger) are not reflected. Region codes E12000001 to E12000009 are stable across vintages, so rgn22cd values would be identical if labelled rgn23cd or rgn24cd.
- Fingertips revised this indicator on 1 December 2026: "These data have been replaced with final estimates for 2019 to 2023 produced by ONS." (Fingertips indicator metadata, Notes)
- "Life expectancy values have not been presented for areas where an implausible life expectancy estimate was calculated." (same, Disclosure control). Empty for one MSOA (men).
- 159 values carry the note "Interpret with caution" (`male_data_note`, `female_data_note`): ONS used estimated death rates or populations for them.
- Suppressed, missing or unpublished values are empty, never a number such as -999.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm` — House of Commons Library readable MSOA name, joined at load on msoa21cd from House of Commons Library MSOA Names v2.3 (13 February 2026). Open Parliament Licence.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- hth_ohid_msoa21_life_expectancy_2023 (part): male_life_expectancy, female_life_expectancy, male_life_exp_ci95_lower, female_life_exp_ci95_lower, male_life_exp_ci95_upper, female_life_exp_ci95_upper

**LOADED INTO uk_baseline**
{: .sec-label }

- Loaded by PNC, 9 December 2026.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `fid` | `bigint` | Row identifier made at load; not from Fingertips. |
| `msoa21cd` | `text` | Source field `Area Code` from Fingertips (MSOA 2021 code). |
| `msoa21nm` | `text` | Geometry attribute from uk_baseline.adm_ons_msoa_boundary_2021 (canonical MSOA 2021 name; Fingertips' Area Name records the LAD name instead). |
| `geom` | `geometry(MultiPolygon,27700)` | Geometry from uk_baseline.adm_ons_msoa_boundary_2021. |
| `lad22cd` | `text` | Local Authority District 2022 code, best-fit assigned from the feature's Middle Layer Super Output Area (MSOA) 2021 code. The 2022 reference is the 2021 LAD geography that the MSOA 2021 names are scoped to. Joined at load from the ONS MSOA (2021) to LAD (2022) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad22nm` | `text` | Local Authority District 2022 name, best-fit assigned from the feature's MSOA 2021 code (the 2021 LAD geography matching the MSOA 2021 name scoping). Joined at load from the ONS MSOA (2021) to LAD (2022) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `rgn22cd` | `text` | Best-fit join from uk.ref_msoa21_lad22_rgn22_lu_dec2022_v2.rgn22cd. Codes E12000001 to E12000009 are stable across vintages. |
| `rgn22nm` | `text` | Best-fit join from uk.ref_msoa21_lad22_rgn22_lu_dec2022_v2.rgn22nm. |
| `bua22cd` | `text` | Best-fit join from uk.ref_msoa21_lad22_rgn22_lu_dec2022_v2.bua22cd (Built-Up Area 2022). |
| `bua22nm` | `text` | Best-fit join from uk.ref_msoa21_lad22_rgn22_lu_dec2022_v2.bua22nm. |
| `area_ha` | `double precision` | Area in hectares, computed at load from the geometry. Goes stale if the geometry is later edited. |
| `indicator_id` | `text` | Source field `Indicator ID`. Constant 93283 for every row. |
| `indicator_name` | `text` | Source field `Indicator Name`. Constant "Life expectancy at birth". |
| `parent_area_code` | `text` | Source field `Parent Code`. Constant E92000001 (England). |
| `parent_area_name` | `text` | Source field `Parent Name`. Constant "England". |
| `fingertips_area_name` | `text` | Source field `Area Name`. Note: Fingertips populates this with the LAD name, not the MSOA name; kept verbatim from source. |
| `area_type` | `text` | Source field `Area Type`. Constant "MSOA". |
| `age_group` | `text` | Source field `Age`. Constant "All ages" for this indicator. |
| `category_type` | `text` | Source field `Category Type`. Empty for this indicator. |
| `category` | `text` | Source field `Category`. Empty for this indicator. |
| `time_period` | `text` | Source field `Time period`. |
| `time_period_sortable` | `text` | Source field `Time period Sortable`. |
| `time_period_range` | `text` | Source field `Time period range`. |
| `male_life_expectancy` | `double precision` | Male: Source field `Value`. Unit: "Years". |
| `female_life_expectancy` | `double precision` | Female: Source field `Value`. Unit: "Years". |
| `male_life_exp_ci95_lower` | `double precision` | Male: Source field `Lower CI 95.0 limit`. Unit: "Years". |
| `female_life_exp_ci95_lower` | `double precision` | Female: Source field `Lower CI 95.0 limit`. Unit: "Years". |
| `male_life_exp_ci95_upper` | `double precision` | Male: Source field `Upper CI 95.0 limit`. Unit: "Years". |
| `female_life_exp_ci95_upper` | `double precision` | Female: Source field `Upper CI 95.0 limit`. Unit: "Years". |
| `male_life_exp_ci998_lower` | `double precision` | Male: Source field `Lower CI 99.8 limit`. Unit: "Years". Empty for the 2019-23 release. |
| `female_life_exp_ci998_lower` | `double precision` | Female: Source field `Lower CI 99.8 limit`. Unit: "Years". Empty for the 2019-23 release. |
| `male_life_exp_ci998_upper` | `double precision` | Male: Source field `Upper CI 99.8 limit`. Unit: "Years". Empty for the 2019-23 release. |
| `female_life_exp_ci998_upper` | `double precision` | Female: Source field `Upper CI 99.8 limit`. Unit: "Years". Empty for the 2019-23 release. |
| `male_case_count` | `double precision` | Male: Source field `Count`. Renamed from the source name `Count` to avoid clash with the SQL function. |
| `female_case_count` | `double precision` | Female: Source field `Count`. Renamed from the source name `Count` to avoid clash with the SQL function. |
| `male_denominator` | `double precision` | Male: Source field `Denominator`. |
| `female_denominator` | `double precision` | Female: Source field `Denominator`. |
| `male_data_note` | `text` | Male: Source field `Value note`. Note attached to the life expectancy estimate (provisional-population or suppression flag from the publisher). |
| `female_data_note` | `text` | Female: Source field `Value note`. Note attached to the life expectancy estimate (provisional-population or suppression flag from the publisher). |
| `male_recent_trend` | `text` | Male: Source field `Recent Trend`. |
| `female_recent_trend` | `text` | Female: Source field `Recent Trend`. |
| `male_vs_england` | `text` | Male: Source field `Compared to England value or percentiles`. |
| `female_vs_england` | `text` | Female: Source field `Compared to England value or percentiles`. |
| `male_vs_percentile` | `text` | Male: Source field `Compared to percentiles`. |
| `female_vs_percentile` | `text` | Female: Source field `Compared to percentiles`. |
| `male_new_data` | `text` | Male: Source field `New data`. |
| `female_new_data` | `text` | Female: Source field `New data`. |
| `male_vs_goal` | `text` | Male: Source field `Compared to goal`. |
| `female_vs_goal` | `text` | Female: Source field `Compared to goal`. |
| `msoa21hclnm` | `text` | House of Commons Library readable MSOA name. Source field `msoa21hclnm` from House of Commons Library MSOA Names v2.3 (13 February 2026), joined at load on msoa21cd. Open Parliament Licence. |
| `lad25cd` | `text` | Local Authority District 2025 code (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad25nm` | `text` | Local Authority District 2025 name (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `ctyua25cd` | `text` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `census_2021_population` | `integer` | Census 2021 usual residents of this area: ONS Census 2021 TS001 "Number of usual residents in households and communal establishments", Census Day 21 March 2021, joined on msoa21cd from uk_new.ref_census21_ts001_usual_residents. Unit: "Person". |
