# Office for National Statistics (ONS) Census 2021 method used to travel to work (TS061), Lower layer Super Output Area (LSOA) 2021, England and Wales, March 2021

<p class="layer-short">Census 2021 Method of Travel to Work</p>

`dem_ons_lsoa_method_used_to_travel_to_work_2021`<button class="md-clipboard md-icon" data-clipboard-text="dem_ons_lsoa_method_used_to_travel_to_work_2021" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/dem_ons_lsoa_method_used_to_travel_to_work_2021.png" alt="Styling preview of dem_ons_lsoa_method_used_to_travel_to_work_2021" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/dem_ons_lsoa_method_used_to_travel_to_work_2021.png" alt="Styling preview of dem_ons_lsoa_method_used_to_travel_to_work_2021" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for National Statistics (ONS), Census 2021 topic summary TS061 "Method used to travel to work", from Nomis, downloaded 9 December 2026.
- Files: bulk file census2021-ts061.zip (3,727,115 bytes; member census2021-ts061-lsoa.csv; ONS dataset version 1, issued 8 December 2022) and the Nomis API dataset NM_2078_1 for LSOA 2021 (measures value and percent; 75,872,070 bytes). Every published category loaded as counts and percentages; nothing derived. The bulk file and the API give the same count in every LSOA.
- Columns carry short readable names; the source category is recorded in every column comment. The source column `date` (2021 on every row) is not carried.

**DOCUMENTATION**
{: .sec-label }

- ONS dataset (TS061) : https://www.ons.gov.uk/datasets/TS061/editions/2021/versions/1
- Nomis dataset (TS061) : https://www.nomisweb.co.uk/datasets/c2021ts061
- Nomis bulk download : https://www.nomisweb.co.uk/sources/census_2021_bulk
- Nomis API (NM_2078_1) : https://www.nomisweb.co.uk/api/v01/dataset/NM_2078_1.data.csv

**DEFINITIONS**
{: .sec-label }

- "A person's place of work and their method of travel to work. This is the 2001 method of producing travel to work variables." (Nomis metadata ts061-2021-1.txt)
- "'Work mainly from home' applies to someone who indicated their place of work as their home address and travelled to work by driving a car or van, for example visiting clients." (Nomis metadata ts061-2021-1.txt)

**SCOPE**
{: .sec-label }

- England and Wales. 35,672 rows, one per Lower layer Super Output Area (LSOA) 2021 (England 33,755; Wales 1,917): every LSOA in uk_baseline.adm_ons_lsoa_boundary_2021.
- Base population: usual residents aged 16 years and over in employment the week before the census. Census Day 21 March 2021.

**CRS**
{: .sec-label }

- EPSG:27700 (British National Grid). The source has no geometry; geometry is copied from uk_baseline.adm_ons_lsoa_boundary_2021 by matching the source code to lsoa21cd. No reprojection.

**LICENCE**
{: .sec-label }

