This assumes that you are building on a Debian 8 system.

## Before Building:
You need:

*  build-essential
*  xorg-dev
*  libmotif-dev
*  freetype6-dev

    apt install build-essential xorg-dev libmotif-dev freetype6-dev

The directories needed are:  (All owned by viewtouch)

/usr/viewtouch

/usr/viewtouch/bin/

/usr/viewtouch/dat/

##Building: Method 1

as user
	cd ~
	git clone https://github.com/ViewTouch/viewtouch.git
	mkdir build && cd build
	cmake ..
	make                    (make = make all)
	ln -s /usr/viewtouch/dat/ dat ..  
	make install

##Building: Method 2

	cd ~
	mkdir viewtouch
	cd ~/viewtouch

Clone ViewTouch from the Github repo:
    git clone <https://github.com/ViewTouch/viewtouch.git>

CD into the directory
    cd ~/viewtouch

Copy build_number.h.in to build_number.h

    cp build_number.h.in build_number.h

    ./configure

    make

This should compile ViewTouch and create Binaries in /usr/viewtouch/bin.
If it fails due to missing ft2build.h, change the following line in Makefile.in

    INCDIRS         = -I/usr/X11R6/include -I/usr/local/include -Imain/ -Izone/ -Iterm/ -I. \
                  -I/usr/include/g++-3/ -Iexternal/ -I/usr/local/mcve/include

to

    INCDIRS         = -I/usr/X11R6/include -I/usr/local/include -Imain/ -Izone/ -Iterm/ -I. \
                  -I/usr/include/g++-3/ -Iexternal/ -I/usr/local/mcve/include -I/usr/include/freetype2

##Preparing to Run ViewTouch:

Before you can run ViewTouch, download the files for populating the dat directory (i.e., ViewTouch Graphics Fileset) from Viewtouch at <http://www.viewtouch.com/download.html>. The contact information is <http://viewtouch.com/contact.html>.

The Graphics Fileset is a tar file which is to be copied to /usr/viewtouch and extracted with tar -xvf.

Start ViewTouch with
    /usr/viewtouch/bin/vtpos
or
    /usr/viewtouch/bin/vtrun

It should start and show you the signin page with the tenkey logon.