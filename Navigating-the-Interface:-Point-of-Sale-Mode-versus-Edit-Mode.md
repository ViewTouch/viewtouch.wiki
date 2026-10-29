> 📜 **This page is about the original ViewTouch** (X Window System, `vtpos`). For **ViewTouch Modern**, see **[Home](Home)**.

# 🧭 ViewTouch Navigation Modes

## 🔄 Two Distinct Navigation Systems

ViewTouch features **two distinct modes** for navigating the interface, each with its own navigation method:

### 💰 Point of Sale Mode (99% of usage)
- **Primary mode** for daily restaurant operations
- **Touchscreen-driven** and intuitive
- **Linear navigation** flow

### 🛠️ Edit Mode (Interface Building)
- **Secondary mode** for creating/modifying the interface
- **Mouse and keyboard driven**
- **Advanced editing** capabilities

---

## 🔐 Login & Mode Activation

### 👤 Logging In as Editor
- **Default ID:** `42`
- **Custom ID:** Any number previously set for security
- **Training Mode Indicator:** "Training Mode" appears at top center when logged in as Editor but in Point of Sale mode
- **Set any custom Default ID:** in the Edit Mode Documents area

### 🔄 Mode Switching
- **Enter Edit Mode:** Press **`F1`** (displays "Edit Mode" at top center)
- **Exit Edit Mode:** Press **`F1`** again (returns to Training Mode)
- **Quick Toggle:** Editor switches between modes by toggling F1

---

## ✏️ Editing Capabilities by Mode

### 🏷️ Table Pages & Buttons
- **Editable only** while in Edit Mode on a Table page
- **Cannot edit** in Point of Sale mode

### 🍽️ Menu Pages & Menu Item Buttons
- **Editable only** while in Edit Mode on Menu (or Index, or Scripted) pages
- **Cannot edit** in Point of Sale mode

---

## 💾 Saving & Reverting Changes

### ✅ Saving Edits
- Press **`F1`** to save changes and return to Editor's Training Mode
- **Always save frequently** to avoid losing work

### ↩️ Reverting Errors
- Press **`F11`** to discard changes and revert to previously saved state
- **Emergency undo** for editing mistakes
- **Double Toggle F1 often to save & continue. This prevents having to throw away too much good work if you need to revert.

---

## 🎮 Navigation Method Comparison

| Aspect | Point of Sale Mode | Edit Mode |
|--------|-------------------|-----------|
| **Input Method** | Touchscreen only | Mouse + Keyboard + Touchscreen |
| **Navigation Style** | Linear/Intuitive | Advanced/Technical |
| **Primary Use** | Daily operations | Interface building |
| **Accessibility** | Service staff | Editors only |
| **Mode Indicator** | "Training Mode" | "Edit Mode" |

---

## 🔧 Edit Mode Features

### 🛠️ ToolBar
- **Location:** Upper left corner (movable)
- **Purpose:** Provides twelve editing tools and functions
- **Flexibility:** Can drag to move anywhere on screen
- **Exit Edit Mode:** F1 or Right click on ToolBar header

### 📋 Page List Function (J)
- **Access:** Available in Edit mode
- **Features:**
  - Shows list of all Pages with IDs
  - Click to rapidly view/move to any Page
  - Navigate (J)ump forward/backward through Page list
  - Pages identified by a Name and Number which you assign

### 🎯 Button Manipulation
**Page List commonly used with:**
- **Copy Selected Buttons** - Duplicate buttons between pages
- **Move Selected Buttons** - Relocate buttons between pages

---

## 🔄 Practical Workflow

### 🏃‍♂️ Common Editing Pattern
Editors frequently move **in and out** of Edit mode for several reasons:

1. **Save Progress:** Toggle F1 often to save edits - Toggle F11 to revert to recent previous save (discard an error)
2. **Test Changes:** Return to Point of Sale mode to verify changes work intuitively
3. **Navigate Efficiently:** Use Point of Sale mode's intuitive navigation
4. **Iterate Quickly:** Switch between editing and testing

### 💡 Best Practice
**Editing requires use of both modes:**
- **Edit Mode:** Technical modifications and setup
- **Point of Sale Mode:** Intuitive verification and navigation testing

This dual-mode approach ensures interfaces are both **technically correct** and **user-friendly** for hospitality staff.

---

## 🎯 Key Takeaways

- **F1:** Toggle between Edit Mode ↔ Training Mode
- **F11:** Emergency revert (discard unsaved changes)
- **Page List:** Quick navigation and button management
- **Dual Navigation:** Edit mode for building, Point of Sale mode for testing
- **Frequent Saving:** Use F1 often to prevent losing work

Understanding these navigation modes is **essential** for effectively building and maintaining ViewTouch interfaces that serve both technical editors and frontline hospitality staff.