This assumes that you are building on a Debian 9 (Stretch) or Ubuntu system based on Debian 9.  ViewTouch binary files are designed for both 32 bit and 64 bit systems. X86 & ARM are the most common targets. On Debian the name for X86_64 is AMD64 and refers to both Intel and AMD.

## Before Building:
The following must be installed and working on your system before proceeding:

*  `G++`
*  `G++-5` or `G++-6` or `G++-7`
*  `xorg-dev`
*  `xfonts-base`
*  `libmotif-dev`
*  `libfreetype6-dev`
*  `libgtk-3-dev` (and all of the libgtk-3 files)
*  `cmake`
*  `git`
*  `xwit`
*  (see expanded list at bottom)

    apt install xorg-dev libmotif-dev libfreetype6-dev libgtk-3-dev cmake git xwit xfonts-base xfonts-75dpi xfonts-100dpi
    
If you are building Debian packages for distribution, you will also need

    apt install build-essential

It is important for security reasons on a running POS system that a dedicated user (eg. 'viewtouch') is set up for the application who does not have admin privileges, and that this user is given a secure password. This is helpful when remote access to the POS terminal occurs as this account can be used for SSH. From an account with `sudo` privileges, or as root, create an initial directory structure for ViewTouch:

    useradd viewtouch
    passwd viewtouch
    mkdir /usr/viewtouch
    chown -R viewtouch.viewtouch /usr/viewtouch
    they don't exist.
    chmod -R o+rw /usr/viewtouch
    su viewtouch
    mkdir /usr/viewtouch/src
    mkdir /usr/viewtouch/bin

When ViewTouch runs, additional directories: /usr/viewtouch/dat, /usr/viewtouch/css and /usr/viewtouch/graphics are automatically created
.
It may seem tempting to set the `/usr/viewtouch` directory as the `viewtouch` user's home directory, but this is inadvisable as it may be necessary to delete and recreate it.

Build and install the binaries as the new user by switching to it as user viewtouch:
    sudo su viewtouch

##The Initial Build: Cloning the entire source tree to your computer.
    cd /usr/viewtouch/src

    git clone https://github.com/ViewTouch/viewtouch.git

    cd viewtouch

    mkdir build

    cd build

    cmake ..

    make

    ln -s /usr/viewtouch/dat/ dat ..

    make install

##Subsequent Builds: Pulling files which have been changed since first cloning:

    cd /usr/viewtouch/src

    git pull

    cd build

    cmake ..

    make

    make install

Download http://www.viewtouch.com/vt_data.html to /usr/viewtouch/bin

###Note:

cmake .., make, and make install commands are entered from the viewtouch/build directory.

If it is necessary to do a make clean in cmake, remove viewtouch/build/CMakeCache.txt 

cmake .. will regenerate the cmake files. This is necessary if you add a new file to source folder that is selected by *.cc, for example.  While this isn't a "clean" per se, it does "clean" up the cmake files by regenerating the caches.

##ViewTouch user interface files

There are two types of user interface (UI) data files in ViewTouch.  The first type is a single file, vt_data.  It resides in /usr/viewtouch/bin and provides system 'pages' which are needed by and common to all users, but which are not normally intended to be editable by users.  An exception to this is when other languages than English come into play and translations are needed. Normally, however, vt_data is not modified when customising the application.

The following files reside in /usr/viewtouch/dat and provide the ability to customize ViewTouch for your specific hospitality site, the user interface pages which are unique for a restaurant's menu pages.

The key customizable data files in /usr/viewtouch/dat are unique to each user's hospitality menu:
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

(settings.dat holds custom user editable settings which populate the vt_data interface. employee.dat holds the list of employees which also populates vt_data.)

Go to http://www.viewtouch.com/vt_updates and download vt_graphics_fileset.tar to /usr/viewtouch.  The ViewTouch Graphics Fileset tar file which holds a starting set of pages for tables and menu is extracted with tar -xvf.

The /usr/viewtouch directory can hold other viewtouch data directories other than the default /usr/viewtouch/dat directory.  To run ViewTouch with different menus than the menu in /dat use this format to launch them:
`/usr/viewtouch/bin/vtpos path /usr/viewtouch/your.directory`.  You may also set up a desktop icon to launch /usr/viewtouch/runonce, which launches the vtpos loader and prevents more than one copy of ViewTouch from running at one time.

In the future all of the loadable .css files will reside in /usr/viewtouch/css.

Contact information for ViewTouch is at <http://viewtouch.com/contact.html>.  Anyone may also call me, Gene Mosher, with comments or questions. Send me an email and I'll give you my phone number.

Start ViewTouch with this command or with a desktop (or panel) icon which contains the command.

    /usr/viewtouch/bin/runonce (prevents users from running more than one copy of viewtouch)

This advanced command allows your choice of multiple data sets from other directories than the default /usr/dat directory

    /usr/viewtouch/bin/vtpos

If you want terminal feedback when launching ViewTouch then use this command.

    /usr/viewtouch/bin/vtrun

Desktop Launchers and/or Panel Launchers for these commands make running ViewTouch simple when using touchscreens.  A launcher with runonce prevents multiple copies of ViewTouch from running simultaneously in a production setting.  As noted above, multiple launchers with vtpos -p /usr/viewtouch/dirname allows any number of alternative directories (i.e., Point of Sale menu filesets) to the default fileset in /usr/viewtouch/dat.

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

Other important or useful files or packages, but not required:
*  fonts-liberation
*  fonts-liberation2