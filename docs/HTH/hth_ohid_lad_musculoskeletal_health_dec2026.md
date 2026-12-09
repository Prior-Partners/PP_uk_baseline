# Office for Health Improvement and Disparities (OHID), Musculoskeletal Health, local authority districts (LAD), December 2026

<p class="layer-short">Musculoskeletal Health District 2026</p>

`hth_ohid_lad_musculoskeletal_health_dec2026`<button class="md-clipboard md-icon" data-clipboard-text="hth_ohid_lad_musculoskeletal_health_dec2026" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/hth_ohid_lad_musculoskeletal_health_dec2026.png" alt="Styling preview of hth_ohid_lad_musculoskeletal_health_dec2026" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/hth_ohid_lad_musculoskeletal_health_dec2026.png" alt="Styling preview of hth_ohid_lad_musculoskeletal_health_dec2026" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for Health Improvement and Disparities (OHID), Department of Health and Social Care, Fingertips public health profiles. Musculoskeletal health profile (profile 76), area type "Districts & UAs (from Apr 2023)", downloaded 7 December 2026 (December 2026 update), loaded as published for the indicators in SCOPE.
- File fingertips_profile_76_area_type_501_all_data.csv (26,461,392 bytes), from the Fingertips API all-data download by profile.

**DOCUMENTATION**
{: .sec-label }

- Profile                : https://fingertips.phe.org.uk/profile/msk
- Fingertips API         : https://fingertips.phe.org.uk/api
- Indicator definitions  : the Definitions tab of the profile, and the indicator metadata file in the download

**DEFINITIONS**
{: .sec-label }

- "Musculoskeletal conditions are the leading cause of pain and disability in England and account for one of the highest causes of sickness absence and productivity loss." (Fingertips, Musculoskeletal health profile introduction)
- 92443 Smoking prevalence: "Percentage of people aged 18 or over who smoke" (Fingertips indicator metadata)
- 93014 Physically active adults: "Percentage of people aged 19 and over who were active at moderate intensity for at least 150 minutes per week" (Fingertips indicator metadata)
- 93015 Physically inactive adults: "Percentage of people aged 19 and over who were not active at moderate intensity for at least 30 minutes per week" (Fingertips indicator metadata)
- 93088 Overweight or obese adults: "Percentage of adults aged 18 and over classified as overweight or obese" (Fingertips indicator metadata)
- 93376 % reporting depression or anxiety: "The percentage of all respondents to the question "What is the state of your health today?" who answered "moderately anxious or depressed", "severely anxious or depressed" or "extremely anxious or depressed"." (Fingertips indicator metadata)

**SCOPE**
{: .sec-label }

- England. 296 local authority districts in England (May 2025 boundary), one row each; geometry from uk_baseline.adm_ons_lad_boundary_may2025.
- 5 indicators chosen for the place_plus intake (filtered list of 29 October 2026): 92443 Smoking prevalence; 93014 Physically active adults; 93015 Physically inactive adults; 93088 Overweight or obese adults; 93376 % reporting depression or anxiety.
- 5 series (indicator, sex, age and period length). Each has one column per published period, oldest first (48 columns), and for its latest period the lower and upper limits of the 95% confidence interval, the count and the denominator where Fingertips publishes them (15 columns). Column names: <indicator>_<period>_<indicator id>; lci95 and uci95 are the lower and upper limits of the 95% confidence interval; denom is the denominator.
- Not loaded (kept in the G: download): breakdown rows (deprivation deciles and other categories), the 99.8% confidence limits, value notes, trend and comparison fields, and the profile's other indicators.

**CRS**
{: .sec-label }

- EPSG:27700 (British National Grid). Fingertips publishes no geometry; the shapes come from uk_baseline.adm_ons_lad_boundary_may2025, joined on lad25cd.

**LICENCE**
{: .sec-label }

