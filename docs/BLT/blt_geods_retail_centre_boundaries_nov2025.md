# GeoDS Retail Centre Boundaries, United Kingdom, version 4.0, November 2025

<p class="layer-short">Retail Centre Boundary 2025</p>

`blt_geods_retail_centre_boundaries_nov2025`<button class="md-clipboard md-icon" data-clipboard-text="blt_geods_retail_centre_boundaries_nov2025" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/blt_geods_retail_centre_boundaries_nov2025.png" alt="Styling preview of blt_geods_retail_centre_boundaries_nov2025" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/blt_geods_retail_centre_boundaries_nov2025.png" alt="Styling preview of blt_geods_retail_centre_boundaries_nov2025" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Geographic Data Service (GeoDS), Retail Centre Boundaries version 4.0, by Owen Goodwin and Alex Singleton.
- GeoDS is a Smart Data Research UK investment based at UCL, the University of Liverpool, the University of Oxford and the University of Edinburgh.
- File retailcentre_bounds_uk.gpkg (11,980,800 bytes), layer retailcentre_bounds_uk, loaded as published apart from the reprojection below.
- Built mainly from Foursquare Open Source Places, with land use from OpenStreetMap; place names from Ordnance Survey (OS) Open Names (GeoDS dataset page).

**DOCUMENTATION**
{: .sec-label }

- GeoDS dataset page, version 4.0 : https://data.geods.ac.uk/dataset/retail-centre-boundaries
- GeoDS 2022 edition              : https://data.geods.ac.uk/dataset/retail-centre-boundaries-and-open-indicators

**DEFINITIONS**
{: .sec-label }

- "The Retail Centre Boundaries are part of an openly available suite of data products representing the location, extent and function of retail agglomeration areas across the UK." (GeoDS dataset page)
- "Retail centres, or agglomerations, are identified based on the clustering and connectivity patterns of individual retail units over space." (GeoDS dataset page)
- "Boundaries are delineated using openly available, geocoded retail-specific unit locations and land use." (GeoDS dataset page)
- "A hierarchical classification based on retail count, density and ranking within the respective local area identifies the prominence of each retail centre and captures variation between regional centres, market towns, small local centres, shopping centres and retail outlets, among 11 classification tiers." (GeoDS dataset page)
- "Large city centres are now split into recognisable subcentres, separating, for example, a prime shopping core from a neighbouring entertainment quarter." (GeoDS dataset page)

**SCOPE**
{: .sec-label }

- United Kingdom. 15,060 rows representing 9,623 retail centres: England 8,116, Scotland 811, Wales 459, Northern Ireland 237.
- Centres in England and Wales are split by Middle Layer Super Output Area (MSOA) 2021: 13,797 pieces from 8,575 centres, plus 215 remainder rows outside every MSOA. The 1,048 centres in Scotland and Northern Ireland are kept whole.
- Classification (centres): Small Local Centre 6,883, Small Retail Park 864, Local Centre 448, District Centre 332, Large Retail Park 308, Town Centre 274, Market Town 219, Major Town Centre 144, Regional Centre 104, Large Shopping Centre 44, Small Shopping Centre 3.

**CRS**
{: .sec-label }

- EPSG:27700 (British National Grid), reprojected on load from EPSG:4326 (WGS 84) as supplied in the GeoPackage.
- The transformation is the seven-parameter Helmert OSGB36 to WGS 84 (6), stated accuracy 2 m, because the Ordnance Survey OSTN15 grid is not installed. Northern Ireland lies outside that transformation's stated area of use.

**LICENCE**
{: .sec-label }

- UK Open Government Licence (OGL), as stated by GeoDS.
- Attribution as published by GeoDS: The data for this research have been provided by the Geographic Data Service (geods.ac.uk), a Smart Data Research UK Investment: ES/Z504464/1. This product contains data derived from Foursquare Open Source Places (Foursquare, licensed under the Apache License 2.0) and OpenStreetMap (OpenStreetMap contributors, licensed under ODbL 1.0).
- ODbL is the Open Data Commons Open Database Licence.

