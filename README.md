# RustGIS SQL Server Spatial Importer

Cross-platform RustGIS Python process plugin for importing vector layers into native SQL Server `geometry` tables.

This repository is the initial v0.1 scaffold. It uses the official RustGIS Python process-plugin protocol. It does not use ArcPy, GDAL, or OGR. Geometry validation and repair use Shapely/GEOS.

## Scope

- Windows and macOS desktop RustGIS.
- Input is a vector layer already loaded in RustGIS. The Python plugin receives its features as GeoJSON through the official process-plugin tool protocol.
- SQL Server native `geometry` columns; no Esri geodatabase registration.
- SQL Server authentication on both platforms. Windows integrated authentication on Windows; Kerberos integrated authentication on macOS when configured.
- Create, append, and replace modes; batch insertion; spatial index; post-import audit.

## Important v0.1 limitations

- RustGIS currently sends tool layer features as GeoJSON. This initial scaffold is suitable for small/medium layers; large datasets need chunked host feature retrieval or a file-backed transfer API before production-scale imports.
- GeoJSON coordinates do not reliably preserve all Z/M semantics. Z/M round-trip is not promised.
- Windows integrated authentication and macOS Kerberos require OS/ODBC setup and need testing on their respective machines.
- Geometry repair uses GEOS `make_valid`; output can change geometry type or dimensionality. Null/empty and unexpected results must be reported, not silently coerced.
- Replace mode uses a staging table and a transaction-aware rename strategy; dependent foreign keys/views may prevent final swap and must be reported.

## Development

See `plugin/README.md` for local setup and tests. The plugin manifest and process protocol follow https://github.com/opengeos/rustgis-python-plugin-template.
