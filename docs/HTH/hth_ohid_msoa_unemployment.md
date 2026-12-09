# Office for Health Improvement and Disparities (OHID), Unemployment, Middle layer Super Output Areas (MSOA), 2024/25

<p class="layer-short">Unemployment</p>

`hth_ohid_msoa_unemployment`<button class="md-clipboard md-icon" data-clipboard-text="hth_ohid_msoa_unemployment" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/hth_ohid_msoa_unemployment.png" alt="Styling preview of hth_ohid_msoa_unemployment" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/hth_ohid_msoa_unemployment.png" alt="Styling preview of hth_ohid_msoa_unemployment" loading="lazy" class="layer-map layer-map--night">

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

- 93097 Unemployment: people claiming out of work benefit (aged 16 to 64): "Claimant rate: Percentage of the working age population who are claiming Jobseeker's Allowance plus those who claim Universal Credit and are required to seek work and be available for work" (Fingertips indicator metadata)
- 93098 Long-term unemployment: people claiming out of work benefit for over 12 months (aged 16 to 64): "Average monthly claimants of Jobseeker's Allowance who have been claiming for more than 12 months, expressed as a rate per 1,000 of the working age population." (Fingertips indicator metadata)

**SCOPE**
{: .sec-label }

- England. 6,856 Middle layer Super Output Areas (2021 boundary), one row each; geometry from uk_baseline.adm_ons_msoa_boundary_2021.
- Period: 2024/25. The figures held before (2021/22, on 2011 MSOAs) are kept in uk.archive_hth_ohid_msoa_unemployment_2021_22.

**CRS**
{: .sec-label }

- EPSG:27700 (British National Grid).

**LICENCE**
{: .sec-label }

- Fingertips sets reuse terms for each indicator. No in-house or non-commercial limit is stated for these indicators.
- 93097, 93098: "Under the terms of the Open Government Licence (OGL) and UK Government Licensing Framework (launched 30 September 2010), anyone wishing to use or reuse ONS material, whether commercially or privately, may do so freely without a specific application for a licence, subject to the conditions of the OGL and the Framework." (Fingertips indicator metadata)
- Fingertips asks users to cite: Office for Health Improvement and Disparities. Public health profiles. 2026 https://fingertips.phe.org.uk/ © Crown copyright 2026.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- The figures count people claiming out-of-work benefit, not everyone who is unemployed in the Office for National Statistics sense.
- 163 of the 179 MSOAs redrawn in 2021 have no benefit claimant figures in Fingertips. They are empty and nothing is estimated.
- Long-term benefit claimants 2024/25 (93098): Fingertips adds up monthly figures from which counts under 5 were removed. 3,354 MSOAs show 0 with a count of 0, kept as published (data manager's decision, 8 December 2026); a 0 can mean under 5 people each month, not necessarily nobody. The other figures run low too, because their small months were removed as well.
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
| `unemployment_perc` | `double precision` | Fingertips indicator 93097 "Unemployment: people claiming out of work benefit (aged 16 to 64)", Persons, 16-64 yrs, 2024/25 (1-year period): value. Unit: "%" (Proportion). England 2024/25: 4.06565. Same as `out_of_work_benefit_claimants_2024_25_93097` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `unemployment_count` | `double precision` | Count for Fingertips indicator 93097 "Unemployment: people claiming out of work benefit (aged 16 to 64)", Persons, 16-64 yrs, 2024/25 (1-year period), Fingertips field `Count`. Fingertips: "Number of people claiming Jobseeker's Allowance plus those who claim Universal Credit and are required to seek work and be available for work" Same as `out_of_work_benefit_claimants_2024_25_count_93097` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `unemployment_denominator` | `double precision` | Denominator for Fingertips indicator 93097 "Unemployment: people claiming out of work benefit (aged 16 to 64)", Persons, 16-64 yrs, 2024/25 (1-year period), Fingertips field `Denominator`. Fingertips: "Working-age population aged 16 to 64 years old" Same as `out_of_work_benefit_claimants_2024_25_denom_93097` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `long_term_unemployment_rate_per_1000_working_age_population` | `double precision` | Fingertips indicator 93098 "Long-term unemployment: people claiming out of work benefit for over 12 months (aged 16 to 64)", Persons, 16-64 yrs, 2024/25 (1-year period): value. Unit: "per 1,000" (Crude rate). England 2024/25: 0.51. Same as `long_term_benefit_claimants_2024_25_93098` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `long_term_unemployment_count` | `double precision` | Count for Fingertips indicator 93098 "Long-term unemployment: people claiming out of work benefit for over 12 months (aged 16 to 64)", Persons, 16-64 yrs, 2024/25 (1-year period), Fingertips field `Count`. Fingertips: "Mean monthly number of persons aged 16 years and over who had been claiming Jobseeker's Allowance for more than 12 months" Same as `long_term_benefit_claimants_2024_25_count_93098` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `long_term_unemployment_denominator` | `double precision` | Denominator for Fingertips indicator 93098 "Long-term unemployment: people claiming out of work benefit for over 12 months (aged 16 to 64)", Persons, 16-64 yrs, 2024/25 (1-year period), Fingertips field `Denominator`. Fingertips: "Working-age population aged 16 to 64 years old" Same as `long_term_benefit_claimants_2024_25_denom_93098` in uk_baseline.hth_ohid_msoa_local_health_dec2026. |
| `fid` | `bigint` | Row identifier made at load; not from Fingertips. |
| `msoa21hclnm` | `text` | House of Commons Library readable MSOA name. Source field `msoa21hclnm` from House of Commons Library MSOA Names v2.3 (13 February 2026), joined at load on msoa21cd. Open Parliament Licence. |
| `lad25cd` | `text` | Local Authority District 2025 code (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad25nm` | `text` | Local Authority District 2025 name (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `ctyua25cd` | `text` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `census_2021_population` | `integer` | Census 2021 usual residents of this area: ONS Census 2021 TS001 "Number of usual residents in households and communal establishments", Census Day 21 March 2021, joined on msoa21cd from uk_new.ref_census21_ts001_usual_residents. Unit: "Person". |