- Fingertips sets reuse terms for each indicator; no single licence covers this layer. No in-house or non-commercial limit is stated for these indicators.
- 92443: "Data may be reused referencing the Annual Population Survey" (Fingertips indicator metadata)
- 93014, 93015, 93088, 93376: no reuse statement in the Fingertips indicator metadata.
- Fingertips asks users to cite: Office for Health Improvement and Disparities. Public health profiles. 2026 https://fingertips.phe.org.uk/ © Crown copyright 2026.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- Barnsley and Sheffield are published by Fingertips under E08000016 and E08000019; lad25cd carries their 2025 codes E08000038 and E08000039 (data manager's decision, 3 December 2026); area_code keeps Fingertips' codes.
- Suppressed, missing or unpublished values are empty, never a number such as -999.
- Fingertips writes a rate of 0 beside the notes "Value cannot be calculated as number of cases is too small" and "Value not published for data quality reasons" when it has no value. Those cells are empty here (data manager's decision, 7 December 2026): adult smoking 2025 (City of London).
- For some indicators Fingertips gives one value to two areas: Hackney and City of London, Cornwall and Isles of Scilly, Leicester or Leicestershire and Rutland combined; county values applied to the new North Yorkshire, Somerset and Buckinghamshire unitary authorities for earlier years.
- Fingertips attaches a value note to 81 of the loaded values (for example "There is a data quality issue with this value", "Value for North Yorkshire Cty applied to North Yorkshire UA"); the notes are in the download, not in this table.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- hth_ohid_lad25_depression_anxiety_prevalence_2017 (equal): depression_anxiety_<years>_93376
- hth_ohid_lad25_overweight_prevalence_adults_2025 (equal): overweight_obese_adults_<years>_93088
- hth_sportengland_lad25_physical_activity_combined_2025 (part): physically_active_adults_<years>_93014, physically_inactive_adults_<years>_93015
- Also holds indicators of Fingertips profiles that are not loaded as layers of their own: Vision (adult smoking, physically active adults, physically inactive adults, overweight adults); Diabetes (adult smoking, physically inactive adults, overweight adults); Respiratory disease (adult smoking); Liver disease (overweight adults).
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
| `physically_active_adults_2015_16_93014` | `double precision` | Fingertips indicator 93014 "Percentage of physically active adults", Persons, 19+ yrs, 2015/16 (1-year period): value. Unit: "%" (Proportion). England 2015/16: 66.1336. |
| `physically_active_adults_2016_17_93014` | `double precision` | Fingertips indicator 93014 "Percentage of physically active adults", Persons, 19+ yrs, 2016/17 (1-year period): value. Unit: "%" (Proportion). England 2016/17: 66.00507. |
| `physically_active_adults_2017_18_93014` | `double precision` | Fingertips indicator 93014 "Percentage of physically active adults", Persons, 19+ yrs, 2017/18 (1-year period): value. Unit: "%" (Proportion). England 2017/18: 66.2597. |
| `physically_active_adults_2018_19_93014` | `double precision` | Fingertips indicator 93014 "Percentage of physically active adults", Persons, 19+ yrs, 2018/19 (1-year period): value. Unit: "%" (Proportion). England 2018/19: 67.20808. |
| `physically_active_adults_2019_20_93014` | `double precision` | Fingertips indicator 93014 "Percentage of physically active adults", Persons, 19+ yrs, 2019/20 (1-year period): value. Unit: "%" (Proportion). England 2019/20: 66.38141. |
| `physically_active_adults_2020_21_93014` | `double precision` | Fingertips indicator 93014 "Percentage of physically active adults", Persons, 19+ yrs, 2020/21 (1-year period): value. Unit: "%" (Proportion). England 2020/21: 65.9373. |
| `physically_active_adults_2021_22_93014` | `double precision` | Fingertips indicator 93014 "Percentage of physically active adults", Persons, 19+ yrs, 2021/22 (1-year period): value. Unit: "%" (Proportion). England 2021/22: 67.30976. |
| `physically_active_adults_2022_23_93014` | `double precision` | Fingertips indicator 93014 "Percentage of physically active adults", Persons, 19+ yrs, 2022/23 (1-year period): value. Unit: "%" (Proportion). England 2022/23: 67.14226. |
| `physically_active_adults_2023_24_93014` | `double precision` | Fingertips indicator 93014 "Percentage of physically active adults", Persons, 19+ yrs, 2023/24 (1-year period): value. Unit: "%" (Proportion). England 2023/24: 67.38448. |
| `physically_active_adults_2024_25_93014` | `double precision` | Fingertips indicator 93014 "Percentage of physically active adults", Persons, 19+ yrs, 2024/25 (1-year period): value. Unit: "%" (Proportion). England 2024/25: 67.99134. |
| `physically_active_adults_2024_25_lci95_93014` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 93014 "Percentage of physically active adults", Persons, 19+ yrs, 2024/25 (1-year period). Unit: "%" (Proportion). |
| `physically_active_adults_2024_25_uci95_93014` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 93014 "Percentage of physically active adults", Persons, 19+ yrs, 2024/25 (1-year period). Unit: "%" (Proportion). |
| `physically_active_adults_2024_25_denom_93014` | `double precision` | Denominator for Fingertips indicator 93014 "Percentage of physically active adults", Persons, 19+ yrs, 2024/25 (1-year period), Fingertips field `Denominator`. Fingertips: "Weighted number of respondents aged 19 and over, with valid responses to questions on physical activity." |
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
| `depression_anxiety_2014_15_93376` | `double precision` | Fingertips indicator 93376 "% reporting depression or anxiety", Persons, 18+ yrs, 2014/15 (1-year period): value. Unit: "%" (Proportion). England 2014/15: 12.4387619092787. |
| `depression_anxiety_2015_16_93376` | `double precision` | Fingertips indicator 93376 "% reporting depression or anxiety", Persons, 18+ yrs, 2015/16 (1-year period): value. Unit: "%" (Proportion). England 2015/16: 12.7040697951189. |
| `depression_anxiety_2016_17_93376` | `double precision` | Fingertips indicator 93376 "% reporting depression or anxiety", Persons, 18+ yrs, 2016/17 (1-year period): value. Unit: "%" (Proportion). England 2016/17: 13.7418187392573. |
| `depression_anxiety_2016_17_lci95_93376` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 93376 "% reporting depression or anxiety", Persons, 18+ yrs, 2016/17 (1-year period). Unit: "%" (Proportion). |
| `depression_anxiety_2016_17_uci95_93376` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 93376 "% reporting depression or anxiety", Persons, 18+ yrs, 2016/17 (1-year period). Unit: "%" (Proportion). |
| `depression_anxiety_2016_17_denom_93376` | `double precision` | Denominator for Fingertips indicator 93376 "% reporting depression or anxiety", Persons, 18+ yrs, 2016/17 (1-year period), Fingertips field `Denominator`. Fingertips: "Number of survey respondents" |
| `geom` | `geometry(MultiPolygon,27700)` | Geometry from uk_baseline.adm_ons_lad_boundary_may2025 (full resolution, extent of the realm), joined on lad25cd; MultiPolygon in EPSG:27700. |
| `ctyua25cd` | `text` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `census_2021_population` | `integer` | Census 2021 usual residents of this area: ONS Census 2021 TS001 "Number of usual residents in households and communal establishments", Census Day 21 March 2021, joined on lad25cd from uk_new.ref_census21_ts001_usual_residents. Unit: "Person". The four unitary authorities formed in April 2023 carry the sum of their former districts' figures; Barnsley and Sheffield carry their 2021 figures under their 2025 codes. |
