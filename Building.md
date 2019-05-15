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
    
It is important for security reasons on a running POS system that 1) a dedicated user (eg. 'viewtouch') is set up for the application who does not have admin privileges, 2) this user is given a secure password and 3) this user is added to the sudoers file. This is helpful when remote access to the POS host occurs as this account can be used for SSH.  From an account with `sudo` privileges, or as root, create an initial directory structure for ViewTouch.  # is the root user prompt.  $ is viewtouch user prompt.

as root (or preface each command with sudo):
    # useradd viewtouch

    # passwd viewtouch

Add user viewtouch to the sudoers file
    # usermod -aG sudo viewtouch

Set up the ViewTouch directories with proper ownership and permissions    
    # mkdir /usr/viewtouch

    # chown -R viewtouch.viewtouch /usr/viewtouch

    # chmod -R o+rw /usr/viewtouch

Switch back to user viewtouch.  Do not preface with sudo.

    $ su viewtouch

    $ mkdir /usr/viewtouch/src

    $ mkdir /usr/viewtouch/bin

    $ mkdir /usr/viewtouch/dat

When ViewTouch runs, additional directories: /usr/viewtouch/css and /usr/viewtouch/graphics are automatically created.

It may seem tempting to set the `/usr/viewtouch` directory as the `viewtouch` user's home directory, but this is inadvisable as it may be necessary to delete and recreate it.
    
Build and install the binaries as user viewtouch:

## The Initial Build:
Cloning the entire source tree to your computer:

    $ cd /usr/viewtouch/src

    $ git clone https://github.com/ViewTouch/viewtouch.git

    $ cd viewtouch

    $ mkdir build

    $ cd build

    $ cmake ..

    $ make

    $  ln -s /usr/viewtouch/dat/ dat

    $ make install

## Subsequent Builds:
Pulling files which have been changed since first cloning:

    $ cd /usr/viewtouch/src

    $ git pull

    $ cd build

    $ cmake ..

    $ make

    $ make install

Download http://www.viewtouch.com/vt_data.html to /usr/viewtouch/bin

### Note:

cmake .., make, and make install commands are entered from the ~/viewtouch/build directory.

Make uses the -j argument to speed its completion by launching jobs in all available processor cores.  Without the -j argument make uses one processor core.  To use all available cores on small project such as ViewTouch, one can use make -j, instructing make to launch an unlimited number of jobs.  To specify (i.e., limit) the number of jobs make can launch, use -j(n) where n is the number of processor cores.  The number of CPU processor cores is displayed with the nproc --all command.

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

## OK, you've downloaded and compiled the code. what next?
When one first runs ViewTouch there are several directories and files which are automatically created, but there are some files one needs which are not automatically created. Here's how to copy them from the ViewTouch web site to the proper directories in one's file system

$ curl -O http://www.viewtouch.com/vt_data /usr/viewtouch/bin
$ curl -O http://www.viewtouch.com/tables.dat /usr/viewtouch/dat
$ curl -O http://www.viewtouch.com/menu.dat /usr/viewtouch/dat
$ curl -O http://www.viewtouch.com/zone_db.dat /usr/viewtouch/dat

Updated as of April 13, 2019, the file sizes for these files should be:

    65170 vt_data
    271 tables.dat
    2266 menu.dat
    1477 zone_db.dat

If one doesn't get these file sizes, try these curl commands

$ curl -O http://www.viewtouch.com/viewtouch.com/vt_data /usr/viewtouch/bin
$ curl -O http://www.viewtouch.com/viewtouch.com/tables.dat /usr/viewtouch/dat
$ curl -O http://www.viewtouch.com/viewtouch.com/menu.dat /usr/viewtouch/dat
$ curl -O http://www.viewtouch.com/viewtouch.com/zone_db.dat /usr/viewtouch/dat

ViewTouch has internal documentation which is accessible from a 'Documentation' button in the upper right corner of Page One. Without vt_data Page One, where everything begins, cannot be reached. Page One is the 'Home Page' for ViewTouch.

