**THIS FILE IS A WORK IN PROGRESS!**  The Xastir wiki at xastir.org is currently down and this file is being written from scratch.

# Finding useful maps to use in Xastir

APRS is most useful when one is able to view APRS data on a map of
sufficient details for your needs.  Xastir has only a few basic
supported map types built in, but can be compiled against additional
libraries to provide support for additional map types.  When you run
Xastir from a terminal window, it will tell you which map types it was
compiled to support.

## Built in map types
The maps Xastir can read without having any additional libraries linked in are:
 - USGS "GNIS" point data (old format files)
 - USGS "Populated Place" point data (again, only the old format files)
 - APRSDOS and WinAPRS ".map" format

## Optional add-on map formats

The built-in map formats are quite limited, especially since some of
them require outdated format files that are hard to find.  You will
want to build Xastir with additional map support.  This requires that
you have additional external libraries installed on your system.  All
of these libraries are present in all package management systems on
operating systems that support Xastir, so are easy to obtain.

 - ESRI Shapefile   (requires the shapelib and PCRE libraries)
 - GeoTIFF rasters  (requires libgeotiff, which itself requires libtiff and libproj)
 - Online maps      (requires libcurl and GraphicsMagick)
 - scanned or downloaded image maps (requires GraphicsMagick)

<details>
<summary>Building Xastir with optional map support</summary>

If the required libraries are present on the system when Xastir is
configured, they will all be used to provide the maximum map support
possible unless you specifically request that they not be used.  Since
all of these libraries are present in package management systems,
there is little point in building Xastir without all of them.
</details>


## Default maps
When you start up Xastir for the very first time, the program will
display a world map with very little detail.  Which map it displays
depends on how your Xastir installation was compiled.

<details>
<summary>If your Xastir was compiled with no optional libraries</summary>

The absolute bare-bones build of Xastir is very limited in what map
types it can display.  If you fire up Xastir for the first time with
such a build, it will select the only map it has that can be
displayed: `worldhi.map`, a low-resolution line map of the world that
contains country boundaries and some rivers.  It was created for
WinAPRS by Keith Sproul in the early days of APRS, and even when it
was new it had outdated country boundaries.  But it's a map and it
displays in versions of Xastir that are built without any extra map
support libraries.  It is used in Xastir with the gracious permission
of its creator.

<img width="1913" height="781" alt="worldhi" src="https://github.com/user-attachments/assets/d7088eb1-d502-4780-b44d-c7099e4d0656" />

</details>

<details>
<summary>If your Xastir build has shapelib support built in</summary>

