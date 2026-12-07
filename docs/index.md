# uk_baseline data catalogue

A guide to every layer in Prior + Partners' `uk_baseline` spatial database.

## Getting started

**What is `uk_baseline`?** A single, central store of the UK-wide spatial datasets the
practice uses across projects — administrative boundaries, demographics, environment,
economy, transport, heritage and more. Everyone works from the same maintained source,
instead of copies scattered across folders and machines.

**How to use this catalogue.** Browse by theme below, or use the search box. Every layer
has its own page with a description, a short name, its database table name, a preview map,
where the data came from (source, licence and documentation), and a table of every column
with its meaning and units.

**New to the database?** The **Staff data management handbook** explains what the geodatabase
is, how to connect QGIS, and how to use the data on a project. It is kept on the office drive
(office network or VPN): open the latest *P+P Staff data management handbook* PDF in
`G:\0_Practice\10_Data management resources\01_Manuals\InDesign\`.

**210 layers across 12 themes.**

<div class="cat-themes" markdown>

| Code | Theme | Typical contents | Layers |
|---|---|---|---:|
| **ADM** | [Administrative & Planning Boundaries](ADM/index.md) | Local authority, wards, output areas, built-up areas, postcode boundaries, planning zones, workplace zones | 22 |
| **BLT** | [Built Environment & Land Use](BLT/index.md) | Building footprints, land use classifications, planning applications, retail centres, points of interest | 6 |
| **COM** | [Community & Social Infrastructure](COM/index.md) | Sports facilities, libraries, community centres, places of worship, cultural venues | 2 |
| **DEM** | [Demographics & Socio-Economic](DEM/index.md) | Census data (age, ethnicity, religion), deprivation indices, income data, household, travel-to-work data | 55 |
| **ECN** | [Economy & Employment](ECN/index.md) | Employment by sector, business registers, economic output, unemployment rates | 29 |
| **EDU** | [Education](EDU/index.md) | Schools database, Ofsted ratings, university locations | 3 |
| **ENV** | [Environment & Natural Assets](ENV/index.md) | Protected sites, woodland, green spaces, flood zones, air quality, noise monitoring, radiation monitoring | 33 |
| **HER** | [Heritage & Historical Assets](HER/index.md) | Listed buildings, conservation areas, historic parks, archaeological sites | 12 |
| **HOU** | [Housing & Living Conditions](HOU/index.md) | House prices, housing tenure, property types, energy efficiency ratings, overcrowding metrics, rental costs | 3 |
| **HTH** | [Health & Wellbeing](HTH/index.md) | GP surgeries, hospitals, health inequalities, disease prevalence, obesity | 22 |
| **MOB** | [Transport & Mobility](MOB/index.md) | Road networks, railway lines, public transport routes, cycling infrastructure, stations, paths, trails | 15 |
| **UTL** | [Infrastructure & Utilities](UTL/index.md) | Electricity networks, gas pipelines, water infrastructure, telecoms masts, waste facilities | 8 |

</div>

!!! note "How to read a layer page"
    Each layer page shows a short description, where the data came from
    (source, documentation links, licence), the area and detail it covers, and a
    table of every column with its meaning and units — all taken verbatim from
    the database documentation.

<div class="cat-footer">
  <div><strong>About this catalogue</strong><br>
  Built from the <code>uk_baseline</code> PostGIS database — one page per layer, drawn from each layer's own documentation.</div>
  <div><strong>Contact</strong><br>
  Digital Innovation team, Prior + Partners<br>
  <a href="mailto:info@priorpartners.com">info@priorpartners.com</a></div>
  <div><strong>Version</strong><br>
  Last updated 07 December 2026<br>
  Developed by the Digital Innovation team</div>
</div>
