The interface for the CUPS printer management software is a web browser with the URL set to localhost:631  
This is the designated port for the Internet Printing Protocol.

The first step in getting your Point of Sale (PoS) printers working in ViewTouch is to ensure that your computer has the PPD files which your PoS printer needs. In the case of Bixolon, my preferred PoS printer manufacturer, these can be located at [Bixolon's web site](http://www.bixolon.com/html/en/download/download_list.xhtml?all_yn=Y;).

Once you have the latest PPD files to support your printer, use the CUPS browser interface to add and define your printers. Set your browser's URL to localhost:631 and familiarize yourself with the tabs at the top of the page.

**CUPS.org   Home   Administration   Classes   Help Jobs   Printers**

In your browser, under 'Administration' you'll be able to find and/or add printers.  The important thing when adding printers is to pay attention to the 'Name' field, referred to as the 'Queue Name' in the ViewTouch interface. Suggested 'Names' for PoS printers are: receipt, kitchen, bar, receipt1, kitchen1, bar1, etc..

ViewTouch doesn't need to know what CUPS knows about managing your printers but ViewTouch does need to know the 'Names' of the printers you have added and defined. If you have tested your printers in the CUPS interface and if ViewTouch knows the names of your printers as they are named in CUPS then everything will work as it should. [This is the page](http://www.viewtouch.com/configure_display.html) in ViewTouch where the Cups Name (aka **Printer Queue Name**) of your printers are entered. Receipt printers are defined when the terminal they are associated with is defined while all other printers are not associated with any specific terminal and are therefore defined independently of any terminal.

If you received your ViewTouch computer from Gene then these files are already installed.  Bixolon is the default PoS printer and Bixolon provides an excellent set of PPD files for all of its PoS printers.

If you are located remotely to the ViewTouch PoS printer then you can still access the CUPS interface and do most everything as a local user can.  The ssh command with a port redirection argument makes it a simple matter to monitor and administer the Point of Sale printers at locations which are remote to you. The ssh command for this is `ssh -L 6310:localhost:631 ipaddress`.  After you have established your ssh connection, set your local browser URL to localhost:6310.

Again, for clarity, the link which allows ViewTouch to access the capabilities of CUPS (the Common UNIX Printing System) is the CUPS Name for each PoS printer, a unique identifier of each printer. As long as ViewTouch itself contains a printer Queue Name also found in the CUPS interface then ViewTouch can communicate with CUPS.

A printer can be given multiple roles or tasks in ViewTouch by simply giving the printer more than one Name!  For example, a printer can be used as both a receipt printer and as a kitchen printer if it has two Names: receipt and kitchen.  It is CUPS alone which manages the printer's physical properties and the printer interfaces.  It is ViewTouch which manages the type of PoS task which the printer is assigned to do.

The preferred PoS (Point of Sale) printers at ViewTouch are [Bixolon](http://www.bixolonusa.com/html/en/index.xhtml) (formerly Samsung MiniPrinters).  Bixolon provides excellent PPD files for its PoS printers.  Download Bixolon PPD driver files for your printer from http://www.bixolon.com/html/en/download/download_list.xhtml?all_yn=Y;

Cash Drawers (1 or 2) are connected to RG-11 ports on Bixolon printers. Bixolon printers typically have RJ_45 (ethernet) ports, integral WiFi, USB and BlueTooth. Bixolon printers ship with a default Wired IP of 192.168.192.123.

You may configure a Bixolon printer's wired ethernet or WiFi address to any ip address. This can be done using the Bixolon Net Configuration Tool, which can be downloaded from http://www.bixolon.com/html/en/download/download_category.xhtml?ca_id=114&large_cd=0012&small_cd=0008.

After installing these, connect the printer's ethernet port to your computer's ethernet port and set your computer's network interface to any IP address beginning with 192.168.192.