An Xastir built to include shapefile support will, when run for the
very first time, select a set of maps taken from the [Natural
Earth](https://github.com/nvkelso/natural-earth-vector) collection of
public domain shapefiles.  This will provide you with country
boundaries, rivers, lakes, and coastlines.  It is still a fairly
low-resolution representation of the world, but it is modern.

<img width="1913" height="781" alt="ne_world" src="https://github.com/user-attachments/assets/f1233373-c1da-4b62-a324-326a7ed62803" />

</details>

## Choosing non-default maps

wThe basic map you get on first running Xastir is probably not the one
you'll be using day-to-day.  You can select which map you want to use
through the Map Chooser, found under the Map menu:

<img width="396" height="145" alt="map_chooser" src="https://github.com/user-attachments/assets/9e2a321c-ff21-433b-a15e-23d3669ac073" />

The map chooser lists all the maps it has found in the directory that
Xastir searches for them (generally, /usr/local/share/xastir/maps or
/usr/share/xastir/maps).

<img width="508" height="307" alt="map_chooser2" src="https://github.com/user-attachments/assets/11dc83fb-44b5-416c-8abc-c38e7395bc6f" />


## Online maps available upon installation
When Xastir is installed, it will provide you with several
easy-to-access files that allow you to use online map sources.  These
maps we provide for you will be found in the "Online" subdirectory of
the maps directory:

  - Online/OSM_tiled_mapnik.geo (an excellent world-wide street-level map from OpenStreetMap)
  - Online/OSM_tiled_fosm.geo   (world wide map also from Open Streetmap data, provided at a different server)
  - Online/OSM_tiled_cycle.geo
  - Online/WMS_USGS_*.geo   (several useful maps from the US Geological Survey, worldwide coverage)
  - Online/USTigermap.geo    (A good street-level map from the US Census, but of course only helpful if you're in the US)
  - Online/geogratis.gc.ca/  (a directory of National, regional, sub-national, and sub-regional online maps of Canada)

<details>
<summary>More on online maps</summary>

Online maps are downloaded using the "cURL" library (libcurl) by posting an http request to some map server.  Thus, use of online maps requires that you have this library linked into Xastir.

Online maps downloaded from Open Street Maps sources are downloaded in small tiles which are then cached locally.  These cached map tiles will continue to be available to Xastir even if you go offline.

Online maps downloaded from other sources are also cached, but in a different way.  This non-OSM map cache requires that Xastir be linked with a version of the Berkeley DB library.  Without the Berkeley DB linked in, all non-OSM online map sources require Xastir to download the map image every time the map is updated.  With the Berkeley DB linked in, Xastir will reuse map images it has already downloaded.
</details>

## Offline maps

Other than "worldhi.map" and the Natural Earth world map, Xastir comes
with no maps suitable for offline use.  However, you can add as many
as you like.

You can place maps in any format that Xastir knows how to display in
the maps directory it searches or any subdirectory of that maps
directory.  This feature allows you to build a library of useful maps
specific to your needs.

## Using random map images

Xastir can take any image you provide and use it as a map.  This can
be helpful for things like public event support.

Doing this requires that you know how pixels in the image relate to
latitude/longitude coordinates in the real world.  This is done by
crafting a ".geo" file that contains the necessary georeferencing
information and the name of the image file to display.  We should document
how to do that.

In the meantime, here's an [example image file](Examples/D109A.bmp)
and [the ".geo" file needed to register it on Xastir's map
screen](Examples/D109A.geo).  This is a real-world example, created
for a ham that was supporting a race event.  The .geo file defines
"Tie points" for the latitude and longitude for points in the image
file near the top left and bottom right, and the size of the image in
pixels.

[Here's a screenshot of Xastir displaying the scanned map image
described above on top of the "OSM_tiled_mapnik.geo" base layer](Examples/d109a_inplace.png),
showing how multiple maps can be mixed together on the display, and
showing how the image file has been correctly placed in the world so
that roads of the OSM base layer properly connect to the same roads in
the image file that's been plopped on top of it.

This feature requires that Xastir be built with GraphicsMagick
support.

## Accessing online map sources other than those we set you up for

It is possible to use Xastir to access any Web Map Service (WMS)
server by constructing a ".geo" file that tells Xastir what URL to
use.  This requires that you understand details of the WMS API and how
to tell the server what map layers you want.  Xastir will take care of
adding to that URL to specify which part of the world it should
download for display.  The ".geo" files we provide might help you
figure out what to do.

Future documentation efforts on our part might
help more, but...

## Finding good offline maps

That's a challenge, iddnit?  We should say something about it.  For
now, let's say that one can find useful shapefiles through local
government agencies, university geography departments, and many other
sources.

GeoTIFF raster maps are often a good offline resource, but the
agencies that produced them are rapidly moving to GeoPDF instead, and
Xastir doesn't support that format directly.  Use of external tools to
produce GeoTIFF files out of GeoPDF can help here.  We should document
that on another page.

## Notes on how to expand this documentation:

We should not make this page so bogged down with detail that it
becomes unreadable.  Highly detailed topics (like, say, converting
GeoPDF to GeoTIFF or reprojecting raster maps, or dealing with
individual map sources) should be their own pages.

# Ooops, this is not finished, really!  Come back later.
