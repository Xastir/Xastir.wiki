# A list of places to find good offline maps

We used to have a big list of these on the xastir.org wiki, but on
examination almost all of those links lead to pages that no longer
exist.

This document will be expanded to include new sources of map data as
we find them.  For now, sorry, it's a little spare.  Note also that
all of this information is currently only for the United States,
because that's where the guy who wrote it lives.  We would be
absolutely delighted to include information from your neck of the
woods --- please provide it.


* The US Census Bureau maintains a large collection of nation-wide,
  state-wide, and county-wide shapefiles of various sorts, including
  detailed road maps.  These are the modern
  [TIGER/Line](https://www.census.gov/cgi-bin/geo/shapefiles/index.php)
  files.  Xastir comes with a set of [[DBFAWK]] files pre-rolled for
  use with the 2025 edition TIGER/Line data for roads, rivers/lakes,
  landmarks, urban areas and cities, and railroads.  These make
  excellent off-line map layers.
* The National Weather Service shapefiles used for [[Weather Alerts]]
  can be downloaded using the `get-NWSdata` script, but can also be
  found along with helpful descriptions at
  [the NWS GIS data download page](https://www.weather.gov/gis/NWS_Shapefile)
* Some United States Geological Survey data may be obtained from the
  [National Map Downloader](https://apps.nationalmap.gov/downloader/)
  Some of this data is already in formats Xastir can read
  ([[shapefile|ESRI-Shapefile]] and [[GeoTIFF]]), but much of the
  recent data is in more modern formats like GeoPDF or GeoPackage data
  sets.  These require conversion to use with Xastir
  (see [[Map Converters]])
* Still more data may be available at the 
  [USGS Earth Explorer](https://earthexplorer.usgs.gov/) site.  Much
  of this data requires conversion except for historical data.
  There's a lot of data here, but access requires an account, and
  downloading it might cost money.
