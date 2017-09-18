_First draft of a vector-based basemap of Mars intended to enable overlay of various thematic location data and improve overall user experience (release date: 18 Sep 2017)._

## How to use it

### Basemap URLs

#### Raster Tiles
![snapshot-01](https://github.com/openplanetary/opm/blob/gh-pages/docs/opm-mars-basemap-v0.1_snapshot-01.png)

With labels:  
`https://cartocdn-ashbu.global.ssl.fastly.net/nmanaud/api/v1/map/named/opm-mars-basemap-v0-1/all/{z}/{x}/{y}.png`

No labels:  
`https://cartocdn-ashbu.global.ssl.fastly.net/nmanaud/api/v1/map/named/opm-mars-basemap-v0-1/0,1,2,3,4/{z}/{x}/{y}.png`

Labels only:  
`https://cartocdn-ashbu.global.ssl.fastly.net/nmanaud/api/v1/map/named/opm-mars-basemap-v0-1/5/{z}/{x}/{y}.png`

[How to Create Your Own Map](https://github.com/openplanetary/opm/wiki/How-to-Create-Your-Own-Map)

#### Vector Tiles

![snapshot-02](https://github.com/openplanetary/opm/blob/gh-pages/docs/opm-mars-basemap-v0.1_snapshot-02.png)

Topography contours:  
`https://cartocdn-ashbu.global.ssl.fastly.net/nmanaud/api/v1/map/named/opm-mars-basemap-v0-1/2/{z}/{x}/{y}.mvt`

[View on Mapzen Tangram](https://mapzen.com/tangram/view/?api=51665/1028#3.73/20.90/-98.22)

## How it was made

Built in CARTO Builder using [OPM Datasets](https://github.com/openplanetary/opm/wiki/OPM-Data-Sets-Repository), see [Mars Basemap v0.1](
https://openplanetary.carto.com/u/nmanaud/builder/af8e2302-20a5-45f0-b182-b5d58659d8c1/embed) Map.

Using the [CARTO Map API](https://carto.com/docs/carto-engine/maps-api/). Check out our [Map Config](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm-mars-basemap-v0.1.json) file.

### Layers

|Layer    |Name                        | CARTO Dataset                                   | Style       | SQL Query |
|:------- |:-------------------------- | :---------------------------------------------- | :-----------| :-----------|
| 5       |Nomenclature                | `opm_mars_nomenclature_polygons`                | [CartoCSS](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm_mars_nomenclature_polygons.cartocss) | `*` |
| 4       |Contour Lines               | `opm_mars_contours_200m_lines`                  | [CartoCSS](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm_mars_contours_200m_lines.cartocss) | `*` |
| 3       |Albedo                      | `opm_mars_albedo_tes_7classes`                  | [CartoCSS](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm_mars_albedo_tes_7classes.cartocss) | `*` |
| 2       |Color-coded Topography      | `opm_mars_contours_200m_polygons`               | [CartoCSS](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm_mars_nomenclature_polygons.cartocss) | `*` |
| 1       |Hillshade basemap           |                                                 |      | `*` |
| 0       |Plain color                 |                                                 |      | `*` |

## Why we made it

TBW
