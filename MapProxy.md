

All configurations examples: [link](https://mapproxy.org/docs/latest/configuration.html)


***

[Services:](https://mapproxy.org/docs/latest/services.html)

The following services are available:

   - Web Map Service (OGC WMS) and WMS-C

   - Tiled Map Services (TMS)

   - Keyhole Markup Language (OGC KML)

   - Web Map Tile Services (WMTS)

***

[Sources:](https://mapproxy.org/docs/latest/sources.html)

MapProxy supports the following sources:

    - WMS

    - ArcGIS REST API

    - Tiles

    - Mapserver

    - Mapnik

    - Debug

***

[Caches:](https://mapproxy.org/docs/latest/caches.html)

   - file

   - mbtiles

   - sqlite

   - **geopackage** - MapProxy supports read tiles from geopackges (**file system only**)

   - couchdb

   - riak

   - redis

   - **s3** - MapProxy supports read tiles that are stored in S3 (**directory only, gpkg in s3 is not sopported**)

   - compact


***

[Seeding](https://mapproxy.org/docs/latest/seed.html) - The MapProxy creates all tiles on demand. To improve the performance for commonly requested areas it is possible to pre-generate these tiles


***

Combined Layers (Mosaic):

example:

_layers:
  - name: nirsgpkg
    title: somegkpg
    sources: [somegpkg]
  - name: ourgpkg2
    title: genareted geopackage
    sources: [somegpkg21]
  - name: combined_layers
    title: combined
    sources: [combined_caches]
  - name: newdir1
    title: somenewdir
    sources: [newdir]

caches:
  somegpkg:
    sources: []
    grids: [somegrid]
    format: mixed
    request_format: image/png
    upscale_tiles: 15
    cache:
      type: geopackage
      filename: /mapproxy/cache_data/geo.gpkg
      table_name: O_ihud_w84geo_Nov04_Apr20_gpkg_15_0
  somegpkg21:
    sources: []
    grids: [somegrid]
    format: mixed
    request_format: image/png
    upscale_tiles: 17
    cache: 
      type: geopackage
      filename: /mapproxy/cache_data/overs.gpkg
      table_name: overs
  combined_caches:
    grids: [somegrid]
    sources: [somegpkg, somegpkg21]_