# Office for Health Improvement and Disparities (OHID), Obesity, Physical Activity and Nutrition, Middle layer Super Output Areas (MSOA), December 2026

<p class="layer-short">Obesity Physical Activity and Nutrition MSOA 2026</p>

`hth_ohid_msoa_obesity_activity_nutrition_dec2026`<button class="md-clipboard md-icon" data-clipboard-text="hth_ohid_msoa_obesity_activity_nutrition_dec2026" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/hth_ohid_msoa_obesity_activity_nutrition_dec2026.png" alt="Styling preview of hth_ohid_msoa_obesity_activity_nutrition_dec2026" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/hth_ohid_msoa_obesity_activity_nutrition_dec2026.png" alt="Styling preview of hth_ohid_msoa_obesity_activity_nutrition_dec2026" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for Health Improvement and Disparities (OHID), Department of Health and Social Care, Fingertips public health profiles. Obesity, physical activity and nutrition (profile 32), area type "MSOA", downloaded 8 December 2026 (December 2026 update), loaded as published for the indicators in SCOPE.
- File fingertips_profile_32_area_type_3_all_data.csv (122,416,567 bytes), from the Fingertips API all-data download by profile.

**DOCUMENTATION**
{: .sec-label }

- Profile                : https://fingertips.phe.org.uk/profile/obesity-physical-activity-nutrition
- Fingertips API         : https://fingertips.phe.org.uk/api
- Indicator definitions  : the Definitions tab of the profile, and the indicator metadata file in the download

**DEFINITIONS**
{: .sec-label }

- "This profile presents the latest available data to help understand and monitor the patterns and trends in obesity, physical activity and nutrition at national, regional, and local levels in England." (Fingertips, Obesity, physical activity and nutrition introduction)
- 93105 Reception prevalence of obesity (including severe obesity), 3 years data combined: "Proportion of children aged 4 to 5 years in the obesity category." (Fingertips indicator metadata)
- 93106 Reception prevalence of overweight (including obesity), 3 years data combined: "Proportion of children aged 4 to 5 years in the overweight or obesity category." (Fingertips indicator metadata)
- 93107 Year 6 prevalence of obesity (including severe obesity), 3 years data combined: "Proportion of children aged 10 to 11 years in the obesity category." (Fingertips indicator metadata)
- 93108 Year 6 prevalence of overweight (including obesity), 3 years data combined: "Proportion of children aged 10 to 11 years in the overweight or obesity category." (Fingertips indicator metadata)

**SCOPE**
{: .sec-label }

- England. 6,856 Middle layer Super Output Areas in England (2021 boundary), one row each; geometry from uk_baseline.adm_ons_msoa_boundary_2021.
- 4 indicators chosen for the place_plus intake (filtered list of 29 October 2026): 93105 Reception prevalence of obesity (including severe obesity), 3 years data combined; 93106 Reception prevalence of overweight (including obesity), 3 years data combined; 93107 Year 6 prevalence of obesity (including severe obesity), 3 years data combined; 93108 Year 6 prevalence of overweight (including obesity), 3 years data combined.
- 4 series (indicator, sex, age and period length). Each has one column per published period, oldest first (60 columns), and for its latest period the lower and upper limits of the 95% confidence interval, the count and the denominator where Fingertips publishes them (16 columns). Column names: <indicator>_<period>_<indicator id>; lci95 and uci95 are the lower and upper limits of the 95% confidence interval; denom is the denominator.
- Not loaded (kept in the G: download): breakdown rows (deprivation deciles and other categories), the 99.8% confidence limits, value notes, trend and comparison fields, and the profile's other indicators.

**CRS**
{: .sec-label }

- EPSG:27700 (British National Grid). Fingertips publishes no geometry; the shapes come from uk_baseline.adm_ons_msoa_boundary_2021, joined on msoa21cd.

**LICENCE**
{: .sec-label }

