# Operating Xastir

## For the impatient

We have a [[Quick Start|Operating-Quickstart]] page that describes how
to get Xastir running for the first time, with a basic map and just an
internet connection.

## Menus

The top bar of the Xastir window contains a set of menus, some check
boxes that change what operations are available with the mouse, and
some buttons for zooming and panning the map.

<details>
<summary>About Menu Tear-offs</summary>
Note that all of the menus have a dashed line near the top.  If you
click on that dashed line it acts like a cut-line for the menu and
detaches that menu from the main menu into a persistent window.  You
can then move that menu window off to another area of your screen.  If
you're spending a lot of time using one particular menu, this can come
in handy.
</details>

* [[File|File-Menu]]
* [[View|View-Menu]]
* [[Map|Map-Menu]]
* [[Station|Station-Menu]]
* [[Message|Message-Menu]]
* [[Interface|Interface-Menu]]
* [[Help|Help-Menu]]

## Setting up interfaces

Yeah, we need to have a page for that.  Put it here: [[Interface Setup|Interface-Setup]]

## Working in the map window

If you right click in the map window, you will get a
[[Map Pointer Menu|Map-Pointer-Menu]] that allows you to manipulate
the map zoom level, query station information, and other operations.

More to come. Eventually.

## Miscellaneous notes

This is a random collection of operating notes copied from the
INSTALL.md file of Xastir.  They might need to be moved elsewhere, but
here is better than in installation notes.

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
