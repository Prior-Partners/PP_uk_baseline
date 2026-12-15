# Department for Work and Pensions (DWP) Children in low income families, Lower layer Super Output Area (LSOA) 2021, England and Wales, financial years 2021/22 to 2024/25, March 2026

<p class="layer-short">Children in Low Income Families LSOA 2021-22 to 2024-25</p>

`dem_dwp_lsoa_children_low_income_families_2025`<button class="md-clipboard md-icon" data-clipboard-text="dem_dwp_lsoa_children_low_income_families_2025" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/dem_dwp_lsoa_children_low_income_families_2025.png" alt="Styling preview of dem_dwp_lsoa_children_low_income_families_2025" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/dem_dwp_lsoa_children_low_income_families_2025.png" alt="Styling preview of dem_dwp_lsoa_children_low_income_families_2025" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Department for Work and Pensions (DWP), Children in low income families: local area statistics 2022 to 2025, from Stat-Xplore.
- Official Statistics, released 26 March 2026; downloaded 15 December 2026.
- Stat-Xplore datasets BHC - Relative Low Income, BHC - Absolute Low Income and AHC - Relative Low Income (folder Children in Low Income Families): field National - Regional - LA - OAs (GB) at level Lower Layer Super Output Areas, by Year, every year published, no other breakdown. Files: cilif_bhc_relative_lsoa_gb_fye2022_2025.zip (371,404 bytes, MD5 04224F1EDBA9BDF680BFB8B09096CDBC; member cilif_bhc_relative_lsoa_gb_fye2022_2025.csv); cilif_bhc_absolute_lsoa_gb_fye2022_2025.zip (374,998 bytes, MD5 77FC6D9649B9A23D631062D6F77D515C; member cilif_bhc_absolute_lsoa_gb_fye2022_2025.csv); cilif_ahc_relative_lsoa_gb_fye2024_2025.zip (248,873 bytes, MD5 95441B4176C961EB3FAB69973D4F222D; member cilif_ahc_relative_lsoa_gb_fye2024_2025.csv).
- Untouched copies: G:\0_Practice\06_Digital Innovation\20_Data sources\261215_DWP_Children_Low_Income_Families_FYE2025.
- Counts copied as published; nothing derived. The LSOA name and the geometry come from the LSOA 2021 boundary.

**DOCUMENTATION**
{: .sec-label }

- Release page                           : https://www.gov.uk/government/statistics/children-in-low-income-families-local-area-statistics-2022-to-2025
- Background information and methodology : https://www.gov.uk/government/publications/children-in-low-income-families-local-area-statistics-background-information-and-methodology/background-information-and-methodology-children-in-low-income-families-local-area-statistics
- Stat-Xplore                            : https://stat-xplore.dwp.gov.uk/
- Stat-Xplore data confidentiality       : https://stat-xplore.dwp.gov.uk/webapi/metadata/Data%20Confidentiality.html

**DEFINITIONS**
{: .sec-label }

- Children: "Dependent individuals aged under 16; or aged 16 to 19 in full-time non-advanced education." (DWP background information and methodology, Definitions)
- "Relative low-income is defined as a family whose equivalised income is below 60 per cent of contemporary median income. Gross income measure is Before Housing Costs (BHC) and includes contributions from earnings, state support and pensions." (Stat-Xplore table note)
- "Those in absolute low income have their net equivalised income below 60% of the FYE 2025 median income adjusted for inflation." (DWP background information and methodology, Definitions; FYE is financial year ending)
- "Relative low-income is defined as a family in low income after housing costs (AHC) in the reference year." (Stat-Xplore dataset note, AHC - Relative Low Income)
- "Only families to have claimed Child Benefit and at least one other household benefit (Universal Credit, Tax Credit or Housing Benefit) will be included in the statistics." (Stat-Xplore table note)
- Year: "Year of analysis, covering 6th April to the following 5th April (for example, 2024/25 represents the tax year 6th April 2024 to 5th April 2025)." (Stat-Xplore field note)

