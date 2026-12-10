# Office for National Statistics (ONS) Census 2021 provision of unpaid care (TS039), Lower layer Super Output Area (LSOA) 2021, England and Wales, March 2021

<p class="layer-short">Census 2021 Provision of Unpaid Care</p>

`dem_ons_lsoa_provision_of_unpaid_care_2021`<button class="md-clipboard md-icon" data-clipboard-text="dem_ons_lsoa_provision_of_unpaid_care_2021" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/dem_ons_lsoa_provision_of_unpaid_care_2021.png" alt="Styling preview of dem_ons_lsoa_provision_of_unpaid_care_2021" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/dem_ons_lsoa_provision_of_unpaid_care_2021.png" alt="Styling preview of dem_ons_lsoa_provision_of_unpaid_care_2021" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for National Statistics (ONS), Census 2021 topic summary TS039 "Provision of unpaid care", from Nomis, downloaded 9 December 2026.
- Files: bulk file census2021-ts039.zip (3,153,278 bytes; member census2021-ts039-lsoa.csv; ONS dataset version 1, issued 19 January 2023) and the Nomis API dataset NM_2057_1 for LSOA 2021 (measures value and percent; 67,152,262 bytes). Every published category loaded as counts and percentages; nothing derived. The bulk file and the API give the same count in every LSOA.
- Columns carry short readable names; the source category is recorded in every column comment. The source column `date` (2021 on every row) is not carried.
- does_not_apply_count from ONS's own TS039: custom-dataset download from the ONS API (filter output of 9 December 2026), file TS039-2021-1-filtered-lsoa-is_carer.csv (17,218,809 bytes) in the same G: folder; its six care bands equal Nomis's counts in every LSOA.

**DOCUMENTATION**
{: .sec-label }

- ONS dataset (TS039) : https://www.ons.gov.uk/datasets/TS039/editions/2021/versions/1
- Nomis dataset (TS039) : https://www.nomisweb.co.uk/datasets/c2021ts039
- Nomis bulk download : https://www.nomisweb.co.uk/sources/census_2021_bulk
- Nomis API (NM_2057_1) : https://www.nomisweb.co.uk/api/v01/dataset/NM_2057_1.data.csv
- ONS create a custom dataset : https://www.ons.gov.uk/datasets/create

**DEFINITIONS**
{: .sec-label }

- "An unpaid carer may look after, give help or support to anyone who has long-term physical or mental ill-health conditions, illness or problems related to old age." "This does not include any activities as part of paid employment." "This help can be within or outside of the carer's household." (Nomis metadata ts039-2021-1.txt)

**SCOPE**
{: .sec-label }

