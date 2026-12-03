# Office for National Statistics (ONS) counties and unitary authorities of the United Kingdom, full resolution to the extent of the realm, December 2025

<p class="layer-short">County and Unitary Authority Boundary 2025</p>

`adm_ons_counties_unitary_authorities_dec2025`<button class="md-clipboard md-icon" data-clipboard-text="adm_ons_counties_unitary_authorities_dec2025" title="Copy table name" aria-label="Copy table name" data-search-exclude></button>
{: .layer-table }

<img src="../../maps/adm_ons_counties_unitary_authorities_dec2025.png" alt="Styling preview of adm_ons_counties_unitary_authorities_dec2025" loading="lazy" class="layer-map layer-map--day"><img src="../../maps/night/adm_ons_counties_unitary_authorities_dec2025.png" alt="Styling preview of adm_ons_counties_unitary_authorities_dec2025" loading="lazy" class="layer-map layer-map--night">

**SOURCE**
{: .sec-label }

- Office for National Statistics (ONS), Open Geography Portal. Counties and Unitary Authorities (December 2025) Boundaries UK BFE, loaded as published.
- File Counties_and_Unitary_Authorities_December_2025_Boundaries_UK_BFE_-1514911382711802476.gpkg (114,319,360 bytes), layer CTYUA_DEC_2025_UK_BFE.

**DOCUMENTATION**
{: .sec-label }

- Counties and Unitary Authorities (December 2025) UK BFE : https://open-geography-portalx-ons.hub.arcgis.com/datasets/ons::counties-and-unitary-authorities-december-2025-boundaries-uk-bfe
- ONS administrative geography, England                  : https://www.ons.gov.uk/methodology/geography/ukgeographies/administrativegeography/england
- ONS administrative geography, Wales                    : https://www.ons.gov.uk/methodology/geography/ukgeographies/administrativegeography/wales
- ONS administrative geography, Scotland                 : https://www.ons.gov.uk/methodology/geography/ukgeographies/administrativegeography/scotland
- ONS administrative geography, Northern Ireland         : https://www.ons.gov.uk/methodology/geography/ukgeographies/administrativegeography/northernireland
- ONS geography licences                                 : https://www.ons.gov.uk/methodology/geography/licences

**DEFINITIONS**
{: .sec-label }

- "This file contains the digital vector boundaries for Counties and Unitary Authorities, in the United Kingdom, as at December 2025." (ONS Open Geography Portal)
- "(BFE) Full resolution - extent of the realm (usually this is the Mean Low Water mark but in some cases boundaries extend beyond this to include offshore islands)." (ONS Open Geography Portal)
- "The main feature of this change was the introduction of Unitary Authorities (UAs): single-tier administrations with responsibility for all areas of local government." (ONS administrative geography page, England)
- "In 1986 the metropolitan county councils were abolished, although the county areas are still recognised, especially for statistical purposes." (ONS administrative geography page, England)
- "There are 32 London boroughs with a status similar to metropolitan districts, and also the City of London, which is a City Corporation and has a number of additional roles." (ONS administrative geography page, England)
- "Wales is subdivided into 22 unitary authorities, which in turn are divided into electoral wards and communities." (ONS administrative geography page, Wales)
- "Since April 1996, Scotland has been divided into 32 council areas, whose councils are unitary administrations with responsibility for all areas of local government." (ONS administrative geography page, Scotland)
- "The LGDs are unitary administrations responsible for all areas of local government, but their remit is more limited than that of local authority districts (LAD) in the rest of the UK." (ONS administrative geography page, Northern Ireland)

**SCOPE**
{: .sec-label }

- United Kingdom. 218 rows, one per area: in England 21 counties (codes E10), 63 unitary authorities (E06), 36 metropolitan districts (E08) and 33 London boroughs including the City of London (E09); 22 unitary authorities in Wales (W06); 32 council areas in Scotland (S12); 11 local government districts in Northern Ireland (N09).
- The codes and names are the 2025 set: all 218 equal the ONS names and codes list for April 2025.

**CRS**
{: .sec-label }

- EPSG:27700 (British National Grid), as supplied in the GeoPackage. No reprojection.

**LICENCE**
{: .sec-label }

- Open Government Licence v3.0. Attribution required by ONS for digital boundary products: Source: Office for National Statistics licensed under the Open Government Licence v.3.0. Contains OS data © Crown copyright and database right 2025.

**DATA QUALITY CAVEATS**
{: .sec-label }

- ctyua25nmw holds Welsh-language names on the 22 Welsh rows only; on the other 196 rows ONS supplies a single space, not an empty value.
- In Scotland and Northern Ireland the code is the same as the district code, so those 43 rows join directly to adm_ons_lad_boundary_may2025.
- 215 of the 218 areas have the same area as their May 2025 districts. Around Morecambe Bay the December 2025 line differs: about 3,138 ha of the bay lies in Lancashire on the May 2025 district boundary but outside it here, and Westmorland and Furness is about 2,280 ha larger.

**LOADED INTO uk_baseline**
{: .sec-label }

- Loaded by PNC, 3 December 2026.


## Columns

| Column | Type | Description / unit |
|---|---|---|
| `gid` | `integer` |  |
| `ctyua25cd` | `character varying` | Source field `CTYUA25CD`: county (E10), unitary authority (E06, W06), metropolitan district (E08), London borough (E09), Scottish council area (S12) or Northern Irish local government district (N09) code, 2025 code set. |
| `ctyua25nm` | `character varying` | Source field `CTYUA25NM`: name of the county or unitary authority. |
| `ctyua25nmw` | `character varying` | Source field `CTYUA25NMW`; ONS publishes no definition for it with the file. Welsh-language names on the 22 Welsh rows; a single space on the other rows, as published. |
| `bng_e` | `integer` | Source field `BNG_E`; ONS publishes no definition for it with the file. Measured: with bng_n it gives a point inside the area, not its centroid. |
| `bng_n` | `integer` | Source field `BNG_N`; ONS publishes no definition for it with the file. Measured: with bng_e it gives a point inside the area, not its centroid. |
| `long` | `real` | Source field `LONG`; ONS publishes no definition for it with the file. |
| `lat` | `real` | Source field `LAT`; ONS publishes no definition for it with the file. |
| `globalid` | `character varying` | Source field `GlobalID`, typed by the ONS ArcGIS service as a GlobalID field; ONS publishes no definition for it with the file. |
| `geom` | `geometry(MultiPolygon,27700)` | Geometry as supplied in the ONS GeoPackage, MultiPolygon in EPSG:27700, full resolution to the extent of the realm (usually the Mean Low Water mark). |
