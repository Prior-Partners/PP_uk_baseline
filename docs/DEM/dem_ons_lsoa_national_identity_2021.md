# ONS Census 2021 national identity at Lower-layer Super Output Area (LSOA) 2021

<p class="layer-short">Census 2021 National Identity</p>

`dem_ons_lsoa_national_identity_2021`<button class="md-clipboard md-icon" data-clipboard-text="dem_ons_lsoa_national_identity_2021" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/dem_ons_lsoa_national_identity_2021.png" alt="Styling preview of dem_ons_lsoa_national_identity_2021" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/dem_ons_lsoa_national_identity_2021.png" alt="Styling preview of dem_ons_lsoa_national_identity_2021" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for National Statistics (ONS), Census 2021, England and Wales.

**DOCUMENTATION**
{: .sec-label }

- ONS dataset (TS027) : https://www.ons.gov.uk/datasets/TS027/editions/2021/versions/1
- ONS National identity variable : https://www.ons.gov.uk/census/census2021dictionary/variablesbytopic/ethnicgroupnationalidentitylanguageandreligionvariablescensus2021/nationalidentity
- ONS Census 2021 landing page : https://www.ons.gov.uk/census/2021

**DEFINITIONS**
{: .sec-label }

- "The country or countries where a person feels they belong or think of as home. It is not dependent on a person's ethnic group or citizenship. National identity is self-defined. Respondents could select more than one option." (ONS Census 2021 National identity variable)

**SCOPE**
{: .sec-label }

- England and Wales.
- Base population: all usual residents.

**CRS**
{: .sec-label }

- EPSG:27700.

**LICENCE**
{: .sec-label }

