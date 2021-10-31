The PPD files for Bixolon printers are included in [the latest ViewTouch image file for the Raspberry Pi](http://www.viewtouch.com/RPi.viewtouch.img.zst). These PPD files have been downloaded from [Bixolon's web site](http://www.bixolon.com/html/en/download/download_list.xhtml?all_yn=Y;) and installed on the image.  Use the CUPS browser interface to add and define your printers. Set your browser's URL to localhost:631 and familiarize yourself with the tabs at the top of the page.

**CUPS.org   Home   Administration   Classes   Help Jobs   Printers**

The preferred PoS (Point of Sale) printers at ViewTouch are [Bixolon](http://www.bixolonusa.com/html/en/index.xhtml) (formerly Samsung MiniPrinters).  Bixolon provides excellent PPD files for its PoS printers.  If you are not using the ViewTouch image you can download Bixolon PPD driver files for your printers from http://www.bixolon.com/html/en/download/download_list.xhtml?all_yn=Y;

Instructions for setting up your printers using CUPS are [here](https://www.viewtouch.com/installprinter.html).

In your browser, under 'Administration' you'll be able to find and/or add printers.  The important thing when adding printers is to pay attention to the 'Name' field, referred to as the 'Queue Name' in the ViewTouch interface. Suggested 'Names' for PoS printers are: receipt, kitchen, bar, receipt1, kitchen1, bar1, etc.

ViewTouch doesn't need to know what CUPS knows about managing your printers but ViewTouch does need to know the 'Names' of the printers you have added and defined. If you have tested your printers in the CUPS interface and if ViewTouch knows the names of your printers as they are named in CUPS then everything will work as it should. [This is the page](http://www.viewtouch.com/configure_display.html) in ViewTouch where the Cups Name (aka **Printer Queue Name**) of your printers are entered. Receipt printers are defined when the terminal they are associated with is defined. Remote Printers in food and beverage prep site locations are not associated with any specific terminal and are therefore defined independently of any terminal.

If you are located remotely to the ViewTouch PoS printer then you can still access the CUPS interface and do most everything as a local user can.  The ssh command with a port redirection argument makes it a simple matter to monitor and administer the Point of Sale printers at locations which are remote to you. The ssh command for this is `ssh -L 6310:localhost:631 ipaddress`.  After you have established your ssh connection, set your local browser URL to localhost:6310.

Again, for clarity, the link which allows ViewTouch to access the capabilities of CUPS (the Common UNIX Printing System) is the CUPS Name for each PoS printer, a unique identifier of each printer. As long as ViewTouch itself contains a printer Queue Name also found in the CUPS interface then ViewTouch can communicate with CUPS.

A printer can be given multiple roles or tasks in ViewTouch by simply giving the printer more than one Name!  For example, a printer can be used as both a receipt printer and as a kitchen printer if it has two Names: receipt and kitchen.  It is CUPS alone which manages the printer's physical properties and the printer interfaces.  It is ViewTouch which manages the type of PoS task which the printer is assigned to do.

Cash Drawers (1 or 2) are connected to RG-11 ports on Bixolon printers. Bixolon printers typically have RJ_45 (ethernet) ports, integral WiFi, USB and BlueTooth. The most commonly used Bixolon printer for receipts ships with a default DHCP address.

You may configure a Bixolon printer's wired ethernet or WiFi address to any ip address.  The instructions for doing this are at the link mentioned above.  This can also be done using the Bixolon Net Configuration Tool, which runs on a Windows PC.  The Net Configuration Tool can also be downloaded from http://www.bixolon.com/html/en/download/download_category.xhtml?ca_id=114&large_cd=0012&small_cd=0008.

Call me (Gene) at 541-515-5913 if you need any help with this.