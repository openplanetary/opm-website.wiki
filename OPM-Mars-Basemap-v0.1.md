**Change log**:
* _First draft of a vector-based basemap of Mars intended to enable overlay of various thematic location data and improve overall user experience (release date: 18 Sep 2017)._
* WARNING: _Updated URLs_ (24 Aug 2018)

## How to use it

### Basemap URLs

#### Raster Tiles
![snapshot-01](https://github.com/openplanetary/opm/blob/gh-pages/docs/opm-mars-basemap-v0.1_snapshot-01.png)

With labels:  
`https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/all/{z}/{x}/{y}.png`

No labels:  
`https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/0,1,2,3,4/{z}/{x}/{y}.png`

Labels only:  
`https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/5/{z}/{x}/{y}.png`

[How to Create Your Own Map](https://github.com/openplanetary/opm/wiki/How-to-Create-Your-Own-Map)

#### Vector Tiles

![snapshot-02](https://github.com/openplanetary/opm/blob/gh-pages/docs/opm-mars-basemap-v0.1_snapshot-02.png)

Topography contours:  
`https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/2/{z}/{x}/{y}.mvt`

## How it was made

Built in CARTO Builder using [OPM Datasets](https://github.com/openplanetary/opm/wiki/OPM-Data-Sets-Repository), see [Mars Basemap v0.1](
https://openplanetary.carto.com/u/opmbuilder/builder/98ef20a6-9fdb-4603-bbce-a2e32524302c/embed) Map.

Using the [CARTO Map API](https://carto.com/docs/carto-engine/maps-api/). Check out our [Map Config](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm-mars-basemap-v0.1.1.json) file.

### Layers

|Layer    |Name                        | CARTO Dataset                                   | Style       | SQL Query |
|:------- |:-------------------------- | :---------------------------------------------- | :-----------| :-----------|
| 5       |Nomenclature                | `opm_499_mars_nomenclature_polygons`                | [CartoCSS](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm_mars_nomenclature_polygons.cartocss) | `*` |
| 4       |Contour Lines               | `opm_499_mars_contours_200m_lines`                  | [CartoCSS](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm_mars_contours_200m_lines.cartocss) | `*` |
| 3       |Albedo                      | `opm_499_mars_albedo_tes_7classes`                  | [CartoCSS](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm_mars_albedo_tes_7classes.cartocss) | `*` |
| 2       |Color-coded Topography      | `opm_499_mars_contours_200m_polygons`               | [CartoCSS](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm_mars_nomenclature_polygons.cartocss) | `*` |
| 1       |Hillshade basemap           |                                                 |      | `*` |
| 0       |Plain color                 |                                                 |      | `*` |

