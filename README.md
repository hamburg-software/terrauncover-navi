# TerraUncover Offline Nebel-Navi Daten (`terrauncover-navi`)

Dieses Repository stellt vorgebaute, kompakte Offline-Wegegraphen (`NAVG` v1) für das 100 % offline laufende **Nebel-Navi** in TerraUncover bereit – getrennt nach Profilen für **Fußwege (`foot`)** und **Fahrrad (`bicycle`)**.

- **Abdeckung:** Vollständiger DACH-Raum (**Deutschland**, **Österreich**, **Schweiz**) – **85 Regionen** (**170 Dateien**, je `foot` + `bicycle`)
- **OSM-Datenstand (Geofabrik):** `2026-12-22` (erzeugt am `2026-12-23`)
- **Gesamtgröße:** **1.531,05 MiB** komprimiert (2.583,80 MiB unkomprimiert); jede Einzeldatei liegt unter dem App-Limit von **20 MiB** (max. 18,81 MiB)

---

## Download-URL-Schema (jsDelivr)

Die Dateien werden über jsDelivr direkt aus dem Branch `main` ausgeliefert:

- **Katalog (`index.json`):**
  ```text
  https://cdn.jsdelivr.net/gh/hamburg-software/terrauncover-navi@main/index.json
  ```
- **Regions-Graph (`<file>` aus `index.json`):**
  ```text
  https://cdn.jsdelivr.net/gh/hamburg-software/terrauncover-navi@main/<file>
  ```

Beispiele:
- `https://cdn.jsdelivr.net/gh/hamburg-software/terrauncover-navi@main/de-hh-foot.bin.gz`
- `https://cdn.jsdelivr.net/gh/hamburg-software/terrauncover-navi@main/de-hh-bicycle.bin.gz`
- `https://cdn.jsdelivr.net/gh/hamburg-software/terrauncover-navi@main/at-9-foot.bin.gz`
- `https://cdn.jsdelivr.net/gh/hamburg-software/terrauncover-navi@main/ch-zh-bicycle.bin.gz`

Fallback (GitHub Raw): `https://raw.githubusercontent.com/hamburg-software/terrauncover-navi/main/<file>`

---

## Datenquelle, Lizenz & Attribution (ODbL-1.0)

- **Quelle:** OpenStreetMap-Daten über **Geofabrik-OSM-Extrakte** (`https://download.geofabrik.de/europe/`: deutsche Bundesländer und Regierungsbezirke, Österreich, Schweiz; Datenstand `2026-12-22`).
- **Lizenz:** **Open Database License (ODbL) v1.0** (`ODbL-1.0`). Vollständige Bedingungen siehe [`LICENSE`](./LICENSE) sowie <https://opendatacommons.org/licenses/odbl/1-0/>.
- **Attribution:** `© OpenStreetMap contributors (ODbL)`
- **Optionale Höhendaten:** Falls im jeweiligen Regions-Graph vorhanden (`HAS_ELEVATION = 1`), stammen Höhen aus Copernicus DEM GLO-30 bzw. NASA SRTM. Im aktuellen Build sind keine Höhendaten eingebettet (`hasElevation: false`, keine geschätzten Höhen).
- **Collective Database:** Die Kombination dieser Graphen mit privaten Entdeckungsdaten auf dem Endgerät bildet eine Collective Database; private Nutzerdaten unterliegen nicht dem ODbL-Share-Alike.

---

## Enthaltene Länder und Regionen

### Übersicht nach Land

| Land | Regionen | Dateien | Fußweg (`foot`) | Fahrrad (`bicycle`) | Gesamt (GZIP) |
|---|---:|---:|---:|---:|---:|
| **Deutschland (`DE`)** | 46 | 92 | 581,20 MiB | 499,08 MiB | **1.080,28 MiB** |
| **Österreich (`AT`)** | 13 | 26 | 143,15 MiB | 127,40 MiB | **270,54 MiB** |
| **Schweiz (`CH`)** | 26 | 52 | 98,31 MiB | 81,91 MiB | **180,22 MiB** |
| **Gesamt (DACH)** | **85** | **170** | **822,66 MiB** | **708,39 MiB** | **1.531,05 MiB** |

