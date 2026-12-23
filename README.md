# TerraUncover Offline Nebel-Navi Daten (`terrauncover-navi`)

Dieses Repository stellt vorgebaute, kompakte Offline-Wegegraphen (`NAVG` v1) für das 100 % offline laufende **Nebel-Navi** in TerraUncover bereit – getrennt nach Profilen für **Fußwege (`foot`)** und **Fahrrad (`bicycle`)**.

## Lizenz & Attribution (ODbL-1.0)

- **Datenquelle Wegenetz:** OpenStreetMap (`© OpenStreetMap contributors`, **Open Database License (ODbL) v1.0**). Vollständige Bedingungen siehe [`LICENSE`](./LICENSE).
- **Optionale Höhendaten (falls im jeweiligen Regions-Graph vorhanden):** Copernicus DEM GLO-30 bzw. NASA SRTM; ohne reale Höhenquelle werden keine Höhen geschätzt oder eingebettet (`HAS_ELEVATION = 0`).
- **Collective Database:** Die Kombination dieser Graphen mit privaten Entdeckungsdaten auf dem Endgerät bildet eine Collective Database; private Nutzerdaten unterliegen nicht dem ODbL-Share-Alike.

---

## Repository-Layout

```text
terrauncover-navi/
├── README.md                  # Format- & Katalogbeschreibung
├── LICENSE                    # ODbL-1.0 Datenlizenz
├── .gitignore                 # Ausschluss lokaler Rohdaten (*.osm.pbf, DEM, tmp)
├── index.json                 # Katalog (Schema v1) mit Metadaten, Modi & SHA-256
├── de-hh-foot.bin.gz          # Beispiel: Hamburg (Fußweg-Profil, GZIP-komprimiert)
├── de-hh-bicycle.bin.gz       # Beispiel: Hamburg (Fahrrad-Profil, GZIP-komprimiert)
└── ...
```

Dateinamen-Konvention (streng geprüft durch `packages/shared/src/naviCatalog.ts`):
- Fußweg-Profil: `<region-id-klein>-foot.bin.gz` (Legacy-Fallback `<region-id-klein>.bin.gz` bleibt lesbar)
- Fahrrad-Profil: `<region-id-klein>-bicycle.bin.gz`
- Zulässige Regions-IDs: `^[A-Z]{2}(?:-[A-Z0-9]{1,8})?$` (z. B. `DE-HH`, `DE-BY`, `AT`, `CH`)

---

## Katalog-Format (`index.json`, Schema v1)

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
      "file": "de-hh-foot.bin.gz",
      "bytes": 123456,
      "rawBytes": 345678,
      "nodeCount": 12000,
      "edgeCount": 18000,
      "bbox": [9.73, 53.39, 10.33, 53.74],
      "sha256": "<64-stelliger hex SHA-256 über die .bin.gz-Datei>",
      "generatedAt": "2026-12-23",
      "sourceDate": "2026-12-20",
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
