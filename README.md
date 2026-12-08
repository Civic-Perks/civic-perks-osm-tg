# Togo — OpenStreetMap places and cities

The named places and the cities of **Togo** (TG), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 37,117 places in 3 part(s) of this repository
- 1,891 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **9 cities**, **49 towns** and 1,833 smaller settlements, 1,891 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Atakpamé | city | 7.5321 | 1.1220 |
| Dapaong | city | 10.8596 | 0.2043 |
| Kara | city | 9.5489 | 1.1978 |
| Kpalimé | city | 6.9107 | 0.6324 |
| Lomé | city | 6.1304 | 1.2158 |
| Mango | city | 10.3570 | 0.4770 |
| Sokodé | city | 8.9834 | 1.1438 |
| Sokodé | city | 8.9930 | 1.1365 |
| Tsévié | city | 6.4231 | 1.2105 |
| Adjengré | town | 8.6613 | 1.0168 |
| Agadji | town | 7.4089 | 0.8756 |
| Amlamé | town | 7.4618 | 0.9042 |
| Amou Oblo | town | 7.3893 | 0.8689 |
| Anié | town | 7.7594 | 1.1965 |
| Aného | town | 6.2289 | 1.5938 |
| Badou | town | 7.5833 | 0.6074 |
| Bassar | town | 9.2620 | 0.7790 |
| Blitta | town | 8.3438 | 1.0104 |
| Blitta-Gare | town | 8.3242 | 0.9775 |
| Bombouaka | town | 10.7030 | 0.2099 |
| Cinkassé | town | 11.1011 | 0.0157 |
| Datoudjena | town | 10.8934 | 0.0194 |
| Ezimé | town | 7.4882 | 0.9378 |
| Gando Namoni | town | 10.3316 | 0.7473 |
| Gboto Koissidamé | town | 6.6795 | 1.4825 |
| Gouloungoussi | town | 11.1177 | -0.1038 |
| Guérin-Kouka | town | 9.6885 | 0.6108 |
| Kabou | town | 9.4560 | 0.8120 |
| Kambolé | town | 8.7446 | 1.5921 |
| Kanté | town | 9.9559 | 1.0436 |
| Kologon | town | 6.8080 | 0.9167 |
| Konohoué | town | 7.3139 | 1.5947 |
| Korbongou | town | 10.9141 | 0.3114 |
| Koussountou | town | 8.8356 | 1.5159 |
| Kouvé | town | 6.6641 | 1.4147 |
| Kpohe Edrokope | town | 6.6227 | 0.7553 |
| Kpété Béna | town | 7.4413 | 0.6042 |
| Mandouri | town | 10.8500 | 0.8178 |
| Mantche | town | 10.3422 | 0.3418 |
| Moritan | town | 8.1048 | 1.3497 |
| Naki-Ouest | town | 10.9057 | 0.0947 |
| Namon | town | 9.7279 | 0.8097 |
| Nano | town | 10.7021 | 0.1094 |
| Niamtougou | town | 9.7663 | 1.1084 |
| Notsé | town | 6.9480 | 1.1703 |
| Nyamassila | town | 7.9882 | 1.1922 |
| Pagala Gare | town | 8.1787 | 0.9773 |
| Shia | town | 6.7913 | 0.5657 |
| Sokou Kpodzi | town | 7.3632 | 0.8010 |
| Sotouboua | town | 8.5619 | 0.9759 |
| Tabligbo | town | 6.5910 | 1.4998 |
| Tado | town | 7.1440 | 1.5902 |
| Takpamba | town | 9.9696 | 0.5751 |
| Tchamba | town | 9.0267 | 1.4165 |
| Togoville | town | 6.2345 | 1.4799 |
| Tohoun | town | 7.0226 | 1.6159 |
| Tomegbé | town | 7.5091 | 0.6043 |
| Vogan | town | 6.3350 | 1.5297 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