Große Bundesländer und Regierungsbezirke sind mit geografischer Überlappung (~2 km / 0,02°) in Teilregionen geschnitten, sodass jede Einzeldatei unter dem App-Limit von 20 MiB komprimiert (48 MiB unkomprimiert) bleibt und Routing über Regionsgrenzen hinweg nahtlos möglich ist.

### Deutschland (`DE`) – alle 16 Bundesländer (46 Regionen)

| ID | Region | Fußweg (`foot`) | Fahrrad (`bicycle`) | Knoten (`foot` / `bicycle`) |
|---|---|---:|---:|---:|
| `DE-BBN` | Brandenburg – Nord | `de-bbn-foot.bin.gz` (14,81 MiB) | `de-bbn-bicycle.bin.gz` (10,42 MiB) | 971.039 / 678.354 |
| `DE-BBS` | Brandenburg – Süd | `de-bbs-foot.bin.gz` (15,48 MiB) | `de-bbs-bicycle.bin.gz` (11,80 MiB) | 1.004.513 / 765.144 |
| `DE-BE` | Berlin | `de-be-foot.bin.gz` (7,81 MiB) | `de-be-bicycle.bin.gz` (3,45 MiB) | 506.758 / 211.828 |
| `DE-BWFREN` | Baden-Württemberg – Freiburg – Nord | `de-bwfren-foot.bin.gz` (12,83 MiB) | `de-bwfren-bicycle.bin.gz` (11,70 MiB) | 880.299 / 808.289 |
| `DE-BWFRES` | Baden-Württemberg – Freiburg – Süd | `de-bwfres-foot.bin.gz` (12,77 MiB) | `de-bwfres-bicycle.bin.gz` (11,47 MiB) | 869.242 / 786.919 |
| `DE-BWKAR` | Baden-Württemberg – Karlsruhe | `de-bwkar-foot.bin.gz` (18,81 MiB) | `de-bwkar-bicycle.bin.gz` (15,95 MiB) | 1.227.898 / 1.047.512 |
| `DE-BWSTUN` | Baden-Württemberg – Stuttgart – Nord | `de-bwstun-foot.bin.gz` (14,33 MiB) | `de-bwstun-bicycle.bin.gz` (12,86 MiB) | 951.355 / 859.360 |
| `DE-BWSTUS` | Baden-Württemberg – Stuttgart – Süd | `de-bwstus-foot.bin.gz` (13,85 MiB) | `de-bwstus-bicycle.bin.gz` (11,26 MiB) | 896.432 / 732.446 |
| `DE-BWTUE` | Baden-Württemberg – Tübingen | `de-bwtue-foot.bin.gz` (17,19 MiB) | `de-bwtue-bicycle.bin.gz` (15,20 MiB) | 1.147.680 / 1.021.863 |
| `DE-BYMFR` | Bayern – Mittelfranken | `de-bymfr-foot.bin.gz` (12,93 MiB) | `de-bymfr-bicycle.bin.gz` (11,64 MiB) | 865.061 / 783.158 |
| `DE-BYNB` | Bayern – Niederbayern | `de-bynb-foot.bin.gz` (15,73 MiB) | `de-bynb-bicycle.bin.gz` (14,84 MiB) | 1.081.299 / 1.024.801 |
| `DE-BYOBBN` | Bayern – Oberbayern – Nord | `de-byobbn-foot.bin.gz` (18,17 MiB) | `de-byobbn-bicycle.bin.gz` (14,13 MiB) | 1.191.520 / 935.600 |
| `DE-BYOBBS` | Bayern – Oberbayern – Süd | `de-byobbs-foot.bin.gz` (17,80 MiB) | `de-byobbs-bicycle.bin.gz` (15,74 MiB) | 1.226.149 / 1.090.942 |
| `DE-BYOFR` | Bayern – Oberfranken | `de-byofr-foot.bin.gz` (13,07 MiB) | `de-byofr-bicycle.bin.gz` (12,33 MiB) | 886.788 / 840.868 |
| `DE-BYOPF` | Bayern – Oberpfalz | `de-byopf-foot.bin.gz` (14,88 MiB) | `de-byopf-bicycle.bin.gz` (14,09 MiB) | 1.015.112 / 965.856 |
| `DE-BYSWB` | Bayern – Schwaben | `de-byswb-foot.bin.gz` (16,79 MiB) | `de-byswb-bicycle.bin.gz` (14,93 MiB) | 1.133.352 / 1.012.838 |
| `DE-BYUFR` | Bayern – Unterfranken | `de-byufr-foot.bin.gz` (14,71 MiB) | `de-byufr-bicycle.bin.gz` (13,79 MiB) | 979.613 / 923.007 |
| `DE-HB` | Bremen | `de-hb-foot.bin.gz` (1,59 MiB) | `de-hb-bicycle.bin.gz` (1,18 MiB) | 103.093 / 75.251 |
| `DE-HEM` | Hessen – Mitte | `de-hem-foot.bin.gz` (15,42 MiB) | `de-hem-bicycle.bin.gz` (14,42 MiB) | 1.007.495 / 946.488 |
| `DE-HEN` | Hessen – Nord | `de-hen-foot.bin.gz` (14,88 MiB) | `de-hen-bicycle.bin.gz` (13,93 MiB) | 1.004.709 / 946.953 |
| `DE-HES` | Hessen – Süd | `de-hes-foot.bin.gz` (14,84 MiB) | `de-hes-bicycle.bin.gz` (12,34 MiB) | 955.172 / 799.186 |
| `DE-HH` | Hamburg | `de-hh-foot.bin.gz` (4,73 MiB) | `de-hh-bicycle.bin.gz` (2,56 MiB) | 305.782 / 164.439 |
| `DE-MV` | Mecklenburg-Vorpommern | `de-mv-foot.bin.gz` (12,78 MiB) | `de-mv-bicycle.bin.gz` (10,97 MiB) | 843.949 / 731.270 |
| `DE-NINO` | Niedersachsen – Nordost | `de-nino-foot.bin.gz` (13,71 MiB) | `de-nino-bicycle.bin.gz` (12,02 MiB) | 887.004 / 777.185 |
| `DE-NINW` | Niedersachsen – Nordwest | `de-ninw-foot.bin.gz` (12,71 MiB) | `de-ninw-bicycle.bin.gz` (11,31 MiB) | 821.618 / 733.322 |
| `DE-NISO` | Niedersachsen – Südost | `de-niso-foot.bin.gz` (12,58 MiB) | `de-niso-bicycle.bin.gz` (10,33 MiB) | 821.538 / 675.530 |
| `DE-NISW` | Niedersachsen – Südwest | `de-nisw-foot.bin.gz` (13,18 MiB) | `de-nisw-bicycle.bin.gz` (11,16 MiB) | 854.773 / 727.219 |
| `DE-NWARNO` | Nordrhein-Westfalen – Arnsberg – Ost | `de-nwarno-foot.bin.gz` (10,04 MiB) | `de-nwarno-bicycle.bin.gz` (9,45 MiB) | 690.592 / 653.597 |
| `DE-NWARNW` | Nordrhein-Westfalen – Arnsberg – West | `de-nwarnw-foot.bin.gz` (11,69 MiB) | `de-nwarnw-bicycle.bin.gz` (8,40 MiB) | 778.806 / 564.045 |
| `DE-NWDET` | Nordrhein-Westfalen – Detmold | `de-nwdet-foot.bin.gz` (11,52 MiB) | `de-nwdet-bicycle.bin.gz` (9,87 MiB) | 746.995 / 642.776 |
| `DE-NWDUS` | Nordrhein-Westfalen – Düsseldorf | `de-nwdus-foot.bin.gz` (16,14 MiB) | `de-nwdus-bicycle.bin.gz` (11,99 MiB) | 1.030.277 / 765.679 |
| `DE-NWKOEO` | Nordrhein-Westfalen – Köln – Ost | `de-nwkoeo-foot.bin.gz` (10,18 MiB) | `de-nwkoeo-bicycle.bin.gz` (8,47 MiB) | 673.733 / 564.947 |
| `DE-NWKOEW` | Nordrhein-Westfalen – Köln – West | `de-nwkoew-foot.bin.gz` (9,69 MiB) | `de-nwkoew-bicycle.bin.gz` (8,38 MiB) | 626.362 / 543.603 |
| `DE-NWMUE` | Nordrhein-Westfalen – Münster | `de-nwmue-foot.bin.gz` (10,90 MiB) | `de-nwmue-bicycle.bin.gz` (9,28 MiB) | 704.114 / 603.090 |
| `DE-RPNO` | Rheinland-Pfalz – Nord – Ost | `de-rpno-foot.bin.gz` (10,19 MiB) | `de-rpno-bicycle.bin.gz` (9,05 MiB) | 675.881 / 604.847 |
| `DE-RPNW` | Rheinland-Pfalz – Nord – West | `de-rpnw-foot.bin.gz` (9,97 MiB) | `de-rpnw-bicycle.bin.gz` (9,57 MiB) | 688.955 / 664.446 |
| `DE-RPSO` | Rheinland-Pfalz – Süd – Ost | `de-rpso-foot.bin.gz` (11,02 MiB) | `de-rpso-bicycle.bin.gz` (9,85 MiB) | 725.493 / 653.434 |
| `DE-RPSW` | Rheinland-Pfalz – Süd – West | `de-rpsw-foot.bin.gz` (10,36 MiB) | `de-rpsw-bicycle.bin.gz` (9,70 MiB) | 713.545 / 672.739 |
| `DE-SH` | Schleswig-Holstein | `de-sh-foot.bin.gz` (15,52 MiB) | `de-sh-bicycle.bin.gz` (13,21 MiB) | 1.024.614 / 879.871 |
| `DE-SL` | Saarland | `de-sl-foot.bin.gz` (5,41 MiB) | `de-sl-bicycle.bin.gz` (4,79 MiB) | 362.102 / 322.158 |
| `DE-SNO` | Sachsen – Ost | `de-sno-foot.bin.gz` (14,92 MiB) | `de-sno-bicycle.bin.gz` (12,58 MiB) | 994.997 / 845.156 |
| `DE-SNW` | Sachsen – West | `de-snw-foot.bin.gz` (14,89 MiB) | `de-snw-bicycle.bin.gz` (12,46 MiB) | 997.774 / 839.249 |
| `DE-STN` | Sachsen-Anhalt – Nord | `de-stn-foot.bin.gz` (9,01 MiB) | `de-stn-bicycle.bin.gz` (7,85 MiB) | 586.103 / 513.971 |
| `DE-STS` | Sachsen-Anhalt – Süd | `de-sts-foot.bin.gz` (8,82 MiB) | `de-sts-bicycle.bin.gz` (7,88 MiB) | 584.464 / 526.148 |
| `DE-THO` | Thüringen – Ost | `de-tho-foot.bin.gz` (11,15 MiB) | `de-tho-bicycle.bin.gz` (9,97 MiB) | 754.054 / 679.360 |
| `DE-THW` | Thüringen – West | `de-thw-foot.bin.gz` (11,41 MiB) | `de-thw-bicycle.bin.gz` (10,53 MiB) | 776.570 / 721.130 |

