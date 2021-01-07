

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

## Workflow Check List Wtih Gdal2Tiles:

**Vrt:**
- [x] Nodata /  Alpha Channel difference - **Using nodata**
- [x] Create vrt file from s3 stored tifs - **gdalbuildvrt cannot locate tif files that are stored in s3**

**Gdal2Tiles:**
- [x] MapProxy render performance
- [x] Mixed format support? PNG/JPEG - **gdal2tiles supports only png format , theres some community forks to gdal2tiles.py with ability to choose jpeg format but not mixed**
- [x] Resampling method (average, near, bilinear, cubic, cubicspline, lanczos, antialias, mode, max, min, med, q1, q3) 
- [x] Type of PNG , Byte etc.. - **RGB Color**
- [x] Examining the amount of work time at different levels:
       [x] 0-12: **10min**
       [x] 13: **9min**
       [x] 14: **12min**
       [x] 15: **14min**
       [x] 16: **18min**
       [x] 17: **55mins**
       [x] 18: **3hours**
      

**Zoom levels & Overviews:**
- [x] Generate max zoom level according to the resolution level of the layer - **gdal2tiles service will contain some logic to compare resolution level to zoom level tiles requested.**

**MapProxy:**
- [ ] Is there any limit of layers per mosaic

**Vrt file is necessary for make a virtual mosaic for the discrete layers file and then run gdal2tiles.py to generate the tiles from the whole discete for the all zoom level **

gdal useful scripts:

gdalbuildvrt:
gdalbuildvrt -vrtnodata 0 -a_srs EPSG:4326 -r bilinear fullpath/to/create/.vrt fullpath/to/stored/files/*.tif

gdal2tiles:
gdal2tiles.py nodata.vrt -s EPSG:4326 -z 0-12 -p geodetic --tmscompatible