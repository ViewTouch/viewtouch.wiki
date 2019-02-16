# ViewTouch now builds with Clang C++17!

Clang, of course, is a C++ compiler which compares very favorably with the only compiler we have been using until now, GNU C++.  Each of these compilers has its strengths and advantages over the other.  For this reason it is very good news and a noteworthy achievement that ViewTouch will now compile under Clang.  [Here's the output from this first successful build using Clang](https://travis-ci.org/NeroBurner/viewtouch/jobs/493450874).  

# New versions of the ViewTouch image for the Raspberry Pi will soon be available  !

The new images will feature a binary all of the refactored code which NeoBurner has contributed since June, 2018.  The details of his vast contributions are too comprehensive to even begin to mention here. Select 'Insights' > 'Network' to see them!

# Best tablet recommendation for February, 2019 is the [Huawei M5 10.8" tablet](https://mynexttablet.com/huawei-mediapad-m5-10-review/)  !

Android Tablets make great ViewTouch terminals.  The soon-to-be-available new images include an enhanced ViewTouch desktop with a QR code tablets can read to automatically install the ViewTouch X Server software on the tablet.

# The Rock Pi 4B might be the Raspberry Pi you have been waiting for !

[Rock Pi 4 web site](http://rockpi.org/)  The Rock Pi 4B can offers certain advantages: HDMI 2.0 up to 4k@60, 64bit dual channel LPDDR4@3200Mb/s, 1GB/2GB/4GB optional, Mali T860MP4 gpu, supports OpenGL ES 1.1 /2.0 /3.0 /3.1 /3.2, Vulkan 1.0, Open CL 1.1 1.2, DX11, Bluetooth 5.0, USB 3.0 otg host, Gigabit Ethernet, USB Type C PD 2.0, 9V/2A, 12V/2A, 15V/2A, 20V/2A.

# 2018-19 will be remembered as the time of NeroBurner's Great Refactoring !

99% of the refactoring has been accomplished through the efforts of NeroBurner.  I traveled to Vienna in October to meet and work with him for a day.  There are not enough talented, hard working free software developers like him in this world.  His contribution to free software is unique because he understands the need for comprehensive solutions in specific use cases such as Point of Sale.  The vertical market ViewTouch plays in is, of course, the world's largest vertical market - Point of Sale.  What I also regard to be especially fortunate is that his contributions are of specific value to all who would contribute to the ViewTouch code base.  His approach to the ViewTouch code base shows the way forward is characterized by a mastery of modern day development tools: C++, Qt Creator, SourceTrail, and Git debugging itself.

# A New, smaller, lower cost Raspberry Pi !

The Newest Raspberry Pi, Model 3 A+, is smaller and costs a mere $25.  It differs from the Model 3 B+ in three ways: it has 512Mb Ram instead of 1 Gb, it has one USB 2.0 port instead of four and it has no wired Ethernet interface.  It has the same WiFi as the Model 3 B+, however.  Note that when ViewTouch is running on the Model 3 B+ the TOP utility reports that ViewTouch is using 1.6% of RAM and 570 Mb is available so ViewTouch has no difficulty running on the Model 3 A+'s 512 Mb RAM.  By buying touchscreens which have integrated USB hubs the single USB port on the Model 3 A+ is fully adequate.

_Edit: January 10: I am working with Mark Chin on an addon to the A+ and the Zero W - a USB Type-C port which will allow these Raspberry Pi computers to be integrated, CABLE FREE, into the back side of touchscreen monitors which have Type-C interfaces, such as the Acer UT 1.  The aesthetic improvement and the cost reduction from this improvement will be undeniable. _

# A reworking of time & date code has been merged into ViewTouch's GitHub Master branch.

August 27, 2018: Once again, I want to express my gratitude to NeroBurner on behalf of the ViewTouch community, resulting in the integration of [Howard Hinnant's tz.h library](https://github.com/HowardHinnant/date) as a replacement for the custom time/date handling code which ViewTouch relied upon until now.  This is a major step forward in many ways I don't have time at the moment to even mention. The tz.h library is a date and time library based on the C++11/14/17 [<chrono>](http://www.cplusplus.com/reference/chrono/) header.  This enhancement heralds the arrival of a very much modernized and standardized version of a key foundational component of the ViewTouch source code.  The tz.h library is a complete parser of the IANA (Internet Assigned Numbers Authority) Time Zone Database.  

# ViewTouch development has been made easier across different platforms and compilers
August 1, 2018: This refinement is the result of recent contributions of the CMake based configuring system by NeroBurner.  CMake provides and manages the ViewTouch software compilation process using simple platform and compiler independent configuration files.  It generates native makefiles and workspaces that can be used in the development environment of one's choice.

# The Text Strings in ViewTouch have been enhanced
September 4, 2017: The 1080p resolution of the ViewTouch graphical interface have made it possible to enhance the source code based explanatory text in several pages of ViewTouch which will help new users with the initial configuration and setup which customizes it for their specific needs.  The vt_data file which complements the source code also has enhancements in the user interface to make the process much easier to work through.  Anyone who wants the new vt_data file need only send me an email and I'll send the new vt_data file right away.# The Text Strings in ViewTouch have been enhanced

# The ViewTouch Raspberry Pi Image has been updated
August 25, 2017: Visitors to the [ViewTouch web site](http://www.viewtouch.com) will notice that the new Raspberry Pi image which can be downloaded there is now based on Raspbian 'Stretch'. This image works well on both the Raspberry Pi 3 Model B and the Raspberry Pi Zero W.

# Win a ViewTouch Bounty!
August 9, 2017: I will pay $1,000 to anyone who designs a new ViewTouch touch screen 'button' based on GTK+ 3 with the following features: button has a shadow, button can display a shaded surface, button can simultaneously display an image & text in freetype, and button can toggle to indicate selection.  Button must be displayed within the ViewTouch application. I will pay an additional $500 for the gel button effect and an additional $300 for the implementation of a color selector feature.  email me, gene@viewtouch.com if you're interested.

# The Latest News
July 10, 2017: I have devised a new method of building hospitality menus which makes it much easier to establish uniform '_Tabs_' on _Index_ and _Item_ pages. Tabs are essential in a hospitality interface because they make it possible to reach any Item page with a single touch. Tabs **must, however, be positioned consistently** across all Index and Item pages.  This new method automatically builds all the Tabs for these pages and positions them consistently across all Index and Item pages, significantly reducing the time it takes to build an interface while substantially improving it! Send me an email and I'll explain how to do activate this feature in your menu.

March 1, 2017: I have finished working on the new pages in the vt_data file to make things more intuitive for end users. I'd like to welcome anyone who wants to make advancements in the code to get in touch with me so I can coordinate my efforts with your own. In the Summer of this year I am planning to offer some bounties for specific advancements which I feel are needed.

The big news right now, though, (it's March 10, 2017) is that I have made the ViewTouch production image for the Raspberry Pi available on the [ViewTouch web site download page](http://www.viewtouch.com/download.html). This image fits on an 8 Gb microSD and works best on the RPi Model 3 and pretty good on the RPi Zero W (wireless). By production image I mean [the desktop](http://www.viewtouch.com/desktop.html) which expands on the functionality of the ViewTouch point of sale program itself, adding things like documentation, the Firefox browser (setting the url to localhost:631 allows CUPS management of the printers) and a conky script which provides lots of information about the software and hardware.  The production image also contains all of the software necessary to compile, link, make and install the latest version of the ViewTouch source code at github.  I think everyone will be amazed that ViewTouch runs perfectly well on the Raspberry Pi.

A reminder that the default resolution for ViewTouch is 1920 x 1080, also known as 1080p.  There are some very nice new 1080p touchscreens for Point of Sale available from [Liliput](http://www.lilliputweb.com/index.php/products/hdmi-capacitive-touch-monitor.html).

The best way to get the vt_data file that everyone needs, as well as pre-built restaurant and bar menus, is to simply contact me, [Gene](mailto:gene@viewtouch.com).