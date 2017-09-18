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

Built in CARTO Builder using OPM Datasets, [Mars Basemap v0.1 Map](
https://openplanetary.carto.com/u/nmanaud/builder/af8e2302-20a5-45f0-b182-b5d58659d8c1/embed)

Using the CARTO Map API:
https://github.com/openplanetary/opm/blob/gh-pages/basemaps/carto/opm-mars-basemap-v0.1.json


### Layers

|Name                        | Dataset                                   | Style     |
|:-------------------------- | :------------------------------------------- | :-----------|
|Nomenclature                | `opm_mars_nomenclature_polygons`             |         |
|Contour Lines               | `opm_mars_contours_200m_lines`               |          |
|Albedo                      | `opm_mars_albedo_tes_7classes`               |          |
|Color-coded Topography      | `opm_mars_contours_200m_polygons`            |          |




## Why we made it

TBW
