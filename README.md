# Fiji — OpenStreetMap places and cities

The named places and the cities of **Fiji** (FJ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 13,595 places in 2 part(s) of this repository
- 629 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **3 cities**, **22 towns** and 604 smaller settlements, 629 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Lautoka | city | -17.6046 | 177.4483 |
| Nadi | city | -17.7993 | 177.4178 |
| Suva | city | -18.1416 | 178.4422 |
| Ba | town | -17.5457 | 177.6841 |
| Korovou | town | -17.8079 | 178.5395 |
| Labasa | town | -16.4333 | 179.3665 |
| Lami | town | -18.1133 | 178.4067 |
| Lami | town | -18.1060 | 178.4026 |
| Levuka | town | -17.6807 | 178.8334 |
| Lovoni | town | -17.6891 | 178.7919 |
| Matei | town | -16.6934 | -179.8800 |
| Nabouwalu | town | -16.9952 | 178.6891 |
| Naduri | town | -16.4436 | 179.1462 |
| Nasaga | town | -17.7097 | 178.7653 |
| Nasinu | town | -18.0964 | 178.4808 |
| Nausori | town | -18.0287 | 178.5290 |
| Navua | town | -18.2266 | 178.1644 |
| Rakiraki | town | -17.3781 | 178.1531 |
| Rukuruku | town | -17.6429 | 178.7556 |
| Rukuruku | town | -17.6425 | 178.7560 |
| Savusavu | town | -16.7802 | 179.3329 |
| Sigatoka | town | -18.1382 | 177.5078 |
| Tavua Town | town | -17.4415 | 177.8636 |
| Tubou | town | -18.2366 | -178.8105 |
| Tubou | town | -18.2349 | -178.8102 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
