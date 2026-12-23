# Austria — OpenStreetMap places and cities

The named places and the cities of **Austria** (AT), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 1,119,292 places in 87 part(s) of this repository
- 52,576 cities, towns, villages and hamlets in 5 file(s) under `cities/`
- 119,762 transport stops and 12,613 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **6 cities**, **224 towns** and 52,346 smaller settlements, 52,576 rows in all:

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
| Gallneukirchen | town | 48.3531 | 14.4164 |
| Gars am Kamp | town | 48.5951 | 15.6595 |
| Geras | town | 48.7975 | 15.6725 |
| Gföhl | town | 48.5167 | 15.4905 |
| Gleisdorf | town | 47.1054 | 15.7098 |
| Gloggnitz | town | 47.6758 | 15.9374 |
| Gmunden | town | 47.9186 | 13.8003 |
| Gmünd | town | 46.9066 | 13.5360 |
| Gmünd | town | 48.7729 | 14.9862 |
| Greifenburg | town | 46.7506 | 13.1804 |
| Grein | town | 48.2272 | 14.8552 |
| Grieskirchen | town | 48.2350 | 13.8262 |
| Groß Gerungs | town | 48.5731 | 14.9571 |
| Groß-Enzersdorf | town | 48.2018 | 16.5520 |
| Gurk | town | 46.8751 | 14.2898 |
| Gänserndorf | town | 48.3404 | 16.7187 |
| Götzis | town | 47.3351 | 9.6440 |
| Güssing | town | 47.0588 | 16.3243 |
| Haag | town | 48.1119 | 14.5661 |
| Hainburg an der Donau | town | 48.1466 | 16.9423 |
| Hainfeld | town | 48.0348 | 15.7712 |
| Hall in Tirol | town | 47.2817 | 11.5075 |
| Hallein | town | 47.6822 | 13.0956 |
| Hartberg | town | 47.2809 | 15.9692 |
| Heidenreichstein | town | 48.8658 | 15.1230 |
| Hermagor | town | 46.6268 | 13.3702 |
| Herzogenburg | town | 48.2843 | 15.6946 |
| Hohenems | town | 47.3640 | 9.6893 |
| Hollabrunn | town | 48.5625 | 16.0798 |
| Hopfgarten im Brixental | town | 47.4505 | 12.1559 |
| Horn | town | 48.6637 | 15.6563 |
| Imst | town | 47.2381 | 10.7407 |
| Jenbach | town | 47.3915 | 11.7717 |
| Jennersdorf | town | 46.9372 | 16.1413 |
| Judenburg | town | 47.1694 | 14.6601 |
| Kapfenberg | town | 47.4406 | 15.2902 |
| Kindberg | town | 47.5050 | 15.4499 |
| Kirchdorf an der Krems | town | 47.9052 | 14.1244 |
| Kitzbühel | town | 47.4464 | 12.3911 |
| Klosterneuburg | town | 48.3050 | 16.3238 |
| Knittelfeld | town | 47.2147 | 14.8297 |
| Korneuburg | town | 48.3441 | 16.3334 |
| Krems an der Donau | town | 48.4108 | 15.6004 |
| Kufstein | town | 47.5830 | 12.1692 |
| Köflach | town | 47.0645 | 15.0850 |
| Kötschach | town | 46.6785 | 13.0044 |
| Laa an der Thaya | town | 48.7210 | 16.3853 |
| Laakirchen | town | 47.9826 | 13.8225 |
| Landeck | town | 47.1424 | 10.5705 |
| Langenlois | town | 48.4726 | 15.6763 |
| Lauterach | town | 47.4747 | 9.7313 |
| Leibnitz | town | 46.7805 | 15.5407 |
| Leoben | town | 47.3805 | 15.0948 |
| Leonding | town | 48.2793 | 14.2487 |
| Lienz | town | 46.8299 | 12.7681 |
| Liezen | town | 47.5677 | 14.2421 |
| Lilienfeld | town | 48.0150 | 15.5966 |
| Litschau | town | 48.9443 | 15.0453 |
| Loosdorf | town | 48.2004 | 15.4020 |
| Lustenau | town | 47.4276 | 9.6599 |
| Maissau | town | 48.5707 | 15.8259 |
| Mank | town | 48.1111 | 15.3410 |
| Mannersdorf am Leithagebirge | town | 47.9745 | 16.6038 |
| Marchegg | town | 48.2779 | 16.9098 |
| Marchtrenk | town | 48.1908 | 14.1118 |
| Mariazell | town | 47.7717 | 15.3175 |
| Matrei in Osttirol | town | 47.0011 | 12.5388 |
| Mattersburg | town | 47.7368 | 16.3981 |
| Mattighofen | town | 48.1031 | 13.1503 |
| Mayrhofen | town | 47.1671 | 11.8642 |
| Melk | town | 48.2272 | 15.3370 |
| Millstatt | town | 46.8051 | 13.5715 |
| Mistelbach | town | 48.5695 | 16.5720 |
| Mittersill | town | 47.2815 | 12.4837 |
| Murau | town | 47.1123 | 14.1691 |
| Mureck | town | 46.7077 | 15.7695 |
| Mödling | town | 48.0856 | 16.2833 |
| Mürzzuschlag | town | 47.6054 | 15.6724 |
| Neufeld an der Leitha | town | 47.8678 | 16.3764 |
| Neulengbach | town | 48.1970 | 15.9071 |
| Neumarkt am Wallersee | town | 47.9450 | 13.2253 |
| Neunkirchen | town | 47.7221 | 16.0816 |
| Neusiedl am See | town | 47.9492 | 16.8425 |
| Oberndorf bei Salzburg | town | 47.9399 | 12.9461 |
| Oberpullendorf/Felsőpulya | town | 47.5013 | 16.5055 |
| Obervellach | town | 46.9328 | 13.2020 |
| Oberwart/Felsőőr | town | 47.2861 | 16.2124 |
| Orth an der Donau | town | 48.1487 | 16.7017 |
| Perg | town | 48.2501 | 14.6338 |
| Pernitz | town | 47.8972 | 15.9626 |
| Peuerbach | town | 48.3439 | 13.7710 |
| Pinkafeld | town | 47.3725 | 16.1234 |
| Poysdorf | town | 48.6679 | 16.6292 |
| Pregarten | town | 48.3550 | 14.5308 |
| Pressbaum | town | 48.1792 | 16.0771 |
| Puchberg am Schneeberg | town | 47.7896 | 15.9124 |
| Pulkau | town | 48.7049 | 15.8610 |
| Purbach am Neusiedler See | town | 47.9134 | 16.6958 |
| Purgstall | town | 48.0577 | 15.1352 |
| Purkersdorf | town | 48.2077 | 16.1772 |
| Pöchlarn | town | 48.2120 | 15.2120 |
| Pöllau | town | 47.3029 | 15.8340 |
| Pörtschach | town | 46.6360 | 14.1448 |
| Raabs an der Thaya | town | 48.8474 | 15.4934 |
| Radenthein | town | 46.8008 | 13.7107 |
| Radstadt | town | 47.3847 | 13.4628 |
| Rankweil | town | 47.2704 | 9.6427 |
| Rattenberg | town | 47.4399 | 11.8941 |
| Retz | town | 48.7570 | 15.9511 |
| Reutte | town | 47.4891 | 10.7188 |
| Ried im Innkreis | town | 48.2086 | 13.4884 |
| Rohrbach | town | 48.5723 | 13.9908 |
| Rottenmann | town | 47.5242 | 14.3586 |
| Rust | town | 47.8004 | 16.6749 |
| Saalfelden am Steinernen Meer | town | 47.4266 | 12.8481 |
| Sankt Andrä | town | 46.7661 | 14.8236 |
| Sankt Johann im Pongau | town | 47.3479 | 13.2025 |
| Sankt Veit an der Glan | town | 46.7673 | 14.3577 |
| Scheibbs | town | 48.0054 | 15.1675 |
| Schladming | town | 47.3940 | 13.6868 |
| Schrems | town | 48.7934 | 15.0690 |
| Schwanenstadt | town | 48.0545 | 13.7749 |
| Schwaz | town | 47.3449 | 11.7084 |
| Schwechat | town | 48.1397 | 16.4780 |
| Schärding | town | 48.4570 | 13.4318 |
| Seeboden | town | 46.8191 | 13.5186 |
| Seekirchen am Wallersee | town | 47.8942 | 13.1261 |
| Sillian | town | 46.7473 | 12.4180 |
| Spittal an der Drau | town | 46.7982 | 13.4963 |
| St. Johann in Tirol | town | 47.5224 | 12.4287 |
| St. Pölten | town | 48.2044 | 15.6229 |
| St. Valentin | town | 48.1746 | 14.5320 |
| Steyr | town | 48.0390 | 14.4191 |
| Steyregg | town | 48.2858 | 14.3722 |
| Stockerau | town | 48.3846 | 16.2076 |
| Strasshof an der Nordbahn | town | 48.3190 | 16.6429 |
| Straßburg | town | 46.8955 | 14.3314 |
| Sölden | town | 46.9666 | 11.0073 |
| Tamsweg | town | 47.1261 | 13.8104 |
| Telfs | town | 47.3047 | 11.0715 |
| Ternitz | town | 47.7066 | 16.0195 |
| Traiskirchen | town | 48.0139 | 16.2952 |
| Traismauer | town | 48.3499 | 15.7442 |
| Traun | town | 48.2214 | 14.2368 |
| Trofaiach | town | 47.4251 | 15.0066 |
| Tulln an der Donau | town | 48.3312 | 16.0518 |
| Velden | town | 46.6152 | 14.0451 |
| Villach | town | 46.6167 | 13.8500 |
| Vils | town | 47.5493 | 10.6305 |
| Voitsberg | town | 47.0505 | 15.1475 |
| Vöcklabruck | town | 48.0079 | 13.6460 |
| Völkermarkt | town | 46.6604 | 14.6341 |
| Waidhofen an der Thaya | town | 48.8146 | 15.2845 |
| Waidhofen an der Ybbs | town | 47.9610 | 14.7747 |
| Wattens | town | 47.2936 | 11.5907 |
| Weitra | town | 48.7008 | 14.8941 |
| Weiz | town | 47.2174 | 15.6222 |
| Wels | town | 48.1566 | 14.0244 |
| Wiener Neustadt | town | 47.8132 | 16.2441 |
| Wieselburg | town | 48.1299 | 15.1377 |
| Wilhelmsburg | town | 48.1051 | 15.6058 |
| Wolfsberg | town | 46.8391 | 14.8452 |
| Wolkersdorf im Weinviertel | town | 48.3830 | 16.5181 |
| Wörgl | town | 47.4873 | 12.0638 |
| Ybbs an der Donau | town | 48.1772 | 15.0853 |
| Zell am See | town | 47.3240 | 12.7963 |
| Zell am Ziller | town | 47.2336 | 11.8820 |
| Zeltweg | town | 47.1912 | 14.7549 |
| Zistersdorf | town | 48.5448 | 16.7621 |
| Zwettl | town | 48.6053 | 15.1682 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
