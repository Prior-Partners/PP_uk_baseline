# Office for Health Improvement and Disparities (OHID), NHS Health Check, counties and unitary authorities (CTYUA), December 2026

<p class="layer-short">NHS Health Check County 2026</p>

`hth_ohid_ctyua_nhs_health_check_dec2026`<button class="md-clipboard md-icon" data-clipboard-text="hth_ohid_ctyua_nhs_health_check_dec2026" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/hth_ohid_ctyua_nhs_health_check_dec2026.png" alt="Styling preview of hth_ohid_ctyua_nhs_health_check_dec2026" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/hth_ohid_ctyua_nhs_health_check_dec2026.png" alt="Styling preview of hth_ohid_ctyua_nhs_health_check_dec2026" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for Health Improvement and Disparities (OHID), Department of Health and Social Care, Fingertips public health profiles. NHS Health Check (profile 65), area type "Counties & UAs (from Apr 2023)", downloaded 8 December 2026 (December 2026 update), loaded as published for the indicators in SCOPE.
- File fingertips_profile_65_area_type_502_all_data.csv (36,820,896 bytes), from the Fingertips API all-data download by profile.

**DOCUMENTATION**
{: .sec-label }

- Profile                : https://fingertips.phe.org.uk/profile/nhs-health-check-detailed
- Fingertips API         : https://fingertips.phe.org.uk/api
- Indicator definitions  : the Definitions tab of the profile, and the indicator metadata file in the download

**DEFINITIONS**
{: .sec-label }

- "The NHS Health Check programme aims to help prevent heart disease, stroke, diabetes, kidney disease and certain types of dementia." (Fingertips, NHS Health Check introduction)
- 92443 Smoking prevalence: "Percentage of people aged 18 or over who smoke" (Fingertips indicator metadata)
- 93015 Physically inactive adults: "Percentage of people aged 19 and over who were not active at moderate intensity for at least 30 minutes per week" (Fingertips indicator metadata)
- 93088 Overweight or obese adults: "Percentage of adults aged 18 and over classified as overweight or obese" (Fingertips indicator metadata)
- 91733 People invited for an NHS Health Check per year: "Percentage of the eligible population, aged 40 – 74 years, offered an NHS Health Check per financial year" (Fingertips indicator metadata)
- 91734 People receiving an NHS Health Check per year: "Percentage of the eligible population, aged 40 – 74 years, receiving an NHS Health Check in the financial year" (Fingertips indicator metadata)
- 91735 People taking up an NHS Health Check invite per year: "Percentage of people invited for an NHS Health Check taking one up in the financial year" (Fingertips indicator metadata)

**SCOPE**
{: .sec-label }

- England. 153 counties and unitary authorities in England (December 2025 boundary), one row each; geometry from uk_baseline.adm_ons_counties_unitary_authorities_dec2025.
- 6 indicators chosen for the place_plus intake (filtered list of 29 October 2026): 92443 Smoking prevalence; 93015 Physically inactive adults; 93088 Overweight or obese adults; 91733 People invited for an NHS Health Check per year; 91734 People receiving an NHS Health Check per year; 91735 People taking up an NHS Health Check invite per year.
- 6 series (indicator, sex, age and period length). Each has one column per published period, oldest first (74 columns), and for its latest period the lower and upper limits of the 95% confidence interval, the count and the denominator where Fingertips publishes them (21 columns). Column names: <indicator>_<period>_<indicator id>; lci95 and uci95 are the lower and upper limits of the 95% confidence interval; denom is the denominator.
- Not loaded (kept in the G: download): breakdown rows (deprivation deciles and other categories), the 99.8% confidence limits, value notes, trend and comparison fields, and the profile's other indicators.

**CRS**
{: .sec-label }

- EPSG:27700 (British National Grid). Fingertips publishes no geometry; the shapes come from uk_baseline.adm_ons_counties_unitary_authorities_dec2025, joined on ctyua25cd.

**LICENCE**
{: .sec-label }

