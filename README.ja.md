# awesome-map-gis（日本語）

[English README](README.md)

地図・GIS の便利なツールとリソース集 — デスクトップ GIS、Web 地図ライブラリ、オープンデータ、クラウドプラットフォーム、日本向けの地理空間情報サービス。

バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## OpenStreetMap

クラウドソーシングで作られる世界地図データ、編集ツール、データ抽出。無料のベースマップデータやコミュニティツールはまずここから。

- https://www.openstreetmap.org/
- https://wiki.openstreetmap.org/
- https://overpass-turbo.eu/ — Overpass API の対話型クエリエディタ
- https://www.geofabrik.de/data/download.html — 地域別の OSM データ抽出
- https://nominatim.org/ — OSM ベースのジオコーディング
- https://github.com/osmlab/awesome-openstreetmap ![](https://shvyac.github.io/b/osmlab/awesome-openstreetmap.svg)

## デスクトップ GIS

### QGIS
代表的なフリー／オープンソースのデスクトップ GIS — 編集、地図作成、解析、豊富なプラグイン。QGIS 4.0（Qt6 ベース）は 2026年3月にリリース、最新の機能リリースは 4.4（2026年11月、4.x 系の長期リリース（LTR）候補）。現行の LTR は 3.44。

- https://qgis.org/
- https://docs.qgis.org/
- https://github.com/qgis/QGIS ![](https://shvyac.github.io/b/qgis/QGIS.svg)
- https://changelog.qgis.org/ — リリース変更履歴（4.x 系）

### GRASS（旧 GRASS GIS）
OSGeo のラスター／ベクター解析スイート。2025年に「GRASS」へ名称変更（現行 8.5 系、8.5.0 は 2026年5月リリース）。QGIS の Processing からも利用可能。

- https://grass.osgeo.org/
- https://github.com/OSGeo/grass ![](https://shvyac.github.io/b/OSGeo/grass.svg)

### MapWindow Open Source GIS
Windows で使いやすいオープンソースのデスクトップ GIS と関連プロジェクト。Web サイトは更新が止まっている（最終コピーライト 2022年）。ダウンロードとコードは GitHub にある。

- https://www.mapwindow.org/
- https://github.com/MapWindow
- https://github.com/MapWindow/MapWindow5 ![](https://shvyac.github.io/b/MapWindow/MapWindow5.svg)

### RustGIS
opengeos による純 Rust 製の高速・無料・オープンソース GIS（Apache-2.0）— デスクトップアプリ（Windows / macOS / Linux）としても、WebAssembly でブラウザ上でも動作。ベクター・ラスター・LiDAR データ、1,000 以上のジオプロセシングツール、レイアウト、WebAssembly プラグイン、AI アシスタントを内蔵。若いが開発が活発なプロジェクト（初リリースは 2026年10月、2026年12月の v0.11.0 で座標系カタログのウィンドウ、ポイントのクラスター表示、シンボル表現の強化を追加。直前の v0.10.0 では AI アシスタントの設定機能と QGIS 印刷レイアウトの取り込みに対応）。

- https://rustgis.app/
- https://web.rustgis.app/ — ブラウザ版
- https://github.com/opengeos/RustGIS ![](https://shvyac.github.io/b/opengeos/RustGIS.svg)