### Österreich (`AT`) – alle 9 Bundesländer (13 Regionen)

| ID | Region | Fußweg (`foot`) | Fahrrad (`bicycle`) | Knoten (`foot` / `bicycle`) |
|---|---|---:|---:|---:|
| `AT-1` | Burgenland | `at-1-foot.bin.gz` (4,56 MiB) | `at-1-bicycle.bin.gz` (4,19 MiB) | 315.176 / 292.457 |
| `AT-2` | Kärnten | `at-2-foot.bin.gz` (15,09 MiB) | `at-2-bicycle.bin.gz` (14,30 MiB) | 1.126.224 / 1.072.807 |
| `AT-3O` | Niederösterreich – Ost | `at-3o-foot.bin.gz` (16,59 MiB) | `at-3o-bicycle.bin.gz` (15,06 MiB) | 1.142.973 / 1.046.251 |
| `AT-3W` | Niederösterreich – West | `at-3w-foot.bin.gz` (13,32 MiB) | `at-3w-bicycle.bin.gz` (12,55 MiB) | 962.789 / 911.797 |
| `AT-4O` | Oberösterreich – Ost | `at-4o-foot.bin.gz` (11,68 MiB) | `at-4o-bicycle.bin.gz` (10,56 MiB) | 843.821 / 770.915 |
| `AT-4W` | Oberösterreich – West | `at-4w-foot.bin.gz` (11,74 MiB) | `at-4w-bicycle.bin.gz` (10,96 MiB) | 827.071 / 774.600 |
| `AT-5` | Salzburg | `at-5-foot.bin.gz` (11,18 MiB) | `at-5-bicycle.bin.gz` (9,88 MiB) | 815.002 / 724.500 |
| `AT-6O` | Steiermark – Ost | `at-6o-foot.bin.gz` (15,20 MiB) | `at-6o-bicycle.bin.gz` (13,64 MiB) | 1.092.201 / 988.853 |
| `AT-6W` | Steiermark – West | `at-6w-foot.bin.gz` (15,94 MiB) | `at-6w-bicycle.bin.gz` (14,48 MiB) | 1.210.581 / 1.108.215 |
| `AT-7O` | Tirol – Ost | `at-7o-foot.bin.gz` (8,75 MiB) | `at-7o-bicycle.bin.gz` (7,49 MiB) | 645.987 / 555.018 |
| `AT-7W` | Tirol – West | `at-7w-foot.bin.gz` (9,59 MiB) | `at-7w-bicycle.bin.gz` (7,97 MiB) | 701.974 / 584.741 |
| `AT-8` | Vorarlberg | `at-8-foot.bin.gz` (5,53 MiB) | `at-8-bicycle.bin.gz` (4,70 MiB) | 393.118 / 336.530 |
| `AT-9` | Wien | `at-9-foot.bin.gz` (3,99 MiB) | `at-9-bicycle.bin.gz` (1,61 MiB) | 255.038 / 100.939 |