- Open Government Licence v3.0.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- 9 geometries repaired on 23 September 2026 to meet the geometry validity rules: Stockport 006C (E01005866), Bristol 027B (E01014674), Thurrock 001C (E01015946), Dorset 008C (E01020541), Colchester 021C (E01021733), Wyre Forest 007C (E01032465), Swale 007G (E01032655), North Somerset 026D (E01032668), Chichester 012H (E01035327). Each outline touched itself at a single point, enclosing a void as part of the outer boundary; the void is now drawn as a separate hole. Areas are unchanged.
- 1 geometry replaced on 11 December 2026: Bristol 008E (E01014496). Its outline ran out into the Severn estuary (128.79 sqkm, against 7.39 sqkm for the same LSOA in uk_baseline.adm_ons_lsoa_boundary_2021); it is now the outline from that boundary layer. area_ha recalculated from the new outline; no other row changed.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm` — House of Commons Library readable MSOA name, joined at load on msoa21cd from House of Commons Library MSOA Names v2.3 (13 February 2026). Open Parliament Licence.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- dem_ons_lsoa21_census_national_identity_2021 (equal): all 16 value columns, and 17 counts or totals; same names, except our percentages end in _perc where place_plus's end in _percent

**LOADED INTO uk_baseline**
{: .sec-label }

- Data: Census Day 21 March 2021.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `FID` | `bigint` |  |
| `lsoa21cd` | `text` | Source field "LSOA21CD"; ONS GSS 9-character LSOA 2021 code. |
| `lsoa21nm` | `text` | Source field "LSOA21NM"; human-readable LSOA 2021 name. |
| `geom` | `geometry(MultiPolygon,27700)` | MultiPolygon in EPSG:27700. Boundary geometry joined at load. |
| `msoa21cd` | `text` | Joined at load from ONS LSOA->MSOA lookup; 2021 MSOA GSS code. |
| `msoa21nm` | `text` | Joined at load from ONS LSOA->MSOA lookup; 2021 MSOA name. |
| `lad22cd` | `text` | Local Authority District 2022 code, best-fit assigned from the feature's Middle Layer Super Output Area (MSOA) 2021 code. The 2022 reference is the 2021 LAD geography that the MSOA 2021 names are scoped to. Joined at load from the ONS MSOA (2021) to LAD (2022) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `lad22nm` | `text` | Local Authority District 2022 name, best-fit assigned from the feature's MSOA 2021 code (the 2021 LAD geography matching the MSOA 2021 name scoping). Joined at load from the ONS MSOA (2021) to LAD (2022) best-fit lookup on msoa21cd. Open Government Licence v3.0. |
| `rgn22cd` | `text` | Joined at load from ONS LSOA->Region lookup; 2022 Region GSS code. |
| `rgn22nm` | `text` | Joined at load from ONS LSOA->Region lookup; 2022 Region name. |
| `data_source` | `text` | Added during an earlier Prior + Partners loading pass. Fixed-string annotation; same value every row. |
| `data_resolution` | `text` | Added during an earlier Prior + Partners loading pass. Fixed-string annotation; same value every row. |
| `data_time_period` | `timestamp without time zone` | Added during an earlier Prior + Partners loading pass. Fixed annotation; same value every row. |
| `data_web_link` | `text` | Added during an earlier Prior + Partners loading pass. Fixed annotation; URL to the ONS dataset page. |
| `area_ha` | `double precision` | Area in hectares, computed at load from the geometry. Unit: hectares. Stale if geometry is later edited. |
| `any_other_combination_of_only_uk_identities_count` | `bigint` | Source field; count of "any other combination of only uk identities" in LSOA usual residents. |
| `british_only_identity_count` | `bigint` | Source field; count of "british only identity" in LSOA usual residents. |
| `cornish_and_british_only_identity_count` | `bigint` | Source field; count of "cornish and british only identity" in LSOA usual residents. |
| `cornish_only_identity_count` | `bigint` | Source field; count of "cornish only identity" in LSOA usual residents. |
| `english_and_british_only_identity_count` | `bigint` | Source field; count of "english and british only identity" in LSOA usual residents. |
| `english_only_identity_count` | `bigint` | Source field; count of "english only identity" in LSOA usual residents. |
| `irish_and_at_least_one_uk_identity_count` | `bigint` | Source field; count of "irish and at least one uk identity" in LSOA usual residents. |
| `irish_only_identity_count` | `bigint` | Source field; count of "irish only identity" in LSOA usual residents. |
| `northern_irish_and_british_only_identity_count` | `bigint` | Source field; count of "northern irish and british only identity" in LSOA usual residents. |
| `northern_irish_only_identity_count` | `bigint` | Source field; count of "northern irish only identity" in LSOA usual residents. |
| `other_identity_and_at_least_one_uk_identity_count` | `bigint` | Source field; count of "other identity and at least one uk identity" in LSOA usual residents. |
| `other_identity_only_count` | `bigint` | Source field; count of "other identity only" in LSOA usual residents. |
| `scottish_and_british_only_identity_count` | `bigint` | Source field; count of "scottish and british only identity" in LSOA usual residents. |
| `scottish_only_identity_count` | `bigint` | Source field; count of "scottish only identity" in LSOA usual residents. |
| `welsh_and_british_only_identity_count` | `bigint` | Source field; count of "welsh and british only identity" in LSOA usual residents. |
| `welsh_only_identity_count` | `bigint` | Source field; count of "welsh only identity" in LSOA usual residents. |
| `total_nat_identity_pop` | `bigint` | Source field; base denominator for the percentages in this layer. |
| `any_other_combination_of_only_uk_identities_perc` | `double precision` | Source field; percentage of "any other combination of only uk identities" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `british_only_identity_perc` | `double precision` | Source field; percentage of "british only identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `cornish_and_british_only_identity_perc` | `double precision` | Source field; percentage of "cornish and british only identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `cornish_only_identity_perc` | `double precision` | Source field; percentage of "cornish only identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `english_and_british_only_identity_perc` | `double precision` | Source field; percentage of "english and british only identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `english_only_identity_perc` | `double precision` | Source field; percentage of "english only identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `irish_and_at_least_one_uk_identity_perc` | `double precision` | Source field; percentage of "irish and at least one uk identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `irish_only_identity_perc` | `double precision` | Source field; percentage of "irish only identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `northern_irish_and_british_only_identity_perc` | `double precision` | Source field; percentage of "northern irish and british only identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `northern_irish_only_identity_perc` | `double precision` | Source field; percentage of "northern irish only identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `other_identity_and_at_least_one_uk_identity_perc` | `double precision` | Source field; percentage of "other identity and at least one uk identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `other_identity_only_perc` | `double precision` | Source field; percentage of "other identity only" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `scottish_and_british_only_identity_perc` | `double precision` | Source field; percentage of "scottish and british only identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `scottish_only_identity_perc` | `double precision` | Source field; percentage of "scottish only identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `welsh_and_british_only_identity_perc` | `double precision` | Source field; percentage of "welsh and british only identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `welsh_only_identity_perc` | `double precision` | Source field; percentage of "welsh only identity" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `dominant_national_identity_group` | `text` | Derived during an earlier Prior + Partners loading pass; label of the modal category for this LSOA. |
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
