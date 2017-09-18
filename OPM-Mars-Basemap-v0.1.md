![](https://github.com/openplanetary/opm/blob/gh-pages/docs/opm-mars-basemap-v0.1_snapshot-01.png)

## How to use it

Basemap URLs

With labels:
`https://cartocdn-ashbu.global.ssl.fastly.net/nmanaud/api/v1/map/named/opm-mars-basemap-v0-1/all/{z}/{x}/{y}.png`

No labels:
`https://cartocdn-ashbu.global.ssl.fastly.net/nmanaud/api/v1/map/named/opm-mars-basemap-v0-1/0,1,2,3,4/{z}/{x}/{y}.png`

Labels only:
`https://cartocdn-ashbu.global.ssl.fastly.net/nmanaud/api/v1/map/named/opm-mars-basemap-v0-1/5/{z}/{x}/{y}.png`

[How to Create Your Own Map](https://github.com/openplanetary/opm/wiki/How-to-Create-Your-Own-Map)

## How it was made

Built in CARTO Builder using [OPM Datasets](https://github.com/openplanetary/opm/wiki/OPM-Data-Sets-Repository), see [Mars Basemap v0.1](
https://openplanetary.carto.com/u/nmanaud/builder/af8e2302-20a5-45f0-b182-b5d58659d8c1/embed) Map.

Using the CARTO Map API:
https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm-mars-basemap-v0.1.json

### Layers

|Name                        | Dataset                                   | Style     |
|:-------------------------- | :------------------------------------------- | :-----------|
|Nomenclature                | `opm_mars_nomenclature_polygons`             | [CartoCSS](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm_mars_nomenclature_polygons.cartocss) |
|Contour Lines               | `opm_mars_contours_200m_lines`               | [CartoCSS](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm_mars_contours_200m_lines.cartocss) |
|Albedo                      | `opm_mars_albedo_tes_7classes`               | [CartoCSS](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm_mars_albedo_tes_7classes.cartocss) |
|Color-coded Topography      | `opm_mars_contours_200m_polygons`            | [CartoCSS](https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm_mars_nomenclature_polygons.cartocss) |

## Why we made it

TBW
