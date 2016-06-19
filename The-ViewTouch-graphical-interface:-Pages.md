Each 'page' in the ViewTouch graphical user interface (GUI) is an X Window with 'buttons' which are built from Xlib primitives. There are background and surface textures built right into the code itself, which helps to make the software very fast. In ViewTouch there are hundreds of pages and they are, naturally, network transparent.  

The successful completion of the ViewTouch point of sale GUI in a particular hospitality setting requires that users use the integral editing tools to create pages and buttons which reflect both the table layout and the food and beverage menu of a given hospitality setting.

The foundation of the ViewTouch GUI is an expansive collection of 'System' pages which users are not allowed to alter. System pages are contained in a single file, vt_data, located in /usr/viewtouch/bin, where all the binary files are located. Each System page has an ID with a number less than zero.  There are no pages with ID zero.

The ViewTouch GUI is completed when users create a collection of 'Table', 'Index' and 'Menu' pages. These are the pages which are unique for each user; they contain representation(s) of a restaurant's tables and its food & beverage menu. The tools which enable users to create these pages are quite intuitive, versatile and easy to learn to use. Accessing these integral tools requires a logon using the default 'Developer' ID, 42, and use of the F1 key to both enter and leave (i.e., turn on and off) 'Edit' mode. Leaving Edit Mode automatically saves the pages and buttons one has created. Leaving Edit Mode with the F11 key will discard one's work since last entering Edit Mode in those cases where mistakes have been made and the Developer wishes to revert to a previous saved state.  It's wise to save one's work frequently and this is done by simply pressing F1 twice, to save the work, then immediately again enter Edit Mode. All of the table, Index, and Menu pages require an ID which is a number greater than zero.

### ViewTouch Editing Documentation
ViewTouch documentation is largely internal. A System page is provided which explains [the integral editing tools](http://www.viewtouch.com/editing.html) ViewTouch offers. I typically provide the first iteration of a restaurant's table layout and menu, then provide an hour or so of personal tutoring on the use of these tools and upon completion of such a session or two a user has learned how to build and refine further pages and buttons for their own needs.

### Remote Viewing of ViewTouch Pages
ViewTouch pages can be 'pulled' and viewed across any local network or wide area (i.e., Intertet) connection with the ssh command and the X forwarding argument: 
`ssh -X ipaddress /usr/viewtouch/openterm`  
I myself use this command to bring displays from all of the ViewTouch users whom I support right to my own desktop.  I also use the ssh command to redirect the output to the official Internet Printing Protocol port 631 to my browser to monitor and administer the Point of Sale printers which are handled by the CUPS printer management software.  The command for this is
`ssh -L 6310:localhost:631 ipaddress`
The browser URL must be then set to localhost:6310