- England and Wales. 35,672 rows, one per Lower layer Super Output Area (LSOA) 2021 (England 33,755; Wales 1,917): every LSOA in uk_baseline.adm_ons_lsoa_boundary_2021.
- Base population: usual residents aged 5 years and over. Census Day 21 March 2021.
- does_not_apply_count: usual residents aged under five (ONS's own TS039 category "Does not apply").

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
- "We did not ask people aged under five years whether they provided unpaid care, so this variable counts usual residents aged five years and over." (ONS, quality statement of the Unpaid care variable, census dictionary)
- provides_19_hours_or_less and provides_20_to_49_hours are ONS's own sub-totals (9 hours or less plus 10 to 19 hours; 20 to 34 plus 35 to 49 hours), published by Nomis; they equal the sum of their two bands on every row (checked at load). The six bands without the sub-totals sum exactly to total_aged_5_and_over_count on every row (checked at load).

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm` — House of Commons Library readable MSOA name, joined at load on lsoa21cd via the ONS 2021 output-area hierarchy (uk_baseline.adm_ons_msoa_boundary_2021). Open Parliament Licence.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- hth_ons_lsoa21_census_unpaid_care_2021 (equal): the six care counts and does_not_apply; our names are shorter and end in _count (for example provides_9_hours_or_less_unpaid_care_a_week is provides_9_hours_or_less_count here). place_plus's denominator (all usual residents) equals total_aged_5_and_over_count plus does_not_apply_count here, on every row.

**LOADED INTO uk_baseline**
{: .sec-label }

- Loaded by PNC, 10 December 2026.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `gid` | `bigint` |  |
| `lsoa21cd` | `text` | Source field `geography code`; ONS GSS code of the Lower layer Super Output Area (LSOA) 2021. Matched to the boundary at load. |
| `lsoa21nm` | `text` | Source field `geography`; LSOA 2021 name as published. |
| `total_aged_5_and_over_count` | `integer` | Nomis category `Total: All usual residents aged 5 and over` (NM_2057_1, measure value; the same figure in the bulk file census2021-ts039-lsoa.csv): count of all usual residents aged 5 and over, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `provides_no_unpaid_care_count` | `integer` | Nomis category `Provides no unpaid care` (NM_2057_1, measure value; the same figure in the bulk file census2021-ts039-lsoa.csv): count of usual residents aged 5 years and over in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `provides_19_hours_or_less_count` | `integer` | Nomis category `Provides 19 hours or less unpaid care a week` (NM_2057_1, measure value; the same figure in the bulk file census2021-ts039-lsoa.csv): count of usual residents aged 5 years and over in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `provides_9_hours_or_less_count` | `integer` | Nomis category `Provides 9 hours or less unpaid care a week` (NM_2057_1, measure value; the same figure in the bulk file census2021-ts039-lsoa.csv): count of usual residents aged 5 years and over in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `provides_10_to_19_hours_count` | `integer` | Nomis category `Provides 10 to 19 hours unpaid care a week` (NM_2057_1, measure value; the same figure in the bulk file census2021-ts039-lsoa.csv): count of usual residents aged 5 years and over in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `provides_20_to_49_hours_count` | `integer` | Nomis category `Provides 20 to 49 hours unpaid care a week` (NM_2057_1, measure value; the same figure in the bulk file census2021-ts039-lsoa.csv): count of usual residents aged 5 years and over in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `provides_20_to_34_hours_count` | `integer` | Nomis category `Provides 20 to 34 hours unpaid care a week` (NM_2057_1, measure value; the same figure in the bulk file census2021-ts039-lsoa.csv): count of usual residents aged 5 years and over in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `provides_35_to_49_hours_count` | `integer` | Nomis category `Provides 35 to 49 hours unpaid care a week` (NM_2057_1, measure value; the same figure in the bulk file census2021-ts039-lsoa.csv): count of usual residents aged 5 years and over in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `provides_50_hours_or_more_count` | `integer` | Nomis category `Provides 50 or more hours unpaid care a week` (NM_2057_1, measure value; the same figure in the bulk file census2021-ts039-lsoa.csv): count of usual residents aged 5 years and over in this category, Census Day 21 March 2021. Unit: "Person" (Nomis metadata). |
| `does_not_apply_count` | `integer` | People aged under five: ONS's own Census 2021 TS039 (Unpaid care, 7 categories), category `Does not apply`, from the ONS custom-dataset download TS039-2021-1-filtered-lsoa-is_carer.csv; absent from the Nomis copy, which covers usual residents aged 5 and over only. ONS did not ask people aged under five about unpaid care (quality statement in DATA QUALITY CAVEATS). Census Day 21 March 2021. Unit: "Person". |
| `provides_no_unpaid_care_perc` | `double precision` | Nomis category `Provides no unpaid care` (NM_2057_1, measure percent): usual residents aged 5 years and over in this category as a percentage of total_aged_5_and_over_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `provides_19_hours_or_less_perc` | `double precision` | Nomis category `Provides 19 hours or less unpaid care a week` (NM_2057_1, measure percent): usual residents aged 5 years and over in this category as a percentage of total_aged_5_and_over_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `provides_9_hours_or_less_perc` | `double precision` | Nomis category `Provides 9 hours or less unpaid care a week` (NM_2057_1, measure percent): usual residents aged 5 years and over in this category as a percentage of total_aged_5_and_over_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `provides_10_to_19_hours_perc` | `double precision` | Nomis category `Provides 10 to 19 hours unpaid care a week` (NM_2057_1, measure percent): usual residents aged 5 years and over in this category as a percentage of total_aged_5_and_over_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `provides_20_to_49_hours_perc` | `double precision` | Nomis category `Provides 20 to 49 hours unpaid care a week` (NM_2057_1, measure percent): usual residents aged 5 years and over in this category as a percentage of total_aged_5_and_over_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `provides_20_to_34_hours_perc` | `double precision` | Nomis category `Provides 20 to 34 hours unpaid care a week` (NM_2057_1, measure percent): usual residents aged 5 years and over in this category as a percentage of total_aged_5_and_over_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `provides_35_to_49_hours_perc` | `double precision` | Nomis category `Provides 35 to 49 hours unpaid care a week` (NM_2057_1, measure percent): usual residents aged 5 years and over in this category as a percentage of total_aged_5_and_over_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
| `provides_50_hours_or_more_perc` | `double precision` | Nomis category `Provides 50 or more hours unpaid care a week` (NM_2057_1, measure percent): usual residents aged 5 years and over in this category as a percentage of total_aged_5_and_over_count, as published by Nomis, rounded to one decimal place. Unit: "percent (0 to 100)". |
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
