This assumes that one is building on a Debian 9 (Stretch) or Ubuntu system based on Debian 9.  ViewTouch binary files are designed for both 32 bit and 64 bit systems. X86 & ARM are the most common targets. On Debian the name for X86_64 is AMD64 and refers to both Intel and AMD.

On the Raspberry Pi and Linaro Rock Pi a user becomes root user without a password by using this command:
    sudo su

## Before Building:
The following must be installed:

*  `G++`
*  `G++-5` or `G++-6` or `G++-7` or `G++-8`
*  `xorg-dev`
*  `xfonts-base`
*  `libmotif-dev`
*  `libfreetype6-dev`
*  `libgtk-3-dev` (and all of the libgtk-3 files)
*  `make`
*  `cmake`
*  `git`
*  `xwit`
*  `tzdata` (Timezone information used by [date.h](https://github.com/HowardHinnant/date))
*  (see expanded list at bottom)

This command installs all of the above components:
as root (or prefaced with sudo):
      apt install g++ xorg-dev libmotif-dev libfreetype6-dev libgtk-3-dev make cmake git xwit xfonts-base xfonts-75dpi xfonts-100dpi tzdata
    
It is important for security reasons on a running POS system that a dedicated user (eg. 'viewtouch') is set up for the application who does not have admin privileges, and that this user is given a secure password. This is helpful when remote access to the POS host occurs as this account can be used for SSH.  From an account with `sudo` privileges, or as root, create an initial directory structure for ViewTouch.  If using sudo privileges, each following command is prepended with sudo, (ex. sudo useradd viewtouch).
as root (or prefaced with sudo):
    useradd viewtouch

    passwd viewtouch

Add user viewtouch to the sudoers file
    adduser <username> sudo

Set up the ViewTouch directories with proper ownership and permissions    
    mkdir /usr/viewtouch

    chown -R viewtouch.viewtouch /usr/viewtouch

    chmod -R o+rw /usr/viewtouch

    su viewtouch

    mkdir /usr/viewtouch/src

    mkdir /usr/viewtouch/bin

When ViewTouch runs, additional directories: /usr/viewtouch/dat, /usr/viewtouch/css and /usr/viewtouch/graphics are automatically created.

It may seem tempting to set the `/usr/viewtouch` directory as the `viewtouch` user's home directory, but this is inadvisable as it may be necessary to delete and recreate it.

Add user viewtouch to the sudoers file
    
Build and install the binaries as the new user by switching to user viewtouch:
    su viewtouch

## The Initial Build:
Cloning the entire source tree to your computer:
as user viewtouch
    cd /usr/viewtouch/src

    sudo git clone https://github.com/ViewTouch/viewtouch.git

    cd viewtouch

    mkdir build

    cd build

    cmake ..

    make

    make install

## Subsequent Builds:
Pulling files which have been changed since first cloning:

    cd /usr/viewtouch/src

    git pull

    cd build

    cmake ..

    make

    make install

Download http://www.viewtouch.com/vt_data.html to /usr/viewtouch/bin

### Note:

cmake .., make, and make install commands are entered from the ~/viewtouch/build directory.

Make uses the -j argument to speed its completion by launching jobs in all available processor cores.  Without the -j argument make uses one processor core.  To use all available cores on small project such as ViewTouch, one can use make -j, instructing make to launch an unlimited number of jobs.  To specifiy (i.e., limit) the number of jobs make can launch, use -j(n) where n is the number of processor cores.  The number of CPU processor cores is displayed with the nproc --all command.

If it is necessary to do a make clean in cmake, remove viewtouch/build/CMakeCache.txt 

cmake .. will regenerate the cmake files. This is necessary if you add a new file to source folder that is selected by *.cc, for example.  While this isn't a "clean" per se, it does "clean" up the cmake files by regenerating the caches.

## ViewTouch user interface files

There are two types of user interface (UI) data files in ViewTouch.  The first type is /usr/viewtouch/bin/vt_data.  It cannot be customized because it provides system graphical 'pages' needed by and common to all users.

The second type is a large number of files in the default directory for restaurant filesets (i.e., all of the user interface pages unique to any restaurant), /usr/viewtouch/dat. The specific data files in /usr/viewtouch/dat unique to a hospitality menu (Graphical User Interface) are:
*  menu.dat
*  zone_db.dat
*  tables.dat
*  settings.dat
*  employee.dat
*  exception.dat
*  inventory.dat
*  locale.dat
*  media.dat

At http://www.viewtouch.com/vt_updates one can get the latest version of vt_graphics_fileset.tar.  This creates a sample data directory in /usr/viewtouch/dat and will overwrite any existing data directory in /usr/viewtouch.  This ViewTouch Graphics fileset is tar file which holds a starting set of pages for tables and menu is extracted with tar -xvf.  If one has a fileset which needs to be retained, rename /usr/viewtouch/dat to /usr/viewtouch/your.directory.

The /usr/viewtouch directory can hold other viewtouch data directories other than the default /usr/viewtouch/dat directory.  To run ViewTouch with different menus than the menu in /dat use this format to launch them:
`/usr/viewtouch/bin/vtpos path /usr/viewtouch/your.directory`.  You may also set up a desktop icon to launch /usr/viewtouch/runonce, which launches the vtpos loader and prevents more than one copy of ViewTouch from running at one time.

All loadable .css files reside in /usr/viewtouch/css.

Contact information for ViewTouch is at <http://viewtouch.com/contact.html>.  Anyone may also call me, Gene Mosher, with comments or questions at 541-515-5913.

Start ViewTouch with this command or with a desktop (or panel) icon containing it:

`/usr/viewtouch/bin/runonce` (checks whether viewtouch is already running, then runs the vtpos loader if not yet running)

The vtpos loader allows arguments and provides terminal feedback when running ViewTouch.  The argument -p allows a choice from multiple data sets in other directories than the default /usr/viewtouch/dat.  Available arguments are shown when the -h argument is passed: 

    ` /usr/viewtouch/bin/vtpos -h`

Desktop and/or Panel Launchers make running ViewTouch simple when using touchscreens. As noted, `vtpos -p /usr/viewtouch/dirname` allows any number of alternative directories (i.e., Point of Sale menu filesets) to the default fileset in /usr/viewtouch/dat.

ViewTouch Point of Sale should start and you should find yourself at ViewTouch Page One with Gene Mosher's ViewTouch Logo and a tenkey logon.

On Debian ViewTouch automatically finds the core fonts it requires.  These are shown (and are downloadable) at http://viewtouch.com/vt_fonts/

A ViewTouch pdf user manual by Alex Underwood can be found at http://www.viewtouch.com/vt_manuals.  This file is also found on the ViewTouch Raspberry Pi image.

The following development libraries will be installed with the above development packages.
	libX11-dev
	libfontconfig1-dev
	libxrender-dev
	libxt-dev
	libxft-dev
	libxmu-dev
	libxpm-dev
	libzlib1g-dev

For debugging the following development library may be required
	libcurl4-gnutls-dev

Other important or useful files or packages, but not required:
*  fonts-liberation
*  fonts-liberation2