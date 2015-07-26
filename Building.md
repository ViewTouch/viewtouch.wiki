This assumes that you are building on a Debian 8 system. ViewTouch binary files are designed for 32 bit & 64 bit systems. X86 & ARM are the most common targets. 

## Before Building:
You need:

*  build-essential
*  xorg-dev
*  libmotif-dev
*  freetype6-dev
*  cmake


    apt install build-essential xorg-dev libmotif-dev freetype6-dev cmake

The directories needed are:  (All owned by viewtouch)

/usr/viewtouch

/usr/viewtouch/bin/

/usr/viewtouch/dat/

Build binaries as a local user

##Building: Method 1

    cd ~

    git clone https://github.com/ViewTouch/viewtouch.git

    cd viewtouch

    mkdir build

    cd build

    cmake ..

    make

    ln -s /usr/viewtouch/dat/ dat ..

    make install

Subsequent git pulls do not require repeating the commands to create either the build directory or the symbolic link to /usr/viewtouch/dat but the cmake .. make and make install commands are entered from the build directory.

##Building: Method 2

    cd ~

    git clone <https://github.com/ViewTouch/viewtouch.git>

    cd ~/viewtouch

    cp build_number.h.in build_number.h

    ./configure

    make

Binary files are created in /usr/viewtouch/bin.
Failure due to missing ft2build.h can be managed by changing this line in Makefile.in

    INCDIRS         = -I/usr/X11R6/include -I/usr/local/include -Imain/ -Izone/ -Iterm/ -I. \
                  -I/usr/include/g++-3/ -Iexternal/ -I/usr/local/mcve/include

to

    INCDIRS         = -I/usr/X11R6/include -I/usr/local/include -Imain/ -Izone/ -Iterm/ -I. \
                  -I/usr/include/g++-3/ -Iexternal/ -I/usr/local/mcve/include -I/usr/include/freetype2

##Getting Graphics to Run ViewTouch:

Go to http://www.viewtouch.com/vt_updates and download vt_data to /usr/viewtouch/bin and download vt_graphics_fileset.tar to /usr/viewtouch.  The ViewTouch Graphics Fileset tar file is extracted with tar -xvf.  Contact information for ViewTouch is at <http://viewtouch.com/contact.html>.

Start ViewTouch with

    /usr/viewtouch/bin/runonce

or

    /usr/viewtouch/bin/vtpos

or

    /usr/viewtouch/bin/vtrun

Desktop Launchers and/or Panel Launchers for these commands make running ViewTouch simple when using touchscreens.  A launcher with runonce prevents multiple copies of ViewTouch from running simultaneously in a production setting.  A launcher with vtpos -p dirname allows multiple launchers to provide selection of any of various multiple alternative directories and Point of Sale menu filesets to the default fileset in /usr/viewtouch/dat.

ViewTouch Point of Sale should start and you should find yourself at ViewTouch Page One with Gene Mosher's ViewTouch Logo and a tenkey logon.

On Debian ViewTouch automatically finds the fonts but on Ubuntu there is some kind of problem I don't yet understand.  The fonts which ViewTouch requires can be downloaded from http://www.viewtouch.com/vt_fonts

A ViewTouch pdf user manual by Alex Underwood can be found at http://www.viewtouch.com/vt_manuals