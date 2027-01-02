# FFGS Thailand · ระบบติดตามพื้นที่เสี่ยงภัยน้ำท่วมฉับพลัน

Public website for the Flash Flood Guidance System products: daily rainfall,
water level forecasts, flash flood risk (FFR), flash flood guidance (FFG),
average soil moisture (ASM) and landslide hazard (LHA).

- `index.html` is the whole site (Thai and English).
- `data/` holds the maps, charts and CSV files. New files are added by each
  automatic update and older ones are kept. `data/latest.json` lists the newest
  set, which the site shows; do not edit it by hand.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

Edits to `index.html` belong in the source copy on the sync computer: the next
automatic update replaces this repository's files with that copy.
