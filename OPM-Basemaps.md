Several raster-based Mars basemaps had been created for the ["Where On Mars?"](https://github.com/openplanetary/opm/tree/gh-pages/exolss) project. In addition to those, we're developing new vector-based basemaps using geospatial datasets stored and managed within [OPM CARTO Builder](https://github.com/openplanetary/opm/wiki/OPM-CARTO-Builder) (e.g: topography, nomenclature, etc...).
 
All our global basemaps are available for use in CartoDB Builder, or your mapping applications using Leaflet or OpenLayers. See [How to Create Your Own Map](https://github.com/openplanetary/opm/wiki/How-to-Create-Your-Own-Map) using CARTO. 

You can also [explore our basemaps](http://openplanetarymap.org/basemaps) with this Leaflet example (use the layer selector top right).

## Global Moon Basemaps

### Lunar Hillshaded Albedo Basemap (NEW!)

This basemap is a blend between Lunar LOLA Hillshade and Albedo DAM map products.

URL: **`https://s3.amazonaws.com/opmbuilder/301_moon/tiles/w/hillshaded-albedo/{z}/{x}/{y}.png`**  
Attribution: LOLA/USGS  
Source: [USGS](https://astrogeology.usgs.gov/search/map/Moon/LMMP/LOLA-derived/Lunar_LRO_LOLA_Shade_Global_128ppd_v04), [USGS](ftp://pdsimage2.wr.usgs.gov/pub/pigpen/moon/albedo/LOLA_DAM)

![lunar-hillshaded-albedo](https://s3.amazonaws.com/opmbuilder/301_moon/tiles/w/hillshaded-albedo/0/0/0.png)
![lunar-hillshaded-albedo](https://s3.amazonaws.com/opmbuilder/301_moon/tiles/w/hillshaded-albedo/3/2/3.png)


## Global Mars Basemaps

These basemaps are suited for use in CartoDB Builder.  
They are all in Web Mercator projection and covering the entire surface of Mars.

### OPM Mars Basemap v0.1 (vector-based)

#### With labels
URL: **`https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/all/{z}/{x}/{y}.png`**  
Attribution: OpenPlaneraryMap  
Source: see [OPM Mars Basemap v0.1](https://github.com/openplanetary/opm/wiki/OPM-Mars-Basemap-v0.1)

![OPM Mars Basemap v0.1](https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/all/0/0/0.png)
![OPM Mars Basemap v0.1](https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/all/3/2/3.png)

#### No labels

URL: **`https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/0,1,2,3,4/{z}/{x}/{y}.png`**  
Attribution: OpenPlaneraryMap  
Source: see [OPM Mars Basemap v0.1](https://github.com/openplanetary/opm/wiki/OPM-Mars-Basemap-v0.1)

![OPM Mars Basemap v0.1](https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/0,1,2,3,4/0/0/0.png)
![OPM Mars Basemap v0.1](https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/0,1,2,3,4/3/2/3.png)

#### Labels only

URL: **`https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/5/{z}/{x}/{y}.png`**  
Attribution: OpenPlaneraryMap  
Source: see [OPM Mars Basemap v0.1](https://github.com/openplanetary/opm/wiki/OPM-Mars-Basemap-v0.1)

![OPM Mars Basemap v0.1](https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/0,5/0/0/0.png)
![OPM Mars Basemap v0.1](https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/0,5/3/2/3.png)

### Shaded Grayscale MOLA Elevation

URL: **`http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/mola-gray/{z}/{x}/{y}.png`**  
Attribution: NASA/MOLA  
Source: http://pds-geosciences.wustl.edu/missions/mgs/megdr.html 

![mola-gray](http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/mola-gray/0/0/0.png)
![mola-gray](http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/mola-gray/3/2/3.png)

_TMS option required_

### Shaded Colour MOLA Elevation

Basemap ID: **`http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/mola-color/{z}/{x}/{y}.png`**  
Attribution: NASA/MOLA  
Source: http://pds-geosciences.wustl.edu/missions/mgs/megdr.html

![mola-color](http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/mola-color/0/0/0.png)
![mola-color](http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/mola-color/3/2/3.png)

_TMS option required_

### Colour MOLA Elevation

Basemap ID: **`http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/mola_color-noshade_global/{z}/{x}/{y}.png`**  
Attribution: NASA/MOLA  
Source: http://pds-geosciences.wustl.edu/missions/mgs/megdr.html

![mola_color-noshade_global](http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/mola_color-noshade_global/0/0/0.png)
![mola_color-noshade_global](http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/mola_color-noshade_global/3/2/3.png)

_TMS option required_

### Hillshade Mars Map

Basemap ID: **`https://s3.us-east-2.amazonaws.com/opmmarstiles/hillshade-tiles/{z}/{x}/{y}.png`**  
Attribution: NASA/MOLA  
Source: http://pds-geosciences.wustl.edu/missions/mgs/megdr.html

![celestia_mars-shaded-16k_global](https://s3.us-east-2.amazonaws.com/opmmarstiles/hillshade-tiles/0/0/0.png)
![celestia_mars-shaded-16k_global](https://s3.us-east-2.amazonaws.com/opmmarstiles/hillshade-tiles/3/2/3.png)

_TMS option required_

### Global Viking MDIM2.1 Colorized Mosaic

Basemap ID: **`http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/viking_mdim21_global/{z}/{x}/{y}.png`**  
Attribution: NASA/Viking/USGS  
Source: http://astrogeology.usgs.gov/search/details/Mars/Viking/MDIM21/Mars_Viking_MDIM21_ClrMosaic_global_232m/cub

![viking_mdim21_global](http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/viking_mdim21_global/0/0/0.png)
![viking_mdim21_global](http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/viking_mdim21_global/3/2/3.png)

_TMS option required_

### Shaded Mars Surface Texture

Basemap ID: **`http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/celestia_mars-shaded-16k_global/{z}/{x}/{y}.png`**  
Attribution: Celestia/praesepe  
Source: http://celestiamotherlode.net/creators/praesepe/MarsV3-Shaded-16K.zip

![celestia_mars-shaded-16k_global](http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/celestia_mars-shaded-16k_global/0/0/0.png)
![celestia_mars-shaded-16k_global](http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/celestia_mars-shaded-16k_global/3/2/3.png)

_TMS option required_

## Regional basemaps

These basemaps are currently NOT suited for use in CartoDB Builder.  
They are all in Web Mercator projection and covering a fraction of the surface of Mars.

URLs are formed as follow: `http://s3-eu-west-1.amazonaws.com/whereonmars.cartodb.net/<basemap_id>/{z}/{x}/{y}.png`

#### Regional HRSC Mosaics

Basemap ID:

    hrsc_mosaic_aram-dorsum
    hrsc_mosaic_hypanis-vallis
    hrsc_mosaic_mawrth-vallis
    hrsc_mosaic_oxia-planum

Attribution: ESA/HRSC/DLR  
Source: Ernst Hauber (DLR)

#### Regional HIRISE Mosaics

Basemap ID:

    hirise_mosaic_aram-dorsum
    hirise_mosaic_hypanis-vallis
    hirise_mosaic_mawrth-vallis
    hirise_mosaic_oxia-planum

Attribution: NASA/HIRISE  
Source: http://www.uahirise.org/anazitisi.php
***
