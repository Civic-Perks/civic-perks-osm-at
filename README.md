# Austria — OpenStreetMap places and cities

The named places and the cities of **Austria** (AT), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 244,434 places in 22 part(s) of this repository
- 52,558 cities, towns, villages and hamlets in 5 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **6 cities**, **224 towns** and 52,328 smaller settlements, 52,558 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Graz | city | 47.0709 | 15.4383 |
| Innsbruck | city | 47.2654 | 11.3928 |
| Klagenfurt | city | 46.6239 | 14.3076 |
| Linz | city | 48.3059 | 14.2862 |
| Salzburg | city | 47.7981 | 13.0465 |
| Wien | city | 48.2084 | 16.3725 |
| Alland | town | 48.0586 | 16.0786 |
| Altheim | town | 48.2500 | 13.2320 |
| Althofen | town | 46.8714 | 14.4699 |
| Amstetten | town | 48.1203 | 14.8752 |
| Ansfelden | town | 48.2091 | 14.2893 |
| Arnoldstein | town | 46.5487 | 13.7071 |
| Attnang-Puchheim | town | 48.0115 | 13.7211 |
| Bad Aussee | town | 47.6095 | 13.7836 |
| Bad Bleiberg | town | 46.6246 | 13.6872 |
| Bad Eisenkappel/Železna Kapla | town | 46.4868 | 14.5932 |
| Bad Hall | town | 48.0348 | 14.2091 |
| Bad Hofgastein | town | 47.1703 | 13.1061 |
| Bad Ischl | town | 47.7115 | 13.6239 |
| Bad Leonfelden | town | 48.5226 | 14.2931 |
| Bad Radkersburg | town | 46.6881 | 15.9880 |
| Bad Sankt Leonhard im Lavanttal | town | 46.9646 | 14.7888 |
| Bad Vöslau | town | 47.9656 | 16.2148 |
| Baden | town | 48.0077 | 16.2344 |
| Berndorf | town | 47.9456 | 16.1094 |
| Bischofshofen | town | 47.4168 | 13.2171 |
| Bleiburg/Pliberk | town | 46.5901 | 14.7990 |
| Bludenz | town | 47.1530 | 9.8219 |
| Braunau am Inn | town | 48.2534 | 13.0398 |
| Bregenz | town | 47.5026 | 9.7473 |
| Brixlegg | town | 47.4302 | 11.8772 |
| Bruck an der Leitha | town | 48.0255 | 16.7790 |
| Bruck an der Mur | town | 47.4122 | 15.2722 |
| Burghausen | town | 48.1589 | 12.8329 |
| Bärnbach | town | 47.0726 | 15.1263 |
| Deutsch-Wagram | town | 48.2960 | 16.5569 |
| Deutschlandsberg | town | 46.8146 | 15.2138 |
| Dornbirn | town | 47.4136 | 9.7424 |
| Drosendorf | town | 48.8684 | 15.6197 |
| Ebreichsdorf | town | 47.9626 | 16.4024 |
| Eferding | town | 48.3083 | 14.0204 |
| Eggenburg | town | 48.6432 | 15.8163 |
| Ehrwald | town | 47.3987 | 10.9205 |
| Eisenerz | town | 47.5421 | 14.8857 |
| Eisenstadt | town | 47.8455 | 16.5249 |
| Enns | town | 48.2141 | 14.4794 |
| Ernstbrunn | town | 48.5282 | 16.3628 |
| Fehring | town | 46.9361 | 16.0104 |
| Feistritz an der Drau | town | 46.7038 | 13.6614 |
| Feldbach | town | 46.9528 | 15.8886 |
| Feldkirch | town | 47.2376 | 9.5982 |
| Feldkirchen | town | 46.7229 | 14.0965 |
| Ferlach | town | 46.5265 | 14.3006 |
| Finkenstein | town | 46.5659 | 13.8714 |
| Fischamend | town | 48.1186 | 16.6113 |
| Frauenkirchen | town | 47.8377 | 16.9241 |
| Freistadt | town | 48.5113 | 14.5048 |
| Friesach | town | 46.9521 | 14.4052 |
| Frohnleiten | town | 47.2715 | 15.3260 |
| Fürstenfeld | town | 47.0500 | 16.0817 |

The other 170 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
