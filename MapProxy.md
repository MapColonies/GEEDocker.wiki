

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

   - **s3** - MapProxy supports read tiles that are stored in S3: (**directory only, ## gpkg in s3 is not sopported**)

     example:

    ** define the credentials:**

     _globals:

  cache:

    s3:
      region_name: us-west-2

      profile_name: default

      endpoint_url: https://s3.us-west-2.amazonaws.com

      bucket_name: mapping-images_
      
**  define directory:**

  s3test:

    sources: []

    grids: [somegrid]

    cache:

      type: s3

      directory: /geo/

      directory_layout: tms_
   



   - compact


***

[Seeding](https://mapproxy.org/docs/latest/seed.html) - The MapProxy creates all tiles on demand. To improve the performance for commonly requested areas it is possible to pre-generate these tiles


***

Combined Layers (Mosaic):

MapProxy can merge layers that are stored (cached, source, etc..)
example:

_  combined_caches:

    grids: [somegrid]

    sources: [somegpkg, somegpkg21]`_ - **Layer's visual order is from left to right** _


***

## performance tests:

**Local gpkg:**

[Performance result](https://github.com/MapColonies/GEEDocker/issues/40#issuecomment-748867624)


***

## Recommendatios:

- Consider recode mapproxy supports to read GPKG in S3 (not supported atm).
- Consider to support read of generated tiles (directory) ** from s3 ** and the consequences of this type of work.
- Working with GPKG requires Alpha Channel as part of the data
- ** MapProxy is an Proxy Tool , it cannot publish a standard raster files that is not a cached structure **