- Fingertips sets reuse terms for each indicator. No in-house or non-commercial limit is stated for these indicators.
- 93105, 93106, 93107, 93108: "Please cite any use of this website as follows specifying the date of access: Office for Health Improvement and Disparities. Obesity, physical activity and nutrition profile. 2025 https://fingertips.phe.org.uk © Crown copyright" (Fingertips indicator metadata)
- Fingertips asks users to cite: Office for Health Improvement and Disparities. Public health profiles. 2026 https://fingertips.phe.org.uk/ © Crown copyright 2026.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- Periods from 2008/09 - 10/11 to 2016/17 - 18/19: Fingertips has no values for the 179 MSOAs whose codes changed in 2021. Those cells are empty and nothing is estimated (data manager's decision, 8 December 2026).
- Fingertips gives no value for any MSOA in 2018/19 - 20/21 ("Value not published for data quality reasons"), so that period has no columns.
- Suppressed, missing or unpublished values are empty, never a number such as -999.
- Fingertips attaches a value note to 16,921 of the loaded values (for example "Data for 2019/20 is underrepresented due to paused measurements in March 2020 - see metadata for details"); the notes are in the download, not in this table.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm`, `lad22cd` / `lad22nm`, `lad25cd` / `lad25nm` — joined at load on the source msoa21cd from the MSOA 2021 backbone (uk_baseline.adm_ons_msoa_boundary_2021): House of Commons Library readable MSOA name (Open Parliament Licence) and the ONS MSOA-to-district best-fit assignments (Open Government Licence v3.0).

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- hth_ohid_msoa21_childhood_obesity_2024 (equal): reception_obesity_2021_22_23_24_93105, reception_overweight_2021_22_23_24_93106, year6_obesity_2021_22_23_24_93107, year6_overweight_2021_22_23_24_93108
- place_plus also keeps counts, denominators and England values for every period; this layer keeps counts and denominators for the latest period only.

**LOADED INTO uk_baseline**
{: .sec-label }

- Loaded by PNC, 8 December 2026.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `gid` | `bigint` | Row identifier made at load; not from Fingertips. |
| `area_code` | `text` | Source field `Area Code`: Fingertips area code; the same as msoa21cd. |
| `area_name` | `text` | Source field `Area Name`: Fingertips area name. |
| `msoa21cd` | `text` | Middle layer Super Output Area 2021 code: Fingertips' `Area Code`, matched to the 2021 boundary. |
| `reception_obesity_2008_09_10_11_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2008/09 - 10/11 (3-year period): value. Unit: "%" (Proportion). England 2008/09 - 10/11: 9.619992261. |
| `reception_obesity_2009_10_11_12_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2009/10 - 11/12 (3-year period): value. Unit: "%" (Proportion). England 2009/10 - 11/12: 9.580413073. |
| `reception_obesity_2010_11_12_13_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2010/11 - 12/13 (3-year period): value. Unit: "%" (Proportion). England 2010/11 - 12/13: 9.394398072. |
| `reception_obesity_2011_12_13_14_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2011/12 - 13/14 (3-year period): value. Unit: "%" (Proportion). England 2011/12 - 13/14: 9.410079762. |
| `reception_obesity_2012_13_14_15_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2012/13 - 14/15 (3-year period): value. Unit: "%" (Proportion). England 2012/13 - 14/15: 9.272757819. |
| `reception_obesity_2013_14_15_16_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2013/14 - 15/16 (3-year period): value. Unit: "%" (Proportion). England 2013/14 - 15/16: 9.288772324. |
| `reception_obesity_2014_15_16_17_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2014/15 - 16/17 (3-year period): value. Unit: "%" (Proportion). England 2014/15 - 16/17: 9.338392695. |
| `reception_obesity_2015_16_17_18_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2015/16 - 17/18 (3-year period): value. Unit: "%" (Proportion). England 2015/16 - 17/18: 9.486681822. |
| `reception_obesity_2016_17_18_19_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2016/17 - 18/19 (3-year period): value. Unit: "%" (Proportion). England 2016/17 - 18/19: 9.60853. |
| `reception_obesity_2017_18_19_20_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2017/18 - 19/20 (3-year period): value. Unit: "%" (Proportion). England 2017/18 - 19/20: 9.67017. |
| `reception_obesity_2019_20_21_22_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2019/20 - 21/22 (3-year period): value. Unit: "%" (Proportion). England 2019/20 - 21/22: 9.88208. |
| `reception_obesity_2020_21_22_23_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2020/21 - 22/23 (3-year period): value. Unit: "%" (Proportion). England 2020/21 - 22/23: 9.69132. |
| `reception_obesity_2021_22_23_24_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2021/22 - 23/24 (3-year period): value. Unit: "%" (Proportion). England 2021/22 - 23/24: 9.63542. |
| `reception_obesity_2022_23_24_25_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2022/23 - 24/25 (3-year period): value. Unit: "%" (Proportion). England 2022/23 - 24/25: 9.7542. |
| `reception_obesity_2023_24_25_26_93105` | `double precision` | Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period): value. Unit: "%" (Proportion). England 2023/24 - 25/26: 10.2808. |
| `reception_obesity_2023_24_25_26_lci95_93105` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period). Unit: "%" (Proportion). |
| `reception_obesity_2023_24_25_26_uci95_93105` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period). Unit: "%" (Proportion). |
| `reception_obesity_2023_24_25_26_count_93105` | `double precision` | Count for Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Count`. Its definition is in the indicator metadata file of the download. |
| `reception_obesity_2023_24_25_26_denom_93105` | `double precision` | Denominator for Fingertips indicator 93105 "Reception prevalence of obesity (including severe obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Denominator`. Fingertips: "Number of children in reception (aged 4 to 5 years) with a valid height and weight measured by the NCMP." |
| `reception_overweight_2008_09_10_11_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2008/09 - 10/11 (3-year period): value. Unit: "%" (Proportion). England 2008/09 - 10/11: 22.83420241. |
| `reception_overweight_2009_10_11_12_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2009/10 - 11/12 (3-year period): value. Unit: "%" (Proportion). England 2009/10 - 11/12: 22.75495036. |
| `reception_overweight_2010_11_12_13_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2010/11 - 12/13 (3-year period): value. Unit: "%" (Proportion). England 2010/11 - 12/13: 22.46424662. |
| `reception_overweight_2011_12_13_14_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2011/12 - 13/14 (3-year period): value. Unit: "%" (Proportion). England 2011/12 - 13/14: 22.44214317. |
| `reception_overweight_2012_13_14_15_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2012/13 - 14/15 (3-year period): value. Unit: "%" (Proportion). England 2012/13 - 14/15: 22.21493574. |
| `reception_overweight_2013_14_15_16_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2013/14 - 15/16 (3-year period): value. Unit: "%" (Proportion). England 2013/14 - 15/16: 22.18315382. |
| `reception_overweight_2014_15_16_17_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2014/15 - 16/17 (3-year period): value. Unit: "%" (Proportion). England 2014/15 - 16/17: 22.2210011. |
| `reception_overweight_2015_16_17_18_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2015/16 - 17/18 (3-year period): value. Unit: "%" (Proportion). England 2015/16 - 17/18: 22.38124089. |
| `reception_overweight_2016_17_18_19_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2016/17 - 18/19 (3-year period): value. Unit: "%" (Proportion). England 2016/17 - 18/19: 22.53067. |
| `reception_overweight_2017_18_19_20_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2017/18 - 19/20 (3-year period): value. Unit: "%" (Proportion). England 2017/18 - 19/20: 22.59906. |
| `reception_overweight_2019_20_21_22_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2019/20 - 21/22 (3-year period): value. Unit: "%" (Proportion). England 2019/20 - 21/22: 22.56116. |
| `reception_overweight_2020_21_22_23_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2020/21 - 22/23 (3-year period): value. Unit: "%" (Proportion). England 2020/21 - 22/23: 22.08869. |
| `reception_overweight_2021_22_23_24_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2021/22 - 23/24 (3-year period): value. Unit: "%" (Proportion). England 2021/22 - 23/24: 21.8748. |
| `reception_overweight_2022_23_24_25_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2022/23 - 24/25 (3-year period): value. Unit: "%" (Proportion). England 2022/23 - 24/25: 22.27767. |
| `reception_overweight_2023_24_25_26_93106` | `double precision` | Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period): value. Unit: "%" (Proportion). England 2023/24 - 25/26: 23.11978. |
| `reception_overweight_2023_24_25_26_lci95_93106` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period). Unit: "%" (Proportion). |
| `reception_overweight_2023_24_25_26_uci95_93106` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period). Unit: "%" (Proportion). |
| `reception_overweight_2023_24_25_26_count_93106` | `double precision` | Count for Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Count`. Its definition is in the indicator metadata file of the download. |
| `reception_overweight_2023_24_25_26_denom_93106` | `double precision` | Denominator for Fingertips indicator 93106 "Reception prevalence of overweight (including obesity), 3 years data combined", Persons, 4-5 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Denominator`. Fingertips: "Number of children in reception (aged 4 to 5 years) with a valid height and weight measured by the NCMP." |
| `year6_obesity_2008_09_10_11_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2008/09 - 10/11 (3-year period): value. Unit: "%" (Proportion). England 2008/09 - 10/11: 18.70460758. |
| `year6_obesity_2009_10_11_12_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2009/10 - 11/12 (3-year period): value. Unit: "%" (Proportion). England 2009/10 - 11/12: 18.99410633. |
| `year6_obesity_2010_11_12_13_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2010/11 - 12/13 (3-year period): value. Unit: "%" (Proportion). England 2010/11 - 12/13: 19.05372465. |
| `year6_obesity_2011_12_13_14_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2011/12 - 13/14 (3-year period): value. Unit: "%" (Proportion). England 2011/12 - 13/14: 19.07176728. |
| `year6_obesity_2012_13_14_15_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2012/13 - 14/15 (3-year period): value. Unit: "%" (Proportion). England 2012/13 - 14/15: 19.03275287. |
| `year6_obesity_2013_14_15_16_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2013/14 - 15/16 (3-year period): value. Unit: "%" (Proportion). England 2013/14 - 15/16: 19.34101539. |
| `year6_obesity_2014_15_16_17_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2014/15 - 16/17 (3-year period): value. Unit: "%" (Proportion). England 2014/15 - 16/17: 19.63640039. |
| `year6_obesity_2015_16_17_18_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2015/16 - 17/18 (3-year period): value. Unit: "%" (Proportion). England 2015/16 - 17/18: 19.98639757. |
| `year6_obesity_2016_17_18_19_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2016/17 - 18/19 (3-year period): value. Unit: "%" (Proportion). England 2016/17 - 18/19: 20.11636. |
| `year6_obesity_2017_18_19_20_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2017/18 - 19/20 (3-year period): value. Unit: "%" (Proportion). England 2017/18 - 19/20: 20.43598. |
| `year6_obesity_2019_20_21_22_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2019/20 - 21/22 (3-year period): value. Unit: "%" (Proportion). England 2019/20 - 21/22: 21.60598. |
| `year6_obesity_2020_21_22_23_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2020/21 - 22/23 (3-year period): value. Unit: "%" (Proportion). England 2020/21 - 22/23: 22.46898. |
| `year6_obesity_2021_22_23_24_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2021/22 - 23/24 (3-year period): value. Unit: "%" (Proportion). England 2021/22 - 23/24: 22.72753. |
| `year6_obesity_2022_23_24_25_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2022/23 - 24/25 (3-year period): value. Unit: "%" (Proportion). England 2022/23 - 24/25: 22.33163. |
| `year6_obesity_2023_24_25_26_93107` | `double precision` | Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period): value. Unit: "%" (Proportion). England 2023/24 - 25/26: 22.38309. |
| `year6_obesity_2023_24_25_26_lci95_93107` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period). Unit: "%" (Proportion). |
| `year6_obesity_2023_24_25_26_uci95_93107` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period). Unit: "%" (Proportion). |
| `year6_obesity_2023_24_25_26_count_93107` | `double precision` | Count for Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Count`. Its definition is in the indicator metadata file of the download. |
| `year6_obesity_2023_24_25_26_denom_93107` | `double precision` | Denominator for Fingertips indicator 93107 "Year 6 prevalence of obesity (including severe obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Denominator`. Fingertips: "Number of children in year 6 (aged 10 to 11 years) with a valid height and weight measured by the NCMP." |
| `year6_overweight_2008_09_10_11_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2008/09 - 10/11 (3-year period): value. Unit: "%" (Proportion). England 2008/09 - 10/11: 33.13593931. |
| `year6_overweight_2009_10_11_12_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2009/10 - 11/12 (3-year period): value. Unit: "%" (Proportion). England 2009/10 - 11/12: 33.55261919. |
| `year6_overweight_2010_11_12_13_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2010/11 - 12/13 (3-year period): value. Unit: "%" (Proportion). England 2010/11 - 12/13: 33.54061386. |
| `year6_overweight_2011_12_13_14_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2011/12 - 13/14 (3-year period): value. Unit: "%" (Proportion). England 2011/12 - 13/14: 33.5788494. |
| `year6_overweight_2012_13_14_15_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2012/13 - 14/15 (3-year period): value. Unit: "%" (Proportion). England 2012/13 - 14/15: 33.36076641. |
| `year6_overweight_2013_14_15_16_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2013/14 - 15/16 (3-year period): value. Unit: "%" (Proportion). England 2013/14 - 15/16: 33.64892935. |
| `year6_overweight_2014_15_16_17_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2014/15 - 16/17 (3-year period): value. Unit: "%" (Proportion). England 2014/15 - 16/17: 33.89256811. |
| `year6_overweight_2015_16_17_18_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2015/16 - 17/18 (3-year period): value. Unit: "%" (Proportion). England 2015/16 - 17/18: 34.24665945. |
| `year6_overweight_2016_17_18_19_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2016/17 - 18/19 (3-year period): value. Unit: "%" (Proportion). England 2016/17 - 18/19: 34.28864. |
| `year6_overweight_2017_18_19_20_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2017/18 - 19/20 (3-year period): value. Unit: "%" (Proportion). England 2017/18 - 19/20: 34.56753. |
| `year6_overweight_2019_20_21_22_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2019/20 - 21/22 (3-year period): value. Unit: "%" (Proportion). England 2019/20 - 21/22: 35.78606. |
| `year6_overweight_2020_21_22_23_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2020/21 - 22/23 (3-year period): value. Unit: "%" (Proportion). England 2020/21 - 22/23: 36.59193. |
| `year6_overweight_2021_22_23_24_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2021/22 - 23/24 (3-year period): value. Unit: "%" (Proportion). England 2021/22 - 23/24: 36.72118. |
| `year6_overweight_2022_23_24_25_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2022/23 - 24/25 (3-year period): value. Unit: "%" (Proportion). England 2022/23 - 24/25: 36.19411. |
| `year6_overweight_2023_24_25_26_93108` | `double precision` | Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period): value. Unit: "%" (Proportion). England 2023/24 - 25/26: 36.28645. |
| `year6_overweight_2023_24_25_26_lci95_93108` | `double precision` | Lower limit of the 95% confidence interval for Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period). Unit: "%" (Proportion). |
| `year6_overweight_2023_24_25_26_uci95_93108` | `double precision` | Upper limit of the 95% confidence interval for Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period). Unit: "%" (Proportion). |
| `year6_overweight_2023_24_25_26_count_93108` | `double precision` | Count for Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Count`. Its definition is in the indicator metadata file of the download. |
| `year6_overweight_2023_24_25_26_denom_93108` | `double precision` | Denominator for Fingertips indicator 93108 "Year 6 prevalence of overweight (including obesity), 3 years data combined", Persons, 10-11 yrs, 2023/24 - 25/26 (3-year period), Fingertips field `Denominator`. Fingertips: "The number of children in year 6 (aged 10 to 11 years) with a valid height and weight measured by the NCMP." |
| `geom` | `geometry(MultiPolygon,27700)` | Geometry from uk_baseline.adm_ons_msoa_boundary_2021, joined on msoa21cd; MultiPolygon in EPSG:27700. |
| `msoa21nm` | `text` | Official Office for National Statistics MSOA 2021 name, joined at load on msoa21cd from uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. |
| `msoa21hclnm` | `text` | House of Commons Library readable MSOA name. Source field `msoa21hclnm` from House of Commons Library MSOA Names v2.3 (13 February 2026), joined at load on msoa21cd. Open Parliament Licence. |
| `lad22cd` | `text` | Local Authority District 2022 code, best-fit assigned from the feature's Middle Layer Super Output Area (MSOA) 2021 code. The 2022 reference is the 2021 LAD geography that the MSOA 2021 names are scoped to. Joined at load from the ONS MSOA (2021) to LAD (2022) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad22nm` | `text` | Local Authority District 2022 name, best-fit assigned from the feature's MSOA 2021 code (the 2021 LAD geography matching the MSOA 2021 name scoping). Joined at load from the ONS MSOA (2021) to LAD (2022) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad25cd` | `text` | Local Authority District 2025 code (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad25nm` | `text` | Local Authority District 2025 name (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `ctyua25cd` | `text` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `census_2021_population` | `integer` | Census 2021 usual residents of this area: ONS Census 2021 TS001 "Number of usual residents in households and communal establishments", Census Day 21 March 2021, joined on msoa21cd from uk_new.ref_census21_ts001_usual_residents. Unit: "Person". |
