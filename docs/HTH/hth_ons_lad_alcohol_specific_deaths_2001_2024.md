# Office for National Statistics (ONS), Alcohol-specific Deaths, local authority districts (LAD), 2001 to 2024

<p class="layer-short">Alcohol-specific Deaths District 2001-2024</p>

`hth_ons_lad_alcohol_specific_deaths_2001_2024`<button class="md-clipboard md-icon" data-clipboard-text="hth_ons_lad_alcohol_specific_deaths_2001_2024" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/hth_ons_lad_alcohol_specific_deaths_2001_2024.png" alt="Styling preview of hth_ons_lad_alcohol_specific_deaths_2001_2024" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/hth_ons_lad_alcohol_specific_deaths_2001_2024.png" alt="Styling preview of hth_ons_lad_alcohol_specific_deaths_2001_2024" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for National Statistics (ONS). Alcohol-specific deaths in England and Wales by local authority, published 11 May 2026, downloaded 7 December 2026.
- File alcoholspecificdeathsbylocalauthority2024.xlsx (337,866 bytes), worksheet Table_2.

**DOCUMENTATION**
{: .sec-label }

- Dataset : https://www.ons.gov.uk/peoplepopulationandcommunity/birthsdeathsandmarriages/deaths/datasets/alcoholspecificdeathsinenglandandwalesbylocalauthority

**DEFINITIONS**
{: .sec-label }

- "Figures are based on the National Statistics definition of an alcohol-specific death." (ONS, Notes worksheet, note 1). The causes of death are listed in the workbook's Definition worksheet.
- "Figures are based on the date of registration, as opposed to the date the death occurred, in each calendar year." (ONS, note 3)

**SCOPE**
{: .sec-label }

- England and Wales. 318 local authority districts (296 in England, 22 in Wales; May 2025 boundary), one row each; geometry from uk_baseline.adm_ons_lad_boundary_may2025.
- Persons. Age-standardised rate per 100,000 population for 22 rolling three-year periods (the first is 2001 to 2003, the latest 2022 to 2024), and for the latest period the 95% confidence limits and the number of deaths.
- Not loaded (kept in the G: download): limits, number of deaths and reliability markers for earlier periods, single-year numbers of deaths (Table_1), registration delays (Table_3), and the county, region and country rows.

**CRS**
{: .sec-label }

- EPSG:27700 (British National Grid). ONS publishes no geometry in this file; the shapes come from uk_baseline.adm_ons_lad_boundary_may2025, joined on lad25cd.

**LICENCE**
{: .sec-label }

- Open Government Licence v3.0.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- ONS does not calculate a rate where there are fewer than 10 deaths; those cells are empty.
- ONS marks 779 of the 6,869 loaded rates as low reliability because they rest on 10 to 19 deaths. The marker is in the download, not in this table.
- The three-year periods overlap, so neighbouring periods share two years of deaths.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- hth_multi_lad25_alcohol_drug_harm_combined_2024 (part): alcohol_specific_deaths_<years>
- place_plus also keeps counts and England values for every period; this layer keeps the count for the latest period only.

**LOADED INTO uk_baseline**
{: .sec-label }