**DATA QUALITY CAVEATS**
{: .sec-label }

- The row count counts split pieces, not centres: 15,060 rows represent 9,623 centres, measured 15 December 2026. 3,946 centres span more than one MSOA, up to 12 pieces (Hackney). `source_fid` and rc_id identify the centre.
- h3_count, retail_n and area_km2 are whole-centre figures as GeoDS publishes them, repeated on every piece of a centre. Summing them across rows counts a centre once per piece: area_km2 totals 1,117.2 sq km across the rows against 530.2 sq km for the 9,623 centres.
- msoa21cd is NULL on 1,263 rows: the 1,048 centres in Scotland and Northern Ireland, where no MSOA geography exists, and 215 remainder pieces of English and Welsh centres lying outside every 2021 MSOA, beyond the coastline the MSOA boundaries are clipped to.
- 8 of those remainder pieces lie beyond every district boundary, so all their geography columns are NULL; Local Authority District 2025 is NULL on 1,056 rows in all (the 1,048 Scotland and Northern Ireland centres and these 8).
- rc_id does not match the 2022 edition (blt_geods_retail_centre_2022), whose identifiers are text such as RC_EW_2423. GeoDS publishes a 2022 to 2025 lookup file; it is not loaded here.
- source_fid is the GeoPackage feature id of the centre, not rc_id: rc_id runs from 1 to 9,624 with 218 absent, so the two differ from 218 onwards. gid is a fresh row id given at the split. Join on rc_id.
- Large city centres are split into subcentres, each its own centre: central London alone has Mayfair, Soho, Marylebone, Spitalfields, Shoreditch and London as separate Regional Centres.
- 397 centres repeat another centre's name with a numbered ending (" - 1" to " - 3"), across 362 names: separate centres that share a place name.
- area_km2 is the figure GeoDS publishes for the whole centre. Before the split it equalled the centre's polygon area in British National Grid to within 0.001%.
- 207 rows carry a district but no Middle Layer Super Output Area: they lie outside every 2021 MSOA but inside a district, so the district was assigned from the feature's representative point while the MSOA columns stay NULL.
- County and Spatial Development Strategy columns are England and Wales only; rows elsewhere carry no county or SDS. Wales and the Isles of Scilly carry a county but no SDS. Rows with no Local Authority District code are NULL in all four columns.

**ENRICHMENT**
{: .sec-label }

- `sds_name` / `sds_group` — Spatial Development Strategy area and devolution status, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy, joined at load on the row's Local Authority District 2025 code via uk.ref_lad25_ctyua25_sds_lu_jul2026.

**NOT IN THIS DATASET**
{: .sec-label }

- Mastercard's Geographic Insights spend, transaction and average-spend indices for these centres: GeoDS publishes them as Secure data, available only inside its Trusted Research Environment, so they are not held here.
- GeoDS's companion files for this release (retail centres and classification table, H3 cell lookup, 2022 to 2025 lookup, subcentre split stability scores) are not loaded.

**LOADED INTO uk_baseline**
{: .sec-label }

- Loaded by PNC, 15 December 2026.

MSOA SPLIT (added 15 December 2026)

