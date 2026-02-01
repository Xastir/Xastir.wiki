# A Quick-Start guide to using Xastir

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

>[!NOTE]
> Xastir has some code designed to help users with very small screens
> (think Raspberry Pis with small flat screen displays) to
> use the code.  It will start up with a very small window (590x420
> pixels) by default, and the station configuration dialog will be
> even smaller and have scroll bars so you can get to all its fields.
>
> This is great if you have such a small screen.  But if you have a
> large monitor this can be annoying startup behavior.  You can
> override Xastir's default behavior by specifying an initial geometry
> that is more reasonable for your monitor.  For example,
>
>    xastir -geometry 1280x960 &
>
> If you already started up without the -geometry flag, you can always
> just resize the main window through your window manager, then resize the
> setup dialog after that.
>
> After the initial startup, Xastir remembers what window size you
> used last and starts up again at the same size so you only need to
> do this once.
>

<details>
<summary>Users of 4K and higher resolution monitors might need to scale Xastir</summary>

Xastir is not optimized for high-density, high-DPI monitors, and was
pretty much written when 92DPI displays were the best there were.  If you
have something like a 4K display, you may find Xastir's display so
tiny you can't read it, even if you use the "-geometry" trick to make
it bigger.

You have several options.  The hamfisted way to do it would be to use
a scaling option that tells your display manager to zoom everything in
to double size.  Most systems have such an option.

Another option is to use a package called "xpra" that includes a
script called `run_scaled`.  Without getting into the details of how
xpra actually works, this script allows you to run Xastir
so it displays at double size, but leaves all the other applications
at normal size.  Install "xpra" from your system's package manager,
and run Xastir as:

```
   run_scaled --scale=2 xastir -geometry 1920x1080
```
to get a nice, big window that is scaled up to fit your massive,
high-resolution display.

Note that this script is only present in versions of xpra after
version 4.1, the current version is 6.4.3.  Almost all distros have
outdated versions in their package management systems.  It is better
to install the package from the xpra distribution channel.  See
https://github.com/Xpra-org/xpra/wiki/Download and
https://github.com/Xpra-org/xpra/wiki/Distribution-Packages (for all
the reasons you shouldn't use your distro's packaged version).
</details>


The first time you start Xastir it will show a default map of the
world plus pop up the [[File->Configure->Station|Configure-Station]] dialog.  Enter a
callsign on that dialog and press the OK button.

<details>
<summary>Enabling weather alert shape highlighting in the United States</summary>
If you've configured in ShapeLib capability, you'll need to run
/usr/local/share/xastir/scripts/get-NWSdata as the root user in order
to get the NOAA data files you'll need for the [[weather alerts|Weather-Alerts]].  The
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

### Choosing your basic map

The default map you get when starting Xastir for the first time is a
world map.  Which world map you get depends on how you built Xastir:
with the bare minimum build you get an ancient, inaccurate line map.
If you built with shapelib support, you'll get a more detailed and
more modern world map.

If you enabled GraphicsMagick and curl then there are many online
map options available immediately in the map chooser.  I recommend
`Online/OSM_tiled_mapnik.geo`.  This is a much more detailed,
world-wide map that will serve well for most use cases.

You will find your options for maps in the [[Map Chooser|Map-Chooser]].

### Configuring Xastir:

<details>
<summary>Menu tear-offs</summary>
Note that the menus have a dashed line near the top.  If you
click on that dashed line it acts like a cut-line for the menu and
detaches that menu from the main menu.  You can then move that menu
off to another area of your screen.  You might try that with the
[[File->Configure|File-Configure]] menu at this time.
</details>

* Go to [[File->Configure->Station|Configure-Station]] and set your callsign.  Set up
other parameters/comment fields on this dialog that may need
setting.

* Go to [[File->Configure->Defaults|Configure-Defaults]] and set parameters there.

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

* Go to [[Interface->Interface Control|Interface-Control]] menu to open the Interface
Control dialog, then click on "Add", which will pop up a dialog box
for chosing the interface type.
   *  Click "[[Internet Server|Internet-Server]]".  Another dialog will come up that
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


* Start that interface from the [[Interface->Interface Control|Interface-Control]] dialog if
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

See [[Interface Setup|Interface-Setup]] for guidance on setting up
additional interfaces of various types.

<details>
<summary>Old statement about other interfaces</summary>
* Creating/starting interfaces for other types of devices is
similar.  If you're wanting to create AX.25 kernel networking ports
you'll have to refer to the HAM HOWTO documents and perhaps the
linux-hams mailing list for help, though we provide a brief example
for a simple set up in [[Simple-AX25]] and documentation of our
[[AX25 Interface]] on our wiki page.  For [[AGWPE]] connections refer to
that AGWPE docs and mailing list.

It's recommended that if you run a local TNC, you run it in KISS
mode.  You can do that via the Serial KISS TNC interface, or via
AX.25 Kernel Networking ports.

Some of the more esoteric types of interfaces may require some
questions on the Xastir list.  Don't be afraid to ask them as we've
all been there before.

</details>
</details>

### Various ways to manipulate Xastir

You may interact with the Xastir application using keyboard and mouse.
The specific operations you can do are enumerated in
[[Keyboard-And-Mouse-operations]] .

In addition to these basics, you have other ways of bending Xastir to
your will.

#### Changing the Language

See [[Languages]].
