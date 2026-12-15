# ONS Census 2021 religion at Lower-layer Super Output Area (LSOA) 2021

<p class="layer-short">Census 2021 Religion</p>

`dem_ons_lsoa_religion_2021`<button class="md-clipboard md-icon" data-clipboard-text="dem_ons_lsoa_religion_2021" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/dem_ons_lsoa_religion_2021.png" alt="Styling preview of dem_ons_lsoa_religion_2021" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/dem_ons_lsoa_religion_2021.png" alt="Styling preview of dem_ons_lsoa_religion_2021" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for National Statistics (ONS), Census 2021, England and Wales.

**DOCUMENTATION**
{: .sec-label }

- ONS dataset (TS030) : https://www.ons.gov.uk/datasets/TS030/editions/2021/versions/1
- ONS Census 2021 landing page : https://www.ons.gov.uk/census/2021

**DEFINITIONS**
{: .sec-label }

- "The religion people connect or identify with (their religious affiliation), whether or not they practise or have belief in it. The question on religion in the census is voluntary; people could choose not to answer." (ONS Census 2021 Religion variable)

Categories:

- "No religion"
- "Christian"
- "Buddhist"
- "Hindu"
- "Jewish"
- "Muslim"
- "Sikh"
- "Other religion"
- "Not answered" (the question is voluntary)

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
- Column `dominant_relegious_group` misspells "religious" as "relegious" — preserved from the earlier P+P load.
- "Not answered" is not the same as "No religion" — the religion question is voluntary; "Not answered" counts those who chose not to respond.
- 9 geometries repaired on 23 September 2026 to meet the geometry validity rules: Stockport 006C (E01005866), Bristol 027B (E01014674), Thurrock 001C (E01015946), Dorset 008C (E01020541), Colchester 021C (E01021733), Wyre Forest 007C (E01032465), Swale 007G (E01032655), North Somerset 026D (E01032668), Chichester 012H (E01035327). Each outline touched itself at a single point, enclosing a void as part of the outer boundary; the void is now drawn as a separate hole. Areas are unchanged.
- 1 geometry replaced on 11 December 2026: Bristol 008E (E01014496). Its outline ran out into the Severn estuary (128.79 sqkm, against 7.39 sqkm for the same LSOA in uk_baseline.adm_ons_lsoa_boundary_2021); it is now the outline from that boundary layer. area_ha recalculated from the new outline; no other row changed.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm` — House of Commons Library readable MSOA name, joined at load on msoa21cd from House of Commons Library MSOA Names v2.3 (13 February 2026). Open Parliament Licence.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- dem_ons_lsoa21_census_religion_2021 (equal): all 9 value columns, and 10 counts or totals; same names, except our percentages end in _perc where place_plus's end in _percent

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
| `buddhist_count` | `bigint` | Source field; count of "buddhist" in LSOA usual residents. |
| `christian_count` | `bigint` | Source field; count of "christian" in LSOA usual residents. |
| `hindu_count` | `bigint` | Source field; count of "hindu" in LSOA usual residents. |
| `jewish_count` | `bigint` | Source field; count of "jewish" in LSOA usual residents. |
| `muslim_count` | `bigint` | Source field; count of "muslim" in LSOA usual residents. |
| `no_religion_count` | `bigint` | Source field; count of "no religion" in LSOA usual residents. |
| `not_answered_count` | `bigint` | Source field; count of "not answered" in LSOA usual residents. |
| `other_religion_count` | `bigint` | Source field; count of "other religion" in LSOA usual residents. |
| `sikh_count` | `bigint` | Source field; count of "sikh" in LSOA usual residents. |
| `total_religion_pop` | `bigint` | Source field; base denominator for the percentages in this layer. |
| `buddhist_perc` | `double precision` | Source field; percentage of "buddhist" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `christian_perc` | `double precision` | Source field; percentage of "christian" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `hindu_perc` | `double precision` | Source field; percentage of "hindu" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `jewish_perc` | `double precision` | Source field; percentage of "jewish" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `muslim_perc` | `double precision` | Source field; percentage of "muslim" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `no_religion_perc` | `double precision` | Source field; percentage of "no religion" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `not_answered_perc` | `double precision` | Source field; percentage of "not answered" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `other_religion_perc` | `double precision` | Source field; percentage of "other religion" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `sikh_perc` | `double precision` | Source field; percentage of "sikh" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `dominant_relegious_group` | `text` | Derived during an earlier Prior + Partners loading pass; label of the modal religious affiliation for the LSOA. Note: column name preserves the upstream misspelling "relegious" (should be "religious"). |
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
