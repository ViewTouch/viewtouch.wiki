This assumes that you are building on a Debian 8 system.

## Before Building:
You will need:

*  build-essential
*  xorg-dev
*  libmotif-dev
*  freetype6-dev

    apt install build-essential xorg-dev libmotif-dev freetype6-dev

The folder structure you will need:

/usr/viewtouch

/usr/viewtouch/bin/

/usr/viewtouch/dat/

/usr/viewtouch/fonts/

All of these folders need to be owned by the user attempting to run Viewtouch.

##Building
Start by cloning down ViewTouch from the Github repo:

    git clone https://github.com/ViewTouch/viewtouch.git

CD into the directory

    cd viewtouch

Copy build_number.h.in to build_number.h

    cp build_number.h.in build_number.h

Then run

    ./configure

Then run

    make

This should compile ViewTouch and stick the Binaries in the /usr/viewtouch/bin folder.

If it fails due to missing ft2build.h, change the following line in Makefile.in

    INCDIRS         = -I/usr/X11R6/include -I/usr/local/include -Imain/ -Izone/ -Iterm/ -I. \
                  -I/usr/include/g++-3/ -Iexternal/ -I/usr/local/mcve/include

to

    INCDIRS         = -I/usr/X11R6/include -I/usr/local/include -Imain/ -Izone/ -Iterm/ -I. \
                  -I/usr/include/g++-3/ -Iexternal/ -I/usr/local/mcve/include -I/usr/include/freetype2

##Running:

Before you can run ViewTouch, you need to get the contents of the dat and possibly fonts folder from Viewtouch. You can find the contact information at [this page](http://viewtouch.com/contact.html).

Once you have obtained these files, put the files that go in the dat folder in /usr/viewtouch/dat/, and the fonts in /usr/viewtouch/fonts/.

You should be able to start ViewTouch by running

    cd /usr/viewtouch/bin
    
    ./vtpos

or

    ./vtrun

It should start up and show you the signin page.