_Let's get started!_

We just released [OPM Mars Basemap v0.1](https://github.com/openplanetary/opm/wiki/OPM-Mars-Basemap-v0.1), a first draft version of our vector-based basemap of Mars and we would like you to use it.
Using CARTO Builder along with our set of basemaps and open repository of geospatial datasets, you can quickly create and share Martian maps like this quick ['Marshup Map'](https://openplanetary.carto.com/u/nmanaud/builder/de6d71d1-e9fb-4400-ab84-e337dc35b2f1/embed).

![](https://github.com/openplanetary/opm/blob/gh-pages/docs/opm-marshup-map.png)

If you're more of the hacker type, you can have fun too. See the example of our simple [basemaps viewer](http://openplanetarymap.org/basemaps). But let's focus on creating Martian maps using CARTO Builder.

**Here are the basic steps:**

1. First, download a couple of datasets from the available [OPM Data Sets](https://github.com/openplanetary/opm/wiki/OPM-Data-Sets-Repository). For example: [opm_mars_landing_sites](https://openplanetary.carto.com/u/nmanaud/tables/opm_mars_landing_sites/public)
2. Create your [CARTO](https://carto.com/) account
3. Create new map
4. Connect dataset (use the data file(s) you downloaded earlier)
5. Change basemap to _OPM Mars Basemap v0.1_. When asked for the URL source for your custom basemap, insert this link:

`https://cartocdn-gusc.global.ssl.fastly.net/opmbuilder/api/v1/map/named/opm-mars-basemap-v0-1/all/{z}/{x}/{y}.png`

6. Try styling your layer(s)
7. Publish your map and get a link to share 

If you share the maps you created with OPM basemaps and datasets, let us know know, use the _#OpenPlanetaryMap_ hashtag on social networks. 

Please raise any [issues](https://github.com/openplanetary/opm/issues) (suggestions, feedback, ideas...) related to the design and/or usability of the OPM Mars Basemap v0.1.

Resources:
- [OPM Data Sets](https://github.com/openplanetary/opm/wiki/OPM-Data-Sets)
- CARTO's guide on [inserting external basemaps](https://carto.com/learn/guides/styling/inserting-external-basemaps)
- [OPM Basemaps](https://github.com/openplanetary/opm/wiki/OPM-Basemaps)