### Schweiz (`CH`) – alle 26 Kantone (26 Regionen)

| ID | Region | Fußweg (`foot`) | Fahrrad (`bicycle`) | Knoten (`foot` / `bicycle`) |
|---|---|---:|---:|---:|
| `CH-AG` | Aargau | `ch-ag-foot.bin.gz` (5,93 MiB) | `ch-ag-bicycle.bin.gz` (5,03 MiB) | 401.184 / 344.249 |
| `CH-AI` | Appenzell Innerrhoden | `ch-ai-foot.bin.gz` (0,72 MiB) | `ch-ai-bicycle.bin.gz` (0,60 MiB) | 52.163 / 43.775 |
| `CH-AR` | Appenzell Ausserrhoden | `ch-ar-foot.bin.gz` (1,39 MiB) | `ch-ar-bicycle.bin.gz` (1,05 MiB) | 97.498 / 74.861 |
| `CH-BE` | Bern | `ch-be-foot.bin.gz` (13,53 MiB) | `ch-be-bicycle.bin.gz` (12,00 MiB) | 941.660 / 844.713 |
| `CH-BL` | Basel-Landschaft | `ch-bl-foot.bin.gz` (2,54 MiB) | `ch-bl-bicycle.bin.gz` (2,14 MiB) | 175.121 / 149.333 |
| `CH-BS` | Basel-Stadt | `ch-bs-foot.bin.gz` (0,56 MiB) | `ch-bs-bicycle.bin.gz` (0,29 MiB) | 36.719 / 19.146 |
| `CH-FR` | Freiburg | `ch-fr-foot.bin.gz` (3,83 MiB) | `ch-fr-bicycle.bin.gz` (3,25 MiB) | 267.919 / 230.013 |
| `CH-GE` | Genf | `ch-ge-foot.bin.gz` (1,60 MiB) | `ch-ge-bicycle.bin.gz` (0,84 MiB) | 105.512 / 55.059 |
| `CH-GL` | Glarus | `ch-gl-foot.bin.gz` (1,41 MiB) | `ch-gl-bicycle.bin.gz` (1,32 MiB) | 105.479 / 99.646 |
| `CH-GR` | Graubünden | `ch-gr-foot.bin.gz` (7,61 MiB) | `ch-gr-bicycle.bin.gz` (7,11 MiB) | 554.922 / 521.134 |
| `CH-JU` | Jura | `ch-ju-foot.bin.gz` (1,80 MiB) | `ch-ju-bicycle.bin.gz` (1,69 MiB) | 131.253 / 123.696 |
| `CH-LU` | Luzern | `ch-lu-foot.bin.gz` (5,06 MiB) | `ch-lu-bicycle.bin.gz` (4,13 MiB) | 355.293 / 296.171 |
| `CH-NE` | Neuenburg | `ch-ne-foot.bin.gz` (1,74 MiB) | `ch-ne-bicycle.bin.gz` (1,40 MiB) | 121.152 / 98.827 |
| `CH-NW` | Nidwalden | `ch-nw-foot.bin.gz` (0,83 MiB) | `ch-nw-bicycle.bin.gz` (0,74 MiB) | 60.384 / 54.935 |
| `CH-OW` | Obwalden | `ch-ow-foot.bin.gz` (1,12 MiB) | `ch-ow-bicycle.bin.gz` (1,06 MiB) | 83.539 / 79.902 |
| `CH-SG` | St. Gallen | `ch-sg-foot.bin.gz` (6,98 MiB) | `ch-sg-bicycle.bin.gz` (5,34 MiB) | 484.472 / 376.024 |
| `CH-SH` | Schaffhausen | `ch-sh-foot.bin.gz` (1,09 MiB) | `ch-sh-bicycle.bin.gz` (0,97 MiB) | 75.352 / 67.864 |
| `CH-SO` | Solothurn | `ch-so-foot.bin.gz` (3,42 MiB) | `ch-so-bicycle.bin.gz` (3,12 MiB) | 234.384 / 214.901 |
| `CH-SZ` | Schwyz | `ch-sz-foot.bin.gz` (2,22 MiB) | `ch-sz-bicycle.bin.gz` (1,90 MiB) | 159.985 / 138.757 |
| `CH-TG` | Thurgau | `ch-tg-foot.bin.gz` (3,17 MiB) | `ch-tg-bicycle.bin.gz` (2,44 MiB) | 215.380 / 167.275 |
| `CH-TI` | Tessin | `ch-ti-foot.bin.gz` (4,97 MiB) | `ch-ti-bicycle.bin.gz` (4,61 MiB) | 367.774 / 343.927 |
| `CH-UR` | Uri | `ch-ur-foot.bin.gz` (1,49 MiB) | `ch-ur-bicycle.bin.gz` (1,35 MiB) | 112.846 / 103.851 |
| `CH-VD` | Waadt | `ch-vd-foot.bin.gz` (7,14 MiB) | `ch-vd-bicycle.bin.gz` (5,69 MiB) | 491.845 / 396.210 |
| `CH-VS` | Wallis | `ch-vs-foot.bin.gz` (7,52 MiB) | `ch-vs-bicycle.bin.gz` (6,90 MiB) | 546.578 / 506.128 |
| `CH-ZG` | Zug | `ch-zg-foot.bin.gz` (0,98 MiB) | `ch-zg-bicycle.bin.gz` (0,74 MiB) | 69.467 / 53.102 |
| `CH-ZH` | Zürich | `ch-zh-foot.bin.gz` (9,66 MiB) | `ch-zh-bicycle.bin.gz` (6,18 MiB) | 643.874 / 415.752 |

