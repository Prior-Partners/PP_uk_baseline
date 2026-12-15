# ONS Census 2021 passport(s) held at Lower-layer Super Output Area (LSOA) 2021

<p class="layer-short">Census 2021 Passport Held</p>

`dem_ons_lsoa_passport_held_2021`<button class="md-clipboard md-icon" data-clipboard-text="dem_ons_lsoa_passport_held_2021" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/dem_ons_lsoa_passport_held_2021.png" alt="Styling preview of dem_ons_lsoa_passport_held_2021" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/dem_ons_lsoa_passport_held_2021.png" alt="Styling preview of dem_ons_lsoa_passport_held_2021" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for National Statistics (ONS), Census 2021, England and Wales.

**DOCUMENTATION**
{: .sec-label }

- ONS dataset (TS013) : https://www.ons.gov.uk/datasets/TS013/editions/2021/versions/3
- ONS Census 2021 landing page : https://www.ons.gov.uk/census/2021

**DEFINITIONS**
{: .sec-label }

- "Passports held identifies whether a person holds a current valid passport and, if so, the country or countries that issued the passport(s)." (ONS Census 2021 Passports held variable)

Categories:

- "United Kingdom passport"
- "Republic of Ireland passport"
- "Other passport":
    - EU countries
    - Europe (non-EU)
    - Africa
    - Middle East and Asia
    - The Americas and the Caribbean
    - Antarctica and Oceania
    - British Overseas Territories
