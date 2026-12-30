# XP Remote — Access Files, CMD, and Screen on Windows XP over LAN

A lightweight portable utility (~43 KB, no installation or external DLLs required) for Windows XP SP3 (32-bit) that lets you transfer files, run programs, and view the screen of an older PC from your main computer over Wi-Fi/LAN — no USB drives or shared folders needed.

> *Note: The utility is also documented in Russian — see [README_RU.md](README_RU.md).*

## Features
- **Web interface in any browser on your home network:**
  - **Files:** browse drives, upload and download files, create folders, delete files, and launch programs on XP.
  - **Command Prompt (CMD):** run commands with Cyrillic support.
  - **XP Screen:** quick screenshot preview of the Windows XP desktop.
- **Auto-discovery:** `Открыть_Windows_XP.bat` (`find_xp.py`) automatically finds the Windows XP PC on your subnet and opens it in your browser.
- **CLI client:** `xp_cli.py` (Python 3 standard library only) for scripts, backups, and automation.
- **Security:** accepts connections only from local subnets (`192.168.x.x`, `10.x.x.x`, `172.16–31.x.x`) and is protected by a 4-digit PIN. Do not expose port `8090` to the internet.

## How to Run
1. Download the archive from the **Releases** section on the right.
2. Copy `xp_remote.exe` to your Windows XP PC and run it.
3. When prompted by Windows XP Firewall, click **Unblock** (Разблокировать).
4. The window will display the address (e.g. `http://192.168.1.50:8090`) and a 4-digit PIN.
5. Open that address in your browser on the main PC (or run `Открыть_Windows_XP.bat`) and enter the PIN.
6. For a fixed port/PIN, create an `xp_remote.ini` file next to the executable with `port=8090` and `pin=1234`.

## Source Code
The server source code is included in `source/xp_remote.c` (compiled with TinyCC 0.9.27 win32).
