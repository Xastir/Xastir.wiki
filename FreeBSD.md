# Installing Xastir on FreeBSD

## There is an Xastir port in the Xastir ports system

But it's version 2.2.0 from 2023, and is lacking a port maintainer.
You are much better off just building from source.

## Installing dependent libraries

Use the "pkg install" command to install packages that Xastir needs.

This command will install everything needed for a full build.

```
sudo pkg install -y devel/autoconf devel/automake print/freetype2 graphics/jasper graphics/jbigkit graphics/lcms2 graphics/png devel/shapelib graphics/tiff graphics/webp graphics/libwmf devel/pcre2 graphics/libjxl graphics/libjxl graphics/GraphicsMagick graphics/libgeotiff ftp/curl databases/db18 lang/gcc13 x11-toolkits/open-motif audio/festival devel/libcjson
```

## Configure needs some extra help

You must use `gcc` to compile Xastir with GraphicsMagick, as you
cannot link GraphicsMagick using the default Clang compiler.  You must
specify this by adding a CC setting to configure.  At the time I'm writing this the latest version of gcc is version 13, so I'm using `gcc13`.

You must tell Xastir's configure to look in /usr/local/lib and
/usr/local/include/db18 for Berkeley libraries and headers.  Use the
"--with-bdb-incdir" and "--with-bdb-libdir" flags.

This configure line should do the trick:
```
/path/to/Xastir/configure --with-bdb-incdir=/usr/local/include/db18 --with-bdb-libdir=/usr/local/lib CFLAGS="-O2 -g" CC=gcc13
```

where "/path/to" is the path to wherever you actually unpacked the
Xastir source code.

## Everything else is per the general building guidance

The remaining steps of building Xastir are exactly as provided in
[[Installing Xastir|Installing-Xastir]].

