The Network graph is at https://github.com/ViewTouch/viewtouch/network
***
Building has been tested on Debian 12 (Bookworm) AMD64, Ubuntu, AMD64 and Raspian OS (May 2025).  ViewTouch binary files are designed for 64 bit systems.  The build maintains the additions of [libcurl4-gnutls-dev and libcurlpp-dev](https://www.curlpp.org/) in May, 2021.

## Building:
Note: Adding the packages to your Debian or Raspberry Pi OS required for installing ViewTouch is most easily done by opening a terminal such as XFCE4-term and using the apt package maintenance program; apt is the high level command line interface for Debian package management.  Apt is designed to handle package relationships and dependency subsets.  _**Apt is run by user root**_; root user commands can be entered by by prefixing commands with `sudo`.  Commonly, users switch to root user with the command `sudo su`and using the exit command when a user no longer wants to be 'root'.

# is the root prompt.  $ is the user prompt; the user is viewtouch.

Required Packages. Install as root.

*  `G++` or Clang
*  `xorg-dev`
*  `xfonts-base`
*  `libmotif-dev`
*  `libfreetype6-dev`
*  `libcurlpp-dev`
*  `libcurl4-gnutls-dev` 
*  `make`
*  `cmake`
*  `git`
*  `xwit`
*  `tzdata` ([date.h](https://github.com/HowardHinnant/date) is Howard Hinnant's highly optimized date library.)

The following development libraries are required; apt automatically installs them with the above packages.

*	libX11-dev
*	libfontconfig1-dev
*	libxrender-dev
*	libxt-dev
*	libxft-dev
*	libxmu-dev
*	libxpm-dev
*	zlib1g-dev
    
A dedicated user, viewtouch is added and given a password.  User viewtouch is necessary for remote access; SSH protocol (aka, the Secure Shell) is how remote ViewTouch display sessions are attached to the ViewTouch Client Application on the host CPU.

#`useradd viewtouch`

#`passwd viewtouch`

_**add user viewtouch to the sudoers file.**_

#`usermod -aG sudo viewtouch`

As root, initialize the directory structure for ViewTouch binary and data files then assign ownership of the directory structure to user viewtouch and set permissions.

#`mkdir /usr/viewtouch`

#`chown -R viewtouch:viewtouch /usr/viewtouch`

#`chmod -R o+rw /usr/viewtouch`

When ViewTouch runs, directories: `/usr/viewtouch/css` and `/usr/viewtouch/graphics` are automatically created.  It may seem tempting to set the `/usr/viewtouch` directory as the viewtouch user's home directory but is inadvisable as it may be necessary to delete and recreate it.

##Prepare for the Initial Build

#`cd /usr/viewtouch && mkdir src bin dat`

#`cd src`

## The Initial Build and Installation of binaries

Cloning the entire source tree

#`git clone https://github.com/ViewTouch/viewtouch.git`

#`cd viewtouch`

#`mkdir build`

#`cd build`

#`cmake ..`

#`make`

#`ln -s /usr/viewtouch/dat/ dat`

#`make install`

#`wget -P /usr/viewtouch/bin https://www.viewtouch.com/vt_data`

(up arrow for the previous wget command, and change the filename)

#`wget -P /usr/viewtouch/dat https://www.viewtouch.com/tables.dat`

#`wget -P /usr/viewtouch/dat https://www.viewtouch.com/menu.dat`

#`wget -P /usr/viewtouch/dat https://www.viewtouch.com/zone_db.dat`

#`wget -P /usr/viewtouch/dat https://www.viewtouch.com/vt_data`

#`/usr/viewtouch/bin/runonce`  Run ViewTouch Point of Sale

## Subsequent Builds:
Pulling files which have been changed since first cloning:

#`cd /usr/viewtouch/src`

#`git pull`

#`cd build`

#`cmake ..`

#`make`

#`make install`

Run ViewTouch

$/usr/viewtouch/bin/runonce

the default logon for user Editor is 123456789, or 42.  You can change the Editor logon by selecting > Hello Editor (Manager's Gateway) > Configuration, Editor's Password.

ViewTouch Point of Sale has extensive documentation and 'how-to' tips inside of the program.  

### Note:

Make uses the -j argument to speed its completion by launching jobs in all available processor cores.  Without the -j argument make uses one processor core.  To use all available cores on small project such as ViewTouch, one can use make -j, instructing make to launch an unlimited number of jobs.  To specify (i.e., limit) the number of jobs make can launch, use -j(n) where n is the number of processor cores.  The number of CPU processor cores is displayed with the nproc --all command.

If necessary to do a make clean in cmake, remove viewtouch/build/CMakeCache.txt 

#'cmake ..' regenerates the cmake files. Regeneration is necessary if a new file is added to source folder that is selected by *.cc, for example.  While not a "clean" per se, the cmake files are 'cleaned' by regenerating the caches.

## ViewTouch user interface files

There are two types of user interface (Ux) data files in ViewTouch.  The first type is `/usr/viewtouch/bin/vt_data`
vt_data. It contains all of the graphical interface 'pages' needed by and common to all users.  The second type of user interface data files reside in `/usr/viewtouch/dat`.  Minimally populated 'seed' versions of these files are created automatically on startup if they don't exist.

*  menu.dat
*  zone_db.dat
*  tables.dat
*  settings.dat
*  employee.dat
*  exception.dat
*  inventory.dat
*  locale.dat
*  media.dat

## OK, you've downloaded and compiled the code. The program is running. What next?

ViewTouch has internal documentation accessible from a 'Edit Mode Documents' button in the upper left corner of Page One.

On Page One is a selectable Copyright button at top center.

From its outset in 1986, ViewTouch point of sale was a unique type of computer software.

*  In point of sale software, the user interface is never complete until the end user, the customer, completes it
*  the user interface which must be created by end users will be unique in every case.
*  point of sale software must include tools and instructions which enable users to complete the interface.

The software tools must be intuitive and simple to allow each customer to learn, to use, and to complete the interface.

The function and usefulness of Menu Item Buttons is enhanced by assigning them a sub-category as Modifier (Descriptor) buttons and Qualifier Buttons. The analogy of nouns, adjectives and adverbs is analogous to the various Button types available to you. As nouns are enhanced by adjectives and verbs are enhanced by adverbs, so too are menu items enhanced by modifiers and, in turn, modifiers are enhanced by qualifiers.  The ViewTouch interface is designed to allow ViewTouch Pages and Buttons to mirror the structure of human language.  This design makes it possible for the ViewTouch interface to be intuitive to the point where it can be used with little or no training.

The process of traversing ViewTouch Pages and selecting Buttons on Pages is a serial process which is quite similar to moving within a hierarchy of higher and lower levels. It is largely automatic but it is also dependent upon how the Menu Pages and Buttons are built. This is covered in the program's internal documentation.

My phone number is 541-515-5913, my email is gene@viewtouch.com.  The ViewTouch github web site answers many questions. Thank You for your interest in ViewTouch ! Anyone may call me, Gene Mosher, with comments, suggestions, questions or help.

## Start ViewTouch with this command or with a desktop (or panel) launcher containing this command `/usr/viewtouch/bin/runonce`. 

The program vtpos is invoked when runonce is executed. vtpos can be run standalone to run ViewTouch with some special options.

`/usr/viewtouch/bin/vtpos -h`

`/usr/viewtouch/bin/vtpos path /usr/viewtouch/your.directory`

All loadable .css files reside in /usr/viewtouch/css.

Desktop Launchers make running ViewTouch simple when using touchscreens.

A ViewTouch pdf user manual by Alex Underwood can be found at http://www.viewtouch.com/ViewTouchManual.pdf.  This file is also found on the ViewTouch Raspberry Pi image.