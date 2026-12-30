# awesome-map-gis

[日本語 README](README.ja.md)

Useful maps / GIS tools and resources — desktop GIS, web mapping libraries, open data, cloud platforms, and Japan-focused geospatial services.

Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## OpenStreetMap

Crowd-sourced world map data, editing tools, and extracts. Start here for free basemap data and community tooling.

- https://www.openstreetmap.org/
- https://wiki.openstreetmap.org/
- https://overpass-turbo.eu/ — interactive Overpass API query editor
- https://www.geofabrik.de/data/download.html — regional OSM extracts
- https://nominatim.org/ — OSM-based geocoding
- https://github.com/osmlab/awesome-openstreetmap ![](https://shvyac.github.io/b/osmlab/awesome-openstreetmap.svg)

## Desktop GIS

### QGIS
Leading free/open-source desktop GIS — editing, cartography, analysis, and a large plugin ecosystem. QGIS 4.0 (Qt6-based) was released in March 2026; the latest feature release is 4.4 (November 2026), the long-term release candidate for the 4.x series; 3.44 remains the current LTR.

- https://qgis.org/
- https://docs.qgis.org/
- https://github.com/qgis/QGIS ![](https://shvyac.github.io/b/qgis/QGIS.svg)
- https://changelog.qgis.org/ — release changelogs (4.x series)

### GRASS (formerly GRASS GIS)
OSGeo raster/vector analysis suite, rebranded as “GRASS” in 2025 (current series 8.5; 8.5.0 released May 2026); also available via QGIS Processing.

- https://grass.osgeo.org/
- https://github.com/OSGeo/grass ![](https://shvyac.github.io/b/OSGeo/grass.svg)

### MapWindow Open Source GIS
Windows-friendly open-source GIS desktop and related projects. The website is no longer actively updated (last copyright 2022); downloads and code are on GitHub.

- https://www.mapwindow.org/
- https://github.com/MapWindow
- https://github.com/MapWindow/MapWindow5 ![](https://shvyac.github.io/b/MapWindow/MapWindow5.svg)

### RustGIS
Fast, free, open-source GIS written in pure Rust (Apache-2.0) from opengeos — runs as a desktop app (Windows / macOS / Linux) and in the browser via WebAssembly; vector, raster and LiDAR data, 1,000+ geoprocessing tools, layouts, WebAssembly plugins, and a built-in AI assistant. Young but fast-moving project (first release Oct 2026; v0.11.0, December 2026, adds a coordinate-system catalog window, point clustering and richer symbology, following the configurable AI Assistant and QGIS print-layout import of v0.10.0).

- https://rustgis.app/
- https://web.rustgis.app/ — browser version
- https://github.com/opengeos/RustGIS ![](https://shvyac.github.io/b/opengeos/RustGIS.svg)

