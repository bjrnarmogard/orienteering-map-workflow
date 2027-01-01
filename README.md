# orienteering-map-workflow
Workflow notes for preparing orienteering base maps with QGIS and OpenOrienteering Mapper.
Orienteering Map Workflow (QGIS + OpenOrienteering Mapper)

This repository documents the workflow I use to prepare a base map for an orienteering map from digital terrain model (DTM) data prior to fieldwork.
The map files themselves (.omap, .dxf, and map images/exports) are intentionally excluded while drafting and fieldwork are in progress.

Tools

• QGIS (DTM preparation and contour generation)
• OpenOrienteering Mapper (drafting and ISOM symbolization)

Workflow

1. Merge elevation tiles: Combine the relevant DTM tiles in EPSG:25832 (ETRS89 / UTM zone 32N) into a single Virtual Raster (VRT).
2. Generate contours: Extract contours from the VRT layer with a 2.5 m interval and attribute name ELEV.
3. Select form lines: Filter the 2.5 m intermediate contours using the expression:sql
round("ELEV" * 10) % 50 != 0

4. Simplify and smooth:
	• Simplify geometry using Distance (Douglas–Peucker) with a 0.4 m tolerance (selected features only).
	• Smooth geometries with 2 iterations and an offset of 0.25.
5. Export to DXF: Export the smoothed layer as AutoCAD DXF in EPSG:25832 with No symbology and extent limited to the current map canvas.
6. Import into OpenOrienteering Mapper:
	• Always save a separate test copy of the .omap file before importing.
	• Import the DXF using georeferenced coordinates and map the line symbol to 103.0 Form line.
7. Cleanup and fieldwork: Remove unnecessary form lines (especially across open marshes) and verify details on bare ground in the spring.

Status

• Digital base map and form lines prepared.
• Bare-ground fieldwork planned for the spring.
