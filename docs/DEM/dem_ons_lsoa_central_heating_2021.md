# Office for National Statistics (ONS) Census 2021 type of central heating (TS046), Lower layer Super Output Area (LSOA) 2021, England and Wales, March 2021

<p class="layer-short">Census 2021 Central Heating</p>

`dem_ons_lsoa_central_heating_2021`<button class="md-clipboard md-icon" data-clipboard-text="dem_ons_lsoa_central_heating_2021" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/dem_ons_lsoa_central_heating_2021.png" alt="Styling preview of dem_ons_lsoa_central_heating_2021" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/dem_ons_lsoa_central_heating_2021.png" alt="Styling preview of dem_ons_lsoa_central_heating_2021" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for National Statistics (ONS), Census 2021 topic summary TS046 "Central heating", from Nomis, downloaded 9 December 2026.
- Files: bulk file census2021-ts046.zip (3,313,301 bytes; member census2021-ts046-lsoa.csv; ONS dataset version 2, issued 6 January 2023) and the Nomis API dataset NM_2064_1 for LSOA 2021 (measures value and percent; 83,285,447 bytes). Every published category loaded as counts and percentages; nothing derived. The bulk file and the API give the same count in every LSOA.
- Columns carry short readable names; the source category is recorded in every column comment. The source column `date` (2021 on every row) is not carried.

**DOCUMENTATION**
{: .sec-label }

- ONS dataset (TS046) : https://www.ons.gov.uk/datasets/TS046/editions/2021/versions/2
- Nomis dataset (TS046) : https://www.nomisweb.co.uk/datasets/c2021ts046
- Nomis bulk download : https://www.nomisweb.co.uk/sources/census_2021_bulk
- Nomis API (NM_2064_1) : https://www.nomisweb.co.uk/api/v01/dataset/NM_2064_1.data.csv

**DEFINITIONS**
{: .sec-label }

- "Central heating is a heating system used to heat multiple rooms in a building by circulating air or heated water through pipes to radiators or vents. Single or multiple fuel sources can fuel these systems." (Nomis metadata ts046-2021-2.txt)
- "Central heating systems that are unused or not working are still considered. No information is available for household spaces with no usual residents." (Nomis metadata ts046-2021-2.txt)

**SCOPE**
{: .sec-label }