- Fingertips sets reuse terms for each indicator; no single licence covers this layer. No in-house or non-commercial limit is stated for these indicators.
- 92443: "Data may be reused referencing the Annual Population Survey" (Fingertips indicator metadata)
- 91733, 91734, 91735: "These source data are publically available and there are no restrictions on their re-use." (Fingertips indicator metadata)
- 93015, 93088: no reuse statement in the Fingertips indicator metadata.
- Fingertips asks users to cite: Office for Health Improvement and Disparities. Public health profiles. 2026 https://fingertips.phe.org.uk/ © Crown copyright 2026.

**DATA QUALITY CAVEATS**
{: .sec-label }

- The Isles of Scilly carry no Spatial Development Strategy (SDS) area; `sds_name` and `sds_group` are empty there.
- Barnsley and Sheffield are published by Fingertips under E08000016 and E08000019; ctyua25cd carries their 2025 codes E08000038 and E08000039 (data manager's decision, 3 December 2026); area_code keeps Fingertips' codes.
- 32 NHS Health Check values are over 100% (Fingertips note: "Value over 100% - see metadata for caveat"); loaded as published.
- Invite uptake (91735): Fingertips publishes 0 in 35 cases where it gives no number of people invited, mostly in 2020/21 to 2022/23; loaded as published. Read them as "no invites", not as "nobody came".
- Checks received (91734): Fingertips publishes 0 in 32 cases, 30 of them in 2020/21 to 2022/23 and two for the Isles of Scilly (2023/24, and 2025/26 with 0 of 648 eligible people); loaded as published.
- Suppressed, missing or unpublished values are empty, never a number such as -999.
- Fingertips writes a rate of 0 beside the notes "Value cannot be calculated as number of cases is too small" and "Value not published for data quality reasons" when it has no value. Those cells are empty here (data manager's decision, 7 December 2026): adult smoking 2025 (City of London).
- For earlier years the former county's value is applied to the new unitary authority: North Yorkshire, Somerset, Buckinghamshire.
- Fingertips attaches a value note to 144 of the loaded values (for example "Value for North Yorkshire Cty applied to North Yorkshire UA", "Value for Somerset Cty applied to Somerset UA"); the notes are in the download, not in this table.

**ENRICHMENT**
{: .sec-label }

- `ctyua25nm`, `sds_name` / `sds_group` — county or unitary authority name at 1 April 2025, and Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's county or unitary authority 2025 code (`ctyua25cd`) via uk.ref_lad25_ctyua25_sds_lu_jul2026.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- hth_ohid_ctyua25_health_checks_combined_2026 (equal): health_check_invited_<years>_91733, health_check_received_<years>_91734, health_check_taken_up_<years>_91735
- Also holds indicators of Fingertips profiles that are not loaded as county layers of their own: Adult mental health and wellbeing (adult smoking, overweight adults); Cardiovascular disease (health checks received, adult smoking, physically inactive adults, overweight adults); Dementia (physically inactive adults, health checks received); Diabetes (health checks received, adult smoking, physically inactive adults, overweight adults).
- place_plus also keeps counts, denominators and England values for every period; this layer keeps counts and denominators for the latest period only.

**LOADED INTO uk_baseline**
{: .sec-label }

- Loaded by PNC, 8 December 2026.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `gid` | `bigint` | Row identifier made at load; not from Fingertips. |
| `area_code` | `text` | Source field `Area Code`: Fingertips area code; Barnsley and Sheffield as Fingertips publishes them (E08000016, E08000019). |
| `area_name` | `text` | Source field `Area Name`: Fingertips area name. |
| `ctyua25cd` | `text` | County or unitary authority code, December 2025: Fingertips' `Area Code`, with Barnsley E08000016 and Sheffield E08000019 given their 2025 codes E08000038 and E08000039 (data manager's decision, 3 December 2026). |
| `smoking_prevalence_adults_2011_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2011 (1-year period): value. Unit: "%" (Proportion). England 2011: 19.842. |
| `smoking_prevalence_adults_2012_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2012 (1-year period): value. Unit: "%" (Proportion). England 2012: 19.3157. |
| `smoking_prevalence_adults_2013_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2013 (1-year period): value. Unit: "%" (Proportion). England 2013: 18.3925. |
| `smoking_prevalence_adults_2014_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2014 (1-year period): value. Unit: "%" (Proportion). England 2014: 17.8498. |
| `smoking_prevalence_adults_2015_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2015 (1-year period): value. Unit: "%" (Proportion). England 2015: 16.9234. |
| `smoking_prevalence_adults_2016_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2016 (1-year period): value. Unit: "%" (Proportion). England 2016: 15.5195. |
| `smoking_prevalence_adults_2017_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2017 (1-year period): value. Unit: "%" (Proportion). England 2017: 14.8681. |
| `smoking_prevalence_adults_2018_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2018 (1-year period): value. Unit: "%" (Proportion). England 2018: 14.4493116721904. |
| `smoking_prevalence_adults_2019_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2019 (1-year period): value. Unit: "%" (Proportion). England 2019: 13.8821327715042. |
| `smoking_prevalence_adults_2020_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2020 (1-year period): value. Unit: "%" (Proportion). England 2020: 12.8. |
| `smoking_prevalence_adults_2021_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2021 (1-year period): value. Unit: "%" (Proportion). England 2021: 12.1. |
| `smoking_prevalence_adults_2022_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2022 (1-year period): value. Unit: "%" (Proportion). England 2022: 11.5. |
| `smoking_prevalence_adults_2023_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2023 (1-year period): value. Unit: "%" (Proportion). England 2023: 10.9. |
| `smoking_prevalence_adults_2024_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2024 (1-year period): value. Unit: "%" (Proportion). England 2024: 10.43214. |
| `smoking_prevalence_adults_2025_92443` | `double precision` | Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2025 (1-year period): value. Unit: "%" (Proportion). England 2025: 9.51247. |
| `smoking_prevalence_adults_2025_lci95_92443` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2025 (1-year period). Unit: "%" (Proportion). |
| `smoking_prevalence_adults_2025_uci95_92443` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2025 (1-year period). Unit: "%" (Proportion). |
| `smoking_prevalence_adults_2025_denom_92443` | `double precision` | Denominator for Fingertips indicator 92443 "Smoking Prevalence in adults (aged 18 and over) - current smokers (APS)", Persons, 18+ yrs, 2025 (1-year period), Fingertips field `Denominator`. Fingertips: "Total number of respondents (with valid recorded smoking status) aged 18+and over from the Annual Population Survey." |
| `physically_inactive_adults_2015_16_93015` | `double precision` | Fingertips indicator 93015 "Percentage of physically inactive adults", Persons, 19+ yrs, 2015/16 (1-year period): value. Unit: "%" (Proportion). England 2015/16: 22.33011. |
| `physically_inactive_adults_2016_17_93015` | `double precision` | Fingertips indicator 93015 "Percentage of physically inactive adults", Persons, 19+ yrs, 2016/17 (1-year period): value. Unit: "%" (Proportion). England 2016/17: 22.24111. |
| `physically_inactive_adults_2017_18_93015` | `double precision` | Fingertips indicator 93015 "Percentage of physically inactive adults", Persons, 19+ yrs, 2017/18 (1-year period): value. Unit: "%" (Proportion). England 2017/18: 22.2272. |
| `physically_inactive_adults_2018_19_93015` | `double precision` | Fingertips indicator 93015 "Percentage of physically inactive adults", Persons, 19+ yrs, 2018/19 (1-year period): value. Unit: "%" (Proportion). England 2018/19: 21.39067. |
| `physically_inactive_adults_2019_20_93015` | `double precision` | Fingertips indicator 93015 "Percentage of physically inactive adults", Persons, 19+ yrs, 2019/20 (1-year period): value. Unit: "%" (Proportion). England 2019/20: 22.90233. |
| `physically_inactive_adults_2020_21_93015` | `double precision` | Fingertips indicator 93015 "Percentage of physically inactive adults", Persons, 19+ yrs, 2020/21 (1-year period): value. Unit: "%" (Proportion). England 2020/21: 23.37551. |
| `physically_inactive_adults_2021_22_93015` | `double precision` | Fingertips indicator 93015 "Percentage of physically inactive adults", Persons, 19+ yrs, 2021/22 (1-year period): value. Unit: "%" (Proportion). England 2021/22: 22.26142. |
| `physically_inactive_adults_2022_23_93015` | `double precision` | Fingertips indicator 93015 "Percentage of physically inactive adults", Persons, 19+ yrs, 2022/23 (1-year period): value. Unit: "%" (Proportion). England 2022/23: 22.5966. |
| `physically_inactive_adults_2023_24_93015` | `double precision` | Fingertips indicator 93015 "Percentage of physically inactive adults", Persons, 19+ yrs, 2023/24 (1-year period): value. Unit: "%" (Proportion). England 2023/24: 21.99799. |
| `physically_inactive_adults_2024_25_93015` | `double precision` | Fingertips indicator 93015 "Percentage of physically inactive adults", Persons, 19+ yrs, 2024/25 (1-year period): value. Unit: "%" (Proportion). England 2024/25: 21.81841. |
| `physically_inactive_adults_2024_25_lci95_93015` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 93015 "Percentage of physically inactive adults", Persons, 19+ yrs, 2024/25 (1-year period). Unit: "%" (Proportion). |
| `physically_inactive_adults_2024_25_uci95_93015` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 93015 "Percentage of physically inactive adults", Persons, 19+ yrs, 2024/25 (1-year period). Unit: "%" (Proportion). |
| `physically_inactive_adults_2024_25_denom_93015` | `double precision` | Denominator for Fingertips indicator 93015 "Percentage of physically inactive adults", Persons, 19+ yrs, 2024/25 (1-year period), Fingertips field `Denominator`. Fingertips: "Weighted number of respondents aged 19 and over, with valid responses to questions on physical activity." |
| `overweight_obese_adults_2015_16_93088` | `double precision` | Fingertips indicator 93088 "Overweight (including obesity) prevalence in adults, (using adjusted self-reported height and weight)", Persons, 18+ yrs, 2015/16 (1-year period): value. Unit: "%" (Proportion). England 2015/16: 61.24163. |
| `overweight_obese_adults_2016_17_93088` | `double precision` | Fingertips indicator 93088 "Overweight (including obesity) prevalence in adults, (using adjusted self-reported height and weight)", Persons, 18+ yrs, 2016/17 (1-year period): value. Unit: "%" (Proportion). England 2016/17: 61.31358. |
| `overweight_obese_adults_2017_18_93088` | `double precision` | Fingertips indicator 93088 "Overweight (including obesity) prevalence in adults, (using adjusted self-reported height and weight)", Persons, 18+ yrs, 2017/18 (1-year period): value. Unit: "%" (Proportion). England 2017/18: 61.86629. |
| `overweight_obese_adults_2018_19_93088` | `double precision` | Fingertips indicator 93088 "Overweight (including obesity) prevalence in adults, (using adjusted self-reported height and weight)", Persons, 18+ yrs, 2018/19 (1-year period): value. Unit: "%" (Proportion). England 2018/19: 61.99153. |
| `overweight_obese_adults_2019_20_93088` | `double precision` | Fingertips indicator 93088 "Overweight (including obesity) prevalence in adults, (using adjusted self-reported height and weight)", Persons, 18+ yrs, 2019/20 (1-year period): value. Unit: "%" (Proportion). England 2019/20: 62.62869. |
| `overweight_obese_adults_2020_21_93088` | `double precision` | Fingertips indicator 93088 "Overweight (including obesity) prevalence in adults, (using adjusted self-reported height and weight)", Persons, 18+ yrs, 2020/21 (1-year period): value. Unit: "%" (Proportion). England 2020/21: 63.31274. |
| `overweight_obese_adults_2021_22_93088` | `double precision` | Fingertips indicator 93088 "Overweight (including obesity) prevalence in adults, (using adjusted self-reported height and weight)", Persons, 18+ yrs, 2021/22 (1-year period): value. Unit: "%" (Proportion). England 2021/22: 63.80687. |
| `overweight_obese_adults_2022_23_93088` | `double precision` | Fingertips indicator 93088 "Overweight (including obesity) prevalence in adults, (using adjusted self-reported height and weight)", Persons, 18+ yrs, 2022/23 (1-year period): value. Unit: "%" (Proportion). England 2022/23: 63.9507. |
| `overweight_obese_adults_2023_24_93088` | `double precision` | Fingertips indicator 93088 "Overweight (including obesity) prevalence in adults, (using adjusted self-reported height and weight)", Persons, 18+ yrs, 2023/24 (1-year period): value. Unit: "%" (Proportion). England 2023/24: 64.46064. |
| `overweight_obese_adults_2024_25_93088` | `double precision` | Fingertips indicator 93088 "Overweight (including obesity) prevalence in adults, (using adjusted self-reported height and weight)", Persons, 18+ yrs, 2024/25 (1-year period): value. Unit: "%" (Proportion). England 2024/25: 64.64231. |
| `overweight_obese_adults_2024_25_lci95_93088` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 93088 "Overweight (including obesity) prevalence in adults, (using adjusted self-reported height and weight)", Persons, 18+ yrs, 2024/25 (1-year period). Unit: "%" (Proportion). |
| `overweight_obese_adults_2024_25_uci95_93088` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 93088 "Overweight (including obesity) prevalence in adults, (using adjusted self-reported height and weight)", Persons, 18+ yrs, 2024/25 (1-year period). Unit: "%" (Proportion). |
| `overweight_obese_adults_2024_25_denom_93088` | `double precision` | Denominator for Fingertips indicator 93088 "Overweight (including obesity) prevalence in adults, (using adjusted self-reported height and weight)", Persons, 18+ yrs, 2024/25 (1-year period), Fingertips field `Denominator`. Fingertips: "Number of adults aged 18+ and over with valid height and weight recorded." |
| `health_check_invited_2013_14_91733` | `double precision` | Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2013/14 (1-year period): value. Unit: "%" (Proportion). England 2013/14: 18.4195253965535. |
| `health_check_invited_2014_15_91733` | `double precision` | Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2014/15 (1-year period): value. Unit: "%" (Proportion). England 2014/15: 19.6928476095914. |
| `health_check_invited_2015_16_91733` | `double precision` | Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2015/16 (1-year period): value. Unit: "%" (Proportion). England 2015/16: 18.8094403347832. |
| `health_check_invited_2016_17_91733` | `double precision` | Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2016/17 (1-year period): value. Unit: "%" (Proportion). England 2016/17: 17.0225478639597. |
| `health_check_invited_2017_18_91733` | `double precision` | Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2017/18 (1-year period): value. Unit: "%" (Proportion). England 2017/18: 17.2838961503363. |
| `health_check_invited_2018_19_91733` | `double precision` | Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2018/19 (1-year period): value. Unit: "%" (Proportion). England 2018/19: 17.59645834. |
| `health_check_invited_2019_20_91733` | `double precision` | Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2019/20 (1-year period): value. Unit: "%" (Proportion). England 2019/20: 17.6640025198244. |
| `health_check_invited_2020_21_91733` | `double precision` | Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2020/21 (1-year period): value. Unit: "%" (Proportion). England 2020/21: 3.10459905006796. |
| `health_check_invited_2021_22_91733` | `double precision` | Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2021/22 (1-year period): value. Unit: "%" (Proportion). England 2021/22: 8.57914021282191. |
| `health_check_invited_2022_23_91733` | `double precision` | Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2022/23 (1-year period): value. Unit: "%" (Proportion). England 2022/23: 18.4048695699005. |
| `health_check_invited_2023_24_91733` | `double precision` | Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2023/24 (1-year period): value. Unit: "%" (Proportion). England 2023/24: 22.14500817. |
| `health_check_invited_2024_25_91733` | `double precision` | Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2024/25 (1-year period): value. Unit: "%" (Proportion). England 2024/25: 23.9553084350082. |
| `health_check_invited_2025_26_91733` | `double precision` | Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2025/26 (1-year period): value. Unit: "%" (Proportion). England 2025/26: 23.7673125272292. |
| `health_check_invited_2025_26_lci95_91733` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2025/26 (1-year period). Unit: "%" (Proportion). |
| `health_check_invited_2025_26_uci95_91733` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2025/26 (1-year period). Unit: "%" (Proportion). |
| `health_check_invited_2025_26_count_91733` | `double precision` | Count for Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2025/26 (1-year period), Fingertips field `Count`. Fingertips: "Number of people aged 40-74 eligible for an NHS Health Check who were offered an NHS Health Check in the financial year." |
| `health_check_invited_2025_26_denom_91733` | `double precision` | Denominator for Fingertips indicator 91733 "People invited for an NHS Health Check per year", Persons, 40-74 yrs, 2025/26 (1-year period), Fingertips field `Denominator`. Fingertips: "Number of people aged 40-74 eligible for an NHS Health Check in the financial year." |
| `health_check_received_2013_14_91734` | `double precision` | Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2013/14 (1-year period): value. Unit: "%" (Proportion). England 2013/14: 9.03359036196839. |
| `health_check_received_2014_15_91734` | `double precision` | Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2014/15 (1-year period): value. Unit: "%" (Proportion). England 2014/15: 9.61405623165817. |
| `health_check_received_2015_16_91734` | `double precision` | Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2015/16 (1-year period): value. Unit: "%" (Proportion). England 2015/16: 9.0099554035816. |
| `health_check_received_2016_17_91734` | `double precision` | Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2016/17 (1-year period): value. Unit: "%" (Proportion). England 2016/17: 8.49539026237887. |
| `health_check_received_2017_18_91734` | `double precision` | Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2017/18 (1-year period): value. Unit: "%" (Proportion). England 2017/18: 8.28547408647534. |
| `health_check_received_2018_19_91734` | `double precision` | Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2018/19 (1-year period): value. Unit: "%" (Proportion). England 2018/19: 8.08117818. |
| `health_check_received_2019_20_91734` | `double precision` | Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2019/20 (1-year period): value. Unit: "%" (Proportion). England 2019/20: 7.7237838997844. |
| `health_check_received_2020_21_91734` | `double precision` | Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2020/21 (1-year period): value. Unit: "%" (Proportion). England 2020/21: 1.21215233692333. |
| `health_check_received_2021_22_91734` | `double precision` | Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2021/22 (1-year period): value. Unit: "%" (Proportion). England 2021/22: 3.47813485315813. |
| `health_check_received_2022_23_91734` | `double precision` | Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2022/23 (1-year period): value. Unit: "%" (Proportion). England 2022/23: 7.15206125164752. |
| `health_check_received_2023_24_91734` | `double precision` | Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2023/24 (1-year period): value. Unit: "%" (Proportion). England 2023/24: 8.838594761. |
| `health_check_received_2024_25_91734` | `double precision` | Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2024/25 (1-year period): value. Unit: "%" (Proportion). England 2024/25: 8.98666348535744. |
| `health_check_received_2025_26_91734` | `double precision` | Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2025/26 (1-year period): value. Unit: "%" (Proportion). England 2025/26: 8.23589829954554. |
| `health_check_received_2025_26_lci95_91734` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2025/26 (1-year period). Unit: "%" (Proportion). |
| `health_check_received_2025_26_uci95_91734` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2025/26 (1-year period). Unit: "%" (Proportion). |
| `health_check_received_2025_26_count_91734` | `double precision` | Count for Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2025/26 (1-year period), Fingertips field `Count`. Fingertips: "Number of people aged 40-74 eligible for an NHS Health Check who were recorded as receiving an NHS Health Check in the financial year" |
| `health_check_received_2025_26_denom_91734` | `double precision` | Denominator for Fingertips indicator 91734 "People receiving an NHS Health Check per year", Persons, 40-74 yrs, 2025/26 (1-year period), Fingertips field `Denominator`. Fingertips: "Number of people aged 40-74 eligible for an NHS Health Check in the financial year." |
| `health_check_taken_up_2013_14_91735` | `double precision` | Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2013/14 (1-year period): value. Unit: "%" (Crude rate). England 2013/14: 49.0435565927158. |
| `health_check_taken_up_2014_15_91735` | `double precision` | Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2014/15 (1-year period): value. Unit: "%" (Crude rate). England 2014/15: 48.8200407693992. |
| `health_check_taken_up_2015_16_91735` | `double precision` | Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2015/16 (1-year period): value. Unit: "%" (Crude rate). England 2015/16: 47.9012413087062. |
| `health_check_taken_up_2016_17_91735` | `double precision` | Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2016/17 (1-year period): value. Unit: "%" (Crude rate). England 2016/17: 49.9066904101083. |
| `health_check_taken_up_2017_18_91735` | `double precision` | Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2017/18 (1-year period): value. Unit: "%" (Crude rate). England 2017/18: 47.9375368516901. |
| `health_check_taken_up_2018_19_91735` | `double precision` | Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2018/19 (1-year period): value. Unit: "%" (Crude rate). England 2018/19: 45.92502665. |
| `health_check_taken_up_2019_20_91735` | `double precision` | Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2019/20 (1-year period): value. Unit: "%" (Crude rate). England 2019/20: 43.7261254413655. |
| `health_check_taken_up_2020_21_91735` | `double precision` | Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2020/21 (1-year period): value. Unit: "%" (Crude rate). England 2020/21: 39.0437643436372. |
| `health_check_taken_up_2021_22_91735` | `double precision` | Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2021/22 (1-year period): value. Unit: "%" (Crude rate). England 2021/22: 40.5417648724275. |
| `health_check_taken_up_2022_23_91735` | `double precision` | Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2022/23 (1-year period): value. Unit: "%" (Crude rate). England 2022/23: 38.8596138890551. |
| `health_check_taken_up_2023_24_91735` | `double precision` | Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2023/24 (1-year period): value. Unit: "%" (Crude rate). England 2023/24: 39.91235719. |
| `health_check_taken_up_2024_25_91735` | `double precision` | Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2024/25 (1-year period): value. Unit: "%" (Crude rate). England 2024/25: 37.5142883663495. |
| `health_check_taken_up_2025_26_91735` | `double precision` | Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2025/26 (1-year period): value. Unit: "%" (Crude rate). England 2025/26: 34.6522068496807. |
| `health_check_taken_up_2025_26_lci95_91735` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2025/26 (1-year period). Unit: "%" (Crude rate). |
| `health_check_taken_up_2025_26_uci95_91735` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2025/26 (1-year period). Unit: "%" (Crude rate). |
| `health_check_taken_up_2025_26_count_91735` | `double precision` | Count for Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2025/26 (1-year period), Fingertips field `Count`. Fingertips: "Number of people aged 40-74 eligible for an NHS Health Check who received an NHS Health Check in the financial year" |
| `health_check_taken_up_2025_26_denom_91735` | `double precision` | Denominator for Fingertips indicator 91735 "People taking up an NHS Health Check invite per year", Persons, 40-74 yrs, 2025/26 (1-year period), Fingertips field `Denominator`. Fingertips: "Number of people aged 40-74 eligible for an NHS Health Check who were offered an NHS Health Check in the financial year" |
| `geom` | `geometry(MultiPolygon,27700)` | Geometry from uk_baseline.adm_ons_counties_unitary_authorities_dec2025 (full resolution, extent of the realm), joined on ctyua25cd; MultiPolygon in EPSG:27700. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's county or unitary authority 2025 code (`ctyua25cd`). Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's county or unitary authority 2025 code (`ctyua25cd`). Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's county or unitary authority 2025 code (`ctyua25cd`). Open Government Licence v3.0. |
| `census_2021_population` | `integer` | Census 2021 usual residents of this area: ONS Census 2021 TS001 "Number of usual residents in households and communal establishments", Census Day 21 March 2021, joined on ctyua25cd from uk_new.ref_census21_ts001_usual_residents. Unit: "Person". The four unitary authorities formed in April 2023 carry the sum of their former districts' figures; Barnsley and Sheffield carry their 2021 figures under their 2025 codes. |
