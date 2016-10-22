This assumes that you are building on a Debian 8 or Ubuntu system. ViewTouch binary files are designed for both 32 bit and 64 bit systems. X86 & ARM are the most common targets. On Debian the name for X86_64 is AMD64 and refers to both Intel and AMD.

## Before Building:
The following must be installed and working on your system before proceeding:

*  `G++`
*  `G++-5` or `G++-6`
*  `xorg-dev`
*  `xfonts-base`
*  `libmotif-dev`
*  `libfreetype6-dev`
*  `cmake`
*  `git`
*  (see expanded list at bottom)

In the examples below, apt-get can be replaced with aptitude, depending on which package manager is available on your system.

    apt-get install xorg-dev libmotif-dev libfreetype6-dev cmake git xfonts-base xfonts-50dpi xfonts-100dpi
    
If you are building Debian packages for distribution, you will also need the following:

    apt-get install build-essential

It is important for security reasons on a running POS system that a dedicated user is set up for the application that does not have admin privileges, and that it is given a secure password. This is helpful also should remote access to the POS terminal be required as this account can also then be used for SSH. From an account with `sudo` privileges, create the directory structure for ViewTouch:

    sudo mkdir /usr/viewtouch
    sudo mkdir /usr/viewtouch/bin
    sudo mkdir /usr/viewtouch/dat
    sudo mkdir /usr/viewtouch/src

When ViewTouch runs, the data directory, /usr/viewtouch/dat is automatically be created if it doesn't exist.

Now give ownership of these directories to a new, dedicated user `viewtouch` and set the appropriate permissions:

    sudo useradd viewtouch
    sudo passwd viewtouch
    sudo chown -R viewtouch.viewtouch /usr/viewtouch
    sudo chmod -R o+rw /usr/viewtouch

It may seem tempting to set the `/usr/viewtouch` directory as the `viewtouch` user's home directory, but this is inadvisable as it may be necessary to delete and recreate it.

Build and install the binaries as the new user by switching to it as follows:
        
    sudo su viewtouch

##Building:

    cd /usr/viewtouch/src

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
The cmake .., make, and make install commands are entered from the viewtouch/build directory.

If it is necessary to do a make clean in cmake, remove viewtouch/build/CMakeCache.txt 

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

##Getting the user interface files to run ViewTouch

There are two types of user interface (UI) data files in ViewTouch.  The first type is a single file, vt_data.  It resides in /usr/viewtouch/bin and provides system 'pages' which are needed by and common to all users. This file should not be modified when customising the application; instead the following files provide the ability to customise it for the specific installation.

These customisation files reside in /usr/viewtouch/dat.  They provide user interface pages which are unique for each user's restaurant's menu pages.

There are key data files in /usr/viewtouch/dat which are user interface files and are unique to each user's menu:
*  menu.dat
*  zone_db.dat
*  tables.dat

The data files which are not user interface files but which populate the system in other areas are:
*  employee.dat
*  settings.dat
*  exception.dat
*  inventory.dat
*  locale.dat
*  media.dat

(settings.dat holds custom user settings which populate the vt_data graphical file.  employee.dat holds the list of employees which also populates vt_data.)

Go to http://www.viewtouch.com/vt_updates and download vt_graphics_fileset.tar to /usr/viewtouch.  The ViewTouch Graphics Fileset tar file which holds a starting set of pages for tables and menu is extracted with tar -xvf.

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
