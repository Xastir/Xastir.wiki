# As much about dbfawk as you are likely to get anywhere else

DBFAWK is a powerful feature of Xastir that allows the user to specify
the display properties of an [[ESRI Shapefile|ESRI-Shapefile]] on a
file-by-file or type-by-type basis.  I found, though, that I needed to
write down a procedure for producing new DBFAWK configuration files.

This wiki page has ended up being pretty much the only documentation there is about dbfawk.  If you can't find the answer to your question here, please open an issue report on github at https://github.com/Xastir/Xastir/issues.

## What's a dbfawk file for? 

The basic task of the DBFAWK file is to tell xastir how to display various
shapes contained in the corresponding shapefile.

## What's in a dbfawk file?

A dbfawk file contains pattern matching rules and variable assignments.  When
a dbf record (the attributes associated with a shapefile) has an attribute that
matches a pattern in the dbfawk file, the code within braces is executed to
set variables that xastir uses to determine how (or if) to display the
associated shape (line, polygon, or point).

## How are dbfawk files located and used? 

There are two techniques used by xastir to figure out what dbfawk file to use
with a given shapefile.  The techniques allow Xastir to use a general dbfawk file for all maps that match a certain pattern, but also allow you to specify alternate rendering options for specific maps on a case-by-case basis.

If a file with the same base name as the map but with".dbfawk" at the end exists in the same directory as the map (e.g. "mymap.shp" and "mymap.dbfawk") then it is used by Xastir for rendering that one particular map.  Otherwise, xastir scans the dbfawk files in the "/usr/local/share/xastir/config" directory for one with a matching "signature."  

The dbf signature is the list of all the attribute names in the dbf file concatenated together with ":" separating them.  Generally, when one obtains collections of shapefiles of a particular type from a single source (e.g., OpenStreetMaps road shapefiles, or U.S. National Map Hydrography Features), the signatures are usually the same for all the files in the collection.  Thus, one could create a single DBFAWK file that renders all of these maps the same way by matching the signatures.

If you want to override the default rendering of a map for which Xastir already has an existing signature-matching dbfawk file, simply create a new dbfawk file in the same directory as the shapefile, and give it the same base name as the shapefile, but with a ".dbfawk" suffix.

## What display functions can I tweak with dbfawk?

<table border=1>
<tr><th>dbfawk variable</th><th>use</th></tr>
<tr><td>color</td><td>sets the color of lines drawn (see below)</td></tr>
<tr><td>lanes</td><td>sets width of lines drawn</td></tr>
<tr><td>name</td><td>sets the text that will be used as the label for the
feature</td></tr>
<tr><td>symbol</td><td>sets the symbol that will be used for point data (using
group/symbol/overlay specification)</td></tr>
<tr><td>fill_color</td><td>sets color used to fill area features --- uses same
numbers as color variable (below)</td></tr>
<tr><td>fill_style</td><td>chooses fill style.  At this time only 0 and 2 are
worth using.  0 is "solid" and "2" is stippled, per XSetFillStyle.  See below. 
</td></tr>
<tr><td>fill_stipple</td><td>When fill_style is 2, chooses stipple pattern.  0
is a 13 percent stipple, 1 is 25%, 2 is 50%.</td></tr>
<tr><td>pattern</td><td>sets line pattern.  0=solid, 1=dashed, 2="double dash"
(per XSetLineAttributes)</td></tr>
<tr><td>display_level</td><td>sets zoom above which the feature will
be stop being displayed</td></tr>
<tr><td>min_display_level</td><td>sets zoom below which the feature will stop being displayed</td></tr>
<tr><td>label_level</td><td>sets zoom above which labels will be stop being
displayed</td></tr> 
<tr><td>label_color</td><td>sets color of labels.  (see section on selecting
colors, below)</td></tr>
<tr><td>font_size</td><td>chooses font size.  (0="Tiny", 4="Huge", per
settings in Map->Configure->Map label fonts menu)</td></tr>
<tr><td>label_method</td><td>selects how to choose label points for polygon maps.  0=default, 1="use specified lat/lon"</td></tr>
<tr><td>label_lon</td><td>the longitude at which to place the label if label_method=1 and this is a polygon map.  Ignored otherwise.</td></tr>
<tr><td>label_lat</td><td>the latitude for label placement (see label_lon)</td></tr>
</table>