**SCOPE**
{: .sec-label }

- England and Wales. 35,672 rows, one per Lower layer Super Output Area (LSOA) 2021 (England 33,755; Wales 1,917): every LSOA in uk_baseline.adm_ons_lsoa_boundary_2021. DWP builds its LSOAs from Census 2021 Output Areas; every England and Wales code in the download is an LSOA 2021 code.
- Counts of children in low income families (all dependent children up to 19, DWP's total), by financial year: relative and absolute low income before housing costs 2021/22 to 2024/25; relative low income after housing costs 2023/24 and 2024/25.
- Not loaded (kept in the download): Scotland's 7,392 data zones, the row of children with no known area, DWP's Great Britain total, and the breakdowns by age, sex, family type and work status that Stat-Xplore offers.

**CRS**
{: .sec-label }

- EPSG:27700 (British National Grid). The source has no geometry; geometry is copied from uk_baseline.adm_ons_lsoa_boundary_2021 by matching the source code to lsoa21cd. No reprojection.

**LICENCE**
{: .sec-label }

- Open Government Licence v3.0 ("Information within Stat-Xplore is made available under the Open Government Licence", Stat-Xplore terms and conditions).

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- Geography columns (checked at load): all 35,672 rows carry their MSOA, district and county; the 1,918 rows in Wales (1,917) and the Isles of Scilly (1) have no Spatial Development Strategy area, by design.
- DWP applies statistical disclosure control: "all cells may be slightly adjusted to prevent any identifiable data being exposed" and "No reliance should be placed on small cells" (Stat-Xplore data confidentiality note). LSOA counts added together need not equal DWP's own totals for larger areas.
- DWP shows ".." for "a nil or negligible number of children"; those cells are empty here (1,725 cells in 543 LSOAs).
- In this release DWP moved the absolute low income reference year from 2010/11 to 2024/25 (background information and methodology, section 1b), so in 2024/25 the absolute and relative counts are the same in every LSOA (checked at load: 35,672 of 35,672). The Stat-Xplore table note still describes the 2010/11 median.
- DWP revised the before housing costs series in this release, so figures differ from earlier releases; years before 2021/22 are not available. The after housing costs series is new and starts in 2023/24.
- After housing costs: housing costs of owner-occupiers are not recorded and are estimated by DWP at 26% of median private rents in the local area, as a stand-in for interest-only mortgage costs (background information and methodology, section 2c).
- These are counts, not rates. DWP publishes rates (children under 16) only down to ward level.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm` — House of Commons Library readable MSOA name, joined at load on lsoa21cd via the ONS 2021 output-area hierarchy (uk_baseline.adm_ons_msoa_boundary_2021). Open Parliament Licence.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- dem_dwp_lsoa21_children_low_income_combined_2025 (part): all 10 count columns; same names. Every England value is equal; place_plus writes -999 where DWP shows ".." (empty here). Not held: its 10 columns repeating one national total on every row and its 28 Office for National Statistics (ONS) mid-year child population columns.

**LOADED INTO uk_baseline**
{: .sec-label }

- Loaded by PNC, 15 December 2026.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `gid` | `bigint` |  |
| `lsoa21cd` | `text` | Source field: row code of the Stat-Xplore field `National - Regional - LA - OAs (GB)` at level `Lower Layer Super Output Areas` (codes shown); ONS GSS code of the Lower layer Super Output Area (LSOA) 2021. Matched to the boundary at load. |
| `lsoa21nm` | `text` | LSOA 2021 name copied from uk_baseline.adm_ons_lsoa_boundary_2021 by matching lsoa21cd; the Stat-Xplore download carries codes only. |
| `bhc_relative_count_2021_22` | `integer` | Stat-Xplore dataset `BHC - Relative Low Income`, year `2021/22` (tax year 6 April 2021 to 5 April 2022): count of children living in families in relative low income before housing costs; all dependent children up to age 19 (DWP's total for all ages). Empty where DWP shows ".." (nil or negligible). Unit: "number of children" (DWP, Stat-Xplore dataset note). |
| `bhc_relative_count_2022_23` | `integer` | Stat-Xplore dataset `BHC - Relative Low Income`, year `2022/23` (tax year 6 April 2022 to 5 April 2023): count of children living in families in relative low income before housing costs; all dependent children up to age 19 (DWP's total for all ages). Empty where DWP shows ".." (nil or negligible). Unit: "number of children" (DWP, Stat-Xplore dataset note). |
| `bhc_relative_count_2023_24` | `integer` | Stat-Xplore dataset `BHC - Relative Low Income`, year `2023/24` (tax year 6 April 2023 to 5 April 2024): count of children living in families in relative low income before housing costs; all dependent children up to age 19 (DWP's total for all ages). Empty where DWP shows ".." (nil or negligible). Unit: "number of children" (DWP, Stat-Xplore dataset note). |
| `bhc_relative_count_2024_25` | `integer` | Stat-Xplore dataset `BHC - Relative Low Income`, year `2024/25` (tax year 6 April 2024 to 5 April 2025): count of children living in families in relative low income before housing costs; all dependent children up to age 19 (DWP's total for all ages). Empty where DWP shows ".." (nil or negligible). Unit: "number of children" (DWP, Stat-Xplore dataset note). |
| `bhc_absolute_count_2021_22` | `integer` | Stat-Xplore dataset `BHC - Absolute Low Income`, year `2021/22` (tax year 6 April 2021 to 5 April 2022): count of children living in families in absolute low income before housing costs; all dependent children up to age 19 (DWP's total for all ages). Empty where DWP shows ".." (nil or negligible). Unit: "number of children" (DWP, Stat-Xplore dataset note). |
| `bhc_absolute_count_2022_23` | `integer` | Stat-Xplore dataset `BHC - Absolute Low Income`, year `2022/23` (tax year 6 April 2022 to 5 April 2023): count of children living in families in absolute low income before housing costs; all dependent children up to age 19 (DWP's total for all ages). Empty where DWP shows ".." (nil or negligible). Unit: "number of children" (DWP, Stat-Xplore dataset note). |
| `bhc_absolute_count_2023_24` | `integer` | Stat-Xplore dataset `BHC - Absolute Low Income`, year `2023/24` (tax year 6 April 2023 to 5 April 2024): count of children living in families in absolute low income before housing costs; all dependent children up to age 19 (DWP's total for all ages). Empty where DWP shows ".." (nil or negligible). Unit: "number of children" (DWP, Stat-Xplore dataset note). |
| `bhc_absolute_count_2024_25` | `integer` | Stat-Xplore dataset `BHC - Absolute Low Income`, year `2024/25` (tax year 6 April 2024 to 5 April 2025): count of children living in families in absolute low income before housing costs; all dependent children up to age 19 (DWP's total for all ages). Empty where DWP shows ".." (nil or negligible). Unit: "number of children" (DWP, Stat-Xplore dataset note). |
| `ahc_relative_count_2023_24` | `integer` | Stat-Xplore dataset `AHC - Relative Low Income`, year `2023/24` (tax year 6 April 2023 to 5 April 2024): count of children living in families in relative low income after housing costs; all dependent children up to age 19 (DWP's total for all ages). Empty where DWP shows ".." (nil or negligible). Unit: "number of children" (DWP, Stat-Xplore dataset note). |
| `ahc_relative_count_2024_25` | `integer` | Stat-Xplore dataset `AHC - Relative Low Income`, year `2024/25` (tax year 6 April 2024 to 5 April 2025): count of children living in families in relative low income after housing costs; all dependent children up to age 19 (DWP's total for all ages). Empty where DWP shows ".." (nil or negligible). Unit: "number of children" (DWP, Stat-Xplore dataset note). |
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
