All OPM data sets are available from: https://openplanetary.carto.com/datasets

_Under construction..._


## Introduction

Below is the list of CartoDB datasets used for the ["Where On Mars"](http://http://openplanetarymap.org/exolss) interactive map.

* You can view and import each of dataset, to create your own map, from this URL:  
`https://whereonmars.cartodb.com/tables/{table_name}/public`

* You can make SQL API call following this general pattern:  
`https://whereonmars.cartodb.com:443/api/v2/sql?q=select * from public.{table_name}`

See [CartoDB SQL API](http://docs.cartodb.com/cartodb-platform/sql-api).
Find below the `table_name` associated to each dataset.

## Landing Sites and Context

Name                        | table_name                          | cartodb_id
:-------------------------- | :---------------------------------- | :-----------
ExoMars 2018 Landing Sites  | `exols_exomars_landing_sites_eight` | *
Mars Nomenclature           | `exols_mars_nomenclature`           | *
Previous Mars Landing Sites | `mars_landing_sites`                | *

## Landing ellipses

|Name                        | table_name                                   | cartodb_id  |
|:-------------------------- | :------------------------------------------- | :-----------|
|Aram Dorsum                 | `exols_exomars_landing_sites_ellipses_union` | `1`         |
|                            | `exols_exomars_landing_sites_ellipses_2018`  | `(1,6)`     |
|Hypanis Vallis              | `exols_exomars_landing_sites_ellipses_union` | `12`        |
|                            | `exols_exomars_landing_sites_ellipses_2018`  | `(14,15)`   |
|Oxia Planum                 | `exols_exomars_landing_sites_ellipses_union` | `13`        |
|                            | `exols_exomars_landing_sites_ellipses_2018`  | `(16,17)`   |  
|Mawrth Vallis               | `exols_exomars_landing_sites_ellipses_union` | `4`         |
|                            | `exols_exomars_landing_sites_ellipses_2018`  | `(5,9)`     |

SQL API call example:  
`https://whereonmars.cartodb.com:443/api/v2/sql?q=select * from public.exols_exomars_landing_sites_ellipses_2018 where id in (1,6)`

## Landing Site Constraints

Name                        | table_name                     | cartodb_id
:-------------------------- | :------------------------------| :-----------
Elevation constraint        | `exols_elevation_constraint`   | *
Latitude constraint         | `exols_lat_constraints`        | *
Geological constraint       | `exols_geological_age_not_ok`  | *