# 🖨️ CUPS Printing in ViewTouch

**CUPS.org | Home | Administration | Classes | Help | Jobs | Printers**

---

## 📋 Overview
**CUPS** (Common UNIX Printing System) is the program that manages ViewTouch printer operations.

**Bixolon** is the preferred and recommended brand for ViewTouch Point of Sale printing.

---

## 📦 PPD Files & Setup

### 🖼️ ViewTouch Image
PPD files for Bixolon printers are included in [the ViewTouch image file for the Raspberry Pi](http://www.viewtouch.com/RPi.viewtouch.img.zst).

- PPD files downloaded from [Bixolon's website](http://www.bixolon.com/html/en/download/download_list.xhtml?all_yn=Y)
- Pre-installed on the ViewTouch image

### 🛠️ Adding Printers (Recommended Method)
The best way to add Bixolon POS printers is using the **Print Settings Icon** on the ViewTouch desktop.

**Instructions:** [Adding a printer using Print Settings](https://www.viewtouch.com/installprinter.alt.html)

When adding printers, use simple names:
- `receipt`, `kitchen`, `bar`
- `receipt1`, `kitchen1`, `bar1`, etc.

### 🌐 Alternative Method: CUPS Browser Interface
Use the CUPS web interface: [CUPS Browser Instructions](https://www.viewtouch.com/installprinter.html)

**Setup:**
1. Open browser and go to `localhost:631`
2. Under **'Administration'** select **'Add Printers'**
3. **Important:** Pay attention to the **'Name'** field (also called **'Queue Name'**)

### ⚠️ Manual PPD Installation
If **not** using the ViewTouch image, you must install Bixolon PPD files manually, otherwise use raw printing capabilities.

**Download PPD drivers:** [http://www.bixolon.com/html/en/download/download_list.xhtml?all_yn=Y](http://www.bixolon.com/html/en/download/download_list.xhtml?all_yn=Y)

---

## 🔧 Troubleshooting

### CUPS vs ViewTouch Printing
**Issue:** CUPS print test works but ViewTouch print test doesn't work

**Solution:** Download and install the `cups-bsd` package using the **Synaptic Icon** on the ViewTouch Blue Marble Desktop.

---

## ⚙️ ViewTouch Printer Configuration

ViewTouch needs to know the **'Name'** of any printers you've added.

**Requirements:**
- ✅ Printers tested in Print Settings or CUPS program
- ✅ ViewTouch knows the printer name(s)

### 📍 Configuration Page
[ViewTouch Printer Configuration Page](http://www.viewtouch.com/configure_display.html)

**Important Notes:**
- **Receipt printer names** are defined in the terminal they are associated with
- **Remote Printers** on remote displays and prep locations are network-attached and defined independently of any terminal

---

## 🌐 Remote Access

Access CUPS interface remotely using SSH port redirection:

```bash
# SSH command for remote CUPS access
ssh -L 6310:localhost:631 ipaddress
```

After establishing the connection, set your local browser URL to: **`localhost:6310`**

You can then monitor and administer Point of Sale printers remotely just like a local user.

---

## 🏷️ Printer Naming & Roles

### 🔗 The Link Between CUPS and ViewTouch
The **printer Name** allows ViewTouch to access CUPS capabilities.

### 🎭 Multiple Roles
A single printer can have **multiple roles/tasks** in ViewTouch by giving it multiple names!

**Example:** One printer can be both a receipt printer and kitchen printer if it has names: `receipt` and `kitchen`

- **CUPS** manages the printer's physical properties and interfaces
- **ViewTouch** manages the type of PoS task the printer performs

---

## 💰 Cash Drawers

- **Connection:** Cash drawers (1 or 2) connect to 6-pin RJ-11 ports on Bixolon printers
- **Interfaces:** Bixolon printers typically include:
  - RJ-11 (cash drawer ports)
  - RJ-45 (Ethernet)
  - WiFi
  - USB
  - Bluetooth

### 🌐 Network Configuration
- **Default:** Most Bixolon receipt printers ship with DHCP addressing
- **IP Discovery:** Insert a pin into the pinhole next to the Ethernet interface (printer must be network-connected)
- **Fixed IP:** Can be configured to any fixed Ethernet or WiFi IP address

**Configuration Instructions:** See the link mentioned above, or use the **Bixolon Net Configuration Tool** (runs on Windows PC).

**Download:** [http://www.bixolon.com/html/en/download/download_category.xhtml?ca_id=114&large_cd=0012&small_cd=0008](http://www.bixolon.com/html/en/download/download_category.xhtml?ca_id=114&large_cd=0012&small_cd=0008)

---

## 📞 Support

Need help with printer setup?

**Call Gene at: 541-515-5913**