---

## Repository-Layout

```text
terrauncover-navi/
├── README.md                  # Format-, Quellen- & Regionsdokumentation
├── LICENSE                    # ODbL-1.0 Datenlizenz
├── .gitignore                 # Ausschluss lokaler Rohdaten (*.osm.pbf, DEM, tmp)
├── index.json                 # Katalog (Schema v1, 170 Einträge) mit Metadaten, Modi & SHA-256
├── at-1-foot.bin.gz           # Österreich – Burgenland (Fußweg)
├── at-1-bicycle.bin.gz        # Österreich – Burgenland (Fahrrad)
├── ch-zh-foot.bin.gz          # Schweiz – Zürich (Fußweg)
├── de-hh-foot.bin.gz          # Deutschland – Hamburg (Fußweg)
└── ...                        # insgesamt 170 Dateien (85 Regionen × foot/bicycle)
```

Dateinamen-Konvention (streng geprüft durch `packages/shared/src/naviCatalog.ts`):
- Fußweg-Profil: `<region-id-klein>-foot.bin.gz` (Legacy-Fallback `<region-id-klein>.bin.gz` bleibt lesbar)
- Fahrrad-Profil: `<region-id-klein>-bicycle.bin.gz`
- Zulässige Regions-IDs: `^[A-Z]{2}(?:-[A-Z0-9]{1,8})?$` (z. B. `DE-HH`, `DE-BYOBBN`, `AT-9`, `CH-ZH`)

