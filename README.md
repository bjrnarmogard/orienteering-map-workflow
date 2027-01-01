# orienteering-map-workflow
Workflow notes for preparing orienteering base maps with QGIS and OpenOrienteering Mapper.
Orienteering Map Workflow (QGIS + OpenOrienteering Mapper)

Orienteering Map Workflow (hoydedata.no + QGIS + OpenOrienteering Mapper)

This repository documents my step-by-step workflow for creating an orienteering base map from elevation data prior to bare-ground fieldwork.
Map files (.omap, .ocd, .dxf), elevation tiles, and map images are intentionally excluded while drafting and fieldwork are in progress.

Tools and Data Sources

• hoydedata.no (source for Digital Terrain Model / DTM elevation tiles)
• QGIS (merging DTM tiles, contour extraction, filtering, simplification, and smoothing)
• OpenOrienteering Mapper (drafting and ISOM symbolization)

Step-by-Step Workflow

1. Order DTM data from hoydedata.no: Selected the target area on hoydedata.no, submitted a download request sent to email, waited for the confirmation and download link, and downloaded the DTM tiles (EPSG:25832, ETRS89 / UTM zone 32N).
2. Install QGIS and extract initial contours: Installed QGIS and generated contour lines from the DTM tiles, starting with a 5.0 m contour interval and later moving to 2.5 m to capture both main contours and intermediate form lines.
3. Split the work into sub-areas: Divided the terrain into separate numbered contour batches (Area 1, Area 2, and so on) to keep each working area manageable.
4. Merge DTM tiles into a Virtual Raster (VRT): Combined the relevant DTM tiles in EPSG:25832 into a single VRT layer to avoid seam breaks between tiles.
5. Generate 2.5 m contours: Extracted contours from the VRT layer with a 2.5 m interval and attribute name ELEV.
6. Filter intermediate form lines: Selected only the 2.5 m intermediate form lines using the expression:sql
round("ELEV" * 10) % 50 != 0


7. Simplify and smooth:
	• Simplified geometry using Distance (Douglas–Peucker) with a 0.4 m tolerance (selected features only).
	• Smoothed geometries with 2 iterations and an offset of 0.25.
8. Export to DXF: Exported the smoothed layer as AutoCAD DXF in EPSG:25832 with No symbology and extent limited to the current map canvas.
9. Import into OpenOrienteering Mapper:
	• Saved a separate test copy of the .omap file before importing.
	• Imported the DXF using georeferenced coordinates and mapped the line symbol to 103.0 Form line.
10. Cleanup and fieldwork: Removed unnecessary form lines across open marshes and planned bare-ground fieldwork for the spring.

Status

• Digital base map, 5.0 m contours, and 2.5 m form lines prepared.
• Bare-ground fieldwork planned for the spring.

Tools and References

I use QGIS for preprocessing elevation data (DTM merging, contour extraction, filtering, simplification, and smoothing) before moving to OpenOrienteering Mapper for drafting and ISOM symbolization, since dedicated orienteering map editors are built for cartographic symbols rather than raw raster processing.
• hoydedata.no — source for Digital Terrain Model (DTM) elevation tiles
• QGIS — GIS preprocessing of DTM data and contour export
• OpenOrienteering Mapper — orienteering map drafting and ISOM symbolization
• Norwegian Orienteering Federation – Mapping — national guidance on orienteering mapping and elevation data in Norway
• OMap Wiki – Beginner's Guide — community overview of LiDAR preprocessing tools and OpenOrienteering Mapper
