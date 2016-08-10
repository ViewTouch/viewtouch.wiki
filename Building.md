This assumes that you are building on a Debian 8 system. ViewTouch binary files are designed for both 32 bit and 64 bit systems. X86 & ARM are the most common targets. On Debian the name for X86_64 is AMD64 and refers to both Intel and AMD.

## Before Building:
You need:

*  G++
*  G++-5 or G++-6 
*  xorg-dev
*  xfonts-base
*  libmotif-dev
*  libfreetype6-dev
*  cmake
*  git
*  (see expanded list at bottom)

(apt refers to either apt-get or aptitude)

    apt install xorg-dev libmotif-dev freetype6-dev cmake git xfonts-base
    apt install build-essential (optional: If you are not building Debian packages, you don't need this)

As root, create /usr/viewtouch, then give ownership of this directory to user viewtouch
	mkdir /usr/viewtouch && chown viewtouch.viewtouch /usr/viewtouch

Switch to user viewtouch
	su viewtouch

create the binary directory for ViewTouch
	mkdir /usr/viewtouch/bin

create the data directory for ViewTouch
	mkdir /usr/viewtouch/dat

(When ViewTouch runs, the data directory, /usr/viewtouch/dat is automatically be created if it doesn't exist.)

Build binaries as a local user

##Building:

    cd ~

    git clone https://github.com/ViewTouch/viewtouch.git

    cd viewtouch

    mkdir build

    cd build

    cmake ..

    make

    ln -s /usr/viewtouch/dat/ dat ..

    make install

Subsequent git pulls do not require repeating the commands to create either the build directory or the symbolic link to /usr/viewtouch/dat.

###Note:
The cmake .., make, and make install commands are entered from the ~/viewtouch/build directory.

If it is necessary to do a make clean in cmake, remove ~/viewtouch/build/CMakeCache.txt 

cmake . will regenerate the cmake files. This is necessary if you add a new file to source folder that is selected by *.cc, for example.  While this isn't a "clean" per se, it does "clean" up the cmake files by regenerating the caches.

##Building: (alternative option)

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

##Getting the Graphical files to run ViewTouch:

There are two types of graphics files in ViewTouch.  The first type is a single file, vt_data.  It resides in /usr/viewtouch/bin and provides graphical 'pages' which are needed by and common to all users.  All of the remaining graphics files are of the second type and reside in /usr/viewtouch/dat.  They provide graphical pages which are unique for each user's restaurant's menu pages.

There are key data files in /usr/viewtouch/dat which are graphical files and are unique to each user's menu:
*  menu.dat
*  zone_db.dat
*  tables.dat

The data files which are not graphical files but which populate the graphical vt_data graphics file are:
*  employee.dat
*  settings.dat
*  exception.dat
*  inventory.dat
*  locale.dat
*  media.dat

(settings.dat holds custom user settings which populate the vt_data graphical file.  employee.dat holds the list of employees which also populates vt_data.)

Go to http://www.viewtouch.com/vt_updates and download vt_graphics_fileset.tar to /usr/viewtouch.  The ViewTouch Graphics Fileset tar file which holds a starting set of graphical pages for tables and menu is extracted with tar -xvf.

The /usr/viewtouch directory can hold other viewtouch data directories other than the default /usr/viewtouch/dat directory.  To run ViewTouch with different menus than the menu in /dat use this format to launch them:
`/usr/viewtouch/bin/vtpos path /usr/viewtouch/your.directory` 

Contact information for ViewTouch is at <http://viewtouch.com/contact.html>.  Anyone may also call me, Gene Mosher, with comments or questions.

Start ViewTouch with

    /usr/viewtouch/bin/runonce (prevents users from running more than one copy of viewtouch)

or

    /usr/viewtouch/bin/vtpos (allows data sets from other directories than /usr/dat)

or

    /usr/viewtouch/bin/vtrun

Desktop Launchers and/or Panel Launchers for these commands make running ViewTouch simple when using touchscreens.  A launcher with runonce prevents multiple copies of ViewTouch from running simultaneously in a production setting.  A launcher with vtpos -p dirname allows multiple launchers to provide selection of any of various multiple alternative directories and Point of Sale menu filesets to the default fileset in /usr/viewtouch/dat.

ViewTouch Point of Sale should start and you should find yourself at ViewTouch Page One with Gene Mosher's ViewTouch Logo and a tenkey logon.

On Debian ViewTouch automatically finds the core fonts it requires.  These are shown (and are downloadable) at http://viewtouch.com/vt_fonts/

A ViewTouch pdf user manual by Alex Underwood can be found at http://www.viewtouch.com/vt_manuals

The following development libraries will be installed with the above development packages.
	libX11-dev
	libfontconfig1-dev
	libxrender-dev
	libxt-dev
	libxft-dev
	libxmu-dev
	libxpm-dev
	libzlib1g-dev