---

## Katalog-Format (`index.json`, Schema v1)

Das Katalog-Schema entspricht `packages/shared/src/naviCatalog.ts` (`parseNaviCatalog`) mit einem Eintrag pro `(id, mode)`-Datei:

```json
{
  "v": 1,
  "schemaVersion": 1,
  "modes": ["foot", "bicycle"],
  "generatedAt": "2026-12-23",
  "attribution": "© OpenStreetMap contributors (ODbL)",
  "license": "ODbL-1.0",
  "regions": [
    {
      "id": "DE-HH",
      "mode": "foot",
      "name": "Hamburg",
      "country": "DE",
      "file": "de-hh-foot.bin.gz",
      "bytes": 4955751,
      "rawBytes": 8453625,
      "nodeCount": 305782,
      "edgeCount": 366574,
      "bbox": [8.4425014, 53.3900985, 10.3351375, 53.9634872],
      "sha256": "258096eb638a8a5b298378114f786f8d99b17a95ec0be8e8e729c703f50a3479",
      "generatedAt": "2026-12-23",
      "sourceDate": "2026-12-22",
      "hasElevation": false
    }
  ]
}
```

- Jede `.bin.gz`-Datei wird doppelt integritätsgeprüft: einmal über `sha256` im Katalog (`index.json`) und zusätzlich über den eingebetteten 32-Byte-Payload-SHA-256 im `NAVG`-Header.
- Maximalgröße je Region: **20 MiB** komprimiert (`.bin.gz`), **48 MiB** unkomprimiert.