- Geometry split to one row per (source feature x MSOA 2021). Each row carries that MSOA's msoa21cd / msoa21nm / msoa21hclnm and best-fit lad22 / lad25. The source feature's original primary key is preserved as `source_fid`; `gid` is a fresh surrogate primary key.
- Geometry outside every MSOA (beyond the coastline, or in Scotland and Northern Ireland) is retained as rows with NULL MSOA columns, so the layer holds the complete source geometry: 100.000% conserved, measured 15 December 2026.
- Numeric values are copied onto each piece, never recomputed or apportioned (data manager's ruling, 15 December 2026). The pre-split layer is kept as uk.blt_geods_retail_centre_boundaries_nov2025__preswap_dec15.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `source_fid` | `integer` | GeoPackage feature id of the centre: the primary key of the pre-split layer uk.blt_geods_retail_centre_boundaries_nov2025__preswap_dec15 (non-unique here: a centre spanning N MSOAs has N rows). |
| `rc_name` | `character varying` | Source field `RC_Name`: "A unique name for the retail centre. Typically takes the form of Local Name (Optional Town/City Name); Local Authority (Region; Country)." |
| `classification` | `character varying` | Source field `Classification`: "A size and setting based simple classification." One of 11 classes, from Regional Centre to Small Shopping Centre. |
| `country` | `character varying` | Source field `Country`: "The country containing the retail centre." England, Scotland, Wales or Northern Ireland. |
| `region_nm` | `character varying` | Source field `Region_NM`: "The region containing the retail centre." The English region; the country name for Scotland, Wales and Northern Ireland. |
| `h3_count` | `bigint` | Source field `H3_count`: "Number of contiguous H3 cells occupied by the retail centre." GeoDS states no H3 resolution for this count. Whole-centre figure, repeated on every piece of the centre: do not sum it across rows. |
| `retail_n` | `bigint` | Source field `Retail_N`: "Number of retail units in the retail centre." Unit: retail units, 1 to 3,798. Whole-centre figure, repeated on every piece of the centre: do not sum it across rows. |
| `area_km2` | `double precision` | Source field `Area_km2`: "Area of the retail centre in square kilometres." Unit: "square kilometres". Whole-centre figure, repeated on every piece of the centre: it is not the area of this piece. |
| `rc_id` | `integer` | Source field `RC_ID`: "A unique ID for the retail centre." Integer 1 to 9,624, 218 absent; not the identifier of the 2022 edition. Repeats across the pieces of one centre. |
| `msoa21cd` | `character varying` | Middle Layer Super Output Area (MSOA) 2021 code of this piece. Open Government Licence v3.0. |
| `msoa21nm` | `character varying` | Official ONS MSOA 2021 name of this piece. Open Government Licence v3.0. |
| `msoa21hclnm` | `text` | House of Commons Library readable MSOA name of this piece. Open Parliament Licence. |
| `lad22cd` | `text` | Local Authority District 2022 code (2021 LAD geography, anchored to the MSOA 2021 name scoping), best-fit from this piece's msoa21cd. Open Government Licence v3.0. |
| `lad22nm` | `text` | Local Authority District 2022 name (2021 LAD geography), best-fit from this piece's msoa21cd. Open Government Licence v3.0. |
| `lad25cd` | `text` | Local Authority District 2025 code (current administering authority), best-fit from this piece's msoa21cd. Open Government Licence v3.0. Rows lying outside every 2021 MSOA were assigned at load from the feature's representative point located in uk_baseline.adm_ons_lad_boundary_may2025. |
| `lad25nm` | `text` | Local Authority District 2025 name (current administering authority), best-fit from this piece's msoa21cd. Open Government Licence v3.0. Rows lying outside every 2021 MSOA were assigned at load from the feature's representative point located in uk_baseline.adm_ons_lad_boundary_may2025. |
| `geom` | `geometry(MultiPolygon,27700)` | Geometry as supplied in the GeoDS GeoPackage, reprojected on load from EPSG:4326 to EPSG:27700 (British National Grid) by the seven-parameter Helmert, stated accuracy 2 m; cut at MSOA 2021 boundaries on 15 December 2026, so each row is one piece of a centre (MultiPolygon). |
| `gid` | `bigint` | Row id of this piece, given at the MSOA split on 15 December 2026. Not the GeoDS retail centre id: see rc_id; the GeoPackage feature id is source_fid. |
| `ctyua25cd` | `text` | County or unitary authority code at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `ctyua25nm` | `text` | County or unitary authority name at 1 April 2025. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_name` | `text` | Spatial Development Strategy (SDS) area, a Prior + Partners categorisation over Ministry of Housing, Communities and Local Government (MHCLG) English devolution policy. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
| `sds_group` | `text` | Devolution status of the Spatial Development Strategy area: Existing Devolution Footprints, Devolution Priority Programme, Other Proposed Geographies or Remaining Areas. Joined at load via uk.ref_lad25_ctyua25_sds_lu_jul2026 on the row's Local Authority District 2025 code. Open Government Licence v3.0. |
