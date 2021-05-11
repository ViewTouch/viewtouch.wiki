# Update: May, 2021
There are restaurants as far away from the USA as Australia which are using ViewTouch and there are restaurants which have been using ViewTouch for twenty years !!  Restaurants which are enrolled in ViewTouch support at $49/month typically receive a new Raspberry Pi computer from ViewTouch at no cost every few years.  These restaurants also get help perfecting their menu interface and tweaking their point of sale settings as well as wholesale prices on point of sale peripherals: touchscreens, printers, tablets and cash drawers.  There is nothing more important about a point of sale solution than reliability, low cost, versatility and a menu interface which is intuitive and as close to perfect as possible.  There is no point of sale solution which can match ViewTouch on these terms.

# ViewTouch builds with Clang C++17!
Clang is a C++ compiler which compares very favorably with the GNU C++ compiler.  Each has its strengths and advantages over the other.  [Here's the output from this first successful build using Clang](https://travis-ci.org/NeroBurner/viewtouch/jobs/493450874).  

# January, 2021: New ViewTouch Point of Sale image for the Raspberry Pi  !
![The latest image](http://www.viewtouch.com/nc.html) features all of the refactored code which NeoBurner has contributed since June, 2018.  The details of his vast contributions are too comprehensive to even begin to mention here. Select 'Insights' > 'Network' to see them!

# Best tablet recommendation for February, 2021 [Samsung Tab tablets](https://www.amazon.com/Samsung-Galaxy-Android-Tablet-Black/dp/B07VDB92RK/ref=psdc_1232597011_t3_B07BBCMNMT)  !

Android Tablets make great ViewTouch terminals.  The ViewTouch POS image for the Raspberry Pi includes an enhanced ViewTouch desktop with a QR code which tablets can read to automatically install the ViewTouch X Server software on the tablet.  

# NeroBurner's Great Refactoring !
99% of the refactoring has been accomplished through the efforts of NeroBurner.  I traveled to Vienna to meet and work with him.  There are not enough talented, hard working free software developers like NeroBurner in this world.  His contribution to free software is unique because he understands the need for comprehensive solutions in specific use cases for vertical markets such as Hospitality Point of Sale, the world's largest such market.  NeroBurner's approach to the ViewTouch code base shows the way forward.  It is characterized by a mastery of modern day development tools: C++, Qt Creator, SourceTrail, and Git debugging itself.

# A reworking of time & date code has been merged into ViewTouch's GitHub Master branch.
My gratitude to NeroBurner on behalf of the ViewTouch community, resulting in the integration of [Howard Hinnant's tz.h library](https://github.com/HowardHinnant/date) as a replacement for the custom time/date handling code which ViewTouch relied upon until now.  This is a major step forward. The tz.h library is a date and time library based on the C++11/14/17 [<chrono>](http://www.cplusplus.com/reference/chrono/) header.  This enhancement heralds the arrival of a very much modernized and standardized version of a key foundational component of the ViewTouch source code.  The tz.h library is a complete parser of the IANA (Internet Assigned Numbers Authority) Time Zone Database.  

# ViewTouch development has been made easier across different platforms and compilers
August 1, 2018: This refinement is the result of recent contributions of the CMake based configuring system by NeroBurner.  CMake provides and manages the ViewTouch software compilation process using simple platform and compiler independent configuration files.  It generates native makefiles and workspaces that can be used in the development environment of one's choice.

# The Text Strings in ViewTouch have been enhanced
September 4, 2017: The 1080p resolution of the ViewTouch graphical interface have made it possible to enhance the source code based explanatory text in several pages of ViewTouch which will help new users with the initial configuration and setup which customizes it for their specific needs.  The [vt_data file](http://www.viewtouch.com/vt_data) found in /usr/viewtouch/bin complements the source code and routinely is refined with new enhancements in the user interface.

# Menu Pages with Tabs
There is a method of building hospitality menus which makes it easy to establish uniform '_Tabs_' on _Index_ and _Item_ pages. Tabs are essential in a hospitality interface because they make it possible to navigate to any Menu Item page with one touch. Tabs **must be positioned consistently** across all Index and Item pages.  This method automatically builds all the Tabs for these pages and positions them consistently across all Index and Item pages, significantly reducing the time it takes to build an interface while substantially improving it! Send me an email and I'll explain how to do activate this feature in your menu.

The TOP utility reports that ViewTouch uses one percent of the RAM on a Raspberry Pi Model 4B ! ViewTouch has no difficulty running on the Model 3 A+'s 512 Mb RAM.  A reminder that the default resolution for ViewTouch is 1920 x 1080, also known as 1080p.  The recommended 22" touchscreen is the Acer UT241Y.