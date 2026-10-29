> 📜 **This page is about the original ViewTouch** (X Window System, `vtpos`). For **ViewTouch Modern**, see **[Home](Home)**.

# 🏗️ ViewTouch Architecture & Interface System

## 🏷️ What is ViewTouch?

**ViewTouch** is a USA trademark referring to several components:

- **🛠️ Toolkit:** Uses [The X Window System's](http://www.linfo.org/x.html) [Xlib primitives](https://www.x.org/wiki/ProgrammingDocumentation/) 
- **🌐 Network Transparent:** Builds [user interfaces with network transparency](http://www.linfo.org/network_transparency.html)
- **🖥️ GUI Framework:** Creates touchscreen Point of Sale solutions

---

## 📄 Page Structure

### 🪟 X Window Foundation
- **Each 'page'** = An X Window containing ViewTouch 'buttons'
- **Built-in textures:** Background and surface textures coded directly for optimal performance
- **Network transparent:** All pages work seamlessly across networks

### 🎯 PoS Software Uniqueness
Point of Sale software has **unique requirements** that few other applications share:

> **The graphical user interface is incomplete and must be completed by (or for) each user.**

**Key Characteristics:**
- 📄 **Page-centric:** Everything revolves around pages and buttons
- 🎯 **User completion:** Interface must be customized for each venue
- 🧠 **Intuitive design:** Layout determines ease of use
- 🔧 **Authoring tools:** Users can maintain their own interfaces

---

## 📁 File System & Page Types

### 🔒 System Pages (DO NOT MODIFY)
- **Purpose:** Core system functionality
- **Location:** `/usr/viewtouch/bin/vt_data`
- **IDs:** Numbers **less than zero**
- **Content:** Expansive collection of essential system pages
- **Language Support:** F2 key enables translation to other languages

**[Download vt_data here](http://www.viewtouch.com/vt_data.html)**

### 🎨 User-Created Pages (CUSTOMIZE THESE)
**IDs:** Numbers **greater than zero**

#### Required Page Types:
- 🪑 **Table Pages:** Represent physical table layouts (`tables.dat`)
- 📑 **Tab Library Pages:** Navigation helpers
- 📇 **Index Pages:** Menu organization
- 🍽️ **Menu Item Pages:** Food & beverage listings (`menu.dat`, `zone_db.dat`)

---

## ✏️ Interface Editing System

### 🔐 Access Requirements
- **Login ID:** `42` (Developer/Editor default)
- **Edit Mode Toggle:** **`F1`** key
  - Press F1 → Enter Edit Mode
  - Press F1 → Exit & Save changes
  - Press F11 → Exit & Discard changes (emergency revert)

### 💡 Editing Best Practices
- **Save Frequently:** Press F1 twice to save, then re-enter Edit Mode
- **Tools:** Intuitive, versatile, and easy to learn
- **Support:** Initial setup + tutoring provided

---

## 📚 ViewTouch Editing Documentation

### 📖 Internal Documentation
ViewTouch documentation is **largely internal** to the application.

**Access:** System page explaining [the integral editing tools](http://www.viewtouch.com/editing.html)

### 🎓 Learning Process
1. **Initial Setup:** Restaurant table layout and menu provided
2. **Tutoring:** 1-2 hours of personal training on tool usage
3. **Independence:** Users learn to build and refine their own pages/buttons

---

## 🌐 Remote Viewing & Administration

### 📺 Remote Page Viewing
View pages across networks using SSH with X forwarding:

```bash
ssh -X ipaddress /usr/viewtouch/openterm
```

**Use Case:** Support technicians can view any client's ViewTouch displays directly on their desktop.

### 🖨️ Remote Printer Administration
Monitor and administer PoS printers via CUPS through SSH port redirection:

```bash
ssh -L 6310:localhost:631 ipaddress
```

**Browser Access:** Set URL to `localhost:6310` for full CUPS web interface.

---

## 🏛️ Architecture Summary

| Component | Purpose | Location | ID Range | Editable |
|-----------|---------|----------|----------|----------|
| **System Pages** | Core functionality | `vt_data` | < 0 | ❌ No |
| **Table Pages** | Table layouts | `tables.dat` | > 0 | ✅ Yes |
| **Menu Pages** | Food/beverage items | `menu.dat` | > 0 | ✅ Yes |
| **Zone Pages** | Menu organization | `zone_db.dat` | > 0 | ✅ Yes |

**ViewTouch's architecture uniquely combines:**
- 🏗️ **X Window System foundation** for network transparency
- 🛠️ **Integrated authoring tools** for user customization
- 🌐 **Remote administration** capabilities
- 📱 **Touchscreen-optimized** interface design

This foundation enables **rapid deployment** of customized Point of Sale solutions across diverse hospitality environments.