- England and Wales. 35,672 rows, one per Lower layer Super Output Area (LSOA) 2021 (England 33,755; Wales 1,917): every LSOA in uk_baseline.adm_ons_lsoa_boundary_2021.
- Base population: households. Census Day 21 March 2021.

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
- The twelve categories sum exactly to total_households_count on every row (checked at load).
- Housing quality information for Census 2021: https://www.ons.gov.uk/peoplepopulationandcommunity/housing/methodologies/housingqualityinformationforcensus2021 (the quality statement Nomis links for this variable).

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm` — House of Commons Library readable MSOA name, joined at load on lsoa21cd via the ONS 2021 output-area hierarchy (uk_baseline.adm_ons_msoa_boundary_2021). Open Parliament Licence.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- infr_ons_lsoa21_census_central_heating_2021 (equal): all 13 counts and percentages; same names, except our percentages end in _perc where place_plus's end in _percent. Our percentages are Nomis's own, rounded to one decimal place; place_plus works its percentages out from the counts (they agree to one decimal place).

**LOADED INTO uk_baseline**
{: .sec-label }

- Loaded by PNC, 10 December 2026.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `gid` | `bigint` |  |
| `lsoa21cd` | `text` | Source field `geography code`; ONS GSS code of the Lower layer Super Output Area (LSOA) 2021. Matched to the boundary at load. |
| `lsoa21nm` | `text` | Source field `geography`; LSOA 2021 name as published. |
| `total_households_count` | `integer` | Nomis category `Total: All households` (NM_2064_1, measure value; the same figure in the bulk file census2021-ts046-lsoa.csv): count of all households, Census Day 21 March 2021. Unit: "Household" (Nomis metadata). |
| `no_central_heating_count` | `integer` | Nomis category `No central heating` (NM_2064_1, measure value; the same figure in the bulk file census2021-ts046-lsoa.csv): count of households in this category, Census Day 21 March 2021. Unit: "Household" (Nomis metadata). |
| `mains_gas_only_count` | `integer` | Nomis category `Mains gas only` (NM_2064_1, measure value; the same figure in the bulk file census2021-ts046-lsoa.csv): count of households in this category, Census Day 21 March 2021. Unit: "Household" (Nomis metadata). |
| `tank_or_bottled_gas_only_count` | `integer` | Nomis category `Tank or bottled gas only` (NM_2064_1, measure value; the same figure in the bulk file census2021-ts046-lsoa.csv): count of households in this category, Census Day 21 March 2021. Unit: "Household" (Nomis metadata). |
| `electric_only_count` | `integer` | Nomis category `Electric only` (NM_2064_1, measure value; the same figure in the bulk file census2021-ts046-lsoa.csv): count of households in this category, Census Day 21 March 2021. Unit: "Household" (Nomis metadata). |
| `oil_only_count` | `integer` | Nomis category `Oil only` (NM_2064_1, measure value; the same figure in the bulk file census2021-ts046-lsoa.csv): count of households in this category, Census Day 21 March 2021. Unit: "Household" (Nomis metadata). |
| `wood_only_count` | `integer` | Nomis category `Wood only` (NM_2064_1, measure value; the same figure in the bulk file census2021-ts046-lsoa.csv): count of households in this category, Census Day 21 March 2021. Unit: "Household" (Nomis metadata). |
| `solid_fuel_only_count` | `integer` | Nomis category `Solid fuel only` (NM_2064_1, measure value; the same figure in the bulk file census2021-ts046-lsoa.csv): count of households in this category, Census Day 21 March 2021. Unit: "Household" (Nomis metadata). |
| `renewable_energy_only_count` | `integer` | Nomis category `Renewable energy only` (NM_2064_1, measure value; the same figure in the bulk file census2021-ts046-lsoa.csv): count of households in this category, Census Day 21 March 2021. Unit: "Household" (Nomis metadata). |
| `district_or_communal_heat_networks_only_count` | `integer` | Nomis category `District or communal heat networks only` (NM_2064_1, measure value; the same figure in the bulk file census2021-ts046-lsoa.csv): count of households in this category, Census Day 21 March 2021. Unit: "Household" (Nomis metadata). |
| `other_central_heating_only_count` | `integer` | Nomis category `Other central heating only` (NM_2064_1, measure value; the same figure in the bulk file census2021-ts046-lsoa.csv): count of households in this category, Census Day 21 March 2021. Unit: "Household" (Nomis metadata). |
| `two_or_more_types_excl_renewable_energy_count` | `integer` | Nomis category `Two or more types of central heating (not including renewable energy)` (NM_2064_1, measure value; the same figure in the bulk file census2021-ts046-lsoa.csv): count of households in this category, Census Day 21 March 2021. Unit: "Household" (Nomis metadata). |
| `two_or_more_types_incl_renewable_energy_count` | `integer` | Nomis category `Two or more types of central heating (including renewable energy)` (NM_2064_1, measure value; the same figure in the bulk file census2021-ts046-lsoa.csv): count of households in this category, Census Day 21 March 2021. Unit: "Household" (Nomis metadata). |
| `no_central_heating_perc` | `double precision` | Nomis category `No central heating` (NM_2064_1, measure percent): households in this category as a percentage of total_households_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `mains_gas_only_perc` | `double precision` | Nomis category `Mains gas only` (NM_2064_1, measure percent): households in this category as a percentage of total_households_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `tank_or_bottled_gas_only_perc` | `double precision` | Nomis category `Tank or bottled gas only` (NM_2064_1, measure percent): households in this category as a percentage of total_households_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `electric_only_perc` | `double precision` | Nomis category `Electric only` (NM_2064_1, measure percent): households in this category as a percentage of total_households_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `oil_only_perc` | `double precision` | Nomis category `Oil only` (NM_2064_1, measure percent): households in this category as a percentage of total_households_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `wood_only_perc` | `double precision` | Nomis category `Wood only` (NM_2064_1, measure percent): households in this category as a percentage of total_households_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `solid_fuel_only_perc` | `double precision` | Nomis category `Solid fuel only` (NM_2064_1, measure percent): households in this category as a percentage of total_households_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `renewable_energy_only_perc` | `double precision` | Nomis category `Renewable energy only` (NM_2064_1, measure percent): households in this category as a percentage of total_households_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `district_or_communal_heat_networks_only_perc` | `double precision` | Nomis category `District or communal heat networks only` (NM_2064_1, measure percent): households in this category as a percentage of total_households_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `other_central_heating_only_perc` | `double precision` | Nomis category `Other central heating only` (NM_2064_1, measure percent): households in this category as a percentage of total_households_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `two_or_more_types_excl_renewable_energy_perc` | `double precision` | Nomis category `Two or more types of central heating (not including renewable energy)` (NM_2064_1, measure percent): households in this category as a percentage of total_households_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `two_or_more_types_incl_renewable_energy_perc` | `double precision` | Nomis category `Two or more types of central heating (including renewable energy)` (NM_2064_1, measure percent): households in this category as a percentage of total_households_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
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
