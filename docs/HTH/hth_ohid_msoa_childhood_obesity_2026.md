# Office for Health Improvement and Disparities (OHID), Childhood Obesity, Middle layer Super Output Areas (MSOA), 2023/24 to 2025/26

<p class="layer-short">Childhood Obesity</p>

`hth_ohid_msoa_childhood_obesity_2026`<button class="md-clipboard md-icon" data-clipboard-text="hth_ohid_msoa_childhood_obesity_2026" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/hth_ohid_msoa_childhood_obesity_2026.png" alt="Styling preview of hth_ohid_msoa_childhood_obesity_2026" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/hth_ohid_msoa_childhood_obesity_2026.png" alt="Styling preview of hth_ohid_msoa_childhood_obesity_2026" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for Health Improvement and Disparities (OHID), Department of Health and Social Care, Fingertips public health profiles. Obesity, physical activity and nutrition (profile 32), area type "MSOA", downloaded 8 December 2026 (December 2026 update).
- The same figures as uk_baseline.hth_ohid_msoa_obesity_activity_nutrition_dec2026, which also holds earlier periods.

**DOCUMENTATION**
{: .sec-label }

- Profile                : https://fingertips.phe.org.uk/profile/obesity-physical-activity-nutrition
- Fingertips API         : https://fingertips.phe.org.uk/api
- Indicator definitions  : the Definitions tab of the profile, and the indicator metadata file in the download

**DEFINITIONS**
{: .sec-label }

- 93105 Reception prevalence of obesity (including severe obesity), 3 years data combined: "Proportion of children aged 4 to 5 years in the obesity category." (Fingertips indicator metadata)
- 93106 Reception prevalence of overweight (including obesity), 3 years data combined: "Proportion of children aged 4 to 5 years in the overweight or obesity category." (Fingertips indicator metadata)
- 93107 Year 6 prevalence of obesity (including severe obesity), 3 years data combined: "Proportion of children aged 10 to 11 years in the obesity category." (Fingertips indicator metadata)
- 93108 Year 6 prevalence of overweight (including obesity), 3 years data combined: "Proportion of children aged 10 to 11 years in the overweight or obesity category." (Fingertips indicator metadata)

**SCOPE**
{: .sec-label }

- England. 6,856 Middle layer Super Output Areas (2021 boundary), one row each; geometry from uk_baseline.adm_ons_msoa_boundary_2021.
- Period: 2023/24 to 2025/26. The figures held before (2021/22 to 2023/24, on 2011 MSOAs) are kept in uk.archive_hth_ohid_msoa_childhood_obesity_2021_24.

**CRS**
{: .sec-label }

- EPSG:27700 (British National Grid).

**LICENCE**
{: .sec-label }

