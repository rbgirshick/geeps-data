# Geeps data

Climbing crags, trailheads, campsites, waterfalls, springs and the like, power lines, and place names for Geeps, a map app that works without a signal. A job renews these files about once a month; nothing here is edited by hand.

| File | What | Made from | Terms |
|---|---|---|---|
| `crags.bin.gz` | Climbing crags, and the names, grades, kinds and first ascents of their climbs | [OpenBeta](https://openbeta.io) (CC0) and © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors | [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| `spots.bin.gz` | Trailheads, waterfalls, ranger stations, visitor centers and hot springs | © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, and more US waterfalls from the [USGS](https://www.usgs.gov/us-board-on-geographic-names) | [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| `toilets.bin.gz` | Public toilets | © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors | [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| `camps.bin.gz` | Campgrounds, RV parks, backcountry camps, and single campsites | © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors | [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| `land.bin.gz` | Springs, arches, and the names of glaciers, basins and swamps | © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, and more in the US from the [USGS](https://www.usgs.gov/us-board-on-geographic-names) | [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| `power.bin.gz` | Power lines of North America on towers or tall poles, renewed every three months | © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors | [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) |
| `names.dat.gz` | Named places in the US, and cities of the world | [USGS Geographic Names Information System](https://www.usgs.gov/us-board-on-geographic-names), [Natural Earth](https://www.naturalearthdata.com) | Public domain |
| `index.json` | Date, size and checksum of each | | |

Climbing is dangerous, and this data can be wrong or out of date. Check access and conditions before you go.

## Formats

All are little-endian and packed with gzip.

`crags.bin`: `CRG3`; the numbers of crags and climbs, and the size of the crags' text (int32). For each crag its latitude, longitude (int32, 1e-7 degrees), offset into the crags' text, first climb, offset into the climbs' text (int32, the last three with one extra at the end), and the smallest map zoom to show it at (byte). For each climb its kinds (byte, from the lowest bit: sport, trad, bouldering, top rope, ice and mixed, alpine, aid) and grade (byte: 5.0 to 5.15d are 0 to 63, VB to V17 are 100 to 118, WI1 to WI8 are 201 to 208, 255 is unknown). For each crag and then for each climb its number on Mountain Project, or 0 (int32). Then the crags' text in UTF-8, tab-separated: name, area, routes, kinds, grades, source (`b` OpenBeta, `a` the same but only roughly placed, `o` OpenStreetMap), and for an area the numbers of the crags in it, counted from 0, with spaces between them. Last the climbs' text, a line for each: name, grade, first ascent, protection, length in meters, number of pitches; what isn't known is empty, or missing at the end of the line. A line starting with a tab comes before the climbs of each wall: its name, if there is more than one, and `1` if they are in order from left to right.

`spots.bin`: `SPT1`; the number of spots and the size of the text (int32). For each spot its latitude, longitude (int32, 1e-7 degrees), offset into the text (int32, with one extra at the end), and kind (byte: 0 trailhead, 1 waterfall, 2 ranger station, 3 visitor center, 4 hot spring). Then the text in UTF-8, tab-separated: name, which can be empty, and in the US the county and state.

`toilets.bin`: `WCS1`, and then the same as `spots.bin`. The kind is 5 if the toilets stand for themselves, and 6 if they are in a place such as a gas station. The text is the name of the toilets or of the place, which can be empty, and what else is known, such as `campground, pit toilet, open 08:00-20:00`.

`camps.bin`: `CMP1`, and then the same as `spots.bin`. The kind is 12 for a campground, 13 for an RV park, 14 for a backcountry camp, 15 for a camp without a road nearby that isn't marked as backcountry, 16 for the place for a single tent in the backcountry, and 17 for a single campsite in a campground or by a road. The text is the name, which can be empty, and what else is known, such as `up to 3 tents, pit toilet, no drinking water, free`. A campsite can have a third field, which says where in the file its campground is: how many places further on, or if there is a minus, further back. Where the middle of a camp is in a lake, its position is moved to the land.

`land.bin`: `LND1`, and then the same as `spots.bin`, with the kinds 7 spring, 8 arch, 9 glacier, 10 basin and 11 swamp. Those without a name are springs and arches.

`power.bin`: `PWR1`; the numbers of cells and lines, and the size of the lines in bytes (int32). A cell is a square of the web map at zoom 9. For each cell its key (int32, 512 * row + column, in order), then where its lines begin (int32, with one extra at the end). A line is how many points it has, the first point, and for each other point the steps from the one before it, all as varints. Steps are zigzag-encoded. A unit is 1/8192 of a cell, counted from its northwest corner. Lines are simplified to about 10 m, and cut where they leave a cell.

`names.dat`: `NAM1`; the numbers of names, places and areas, and the sizes in bytes of the names and of the areas (uint32); the areas, then the names in order, each ending in a newline (a name with accents is followed by a tab and the same without them); how many places have each name (varint); and for the places in the same order their kinds (byte), areas (uint16), latitudes and longitudes (24 bits, over 180 and 360 degrees).
