## Martin

- https://github.com/maplibre/martin
- Takes only .mbtiles & .pmtiles as input

## QGIS

- https://docs.qgis.org/3.28/en/docs/user_manual/processing_algs/qgis/vectortiles.html
- https://www.orrbodies.com/tutorial/generating-tiles-qgis/

## GDAL

- https://gdal.org/drivers/vector/mvt.html
- https://gdal.org/programs/ogr2ogr.html

- Run gdal in docker : `docker run -it --rm -v .:/opt/ osgeo/gdal bash`
- Example : `ogr2ogr -f MVT tiles points.geojson -progress -dsco MINZOOM=0 -dsco MAXZOOM=22 -dsco COMPRESS=NO`

## GeoStyler

- https://geostyler.org/
- https://github.com/geostyler/geostyler-cli
