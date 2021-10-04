Welcome to the ViewTouch wiki!

Topics at right  >>>

Important GitHub GUI tip > Click on those three dots at right, then select 'Insights', then select 'Network Graph'.

***


In 1986 ViewTouch was the world's first, original restaurant point of sale (PoS) solution on the Atari ST.  Today ViewTouch is based on Debian Linux and The X Window System, running on the Raspberry Pi and most other CPU platforms.

ViewTouch is a Point of Sale Window Manager for Linux with an integrated Graphical Toolkit so anyone can build a touchscreen interface (i.e., a complete hospitality point of sale and workgroup solution) with one's own unique menu and table layout.  Standard graphical resolution is 1080p.  The unique nature of point of sale software is that the user interface can only be completed by the end user.  This task is achieved by end users learning how to use the integrated Graphical Toolkit. In ViewTouch, we invoke the Toolkit by logging in as the user 'Editor' and entering 'Edit Mode' with the F1 key.

The [Raspberry Pi image is available for download here !](http://www.viewtouch.com/RPi.viewtouch.img.zst).

The ViewTouch Image download includes [the ViewTouch Point of Sale desktop](http://www.viewtouch.com/Desktop.png), script-based icons and links to various useful userland packages explained in the DeskTop section of the Wiki. Everything one needs, quite literally at one's fingertips! Decompression of the image file requires dtrx, Xarchiver or Xstd.  Writing of the decompressed image file is handled nicely by ddrescue (using the -f argument), or Raspberry Pi Imager, available for all platforms.

There is an icon (a blue sphere) on the ViewTouch RPi desktop which runs a bash script, pull.sh to download, compile, link and install the most recent source code which is available at Github.

ViewTouch leverages the secure (i.e., SSH) remote display capabilities of 'X'.  Multiple Android and Chrome devices can become ViewTouch terminals, thanks to the network transparency of The X Window System on which ViewTouch is built.  Even the Raspberry Pi Zero W ( $10 !!) works well to drive a touchscreen as a remote graphical terminal.  This is achieved by downloading [the ViewTouch X Server apk](http://www.viewtouch.com/ViewTouch-1.11.40.apk) to any Android or Chrome device.  On the ViewTouch Desktop there is a QR Code which automatically installs the ViewTouch X Server apk on any Android or Chrome device.

Restaurateurs wishing training and 24/7 support should contact Gene through the information at http://www.viewtouch.com/contact.html