- Loaded by PNC, 7 December 2026.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `gid` | `bigint` | Row identifier made at load; not from ONS. |
| `area_name` | `text` | Source field `Local Authority District` or `County or Unitary Authority`: ONS area name. |
| `lad25cd` | `text` | Source field `Area Code`: Local Authority District 2025 code. |
| `alcohol_specific_deaths_2001_03` | `double precision` | Alcohol-specific deaths registered 2001 to 2003, persons, age-standardised rate. Unit: "Rate per 100,000". England: 9.2; England and Wales: 9.3. |
| `alcohol_specific_deaths_2002_04` | `double precision` | Alcohol-specific deaths registered 2002 to 2004, persons, age-standardised rate. Unit: "Rate per 100,000". England: 9.5; England and Wales: 9.6. |
| `alcohol_specific_deaths_2003_05` | `double precision` | Alcohol-specific deaths registered 2003 to 2005, persons, age-standardised rate. Unit: "Rate per 100,000". England: 9.8; England and Wales: 9.9. |
| `alcohol_specific_deaths_2004_06` | `double precision` | Alcohol-specific deaths registered 2004 to 2006, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.1; England and Wales: 10.2. |
| `alcohol_specific_deaths_2005_07` | `double precision` | Alcohol-specific deaths registered 2005 to 2007, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.4; England and Wales: 10.5. |
| `alcohol_specific_deaths_2006_08` | `double precision` | Alcohol-specific deaths registered 2006 to 2008, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.7; England and Wales: 10.9. |
| `alcohol_specific_deaths_2007_09` | `double precision` | Alcohol-specific deaths registered 2007 to 2009, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.7; England and Wales: 10.9. |
| `alcohol_specific_deaths_2008_10` | `double precision` | Alcohol-specific deaths registered 2008 to 2010, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.7; England and Wales: 10.9. |
| `alcohol_specific_deaths_2009_11` | `double precision` | Alcohol-specific deaths registered 2009 to 2011, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.6; England and Wales: 10.8. |
| `alcohol_specific_deaths_2010_12` | `double precision` | Alcohol-specific deaths registered 2010 to 2012, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.5; England and Wales: 10.7. |
| `alcohol_specific_deaths_2011_13` | `double precision` | Alcohol-specific deaths registered 2011 to 2013, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.4; England and Wales: 10.5. |
| `alcohol_specific_deaths_2012_14` | `double precision` | Alcohol-specific deaths registered 2012 to 2014, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.2; England and Wales: 10.4. |
| `alcohol_specific_deaths_2013_15` | `double precision` | Alcohol-specific deaths registered 2013 to 2015, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.3; England and Wales: 10.4. |
| `alcohol_specific_deaths_2014_16` | `double precision` | Alcohol-specific deaths registered 2014 to 2016, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.4; England and Wales: 10.5. |
| `alcohol_specific_deaths_2015_17` | `double precision` | Alcohol-specific deaths registered 2015 to 2017, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.6; England and Wales: 10.7. |
| `alcohol_specific_deaths_2016_18` | `double precision` | Alcohol-specific deaths registered 2016 to 2018, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.8; England and Wales: 10.9. |
| `alcohol_specific_deaths_2017_19` | `double precision` | Alcohol-specific deaths registered 2017 to 2019, persons, age-standardised rate. Unit: "Rate per 100,000". England: 10.9; England and Wales: 11. |
| `alcohol_specific_deaths_2018_20` | `double precision` | Alcohol-specific deaths registered 2018 to 2020, persons, age-standardised rate. Unit: "Rate per 100,000". England: 11.5; England and Wales: 11.6. |
| `alcohol_specific_deaths_2019_21` | `double precision` | Alcohol-specific deaths registered 2019 to 2021, persons, age-standardised rate. Unit: "Rate per 100,000". England: 12.6; England and Wales: 12.7. |
| `alcohol_specific_deaths_2020_22` | `double precision` | Alcohol-specific deaths registered 2020 to 2022, persons, age-standardised rate. Unit: "Rate per 100,000". England: 13.8; England and Wales: 13.9. |
| `alcohol_specific_deaths_2021_23` | `double precision` | Alcohol-specific deaths registered 2021 to 2023, persons, age-standardised rate. Unit: "Rate per 100,000". England: 14.4; England and Wales: 14.6. |
| `alcohol_specific_deaths_2022_24` | `double precision` | Alcohol-specific deaths registered 2022 to 2024, persons, age-standardised rate. Unit: "Rate per 100,000". England: 14.4; England and Wales: 14.5. |
| `alcohol_specific_deaths_2022_24_lci95` | `double precision` | Lower limit of the 95% confidence interval for the 2022 to 2024 rate. Unit: "Rate per 100,000". |
| `alcohol_specific_deaths_2022_24_uci95` | `double precision` | Upper limit of the 95% confidence interval for the 2022 to 2024 rate. Unit: "Rate per 100,000". |
| `alcohol_specific_deaths_2022_24_count` | `double precision` | Alcohol-specific deaths registered 2022 to 2024, persons. Unit: "Number of deaths". |
| `geom` | `geometry(MultiPolygon,27700)` | Geometry from uk_baseline.adm_ons_lad_boundary_may2025 (full resolution, extent of the realm), joined on lad25cd; MultiPolygon in EPSG:27700. |
| `ctyua25cd` | `text` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `census_2021_population` | `integer` | Census 2021 usual residents of this area: ONS Census 2021 TS001 "Number of usual residents in households and communal establishments", Census Day 21 March 2021, joined on lad25cd from uk_new.ref_census21_ts001_usual_residents. Unit: "Person". The four unitary authorities formed in April 2023 carry the sum of their former districts' figures; Barnsley and Sheffield carry their 2021 figures under their 2025 codes. |