### GeoLibre
opengeos による軽量なクラウドネイティブ GIS プラットフォーム。MapLibre GL JS・DuckDB・Tauri をベースに、Web ブラウザ、デスクトップアプリ、モバイル、Jupyter ノートブック上で動作。プラグインマーケットプレイス、WebAssembly によるブラウザ内ジオプロセシング（[geolibre-rust](https://github.com/opengeos/geolibre-rust) ![](https://shvyac.github.io/b/opengeos/geolibre-rust.svg)）、R インターフェースも提供。

- https://geolibre.app/
- https://github.com/opengeos/GeoLibre ![](https://shvyac.github.io/b/opengeos/GeoLibre.svg)

## ArcGIS / Esri

商用 GIS プラットフォーム（デスクトップ、オンライン、開発者向け API）とコミュニティの awesome リスト。

- https://developers.arcgis.com/
- https://www.esri.com/en-us/arcgis/products/arcgis-pro/overview
- https://github.com/Esri/awesome-arcgis-developers ![](https://shvyac.github.io/b/Esri/awesome-arcgis-developers.svg)

## クラウド・商用地図プラットフォーム

### Mapbox
ベクタータイル地図、GL SDK、ジオコーディング、ナビゲーション API。

- https://www.mapbox.com/
- https://docs.mapbox.com/

### Google Maps Platform
Maps、Places、Routes などの開発者向け API。

- https://developers.google.com/maps?hl=ja
- https://developers.google.com/maps

### Azure Maps（Bing Maps for Enterprise の後継）
Microsoft の現行の地図／地理空間 API。Bing Maps for Enterprise は非推奨 — Azure Maps へ移行を。

- https://learn.microsoft.com/en-us/azure/azure-maps/
- https://learn.microsoft.com/en-us/azure/azure-maps/migrate-bing-maps-overview

### MapTiler / OpenMapTiles / Stadia / Thunderforest
ホスティング型またはセルフホスト可能なベースマップのタイルとスタイル。

- https://www.maptiler.com/
- https://openmaptiles.org/
- https://stadiamaps.com/
- https://www.thunderforest.com/

### OpenFreeMap
OpenStreetMap ベクタータイルとスタイルを MapLibre 向けに無料配信するオープンソースのサービス — 公開インスタンスは API キー・登録不要で毎週プラネットを更新。スタック一式のセルフホストも可能。

- https://openfreemap.org/
- https://github.com/hyperknot/openfreemap ![](https://shvyac.github.io/b/hyperknot/openfreemap.svg)

## Web 地図ライブラリ

### Leaflet
軽量で広く使われている、インタラクティブなラスタータイル地図用 JS ライブラリ。

- https://leafletjs.com/

### MapLibre GL JS
オープンソースの WebGL ベクタータイル地図（Mapbox GL JS のコミュニティフォーク）。現行メジャーバージョンは v6。MVT と新しい MapLibre Tile（MLT）形式の両方に対応。

- https://maplibre.org/
- https://github.com/maplibre/maplibre-gl-js/releases — リリースノート

### OpenLayers
多機能な JS 地図ライブラリ — 投影法、WMS/WFS、編集など、ブラウザでのエンタープライズ GIS。

- https://openlayers.org/

### CesiumJS
ブラウザでの 3D 地球儀／地形の可視化。

- https://cesium.com/platform/cesiumjs/

### deck.gl / kepler.gl
大規模 WebGL データ可視化と、ノーコードの地理空間データ探索。

- https://deck.gl/
- https://kepler.gl/

### Turf.js
JavaScript によるクライアントサイドの地理空間解析。

- https://turfjs.org/

### Lonboard
GeoArrow/GeoParquet を基盤とした、Jupyter 上で高速・インタラクティブな deck.gl ベースのベクターデータ可視化。

- https://developmentseed.org/lonboard/latest/
- https://github.com/developmentseed/lonboard ![](https://shvyac.github.io/b/developmentseed/lonboard.svg)

## 空間データスタック

### GDAL / OGR
ラスター／ベクターの形式変換と処理の万能ツール。

- https://gdal.org/
- https://github.com/OSGeo/gdal ![](https://shvyac.github.io/b/OSGeo/gdal.svg)

### PostGIS
PostgreSQL の空間拡張 — 格納、インデックス、空間 SQL。

- https://postgis.net/

### DuckDB Spatial
DuckDB のインプロセス空間 SQL — サーバー不要で GeoParquet、GDAL 対応形式、リモートファイルを読み込める。

- https://duckdb.org/docs/current/core_extensions/spatial/overview

### Apache Sedona
あらゆる規模の空間処理 — SedonaDB（シングルノード）、SedonaSpark、SedonaFlink、SedonaSnow（Snowflake）。ベクター／ラスターの SQL・Python API。

- https://sedona.apache.org/
- https://github.com/apache/sedona ![](https://shvyac.github.io/b/apache/sedona.svg)

### PROJ
座標参照系と座標変換。

- https://proj.org/

### GeoServer
OGC サービス（WMS、WFS、WMTS など）を提供するオープンソースのサーバー。

- https://geoserver.org/

### Martin
MapLibre プロジェクトの高速な Rust 製ベクタータイルサーバー — PostGIS のテーブル／関数、PMTiles、MBTiles、COG、GeoJSON、GeoParquet を配信。タイル生成用の `martin-cp` と `mbtiles` ツールも同梱。Martin 2.0（2026年12月）で Web UI を刷新し、スタイルエディタを内蔵。

- https://maplibre.org/martin/
- https://github.com/maplibre/martin ![](https://shvyac.github.io/b/maplibre/martin.svg)

### Valhalla
OpenStreetMap データ向けのオープンソース経路探索エンジン — ターンバイターン案内、到達圏（アイソクローン）、時間・距離マトリクス、マップマッチングに対応。タイル分割された経路データを使用。

- https://valhalla.github.io/valhalla/
- https://github.com/valhalla/valhalla ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/valhalla/valhalla.svg)

### Python 地理空間ライブラリ
解析や手軽な地図ノートブック向けの GeoPandas、Shapely、Rasterio、Folium。leafmap は Jupyter 上で最小限のコードによるインタラクティブな地図作成と地理空間解析を行える。GeoAI は衛星・航空画像に深層学習（セグメンテーション、物体検出、変化検出、基盤モデル）を適用する。

- https://geopandas.org/
- https://shapely.readthedocs.io/
- https://rasterio.readthedocs.io/
- https://python-visualization.github.io/folium/latest/
- https://leafmap.org/ — leafmap
- https://github.com/opengeos/leafmap ![](https://shvyac.github.io/b/opengeos/leafmap.svg)
- https://github.com/opengeos/geoai ![](https://shvyac.github.io/b/opengeos/geoai.svg) — GeoAI：地理空間データのための AI（PyTorch ベース）

### フォーマットとタイル

- https://geojson.org/ — GeoJSON
- https://geoparquet.org/ — GeoParquet：Apache Parquet 上の列指向地理空間フォーマット（2026年11月リリースの v2.0 は Parquet ネイティブの geometry / geography 型が基盤）
- https://parquet.apache.org/blog/2026/02/13/native-geospatial-types-in-apache-parquet/ — Apache Parquet ネイティブの GEOMETRY / GEOGRAPHY 論理型（GeoParquet 2.0 の基盤）
- https://geoparquet.io/ — geoparquet-io（`gpio`）：GeoParquet の変換・検証・最適化（Hilbert ソート、bbox、パーティショニング）を行う CLI + Python API
- https://pmtiles.io/ — 単一ファイルの PMTiles アーカイブ
- https://protomaps.com/ — PMTiles によるオープンな地図タイル
- https://github.com/felt/tippecanoe ![](https://shvyac.github.io/b/felt/tippecanoe.svg) — Tippecanoe：大量の GeoJSON / FlatGeobuf / CSV からベクタータイルセット（MBTiles / PMTiles）を生成。Felt が保守する活発なフォーク
- https://github.com/onthegomap/planetiler ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/onthegomap/planetiler.svg) — Planetiler：OpenStreetMap などから全球規模のベクタータイルセット（MBTiles / PMTiles）を 1 台のマシンで高速に生成
- https://github.com/mbloch/mapshaper ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/mbloch/mapshaper.svg) — Mapshaper：Shapefile / GeoJSON / TopoJSON / CSV の編集・簡素化・変換ツール（コマンドライン／ブラウザ）
- https://maplibre.org/maplibre-tile-spec/ — MapLibre Tile（MLT）：MVT の後継となる列指向ベクタータイル形式（2026年1月発表、MapLibre GL JS / Native が対応）
- https://h3geo.org/ — Uber H3 六角形階層グリッド
- https://stacspec.org/ — STAC（SpatioTemporal Asset Catalog）：衛星画像などの地理空間アセットを記述・検索するための共通 JSON 仕様（v1.1、OGC Community Standard でもある）
- https://github.com/radiantearth/stac-spec ![](https://shvyac.github.io/b/radiantearth/stac-spec.svg)

## 日本の地理空間情報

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

## オープンデータと画像

- https://koreaves.com/gis/ — KoreAves：関連する情報源の記録と地域別地図を備えた、韓国の野鳥の出現情報を調べられる無料の探索ツール（英語／韓国語。観察によるサンプリングの制限があります）
- https://overturemaps.org/ — Overture Maps Foundation：GeoParquet で配布される全球のオープン地図データ（建物、施設（places）、交通など）
- https://docs.overturemaps.org/ — Overture のスキーマ、リリースノート、アクセスガイド
- https://www.naturalearthdata.com/ — Natural Earth：パブリックドメインの人文・自然データ
- https://opentopography.org/ — 高解像度地形データ／DEM へのアクセス
- https://www.gebco.net/ — GEBCO 海底地形
- https://mapterhorn.com/ — Mapterhorn：Web 地図向けに PMTiles で配布される全球のオープン地形（標高）タイル（MapLibre の地形表示・陰影起伏）
- https://github.com/mapterhorn/mapterhorn ![](https://shvyac.github.io/b/mapterhorn/mapterhorn.svg)
- https://earthengine.google.com/ — Google Earth Engine
- https://developers.google.com/earth-engine
- https://www.hotosm.org/ — Humanitarian OpenStreetMap Team

## .NET / XAML 地図コントロール

WPF / UWP / WinUI の地図 UI 向け XAML Map Control。

- https://github.com/ClemensFischer/XAML-Map-Control ![](https://shvyac.github.io/b/ClemensFischer/XAML-Map-Control.svg)

## 標準化とコミュニティ

- https://www.ogc.org/ — Open Geospatial Consortium（OGC）（旧 opengeospatial.org、現在はこちらへリダイレクト）
- https://felt.com/ — 地図・アプリ・ダッシュボードを共同編集できるクラウドネイティブな GIS プラットフォーム

## 関連する awesome リスト

- https://github.com/osmlab/awesome-openstreetmap ![](https://shvyac.github.io/b/osmlab/awesome-openstreetmap.svg)
- https://github.com/Esri/awesome-arcgis-developers ![](https://shvyac.github.io/b/Esri/awesome-arcgis-developers.svg)

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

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