### GeoLibre
Lightweight, cloud-native GIS platform from opengeos, built on MapLibre GL JS, DuckDB and Tauri — runs in the web browser, as a desktop app, on mobile, and inside Jupyter notebooks; plugin marketplace, in-browser geoprocessing via WebAssembly ([geolibre-rust](https://github.com/opengeos/geolibre-rust) ![](https://shvyac.github.io/b/opengeos/geolibre-rust.svg)), and an R interface.

- https://geolibre.app/
- https://github.com/opengeos/GeoLibre ![](https://shvyac.github.io/b/opengeos/GeoLibre.svg)

## ArcGIS / Esri

Commercial GIS platform (desktop, online, developer APIs) and community awesome list.

- https://developers.arcgis.com/
- https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview
- https://github.com/Esri/awesome-arcgis-developers ![](https://shvyac.github.io/b/Esri/awesome-arcgis-developers.svg)

## Cloud & commercial map platforms

### Mapbox
Vector-tile maps, GL SDKs, geocoding, and navigation APIs.

- https://www.mapbox.com/
- https://docs.mapbox.com/

### Google Maps Platform
Maps, Places, Routes, and related developer APIs.

- https://developers.google.com/maps?hl=ja
- https://developers.google.com/maps

### Azure Maps (successor to Bing Maps for Enterprise)
Microsoft’s current maps / geospatial APIs. Bing Maps for Enterprise is deprecated — migrate to Azure Maps.

- https://learn.microsoft.com/en-us/azure/azure-maps/
- https://learn.microsoft.com/en-us/azure/azure-maps/migrate-bing-maps-overview

### MapTiler / OpenMapTiles / Stadia / Thunderforest
Hosted or self-hostable basemap tiles and styles.

- https://www.maptiler.com/
- https://openmaptiles.org/
- https://stadiamaps.com/
- https://www.thunderforest.com/

### OpenFreeMap
Free, open-source hosting of OpenStreetMap vector tiles and styles for MapLibre — public instance with no API key or registration, weekly planet updates, or self-host the whole stack.

- https://openfreemap.org/
- https://github.com/hyperknot/openfreemap ![](https://shvyac.github.io/b/hyperknot/openfreemap.svg)

## Web mapping libraries

### Leaflet
Lightweight, widely used JS library for interactive raster-tile maps.

- https://leafletjs.com/

### MapLibre GL JS
Open-source WebGL vector-tile maps (community fork of Mapbox GL JS). Current major version is v6; supports both MVT and the new MapLibre Tile (MLT) format.

- https://maplibre.org/
- https://github.com/maplibre/maplibre-gl-js/releases — release notes

### OpenLayers
Full-featured JS mapping library — projections, WMS/WFS, editing, enterprise GIS in the browser.

- https://openlayers.org/

### CesiumJS
3D globe / terrain visualization in the browser.

- https://cesium.com/platform/cesiumjs/

### deck.gl / kepler.gl
Large-scale WebGL data visualization and no-code geospatial exploration.

- https://deck.gl/
- https://kepler.gl/

### Turf.js
Client-side geospatial analysis in JavaScript.

- https://turfjs.org/

### Lonboard
Fast, interactive deck.gl-based vector data visualization in Jupyter, built on GeoArrow/GeoParquet.

- https://developmentseed.org/lonboard/latest/
- https://github.com/developmentseed/lonboard ![](https://shvyac.github.io/b/developmentseed/lonboard.svg)

## Spatial data stack

### GDAL / OGR
Swiss-army knife for raster/vector format conversion and processing.

- https://gdal.org/
- https://github.com/OSGeo/gdal ![](https://shvyac.github.io/b/OSGeo/gdal.svg)

### PostGIS
Spatial extension for PostgreSQL — storage, indexes, and spatial SQL.

- https://postgis.net/

### DuckDB Spatial
In-process spatial SQL for DuckDB — reads GeoParquet, GDAL formats, and remote files without a server.

- https://duckdb.org/docs/current/core_extensions/spatial/overview

### Apache Sedona
Spatial processing at any scale — SedonaDB (single-node), SedonaSpark, SedonaFlink, and SedonaSnow (Snowflake); vector and raster SQL/Python APIs.

- https://sedona.apache.org/
- https://github.com/apache/sedona ![](https://shvyac.github.io/b/apache/sedona.svg)

### PROJ
Coordinate reference systems and transformations.

- https://proj.org/

### GeoServer
Open-source server for OGC services (WMS, WFS, WMTS, and more).

- https://geoserver.org/

### Martin
Fast Rust vector-tile server from the MapLibre project — serves PostGIS tables/functions, PMTiles, MBTiles, COG, GeoJSON, and GeoParquet; includes `martin-cp` for tile generation and `mbtiles` tooling. Martin 2.0 (December 2026) brings a redesigned web UI with a built-in style editor.

- https://maplibre.org/martin/
- https://github.com/maplibre/martin ![](https://shvyac.github.io/b/maplibre/martin.svg)

### Valhalla
Open-source routing engine for OpenStreetMap data — turn-by-turn directions, isochrones, time-distance matrices and map matching, using tiled routing data.

- https://valhalla.github.io/valhalla/
- https://github.com/valhalla/valhalla ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/valhalla/valhalla.svg)

### Python geospatial
GeoPandas, Shapely, Rasterio, Folium for analysis and quick map notebooks; leafmap for interactive mapping and geospatial analysis in Jupyter with minimal code; GeoAI for applying deep learning (segmentation, object detection, change detection, foundation models) to satellite / aerial imagery.

- https://geopandas.org/
- https://shapely.readthedocs.io/
- https://rasterio.readthedocs.io/
- https://python-visualization.github.io/folium/latest/
- https://leafmap.org/ — leafmap
- https://github.com/opengeos/leafmap ![](https://shvyac.github.io/b/opengeos/leafmap.svg)
- https://github.com/opengeos/geoai ![](https://shvyac.github.io/b/opengeos/geoai.svg) — GeoAI: artificial intelligence for geospatial data (PyTorch-based)

### Formats & tiling

- https://geojson.org/ — GeoJSON
- https://geoparquet.org/ — GeoParquet, columnar geospatial format on Apache Parquet (v2.0, released November 2026, is built on Parquet’s native geometry/geography types)
- https://parquet.apache.org/blog/2026/02/13/native-geospatial-types-in-apache-parquet/ — native GEOMETRY / GEOGRAPHY logical types in Apache Parquet (the foundation of GeoParquet 2.0)
- https://geoparquet.io/ — geoparquet-io (`gpio`): CLI + Python API to convert, validate, and optimize GeoParquet (Hilbert sorting, bbox, partitioning)
- https://pmtiles.io/ — single-file PMTiles archives
- https://protomaps.com/ — open map tiles on PMTiles
- https://github.com/felt/tippecanoe ![](https://shvyac.github.io/b/felt/tippecanoe.svg) — Tippecanoe: build vector tilesets (MBTiles / PMTiles) from large GeoJSON, FlatGeobuf or CSV collections; actively maintained fork by Felt
- https://github.com/onthegomap/planetiler ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/onthegomap/planetiler.svg) — Planetiler: builds planet-scale vector tilesets (MBTiles / PMTiles) from OpenStreetMap and other sources quickly on a single machine
- https://github.com/mbloch/mapshaper ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/mbloch/mapshaper.svg) — Mapshaper: edit, simplify and convert Shapefile, GeoJSON, TopoJSON and CSV from the command line or in the browser
- https://maplibre.org/maplibre-tile-spec/ — MapLibre Tile (MLT): column-oriented vector tile format, successor to MVT (announced Jan 2026; supported in MapLibre GL JS / Native)
- https://h3geo.org/ — Uber H3 hexagonal hierarchical grid
- https://stacspec.org/ — STAC (SpatioTemporal Asset Catalog): common JSON spec for describing and searching satellite imagery and other geospatial assets (v1.1; also an OGC Community Standard)
- https://github.com/radiantearth/stac-spec ![](https://shvyac.github.io/b/radiantearth/stac-spec.svg)

## Japan / 日本の地理空間情報

### 地理院地図・タイル
国土地理院のベースマップとタイル一覧。出典明示で利用可能なものが多い。2026年9月に中・小縮尺タイルがリニューアルされた。

- https://maps.gsi.go.jp/
- https://maps.gsi.go.jp/development/ichiran.html — 地理院タイル一覧

### オープンデータ・基盤
国土数値情報、G空間情報センター、政府オープンデータ、PLATEAU など。

- https://nlftp.mlit.go.jp/ — 国土数値情報ダウンロード
- https://front.geospatial.jp/ — G空間情報センター（ポータル）
- https://www.geospatial.jp/ckan/dataset — G空間情報センター データセット検索
- https://data.e-gov.go.jp/info/ja — e-Govデータポータル（旧 DATA GO JP / data.go.jp、デジタル庁）
- https://www.mlit.go.jp/plateau/ — Project PLATEAU（3D都市モデル）
- https://github.com/carrabre/japan-tea-regions-geo-data ![](https://shvyac.github.io/b/carrabre/japan-tea-regions-geo-data.svg) — 日本の主要茶産地19都府県の地理空間データセット（RFC 7946 GeoJSON・CSV・JSON・新茶収穫カレンダー、農林水産省「作物統計」PDL 1.0準拠、CC BY 4.0）

## Open data & imagery

- https://koreaves.com/gis/ — KoreAves: free South Korean bird occurrence evidence explorer with linked source records and regional maps (English/Korean; observational sampling limitations apply)

- https://overturemaps.org/ — Overture Maps Foundation: open global map data (buildings, places, transportation, etc.) distributed as GeoParquet
- https://docs.overturemaps.org/ — Overture schema, release notes, and access guides
- https://www.naturalearthdata.com/ — Natural Earth public-domain cultural/physical data
- https://opentopography.org/ — high-res topography / DEM access
- https://www.gebco.net/ — GEBCO bathymetry
- https://mapterhorn.com/ — Mapterhorn: open-data global terrain (elevation) tiles distributed as PMTiles for web maps (MapLibre terrain / hillshading)
- https://github.com/mapterhorn/mapterhorn ![](https://shvyac.github.io/b/mapterhorn/mapterhorn.svg)
- https://earthengine.google.com/ — Google Earth Engine
- https://developers.google.com/earth-engine
- https://www.hotosm.org/ — Humanitarian OpenStreetMap Team

## .NET / XAML map control

XAML Map Control for WPF / UWP / WinUI map UI.

- https://github.com/ClemensFischer/XAML-Map-Control ![](https://shvyac.github.io/b/ClemensFischer/XAML-Map-Control.svg)

## Standards & community

- https://www.ogc.org/ — Open Geospatial Consortium (OGC) (formerly opengeospatial.org, which now redirects here)
- https://felt.com/ — cloud-native, collaborative GIS platform for maps, apps, and dashboards

## Related awesome lists

- https://github.com/osmlab/awesome-openstreetmap ![](https://shvyac.github.io/b/osmlab/awesome-openstreetmap.svg)
- https://github.com/Esri/awesome-arcgis-developers ![](https://shvyac.github.io/b/Esri/awesome-arcgis-developers.svg)

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