This table of dbfawk variables above was taken from map_shp.c on 12 Dec 2025.
I don't guarantee that it'll be accurate for long after that.  Check map_shp.c for the definitive answer.

## I have a new shapefile.  How do I get it to display nicely in Xastir with DBFAWK enabled?

If its signature doesn't match an existing dbfawk file, you pretty much have
to write your own.  Here are the steps I go through when I need to do this.

In a nutshell:
<ol>
 <li> determine what fields the DBF file has </li>
 <li> create a dbfawk file to use, possibly copying an existing one and editing the copy </li>
 <li> use the list of fields you found in step 1 to set the "dbfinfo" variable in your new dbfawk</li>
 <li> decide which of those fields are relevant to your rendering needs and set the "dbffields" variable to include those few fields</li>
 <li> craft a dbfawk file that assigns rendering variables (as described above) based on field values it finds</li>
 <li> look at how your map renders in Xastir </li>
 <li> refine your dbfawk until it looks good </li>
</ol>

How that works out in detail is described below with an example of how I did it for a shapefile I obtained somewhere and wanted to use as a map.

Given a shapefile and associated DBF file with attributes:

### Step 1:  

 Use "testdbfawk" that is built in the xastir source tree when you compile xastir with DBFAWK enabled to list the fields.    For example, I have a set of shapefiles converted from
    US Forest Service trails, and testdbfawk told me this: 