- Fingertips sets reuse terms for each indicator. No in-house or non-commercial limit is stated for these indicators.
- 93105, 93106, 93107, 93108: "Please cite any use of this website as follows specifying the date of access: Office for Health Improvement and Disparities. Obesity, physical activity and nutrition profile. 2025 https://fingertips.phe.org.uk © Crown copyright" (Fingertips indicator metadata)
- Fingertips asks users to cite: Office for Health Improvement and Disparities. Public health profiles. 2026 https://fingertips.phe.org.uk/ © Crown copyright 2026.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- MSOAs with no value, of 6,856: Reception prevalence of obesity (including severe obesity), 3 years data combined: 361; Reception prevalence of overweight (including obesity), 3 years data combined: 26; Year 6 prevalence of obesity (including severe obesity), 3 years data combined: 45; Year 6 prevalence of overweight (including obesity), 3 years data combined: 28.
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
| `reception_prevalence_of_obesity_perc` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period): value. Unit: "%" (Proportion). England 2023/24 - 25/26: 10.2808. Same as `reception_obesity_2023_24_25_26_93105` in uk_baseline.hth_ohid_msoa_obesity_activity_nutrition_dec2026. |
| `reception_prevalence_of_obesity_count` | `double precision` | Count for Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Count`. Its definition is in the indicator metadata file of the download. Same as `reception_obesity_2023_24_25_26_count_93105` in uk_baseline.hth_ohid_msoa_obesity_activity_nutrition_dec2026. |
| `reception_prevalence_of_obesity_denominator` | `double precision` | Denominator for Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Denominator`. Fingertips: "Number of children in reception (aged 4 to 5 years) with a valid height and weight measured by the NCMP." Same as `reception_obesity_2023_24_25_26_denom_93105` in uk_baseline.hth_ohid_msoa_obesity_activity_nutrition_dec2026. |
| `reception_prevalence_of_overweight_perc` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period): value. Unit: "%" (Proportion). England 2023/24 - 25/26: 23.11978. Same as `reception_overweight_2023_24_25_26_93106` in uk_baseline.hth_ohid_msoa_obesity_activity_nutrition_dec2026. |
| `reception_prevalence_of_overweight_count` | `double precision` | Count for Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Count`. Its definition is in the indicator metadata file of the download. Same as `reception_overweight_2023_24_25_26_count_93106` in uk_baseline.hth_ohid_msoa_obesity_activity_nutrition_dec2026. |
| `reception_prevalence_of_overweight_denominator` | `double precision` | Denominator for Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Denominator`. Fingertips: "Number of children in reception (aged 4 to 5 years) with a valid height and weight measured by the NCMP." Same as `reception_overweight_2023_24_25_26_denom_93106` in uk_baseline.hth_ohid_msoa_obesity_activity_nutrition_dec2026. |
| `year_6_prevalence_of_obesity_perc` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period): value. Unit: "%" (Proportion). England 2023/24 - 25/26: 22.38309. Same as `year6_obesity_2023_24_25_26_93107` in uk_baseline.hth_ohid_msoa_obesity_activity_nutrition_dec2026. |
| `year_6_prevalence_of_obesity_count` | `double precision` | Count for Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Count`. Its definition is in the indicator metadata file of the download. Same as `year6_obesity_2023_24_25_26_count_93107` in uk_baseline.hth_ohid_msoa_obesity_activity_nutrition_dec2026. |
| `year_6_prevalence_of_obesity_denominator` | `double precision` | Denominator for Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Denominator`. Fingertips: "Number of children in year 6 (aged 10 to 11 years) with a valid height and weight measured by the NCMP." Same as `year6_obesity_2023_24_25_26_denom_93107` in uk_baseline.hth_ohid_msoa_obesity_activity_nutrition_dec2026. |
| `year_6_prevalence_of_overweight_perc` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period): value. Unit: "%" (Proportion). England 2023/24 - 25/26: 36.28645. Same as `year6_overweight_2023_24_25_26_93108` in uk_baseline.hth_ohid_msoa_obesity_activity_nutrition_dec2026. |
| `year_6_prevalence_of_overweight_count` | `double precision` | Count for Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Count`. Its definition is in the indicator metadata file of the download. Same as `year6_overweight_2023_24_25_26_count_93108` in uk_baseline.hth_ohid_msoa_obesity_activity_nutrition_dec2026. |
| `year_6_prevalence_of_overweight_denominator` | `double precision` | Denominator for Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Denominator`. Fingertips: "The number of children in year 6 (aged 10 to 11 years) with a valid height and weight measured by the NCMP." Same as `year6_overweight_2023_24_25_26_denom_93108` in uk_baseline.hth_ohid_msoa_obesity_activity_nutrition_dec2026. |
| `fid` | `bigint` | Row identifier made at load; not from Fingertips. |
| `msoa21hclnm` | `text` | House of Commons Library readable MSOA name. Source field `msoa21hclnm` from House of Commons Library MSOA Names v2.3 (13 February 2026), joined at load on msoa21cd. Open Parliament Licence. |
| `lad25cd` | `text` | Local Authority District 2025 code (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad25nm` | `text` | Local Authority District 2025 name (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `ctyua25cd` | `text` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `census_2021_population` | `integer` | Census 2021 usual residents of this area: ONS Census 2021 TS001 "Number of usual residents in households and communal establishments", Census Day 21 March 2021, joined on msoa21cd from uk_new.ref_census21_ts001_usual_residents. Unit: "Person". |
