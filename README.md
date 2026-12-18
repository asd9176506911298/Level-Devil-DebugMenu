# Level-Devil-DebugMenu

A simple Frida-based debug menu enabler for **Level Devil** (Steam version).

## ⚠️ Important Warning

Certain debug commands (such as **"Reset savedata"**, **"Unlock all portals"**, and **"Complete level"**) will **directly modify your real save data**.

**Before using this tool:**
1. Manually back up your save folder located at:
   `%APPDATA%\leveldevil`
2. Consider disabling **Steam Cloud** for Level Devil while testing so modified saves aren't synced.

## 📥 Download & Setup

### Option A: Quick Start (Recommended)
1. Download `DebugMenu.zip` from the [Releases](../../releases) page.
2. Extract **`DebugMenu.zip`** directly into your **Level Devil** game folder (the same folder as `Level Devil.exe`).
   - Example Steam path: `C:\Program Files (x86)\Steam\steamapps\common\Level Devil\`

### Option B: Manual Frida Binary (If You Prefer Official Source)
If you do not want to use the pre-packaged `frida-inject.exe` in the zip:
1. Download the official Frida release archive directly from GitHub:
   - Direct link (`v17.32.1` Windows x86_64): [frida-inject-17.32.1-windows-x86_64.exe.xz](https://github.com/frida/frida/releases/download/17.32.1/frida-inject-17.32.1-windows-x86_64.exe.xz)
   - All releases: [Frida Releases](https://github.com/frida/frida/releases)
2. Extract the `.xz` archive (using 7-Zip, WinRAR, or Windows `tar -xf "frida-inject-17.32.1-windows-x86_64.exe.xz"`).
3. Rename the extracted `.exe` (for example `frida-inject-17.32.1-windows-x86_64.exe`) to **`frida-inject.exe`** and place it in your **Level Devil** game folder alongside `DebugMenu.bat` and `enable_debug.js`.

## 🚀 Usage

1. Make sure `DebugMenu.bat`, `enable_debug.js`, and `frida-inject.exe` are all inside your **Level Devil** game folder.
2. Double-click **`DebugMenu.bat`** to launch the game with the debug menu enabled.

> **Note:** Your antivirus or Windows Defender may flag `frida-inject.exe` because it performs runtime process injection. This is a common false positive for Frida tools. If it gets quarantined, restore it or add an exception for the game folder.

## 📄 License

This project is licensed under the MIT License.