```
  > testdbfawk -D /usr/local/share/xastir/config -d /usr/local/share/xastir/maps/misc_vector/USFS_SandiaRD
  67 Columns,  544 Records in file
 sig:  FNODE_:TNODE_:LPOLY_:RPOLY_:LENGTH:TRAIL_:TRAIL_ID:TYPE:CODE:CODE_MEMO:METHOD:MISC:TE_UNIT:EXISTVEG:FS_OWN:TRAIL:ROAD:WATER:STREAM:PLSS:ADM_DIST:ADM_UNIT:PASTURE:SPEC_MGT:HRTGSRVY:RD_RTE_NO:TR_RTE_NO:STRM_NAME:SURVEY_NUM:CFF1:CFF2:CFF3:CFF4:CFF5:CFF6:CFF7:CFF8:CFF9:CFF10:NUMBER:NUMBER0:LEVE:TYPE0:ROAD_TYPE:LANES:SURFACE:PROBLEM:CLOSURE:DATE:TIME:OPERATOR:COMMENTS:MAX_PDOP:GPS_DATE:GPS_TIME:GPS_LENGTH:HORZ_PREC:VERT_PREC:HORZ_PRE0:VERT_PRE0:TRAIL_NO:SOURCE:MAPUSE:NAME:MILES2:COOID:STATUS  
[etc.]
```

  The information following "sig:" that this produces is in a format that can be cut and pasted into your dbfawk file to set the dbfinfo value (don't include the "sig:" part!).


  This list of attributes will be used in the DBFAWK file to recognize files
to which the dbfawk file applies.
<details>
<summary>Other ways to see the signature</summary>
  It is also possible to use "dbfinfo" (it's part of the shapelib install) to reveal the list of attributes in the DBF file. There's no real benefit do doing that, since the fields are not printed in a way that is easily copied into your dbfawk file, but, hey, you do you.
</details>
<details>
<summary>testdbfawk details</summary>
testdbfawk is a simple program that expects its arguments to be specified in exactly a certain way.  `-D <directory>` is how you tell testdbfawk where to look for signature-based dbfawk files.  `-f <filename>` tells it to take the rules directly from the named file.  `-d <filename>` gives the filename of the dbf file it should check against the dbfawk rules.

The program requires a space between the flag and the file name in all three cases.  It also expects them in a specific order and will not function properly if they are out of order.   Give the `-D` or `-f` flag first, then the `-d`.

You can get usage instructions by running `testdbfawk -h`.
</details>

### Step 2: 

 Copy a dbfawk file for a type of map that is close (e.g. tgrlk.dbfawk is a reasonable starting point for line type shapefiles, but it is fairly complex and handles a lot of feature types).

### Step 3:

Replace the contents of the "dbfinfo" variable with the fields you found in step 0.  e.g., for my USFS shapefiles above, the dbfinfo variable is:

```
dbfinfo="FNODE_:TNODE_:LPOLY_:RPOLY_:LENGTH:TRAIL_:TRAIL_ID:TYPE:CODE:CODE_MEMO:METHOD:MISC:TE_UNIT:EXISTVEG:FS_OWN:TRAIL:ROAD:WATER:STREAM:PLSS:ADM_DIST:ADM_UNIT:PASTURE:SPEC_MGT:HRTGSRVY:RD_RTE_NO:TR_RTE_NO:STRM_NAME:SURVEY_NUM:CFF1:CFF2:CFF3:CFF4:CFF5:CFF6:CFF7:CFF8:CFF9:CFF10:NUMBER:NUMBER0:LEVE:TYPE0:ROAD_TYPE:LANES:SURFACE:PROBLEM:CLOSURE:DATE:TIME:OPERATOR:COMMENTS:MAX_PDOP:GPS_DATE:GPS_TIME:GPS_LENGTH:HORZ_PREC:VERT_PREC:HORZ_PRE0:VERT_PRE0:TRAIL_NO:SOURCE:MAPUSE:NAME:MILES2:COOID:STATUS";

```
It is important to put a semicolon at the end of this.  Xastir will be confused if you don't.

### Step 4:

 Figure out which of the godzillion attributes you actually need to examine to get your rendering right.  In my case I needed a concatenation of the "NAME" and "TRAIL_NO" fields to form line lables, and the CFF1 field to determine what type of feature I was dealing with.  You then make sure the "dbffields" variable has those fields in it.  It is best to keep this list to the smallest number of fields you really need to get your rendering right;  the rendering code reads only these fields in from the shapefile, so the more fields you put here the more file IO Xastir will be doing for every shape it tries to render.  In my case this minimum set was:

```
       dbffields="CFF1:NAME:TRAIL_NO";
```
This selects the feature code (CFF), name and trail number.  Again, don't forget the semicolon at the end.

NOTE: THE SEMICOLON AT THE END OF DBFFIELDS IS REQUIRED due to a bug in the 
dbfawk parser.  Leaving it off will cause dbfawk to mis-parse the
dbffields variable to include all characters up to the closing brace in
the BEGIN block.  This bug is hidden if there *are* no characters between
the closing quote and brace, but mysteriously shows up if there is a 
newline.  So just put a semicolon at the end for correctness.

### Step 5:
Create rules in your dbfawk file that match various patterns that can show up in the attributes.  Here's where you set the "name" variable to the appropriate thing you want xastir to display as well as things like line type, color, label color, and how far out you can be zoomed and still see the labels.  In my case, sometimes trails are listed in the dbf file as "UNK" and I don't want that name displayed, other times they're listed with a trail number only and I want it to show up as "Tr. #".  So I do:

```
  # Use this rule to re-initialize variables between records.
  # These will be your defaults
  # My defaults are "1 lane, color brown, pattern "LineDoubleDash" (see the 
  #  XSetLineAttributes man page), always display the line, display labels if
  #  zoomed in to level 32 or smaller, black labels, large font) 
  # The defaults are overridden by specific rules below
  BEGIN_RECORD {key=""; lanes=1; color=4; name=""; filled=0; pattern=2; display_level=1; label_level=32; label_color=8; symbol=""; font_size=3}


  # Render hiking trails and unimproved roads
  # This sets the color of the line and pattern based on the feature type
  # Hiking trails are CFF 107.  We'll render these as "two lane" (so they get nice, thick lines), brown (color 69), dashed lines (pattern 1), and only display
  # them if we're zoomed in to levels lower than 128
  /^CFF1=107$/ {lanes=2; color=69; pattern=1;display_level=128;}
  # dashed steel blue lines for class 4 unimproved roads.  These have CFF that start with 106.
  /^CFF1=106*$/ {lanes=2; color=26; pattern=1;display_level=128;}
  # Now look for a name number and/or trail number
  # Never display "UNK" as a trail name
  /^NAME=[uU][nN][kK]$/ {skip;}
  /^TRAIL_NO=[uU][nN][kK]$/ {skip;}
  # Otherwise, select the name given in the record
  /^NAME=(.+)$/ {name="$1";}
  # and append the trail number to the name
  /^TRAIL_NO=(.+)$/ {name="$name (Tr. $1)";}
```

In this example I set most variables to some default at the beginning of each
DBF record, and then look for particular patterns.  The USFS maps have an
attribute called "CFF1" (CFF stands for Cartographic Feature File) that
contains an ID code for the feature type of the corresponding shape.  CFF=107
means it's a hiking trail, so I set the zoom level at which the trail will
show up to 128, the color to 69 (which is mapped to "brown1" in main.c), and 2
"lanes" that last seems odd, but I found that at zoom level 128 my background
rasters always seemed to make "one lane" trails invisible.

<details>
<summary> Some detail to note about how dbfawk files are structured </summary>
<ul>
<li> The `BEGIN` section is really just there for setting dbfinfo and dbffields.  
<li> The `BEGIN_RECORD` section is executed on every record of the DBF file, before any other rules are processed.  It is used to initialize variables that will apply to every shape in the file unless overriden by specific rules later </li>
<li> Lines that begin with a pattern starting and ending with "/" are pattern matching rules.  
   <ul> 
      <li>On the left side of the equal sign is a field name in your DBF file, on the right a pattern to match using regular expressions.</li>
      <li> Stuff in the regular expression delimited by parentheses can be referenced in the rule by the strings "$1" through "$9", with "$1" referring to the first parenthesized match, and "$9" the ninth.  So in my name-matching line, where I have <pre>/NAME=(.+)$/"</pre> "$0" refers to whatever value was matched by ".+" (one or more characters of any type).
   </ul> </li>
<li> the stuff in braces following the pattern match are actions to be taken.  The only actions available are those that set dbfawk variables, or "next" or "skip". 
   <ul>
      <li> "name=$1" means "set the dbfawk variable 'name' to the value of the string matched by the first parenthesized pattern"</li>
      <li> "next" means "we're done processing this record", which you would use when a pattern match of this pattern means you should stop considering any other rules in the file for this shape.</li>
      <li> "skip" means "we're done processing any rules for the field currently being tested, go get the next one".  Use this when you don't want any other rules in the file that might also match to apply to this field.</li>
   </ul> </li>
</ul>
</li>
</details>

### Step 6:  
 Place your DBFAWK file somewhere where it'll be found.  If you have a
     dbfawk file that applies to many shapefiles, name it something generic
     and put it in {base}/share/xastir/config.  If it's specific to one 
     shapefile, give it the same base name as the shapefile and a .dbfawk 
     suffix and put it in the same directory as the shapefile.</li>

</ol>

<details>
<summary>Some caveats</summary>
There are some dbfawk files in the Xastir repo or that you might find along side users' shapefile collections that don't
properly initialize *all* the dbfawk variables in the BEGIN_RECORD line, and sometimes that results in defaults being taken from whatever was used last.

The shape rendering code is written so that each map begins with default values in all variables, so this is less of a problem than it was in the early days of dbfawk.  Having the code initialize every variable like this is important as well, because it means that when we add a new feature users don't have to go back and add initialization of those new variables to every dbfawk file ever created.

But you can still wind up with wierd behavior if you fail to reinitialize variables in `BEGIN_RECORD` when some rule changes a value that isn't reinitialized because a developer added a new feature and forgot to initialize variables --- all subsequent records will then have that changed value until another rule changes it again.  If you see weird stuff like that happening, it's a bug.  Report it!

The best practice, however, is for the writer of a dbfawk file to make sure to initialize every rendering variable in the `BEGIN_RECORD` block.
</details>

## Where do I find out what number corresponds to what color?

Sadly, Xastir's color handling is rather old-school, and you can't just specify a color by giving its RGB values.  That's because Xastir still has code designed to work on ancient 8-bit X displays that used a pseudocolor table.  Xastir allocates a number of specific colors from the X server when it starts up by calling "GetPixelByName" from color.c and storing them into a "colors" array, and these colors are accessed when needed by their index into that array.  

Xastir allocates the colors using the names that are defined in the "xastir.rgb" file that is installed into the "config" directory along with other Xastir files.  This file contains the RGB values in the first three columns and a name for that color in the fourth column.   If you really want to know what the RGB values of these colors are, find the color name in that file.

The only place you can find information about what index number into the color array corresponds to what color is in main.c.  There is no rhyme or reason to the numbering --- colors are simply allocated in whatever order a developer added them, and the numbers are essentially random.  Finding the right number for a color you want can be a challenge.  For your convenience I've made the following table based on what was in main.c on the day I wrote this section (14 Dec 2025 was the last update), but main.c is the definitive source and I am not going to guarantee that this table will stay up-to-date:
|Hex value|decimal|Color (as xastir.rgb calls it)|
|---------|-------|------------------------------|
| 0x00 | 0 | ![DarkGreen](https://placehold.co/15x15/006400/006400.png) DarkGreen|
| 0x01 | 1 | ![purple](https://placehold.co/15x15/a020f0/a020f0.png) purple|
| 0x02 | 2 | ![DarkGreen](https://placehold.co/15x15/006400/006400.png) DarkGreen|
| 0x03 | 3 | ![cyan](https://placehold.co/15x15/00ffff/00ffff.png) cyan|
| 0x04 | 4 | ![brown](https://placehold.co/15x15/a52a2a/a52a2a.png) brown|
| 0x05 | 5 | ![plum](https://placehold.co/15x15/dda0dd/dda0dd.png) plum|
| 0x06 | 6 | ![orange](https://placehold.co/15x15/ffa500/ffa500.png) orange|
| 0x07 | 7 | ![darkgray](https://placehold.co/15x15/a9a9a9/a9a9a9.png) darkgray|
| 0x08 | 8 | <span style="background:#000000"> black </span>|
| 0x09 | 9 | ![blue](https://placehold.co/15x15/0000ff/0000ff.png) blue|
| 0x0a | 10 | ![green](https://placehold.co/15x15/00ff00/00ff00.png) green|
| 0x0b | 11 | ![mediumorchid](https://placehold.co/15x15/ba55d3/ba55d3.png) mediumorchid|
| 0x0c | 12 | ![red](https://placehold.co/15x15/ff0000/ff0000.png) red|
| 0x0d | 13 | ![magenta](https://placehold.co/15x15/ff00ff/ff00ff.png) magenta|
| 0x0e | 14 | ![yellow](https://placehold.co/15x15/ffff00/ffff00.png) yellow|
| 0x0f | 15 | ![white](https://placehold.co/15x15/ffffff/ffffff.png) white|
| 0x10 | 16 | ![black](https://placehold.co/15x15/000000/000000.png) black|
| 0x11 | 17 | ![black](https://placehold.co/15x15/000000/000000.png) black|
| 0x12 | 18 | ![black](https://placehold.co/15x15/000000/000000.png) black|
| 0x13 | 19 | ![black](https://placehold.co/15x15/000000/000000.png) black|
| 0x14 | 20 | ![lightgray](https://placehold.co/15x15/d3d3d3/d3d3d3.png) lightgray|
| 0x15 | 21 | ![magenta](https://placehold.co/15x15/ff00ff/ff00ff.png) magenta|
| 0x16 | 22 | ![mediumorchid](https://placehold.co/15x15/ba55d3/ba55d3.png) mediumorchid|
| 0x17 | 23 | ![lightblue](https://placehold.co/15x15/add8e6/add8e6.png) lightblue|
| 0x18 | 24 | ![purple](https://placehold.co/15x15/a020f0/a020f0.png) purple|
| 0x19 | 25 | ![orange2](https://placehold.co/15x15/ee9a00/ee9a00.png) orange2|
| 0x1a | 26 | ![SteelBlue](https://placehold.co/15x15/4682b4/4682b4.png) SteelBlue|
| 0x20 | 32 | ![white](https://placehold.co/15x15/ffffff/ffffff.png) white|
| 0x21 | 33 | ![black](https://placehold.co/15x15/000000/000000.png) black|
| 0x22 | 34 | ![blue](https://placehold.co/15x15/0000ff/0000ff.png) blue|
| 0x23 | 35 | ![green](https://placehold.co/15x15/00ff00/00ff00.png) green|
| 0x24 | 36 | ![cyan3](https://placehold.co/15x15/00cdcd/00cdcd.png) cyan3|
| 0x25 | 37 | ![red](https://placehold.co/15x15/ff0000/ff0000.png) red|
| 0x26 | 38 | ![magenta](https://placehold.co/15x15/ff00ff/ff00ff.png) magenta|
| 0x27 | 39 | ![yellow](https://placehold.co/15x15/ffff00/ffff00.png) yellow|
| 0x28 | 40 | ![gray35](https://placehold.co/15x15/595959/595959.png) gray35|
| 0x29 | 41 | ![gray27](https://placehold.co/15x15/454545/454545.png) gray27|
| 0x2a | 42 | ![blue4](https://placehold.co/15x15/00008b/00008b.png) blue4|
| 0x2b | 43 | ![green4](https://placehold.co/15x15/008b00/008b00.png) green4|
| 0x2c | 44 | ![cyan4](https://placehold.co/15x15/008b8b/008b8b.png) cyan4|
| 0x2d | 45 | ![red4](https://placehold.co/15x15/8b0000/8b0000.png) red4|
| 0x2e | 46 | ![magenta4](https://placehold.co/15x15/8b008b/8b008b.png) magenta4|
| 0x2f | 47 | ![yellow4](https://placehold.co/15x15/8b8b00/8b8b00.png) yellow4|
| 0x30 | 48 | ![gray53](https://placehold.co/15x15/878787/878787.png) gray53|
| 0x40 | 64 | ![yellow](https://placehold.co/15x15/ffff00/ffff00.png) yellow|
| 0x41 | 65 | ![DarkOrange3](https://placehold.co/15x15/cd6600/cd6600.png) DarkOrange3|
| 0x42 | 66 | ![purple](https://placehold.co/15x15/a020f0/a020f0.png) purple|
| 0x43 | 67 | ![gray80](https://placehold.co/15x15/cccccc/cccccc.png) gray80|
| 0x44 | 68 | ![red3](https://placehold.co/15x15/cd0000/cd0000.png) red3|
| 0x45 | 69 | ![brown1](https://placehold.co/15x15/ff4040/ff4040.png) brown1|
| 0x46 | 70 | ![brown3](https://placehold.co/15x15/cd3333/cd3333.png) brown3|
| 0x47 | 71 | ![blue4](https://placehold.co/15x15/00008b/00008b.png) blue4|
| 0x48 | 72 | ![DeepSkyBlue](https://placehold.co/15x15/00bfff/00bfff.png) DeepSkyBlue|
| 0x49 | 73 | ![DarkGreen](https://placehold.co/15x15/006400/006400.png) DarkGreen|
| 0x4a | 74 | ![red2](https://placehold.co/15x15/ee0000/ee0000.png) red2|
| 0x4b | 75 | ![green3](https://placehold.co/15x15/00cd00/00cd00.png) green3|
| 0x4c | 76 | ![MediumBlue](https://placehold.co/15x15/0000cd/0000cd.png) MediumBlue|
| 0x4d | 77 | ![white](https://placehold.co/15x15/ffffff/ffffff.png) white|
| 0x4e | 78 | ![gray53](https://placehold.co/15x15/878787/878787.png) gray53|
| 0x4f | 79 | ![gray35](https://placehold.co/15x15/595959/595959.png) gray35|
| 0x50 | 80 | ![gray27](https://placehold.co/15x15/454545/454545.png) gray27|
| 0x51 | 81 | ![black](https://placehold.co/15x15/000000/000000.png) black|
| 0x52 | 82 | ![LimeGreen](https://placehold.co/15x15/32cd32/32cd32.png) LimeGreen|
| 0x60 | 96 | ![HotPink](https://placehold.co/15x15/ff69b4/ff69b4.png) HotPink|
| 0x61 | 97 | ![RoyalBlue](https://placehold.co/15x15/4169e1/4169e1.png) RoyalBlue|
| 0x62 | 98 | ![orange3](https://placehold.co/15x15/cd8500/cd8500.png) orange3|
| 0x63 | 99 | ![yellow3](https://placehold.co/15x15/eeee96/eeee96.png) yellow3|
| 0x64 | 100 | ![ForestGreen](https://placehold.co/15x15/228b22/228b22.png) ForestGreen|
| 0x65 | 101 | ![DodgerBlue](https://placehold.co/15x15/1e90ff/1e90ff.png) DodgerBlue|
| 0x66 | 102 | ![cyan2](https://placehold.co/15x15/00eeee/00eeee.png) cyan2|
| 0x67 | 103 | ![plum2](https://placehold.co/15x15/eeaeee/eeaeee.png) plum2|
| 0x68 | 104 | ![MediumBlue](https://placehold.co/15x15/0000cd/0000cd.png) MediumBlue|
| 0x69 | 105 | ![gray86](https://placehold.co/15x15/dbdbdb/dbdbdb.png) gray86|
| 0x6a | 106 | ![tgr_prird_1](https://placehold.co/15x15/db5837/db5837.png) tgr_prird_1|
| 0x6b | 107 | ![tgr_prird_2](https://placehold.co/15x15/F2a455/F2a455.png) tgr_prird_2|
|108-111 unset and used|
| 0x70 | 112 | ![RosyBrown2](https://placehold.co/15x15/ffb4b4/ffb4b4.png) RosyBrown2|
| 0x71 | 113 | ![gray81](https://placehold.co/15x15/cfcfcf/cfcfcf.png) gray81|
| 0x72 | 114 | ![tgr_park_1](https://placehold.co/15x15/7fff7f/7fff7f.png) tgr_park_1|
| 0x73 | 115 | ![tgr_city_1](https://placehold.co/15x15/fff79f/fff79f.png) tgr_city_1|
| 0x74 | 116 | ![tgr_forest_1](https://placehold.co/15x15/afd77f/afd77f.png) tgr_forest_1|
| 0x75 | 117 | ![tgr_water_1](https://placehold.co/15x15/009fff/009fff.png) tgr_water_1|
| 0x76 | 118 | ![cividis_1](https://placehold.co/15x15/00204d/00204d.png) cividis_1|
| 0x77 | 119 | ![cividis_2](https://placehold.co/15x15/00396d/00396d.png) cividis_2|
| 0x78 | 120 | ![cividis_3](https://placehold.co/15x15/39546f/39546f.png) cividis_3|
| 0x79 | 121 | ![cividis_4](https://placehold.co/15x15/5e6e6c/5e6e6c.png) cividis_4|
| 0x7a | 122 | ![cividis_5](https://placehold.co/15x15/828865/828865.png) cividis_5|
| 0x7b | 123 | ![cividis_6](https://placehold.co/15x15/a5a35e/a5a35e.png) cividis_6|
| 0x7c | 124 | ![cividis_7](https://placehold.co/15x15/ccbe38/ccbe38.png) cividis_7|
| 0x7d | 125 | ![cividis_8](https://placehold.co/15x15/f5db53/f5db53.png) cividis_8|
| 0x7e | 126 | ![cividis_9](https://placehold.co/15x15/fff94c/fff94c.png) cividis_9|
| 0x7f | 127 | ![set1_1](https://placehold.co/15x15/e41a1c/e41a1c.png) set1_1|
| 0x80 | 128 | ![set1_2](https://placehold.co/15x15/377eb8/377eb8.png) set1_2|
| 0x81 | 129 | ![set1_3](https://placehold.co/15x15/4daf4a/4daf4a.png) set1_3|
| 0x82 | 130 | ![set1_4](https://placehold.co/15x15/984ea3/984ea3.png) set1_4|
| 0x83 | 131 | ![set1_5](https://placehold.co/15x15/ff7f00/ff7f00.png) set1_5|
| 0x84 | 132 | ![set1_6](https://placehold.co/15x15/ffff33/ffff33.png) set1_6|
| 0x85 | 133 | ![set1_7](https://placehold.co/15x15/a65628/a65628.png) set1_7|
| 0x86 | 134 | ![set1_8](https://placehold.co/15x15/f781bf/f781bf.png) set1_8|
| 0x87 | 135 | ![set1_9](https://placehold.co/15x15/999999/999999.png) set1_9|
|136-253 unset and unused|
| 0xfe | 254 | ![pink](https://placehold.co/15x15/ffc0cb/ffc0cb.png) pink|


