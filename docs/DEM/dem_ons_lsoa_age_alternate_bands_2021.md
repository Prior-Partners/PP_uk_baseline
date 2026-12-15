# ONS Census 2021 usual residents by age band at Lower-layer Super Output Area (LSOA) 2021

<p class="layer-short">Census 2021 Age Alternate Bands</p>

`dem_ons_lsoa_age_alternate_bands_2021`<button class="md-clipboard md-icon" data-clipboard-text="dem_ons_lsoa_age_alternate_bands_2021" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/dem_ons_lsoa_age_alternate_bands_2021.png" alt="Styling preview of dem_ons_lsoa_age_alternate_bands_2021" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/dem_ons_lsoa_age_alternate_bands_2021.png" alt="Styling preview of dem_ons_lsoa_age_alternate_bands_2021" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for National Statistics (ONS), Census 2021, England and Wales.

**DOCUMENTATION**
{: .sec-label }

- ONS Census 2021 age variable : https://www.ons.gov.uk/census/census2021dictionary/variablesbytopic/demographyvariablescensus2021/age
- ONS dataset (TS007a) : https://www.ons.gov.uk/datasets/TS007A/editions/2021/versions/1
- ONS Census 2021 landing page : https://www.ons.gov.uk/census/2021

**DEFINITIONS**
{: .sec-label }

- "A person's age on Census Day, 21 March 2021. Infants aged less than one year are classified as 0 years." (ONS Census 2021 Demography variables — Age)
- "A usual resident is anyone who, on Census Day, was in the UK and had stayed or intended to stay in the UK for a period of 12 months or more, or had a permanent UK address and was outside the UK and intended to be outside the UK for less than 12 months." (ONS Census 2021 Demography variables — Usual resident)

**SCOPE**
{: .sec-label }

- England and Wales.
- Base population: all usual residents.

**CRS**
{: .sec-label }

- EPSG:27700 (OSGB 1936 / British National Grid).

**LICENCE**
{: .sec-label }

- Open Government Licence v3.0.

**DATA QUALITY CAVEATS**
{: .sec-label }

- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.
- The 103-column shape combines several age bandings (single-year, 5-year, broad).
- 9 geometries repaired on 23 September 2026 to meet the geometry validity rules: Stockport 006C (E01005866), Bristol 027B (E01014674), Thurrock 001C (E01015946), Dorset 008C (E01020541), Colchester 021C (E01021733), Wyre Forest 007C (E01032465), Swale 007G (E01032655), North Somerset 026D (E01032668), Chichester 012H (E01035327). Each outline touched itself at a single point, enclosing a void as part of the outer boundary; the void is now drawn as a separate hole. Areas are unchanged.
- 1 geometry replaced on 11 December 2026: Bristol 008E (E01014496). Its outline ran out into the Severn estuary (128.79 sqkm, against 7.39 sqkm for the same LSOA in uk_baseline.adm_ons_lsoa_boundary_2021); it is now the outline from that boundary layer. area_ha and 2021_households_per_ha recalculated from the new outline; no other row changed.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.
- `msoa21hclnm` — House of Commons Library readable MSOA name, joined at load on msoa21cd from House of Commons Library MSOA Names v2.3 (13 February 2026). Open Parliament Licence.

**PLACE_PLUS EQUIVALENT**
{: .sec-label }

