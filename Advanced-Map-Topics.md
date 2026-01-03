# Advanced Map Topics

There are a lot of detailed things you can do with external
applications that are too detailed for other pages about mapping in
Xastir --- the pages would be too cluttered with details of interest
to a tiny fraction of users.

These advanced topics will instead be collected here.

# Using GeoTIFF files that are not in UTM or EPSG:4326

If you have a GeoTIFF file that doesn't say it's in UTM or a "GCS:
4326" projection, using it in Xastir will either display
incorrectly, have distortions internal to the map, or not display at
all.  Such a GeoTIFF has to be "warped" into a coordinate system
Xastir can use.  This will distort the map, but make it display
properly in Xastir.  You will require an external tool for this.

Find the ["gdal" package](https://gdal.org) in your system's package
management system and install the library and any package of
applications that go with it (on Ubuntu, for example, there's a
libgdal package for the library and a gdal-bin for the applications
that go with it). 

The program
["gdalwarp"](https://gdal.org/en/stable/programs/gdalwarp.html#gdalwarp)
is the one you need.  It can take a georeferenced image
file in one coordinate system and warp it into a different system and
even a different file type.  It
is a complex application that can do a lot of different things, but
for our purposes we just need it to do something simple, taking a
GeoTIFF in a projection Xastir can't use and warping it into one that
Xastir can use.

The generic command you need is:
```
gdalwarp -t_srs EPSG:4326 Input.tif Output.tif
```

This command will transform the "Input.tif" file that is in any
coordinate system and create a new file "Output.tif" that is in the
EPSG:4326 coordinate system that Xastir needs.

<details>
<summary>Example: Aviation Sectional Map</summary>

I have a GeoTIFF file that is an aviation sectional map.  These maps
are usually not in a coordinate system that Xastir can use.

```
> listgeo Albuquerque_75_North.tif
...
Projection Method: CT_LambertConfConic_2SP
   ProjFalseOriginLatGeoKey: 34.000000 ( 34d 0' 0.00"N)
   ProjFalseOriginLongGeoKey: -105.500000 (105d30' 0.00"W)
   ProjStdParallel1GeoKey: 38.666670 ( 38d40' 0.01"N)
   ProjStdParallel2GeoKey: 33.333330 ( 33d19'59.99"N)
   ProjFalseEastingGeoKey: 0.000000 m
   ProjFalseNorthingGeoKey: 0.000000 m
GCS: 4269/NAD83
Datum: 6269/North American Datum 1983
Ellipsoid: 7019/GRS 1980 (6378137.00,6356752.31)
Prime Meridian: 8901/Greenwich (0.000000/  0d 0' 0.00"E)
Projection Linear Units: 9001/metre (1.000000m)
```

This map is Lambert Conformal Conic projection.  It will not display
correctly in Xastir.  However, I can warp it into WGS84 Geographic
Coordinate System with one gdalwarp command:

```
gdalwarp  -t_srs EPSG:4326 Albuquerque_75_North.tif Albuquerque_75_North_ll.tif
```

This will create the file `Albuquerque_North_75_ll.tif` in a form that
Xastir can use.  If I "listgeo" this file I'll get the output:
```
> listgeo Albuquerque_75_North_ll.tif
Geotiff_Information:
   Version: 1
   Key_Revision: 1.0
   Tagged_Information:
      ModelTiepointTag (2,3):
         0                 0                 0
         -110.216970855117 36.2799546362302  0
      ModelPixelScaleTag (1,3):
         0.000686415531838486 0.000686415531838486 0
      End_Of_Tags.
   Keyed_Information:
      GTModelTypeGeoKey (Short,1): ModelTypeGeographic
      GTRasterTypeGeoKey (Short,1): RasterPixelIsArea
      GeographicTypeGeoKey (Short,1): GCS_WGS_84
      GeogCitationGeoKey (Ascii,7): "WGS 84"
      GeogAngularUnitsGeoKey (Short,1): Angular_Degree
      End_Of_Keys.
   End_Of_Geotiff.

GCS: 4326/WGS 84
Datum: 6326/World Geodetic System 1984
Ellipsoid: 7030/WGS 84 (6378137.00,6356752.31)
Prime Meridian: 8901/Greenwich (0.000000/  0d 0' 0.00"E)
Projection Linear Units: User-Defined (1.000000m)
```

This will render in Xastir just fine.  However, it will have neatlines
that are curved and so it will be difficult to have several such maps
displayed seamlessly.

Before this warping, the image looked like this:

![Sectional in Lambert Conformal Conic](Images/Abq.jpg)

After the warp, the image has been changed to this:

![Sectional in EPSG:4326](Images/ABQ_LL.jpg)


Note that the western edge of the map, which is a line of constant
longitude, was at an angle in the original image and is now a vertical
line in the warped image.  The eastern edge, which was vertical and
NOT a line of constant latitude in the original image, is now a
diagonal line in the output image.

The northern and southern edges of the map, which were lines of
constant Lambert Conformal Conic coordinates and NOT lines of
constant longitude, are now curved.  This is
what makes them difficult to stitch together in Xastir --- Xastir
can't deal with neatlines that aren't straight lines.

</details>

Generally speaking, maps that have been warped this way are not easy
to make into seamlessly stitched mosaics in Xastir.

# Seamless stitching of warped maps

Maps with curved neatlines (i.e. those that have been warped from some
other projection) must be "collar-stripped" with external programs.
This is not easy, and I don't have time to document it yet.  It will
involve other [GDAL](https://gdal.org) tools.  Google might be your friend here until I
document this fiddly process.


# Using Shapefiles that are not in latitude/longitude WGS84 coordinates

Some government agencies produce shapefiles in a coordinate system
that is not latitude/longitude.  Fortunately, most modern sources of
such shapefiles provide a file alongside them with a ".prj" extension
that contains the Well Known Text (WKT) representation of that
coordinate system, and this file has enough information in it for some
of the [GDAL/OGR](https://gdal.org) tools to transform them into
something Xastir can use.

Install the gdal applications (as described above), which should give
you an "ogr2ogr" program.  This program can transform vector GIS data
from any format it understands into any other format, and can change
its coordinate system in doing so.

The basic command is:
```
  ogr2ogr -f "ESRI Shapefile" -t_srs EPSG:4326 OutputDirectory InputShapefile.shp
```

This will create a new shapefile in the OutputDirectory containing the
same records with the same attributes as the input shapefile, but with
the coordinates transformed into WGS84 latitude and longitude.

<details>
<summary>But what if there's no .prj file?!?!?</summary>

Unfortunately, sometimes shapefiles are not provided with the
appropriate .prj file needed to determine the coordinate system
they're written in.  This was often the case in the early 2000s, but
is less of a problem today as more and more GIS departments understand
how important it is to provide metadata with their products.

If you find yourself in this unfortunate predicament, you'll need to
figure out what coordinate system they're in and tell ogr2ogr what
that system is.  You must figure out what the correct [EPSG
code](https://www.geowgs84.com/post/understanding-epsg-codes-the-technical-backbone-of-spatial-reference-systems)
is for that system.  If you're lucky, the source of your shapefile on
the web should tell you one or the other of these.  If you're unlucky
you might have to dig pretty deeply.  Sites like
[spatialreference.org](https://spatialreference.org/) or
[epsg.io](https://epsg.io/) might help you figure out what EPSG code
to use if all you know is the name of the system.  Consulting with the
source of the shapefiles is always wisdom.

But once you know the EPSG code for the coordinate system of your
input shapefile, you just provide it to ogr2ogr along with the desired
output file:

```
  ogr2ogr -f "ESRI Shapefile" -s_srs EPSG:<your number> -t_srs EPSG:4326 OutputDirectory InputShapefile.shp
```

The argument you give the `-s_srs` flag is the coordinate system of
the source file, the one you give to `-t_srs` is the desired
coordinate system of the output.

</details>

# Georeferencing arbitrary map images

While Xastir has a simple way of sticking an arbitrary scanned map
into its map using the [[.geo file|GEO-file]] method, that method is
not really accurate and may not be suitable for maps of large areas or
that are in arcane projections.  Getting such maps into Xastir so that
the internal features are in the correct location (as opposed to just
getting two corners in the right place) requires correct
georeferencing.

This is a complex topic and requires use of GIS tools.  We should
document it at a high level of detail, but for now, if you need to do
this you should seek out external web sites that tell you how to do
it.

<details>
<summary>A few suggested places to start</summary>
These sites document how to create a properly georeferenced file from
an arbitrary scanned image of a map.  Both of them use
[QGIS](https://qgis.org/), an open-source GIS.

   * The documentation for QGIS's [georeferencing
     tool](https://www.qgistutorials.com/en/docs/3/georeferencing_basics.html)
     is a good place to start.  It walks through the process of
     georeferencing a scanned image by finding tie points internal to
     the image and relating them to the same points in another,
     already georeferenced image.
   * [This site](https://raisedbeaches.net/2018/02/01/georeferencing-in-qgis/)
     digs a little deeper and shows how to do the same thing 
     with an old scanned map that has a latitude/longitude grid but
     that is in a much different projection, by creating a simple
     latitude/longitude grid and warping *it* into the desired
     projection, then equating the points where the grid lines meet to
     the same grid lines in the scanned image.

Once you've georeferenced the image in a GIS, you can have that GIS
write it out into a GeoTIFF file for Xastir to import.  Make sure that
the GeoTIFF file you get in the end is either in UTM or EPSG:4326
(Geographic) projection.  If not, you have another step to do ---
warping it as described earlier on this page.

</details>
