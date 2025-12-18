# How to install Xastir

## The easy way

Most Linux distributions and some other systems (e.g. FreeBSD) provide
pre-built Xastir binaries in their package management systems.

Installing them is usually a one-step process.  Consult your OS's
package management system to see if you can install Xastir this way.

<details>
<summary>Example:  Ubuntu Linux</summary>

On Ubuntu, installing Xastir this way could be as simple as choosing
it from the package store gui, or issuing the command `sudo apt
install xastir`
</details>

<details>
<summary>Why you might not want to take the easy way out</summary>

These packages are usually only available for release versions of
Xastir, and lag behind the source code here on Github by a lot.

Depending on how active the package maintainers are, Xastir packages
in package management systems might not even be for a recent release.
On the other hand these days package maintainers have been a lot better at
keeping on top of our releases and even contribute to the project in
the form of pull requests.

Xastir "power users" have traditionally chosen to compile Xastir
themselves and eschew packaged binaries, because the development
version (the one available here on Github) often provides timely bug
fixes and new features in between formal releases.  The team rarely
releases more than once a year, and sometimes as infrequently as every
two years (depending on how much work we've been doing on it).

Furthermore, Linux packages invariably install Xastir using the "/usr"
prefix, whereas the default prefix when you build it yourself is
"/usr/local".  This has impact on where configuration files and maps
get placed, and how Xastir's defaults get set.  If you later decide to
track the bleeding edge of source code you can wind up having to clean
up configuration files when you switch methods.

</details>

## Installing Xastir yourself, from source, in a nutshell

General build process:

0. [Install all system packages required and any optional packages](#install-all-system-packages-required-and-any-optional-packages)
1. [Get the Xastir source code](#get-the-xastir-source-code)
2. [Bootstrap the source code to create the configure script](#bootstrap-the-source-code-to-create-the-configure-script)
3. [Create a build directory and run configure in it with any necessary options](#create-a-build-directory-and-run-configure-in-it-with-any-necessary-options)
4. [Build Xastir](#build-xastir)
5. [Install the code](#install-the-code)
6. [Start using Xastir](#start-using-xastir)
7. [Miscellaneous notes](#miscellaneous-notes)

The procedure for building Xastir from source is fairly generic, and
the most difficult part is assuring that you have all dependent
libraries.

## Installing Xastir yourself, from source, in gory detail

## Install all system packages required and any optional packages 

<details>
<summary>On system-specific build instructions</summary>

**The system-specific build instructions at
http://xastir.org/index.php/Installation_Notes often have the exact
command you need to install all required and optional packages on that
system in one fell swoop, so you would do well to look at those notes
before proceeding with the rest of this section.**

However, that web site is often down and those instructions are
frequently unavailable.  Let's get some of them reproduced here on
Github.
</details>

### Absolutely mandatory packages ###

The packages you absolutely must have in order to build Xastir are:

* autoconf
* automake
* gcc and all of its development headers
* glibc and its development headers
* openmotif and its development headers
* the X11 window system and X development headers
* make
* git

If you don't have at least these, you won't be able to build Xastir at
all, and if this is all you have you'll get the most limited version
of Xastir possible.

<details>
<summary>About library and header packaging</summary>

On some operating systems (e.g. most Linux distributions) the
libraries needed to _run_ a program and the headers needed for _compiling_
a program that uses them  are in separate packages, and that's why we
list "and its development headers" above.  You should look at the
system-specific build instructions at
http://xastir.org/index.php/Installation_Notes for more detailed
instructions on how exactly one goes about actually installing these
packages if you are unfamiliar. 

</details>

Some of these packages may already be installed on your system by
default, or may be installed in clusters by a meta package such as
"build-essential" on Ubuntu, which installs the gcc compiler and all the
libraries and headers it needs to function.


### Optional packages ###

Installing these optional packages enables additional features in
Xastir.  You need both the library and development packages for any of
these packages for which both are available.

| Package | What it does for you |
| ------- | -------------------- |
| gv and ghostscript | Enables map printing|
| libXpm | Enables creation of map snapshots for display and printing |
| GraphicsMagick |Enables access to many formats of map images|
| curl  |Enables access to the web to download maps or other data|
| shapelib |Enables display of vector maps in ESRI shapefile format|
| pcre2 | Enables control of how shapefile maps are displayed|
| libgeotiff | Enables display of raster maps in Geotiff format|
| ax25-apps, ax25-doc, ax25-tools, libax25 | Enables Linux kernel mode AX.25 for sharing/access of KISS TNC devices|
| festival |Enables text-to-speech options|
| Berkeley DB version 5 or 18.1 | Enables caching of some online map imagery|
| cJSON  | Enables on-line address lookup with Nominatim (also requires  curl)|
| GPSMan and gpsmanshp | Permits downloading of GPS tracks from handheld units|

<details>
<summary>Alternatives to consider</summary>
In some cases, there are alternatives that can provide the same
features:

* wget can be used instead of curl, but only for map download.
  Address lookup actually requires curl, not wget.
* ImageMagick 6 (NOT ImageMagick 7) can be used instead of
  GraphicsMagick, but GraphicsMagick is preferred
* The older PCRE library (sometimes called PCRE3, even though the
  *current* version is PCRE2) can be used, but is long past its
  end of life.  PCRE2 is preferred.
</details>

Some of the packages listed above depend on other packages themselves,
but the norm of modern package management systems is to install all
the dependencies when the main package is installed.

## Get the Xastir source code ##
There are two ways to get Xastir source code:

1. Get one of the source release "tarballs" from Github at
  https://github.com/Xastir/Xastir/releases
  and explode it.  (Replace X.Y.Z with the release number below)
  <details>
  <summary>Unpacking an Xastir tarball</summary>

```
  mkdir -p ~/src/XASTIR
  cp Xastir-Release-X.Y.Z.tar.gz ~/src/XASTIR
  cd ~/src/XASTIR
  tar xzvf Xastir-Release-X.Y.Z.tar.gz
```

This gets you ONLY the source code for one single release of
Xastir.  The commands above will unpack the source code into the directory
`~/src/XASTIR/Xastir-Release-X.Y.Z`

</details>


2. Alternatively, use git to clone the Xastir repository

<details>
<summary>Git clone commands</summary>

```
  mkdir -p ~/src/XASTIR
  cd ~/src/XASTIR
  git  clone https://github.com/Xastir/Xastir.git
```
  This will create a clone of the Xastir git repository in an
  "Xastir" subdirectory of the current directory.  The Xastir source
  code will be in `~/src/XASTIR/Xastir`

  All done!  You now have the latest development sources on your computer.
  Not only that, you have a complete copy of the entire project history
  and access to all prior releases.
</details>

Either way, by following one of these commands you will have a
directory of Xastir source code under your `~/src` directory.

<details>
<summary>Why do you have an extra XASTIR in your examples of directory
names?</summary>

I chose `~/src/XASTIR` as the directory into which you unpack Xastir's
source code (or clone the repo) because I recommend creating a build
directory in a directory parallel to the source code, and this keeps
everything grouped together.  There are also other Xastir repositories
you might want to clone later, and having a top-level directory makes
it easier to keep them all together.

You can choose to do otherwise if you know what you're doing.  My
recommendations are designed to keep everything in one place so it's
easier to keep straight.  And while I hope you don't do so, it also
makes it easier to delete it all at once if you decide not to keep
using Xastir.
</details>

## Bootstrap the source code to create the configure script ##

The Xastir source code does not contain the "configure" script
necessary to build Xastir.  The directory must always be
"bootstrapped" before proceeding.

<details>
<summary>Bootstrapping code from a tarball</summary>

If you are working from a tarball of source code and followed the
path suggestions above:

```
      cd ~/src/XASTIR/Xastir-Release-X.Y.Z
      autoreconf -i
```
</details>

<details>
<summary>Bootstrapping a git clone</summary>

If you grabbed a clone from git and followed the recommendations above:

```
      cd ~/src/XASTIR/Xastir
      autoreconf -i
```
</details>

<details>
<summary>Using the "bootstrap.sh" script instead</summary>

Older install instructions told you to use the "bootstrap.sh" script.
This does the same thing as "autoreconf -i", and is the old-fashioned
way of getting configure created.  This script still works, and you
can run it from the directory where your Xastir source code by typing:

   ```
   ./bootstrap.sh
   ```

Successful run of the bootstrap.sh script will show the following
output:

```
    5) Removing autom4te.cache directory...
    4) Running aclocal...
    3) Running autoheader...
    2) Running autoconf...
    1) Running automake...
   Bootstrap complete.
```

If you don't see "Bootstrap complete" at the end, it didn't work and
the error messages output should guide you to the source of the
problem (usually this only fails when you have not installed all the
necessary autoconf/automake tools).

</details>

This bootstrap procedure creates the "configure" script you need in
the next step.

## Create a build directory and run configure in it with any necessary options

In order to build Xastir, the configure script you just created must
be run.  Configure tries to work out what you've got installed and
whether it can find all of the pieces it needs.  In many cases on
Linux you can get away with running it with no options at all and
it'll find everything it needs.  In some cases you might need to
provide it with hints about where to find things like libraries and
headers. And there are a number of configure options that allow you to
control whether to skip some features you don't want, even if you've
got all the pieces installed that would normally enable them.

<details>
<summary>Out-of-source builds</summary>
We strongly recommend doing configuration and building of Xastir in a
"build directory" rather than right in the same directory as the
source code.  The reason for this is that doing so leaves the source
code directory completely pristine, and only creates new stuff in the
build directory.  This makes it much easier to clean up and start over
(you can simply delete the build directory), and also makes it easier
to spot when something has accidentally been changed in the source
tree.
</details>

The examples below all have the same basic steps:  create a
new directory and move into it, then run configure in it.  The only
difference between them is whether you have to give any arguments to
configure.

### The simplest example possible ###

Xastir can be built with the bare minumum of external libraries.  Such
a build can function as an APRS client, but with minimal map support
and no optional features.  We do not recommend this build unless you
absolutely need the bare bones.

The absolute bare minimum of external libraries was listed above.  You
cannot build Xastir at all without at least those.

<details>
<summary>A bare-bones Xastir install</summary>

Create a new directory in which to build, and run configure in it:

```
mkdir ~/MyXastirBuildDirectory
cd ~/MyXastirBuildDirectory
~/src/XASTIR/Xastir/configure
```

Here we're assuming you got Xastir source code from git and already
bootstrapped, and the bootstrap process showed no errors.

This may be all you need, and if all you have done was install the
minimum required libraries you should see configure exit with this
message:

```
xastir X.Y.Z has been configured to use the following
options and external libraries:

MINIMUM OPTIONS:
  ShapeLib (Vector maps) .................... : no

RECOMMENDED OPTIONS:
  Xpm / Snapshots ........................... : no
  GraphicsMagick/ImageMagick (Raster maps) .. : no
  pcre (Shapefile customization) ............ : no
  Berkeley DB map caching-Raster map speedups : no
  internet map retrieval .................... : no
  Nominatim Geocoding ....................... : no

FOR THE ADVENTUROUS:
  AX25 (Linux Kernel I/O Drivers) ........... : no
  libproj (USGS Topos & Aerial Photos) ...... : no
  GeoTiff (USGS Topos & Aerial Photos) ...... : no
  Festival (Text-to-speech) ................. : no
  GPSMan/gpsmanshp (GPS downloads) .......... : no

xastir will be installed in /usr/local/bin.
Type 'make' to build Xastir (Use 'gmake' instead on some systems).
```

If you've installed optional libraries and they were properly located
by configure, then some of these "no" lines will have "yes" instead.

</details>

### Slightly more involved examples ###

Most users will not want the bare minimum install of Xastir, as it is
quite limited in what types of maps it can display and what features
it has.  Look over the list of optional libraries above, and add them
to your system with your package management system.

For the most part, Xastir's configure process will automatically find
any optional libraries you've installed, using exactly the same
procedure as the "bare bones build" above:

<details>
<summary>Commands for configuring Xastir</summary>

```
mkdir ~/MyXastirBuildDirectory
cd ~/MyXastirBuildDirectory
~/src/XASTIR/Xastir/configure
```
</details>

However, some systems are
set up to put packages in odd places where configure can't find them,
and it needs some hints.

<details>
<summary>On package installation directories by package management
systems</summary>

Some systems like to install the headers for "libgeotif" into
"/usr/include/geotiff" instead of directly into "/usr/include".  If
that is the case, configure simply won't find them.  In that case, one
has to tell configure to tell the C preprocessor to add an additional
place to look for header files.  So on those systems one would have to
do:

```
cd ~/MyXastirBuildDirectory
~/src/XASTIR/Xastir/configure CPPFLAGS="-I/usr/include/geotiff"
```

On most Linux systems, that's the extent of the complexity you might
need.
</details>

<details>
<summary>When lots of stuff is in weird places</summary>

Similarly, on systems like FreeBSD, third-party packages do not
install *anything* into "/usr/include" or "/usr/lib" but rather into
"/usr/local/lib" or "/usr/local/include".  In that case, you'd have to
tell the C preprocessor and linker to look in extra places, too:

```
cd ~/MyXastirBuildDirectory
~/src/XASTIR/Xastir/configure CPPFLAGS="-I/usr/local/include" LDFLAGS="-L/usr/local/lib"
```

Note that systems like Macs often require add-on package managers like
"homebrew" or "macports" which love to put headers and libraries in
strange places where the C compiler and linker don't look by default.
The techniques above apply there, too.  You can stack up options, too,
such as:

```
cd ~/MyXastirBuildDirectory
~/src/XASTIR/Xastir/configure CPPFLAGS="-I/usr/local/include -I/some/weird/place/include" LDFLAGS="-L/usr/local/lib -L/some/weird/place/lib"
```

</details>

<details>
<summary>When things get more complicated</summary>

On my own system, the Berkeley DB libraries are in a weird place, and
GraphicsMagick will not work with the default system C compiler at
all.  So in my case, I have to tell configure exactly where to look
for those libraries, and which compiler to use.  I have to run
configure as:

```
cd ~/MyXastirBuildDirectory
../Xastir/configure --with-bdb-incdir=/usr/local/include/db18 --with-bdb-libdir=/usr/local/lib CFLAGS="-O2 -g" CC=gcc13 CXX=g++13
```

Here, I've had to specify where the Berkeley headers are, where
the libraries live, and what C and C++ compiler to use. Since db18.1
is the most recent version installed configure will find and use it by
default.

<details>
<summary>Forcing Xastir to use the older of multiple installed
versions of DB</summary>

It is critically important when building with Berkeley DB that the
headers in the bdb-incdir are for the same version of Berkeley DB as
the most recent version present in the library directory.  If one
has both Berkeley DB 5 and Berkeley DB 18.1 installed, Xastir will use
the most recent version present, even if one has told it to use an
older set of headers.

```
cd ~/MyXastirBuildDirectory
~/src/XASTIR/Xastir/configure --with-bdb-incdir=/usr/local/include/db5 --with-bdb-libdir=/usr/local/lib CFLAGS="-O2 -g" CC=gcc13 CXX=g++13 LIBS="-ldb-5.3"
```

   The example above forces Xastir to use the
older library even if a newer one is present, because it is also using
the older header files per the setting of "--with-bdb-incdir".

Here, I'm telling it to look in special places when looking for
Berkeley DB headers and libraries, to use a specific (non-default)
compiler, to use specific compiler options (CFLAGS), and to use the
Berkeley DB library "libdb-5.3" (LIBS) irrespective of any other that might
be found on the system.
</details>
</details>

If you've installed ALL of the optional libraries and Xastir's
configure has found them all, its output will look like this:

```
xastir X.Y.Z has been configured to use the following
options and external libraries:

MINIMUM OPTIONS:
  ShapeLib (Vector maps) .................... : yes

RECOMMENDED OPTIONS:
  Xpm / Snapshots ........................... : yes
  GraphicsMagick/ImageMagick (Raster maps) .. : yes (GraphicsMagick)
  pcre (Shapefile customization) ............ : yes (PCRE2)
  Berkeley DB map caching-Raster map speedups : yes
  internet map retrieval .................... : yes (libcurl)
  Nominatim Geocoding ....................... : yes

FOR THE ADVENTUROUS:
  AX25 (Linux Kernel I/O Drivers) ........... : yes
  libproj (USGS Topos & Aerial Photos) ...... : yes
  GeoTiff (USGS Topos & Aerial Photos) ...... : yes
  Festival (Text-to-speech) ................. : yes
  GPSMan/gpsmanshp (GPS downloads) .......... : yes

xastir will be installed in /usr/local/bin.
Type 'make' to build Xastir (Use 'gmake' instead on some systems).
```

If you know you've installed some libraries that should have been
found and the result is a "no" somewhere in that display, then go back
and see the sections on what to do when the system has installed them
in funny places.

One final note: every successful configure of Xastir, whether for the
minimal or maximal build, ends with a big block of results like the
one above.  If you don't see a block of text emitted by configure that
looks like this , then configure failed in some way.  None of the
remaining steps will work if configure failed.  Stop here and fix the
problem.

<details>
<summary>I don't see that block.  What's wrong?  Why did configure fail?</summary>

The usual reason is that one of the absolutely mandatory libraries
wasn't found and configure aborted.  Read the output to see what error
it thought it had, and use the file `config.log` that gets produced to
dig in detail for what exactly went wrong.  Fix that and try to
configure again.
</details>


<details>
<summary>Hints for reading config.log</summary>
The answer will be somewhere
close to the end of that file, so start reading it from the end.
Reading it from the top will be confusing, because in the process of
doing all of its work there will be many things reported that look
confusingly similar to errors, but are just how configure works.

When it aborts due to some missing feature, it'll dump out the actual
error it received and then follow it with a big block of variable
assignments.  So the *last* error messages in config.log are the ones
that will point to the real problem.
</details>

## Build Xastir ##

Once configure has completed, has announced that it has really
succeeded and that you can "make" the code, and all the options it
shows as enabled are in fact the options you wanted enabled, then just
build it (I'm assuming you're still in your build directory):

```
make
```

You should see a bunch of status updates about what it's doing and
what file is being compiled, and when it's all done you should see no
statement from "make" that it has aborted due to errors (you may see a
handful of warnings, but you can safely ignore those).

Once it's all done you can make a quick test to make sure a valid
executable was created by typing:
```
./src/xastir -V
```
which should respond with a version number, such as:
```
Xastir V2.2.3 (Release-2.2.2-210-geac1adeb)
```

This particular version number indicates that we're building from a
git clone, that it's Version 2.2.3, and that 210 code commits have
happened since the prior release 2.2.2, and that the current git
commit reference is eac1adeb.  You can ignore all that if you don't
know what it means.  The important thing that it produced a version
number and not an error message.

That's it, you've built Xastir with the options that configure said
you enabled.

## Install the code ##

You've built Xastir, but it still lives in your home directory
somewhere.  If you want it to be generally accessible on your system,
you need to install it.  You must be root to do this.

```
cd ~/MyXastirBuildDirectory
sudo make install
```

Xastir will by default have installed itself into /usr/local/bin by
this process (and its support files will generally have been installed
into /usr/local/share/xastir).

If you're running on a Linux system and have enabled AX.25 networking,
you also need to do the following command to give the binary access to
kernel AX.25 ports:
```
sudo chmod 4755 /usr/local/bin/xastir
```

## Start using Xastir

Xastir can now be run simply by typing its name at the command line.

The default map you get when starting Xastir for the first time is a
world map.  Which world map you get depends on how you built Xastir:
with the bare minimum build you get an ancient, inaccurate line map.
If you built with shapelib support, you'll get a more detailed and
more modern world map.  But if you enabled GraphicsMagick and
curl then there are many online map options available immediately in
the map chooser.  I recommend `Online/OSM_tiled_mapnik.geo`.

You will now have to get Xastir configured and connected to your TNC
or an internet APRS server.

* [Starting Xastir](#starting-xastir)
* [Configuring Xastir](#configuring-xastir)
* [Various ways to manipulate Xastir](#various-ways-to-manipulate-xastir)

### Starting Xastir:

<details>
<summary>DO NOT RUN XASTIR AS THE ROOT USER!</summary>
NEVER RUN XASTIR AS THE ROOT USER!  You're risking the
security of your system by attempting it.  Create another regular
user on your system and use that user for all of your normal
activity.  This goes for any other normal activity on the system as
well.  Only use the "root" account for maintenance activities, not
for regular user activities.  You'll thank me later!
</details>

Assuming you want to start Xastir up in the English language, you
can type (from an xterm window):

    xastir

which will start up the program without giving you back a
command-prompt in your xterm window (until Xastir exits), or you can
type (from an xterm window):

     xastir &

which will start Xastir in the background, giving you back your
xterm for more commands.  The typical way to start it is with
"xastir &".  Of course you can get fancier and attach it to your
window manager's menus or create an icon on your desktop which
starts it.  Those are operating system/window manager-specific, so
we won't cover how to do that here.

The first time you start Xastir it will show a default map of the
world plus pop up the File->Configure->Station dialog.  Enter a
callsign on that dialog and press the OK button.

<details>
<summary>Enabling weather alert shape highlighting in the United States</summary>
If you've configured in ShapeLib capability, you'll need to run
/usr/local/share/xastir/scripts/get-NWSdata as the root user in order
to get the NOAA data files you'll need for the weather alerts.  The
script requires "wget" in order to work.  Run this script periodically
(once every six months perhaps?) to keep your weather alert maps
up-to-date.  If you're not in the U.S. or one of it's possessions then
you can safely ignore this download.
</details>

<details>
<summary>Enabling weather alert highlighting outside the US</summary>
At the moment, we don't have functioning weather alerts outside the
US.  This is primarily because we don't have any functioning scripts
that download appropriate shapefiles from other countries, and have no
way of finding them.  Help from the user community would be greatly
appreciated.
</details>

### Configuring Xastir:

<details>
<summary>Menu tear-offs</summary>
Note that the menus have a dashed line near the top.  If you
click on that dashed line it acts like a cut-line for the menu and
detaches that menu from the main menu.  You can then move that menu
off to another area of your screen.  You might try that with the
File->Configure menu at this time.
</details>

* Go to File->Configure->Station and set your callsign.  Set up
other parameters/comment fields on this dialog that may need
setting.

* Go to File->Configure->Defaults and set parameters there.

You have the main parameters set now.  Next is to enable some
interfaces so that you can see some packets come across.  Easiest
might be the Internet interfaces, assuming the computer you're on
has Internet access and is hooked up to it currently.

<details>
<summary>Setting yourself up with an Internet APRS feed</summary>

* Run "callpass" in another Xterm window in order to generate your
Pass-code number.  Save that number as you'll need it for each
Interface dialog where you might need to authenticate your callsign.
Of course you can always run callpass again if you forget it!

* Go to Interface->Interface Control menu to open the Interface
Control dialog, then click on "Add", which will pop up a dialog box
for chosing the interface type.
   *  Click "Internet Server".  Another dialog will come up that
   allows you to enter the Host, and the Port.
   * Enter your Pass-code number here.  You may choose "Activate on
Startup?" and the "Reconnect on NET failure?"  options on this box,
which tell Xastir to start the interface every time Xastir starts up,
and to try to reconnect if the connection to the server drops.
   * You may also assign a comment to this interface which describes the
interface better for you.
   * Click "OK" to create the interface.  If you checked "Activate on
   Startup?" then the interface will start as well and you'll be
   receiving packets.
   * If you didn't select "Activate on Startup?" in the interface
property dialog it will not start up automatically.   You can start it
manually by highlighting the interface you just created in the Interface Control
dialog, then clicking "Start."

<details>
<summary>Finding a server and filtering your feed</summary>
Browse "http://www.aprs2.net/" to find a reasonable set of servers
to start with.  Another possibility is to use "rotate.aprs2.net"
port 14580, which theoretically should rotate among the available
second-tier servers.  See "http://www.aprs2.net" for more info.
You'll need to put in a filter string, such as "r/35/-106/500" which
shows you stations that are within 500km of 35dN/106dW (Thanks for
that one Tom!).  For additional filter settings check out:

 https://www.aprs-is.net/javAPRSSrvr/javAPRSFilter.aspx


* Start that interface from the Interface->Interface Control dialog if
it's not started already, by selecting the interface and clicking the
Start button.  You'll see icons in the lower right
toggling and see callsigns in the lower left status box if packets
are coming in.
</details>
</details>

One thing about configuration:  Most things don't get written to
Xastir's config file until you choose either "File->Configure->Save
Config Now!" or you exit Xastir.  Map Selections however are
immediate.

<details>
<summary>Creating other interfaces</summary>
* Creating/starting interfaces for other types of devices is
similar.  If you're wanting to create AX.25 kernel networking ports
you'll have to refer to the HAM HOWTO documents and perhaps the
linux-hams mailing list for help.  For AGWPE connections refer to
that AGWPE docs and mailing list.

It's recommended that if you run a local TNC, you run it in KISS
mode.  You can do that via the Serial KISS TNC interface, or via
AX.25 Kernel Networking ports.

Some of the more esoteric types of interfaces may require some
questions on the Xastir list.  Don't be afraid to ask them as we've
all been there before.
</details>

### Various ways to manipulate Xastir

You may interact with the Xastir application using keyboard and mouse.
The specific operations you can do are enumerated in
[[Keyboard-And-Mouse-operations]] .

In addition to these basics, you have other ways of bending Xastir to
your will.

<details>
<summary>Changing the Language</summary>

If you want to start Xastir using some other language, you do that
with command-line switches when you start Xastir.  Once you use one
of these switches, that language option becomes "sticky", meaning
you won't have to enter that command-line switch again unless you
wish to change languages.

If you type "xastir -?", which is an invalid command-line option,
you'll see this:

```
  xastir: invalid option -- h

  Xastir Command line Options
  -c /path/dir       Xastir config dir
  -f callsign        Track callsign
  -i                 Install private Colormap
  -geometry WxH+X+Y  Set Window Geometry
  -l Dutch           Set the language to Dutch
  -l English         Set the language to English
  -l French          Set the language to French
  -l German          Set the language to German
  -l Italian         Set the language to Italian
  -l Portuguese      Set the language to Portuguese
  -l Spanish         Set the language to Spanish
  -l ElmerFudd       Set the language to ElmerFudd
  -l MuppetsChef     Set the language to MuppetsChef
  -l OldeEnglish     Set the language to OldeEnglish
  -l PigLatin        Set the language to PigLatin
  -l PirateEnglish   Set the language to PirateEnglish
  -m                 Deselect Maps
  -p                 Disable popups
  -t                 Internal SIGSEGV handler enabled
  -v level           Set the debug level
  -V                 Print version number and exit
```
</details>

<summary>Other Possible External Stimuli</summary>

If you send Xastir a signal (using "kill"), you can force it to
perform some action based on which signal you send.

* Send a SIGUSR1 to cause a snapshot to be taken.
* Send a SIGHUP to cause Xastir to save/quit/restart.
* Send a SIGINT, SIGQUIT, or SIGTERM to cause Xastir to quit.
* Connect to TCP port 2023 if Server Port is enabled to send/receive packets.
* Send to UDP port 2023 via the `xastir_udp_client` program to inject packets.
</details>

## Miscellaneous notes (these don't belong here)

This information needs to be moved elsewhere on the Github wiki

<details>
<summary>A Note About the Map Directory</summary>

The map directory (/usr/local/share/xastir/maps/) is free-form,
meaning you can have links in there, subdirectories, etc.  Organize
it in any way that makes sense to you.  From within the Map Chooser
you can select a directory name, which will select every map
underneath that directory, so keep that in mind while organizing
your maps.
</details>

<details>
<summary>Enabling Weather Alerts</summary>

You must have Shapelib compiled into Xastir, which also requires the
PCRE2 library and its development headers to be installed.  Install
NOAA shapefile maps as specified in README.MAPS.  These files must be
installed into the /usr/local/share/xastir/Counties/ directory.  You
may use this script to download/install them for you:

    "/usr/local/share/xastir/scripts/get-NWSdata"

which must be run as the root user, and requires "wget" to work.

A neat trick:  You can copy some of these maps into the
/usr/local/share/xastir/maps directory somewhere (a new subdirectory
under there is always fine), then you can select some of these maps
as regular Xastir maps as well.
</details>

<details>
<summary>Enabling FCC/RAC Callsign Lookup</summary>

Run the /usr/local/share/xastir/scripts/get-fcc-rac.pl script as root,
which will download and install the proper databases into the
/usr/local/share/xastir/fcc/ directory.  At that point the callsign
lookup features in the Station Info dialog and in the "Station->Find
Station" menu option should be functional.
</details>


<details>
<summary>Enabling Audio Alarms</summary>

Download and install sample audio files from Xastir's GitHub
download site:

    git clone http://github.com/Xastir/xastir-sounds

Copy the files to your Xastir sounds directory, for instance `/usr/local/share/xastir/sounds/`

Install a command-line audio player.  Call out the path/name of that
player in the File->Configure->Audio Alarms dialog.  Common ones are
vplay and auplay, but there are many others.  Enable the types of
alarms you desire in that same dialog.

You should be able to test it manually from a shell by typing the
command in something like this:  vplay filename

Once you find a command that works, type it into Xastir's Audio
Alarms dialog exactly the same except omit the filename.
</details>

<details>
<summary>Enabling Synthesized Speech</summary>

This is currently available only on  Linux/FreeBSD.

* Install the Festival Speech Synthesizer.  Configure/compile support
for it into Xastir.  Start up the Festival server before starting
Xastir using `festival --server &`.  Xastir should start up and
connect to the server.  Use the options in File->Configure->Speech to
decide which things you'd like Xastir to speak to you about.

Note that the Proximity Alert option in the File->Configure->Speech
dialog uses the distances set in the File->Configure->Audio Alarms
dialog.
</details>

<details>
<summary>Enabling GPS Waypoint/Track/Route Download Support</summary>

Install GPSMan and gpsmanshp.  Configure/compile support for it in
Xastir.  Start up GPSMan separately and configure it for your GPS
and serial port.  You'll see download options for each type on the
Interface menu.

Note that Xastir requires a version of gpsman at least as recent as 6.1.  Older
versions of gpsman may not work.
</details>

<details>
<summary>Transmit Enable/Disable Options</summary>

Each interface has a separate transmit enable.  The Interface menu
also has a few global transmit enables.  All of these must be
enabled for a particular interface to transmit.  Also, for Internet
servers, you typically need to authenticate with the server using
your callsign/pass-code before you're allowed to inject packets into
the Internet stream which may get gated out to RF.  If you just want
to talk to other Internet users, you don't need a pass-code to
authenticate to the servers.
</details>

<details>
<summary>Igating Options</summary>

There are igating options on each local TNC interface.  There are
other global igating options on the File->Configure->Defaults
dialog.  The global option sets restrictions on all igating.
</details>

<details>
<summary>Where stuff is kept</summary>

Per-user configurations are kept in each user's ~/.xastir directory, by
default.  In particular the ~/.xastir/config/xastir.cnf file is where most
of the configs are kept.  This directory can be optionally specified using
the -c /path/dir command line option.  Make sure you specify a directory,
not a file!  Xastir will create the directory and several subdirectories if
they do not exist when you start up.

A few executables are installed in /usr/local/bin/.

Scripts are installed in /usr/local/share/xastir/scripts.

Maps are installed in /usr/local/share/xastir/maps/.  Lots of other
directories are under /usr/local/share/xastir/.
</details>
