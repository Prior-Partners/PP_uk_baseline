# ONS Census 2021 car or van availability at Lower-layer Super Output Area (LSOA) 2021

<p class="layer-short">Census 2021 Car Availability</p>

`dem_ons_lsoa_car_availability_2021`<button class="md-clipboard md-icon" data-clipboard-text="dem_ons_lsoa_car_availability_2021" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/dem_ons_lsoa_car_availability_2021.png" alt="Styling preview of dem_ons_lsoa_car_availability_2021" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/dem_ons_lsoa_car_availability_2021.png" alt="Styling preview of dem_ons_lsoa_car_availability_2021" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for National Statistics (ONS), Census 2021, England and Wales.
- From 10 December 2026 the authoritative source of this layer: ONS Census 2021 TS045 Car or van availability, 5 categories (version 2; Nomis metadata ts045-2021-2.txt, issued 6 January 2023), from Nomis, downloaded 9 December 2026: bulk file census2021-ts045.zip (2,657,395 bytes; member census2021-ts045-lsoa.csv, counts) and the Nomis API dataset NM_2063_1 for LSOA 2021 (measures value and percent). Loaded: the count of all households and the counts and percentages of households with no, 1, 2, and 3 or more cars or vans (all_households_count, then columns ending _count and _perc named after the TS045 categories, for example one_car_or_van_in_household_count). Counts and percentages as published; nothing recomputed or rounded. The bulk file and the API give the same count in every LSOA.
- The six older columns ("No cars or vans in household", "1 or more cars or vans in household", "Does not apply", "No cars or vans in household _perc", "1 or more cars or vans in household _perc", "Does not apply _perc") came from an earlier load whose source is not recorded; they are TEMPORARY (see DATA QUALITY CAVEATS).

**DOCUMENTATION**
{: .sec-label }

- ONS dataset (TS045) : https://www.ons.gov.uk/datasets/TS045/editions/2021/versions/1
- Nomis dataset (TS045) : https://www.nomisweb.co.uk/datasets/c2021ts045
- Nomis bulk file : https://www.nomisweb.co.uk/output/census/2021/census2021-ts045.zip
- Nomis API (NM_2063_1) : https://www.nomisweb.co.uk/api/v01/dataset/NM_2063_1.data.csv
- ONS Census 2021 landing page : https://www.ons.gov.uk/census/2021

**DEFINITIONS**
{: .sec-label }

"The number of cars or vans that are owned, or available for use, by one or more members of a household." (ONS Census 2021 Car or van availability variable)

Includes:

- company cars and vans that are available for private use
- pick-ups, campers and motor homes

Excludes:

- motorbikes or scooters
- minibuses

TS045 (added 10 December 2026):

- "The number of cars or vans owned or available for use by household members." "The number of cars or vans in an area relates only to households. Cars or vans used by communal establishment residents are not counted." "Households with 10 to 20 cars or vans are counted as having only 10." (Nomis metadata ts045-2021-2.txt)

**SCOPE**
{: .sec-label }

- England and Wales.
- Base population: households.
- Car or van bands, TS045 (authoritative, added 10 December 2026): all households; no cars, 1, 2, and 3 or more. Older columns (temporary, origin unconfirmed): no cars, 1 or more, does not apply.

**CRS**
{: .sec-label }

- EPSG:27700 (OSGB 1936 / British National Grid).

**LICENCE**
{: .sec-label }

