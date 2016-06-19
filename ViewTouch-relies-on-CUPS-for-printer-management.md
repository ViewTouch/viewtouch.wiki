The interface for the CUPS printer management software is a web browser with the URL set to localhost:631  
This is the designated port for the Internet Printing Protocol.

The ssh command with a port redirection argument makes it a simple matter to monitor and administer the Point of Sale printers at remote locations. The command for this is
`ssh -L 6310:localhost:631 ipaddress`  
The browser URL must be then set to localhost:6310

The link which allows ViewTouch access to the capabilities of CUPS (the Common UNIX Printing System) is the CUPS Queue Name which is the unique identifier of each printer. As long as ViewTouch itself contains a printer with the identical Queue name then ViewTouch can communicate to CUPS what it needs any given printer to do.  A printer can be given multiple roles in ViewTouch by simply giving the printer more than one Queue name!  For example, a printer can be used as both a receipt printer and as a kitchen printer if it has two queue names: receipt1 and kitchen1.  It is CUPS which manages the printer's physical properties and the printer interfaces.  It is ViewTouch which manages the type(s) of work the printer needs to handle.

The preferred PoS (Point of Sale) printers at ViewTouch are [Bixolon](http://www.bixolonusa.com/html/en/index.xhtml) (formerly Samsung MiniPrinters).  Bixolon provides excellent PPD files for its PoS printers.

Cash Drawers (1 or 2) are connected to RG-11 ports on the Bixolon printers. Bixolon printers typically have RJ_45 (ethernet) ports, integral WiFi, USB and BlueTooth. These printers ship with a default IP of 192.168.192.123.  To configure the printer's wired ethernet or WiFi address to any desired ip address, just connect the printer's ethernet port to your computer's ethernet port and set your computer's network interface to any IP address beginning with 192.168.192.