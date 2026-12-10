# GIS reference data

The raw directory contains NWIC district and river source files tracked with Git LFS. This directory also includes the APSAC discovery and WMS catalogue JSON files. Follow the [GIS setup guide](../../GIS-INSTALL.md) to import application-ready layers.

The discovery and import tools write these files.
- `source-discovery.json` — APSAC WFS feature-type discovery report.
- `apsac-wms-catalogue.json` — exact WMS layers and service status.
- `districts.geojson` — verified Krishna and NTR district geometries from APSAC WFS.
- `osm-roads-water.geojson` — OSM road and waterway vectors queried using the imported district geometries.
- `layer-manifest.json` — provider, date, licence, feature counts and SHA-256 metadata.

Do not manually draw or invent district boundary polygons. Reference geometry is not title evidence.
