# Kresliarnia (Креслярня)

Black-and-white printable maps from OpenStreetMap, split into A4 sheets at a real scale. A single HTML file: no build step, no server, no API keys.

## Features
- Scales 1:500 to 1:25 000, up to 8 × 8 A4 sheets, always printed in portrait
- Selectable OSM layers and custom tags
- KML and survey point (CSV/TXT) import, custom symbols and legend
- UTM, Ukrainian UCS-2000 and custom local coordinate systems
- Title block, signatures, watermark, 100 mm print-check ruler
- PDF and DXF export
- UI: Українська, English, 中文, हिन्दी, Español, العربية, Français

## Quick start
Open `index.html` in Chrome or Firefox (internet required).
To host it: repository **Settings → Pages → Deploy from a branch → main / root**.

1. Pick scale, sheets and coordinate system.
2. Move the frame over your area and press **Build map**.
3. Print at **100%** (“Actual size”) and check the 100 mm ruler.

## Survey points
One point per line: `number; X (north); Y (east); H; code`
Choose the coordinate system **before** importing.

## Limitations
Not a replacement for a land survey or a cadastral document. OSM accuracy varies, and the UCS-2000 datum shift is a simplified 3-parameter one. Public OSM services have fair-use limits.

## Credits
Map data © OpenStreetMap contributors (ODbL). Basemap: OpenFreeMap © OpenMapTiles. Libraries: Leaflet, MapLibre GL, jsPDF. Search: Photon.

## Contributing
Issues and pull requests are welcome, especially translation fixes.

## License
MIT, see `LICENSE`.