---

## Binärformat: `NAVG` v1 (Little-Endian, GZIP-komprimiert)

### Header (84 Bytes, fest)

| Offset | Größe | Typ | Beschreibung |
|---:|---:|---|---|
| `0..3` | 4 B | ASCII | Magic `"NAVG"` (`0x4E 0x41 0x56 0x47`) |
| `4..5` | 2 B | `uint16` | Formatversion (`1`) |
| `6..7` | 2 B | `uint16` | Header-Flags: Bit `0` (`0x0001`) `HAS_NAMES`, Bit `1` (`0x0002`) `FOOT_PROFILE`, Bit `2` (`0x0004`) `BIKE_PROFILE`, Bit `3` (`0x0008`) `HAS_ELEVATION` |
| `8..23` | 16 B | ASCII | Regions-ID (0-gepadded, z. B. `DE-HH`) |
| `24..27` | 4 B | `uint32` | Anzahl Knoten (`nodeCount`) |
| `28..31` | 4 B | `uint32` | Anzahl Kanten (`edgeCount`) |
| `32..35` | 4 B | `uint32` | Anzahl eindeutiger Straßennamen (`nameCount`) |
| `36..39` | 4 B | `int32` | `minLatE7` (BBox Süd × 10⁷) |
| `40..43` | 4 B | `int32` | `minLngE7` (BBox West × 10⁷) |
| `44..47` | 4 B | `int32` | `maxLatE7` (BBox Nord × 10⁷) |
| `48..51` | 4 B | `int32` | `maxLngE7` (BBox Ost × 10⁷) |
| `52..83` | 32 B | `bytes` | SHA-256-Prüfsumme über den gesamten Payload ab Byte 84 |

### Payload (ab Byte 84)

