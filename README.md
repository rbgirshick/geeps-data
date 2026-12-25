# Geeps data

Climbing crags and place names for Geeps, a map app that works without a signal. A job renews these files about once a month; nothing here is edited by hand.

| File | What | Made from | Terms |
|---|---|---|---|
| `crags.bin.gz` | Names, positions, route counts, kinds and grades of climbing crags | [OpenBeta](https://openbeta.io) (CC0) and © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors | [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| `names.dat.gz` | Named places in the US, and cities of the world | [USGS Geographic Names Information System](https://www.usgs.gov/us-board-on-geographic-names), [Natural Earth](https://www.naturalearthdata.com) | Public domain |
| `index.json` | Date, size and checksum of each | | |

Climbing is dangerous, and this data can be wrong or out of date. Check access and conditions before you go.

## Formats

Both are little-endian and packed with gzip.

`crags.bin`: `CRG1`; the number of crags (int32); latitudes, then longitudes (int32, 1e-7 degrees); offsets into the text (int32, one more than there are crags); the smallest map zoom to show each at (byte); then the text in UTF-8, tab-separated: name, area, routes, kinds, grades, source (`b` OpenBeta, `o` OpenStreetMap). Kinds are `s` sport, `t` trad, `b` bouldering, `r` top rope, `i` ice and mixed, `a` alpine, `d` aid, `m` multi-pitch.

`names.dat`: `NAM1`; the numbers of names, places and areas, and the sizes in bytes of the names and of the areas (uint32); the areas, then the names in order, each ending in a newline (a name with accents is followed by a tab and the same without them); how many places have each name (varint); and for the places in the same order their kinds (byte), areas (uint16), latitudes and longitudes (24 bits, over 180 and 360 degrees).