- Open Government Licence v3.0.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- ONS applied statistical disclosure control: targeted record swapping and cell key perturbation, so small counts may differ slightly between tables and between levels (Nomis metadata). Counts are not rounded.
- Percentages are as Nomis publishes them, rounded to one decimal place, so across the categories they need not add to exactly 100.
- "As Census 2021 was during a unique period of rapid change, take care when using this data for planning purposes." (Nomis metadata ts061-2021-1.txt, quality statement) Census Day fell during a national lockdown, so working from home is higher than usual.
- Travel to work quality information for Census 2021: https://www.ons.gov.uk/employmentandlabourmarket/peopleinwork/employmentandemployeetypes/methodologies/traveltoworkqualityinformationforcensus2021
- The eleven categories sum exactly to total_in_employment_count on every row (checked at load).

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm` — House of Commons Library readable MSOA name, joined at load on lsoa21cd via the ONS 2021 output-area hierarchy (uk_baseline.adm_ons_msoa_boundary_2021). Open Parliament Licence.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- mov_ons_lsoa21_census_travel_to_work_method_2021 (equal): all 12 counts and percentages; same names, except all_residents_16_over_in_employment_week_before_census_count is total_in_employment_count here and our percentages end in _perc where place_plus's end in _percent (the percentages are the same figures).

**LOADED INTO uk_baseline**
{: .sec-label }

- Loaded by PNC, 10 December 2026.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `gid` | `bigint` |  |
| `lsoa21cd` | `text` | Source field `geography code`; ONS GSS code of the Lower layer Super Output Area (LSOA) 2021. Matched to the boundary at load. |
| `lsoa21nm` | `text` | Source field `geography`; LSOA 2021 name as published. |
| `total_in_employment_count` | `integer` | Nomis category `Total: All usual residents aged 16 years and over in employment the week before the census` (NM_2078_1, measure value; the same figure in the bulk file census2021-ts061-lsoa.csv): count of all usual residents aged 16 years and over in employment the week before the census, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `works_mainly_at_or_from_home_count` | `integer` | Nomis category `Work mainly at or from home` (NM_2078_1, measure value; the same figure in the bulk file census2021-ts061-lsoa.csv): count of usual residents aged 16 years and over in employment the week before the census in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `underground_metro_light_rail_tram_count` | `integer` | Nomis category `Underground, metro, light rail, tram` (NM_2078_1, measure value; the same figure in the bulk file census2021-ts061-lsoa.csv): count of usual residents aged 16 years and over in employment the week before the census in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `train_count` | `integer` | Nomis category `Train` (NM_2078_1, measure value; the same figure in the bulk file census2021-ts061-lsoa.csv): count of usual residents aged 16 years and over in employment the week before the census in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `bus_minibus_coach_count` | `integer` | Nomis category `Bus, minibus or coach` (NM_2078_1, measure value; the same figure in the bulk file census2021-ts061-lsoa.csv): count of usual residents aged 16 years and over in employment the week before the census in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `taxi_count` | `integer` | Nomis category `Taxi` (NM_2078_1, measure value; the same figure in the bulk file census2021-ts061-lsoa.csv): count of usual residents aged 16 years and over in employment the week before the census in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `motorcycle_scooter_moped_count` | `integer` | Nomis category `Motorcycle, scooter or moped` (NM_2078_1, measure value; the same figure in the bulk file census2021-ts061-lsoa.csv): count of usual residents aged 16 years and over in employment the week before the census in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `driving_car_or_van_count` | `integer` | Nomis category `Driving a car or van` (NM_2078_1, measure value; the same figure in the bulk file census2021-ts061-lsoa.csv): count of usual residents aged 16 years and over in employment the week before the census in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `passenger_in_car_or_van_count` | `integer` | Nomis category `Passenger in a car or van` (NM_2078_1, measure value; the same figure in the bulk file census2021-ts061-lsoa.csv): count of usual residents aged 16 years and over in employment the week before the census in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `bicycle_count` | `integer` | Nomis category `Bicycle` (NM_2078_1, measure value; the same figure in the bulk file census2021-ts061-lsoa.csv): count of usual residents aged 16 years and over in employment the week before the census in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `on_foot_count` | `integer` | Nomis category `On foot` (NM_2078_1, measure value; the same figure in the bulk file census2021-ts061-lsoa.csv): count of usual residents aged 16 years and over in employment the week before the census in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `other_method_of_travel_count` | `integer` | Nomis category `Other method of travel to work` (NM_2078_1, measure value; the same figure in the bulk file census2021-ts061-lsoa.csv): count of usual residents aged 16 years and over in employment the week before the census in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `works_mainly_at_or_from_home_perc` | `double precision` | Nomis category `Work mainly at or from home` (NM_2078_1, measure percent): usual residents aged 16 years and over in employment the week before the census in this category as a percentage of total_in_employment_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `underground_metro_light_rail_tram_perc` | `double precision` | Nomis category `Underground, metro, light rail, tram` (NM_2078_1, measure percent): usual residents aged 16 years and over in employment the week before the census in this category as a percentage of total_in_employment_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `train_perc` | `double precision` | Nomis category `Train` (NM_2078_1, measure percent): usual residents aged 16 years and over in employment the week before the census in this category as a percentage of total_in_employment_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `bus_minibus_coach_perc` | `double precision` | Nomis category `Bus, minibus or coach` (NM_2078_1, measure percent): usual residents aged 16 years and over in employment the week before the census in this category as a percentage of total_in_employment_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `taxi_perc` | `double precision` | Nomis category `Taxi` (NM_2078_1, measure percent): usual residents aged 16 years and over in employment the week before the census in this category as a percentage of total_in_employment_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `motorcycle_scooter_moped_perc` | `double precision` | Nomis category `Motorcycle, scooter or moped` (NM_2078_1, measure percent): usual residents aged 16 years and over in employment the week before the census in this category as a percentage of total_in_employment_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `driving_car_or_van_perc` | `double precision` | Nomis category `Driving a car or van` (NM_2078_1, measure percent): usual residents aged 16 years and over in employment the week before the census in this category as a percentage of total_in_employment_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `passenger_in_car_or_van_perc` | `double precision` | Nomis category `Passenger in a car or van` (NM_2078_1, measure percent): usual residents aged 16 years and over in employment the week before the census in this category as a percentage of total_in_employment_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `bicycle_perc` | `double precision` | Nomis category `Bicycle` (NM_2078_1, measure percent): usual residents aged 16 years and over in employment the week before the census in this category as a percentage of total_in_employment_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `on_foot_perc` | `double precision` | Nomis category `On foot` (NM_2078_1, measure percent): usual residents aged 16 years and over in employment the week before the census in this category as a percentage of total_in_employment_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `other_method_of_travel_perc` | `double precision` | Nomis category `Other method of travel to work` (NM_2078_1, measure percent): usual residents aged 16 years and over in employment the week before the census in this category as a percentage of total_in_employment_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `geom` | `geometry(MultiPolygon,27700)` | MultiPolygon in EPSG:27700, copied at load from uk_baseline.adm_ons_lsoa_boundary_2021 by matching lsoa21cd. |
| `msoa21cd` | `text` | Middle Layer Super Output Area (MSOA) 2021 code of the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. |
| `msoa21nm` | `text` | Official Office for National Statistics MSOA 2021 name of the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. |
| `msoa21hclnm` | `text` | House of Commons Library readable MSOA name of the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021, which carries the House of Commons Library name. Open Parliament Licence. |
| `lad22cd` | `text` | Local Authority District 2022 code (2021 LAD geography, anchored to the MSOA 2021 name scoping), best-fit assigned from the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. |
| `lad22nm` | `text` | Local Authority District 2022 name (2021 LAD geography), best-fit assigned from the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. |
| `lad25cd` | `text` | Local Authority District 2025 code (current administering authority), best-fit assigned from the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. |
| `lad25nm` | `text` | Local Authority District 2025 name (current administering authority), best-fit assigned from the row's Lower Layer Super Output Area (LSOA); LSOAs nest wholly within MSOAs. Joined at load on lsoa21cd via uk_baseline.adm_ons_lsoa_boundary_2021, then uk_baseline.adm_ons_msoa_boundary_2021. Open Government Licence v3.0. |
| `ctyua25cd` | `text` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `census_2021_population` | `integer` | Census 2021 usual residents of this area: ONS Census 2021 TS001 "Number of usual residents in households and communal establishments", Census Day 21 March 2021, joined on lsoa21cd from uk_new.ref_census21_ts001_usual_residents. Unit: "Person". |
