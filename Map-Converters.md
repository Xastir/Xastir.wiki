# Map format conversion

Xastir supports several GIS standard map formats, but the great thing
about standards is that there's so many of them.  Xastir cannot
possibly support all given the limitations of developer availability.

However, there are lots of good open source tools for converting maps
from one format to another, and these can be used to get maps you can
use in Xastir for offline operation.

*THIS FILE IS CURRENTLY JUST A PLACE HOLDER FOR WHEN WE REALLY
DOCUMENT STUFF!*

# Vector map conversion with ogr2ogr

Document ogr2ogr here.  Discuss SRS issues.

# Raster map conversion wigh gdal

The modern tool is "gdal convert", there used to be a different tool
in older gdals that we referenced in the old documentation.

Discuss coordinate system issues: Xastir's GeoTIFF format support is
tightly optimized for USGS GeoTIFF format, though it is fairly general
and not limited to that use.  But we MUST have them either in UTM or
EPSG:4326 geographic coordinates.  Other coordinate systems can be
read but will be improperly rendered.

# Using GIS programs with Xastir

You can use a GIS program (QGIS, ESRI ArcGIS, GRASS GIS, etc.) to
create, edit, or convert geographic information into a form Xastir can
consume.  You have to learn how to use those programs yourself, as the
learning curves are often steep.

Good luck with that.

# map conversion tools provided with Xastir

We have a few scripts for converting maps from APRS data into
shapefile, such as object2shp.pl and pos2shp.pl.  Document those.
