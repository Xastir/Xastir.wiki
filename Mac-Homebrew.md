# Installing Xastir on Macintosh with Homebrew

Macs don't have a built-in package management system.  You have to
install an add-on.

This page is being written by a non-Mac user, cribbing off of what was
done in our Github Actions automated testing script.

## Getting dependent libraries
* Install [homebrew](https://brew.sh)
* Install XQuartz:  `brew install xquartz --cask`
* Install required libraries: `brew install autoconf automake libtool berkeley-db graphicsmagick libgeotiff openmotif pcre proj shapelib cjson git`

## Configuring Xastir

Homebrew installs all of these packages in a place where the compiler
won't look without help.  You have to give configure extra arguments
to make it work.

```
/path/to/configure CPPFLAGS="-I/usr/include/geotiff -I/opt/homebrew/include -I/opt/homebrew/opt/berkeley-db/include" "LDFLAGS=-L/opt/homebrew/lib -L/opt/homebrew/opt/berkeley-db/lib"
```

## Everything else is per the general building guidance

The remaining steps of building Xastir are exactly as provided in
[[Installing Xastir|Installing-Xastir]].
