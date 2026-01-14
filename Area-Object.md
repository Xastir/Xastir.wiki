# APRS Area Objects

![Area Objects](Images/Area_objects.png)

APRS allows a handful of objects that are not just point data, but
specify an area.

## Creating area objects

Select the "Area object" toggle button in the Object/Item create
dialog.  The dialog will change so that you can enter the parameters
of area objects and grey out any that you may not modify.

You will be able to select the type of object, whether or not
it is filled, and what color it should be.  The base colors are
selectable with a toggle button, and you can also select whether to
make them "bright" colored or not.

![Area object create dialog](Images/Area_object_dialog.png)

## Area object sizes are not intuitive

The "Offset Up" and "Offset Left" parameters determine the object's
size relative to the point selected for the object's symbol itself.
These parameters are in a set of units that are not intuitive:
hundredths of a degree of latitude or longitude.  Worse, the value you
enter is not actually the value that gets transmitted; the value
transmitted is the integer part of the square root of what you enter,
dramatically limiting the range of sizes you actually can choose here.

According to the spec, the point you choose for the object is supposed
to be the upper left of the area and the offsets are supposed to apply
down and to the right, but because APRSDOS (the original
APRS program) did not in fact do that, neither does Xastir.

In the image above, all of the objects were chosen to have offsets of
"9" for both offsets.

It is not clear that Xastir conforms to the spec when it renders
these, because all of these areas end up being plotted with extents of
about 1750 feet, which is very much smaller than nine hundredths of a
degree.  Even specifying 100 here (which should make the offsets equal
to one degree) doesn't get anywhere close to the size of a degree,
which should be around 60 nautical miles (364,566 feet!).

As long as you are only communicating with other Xastir stations, all
you need do is pick values that work for you to get your area objects
the size you want.

## The "Line right" and "Line left" objects can have a "corridor"

The line left and line right area objects define a line that extends
up by the amount you specify for the "Offset Up" and left (or right)
by the second offset.  These offsets are also supposedly in hundredths
of a degree (but no matter what you enter, it'll be reduced to the
nearest perfect square number below that).

These objects can also have a "corridor" specified in miles that will
extend in both directions to either side of the line.

## Most APRS clients appear not to bother implementing area objects

Area objects aren't well supported in APRS clients.  The web site
aprs.fi doesn't display them at all (except for the actual location
you put in, which it just displays with a default marker). YAAC
appears to support them fine and draws rectangles down and to the left
according to the spec, but does not appear to draw a one-degree
rectangle when the value is 100/100ths of a degree, either.

Coupled with the fact that these objects are hard to get sized right
and that Xastir doesn't really display them at the correct size that
the spec says they *should* be, area objects probably don't have much
use unless you're only communicating with other Xastir users.
