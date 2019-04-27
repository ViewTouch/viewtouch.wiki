Welcome to the ViewTouch wiki!   Topics at right  >>>

In 1986 ViewTouch was the world's first, original restaurant point of sale (PoS) solution on the Atari ST.  Today ViewTouch is based on Debian Linux and The X Window System, running on the Raspberry Pi and most other CPU platforms.

ViewTouch includes a Point of Sale Window Manager and an integrated Graphical Toolkit so anyone can build a touchscreen interface with one's own unique menu and table layout.  Standard graphical resolution is 1080p.

This is [the Raspberry Pi image available for download from the ViewTouch web site](http://www.viewtouch.com/RPi.viewtouch.img.zst).  On the same page where the RPi image is are also found [instructions for writing the image file to a microSDHC card](http://www.viewtouch.com/nc.html).

This download includes [the ViewTouch Point of Sale desktop](http://www.viewtouch.com/Desktop.png), providing scripts and links to various useful userland packages explained in the DeskTop section of the Wiki. Everything one needs, quite literally at one's fingertips! Decompression of the image file requires Xstd.  Writing of the decompressed image file requires gddrescue.

There is an icon (a blue sphere) on the ViewTouch RPi desktop which runs a bash script to pull the most recent code from GitHub, compile it and install it.

ViewTouch leverages the remote display capabilities of 'X'; multiple Android and Chrome devices can be ViewTouch terminals, thanks to the network transparency of The X Window System on which ViewTouch is built. This is achieved by downloading [the ViewTouch X Server apk](http://www.viewtouch.com/ViewTouch-1.11.40.apk) to any Android or Chrome device.  On the ViewTouch Raspberry Pi desktop there is a QR Code which will automatically install the ViewTouch X Server apk on any Android or Chrome device which scans [this QR Code](http://www.viewtouch.com/qrcode).

Restaurateurs wishing training and 24/7 support should contact Gene through the information at http://www.viewtouch.com/contact.html