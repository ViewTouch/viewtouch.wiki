# 🖥️ Screens and Hardware

## 💻 Computers

ViewTouch Modern runs on Linux with Qt 6.8 or newer:

- **Raspberry Pi** with Raspberry Pi OS (64-bit)
- **Debian 13**
- **Ubuntu 26.04**
- **Fedora 44**

on PCs (x86_64) and 64-bit Arm. Older releases such as Debian 12 or Ubuntu 24.04 have a Qt that's too old. See [Getting Started](Getting-Started) for the one-line install.

Each computer has one job in the store:

| Job | What it does |
|---|---|
| Main register | Has a screen and keeps the store's data. Other screens join it. |
| Back-office server | Keeps the data with no screen (a box in the office). |
| Another register | A register that joins the store. |
| Kitchen screen | Shows the orders to make; touch one when it's ready. |
| Self-order kiosk | Guests order on their own and pay at the counter. |
| Time clock | Staff clock in and out and see their schedules. |
| Standby server | A live copy of everything that takes over if the main computer stops. |

A food truck needs only the main register. A kitchen screen is optional.

## 👆 Touch screens

ViewTouch is made for touch: no keyboard or mouse is needed. Wherever something is typed (a name, a pager number, a PIN), an on-screen keyboard or number pad comes up. Pages scale to any screen, and every page was checked down to a **7" 800×480** touch screen.

Each screen can have its own look, text size and colors for color blindness (**Manager → Terminals**).

## 📱 Tablets and phones

Install the **ViewTouch Android app** (Android 9 or newer) from the [releases page](https://github.com/ViewTouch/viewtouch/releases/latest), then pair it (**Manager → Terminals → Pair a Device**). Tablets show the same screens as the registers; phones get pages arranged for a thumb. They get new versions of the app from the store's computer by themselves, while nobody is logged in on them.

## 📺 Customer display

A second monitor on a register can face the guests: their order as it's rung, tips, rewards sign-up and receipts. On a food truck it shows **Now serving**. Set it up when you install that register (`sudo vtmodern-setup store --guest-display`, or `terminal`).

## 🖨️ Printers and cash drawers

- **Receipt and kitchen printers:** network ESC/POS printers (TCP port 9100) or CUPS. After saving a printer in **Manager → Printers**, touch **Test Print**.
- **Label printers:** ZPL or TSPL.
- **Cash drawers** open from the receipt printer. Choose which screens have one in **Manager → Terminals**.

## 🔍 Barcode scanners

Any USB or Bluetooth barcode scanner that types like a keyboard works, with nothing to set up. Scan items, coupons and gift cards.

## 💳 Card payments

ViewTouch can take cards through **Stripe** card readers, but this is optional and off to start, and it hasn't been tried yet on a real Stripe reader. Until it has, take cards on your processor's own terminal and ring them up in ViewTouch as **Credit Card**. Card numbers then never touch ViewTouch.

## 📟 Guest pagers

For food trucks: hand out any pager system's pagers and touch **+ Pager** to note the number on the order. When it's ready, ViewTouch says which pager to buzz on your pager system's transmitter. See [Food Trucks and Retail](Food-Trucks-and-Retail).