- "No passport"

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
- Respondents can hold multiple passports — single-passport and multi-passport columns are not mutually exclusive. Sum-across-categories can exceed total population in areas with many dual-nationals.
- 9 geometries repaired on 23 September 2026 to meet the geometry validity rules: Stockport 006C (E01005866), Bristol 027B (E01014674), Thurrock 001C (E01015946), Dorset 008C (E01020541), Colchester 021C (E01021733), Wyre Forest 007C (E01032465), Swale 007G (E01032655), North Somerset 026D (E01032668), Chichester 012H (E01035327). Each outline touched itself at a single point, enclosing a void as part of the outer boundary; the void is now drawn as a separate hole. Areas are unchanged.
- 1 geometry replaced on 11 December 2026: Bristol 008E (E01014496). Its outline ran out into the Severn estuary (128.79 sqkm, against 7.39 sqkm for the same LSOA in uk_baseline.adm_ons_lsoa_boundary_2021); it is now the outline from that boundary layer. area_ha recalculated from the new outline; no other row changed.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm` — House of Commons Library readable MSOA name, joined at load on msoa21cd from House of Commons Library MSOA Names v2.3 (13 February 2026). Open Parliament Licence.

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
| `united_kingdom_count` | `bigint` | Source field; count of "united kingdom" in LSOA usual residents. |
| `british_overseas_territories_count` | `bigint` | Source field; count of "british overseas territories" in LSOA usual residents. |
| `eu_europe_count` | `bigint` | Source field; count of "eu europe" in LSOA usual residents. |
| `rest_of_europe_count` | `bigint` | Source field; count of "rest of europe" in LSOA usual residents. |
| `african_count` | `bigint` | Source field; count of "african" in LSOA usual residents. |
| `asia_count` | `bigint` | Source field; count of "asia" in LSOA usual residents. |
| `americas_and_caribbean_count` | `bigint` | Source field; count of "americas and caribbean" in LSOA usual residents. |
| `antartica_oceania_and_australasia_count` | `bigint` | Source field; count of "antartica oceania and australasia" in LSOA usual residents. |
| `middle_east_count` | `bigint` | Source field; count of "middle east" in LSOA usual residents. |
| `no passport_count` | `bigint` | Source field; count of "no passport" in LSOA usual residents. |
| `ireland_count` | `bigint` | Source field; count of "ireland" in LSOA usual residents. |
| `france_count` | `bigint` | Source field; count of "france" in LSOA usual residents. |
| `germany_count` | `bigint` | Source field; count of "germany" in LSOA usual residents. |
| `italy_count` | `bigint` | Source field; count of "italy" in LSOA usual residents. |
| `lithuania_count` | `bigint` | Source field; count of "lithuania" in LSOA usual residents. |
| `poland_count` | `bigint` | Source field; count of "poland" in LSOA usual residents. |
| `portugal_count` | `bigint` | Source field; count of "portugal" in LSOA usual residents. |
| `romania_count` | `bigint` | Source field; count of "romania" in LSOA usual residents. |
| `spain_count` | `bigint` | Source field; count of "spain" in LSOA usual residents. |
| `europe_other_count` | `bigint` | Source field; count of "europe other" in LSOA usual residents. |
| `turkey_count` | `bigint` | Source field; count of "turkey" in LSOA usual residents. |
| `rest_of_europe_other_count` | `bigint` | Source field; count of "rest of europe other" in LSOA usual residents. |
| `africa_central_and_western_count` | `bigint` | Source field; count of "africa central and western" in LSOA usual residents. |
| `africa_north_count` | `bigint` | Source field; count of "africa north" in LSOA usual residents. |
| `africa_south_and_eastern_count` | `bigint` | Source field; count of "africa south and eastern" in LSOA usual residents. |
| `central_asia_count` | `bigint` | Source field; count of "central asia" in LSOA usual residents. |
| `eastern_asia_count` | `bigint` | Source field; count of "eastern asia" in LSOA usual residents. |
| `south_east_asia_count` | `bigint` | Source field; count of "south east asia" in LSOA usual residents. |
| `southern_asia_count` | `bigint` | Source field; count of "southern asia" in LSOA usual residents. |
| `central_and_south_america_count` | `bigint` | Source field; count of "central and south america" in LSOA usual residents. |
| `north_american_and_caribbean_count` | `bigint` | Source field; count of "north american and caribbean" in LSOA usual residents. |
| `total_passport_pop` | `bigint` | Source field; base denominator for the percentages in this layer. |
| `united_kingdom_perc` | `double precision` | Source field; percentage of "united kingdom" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `british_overseas_territories_perc` | `double precision` | Source field; percentage of "british overseas territories" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `eu_europe_perc` | `double precision` | Source field; percentage of "eu europe" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `rest_of_europe_perc` | `double precision` | Source field; percentage of "rest of europe" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `african_perc` | `double precision` | Source field; percentage of "african" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `asia_perc` | `double precision` | Source field; percentage of "asia" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `americas_and_caribbean_perc` | `double precision` | Source field; percentage of "americas and caribbean" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `antartica_oceania_and_australasia_perc` | `double precision` | Source field; percentage of "antartica oceania and australasia" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `middle_east_perc` | `double precision` | Source field; percentage of "middle east" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `no passport_perc` | `double precision` | Source field; percentage of "no passport" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `ireland_perc` | `double precision` | Source field; percentage of "ireland" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `france_perc` | `double precision` | Source field; percentage of "france" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `germany_perc` | `double precision` | Source field; percentage of "germany" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `italy_perc` | `double precision` | Source field; percentage of "italy" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `lithuania_perc` | `double precision` | Source field; percentage of "lithuania" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `poland_perc` | `double precision` | Source field; percentage of "poland" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `portugal_perc` | `double precision` | Source field; percentage of "portugal" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `romania_perc` | `double precision` | Source field; percentage of "romania" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `spain_perc` | `double precision` | Source field; percentage of "spain" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `europe_other_perc` | `double precision` | Source field; percentage of "europe other" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `turkey_perc` | `double precision` | Source field; percentage of "turkey" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `rest_of_europe_other_perc` | `double precision` | Source field; percentage of "rest of europe other" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `africa_central_and_western_perc` | `double precision` | Source field; percentage of "africa central and western" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `africa_north_perc` | `double precision` | Source field; percentage of "africa north" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `africa_south_and_eastern_perc` | `double precision` | Source field; percentage of "africa south and eastern" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `central_asia_perc` | `double precision` | Source field; percentage of "central asia" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `eastern_asia_perc` | `double precision` | Source field; percentage of "eastern asia" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `south_east_asia_perc` | `double precision` | Source field; percentage of "south east asia" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `southern_asia_perc` | `double precision` | Source field; percentage of "southern asia" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `central_and_south_america_perc` | `double precision` | Source field; percentage of "central and south america" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `north_american_and_caribbean_perc` | `double precision` | Source field; percentage of "north american and caribbean" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `dominant_passport_held` | `text` | Added during an earlier Prior + Partners loading pass. Label of the modal high-level passport-held category for the LSOA (UK / Republic of Ireland / Other / No passport). |
| `dominant_detailed_passport_held` | `text` | Added during an earlier Prior + Partners loading pass. Label of the modal detailed passport-held category for the LSOA. |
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