1. **Knoten (`nodeCount × 8` Bytes):** je `[int32 latE7, int32 lngE7]` (~1,1 cm Auflösung).
2. **Kanten (`edgeCount × 16` Bytes):** je `[uint32 fromNode, uint32 toNode, uint32 lengthDm, uint16 flags, uint16 nameIdx]`:
   - `lengthDm`: Kantenlänge in Dezimetern (`round(meters * 10)`, ≥ 1).
   - `flags`:
     - Bits `0..3`: Wegtyp (`0=footway`, `1=path`, `2=pedestrian`, `3=living_street`, `4=residential`, `5=track`, `6=service`, `7=unclassified`, `8=tertiary`, `9=secondary`, `10=primary`, `11=steps`, `12=cycleway`)
     - Bit `4` (`0x0010`): `ONEWAY` (gerichtete Kante `from -> to`)
     - Bit `5` (`0x0020`): `FOOT_OK` (fußläufig erlaubt)
     - Bit `6` (`0x0040`): `BIKE_OK` (Fahrrad erlaubt)
     - Bit `7` (`0x0080`): `SIDEWALK` (Gehweg / sicherer Seitenstreifen vorhanden)
     - Bit `8` (`0x0100`): `LIT` (Beleuchtung `lit=yes`)
     - Bit `9` (`0x0200`): `PAVED` (befestigte Oberfläche)
     - Bit `10` (`0x0400`): `ROAD_ONEWAY` (Fahrbahn-Einbahnstraße, informativ)
     - Bit `11` (`0x0800`): `BIKE_ONEWAY` (Einbahnstraße für Fahrräder; bei `oneway:bicycle=no` oder Gegenverkehrs-Radweg nicht gesetzt)
     - Bit `12` (`0x1000`): `NATURE` (Park / Wald / Grünzug / Naturweg)
     - Bit `13` (`0x2000`): `BIKE_INFRA` (Radweg, Radfahrstreifen oder Fahrradstraße)
   - `nameIdx`: Index in die Namenstabelle (`0xFFFF` = unbenannt).
3. **Namenstabelle (`nameCount` Einträge):** je `[uint16 byteLen, ...utf8Bytes]`.
4. **Optionale Knotenhöhen (nur wenn Header-Flag `HAS_ELEVATION` gesetzt):** `nodeCount × 2` Bytes als Little-Endian `int16` in ganzen Metern (`-32768` = unbekannt).

---

## OSM-Sicherheits-Filterregeln

- **Strikt ausgeschlossen (beide Modi):** `motorway`, `motorway_link`, `trunk`, `trunk_link`, `motorroad=yes`, `railway=*` (außer `crossing`), `busway`, `construction`, `area=yes`, `service=driveway|parking_aisle|emergency_access|private`, `access=private|no|military`.
- **Fußweg-Profil (`foot`):** `footway`, `path`, `track`, `pedestrian`, `living_street`, `residential`, `service`, `unclassified`, `tertiary`, `secondary`, `primary`, `steps`; reine `cycleway` nur bei explizitem `foot=yes|designated|permissive`.
- **Fahrrad-Profil (`bicycle`):** `cycleway`, `living_street`, `residential`, `unclassified`, `tertiary`, `secondary`, `primary`, `service`, `track`/`path` (soweit Rad erlaubt; `foot=designated` ohne `bicycle=yes` und `bicycle=no|dismount` ausgeschlossen); `footway`/`pedestrian` nur bei explizitem `bicycle=yes|designated|permissive`; `steps` immer ausgeschlossen; `oneway:bicycle=no` und `cycleway=opposite*` öffnen Einbahnstraßen für den Rad-Gegenverkehr.

---

## Lokale Erzeugung (ohne Netzwerk)

```bash
# Beide Profile (foot + bicycle) getrennt erzeugen und in index.json eintragen:
node scripts/build-navi-graph.mjs \
  --pbf /pfad/zu/hamburg-latest.osm.pbf \
  --id DE-HH \
  --name "Hamburg" \
  --mode all \
  --out /pfad/zu/terrauncover-navi

# Optional mit lokalem DEM/SRTM-Höhengitter:
node scripts/build-navi-graph.mjs \
  --pbf /pfad/zu/hamburg-latest.osm.pbf \
  --id DE-HH \
  --mode all \
  --dem-grid /pfad/zu/de-hh-dem.json \
  --out /pfad/zu/terrauncover-navi
```
