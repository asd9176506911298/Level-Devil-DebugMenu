# Level-Devil-DebugMenu

A simple Frida-based debug menu enabler for **Level Devil** (Steam version).

## ⚠️ Important Warning

Certain debug commands (such as **"Reset savedata"**, **"Unlock all portals"**, and **"Complete level"**) will **directly modify your real save data**.

**Before using this tool:**
1. Manually back up your save folder located at:
   `%APPDATA%\leveldevil`
2. Consider disabling **Steam Cloud** for Level Devil while testing so modified saves aren't synced.

## 📥 Download

Download the latest `DebugMenu.zip` from the [Releases](../../releases) page.

### What's Inside `DebugMenu.zip`
- `DebugMenu.bat` — Launcher script (auto-creates `steam_appid.txt` if missing)
- `enable_debug.js` — Frida script that enables the debug menu
- `frida-inject.exe` — Pre-packaged Frida injector (`v17.32.1`, Windows x86_64)

## 🚀 Usage

1. Extract **`DebugMenu.zip`** directly into your **Level Devil** game folder (the same folder as `Level Devil.exe`).
   - Example Steam path: `C:\Program Files (x86)\Steam\steamapps\common\Level Devil\`
2. Double-click **`DebugMenu.bat`** to launch the game with the debug menu enabled.

> **Note:** Your antivirus or Windows Defender may flag `frida-inject.exe` because it performs runtime process injection. This is a common false positive for Frida tools. If it gets quarantined, restore it or add an exception for the game folder.

## 📄 License

This project is licensed under the MIT License.