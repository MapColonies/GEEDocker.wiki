
## Caching of WMS tiles - way to increase performance

### GeoWebCache - [User Manual](https://docs.geoserver.org/stable/en/user/geowebcache/index.html)

**Tile caching:**
- [Tile Layers](https://docs.geoserver.org/stable/en/user/geowebcache/webadmin/layers.html#gwc-webadmin-layers) - Which layers in GeoServer are also available as tiled (cached) layers.
- [Caching Defaults](https://docs.geoserver.org/stable/en/user/geowebcache/webadmin/defaults.html#gwc-webadmin-defaults) - Sets the global options for the caching service
- [GridSets](https://docs.geoserver.org/stable/en/user/geowebcache/webadmin/gridsets.html#gwc-webadmin-gridsets) - Available gridsets for the tile caches, with the ability to add, edit, and delete.
- [Disk Quotas](https://docs.geoserver.org/stable/en/user/geowebcache/webadmin/diskquotas.html#gwc-webadmin-diskquotas) - Sets the options for tile cache management on disk
- [BlobStores](https://docs.geoserver.org/stable/en/user/geowebcache/webadmin/blobstores.html#gwc-webadmin-blobstores) - Configure how and where GeoWebCache will store its cached data


***

**Using GWC (GeoWebCache)**
- Enabled direct integration with WMS 
- Configure how to use gwc endpoint with wms request _'/gwc/service/wms'_
- Automate the process of requesting tiles from the initial requests by 'seed' the cache
- Support for custom projection
- In-Memory cache - Disabled by default, must first be configured to use it - [Configure in-memory cache](https://docs.geoserver.org/stable/en/user/geowebcache/webadmin/defaults.html#gwc-webadmin-defaults)
- Seeding 


***
**ImageMosaic Plugin**

- Load GeoTiffs into [ImageMosaic](https://docs.geoserver.org/stable/en/user/data/raster/imagemosaic/) , [REST](https://docs.geoserver.org/latest/en/user/rest/imagemosaic.html)

ImageMosaic **_ REST Api_**

**Create new mosaic**

header: Content-Type text/plain
PUT file:///path/to/folder
http://localhost:8080/geoserver/rest/workspaces/cite/coveragestores/{Mosaic-Name}/external.imagemosaic

**Update existing mosaic - Harvest (or reharvest) a single file into the mosaic **

header: Content-Type text/plain
POST file:///path/to/file/
http://localhost:8080/geoserver/rest/workspaces/cite/coveragestores/{Existing-Mosaic-Name}/external.imagemosaic

Output/Input transparent color by Api: 
example:
PUT http://localhost:8080/geoserver/rest/workspaces/cite/coveragestores/tompson/coverages/tompson.xml
`<coverage>
<parameters>
<entry>
<string>OutputTransparentColor</string>
<string>#000000</string>
</entry>
</parameters>
</coverage>`
header: text/xml







***

**Mosiac Masks:**

[RasterSymbolizer](https://docs.geoserver.org/latest/en/user/styling/sld/reference/rastersymbolizer.html)
Style can be define by [SLD](https://docs.geoserver.org/stable/en/user/styling/sld/introduction.html) (Styled Layer Descriptor) file and use it in url:
`localhost:8080/geoserver/.../.../?...&style={sld_filename}`


OPTION 2:
connection params are available while publish a new ImageMosaic: [Link](https://github.com/MapColonies/GEEDocker/issues/38#issuecomment-737153017)

OPTION 3 (recommended) -
- Use GDAL to build mask with ['nearblack'](https://gdal.org/programs/nearblack.html)
- Geoserver supports External/Internal mask per layer - [Raster Mask](https://docs.geoserver.org/latest/en/user/tutorials/imagemosaic_footprint/imagemosaic_footprint.html)

***

**Layer's Order:**

Option 1:

Layer's render order can be define in the 'indexer.properties' file.
in order to declare it, we have to set an attribute, example:
`PropertyCollectors=CRSExtractorSPI(crs),ResolutionExtractorSPI(resolution)`
 
Click for more [Property Collectors](https://git.infosys.ifv.systems/Dmitri.Sirobokov/geoserver_fork/-/blob/aabaa26a33eb3dd25fbfa0341f139542ff9cafdc/doc/en/user/source/data/raster/imagemosaic/configuration.rst) options

Option 2:

[Layer Groups](https://docs.geoserver.org/latest/en/user/data/webadmin/layergroups.html) , 
in order to define the layers render order, we can use 'layer group' to manage it.

[REST Api](https://docs.geoserver.org/latest/en/user/rest/layergroups.html)















