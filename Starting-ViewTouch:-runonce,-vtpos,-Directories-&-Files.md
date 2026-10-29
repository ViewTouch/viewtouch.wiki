> 📜 **This page is about the original ViewTouch** (X Window System, `vtpos`). For **ViewTouch Modern**, see **[Home](Home)**.

# 🏃‍♂️ Running ViewTouch for the First Time

## 🚀 Startup Commands

### Initial Launch
```bash
/usr/viewtouch/bin/vtpos
```

### Subsequent Launches
```bash
/usr/viewtouch/bin/runonce
```

---

## 📁 Automatic File Creation (First vtpos Run)

**Location:** `/usr/viewtouch/dat/`

**5 files created automatically:**
- 📄 `error_log.txt`
- 📦 `media-archive.dat`
- 🔄 `.restart_flag`
- ⚙️ `settings-archives.dat`
- ⚙️ `settings.dat`

---

## 📂 Automatic Directory & File Creation (First runonce Run)

**Location:** `/usr/viewtouch/dat/`

**14 directories and 2 files created automatically:**

### 📁 Directories
- 💰 `/accounts/`
- 📚 `/archive/`
- 💾 `/backups/`
- 📅 `/current/`
- 👥 `/customers/`
- 💸 `/expenses/`
- 🌐 `/html/`
- 👷 `/labor/`
- 🌍 `/languages/`
- 📤 `/pageexports/`
- 📥 `/pageimports/`
- 📦 `/stock/`
- 📝 `/text/`
- 🔄 `/updates/`

### 📄 Files
- 🐛 `debuglog`
- 📋 `runlog`

---

## ✅ Required Directory Structure

**These directories MUST exist in `/usr/viewtouch`:**

- 📦 `bin/` - Executable files
- 🎨 `css/` - Stylesheets
- 💾 `dat/` - Data files
- 🖼️ `graphics/` - Image assets

---

## 📂 Recommended Directories

**These should exist in `/usr/viewtouch/dat/` (create if missing):**

- ⚙️ `/conf/` - Configuration files
- 🖥️ `/screensaver/` - Screensaver assets

---

## 📥 Required Downloads

**Download these files from [ViewTouch website](http://www.viewtouch.com/vt_data.html):**

### Configuration Files
- 🍔 `fastfood.ini`
- 💰 `fees.ini`
- 💸 `tax.ini`

### Data Files
- ⚠️ `exception.dat`
- 🌍 `locale.dat`

---

## 🔧 Essential Files (Must Download)

**These files are required and must be downloaded to their initial state:**

- 🎛️ `vt_data` → `/usr/viewtouch/bin/vt_data`
- 🪑 `tables.dat` → `/usr/viewtouch/dat/tables.dat`
- 🍽️ `menu.dat` → `/usr/viewtouch/dat/menu.dat`
- 🎯 `zone_db.dat` → `/usr/viewtouch/dat/zone_db.dat`

### 📋 Download Commands
```bash
# Download essential configuration file
curl http://www.viewtouch.com/vt_data -o /usr/viewtouch/bin/vt_data

# Download core data files
curl http://www.viewtouch.com/tables.dat -o /usr/viewtouch/dat/tables.dat
curl http://www.viewtouch.com/menu.dat -o /usr/viewtouch/dat/menu.dat
curl http://www.viewtouch.com/zone_db.dat -o /usr/viewtouch/dat/zone_db.dat
```

---

## 🤖 Auto-Created Files

**These files are automatically created during program use if needed:**

- 💻 `cdustrings.dat`
- 👤 `employee.dat`
- ⚠️ `exception.dat`
- 📦 `inventory.dat`
- 📺 `media.dat`

---

## 💾 Backup System

**All `.dat` files have two automatic backups:**
- `.dat.bak` - First backup
- `.dat.bak2` - Second backup

This provides **triple redundancy** for critical data files, ensuring system reliability and data safety.

---

## 🛠️ Quick Setup Checklist

- [ ] Run `vtpos` first time to create initial files
- [ ] Run `runonce` to create directory structure
- [ ] Verify required directories exist
- [ ] Download essential files with curl commands
- [ ] Confirm backup files are created automatically

**Your ViewTouch installation is now ready for configuration and use!**