The first curl command provides the vt_data file containing the essential non-customizable ViewTouch Graphic Pages.  The other curl commands provide a 'Starter' set of Table Pages and a 'Starter' set of Menu Pages, which are accompanied by the Zone Database file. The Zone Database file defines the graphical appearance of the buttons and the Menu file is the information which populates the buttons.

On Page One is a Copyright button at top center.  Select it to see buttons which will perform the same functions as the 2nd, 3rd and 4th curl commands above.

I have seen a lot of graphical toolkits over the years but I do think that ViewTouch outstrips them all because it has the advantage of being created for a specific target, a real purpose in the real world - Point of Sale, which is an advantage over challenge one faces when developing a new desktop or window manager. I identified and met the unique requirements of Point of Sale Software in 1986 when I created the first graphical touchscreen point of sale software. These requirements are:

    the user interface is never complete until the end user, the customer, completes it
    the interface which remains to be created will be unique in every case.
    the point of sale software must include all of the tools and instructions which enable users to complete the interface.

The software must, therefore, of course, be intuitive and simple, for each end user, customer, to learn and to use to complete the interface. The 'Starter' Pages mentioned above are the beginning of the journey to do this.

One is in pretty good shape with these files - the application will run - but it will be incomplete until the all of the Table and Menu Pages have been created, and when these Pages are populated with Table Buttons and Menu Item Buttons.  The function and usefulness of Menu Item Buttons is enhanced by Modifier (Descriptor) buttons and Qualifier Buttons. The analogy of nouns, adjectives and adverbs applies to these Button types. As nouns are enhanced by adjectives and verbs are enhanced by adverbs, so too are menu items enhanced by modifiers and modifiers are enhanced by qualifiers.

The process of traversing ViewTouch Pages and selecting Buttons on Pages is a serial process which is quite similar to moving within a hierarchy of higher and lower levels. It is largely automatic but it is also somewhat, and crucially, dependent upon how the Menu Pages and Buttons are built. This is covered in the program's internal documentation.

My phone number is available, as is my email and the tools here at github for everyone who has questions. Thank You for your interest in ViewTouch and for your appreciation for software and user interface ideas which will soon be in its Sixth Decade!

## Contact Me For Answers and Help
Contact information for ViewTouch is at <http://viewtouch.com/contact.html>.  Anyone may call me, Gene Mosher, with comments, suggestions, questions or help at 541-515-5913.

## Start ViewTouch with this command
or with a desktop (or panel) icon containing this command:

`/usr/viewtouch/bin/runonce` (checks whether viewtouch is already running, then runs the vtpos loader if not yet running)

The vtpos loader allows arguments and provides terminal feedback when running ViewTouch.  The argument -p allows a choice from multiple data sets in other directories than the default /usr/viewtouch/dat.  Available arguments are shown when the -h argument is passed: 

    ` /usr/viewtouch/bin/vtpos -h`

## Other notes
The /usr/viewtouch directory can hold other viewtouch data directories other than the default /usr/viewtouch/dat directory.  To run ViewTouch with different menus than the menu in /dat use this format to launch them:
`/usr/viewtouch/bin/vtpos path /usr/viewtouch/your.directory`.  You may also set up a desktop icon to launch /usr/viewtouch/runonce, which launches the vtpos loader and prevents more than one copy of ViewTouch from running at one time.

All loadable .css files reside in /usr/viewtouch/css.

Desktop and/or Panel Launchers make running ViewTouch simple when using touchscreens. As noted, `vtpos -p /usr/viewtouch/dirname` allows any number of alternative directories (i.e., Point of Sale menu filesets) to the default fileset in /usr/viewtouch/dat.

ViewTouch automatically finds the core fonts it requires.  These are shown (and are downloadable) at http://viewtouch.com/vt_fonts/

A ViewTouch pdf user manual by Alex Underwood can be found at http://www.viewtouch.com/ViewTouchManual.pdf.  This file is also found on the ViewTouch Raspberry Pi image.