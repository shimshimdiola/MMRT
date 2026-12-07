# Military Map Reading Tool (MMRT)

A live-map tool for military grid work at **1:50,000**. Pick an area on a real map, get a
2 mm (100 m) grid over it, find or read grid references, and plot map-and-compass
problems: polar plot, intersection, resection and modified resection.

## Run

1. Put `index.html` in the `public/` folder next to `server.js`.
2. Start the server:

       node server.js

3. Open <http://localhost:3000> (Node 16+, no `npm install`, internet needed for the map).

Open it through the server, not by double-clicking the file. The map tiles are refused
when the page is loaded from `file://`.

## Folder layout

    grid-locator/
      server.js
      package.json
      README.md
      public/
        index.html

## 1. Set up the map

1. **Find the area:** search a place name, or pan and zoom. Layers (top right): Street,
   Topographic, Satellite.
2. **Pick your sheet:** choose a paper size (A4, A3, A2) and orientation, press
   **Place sheet**, then click the map where you want the centre. Click Place sheet again
   to move it.
3. The sheet is fixed at **1:50,000**. 2 mm on paper equals 100 m on the ground, so each
   grid cell is 100 m. 1 km lines are thicker and labelled.
4. **True 1:50,000 on screen** sets the zoom so the screen scale is about 1:50,000
   (assumes 96 dpi, so it is approximate).

| Paper | Cells used | Ground size |
|-------|-----------|-------------|
| A4 | 148 x 105 | 14.8 x 10.5 km |
| A3 | 210 x 148 | 21.0 x 14.8 km |
| A2 | 297 x 210 | 29.7 x 21.0 km |

Cells are whole 2 mm squares, so the grid may be 1 mm short of the paper edge.

## 2. Find or read a grid

- Type `123 456` (100 m, 6 digits) or `1234 5678` (10 m, 8 digits) and press **Locate**.
- Click the map to read the 8-digit grid of that point.
- A grid reference names the **south-west corner** of its square.
- The cursor grid is always shown at the bottom of the map.

## 3. Plotting tools

Set these before plotting:

- **Unit:** degrees or mils (6400 per circle).
- **G-M angle:** the grid-magnetic angle, in the same unit. Use **+** if magnetic north is
  east of grid north, **-** if west. Leave blank for 0.
- All azimuths you type are **magnetic**. The tool converts them to grid azimuths.

Enter one point per line, values separated by commas.

| Tool | Input | Result |
|------|-------|--------|
| Polar plot | `start grid, azimuth, distance (m)` | Target grid |
| Intersection | `observer grid, azimuth to object` (2+ lines) | Object grid |
| Resection | `landmark grid, azimuth you measured to it` (2+ lines) | Your position |
| Modified resection | Line 1: `landmark grid, azimuth to it`. Line 2: `grid A, grid B` of the linear feature | Your position |

Results show an 8-digit grid, a 6-digit grid and full UTM. With 3 or more lines the
"largest miss" is the size of the error triangle. Warnings appear for parallel lines,
a crossing behind a sighting, or a result outside the sheet.

Press **Clear** to remove the plotted lines.

### Tips

- Place the sheet over your working area first. All grids must fall inside it.
- Resect from landmarks about 60 to 120 degrees apart for the best fix.
- Always enter the azimuth you measured **to** the landmark. The tool flips it for you.
- A "behind a sighting" warning usually means a wrong azimuth or a back azimuth entered
  by mistake.

## Worked samples

Setup: A4, Landscape, press Place sheet and click the centre of the map. Leave G-M blank
and the unit on Degrees. The samples assume the sheet covers roughly E 83 to 97 and
N 15 to 25. If a sample says "outside the placed sheet", click near the middle of your
sheet, read the grid, and swap the first two digits of each sample easting and northing
for that reading.

**Locate**

    900 200

**Polar plot** (expected result `9205 2005`)

    9005 2005, 90, 2000

**Intersection** (expected result `9105 2105`)

    8805 1805, 45
    9405 1805, 315

**Resection** (expected result `9005 2005`, largest miss close to 0 m)

    9005 2305, 0
    9305 2005, 90
    8705 1705, 225

**Modified resection** (expected result `9005 2005`)

    9305 2305, 45
    9005 1705, 9005 2305

**G-M test:** run the polar sample with G-M set to `+2`. The line swings about 2 degrees
and the result shifts about 70 m.

## Notes and limits

- Works within one 100 km grid square. The 100 km letters (for example TK) are not used.
- Grids are calculated in UTM (WGS84). The zone is chosen from where you place the sheet.
- Map tiles come from OpenStreetMap, OpenTopoMap and Esri. Respect their usage terms.
- There is no print or PDF export yet.