- dem_ons_lsoa21_census_age_2021 (equal): all 33 value columns, and 38 counts or totals; same names, except our percentages end in _perc where place_plus's end in _percent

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
| `mid_2011_population_count` | `bigint` | Source field; count of "mid 2011 population" in LSOA usual residents. |
| `mid_2016_population_count` | `bigint` | Source field; count of "mid 2016 population" in LSOA usual residents. |
| `mid_2021_population_count` | `bigint` | Source field; count of "mid 2021 population" in LSOA usual residents. |
| `mid_2011_people_per_ha` | `double precision` | Added during an earlier Prior + Partners loading pass. Derived population density for the LSOA in mid-2011: ONS Mid-2011 population estimate / area_ha. Unit: "persons per hectare". |
| `mid_2016_people_per_ha` | `double precision` | Added during an earlier Prior + Partners loading pass. Derived population density for the LSOA in mid-2016: ONS Mid-2016 population estimate / area_ha. Unit: "persons per hectare". |
| `mid_2021_people_per_ha` | `double precision` | Added during an earlier Prior + Partners loading pass. Derived population density for the LSOA in mid-2021: ONS Mid-2021 population estimate / area_ha. Unit: "persons per hectare". |
| `change_in_population_2021_10yr` | `bigint` | Added during an earlier Prior + Partners loading pass. Change in LSOA population over the last 10 years to 2021 (2021 ONS estimate - 2011 ONS estimate). Unit: "persons". |
| `change_in_population_2021_5yr` | `bigint` | Added during an earlier Prior + Partners loading pass. Change in LSOA population over the last 5 years to 2021 (2021 ONS estimate - 2016 ONS estimate). Unit: "persons". |
| `change_in_population_density_2021_10yr_change` | `double precision` | Added during an earlier Prior + Partners loading pass. Change in LSOA population density over the last 10 years to 2021. Unit: "persons per hectare". |
| `change_in_population_density_2021_5yr_change` | `double precision` | Added during an earlier Prior + Partners loading pass. Change in LSOA population density over the last 5 years to 2021. Unit: "persons per hectare". |
| `2021_households_count` | `bigint` | Source field; count of "2021 households" in LSOA usual residents. |
| `2021_households_per_ha` | `double precision` | Added during an earlier Prior + Partners loading pass. Derived households density for the LSOA: total households / area_ha. Unit: "households per hectare". Column name is digit-led — use double-quoted identifier in SQL. |
| `2021_total_population_count` | `bigint` | Source field; count of "2021 total population" in LSOA usual residents. |
| `2021_female_population_count` | `bigint` | Source field; count of "2021 female population" in LSOA usual residents. |
| `2021_male_population_count` | `bigint` | Source field; count of "2021 male population" in LSOA usual residents. |
| `2021_female_population_perc` | `double precision` | Derived: percentage of "2021 female population" in LSOA usual residents, from `2021_female_population_count` divided by `2021_total_population_count`, times 100. Recomputed 28 October 2026 because the source value was one tenth of the true percentage. Unit: "percent (0 to 100)". |
| `2021_male_population_perc` | `double precision` | Source field; percentage of "2021 male population" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_0_to_9_years_count` | `bigint` | Source field; count of "aged 0 to 9 years" in LSOA usual residents. |
| `aged_10_to_15_years_count` | `bigint` | Source field; count of "aged 10 to 15 years" in LSOA usual residents. |
| `aged_16_to_19_years_count` | `bigint` | Source field; count of "aged 16 to 19 years" in LSOA usual residents. |
| `aged_20_to_29_years_count` | `bigint` | Source field; count of "aged 20 to 29 years" in LSOA usual residents. |
| `aged_30_to_39_years_count` | `bigint` | Source field; count of "aged 30 to 39 years" in LSOA usual residents. |
| `aged_40_to_49_years_count` | `bigint` | Source field; count of "aged 40 to 49 years" in LSOA usual residents. |
| `aged_50_to_59_years_count` | `bigint` | Source field; count of "aged 50 to 59 years" in LSOA usual residents. |
| `aged_60_to_64_years_count` | `bigint` | Source field; count of "aged 60 to 64 years" in LSOA usual residents. |
| `aged_65_to_69_years_count` | `bigint` | Source field; count of "aged 65 to 69 years" in LSOA usual residents. |
| `aged_70_to_79_years_count` | `bigint` | Source field; count of "aged 70 to 79 years" in LSOA usual residents. |
| `aged_80_and_above_years_count` | `bigint` | Source field; count of "aged 80 and above years" in LSOA usual residents. |
| `aged_0_to_9_years_perc` | `double precision` | Source field; percentage of "aged 0 to 9 years" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_10_to_15_years_perc` | `double precision` | Source field; percentage of "aged 10 to 15 years" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_16_to_19_years_perc` | `double precision` | Source field; percentage of "aged 16 to 19 years" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_20_to_29_years_perc` | `double precision` | Source field; percentage of "aged 20 to 29 years" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_30_to_39_years_perc` | `double precision` | Source field; percentage of "aged 30 to 39 years" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_40_to_49_years_perc` | `double precision` | Source field; percentage of "aged 40 to 49 years" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_50_to_59_years_perc` | `double precision` | Source field; percentage of "aged 50 to 59 years" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_60_to_64_years_perc` | `double precision` | Source field; percentage of "aged 60 to 64 years" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_65_to_69_years_perc` | `double precision` | Source field; percentage of "aged 65 to 69 years" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_70_to_79_years_perc` | `double precision` | Source field; percentage of "aged 70 to 79 years" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_80_and_above_years_perc` | `double precision` | Source field; percentage of "aged 80 and above years" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_0_to_9_years_female_count` | `bigint` | Source field; count of "aged 0 to 9 years female" in LSOA usual residents. |
| `aged_10_to_15_years_female_count` | `bigint` | Source field; count of "aged 10 to 15 years female" in LSOA usual residents. |
| `aged_16_to_19_years_female_count` | `bigint` | Source field; count of "aged 16 to 19 years female" in LSOA usual residents. |
| `aged_20_to_29_years_female_count` | `bigint` | Source field; count of "aged 20 to 29 years female" in LSOA usual residents. |
| `aged_30_to_39_years_female_count` | `bigint` | Source field; count of "aged 30 to 39 years female" in LSOA usual residents. |
| `aged_40_to_49_years_female_count` | `bigint` | Source field; count of "aged 40 to 49 years female" in LSOA usual residents. |
| `aged_50_to_59_years_female_count` | `bigint` | Source field; count of "aged 50 to 59 years female" in LSOA usual residents. |
| `aged_60_to_64_years_female_count` | `bigint` | Source field; count of "aged 60 to 64 years female" in LSOA usual residents. |
| `aged_65_to_69_years_female_count` | `bigint` | Source field; count of "aged 65 to 69 years female" in LSOA usual residents. |
| `aged_70_to_79_years_female_count` | `bigint` | Source field; count of "aged 70 to 79 years female" in LSOA usual residents. |
| `aged_80_and_above_years_female_count` | `bigint` | Source field; count of "aged 80 and above years female" in LSOA usual residents. |
| `aged_0_to_9_years_female_perc` | `double precision` | Source field; percentage of "aged 0 to 9 years female" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_10_to_15_years_female_perc` | `double precision` | Source field; percentage of "aged 10 to 15 years female" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_16_to_19_years_female_perc` | `double precision` | Source field; percentage of "aged 16 to 19 years female" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_20_to_29_years_female_perc` | `double precision` | Source field; percentage of "aged 20 to 29 years female" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_30_to_39_years_female_perc` | `double precision` | Source field; percentage of "aged 30 to 39 years female" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_40_to_49_years_female_perc` | `double precision` | Source field; percentage of "aged 40 to 49 years female" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_50_to_59_years_female_perc` | `double precision` | Source field; percentage of "aged 50 to 59 years female" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_60_to_64_years_female_perc` | `double precision` | Source field; percentage of "aged 60 to 64 years female" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_65_to_69_years_female_perc` | `double precision` | Source field; percentage of "aged 65 to 69 years female" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_70_to_79_years_female_perc` | `double precision` | Source field; percentage of "aged 70 to 79 years female" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_80_and_above_years_female_perc` | `double precision` | Source field; percentage of "aged 80 and above years female" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_0_to_9_years_male_count` | `bigint` | Source field; count of "aged 0 to 9 years male" in LSOA usual residents. |
| `aged_10_to_15_years_male_count` | `bigint` | Source field; count of "aged 10 to 15 years male" in LSOA usual residents. |
| `aged_16_to_19_years_male_count` | `bigint` | Source field; count of "aged 16 to 19 years male" in LSOA usual residents. |
| `aged_20_to_29_years_male_count` | `bigint` | Source field; count of "aged 20 to 29 years male" in LSOA usual residents. |
| `aged_30_to_39_years_male_count` | `bigint` | Source field; count of "aged 30 to 39 years male" in LSOA usual residents. |
| `aged_40_to_49_years_male_count` | `bigint` | Source field; count of "aged 40 to 49 years male" in LSOA usual residents. |
| `aged_50_to_59_years_male_count` | `bigint` | Source field; count of "aged 50 to 59 years male" in LSOA usual residents. |
| `aged_60_to_64_years_male_count` | `bigint` | Source field; count of "aged 60 to 64 years male" in LSOA usual residents. |
| `aged_65_to_69_years_male_count` | `bigint` | Source field; count of "aged 65 to 69 years male" in LSOA usual residents. |
| `aged_70_to_79_years_male_count` | `bigint` | Source field; count of "aged 70 to 79 years male" in LSOA usual residents. |
| `aged_80_and_above_years_male_count` | `bigint` | Source field; count of "aged 80 and above years male" in LSOA usual residents. |
| `aged_0_to_9_years_male_perc` | `double precision` | Source field; percentage of "aged 0 to 9 years male" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_10_to_15_years_male_perc` | `double precision` | Source field; percentage of "aged 10 to 15 years male" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_16_to_19_years_male_perc` | `double precision` | Source field; percentage of "aged 16 to 19 years male" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_20_to_29_years_male_perc` | `double precision` | Source field; percentage of "aged 20 to 29 years male" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_30_to_39_years_male_perc` | `double precision` | Source field; percentage of "aged 30 to 39 years male" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_40_to_49_years_male_perc` | `double precision` | Source field; percentage of "aged 40 to 49 years male" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_50_to_59_years_male_perc` | `double precision` | Source field; percentage of "aged 50 to 59 years male" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_60_to_64_years_male_perc` | `double precision` | Source field; percentage of "aged 60 to 64 years male" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_65_to_69_years_male_perc` | `double precision` | Source field; percentage of "aged 65 to 69 years male" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_70_to_79_years_male_perc` | `double precision` | Source field; percentage of "aged 70 to 79 years male" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `aged_80_and_above_years_male_perc` | `double precision` | Source field; percentage of "aged 80 and above years male" in LSOA usual residents. Unit: "percent (0 to 100)". |
| `dominant_sex` | `text` | Added during an earlier Prior + Partners loading pass. Label of the modal sex group for the LSOA. |
| `dominant_age_group` | `text` | Derived during an earlier Prior + Partners loading pass; label of the modal category for this LSOA. |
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
