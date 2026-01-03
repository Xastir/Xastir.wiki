# Installing Xastir on Ubuntu

These are the system-specific installation instructions for Ubuntu
24.04 LTS.  They are probably valid for other releases of Ubuntu, and
are very likely close for other Debian variants (including Raspbian).

As we get more user input on the accuracy of that statement, we'll
update.

## There is an Xastir package in the package manager

But at least for the Ubuntu LTS version 24.04 it's very old, version 2.2.0.
You are better off building from source.

## Getting dependent libraries

To install packages on Ubuntu you use "apt install".

The following command should be sufficient to install all packages
needed for a complete build of Xastir on Ubuntu systems, plus those
necessary to set up and use AX.25 networking.  Note that it
also loads some packages of X fonts that are expected by Xastir but
not part of a normal Ubuntu install.

```
sudo apt install build-essential autoconf automake xorg-dev libmotif-dev graphicsmagick libgraphicsmagick1-dev  libcurl4-openssl-dev libpcre2-dev libdb-dev shapelib libshp-dev libxpm-dev libproj-dev festival festival-dev libgeotiff-dev gpsman gpsmanshp libcjson1 libcjson-dev xfonts-100dpi xfonts-75dpi libax25-dev ax25-apps ax25-tools git
```

## Configure requires an extra argument

Ubuntu's libgeotiff package places the headers in a place that
Xastir's configure won't find them.  So you need to give it a hint.

```
/path/to/Xastir/configure CPPFLAGS="-I/usr/include/geotiff"
```

## Everything else is per the general building guidance

The remaining steps of building Xastir are exactly as provided in
[[Installing Xastir|Installing-Xastir]].

## Useful tools

While the list of packages above is enough to get Xastir built with
all optional features, there are a few additional packages that can
come in handy if you want to roll your own maps.

  * geotiff-bin:  This is a package of applications that would
    normally be installed with the geotiff library if you built it
    from source, but the package management system has split out from
    the libraries and development headers as a separate package
  * gdal-bin:  This will cause gdal libraries to be installed as well,
    and provides tools that are part of the [GDAL](https://gdal.org)
    package.  These are advanced tools for manipulating map data, and
    are referred to often in our [[advanced map
    topics|Advanced-Map-Topics]] page.

You don't need these packages unless you're doing a lot of work
rolling your own maps.