- Open Government Licence v3.0.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- "Does not apply" means the response refers to households whose head was visiting or who otherwise fell outside the response frame.
- TEMPORARY COLUMNS, ORIGIN UNCONFIRMED: the six older columns ("No cars or vans in household", "1 or more cars or vans in household", "Does not apply", "No cars or vans in household _perc", "1 or more cars or vans in household _perc", "Does not apply _perc") are kept, values unchanged, so existing QGIS projects keep working, and will be removed in a later release once colleagues have moved to the TS045 columns. None of the three ONS tables tested (TS045 at LSOA; TS045 at Output Area, added up to LSOA; ONS's 3-category car or van availability table, for 500 sampled LSOAs) reproduces them, except that ONS's 3-category table also gives 0 for "Does not apply": their no-cars count equals TS045's in 14,205 of 35,672 LSOAs (largest gap 8 households), and their percentages are worked out from their own counts, not published. Use the TS045 columns for any new work, and never mix the two sets in one calculation.
- TS045 percentages are as Nomis publishes them, rounded to one decimal place, so across the bands they need not add to exactly 100.
- 1 geometry replaced on 11 December 2026: Bristol 008E (E01014496). Its outline ran out into the Severn estuary (128.79 sqkm, against 7.39 sqkm for the same LSOA in uk_baseline.adm_ons_lsoa_boundary_2021); it is now the outline from that boundary layer. No other row changed.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm` — House of Commons Library readable MSOA name, joined at load on msoa21cd from House of Commons Library MSOA Names v2.3 (13 February 2026). Open Parliament Licence.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- mov_ons_lsoa21_census_car_availability_2021 (equal): all_households_count and the counts and percentages of no, 1, 2, and 3 or more cars or vans (the TS045 columns); same names, except our percentages end in _perc where place_plus's end in _percent. Our percentages are ONS's own, rounded to one decimal place; place_plus works its percentages out from the counts (they agree to one decimal place).

**LOADED INTO uk_baseline**
{: .sec-label }

- Data: Census Day 21 March 2021.
- TS045 columns added by PNC, 10 December 2026; older columns marked temporary.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `id` | `bigint` | Source identifier preserved at load; row identifier. |
| `lsoa21cd` | `text` | Source field "LSOA21CD"; ONS GSS 9-character LSOA 2021 code. |
| `lsoa21nm` | `text` | Source field "LSOA21NM"; human-readable LSOA 2021 name. |
| `msoa21cd` | `text` | Joined at load from ONS LSOA->MSOA lookup; 2021 MSOA GSS code. |
| `msoa21nm` | `text` | Joined at load from ONS LSOA->MSOA lookup; 2021 MSOA name. |
| `lad22cd` | `text` | Local Authority District 2022 code, best-fit assigned from the feature's Middle Layer Super Output Area (MSOA) 2021 code. The 2022 reference is the 2021 LAD geography that the MSOA 2021 names are scoped to. Joined at load from the ONS MSOA (2021) to LAD (2022) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad22nm` | `text` | Local Authority District 2022 name, best-fit assigned from the feature's MSOA 2021 code (the 2021 LAD geography matching the MSOA 2021 name scoping). Joined at load from the ONS MSOA (2021) to LAD (2022) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `wd21cd` | `text` | Joined at load from ONS LSOA->Ward lookup; 2021 Ward GSS code. |
| `wd21nm` | `text` | Joined at load from ONS LSOA->Ward lookup; 2021 Ward name. |
| `1 or more cars or vans in household` | `bigint` | Source field; count of households with 1 or more cars or vans in household. TEMPORARY, ORIGIN UNCONFIRMED: none of the three ONS tables tested (TS045 at LSOA; TS045 at Output Area, added up to LSOA; ONS's 3-category car or van availability table, for 500 sampled LSOAs) reproduces this column's figures (see DATA QUALITY CAVEATS). Kept unchanged so existing QGIS projects keep working; to be removed in a later release once colleagues have moved to the TS045 columns (TS045 publishes 1, 2, and 3 or more cars or vans as separate columns; it has no '1 or more' figure, and adding the three bands would be a figure worked out by Prior + Partners). Marked 10 December 2026. |
| `Does not apply` | `bigint` | Source field; count of households where the question does not apply. TEMPORARY, ORIGIN UNCONFIRMED: ONS's own 3-category car or van availability table also gives 0 households in this category, in all 500 LSOAs sampled; the other two ONS tables tested (TS045 at LSOA; TS045 at Output Area, added up to LSOA) do not have it (see DATA QUALITY CAVEATS). Kept unchanged so existing QGIS projects keep working; to be removed in a later release once colleagues have moved to the TS045 columns (TS045 has no such category; this column is 0 in every LSOA). Marked 10 December 2026. |
| `No cars or vans in household` | `bigint` | Source field; count of households with no cars or vans in household. TEMPORARY, ORIGIN UNCONFIRMED: none of the three ONS tables tested (TS045 at LSOA; TS045 at Output Area, added up to LSOA; ONS's 3-category car or van availability table, for 500 sampled LSOAs) reproduces this column's figures (see DATA QUALITY CAVEATS). Kept unchanged so existing QGIS projects keep working; to be removed in a later release once colleagues have moved to the TS045 columns (use no_cars_or_vans_in_household_count (TS045) instead). Marked 10 December 2026. |
| `all_households_count` | `bigint` | ONS Census 2021 TS045 Car or van availability, category `Total: All households`, measure `Value` (Nomis dataset NM_2063_1; the same figure as column `Number of cars or vans: Total: All households` of the Nomis bulk file census2021-ts045-lsoa.csv), Census Day 21 March 2021. Unit: "Household" (TS045 metadata). |
| `no_cars_or_vans_in_household_count` | `bigint` | ONS Census 2021 TS045 Car or van availability, category `No cars or vans in household`, measure `Value` (Nomis dataset NM_2063_1; the same figure as column `Number of cars or vans: No cars or vans in household` of the Nomis bulk file census2021-ts045-lsoa.csv), Census Day 21 March 2021. Unit: "Household" (TS045 metadata). |
| `one_car_or_van_in_household_count` | `bigint` | ONS Census 2021 TS045 Car or van availability, category `1 car or van in household`, measure `Value` (Nomis dataset NM_2063_1; the same figure as column `Number of cars or vans: 1 car or van in household` of the Nomis bulk file census2021-ts045-lsoa.csv), Census Day 21 March 2021. Unit: "Household" (TS045 metadata). |
| `two_cars_or_vans_in_household_count` | `bigint` | ONS Census 2021 TS045 Car or van availability, category `2 cars or vans in household`, measure `Value` (Nomis dataset NM_2063_1; the same figure as column `Number of cars or vans: 2 cars or vans in household` of the Nomis bulk file census2021-ts045-lsoa.csv), Census Day 21 March 2021. Unit: "Household" (TS045 metadata). |
| `three_or_more_cars_or_vans_in_household_count` | `bigint` | ONS Census 2021 TS045 Car or van availability, category `3 or more cars or vans in household`, measure `Value` (Nomis dataset NM_2063_1; the same figure as column `Number of cars or vans: 3 or more cars or vans in household` of the Nomis bulk file census2021-ts045-lsoa.csv), Census Day 21 March 2021. Unit: "Household" (TS045 metadata). |
| `1 or more cars or vans in household _perc` | `double precision` | Source field; percentage of households with 1 or more cars or vans in household. Unit: "percent (0 to 100)". Note: column name has a trailing space before _perc. TEMPORARY, ORIGIN UNCONFIRMED: none of the three ONS tables tested (TS045 at LSOA; TS045 at Output Area, added up to LSOA; ONS's 3-category car or van availability table, for 500 sampled LSOAs) reproduces this column's figures (see DATA QUALITY CAVEATS). Kept unchanged so existing QGIS projects keep working; to be removed in a later release once colleagues have moved to the TS045 columns (TS045 publishes 1, 2, and 3 or more cars or vans as separate columns; it has no '1 or more' figure, and adding the three bands would be a figure worked out by Prior + Partners). Marked 10 December 2026. |
| `Does not apply _perc` | `double precision` | Source field; percentage of households where the question does not apply. Unit: "percent (0 to 100)". TEMPORARY, ORIGIN UNCONFIRMED: ONS's own 3-category car or van availability table also gives 0 households in this category, in all 500 LSOAs sampled; the other two ONS tables tested (TS045 at LSOA; TS045 at Output Area, added up to LSOA) do not have it (see DATA QUALITY CAVEATS). Kept unchanged so existing QGIS projects keep working; to be removed in a later release once colleagues have moved to the TS045 columns (TS045 has no such category; this column is 0 in every LSOA). Marked 10 December 2026. |
| `No cars or vans in household _perc` | `double precision` | Source field; percentage of households with no cars or vans in household. Unit: "percent (0 to 100)". TEMPORARY, ORIGIN UNCONFIRMED: none of the three ONS tables tested (TS045 at LSOA; TS045 at Output Area, added up to LSOA; ONS's 3-category car or van availability table, for 500 sampled LSOAs) reproduces this column's figures (see DATA QUALITY CAVEATS). Kept unchanged so existing QGIS projects keep working; to be removed in a later release once colleagues have moved to the TS045 columns (use no_cars_or_vans_in_household_perc (TS045) instead). Marked 10 December 2026. |
| `no_cars_or_vans_in_household_perc` | `double precision` | ONS Census 2021 TS045, category `No cars or vans in household`, measure `Percent` (Nomis dataset NM_2063_1): households in this category as a percentage of all households in the LSOA, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `one_car_or_van_in_household_perc` | `double precision` | ONS Census 2021 TS045, category `1 car or van in household`, measure `Percent` (Nomis dataset NM_2063_1): households in this category as a percentage of all households in the LSOA, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `two_cars_or_vans_in_household_perc` | `double precision` | ONS Census 2021 TS045, category `2 cars or vans in household`, measure `Percent` (Nomis dataset NM_2063_1): households in this category as a percentage of all households in the LSOA, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `three_or_more_cars_or_vans_in_household_perc` | `double precision` | ONS Census 2021 TS045, category `3 or more cars or vans in household`, measure `Percent` (Nomis dataset NM_2063_1): households in this category as a percentage of all households in the LSOA, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `geom` | `geometry(MultiPolygon,27700)` | MultiPolygon in EPSG:27700. Boundary geometry joined at load. |
| `wd22cd` | `character varying` | Joined at load from ONS LSOA->Ward lookup; 2022 Ward GSS code. |
| `wd22nm` | `character varying` | Joined at load from ONS LSOA->Ward lookup; 2022 Ward name. |
| `fid` | `bigint` |  |
| `msoa21hclnm` | `text` | House of Commons Library readable MSOA name. Source field `msoa21hclnm` from House of Commons Library MSOA Names v2.3 (13 February 2026), joined at load on msoa21cd. Open Parliament Licence. |
| `lad25cd` | `text` | Local Authority District 2025 code (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad25nm` | `text` | Local Authority District 2025 name (current administering authority), best-fit assigned from the feature's MSOA 2021 code. Joined at load from the ONS MSOA (2021) to Ward (2025) to LAD (2025) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `ctyua25cd` | `text` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `census_2021_population` | `integer` | Census 2021 usual residents of this area: ONS Census 2021 TS001 "Number of usual residents in households and communal establishments", Census Day 21 March 2021, joined on lsoa21cd from uk_new.ref_census21_ts001_usual_residents. Unit: "Person". |
